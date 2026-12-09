# EduHub — service IA

Service FastAPI qui regroupe tout ce qu'EduHub demande à l'IA (Gemini) :

- quiz et fiches de révision à partir de supports de cours (PDF, DOCX, PPTX, TXT ou texte brut) ;
- analyse d'accompagnement d'un apprenant en difficulté ;
- réponses de l'assistant de l'apprenant ;
- rédaction des rapports de promotion et des bilans individuels.

Il est appelé par les tâches Celery du backend Django, jamais directement par le navigateur. Django lui envoie des données déjà anonymisées : aucun nom ni email d'apprenant ne sort vers le LLM.

Le service ne calcule rien et n'enregistre rien. Les chiffres viennent de Django, l'IA rédige, et chaque réponse du LLM est validée par un schéma Pydantic avant d'être renvoyée. Une réponse mal formée est redemandée jusqu'à `MAX_ESSAIS` fois.

## Lancer en local

```bash
cp .env.example .env        # puis renseigner les valeurs
uv sync
uv run uvicorn app.main:app --reload
```

Documentation interactive : http://localhost:8000/docs

Si le backend tourne déjà en local, le port 8000 est pris : lancer `uvicorn` avec `--port 8001`. Dans le fonctionnement normal, on n'a pas besoin de lancer ce service à la main : Docker Compose s'en charge depuis le dépôt `backend`.

## Tests

```bash
uv run pytest
```

Les tests n'appellent jamais Gemini : le LLM est remplacé par une fonction de test. Ils couvrent l'extraction des fichiers, la validation des réponses, les modèles de secours, le jeton et les limites de taille.

## Docker

Le service tourne dans le `docker-compose.yml` du backend (service `ia`) : réseau interne joignable seulement par Celery, aucun port publié, sortie vers internet uniquement pour Gemini.

```bash
cd ../backend && docker compose up -d --build ia
```

## Sécurité

- Les appels à `/generate/...` exigent l'en-tête `X-Service-Token` (jeton partagé avec Django). Sans jeton configuré, tout est refusé.
- Fichiers : extension, signature, taille, nombre de pages ou de diapositives, taille une fois décompressé (DOCX, PPTX).
- L'extraction tourne dans un processus à part, arrêté au-delà du délai.

## Configuration

Toutes les valeurs se règlent dans `.env` (voir `.env.example`) ; les valeurs par défaut sont dans `app/config.py`.

| Variable | Rôle | Défaut |
|---|---|---|
| `SERVICE_TOKEN` | Jeton partagé avec Django | — |
| `LLM_API_KEY` | Clé de l'API Gemini (Google AI Studio) | — |
| `LLM_MODEL` | Modèle Gemini utilisé (en production : un Flash plus récent, en tier payant) | gemini-3.1-flash-lite |
| `LLM_MODELES_SECOURS` | Modèles essayés dans l'ordre si le principal est surchargé ou indisponible (503, 429, 500), séparés par des virgules | gemini-3.5-flash-lite,gemini-2.5-flash-lite |
| `LLM_DELAI_S` | Délai maximal d'une réponse du LLM, en secondes | 60 |
| `TAILLE_MAX_MO` | Taille maximale d'un fichier | 10 |
| `NB_FICHIERS_MAX` | Nombre maximal de fichiers par requête | 5 |
| `MAX_CHARS` | Longueur maximale du texte extrait | 30000 |
| `NB_QUESTIONS_MAX` | Nombre maximal de questions par quiz | 20 |
| `MAX_ESSAIS` | Essais auprès du LLM avant d'abandonner | 3 |
| `NB_PAGES_MAX` | Pages (PDF) ou diapositives (PPTX) maximum par fichier | 100 |
| `TAILLE_DECOMPRESSEE_MAX_MO` | Taille maximale d'un DOCX ou PPTX décompressé | 100 |
| `EXTRACTION_DELAI_S` | Délai maximal d'extraction d'un fichier, en secondes | 30 |

## Endpoints

- `GET /health` : état du service.
- `POST /generate/quiz` (jeton requis) : fichiers (`fichiers`) et/ou texte (`texte`), nombre de questions (`nb_questions`), difficulté (`difficulte` : `facile`, `moyen` ou `difficile`). Renvoie un quiz validé (questions à choix unique ou multiple, avec explication).
- `POST /generate/fiche` (jeton requis) : fichiers et/ou texte. Renvoie une fiche de révision (titre, résumé, sections en points, à retenir).
- `POST /generate/accompagnement` (jeton requis, JSON) : la situation d'un apprenant repéré comme décrocheur (signaux, briefs en retard, compétences non acquises, commentaires du formateur, progression comparée à la promotion). Renvoie un diagnostic, des suggestions pour le formateur et un plan d'action pour l'apprenant.
- `POST /chat` (jeton requis, JSON) : contexte de la formation de l'apprenant (modules, compétences, brief en cours, points à travailler), les 10 derniers messages au plus et la question. Renvoie la réponse de l'assistant.
- `POST /generate/rapport` (jeton requis, JSON) : indicateurs, évolution, compétences et apprenants d'une promotion (`type` : `promotion`), ou d'un seul apprenant (`type` : `apprenant`). Les apprenants n'y figurent que sous la forme « Apprenant 1 », « Apprenant 2 »… Renvoie la synthèse, les points forts, les points de vigilance, les apprenants à suivre et les recommandations. Un apprenant à suivre que Django n'a pas envoyé est écarté.

Codes d'erreur : `401` jeton invalide, `413` fichier ou texte trop gros, `415` format non supporté, `422` fichier illisible, `502` quiz invalide après plusieurs essais, `503` LLM injoignable (clé absente, quota atteint, délai dépassé) ou jeton non configuré.
