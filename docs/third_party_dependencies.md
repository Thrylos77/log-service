# Dépendances tierces notables / Third-party notable dependencies

Ce fichier liste les dépendances **peu communes / importantes** utilisées par ce projet, avec justification, risques et alternatives.
This file lists notable / uncommon third-party dependencies used by the project, with rationale, risks and alternatives.

---

## httpx
**FR — Licence :** BSD-3-Clause (voir PyPI). :contentReference[oaicite:0]{index=0}  
**EN — License :** BSD-3-Clause (see PyPI). :contentReference[oaicite:1]{index=1}

**Raison / Why used**  
FR : Client HTTP moderne, sync & async — utile pour appeler des services externes (webhooks, indexeurs, authentification).  
EN : Modern HTTP client with sync & async APIs — handy for calling external services (webhooks, indexers, auth).

**Usage dans le projet / Usage in project**  
- Appels sortants asynchrones (ex : envoi de webhooks, call vers services d’indexation).  
- Tests d’intégration HTTP.

**Risques / Notes**  
- Dépendances optionnelles (httpcore, anyio...) peuvent augmenter la complexité d’installation si tu actives des features (http2, etc.).  
- Maintenir la compatibilité lors de mises à jour majeures.

**Alternatives**  
- `requests` (sync), `aiohttp` (async).

**Contact / Issues**  
Signaler un problème via le repo / tracker du projet (PyPI page / GitHub). :contentReference[oaicite:2]{index=2}

**Lien officiel / Official link**  
https://pypi.org/project/httpx/ :contentReference[oaicite:3]{index=3}

---

## uvicorn
**FR — Licence :** BSD (voir PyPI). :contentReference[oaicite:4]{index=4}  
**EN — License :** BSD (see PyPI). :contentReference[oaicite:5]{index=5}

**Raison / Why used**  
FR : Serveur ASGI rapide et léger, recommandé pour exécuter FastAPI (dev & prod).  
EN : Fast, lightweight ASGI server — the go-to for running FastAPI apps.

**Usage dans le projet / Usage in project**  
- Exécution du service (dev: `--reload`, prod: via container or with Gunicorn worker).

**Risques / Notes**  
- En production sur VM unique tu peux préférer **Gunicorn + UvicornWorker** pour gestion avancée des processus ; en containers/K8s, on préfère souvent **Uvicorn seul** et le scaling via l’orchestrateur.  
- Ne gère généralement pas TLS (mettre un reverse proxy devant).

**Alternatives**  
- `hypercorn`, ou `gunicorn` (en tant que process manager avec `uvicorn.workers.UvicornWorker`).

**Contact / Issues**  
Voir le projet / tracker Uvicorn. :contentReference[oaicite:6]{index=6}

**Lien officiel / Official link**  
https://pypi.org/project/uvicorn/ — documentation officielle : https://uvicorn.dev/. :contentReference[oaicite:7]{index=7}

---

## loguru
**FR — Licence :** (voir PyPI / docs; typiquement permissive, consulter la page). :contentReference[oaicite:8]{index=8}  
**EN — License :** (see PyPI / docs; typically permissive, check page). :contentReference[oaicite:9]{index=9}

**Raison / Why used**  
FR : API de logging ergonomique — rotation, retention, formatage facile, capture d’exceptions et support multi-thread/process.  
EN : Ergonomic logging API — rotation, retention, easy formatting, exception capture, multi-thread/process support.

**Usage dans le projet / Usage in project**  
- Logging interne du service (structure des logs avant d’envoyer au stockage central).  
- Sink vers stdout/file pendant Docker runs.

**Risques / Notes**  
- Si tu as des besoins d’observabilité très stricts (structured logging JSON + pipeline ELK), tu dois configurer correctement les sinks/formatters.  
- Vérifier les politiques de rotation/retention pour éviter consommation disque.

**Alternatives**  
- `structlog` + `logging`, ou l’API `logging` standard avec des extensions JSON.

**Contact / Issues**  
Voir la page du projet / issues sur PyPI / ReadTheDocs. :contentReference[oaicite:10]{index=10}

**Lien officiel / Official link**  
https://pypi.org/project/loguru/ — docs : https://loguru.readthedocs.io/. :contentReference[oaicite:11]{index=11}

---

## SQLModel
**FR — Licence :** (voir PyPI / docs du projet SQLModel). :contentReference[oaicite:12]{index=12}  
**EN — License :** (see PyPI / SQLModel docs). :contentReference[oaicite:13]{index=13}

**Raison / Why used**  
FR : ORM simple qui combine SQLAlchemy + Pydantic — facilite la déclaration de modèles partagés entre ORM et schémas (Pydantic). Utile pour prototypes et code lisible.  
EN : Lightweight ORM combining SQLAlchemy + Pydantic — simplifies shared model/schema definitions.

**Usage dans le projet / Usage in project**  
- Modèles métier & mapping DB si on choisit une base relationnelle (Postgres).  
- Facilite la génération automatique de schémas Pydantic pour FastAPI.

**Risques / Notes**  
- Pour des cas très avancés/performants, SQLAlchemy “pur” (ou patterns async) peut être préféré.  
- Vérifier compatibilité avec les patterns async (SQLModel a des choix d’API qui évoluent).

**Alternatives**  
- `SQLAlchemy` (plus complet), `Tortoise-ORM` (async), `peewee`.

**Contact / Issues**  
Repo & docs SQLModel. :contentReference[oaicite:14]{index=14}

**Lien officiel / Official link**  
https://pypi.org/project/sqlmodel/ — docs & release notes : https://sqlmodel.tiangolo.com/. :contentReference[oaicite:15]{index=15}

---

## Alembic
**FR — Licence :** MIT. :contentReference[oaicite:16]{index=16}  
**EN — License :** MIT. :contentReference[oaicite:17]{index=17}

**Raison / Why used**  
FR : Outil standard de migration de schéma pour SQLAlchemy (et SQLModel) — indispensable pour gérer évolutions de tables sans perte de données.  
EN : Standard DB migration tool for SQLAlchemy (and SQLModel) — essential to evolve schema safely.

**Usage dans le projet / Usage in project**  
- Génération/gestion des migrations (`alembic revision --autogenerate`, `alembic upgrade head`).  
- Pipelines CI/CD pour appliquer migrations en staging/prod.

**Risques / Notes**  
- L’autogénération peut produire migrations inattendues — toujours relire et tester avant d’appliquer en prod.  
- Maintenir la synchronisation entre modèles et migrations (run tests & review).

**Alternatives**  
- `yoyo-migrations`, ou solutions maison, mais Alembic est la norme pour SQLAlchemy.

**Contact / Issues**  
Docs et repo Alembic. :contentReference[oaicite:18]{index=18}

**Lien officiel / Official link**  
https://pypi.org/project/alembic/ — docs : https://alembic.sqlalchemy.org/. :contentReference[oaicite:19]{index=19}

---

## Dépendances de développement / Dev extras
**But / Purpose** : outils pour tests, formatage et qualité de code — inclus comme `--dev` dans `pyproject.toml`.

### pytest / pytest-asyncio
**Licence :** MIT. :contentReference[oaicite:20]{index=20}  
**Usage :** tests unitaires & async tests (`pytest-asyncio`).  
**Risques :** garder la suite rapide, isoler tests nécessitant DB/ES (marquer `--runslow`).  
**Alternatives :** `unittest` (stdlib), `nose2`.

**Lien / Link** : https://pypi.org/project/pytest/. :contentReference[oaicite:21]{index=21}

---

### black
**Licence :** MIT. :contentReference[oaicite:22]{index=22}  
**Usage :** formatter de code automatique — applique une convention de style unique (évite discussions de style).  
**Risques :** opinionated — nécessite accord d’équipe (mais facilite revue PR).  
**Lien / Link** : https://pypi.org/project/black/ et https://github.com/psf/black. :contentReference[oaicite:23]{index=23}

---

### isort
**Licence :** MIT. :contentReference[oaicite:24]{index=24}  
**Usage :** tri/formatage des imports (couplé à black pour cohérence).  
**Risques :** plugins ou styles custom peuvent nécessiter config partagée (`pyproject.toml`).  
**Lien / Link** : https://pypi.org/project/isort/. :contentReference[oaicite:25]{index=25}

---

### flake8
**Licence :** MIT. :contentReference[oaicite:26]{index=26}  
**Usage :** linter / vérification qualité (pycodestyle, pyflakes, mccabe).  
**Risques :** règles strictes peuvent nécessiter exemptions (`# noqa`) ; config via `.flake8` ou `pyproject.toml`.  
**Lien / Link** : https://pypi.org/project/flake8/. :contentReference[oaicite:27]{index=27}

---

### mypy
**Licence :** MIT. :contentReference[oaicite:28]{index=28}  
**Usage :** vérification de types statiques (améliore sécurité et lisibilité), à lancer en CI.  
**Risques :** configuration (`strict` vs permissif) à calibrer ; certains paquets n’ont pas encore de stubs de types (utiliser `ignore_missing_imports` si nécessaire).  
**Lien / Link** : https://pypi.org/project/mypy/ et https://github.com/python/mypy. :contentReference[oaicite:29]{index=29}

---

## Notes finales / Final notes
- **Documente** dans `docs/THIRD_PARTY.md` toute dépendance supplémentaire non-standard avant de l’ajouter au `pyproject.toml`.  
- **Audits** : ajoute `pip-audit` ou `safety` en CI pour détecter vulnérabilités.  
- **Licences** : vérifier la licence avant usage en production (conformité, contraintes commerciales).  
- **Contact** : pour chaque dépendance, privilégier la page officielle (PyPI / GitHub) et ouvrir une issue si tu as besoin de clarifications.

---