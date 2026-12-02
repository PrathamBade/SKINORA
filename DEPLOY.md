# SKINORA Free Deployment Guide

Recommended **$0** deployment (no credit card required):
- **Frontend**: **Vercel** (or Cloudflare Pages / Netlify)
- **Backend**: **Hugging Face Spaces** (Docker SDK, CPU Basic — 2 vCPU, 16 GB RAM free)

---

## 1. Host the Model Checkpoint (`acne_resnet50.pth`)

`backend/models/acne_resnet50.pth` (~90 MB) is excluded from Git by `.gitignore`. You have two options:

- **Option A (Recommended): Upload to a Hugging Face Model repo**
  1. Create a public (or private) Hugging Face Model repository (e.g., `<your-hf-user>/skinora-acne-resnet50`).
  2. Upload `backend/models/acne_resnet50.pth`.
  3. Copy its direct download URL:
     `https://huggingface.co/<your-hf-user>/skinora-acne-resnet50/resolve/main/acne_resnet50.pth`
  4. You will set this as `ACNE_MODEL_URL` in your Space environment variables.

- **Option B: Upload directly into your Hugging Face Space** via Git LFS (`backend/models/acne_resnet50.pth`).

---

## 2. Deploy the Backend to Hugging Face Spaces (Free)

1. Go to [huggingface.co/spaces](https://huggingface.co/spaces) → **Create new Space**.
2. Choose:
   - **Space SDK**: `Docker` (Blank)
   - **Space Hardware**: `CPU basic · 2 vCPU · 16 GB · FREE`
3. Clone the Space locally and copy the backend deployment files into it (PowerShell):
   ```powershell
   git clone https://huggingface.co/spaces/<your-hf-user>/<space-name> hf-space
   Copy-Item backend hf-space\backend -Recurse
   Copy-Item backend\Dockerfile hf-space\Dockerfile
   Copy-Item .dockerignore hf-space\.dockerignore
   cd hf-space
   git add .
   git commit -m "Deploy Skinora backend"
   git push
   ```
   *(Make sure `hf-space\README.md` keeps its top YAML frontmatter with `sdk: docker` and `app_port: 7860`.)*
4. Under Space **Settings → Variables and secrets**, configure:
   - `ACNE_MODEL_URL` = `https://huggingface.co/<your-hf-user>/skinora-acne-resnet50/resolve/main/acne_resnet50.pth`
   - `ALLOWED_ORIGINS` = `https://<your-vercel-app>.vercel.app`
   - *(Optional, to also allow Vercel preview URLs)* `ALLOWED_ORIGIN_REGEX` = `https://.*\.vercel\.app`
5. Once running, verify `https://<your-hf-user>-<space-name>.hf.space/api/health`.

---

## 3. Deploy the Frontend to Vercel (Free)

1. Import `PrathamBade/SKINORA` in [vercel.com/new](https://vercel.com/new).
2. Configure build settings:
   - **Root Directory**: `frontend`
   - **Framework Preset**: `Vite`
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
3. Add Environment Variable:
   - `VITE_API_URL` = `https://<your-hf-user>-<space-name>.hf.space`
4. Deploy and copy your `.vercel.app` URL back into your HF Space's `ALLOWED_ORIGINS` variable.

> **Note on HF Spaces Free Tier**: Spaces sleep after 48 hours of inactivity (first load after sleeping takes ~20–30s), and local SQLite (`skinora.db`) resets whenever the Space restarts or rebuilds.
