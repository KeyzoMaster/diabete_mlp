# Déploiement, conteneurisation Docker et vérification

Ce document décrit la configuration d'environnement, la conteneurisation de l'API d'inférence, sa mise en ligne avec l'interface web Streamlit, ainsi que les points de contrôle de cohérence.

---

## 1. Configuration par environnement (*fail-fast*)

Le projet charge sa configuration depuis `.env` (ou depuis les variables d'environnement du conteneur) sans valeurs par défaut silencieuses. Avant tout lancement local, copier le modèle fourni :

```bash
cp .env.example .env
```

Les variables sont regroupées par composant ([`src/diabete_mlp/config.py`](../src/diabete_mlp/config.py)) :
- **API (`APIConfig`)** : `DIABETE_MODELS_DIR`, `DIABETE_WEIGHTS_FILENAME`, `DIABETE_META_FILENAME`, `DIABETE_PREPROCESSOR_FILENAME`, `DIABETE_INTERPRETATION_FILENAME`.
- **Client Streamlit (`ClientConfig`)** : `DIABETE_API_URL`, `DIABETE_API_TIMEOUT`.
- **Entraînement (`ProjectConfig`)** : `DIABETE_RANDOM_STATE`, `DIABETE_DATA_PATH`, ratios de partitionnement (`DIABETE_TRAIN_RATIO`, `DIABETE_VAL_RATIO`, `DIABETE_TEST_RATIO`) et hyperparamètres (`DIABETE_BATCH_SIZE`, `DIABETE_MAX_EPOCHS`, `DIABETE_LEARNING_RATE`, `DIABETE_WEIGHT_DECAY`, `DIABETE_PATIENCE`, `DIABETE_MIN_RECALL`).

---

## 2. Conteneurisation Docker de l'API (CPU-only)

L'image définie dans [`Dockerfile`](../Dockerfile) repose sur `python:3.13-slim`, installe uniquement [`requirements-api.txt`](../requirements-api.txt) (PyTorch CPU-only, NumPy, Starlette, Uvicorn, Pydantic, python-dotenv), exclut données brutes, caches et tests via [`.dockerignore`](../.dockerignore), et s'exécute sous l'utilisateur non privilégié `appuser` sur le port `8000`.

### Construction et lancement local
```bash
docker build -t diabete-mlp-api .
docker run --rm -p 8000:8000 diabete-mlp-api
```

---

## 3. Exposition publique et interface Streamlit

1. **Exposer l'API conteneurisée** via un tunnel `ngrok` (`ngrok http 8000`), un VPS ou une plateforme *cloud*.
2. **Connecter l'interface Streamlit** ([`app/streamlit_app.py`](../app/streamlit_app.py)) à l'URL de l'API :
   ```bash
   DIABETE_API_URL=https://<url-api> PYTHONPATH=src streamlit run app/streamlit_app.py
   ```
   *(Pour un déploiement sur Streamlit Community Cloud, [`app/requirements.txt`](../app/requirements.txt) fournit les dépendances allégées sans PyTorch ni Uvicorn.)*

---

## 4. Points d'accès de l'API et cohérence

- **`GET /health`** : retourne l'état du service (`"status": "ok"`), le seuil calibré et les métriques de référence sur Test.
- **`POST /predict`** : valide le profil patient JSON via Pydantic (`HTTP 422` si hors bornes) et retourne `prediction`, `label`, `probability`, `threshold` et `zscores`.
- **Cohérence Notebook ↔ API** : l'API et [`notebooks/diabete_mlp.ipynb`](../notebooks/diabete_mlp.ipynb) partagent exactement [`transform_inputs`](../src/diabete_mlp/preprocessing.py), [`predict_probabilities`](../src/diabete_mlp/model.py) et [`models/`](../models/), garantissant une probabilité identique (`|p_notebook - p_API| < 10⁻⁶`).
