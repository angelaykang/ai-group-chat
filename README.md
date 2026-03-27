# AI Group Chat

Real-time group chat backed by **FastAPI** and **MySQL**, with JWT authentication, WebSocket updates, and an optional assistant that calls any **OpenAI-compatible** LLM endpoint (for example, [llama.cpp](https://github.com/ggerganov/llama.cpp) or [vLLM](https://github.com/vllm-project/vllm)). The browser UI is HTML, CSS, and JavaScript served by the API. An **Android Trusted Web Activity** project is included to wrap your deployed HTTPS site.

**Repository:** [github.com/angelaykang/ai-group-chat](https://github.com/angelaykang/ai-group-chat)

---

## Contents

| Path | Description |
|------|-------------|
| `backend/` | FastAPI app — run with `uvicorn`. |
| `frontend/` | Static assets; includes `.well-known/assetlinks.json` for TWA verification. |
| `sql/` | MySQL schema. |
| `twa_android_src/` | Android Studio project for the Trusted Web Activity. |

Install and run a self-hosted LLM separately if you use the bot; configure `LLM_*` in `.env`.

---

## Prerequisites

- MySQL 8+
- Python 3.10+ and `pip`
- Android Studio (only if building the Android wrapper)

---

## Configuration

1. Create the database and user, or run `sql/schema.sql`.
2. Copy `.env.example` to `.env` in this directory and set `DATABASE_URL`, `JWT_SECRET`, and—if needed—`LLM_API_BASE`, `LLM_MODEL`, and `LLM_API_KEY`.

---

## Run the web app

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app:app --host 0.0.0.0 --port 8000
```

Open `http://localhost:8000`, register, and sign in. Messages that include a **question mark** can trigger an LLM reply when a compatible server is configured in `.env`.

---

## Android (Trusted Web Activity)

Open `twa_android_src` in Android Studio. Set `defaultUrl` in `app/src/main/res/values/strings.xml` to your deployed site. Host `frontend/.well-known/assetlinks.json` on your domain with the correct SHA-256 fingerprint for your signing key.

---

