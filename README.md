# StoryCare Backend (Starter)

GitHub-ready minimal backend for **StoryCare** using **Node + Express + OpenAI Assistants API**.

## Quick start

```bash
git clone <your-repo>
cd storycare-backend
cp .env.example .env   # fill OPENAI_API_KEY
npm i
npm run dev
# open http://localhost:8080/health
```

### Example calls

```bash
curl -X POST http://localhost:8080/api/plan   -H "Content-Type: application/json"   -d '{"projectTitle":"破曉 劇本","due":"2025-08-20","goals":"具體 deliverable，避免空話"}'
```

```bash
curl -X POST http://localhost:8080/api/log-mood   -H "Content-Type: application/json"   -d '{"score":7,"notes":"分心、卡稿"}'
```

## GitHub Actions

This repo ships a Node CI workflow: installs deps, runs lint and start build checks.

## Notes
- The Assistant is created at boot if `OPENAI_ASSISTANT_ID` is not set; its id is stored in `.assistant.json`.
- Replace `model: 'gpt-5'` with what you have access to.
