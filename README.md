# DocLens AI — Notebook-style document Q&A

## Live demos

- [Railway](https://doclens-production-6a6e1a01.up.railway.app) — latest independent build succeeded.
- [Render](https://madhu-doclens-ai-v2.onrender.com) — configured independent service; check build status before use.


Independent portfolio codebase. Original responsive HTML/CSS/JavaScript interface with sidebar, dashboard metrics, loading states, subtle motion and reduced-motion support.

## Stack
Python FastAPI · pypdf · scikit-learn · optional FAISS

## Version 2 features
PDF upload, sample source, TF-IDF/FAISS retrieval, page evidence, session question history, saved notes and export.

## Design comparison
Reference: [Notebook source-grounded chat and saved notes](https://support.google.com/gemininotebook/answer/16179559). Original academic demo; no proprietary frontend source or branding is copied.

## Limitations
Multi-document notebooks, OCR, semantic embeddings, account sync and hosted LLM generation are not implemented/verified. Use fictional data only.

## Run locally
```sh
pip install -r requirements.txt
uvicorn app:app --host 127.0.0.1 --port 8080
```
Open http://localhost:8080. API docs: /docs.

## Configuration
LLM_API_KEY, LLM_MODEL, LLM_ACCESS_TOKEN and optional LLM_BASE_URL are private server variables. Never commit credentials.

## Deployment
Build Dockerfile with root directory blank; health check /health. See VALIDATION.md.
