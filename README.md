# Pavilion ERP

Pavilion ERP is an internal inventory and order management system for Pavilion’s retail and wholesale operations. It centralizes product, customer, inventory, purchase order, and sales order data that was previously spread across WooCommerce, Google Sheets, Make.com automations, offline sales, and B2B channels.

The MVP provides a Django/PostgreSQL backend, a React/TypeScript frontend, REST-style APIs, and Docker-based local development. The long-term goal is to make the ERP the source of truth for operational data and support future synchronization with WooCommerce, Faire, and other sales channels.

For more detail, see [docs/DESIGN.md](docs/DESIGN.md).

## Local Setup

### Prerequisites

- Docker and Docker Compose
- Node.js 20+ if running the frontend outside Docker
- Python 3.12+ if running the backend outside Docker

## Run With Docker

Create the local Postgres volume if it does not already exist:

```bash
docker volume create pavilion-erp-backend_pgdata
```

Create `backend/.env.dev` for local development:

```env
ENV=dev
DJANGO_SECRET_KEY=replace-with-a-local-dev-secret
DJANGO_DEBUG=1
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1,backend
DJANGO_CORS_ALLOWED_ORIGINS=http://localhost:5173,http://localhost:8080
DJANGO_CSRF_TRUSTED_ORIGINS=http://localhost:5173,http://localhost:8080
DATABASE_URL=postgres://pavilion_dev:pavilion_dev_password@db:5432/pavilion_erp
```

Start the app:

```bash
docker compose -f deploy/docker-compose.dev.yml up --build
```

Apply database migrations:

```bash
docker compose -f deploy/docker-compose.dev.yml exec backend python manage.py migrate
```

Create an admin user:

```bash
docker compose -f deploy/docker-compose.dev.yml exec backend python manage.py createsuperuser
```

Open the app:

- Frontend via Nginx: `http://localhost:8080`
- API docs: `http://localhost:8080/api/v1/swagger/`

Stop the app:

```bash
docker compose -f deploy/docker-compose.dev.yml down
```

## Run Without Docker

Backend:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Frontend:

```bash
cd frontend
npm install
npm run dev
```

## Verification

Backend tests:

```bash
cd backend
python manage.py test
```

Frontend build:

```bash
cd frontend
npm run build
```
