## Prerequisites

- Node.js 18+
- Python 3.11+
- MySQL 8 or MariaDB 10.6+

## 1. Database

```bash
mysql -u root -p < database/schema.sql
```

Apply the repository migration files in the documented order, then generate/load seed data:

```bash
python3 database/gen_seed.py
mysql -u root -p iconic_estates_india < database/seed.sql
```

## 2. Node API

```bash
cd backend-node
cp .env.example .env
npm install
npm run dev
```

API default: `http://localhost:5000`

Health check: `GET /health`

## 3. Python analytics

```bash
cd backend-python
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Analytics default: `http://localhost:8000`

Docs: `http://localhost:8000/docs`

## 4. Frontend

```bash
cd frontend
npm install
npm start
```

Frontend default: `http://localhost:3000`

The CRA proxy sends `/api/*` requests to the Node API.
