# AI Group Chat

Real-time group chat backed by **FastAPI** and **MySQL**, with JWT-based authentication, WebSocket delivery of new messages, and an optional assistant that calls any **OpenAI-compatible** LLM endpoint (for example, a local **llama.cpp** or **vLLM** server). The web client is implemented with HTML, CSS, and JavaScript. An **Android Trusted Web Activity** is included to package the deployed web app, and a separate **Streamlit** utility explores PDF-grounded chat with **LangChain**.

**Repository:** [github.com/angelaykang/ai-group-chat](https://github.com/angelaykang/ai-group-chat)

---

## Overview

This repository contains:

- **`groupchat_app_src/`** — The primary application: backend API, static frontend, database schema, and the Android TWA project. Refer to [`groupchat_app_src/README.md`](groupchat_app_src/README.md) for setup and runtime details.
- **`embedding/`** — An independent Streamlit application for PDF-based conversational search; configuration and usage are documented in that folder.

Large or machine-local artifacts (for example, LLM runtimes or model weights) are typically excluded from version control; see `.gitignore`.

---

## Prerequisites

- **MySQL** (compatible with the connection string in your environment file)
- **Python 3.10+** with `pip`
- **Android Studio** (only if you intend to build the TWA client)

---

## Getting started (web application)

1. Ensure MySQL is running and initialize the database using the scripts under `groupchat_app_src/sql`, or an equivalent setup.
2. Create a virtual environment in `groupchat_app_src/backend`, install dependencies from `requirements.txt`, and activate the environment.
3. Copy `groupchat_app_src/.env.example` to `groupchat_app_src/.env` and configure database credentials, JWT settings, and—if used—LLM endpoint variables.
4. From `groupchat_app_src/backend`, start the server with `uvicorn app:app --host 0.0.0.0 --port 8000`, then open `http://localhost:8000` in a browser.

When an LLM service is configured, user messages that contain a question mark can elicit an automated reply from the assistant.

---

## Android client

Import `groupchat_app_src/twa_android_src` into Android Studio. Configure the application to load your production HTTPS URL, and publish the Digital Asset Links metadata required for a verified Trusted Web Activity (see the `.well-known` assets under the web frontend).

---

## PDF chat utility

The `embedding/` directory holds a standalone Streamlit app. Install its dependencies and run it according to the instructions in that directory’s readme file.

