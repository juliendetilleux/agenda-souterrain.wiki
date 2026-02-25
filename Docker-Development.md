# Docker Development

## Services

The `docker-compose.yml` defines three services:

### PostgreSQL (`db`)
- Image: `postgres:15-alpine`
- Port: `5432`
- Database: `agenda_db`
- Health check: `pg_isready`
- Data persisted in `postgres_data` volume

### Backend (`backend`)
- Python 3.12 with FastAPI
- Port: `8000`
- Hot reload enabled (mounts `./backend` volume)
- Auto-runs migrations on startup: `alembic upgrade head`
- Upload directory mounted as volume

### LibreTranslate (`libretranslate`)
- Port: `5000`
- Languages: `fr,en,nl,de`
- Models cached in `lt_models` volume

---

## Commands

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f backend

# Restart backend after code changes
docker-compose restart backend

# Run migrations manually
docker-compose exec backend alembic upgrade head

# Create a new migration
docker-compose exec backend alembic revision --autogenerate -m "description"

# Stop all services
docker-compose down

# Stop and remove volumes (clean reset)
docker-compose down -v
```

---

## Backend Dockerfile

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN mkdir -p /app/uploads
RUN chmod +x start.sh
EXPOSE 8000
CMD ["./start.sh"]
```

The `start.sh` script runs migrations then starts uvicorn.
