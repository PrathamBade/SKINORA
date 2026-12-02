# SKINORA Deployment Guide — Google Cloud Run + Firebase Hosting

Deploy the **FastAPI + CPU PyTorch (ResNet50)** backend on **Google Cloud Run** and the **React + Vite** frontend on **Firebase Hosting** (or Vercel).

---

## Prerequisites

1. Install and initialize the [Google Cloud CLI](https://cloud.google.com/sdk/docs/install) and [Firebase CLI](https://firebase.google.com/docs/cli) (`npm i -g firebase-tools`).
2. Authenticate and set your project:
   ```bash
   gcloud auth login
   gcloud config set project YOUR_GCP_PROJECT_ID
   gcloud services enable run.googleapis.com cloudbuild.googleapis.com artifactregistry.googleapis.com
   ```
3. Ensure `backend/models/acne_resnet50.pth` (~90 MB) exists locally before running `--source .` (both `backend/.dockerignore` and `backend/.gcloudignore` keep this checkpoint while excluding unused experiment `.pth` files).

---

## 1. Deploy Backend to Google Cloud Run

From the `backend/` directory:

```bash
cd backend
gcloud run deploy skinora-api \
  --source . \
  --region asia-south1 \
  --memory 2Gi \
  --cpu 1 \
  --cpu-boost \
  --min-instances 0 \
  --allow-unauthenticated
```

Copy the deployed HTTPS service URL printed at the end (e.g., `https://skinora-api-xxxxxx-el.a.run.app`).

---

## 2. Build & Deploy Frontend (Firebase Hosting)

From the `frontend/` directory, build with `VITE_API_URL` pointing to your live Cloud Run URL and deploy:

### Bash / macOS / Linux
```bash
cd frontend
npm install
VITE_API_URL=https://skinora-api-xxxxxx-el.a.run.app npm run build
firebase login
firebase init hosting   # select your Firebase project; keep public="dist", rewrite=Yes (already in firebase.json)
firebase deploy --only hosting
```

### Windows PowerShell
```powershell
cd frontend
npm install
$env:VITE_API_URL = "https://skinora-api-xxxxxx-el.a.run.app"
npm run build
firebase login
firebase deploy --only hosting
```

*(Or import `frontend/` into Vercel with `VITE_API_URL` set to your Cloud Run URL.)*

Copy your deployed frontend HTTPS origin (e.g., `https://YOUR_PROJECT.web.app` or `https://YOUR_PROJECT.firebaseapp.com`).

---

## 3. Configure CORS on Cloud Run

Allow your live frontend origin(s) in FastAPI CORS:

```bash
gcloud run services update skinora-api \
  --region asia-south1 \
  --update-env-vars "ALLOWED_ORIGINS=https://YOUR_PROJECT.web.app,https://YOUR_PROJECT.firebaseapp.com"
```

---

## 4. Smoke-Test the Live Deployment

Replace `<CLOUD_RUN_URL>` with your deployed service URL:

```bash
# 1. Verify API health & ResNet50 model readiness
curl -fsS https://<CLOUD_RUN_URL>/api/health

# 2. Verify E4 evaluation dashboard endpoint
curl -fsS https://<CLOUD_RUN_URL>/api/model-evaluation

# 3. Smoke-test questionnaire + optional photo prediction endpoint
curl -fsS -X POST https://<CLOUD_RUN_URL>/api/analyze \
  -F "skin_type=Combination" \
  -F "age_range=18–25" \
  -F 'concerns=["Acne & blemishes"]' \
  -F "sensitivity=Sometimes" \
  -F "severity=2" \
  -F "photo=@/path/to/sample.jpg"
```

> **Note on SQLite (`skinora.db`)**: Cloud Run instances have an ephemeral filesystem, so assessments saved in SQLite persist while an instance is warm and reset on scale-to-zero or new revisions. For permanent storage across restarts, migrate SQLite calls in `backend/app/main.py` to Cloud SQL / Postgres.
