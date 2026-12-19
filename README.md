# CipherVerse-AI

AI-Powered Unified Cryptography and Encryption Platform.

CipherVerse AI is a full-stack web application built with a **React + Vite** frontend and a **Python Flask** backend.

## Tech Stack

- **Frontend:** React, Vite
- **Backend:** Python, Flask
- **Version Control:** Git & GitHub

## Getting Started

> This repository is freshly initialized. Add your frontend and backend project directories (for example, `frontend/` and `backend/`) and update the commands below to match your layout.

### Prerequisites

- Node.js & npm (for the React + Vite frontend)
- Python 3.10+ & pip (for the Flask backend)
- Git

### Environment Variables

Keep all API keys, secrets, and local configuration inside `.env` files. These files are excluded by `.gitignore` and must never be committed to GitHub.

Use `.env.example` files containing placeholder names (without real values) to document required configuration.

### Frontend Setup (React + Vite)

```bash
cd frontend
npm install
npm run dev
```

### Backend Setup (Python Flask)

```bash
cd backend
python -m venv .venv
# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# macOS / Linux:
# source .venv/bin/activate
pip install -r requirements.txt
flask run
```

## Security Notes

- Never commit `.env` files, API keys, certificates, or credentials.
- Store sensitive values in environment variables locally and in your deployment platform's secret manager.
