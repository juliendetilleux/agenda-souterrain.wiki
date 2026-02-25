# Installation & Setup

## Prerequisites

- **Python 3.12+**
- **Node.js 22+** with npm
- **PostgreSQL 15+**
- **Git**

---

## Quick Start (Docker)

The fastest way to get started is with Docker Compose:

```bash
git clone https://github.com/juliendetilleux/agenda-souterrain.git
cd agenda-souterrain
docker-compose up -d
```

This starts:
- **PostgreSQL** on port `5432`
- **Backend API** on port `8000`
- **LibreTranslate** on port `5000`

Then start the frontend:

```bash
cd frontend
npm install
npm run dev
```

Frontend runs at `http://localhost:5173`.

---

## Manual Setup

### 1. Database

```bash
# Create PostgreSQL database
createdb agenda_db
```

### 2. Backend

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
# or: venv\Scripts\activate  # Windows

# Install dependencies
pip install -r requirements.txt

# Configure environment variables (see Environment Variables page)
cp .env.example .env  # Edit with your values

# Run database migrations
alembic upgrade head

# Start the server
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

### 3. Frontend

```bash
cd frontend

# Install dependencies
npm install

# Configure environment
echo "VITE_API_URL=http://localhost:8000/v1" > .env.local

# Start dev server
npm run dev
```

---

## First Steps

1. Set `ADMIN_EMAIL` environment variable to your email address
2. Register an account with that email at `/register`
3. You are now the **superadmin** and can create calendars at `/new`
4. Verify your email (check inbox or server logs)
