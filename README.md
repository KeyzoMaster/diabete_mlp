# Diabete_MLP — Prédiction du diabète par PMC (PyTorch CPU)

**Auteurs** : Mouhamadou Lamine DIANE, Ahmadou Khadim KEBE (UIDT — Master Informatique, Génie Logiciel)

Chaîne complète de prédiction du diabète sur données tabulaires (`96 146` patients uniques après déduplication) : prétraitement sans fuite de données, modèle retenu **`PMC-S (32, 16) Leaky ReLU`** (`1 057` paramètres, `PR-AUC = 0,8848`, `F1 = 0,8157`, `Rappel = 72,72 %`, `Précision = 92,87 %`, `ROC-AUC = 0,9772`, seuil $\tau = 0,3516$ sur Test), API REST validée et interface web Streamlit conteneurisées.

---

## Documentation
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) : schéma complet d'architecture, flux de données et responsabilités des composants.
- [docs/CODE_REFERENCE.md](docs/CODE_REFERENCE.md) : référence détaillée des modules, classes, fonctions et contrats de données.
- [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) : configuration `.env`, Docker CPU-only, exposition (`ngrok` / VPS / Cloud) et vérification de cohérence (API / Streamlit).

---

## Structure du dépôt
- [`src/diabete_mlp/`](src/diabete_mlp/) : package métier fortement typé (Python 3.13, style fonctionnel et immuable) — [`config.py`](src/diabete_mlp/config.py), [`schema.py`](src/diabete_mlp/schema.py), [`preprocessing.py`](src/diabete_mlp/preprocessing.py), [`model.py`](src/diabete_mlp/model.py), [`train.py`](src/diabete_mlp/train.py), [`metrics.py`](src/diabete_mlp/metrics.py), [`interpretation.py`](src/diabete_mlp/interpretation.py), [`plots.py`](src/diabete_mlp/plots.py).
- [`api/main.py`](api/main.py) : API HTTP (`Starlette` + `Uvicorn` + `Pydantic`) exposant `GET /health` et `POST /predict`.
- [`app/streamlit_app.py`](app/streamlit_app.py) & [`app/requirements.txt`](app/requirements.txt) : interface web Streamlit consommant l'API via HTTP et ses dépendances allégées pour *Streamlit Community Cloud*.
- [`notebooks/diabete_mlp.ipynb`](notebooks/diabete_mlp.ipynb) : cahier d'expérimentation reproductible (audit des variables, phases 1–3, multi-graines, référence linéaire, test final, ablation, permutation groupée, inférence de référence).
- [`models/`](models/) : artefacts sauvegardés — `diabetes_mlp.pt` (poids), `model_meta.json` (architecture & seuil), `preprocessor.json` (paramètres & ordre des 15 colonnes), `interpretation.json`.
- [`tests/`](tests/) & [`pyproject.toml`](pyproject.toml) : suite de tests (`pytest`) et configuration `mypy --strict`.
- [`Dockerfile`](Dockerfile), [`.dockerignore`](.dockerignore), [`requirements.txt`](requirements.txt), [`requirements-api.txt`](requirements-api.txt), [`.env.example`](.env.example).
- [`data/`](data/) : jeu de données source (`diabetes_prediction_dataset.csv`).

---

## Démarrage rapide

1. **Configurer l'environnement (obligatoire, *fail-fast*) et installer les dépendances** :
   ```bash
   cp .env.example .env
   pip install -r requirements.txt
   ```
2. **Vérifier les tests et le typage strict** :
   ```bash
   pytest -q
   mypy src api app tests
   ```
3. **Reproduire l'entraînement et les artefacts** : exécuter toutes les cellules de [`notebooks/diabete_mlp.ipynb`](notebooks/diabete_mlp.ipynb).
4. **Lancer en local** (API sur `:8000` puis interface Streamlit sur `:8501`) :
   ```bash
   PYTHONPATH=src:. uvicorn api.main:app --host 0.0.0.0 --port 8000
   PYTHONPATH=src streamlit run app/streamlit_app.py
   ```
5. **Conteneuriser et tester** : voir [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).
