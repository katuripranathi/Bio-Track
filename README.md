# Biotrack Medical Assistant — Run & Development Guide

This README explains how to run the project locally, build the frontend, and optional Docker/Firebase deployment steps.

## Prerequisites
- Python 3.10 or newer
- pip
- Node.js + npm (only required to build Tailwind CSS)
- Tesseract OCR (required for OCR features) — install and ensure `tesseract` is on your PATH on Windows
- (Optional) Docker if you want to run the containerized image

## Quick local run (development)

1. Create and activate a virtual environment

Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Windows (cmd):

```cmd
python -m venv .venv
.venv\Scripts\activate
```

2. Upgrade pip and install Python dependencies

```powershell
.venv\Scripts\python -m pip install --upgrade pip
.venv\Scripts\python -m pip install -r backend/requirements.txt
```

3. Set environment variables (examples)

- `PORT` (optional) — defaults to `8080`
- `GOOGLE_APPLICATION_CREDENTIALS=backend/serviceAccountKey.json` or set `FIREBASE_CREDENTIALS` to the JSON string of the service account
- `DATABASE_URL` (optional) — defaults to `sqlite:///./medical_assistant.db`
- `ENCRYPTION_KEY` (optional) — base64 for `Fernet` to keep data portable across runs

You can put these in a `.env` file or set them in your shell before starting.

4. Start the backend (FastAPI)

```powershell
.venv\Scripts\python -m uvicorn backend.main:app --reload --host 0.0.0.0 --port 8080
```

Open http://localhost:8080 in your browser. The backend serves the static frontend files from `public/`.

To stop the server, press `Ctrl+C` in the terminal running `uvicorn`.

## Build frontend CSS (Tailwind)

If you want the Tailwind output CSS in `public/output.css`:

```bash
npm install
npm run build        # dev watch: builds and watches
npm run prod         # production build (minified)
```

## Docker (optional)

Build and run with Docker (Dockerfile at project root):

```bash
docker build -t biotrack .
docker run -p 8080:8080 biotrack
```

Notes: the Dockerfile copies `medical_assistant.db` into the image for demo persistence — edit the Dockerfile if you want a different behavior.

## Firebase Hosting (static frontend only)

`firebase.json` is configured to serve the `public/` folder. To deploy the static frontend:

1. Install Firebase CLI
2. Login and select project
3. `firebase deploy --only hosting`

Ensure your Firebase project is configured before deploying.

## Troubleshooting
- If `pip install -r backend/requirements.txt` fails with encoding issues, open `backend/requirements.txt` and ensure it's saved as UTF-8 (file was fixed during setup).
- If `uvicorn` is not found, ensure the virtualenv is active and packages installed inside it.
- For OCR errors, install Tesseract and add it to PATH. Windows installer and instructions: https://github.com/tesseract-ocr/tesseract
- To reset the demo database, delete `medical_assistant.db` in the project root and restart the server — the app will recreate default entries.

## Notes
- The backend is a FastAPI app located in `backend/` and served with `uvicorn`.
- Authentication uses Firebase Admin — provide `backend/serviceAccountKey.json` or set `FIREBASE_CREDENTIALS` env var to a JSON string for the service account.
- No source code changes are required to run the app locally.

If you want, I can also:
- Build the frontend CSS now (`npm install` + `npm run build`), or
- Create a small `run.sh` / Windows `.ps1` helper to start everything.
