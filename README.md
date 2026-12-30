# SkinWise AI

**An AI-Powered Skin Analysis and Personalized Skincare Recommendation System**

SkinWise AI is an end-to-end Data Science, Machine Learning, Computer Vision, and Streamlit decision-support application designed to help users understand visible skin characteristics, explore evidence-informed skincare ingredients, and discover verified Pakistani skincare products (in PKR) tailored to their skin type, concerns, budget, and ingredient sensitivities.

## Key Principles

1. **Scientific Integrity:** Genuine Pakistani product data (`145` cleaned facial products across `9` official brand stores), real dermatological references (AAD, DermNet NZ, PubMed/NCBI), and honest ML/CV evaluation metrics—zero fabricated labels or prices.
2. **Non-Diagnostic Disclaimer:** SkinWise AI provides skincare decision support and visual observations—not medical diagnoses or clinical treatment.
3. **Safety First:** Confirmed ingredient sensitivities, allergies, and PKR budget caps strictly override similarity scores.
4. **Privacy by Design:** Facial images require explicit consent, are validated and analyzed strictly in memory, and are never stored on disk or exposed publicly.

## Project Structure

- `app.py` — Streamlit application entry point (`Welcome → Assessment Method → Image/Manual → Skin Report → Recommendations → Routine → Product Explorer → Optional Saved Products & Account`).
- `config/settings.py` — Centralized paths, environment variables, supported options, and ranking weights.
- `data/` — Raw and cleaned datasets (`products_cleaned.csv`, `ingredients.csv`, `concern_mapping.csv`).
- `notebooks/` — Sequential Data Science notebooks (`01` collection through `07` model evaluation).
- `models/` — Lightweight deployment artifacts (`acne_observer.pt` `8.72 MB`, `feature_pipeline.joblib`, `knn_similar_products.joblib`).
- `src/` — Preprocessing, feature engineering, CV validation/inference, recommendation engine, routine generator, database, auth, and user isolation services.
- `pages/` & `components/` — Modular Streamlit pages and reusable UI components.
- `database/` — Normalized 10-table SQLAlchemy schema (`schema.py`) and idempotent seeder (`init_db.py`).
- `tests/` — Automated `pytest` suite (`35` passing tests).
- `docs/` — Dataset, model, architecture, testing, and reference documentation.

## Local Setup & Launch (Windows PowerShell, Python 3.11.9)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
python -m database.init_db
pytest -v
streamlit run app.py
```

## Deployment Instructions (Streamlit Community Cloud)

1. Push the repository to GitHub (ensure `.env` and `database/*.db` remain ignored via `.gitignore`, while `models/computer_vision/acne_observer.pt` and `models/recommendation/*` are included).
2. In Streamlit Community Cloud, create a new app pointing to `app.py` with **Python 3.11**.
3. `requirements.txt` pins lean runtime packages + CPU-only PyTorch (`torch==2.6.0+cpu`), and `opencv-python-headless` avoids OS-level GUI library dependencies so cloud builds stay well inside the `1 GB` limit.
4. **Secrets & Persistent Database:** Add `SKINWISE_SECRET_KEY` and (recommended for production persistence across container restarts) a managed PostgreSQL `SKINWISE_DATABASE_URL` in Streamlit App Secrets. Without `SKINWISE_DATABASE_URL`, the app initializes a fresh local SQLite database automatically on startup.
