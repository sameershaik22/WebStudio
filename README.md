# WebStudio — Full-Stack Digital Studio Website

A full-stack website for a digital studio, with a React/Vite frontend and a FastAPI backend for contact enquiries. The frontend presents services, industries, selected work, process information, and an idea suggestion experience.

## Architecture

```text
WebStudio/
├── frontend/       # React + Vite website
├── backend/        # FastAPI contact API
├── nginx/          # Nginx configuration
├── docker-compose.yml
└── vercel.json
```

## Technology

**Frontend**
- React
- Vite
- React Router
- Three.js and React Three Fiber
- GSAP and Framer Motion
- Lucide icons

**Backend**
- FastAPI
- SQLAlchemy
- PostgreSQL
- Pydantic Settings
- Alembic

**Infrastructure**
- Docker Compose
- PostgreSQL 15
- Nginx configuration

## Run with Docker Compose

From the repository root:

```bash
docker compose up --build
```

The Compose configuration exposes:
- Frontend/Nginx: port 80
- Backend API: port 8000
- PostgreSQL: port 5432

Stop the services with:

```bash
docker compose down
```

## Run services separately

### Backend

Create and activate a Python virtual environment in `backend/`, install dependencies, configure the database environment, and start:

```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Vite prints the local development URL in the terminal.

## Configuration

Use the root `.env.example` as a starting point. Configure database connectivity and backend settings for your environment. Do not commit real secrets. The Docker Compose file currently contains development database defaults; replace them with secure environment-based values before production deployment.

## API

The FastAPI application registers a contact router under the configured API prefix and exposes a health endpoint at `/`. The OpenAPI schema is served under the configured API path.

## Production checklist

Before deployment, verify database migrations, CORS origins, contact form validation, email delivery (if enabled), secret management, HTTPS, and persistent database storage.
