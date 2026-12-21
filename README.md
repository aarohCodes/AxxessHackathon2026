# MaternalGuard

A clinical decision-support prototype for the weeks after birth. A clinician enters patient details and gets a risk score for five postpartum complications, with the factors that drove each score.

**Award winner, Axxess Hackathon 2026.**

More than 80% of pregnancy-related deaths in the U.S. are preventable, [according to the CDC](https://archive.cdc.gov/www_cdc_gov/maternal-mortality/php/data-research/index.html). MaternalGuard explores how explainable machine learning could help clinicians spot risk earlier.

> **Research prototype. Not for clinical use.** The models are trained on synthetic patients and have not been clinically validated.

## What it does

It scores five conditions: postpartum hemorrhage, postpartum preeclampsia, postpartum sepsis, peripartum cardiomyopathy and postpartum depression.

For each one it shows:

- **A risk score** from 0 to 100%, with a level: low, moderate, high or critical.
- **The top contributing factors**, from SHAP values, with a short clinical explanation.
- **Suggested next steps** that change with the risk level.

It also combines the factors across all five conditions, so the biggest overall drivers stand out.

## How it works

```
Next.js form  -->  FastAPI /api/predict  -->  five XGBoost models  -->  SHAP explanations
```

- **Data:** 10,000 synthetic patients with 45 features covering demographics, vitals, labs, history and delivery (`backend/ml/synthetic_data.py`).
- **Models:** one XGBoost classifier per condition, weighted for how rare it is (`backend/ml/train_model.py`).
- **Privacy:** there is no database, and the API does not store what you enter.

**Stack:** Next.js 14, TypeScript, Tailwind CSS, Recharts, FastAPI, XGBoost, SHAP, scikit-learn

## Run it

You need Python 3.11 and Node.js 18+. The trained models are included.

Backend, on port 8000:

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Frontend, on port 3000, in a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:3000. Sign-in is a demo: any email and password will do.

To retrain the models and print their test scores, run `python ml/train_model.py` from `backend/`.

## What it would need next

Training on real, de-identified patient data, followed by clinical validation.
