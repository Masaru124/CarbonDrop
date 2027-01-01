# CarbonDrop

Receipt-to-carbon analytics and budgeting application pairing a **FastAPI** OCR backend with a **React + Vite** frontend.

## How It Works
1. Upload a receipt or invoice image from the web client.
2. Backend extracts text and line items using **OpenCV** (`4.12`) and **PyTesseract** (`0.3.13`).
3. **RapidFuzz** fuzzy-matches extracted items against the **Agribalyse 3.1** emission factor dataset.
4. Persists records in **PostgreSQL** (SQLAlchemy + JWT/bcrypt auth) and runs carbon budgeting, forecasting, and what-if simulations.

## Stack
- **Backend:** Python, FastAPI, SQLAlchemy, PostgreSQL (`psycopg2-binary`), OpenCV, PyTesseract, RapidFuzz, Pandas, NumPy
- **Frontend:** React, Vite (`VITE_API_URL=http://localhost:8000`)

## Setup
```bash
# Backend
cd backend
pip install -r requirements.txt
# Configure DATABASE_URL and JWT secrets in backend/.env (never commit .env)
uvicorn app.main:app --reload --port 8000

# Frontend
cd ../app
npm install
npm run dev
```

*(Note: sample/local SQLite databases are intentionally excluded from version control.)*
