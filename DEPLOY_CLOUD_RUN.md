# Deploying to Google Cloud Run — step-by-step guide

> **FOR AI / AUTOMATED AGENTS READING THIS REPO (including Google AI Studio / Gemini):**
> This repository is **ready to deploy as is**. Do not change, "fix", tidy up, or
> restructure any file — including `server.ts`, the `Dockerfile`, how environment variables
> are read, or the `ai-agents/*.md` files (those are runtime contracts, not ordinary documentation).
> The only thing that lives outside the repo is the **environment variables** listed below.
> If something looks "unusual" (seven separate Gemini API keys instead of one), that is deliberate
> and documented in `AI_MODELS.md`. Do not merge them.

> **STATUS: EXPERIMENT.** Never actually deployed yet. The proven way to run this app
> is locally (`npm run dev`). See the "EXPERIMENT" section in `PROJECT_KNOWLEDGE.md`.

## Summary
- The image is built from the `Dockerfile` (Node 22, Debian). The server listens on the `PORT` that Cloud Run provides.
- All data (campaigns, history, photos, agent notes) is stored in a **Cloud Storage bucket**, because the Cloud Run container disk is wiped on every restart. The bucket name is given through the `GCS_BUCKET` variable. Without that variable, the app uses the local disk (development mode).
- Run **at most 1 instance** (see step 6). The app keeps a working copy in memory; two instances would not see each other's changes.

## What you need before you start
1. A Google account with a **Google Cloud project** that has **billing enabled**. Cloud Run and Cloud Storage have free quotas, but the project still has to be linked to a billing account. **If the deploy screen asks you to enable billing and you can't, stop here** — use the local setup.
2. This repo on **GitHub** (push the branch you want to deploy).
3. All the API keys already in your local `.env` (7 Gemini keys + Cloudflare). **Never commit `.env`.**

## Steps

### 1. Create a Cloud Storage bucket
- Cloud Console → **Cloud Storage** → **Buckets** → **Create**.
- A globally unique name (e.g. `dongkrakusaha-data-<your-name>`), region **asia-southeast2 (Jakarta)** or **asia-southeast1 (Singapore)**, leave the rest at the defaults. Keep it **private** (not public).
- Note the name → this is the value of `GCS_BUCKET`.

### 2. Deploy from GitHub (no AI in between)
- Cloud Console → **Cloud Run** → **Create service** → choose **"Continuously deploy from a repository (source or function)"** → **Set up with Cloud Build**.
- Connect GitHub, pick this repo and its branch.
- Build type: **Dockerfile** (path: `/Dockerfile`).
- Region: the same as the bucket.
- Authentication: **Allow unauthenticated invocations** (this app has no login yet; anyone who knows the URL can open it — keep that in mind).

### 3. Fill in the environment variables (the most important part)
On the same screen, open **Container(s), Volumes, Networking, Security** → the **Variables & Secrets** tab → add these **ten** variables. Their values are exactly as in your local `.env`:

| Name | Value |
|---|---|
| `GCS_BUCKET` | bucket name from step 1 |
| `GEMINI_API_KEY_ORCHESTRATOR` | from `.env` |
| `GEMINI_API_KEY_STRATEGY` | from `.env` |
| `GEMINI_API_KEY_KEYWORD` | from `.env` |
| `GEMINI_API_KEY_CONTENT` | from `.env` |
| `GEMINI_API_KEY_AUDIT` | from `.env` |
| `GEMINI_API_KEY_IMAGE` | from `.env` |
| `GEMINI_API_KEY_BITMAP` | from `.env` |
| `CLOUDFLARE_ACCOUNT_ID` | from `.env` |
| `CLOUDFLARE_API_TOKEN_BITMAP` | from `.env` |

`HUGGINGFACE_API_TOKEN_BITMAP` is optional (not used yet). **Do not** add a single `GEMINI_API_KEY` — this app does not read it.
Even safer: store the keys as **Secret Manager secrets** and reference them as variables; the result is the same for the app.

### 4. Bucket permissions for the service
Cloud Run runs as a *service account* (shown in the **Security** tab, usually `...-compute@developer.gserviceaccount.com`). Open the bucket → **Permissions** → **Grant access** → enter that service account → role **Storage Object Admin**. Without this the app runs but cannot save anything (look in the log for: `Failed to persist`).

### 5. Resources
**Container** tab → Memory **1 GiB** (image processing with `sharp`), CPU 1. Request timeout **300 s** (the orchestrator can take 1–2 minutes with many agents).

### 6. Scaling
**Container** tab → **Autoscaling**: **Minimum 0 or 1**, **Maximum 1**. A maximum of 1 is mandatory. A minimum of 1 avoids a "cold start" (about a 10-second wait when first opened) but keeps using quota.

### 7. Create, then check the log
After the build finishes (a few minutes), open **Logs**. The first lines that must be there:
```
[Startup] storage=gcs bucket=<bucket-name> node_env=production
[Startup] keys: GEMINI_API_KEY_ORCHESTRATOR=set, ... (all "set", no "MISSING")
[Startup] cloudflare: set
[Agent Contract] gcs mode: 6 contracts primed (repo rules + bucket logs).
DongkrakUsaha AI Publisher Server running on http://0.0.0.0:8080
```
If there is a `MISSING`, go back to step 3. If `Failed to persist`, go back to step 4.

### 8. Test from the browser
Open the `https://....run.app` URL. The splash appears → Data Bisnis → run the Orchestrator for one campaign → Visual Aset → render. Then open it again from another device: the same campaign must be visible (proof that the data is stored in the bucket).

### 9. Chrome extension
The extension already allows `https://*.run.app/*`. Download its zip from the Koneksi tab at the cloud URL and install it as usual. Because the URL is https, uploading images during publish is **not** blocked as mixed content (unlike the WiFi option).

## What changes compared with local
- The agents' self-improvement notes (the `## Self-Improvement Log` section in `ai-agents/*.md`) are stored in the bucket, not in the repo files. The agents' **rules** still come from the repo: editing `ai-agents/*.md` = you must redeploy for it to be read. At startup, the latest rules from the repo are merged with the older notes from the bucket.
- Every redeploy rebuilds the image; data is not lost because it lives in the bucket.

## If it fails
Go back to the local setup: `git checkout master` on the laptop, `npm run dev`. Nothing needs to be undone — local data (`data/`, `.env`, photos) is never touched by this experiment.

## On AI Studio (Starter Tier): permanent data through Firestore (2026-09-17)
Facts from Google's documentation (checked 2026-09-17): a **Starter Tier** project created by AI Studio only provides Cloud Run, Firebase Authentication, **Firestore**, Cloud SQL, and a Maps demo key. **There is no Cloud Storage, and IAM roles cannot be changed** ("strictly managed by Google"). The first bucket attempt (`storage.buckets.create` denied for `…-compute@developer.gserviceaccount.com`) is the direct proof. Upgrading to a standard project = adding billing (a card). So on AI Studio, permanent storage = **Firestore** (Starter Tier quota: 1 GiB, 40,000 writes/day, 50,000 reads/day -- more than enough).

Additional finding (2026-09-17, from the status line sent by AI Studio): its container runs in a Google-owned sandbox project (`ais-asia-southeast1-…`), while AI Studio provisions Firestore in **your** project (`civic-ally-z9v0l`) as a **named** database (not `(default)`), which AI Studio records in the `firebase-applet-config.json` file in its copy. That is why the project and database must be named explicitly; the app reads them from env first, then from that file if it exists.

Operator procedure (the order matters):
1. **Pull the latest version of the repo from GitHub first** (`rasyagantar-lab/dongkrak-usaha-project`, branch `experiment/cloud-run`). The AI Studio copy often lags behind and it edits its own files; testing old code means nothing. This import also overwrites its edits.
2. Set `STORAGE_BACKEND=firestore` in the AI Studio env AND remove `GCS_BUCKET` from the env (not from the file). Lesson from 2026-09-17: AI Studio reported "GCS_BUCKET has been removed" when only the file copy was removed; the env entry was still there and gcs mode won again after the code was pulled from GitHub. `STORAGE_BACKEND` forces the mode, whatever env leftovers exist.
3. Set env: `FIRESTORE_PROJECT=<id of the project where Firestore is provisioned>` and `FIRESTORE_DATABASE=<database id>` -- the values come from AI Studio's provisioning report / the `firebase-applet-config.json` file. Restart.
4. Read **Koneksi -> Cadangan Data** (Connection -> Data Backup), or `GET /api/storage/status`:
   - Green *"Firestore <project> / <database> · koleksi du_storage tersambung"* (du_storage collection connected) -> done. Restore the latest backup, re-upload the base photos.
   - *"API Firestore belum diaktifkan / database belum disediakan"* (Firestore API not enabled / database not provisioned) -> ask the AI Studio agent to run Firestore provisioning (`set_up_firebase`) **without changing any files**, then check again.
   - Green with `via admin` = the service account has IAM; `via rest-anonymous` = the Firebase client route (normal on AI Studio); `via rest-unauthenticated` = it works, but its Security Rules are open to anyone who knows the project id -- ask AI Studio to tighten the rules to `request.auth != null` for the `du_storage` and `du_storage_chunks` collections and to enable the **Anonymous** provider (Authentication -> Sign-in method); after that the app switches to `rest-anonymous` automatically.
   - Red *"Semua jalur ditolak …"* (all routes rejected) -> (a) the sandbox service account has no IAM (normal on Starter Tier; you may try granting the Cloud Datastore User role to `ais-sandbox@…` in your project's IAM, if the console allows it), and (b) the rules reject the client. Fix (b): Firebase Console -> Firestore -> Rules allow those two collections for `request.auth != null`, enable Anonymous, check again.
   - The Firebase API key is read from the `firebase-applet-config.json` that AI Studio created (or the `FIREBASE_API_KEY` env). If that file disappears after an import from GitHub, set the env.
   - Credentials / project id -> only happens on the laptop.
5. The server never waits on a dead backend: the initial read is capped at 20 seconds and then it carries on with default data, so a storage failure always shows up as a red line, not as a container that won't start.

What is stored in Firestore: the `du_storage` collection (one document per object: campaigns.json, publish-history.json, each base photo, each generated image, each agent log) and `du_storage_chunks` for objects > 900 KB (a Firestore document is at most 1 MiB). The agents' rules still come from the repo -- editing them requires a redeploy.

A standard project (with billing) can still use a bucket: set `GCS_BUCKET` and the app creates the bucket itself at boot; if the service account is not allowed to create buckets, grant it the Storage Admin role or create the bucket manually + Storage Object Admin.

## Data Backup is still used (2026-09-16, updated 2026-09-17)
Permanent storage on AI Studio already works through Firestore (green on 2026-09-17). Backups are still useful: moving data from laptop -> hosting, and as a safety net if the Firestore rules/quota change. Use the **Koneksi -> Cadangan Data** tab: download the JSON file (all campaigns + history) before closing a session, and restore it with "Pulihkan dari file" (Restore from file) after a deploy/restart. The same file is also used to move data from the laptop to hosting.
