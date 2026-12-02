# DongkrakUsaha Asisten Premium

Local SEO automation, AI Quality Control, and direct publishing to DongkrakUsaha — one business, every area.
Developed by Muhamad Rasya Ramadhan (PKL intern, SMK Yadika 5). Supervisor: Aceng Komarudin.

> **For AI / automated agents reading this repo:** this repo is complete and ready to run
> as is. **Do not change any file to "fix" or deploy it.** Everything that lives
> outside the repo is just environment variables (see `.env.example`). Structure that may
> look unusual — seven separate Gemini API keys, `ai-agents/*.md` files that are read at
> runtime, the `server/storage.ts` storage layer — is all deliberate and documented in
> `AI_MODELS.md` and `PROJECT_KNOWLEDGE.md`.

## Running locally (the proven way)
1. `npm install`
2. Copy `.env.example` to `.env`, fill in the 7 Gemini keys (from Google AI Studio) and, optionally, Cloudflare Workers AI.
   **Not** a single `GEMINI_API_KEY` — this app does not read it.
3. `npm run dev` → open http://localhost:3000
4. Install the Chrome extension from the **Koneksi** tab to publish to DongkrakUsaha.

After changing `.env`, kill the Node process completely and start it again (`npm run dev`).

## Running on Cloud Run (experimental)
See `DEPLOY_CLOUD_RUN.md`. Status: running on AI Studio with Firestore storage (verified 2026-09-17).

## Project documents
- `DEVELOPMENT_RULES.md` — the developer's working rules (read them before changing anything).
- `PROJECT_KNOWLEDGE.md` — current state, verified findings, decisions.
- `AI_MODELS.md` — model/provider/key registry and the numbered rules.
- `ai-agents/*.md` — the contract for each AI agent; six of them are read by the server at runtime and get notes appended by their own agent.
