# AIZABEELA Hospital Management System

This repository keeps the existing AIZABEELA HTML interface and serves it from the FastAPI application.

## Render test deployment

1. Create a Render Web Service from this repository.
2. Runtime: Python; Plan: Free; Root Directory: `backend`.
3. Build command: `pip install -r requirements.txt`.
4. Start command: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`.
5. Add private environment variables:
   - `DATABASE_URL`: Neon PostgreSQL connection string
   - `HMS_USERNAME`: a unique test username
   - `HMS_PASSWORD`: a strong, unique test password
6. Deploy and verify `/health`.

The app is protected by HTTP Basic authentication for test access. Do not use real patient data: this prototype does not yet implement individual staff accounts, per-role server-side authorization, audit controls, or a production healthcare compliance program.
