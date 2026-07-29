# Deploy Guide — Static Site on Render (under 5 minutes)

This is a plain static HTML/CSS/JS site. No build step, no backend, no database.

## Option A: Native Render Static Site (fastest, recommended)

1. Push this repo to GitHub/GitLab.
2. Go to https://dashboard.render.com → **New** → **Static Site**.
3. Connect your repo and use these settings (also defined in `render.yaml`):
   - **Build Command:** (leave empty or `echo 'no build needed'`)
   - **Publish Directory:** `.`
4. Click **Create Static Site**. Done — Render gives you a live URL in ~1 minute.

If you use Render's **Blueprint** feature instead:

```bash
# 1. Commit and push the render.yaml already included in this repo
git push origin main

# 2. In Render Dashboard: New -> Blueprint -> select this repo
#    Render will read render.yaml automatically and provision the service.
```

## Option B: Docker-based deploy (nginx container)

Use this if you want full control over headers/caching via the included `Dockerfile` + `nginx.conf`.

### 1. Build and run locally to verify

```bash
docker build -t static-site:1.0.0 .
docker run -d -p 8080:8080 --name static-site static-site:1.0.0
curl http://localhost:8080/healthz   # should return "ok"
```

### 2. Or run via docker-compose

```bash
docker compose up -d --build
```

### 3. Deploy to Render as a Docker web service

1. In `render.yaml`, uncomment the "ALTERNATIVE" Docker-based service block and remove/comment the static block above it.
2. In Render Dashboard → **New** → **Web Service** → connect repo → Render detects `Dockerfile` automatically.
3. Set **Health Check Path** to `/healthz`.
4. Click **Create Web Service**.

## Setting up CI/CD (GitHub Actions → Render)

1. In Render Dashboard, open your service → **Settings** → **Deploy Hook** → copy the URL.
2. In GitHub repo → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**:
   - Name: `RENDER_DEPLOY_HOOK_URL`
   - Value: (paste the deploy hook URL)
3. Push to `main` — the workflow in `.github/workflows/deploy.yml` will validate, smoke-test, and trigger deploy automatically.

## Local quick-check (no Docker required)

```bash
# Just open the file directly, or serve with any static server, e.g.:
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Rollback

Render keeps previous deploys — go to **Dashboard → your service → Deploys** and click **Rollback** on any prior successful deploy.