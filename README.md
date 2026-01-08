# Internal Opportunities Platform

A simple platform for collecting and tracking internal opportunities shared among students in one place.

---

## Tech Stack

**Backend**

* FastAPI
* SQLAlchemy (async)
* PostgreSQL
* Alembic

**Frontend**

* React
* Vite

**Tooling / Infra**

* Docker & Docker Compose
* `uv` (Python env + deps)
* Ruff + pre-commit

---

## How to Run

### Database (Docker)

```bash
docker compose up -d db
```

### Backend (Local)

```bash
cd backend
uv run fastapi dev src/main.py
```

Or everything with Docker:

```bash
docker compose up --build
```

---

## Useful Links

* API: [http://localhost:8000](http://localhost:8000)
* Docs: [http://localhost:8000/docs](http://localhost:8000/docs)

---

## Notes

* Backend structure follows FastAPI best practices:
  [https://github.com/zhanymkanov/fastapi-best-practices](https://github.com/zhanymkanov/fastapi-best-practices)
* `models.py` and `schemas.py` both need updates when changing data models
* Database config is handled via environment variables


