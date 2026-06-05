# GradeOps Backend (Slice 1)

FastAPI + Postgres + JWT + RBAC.

## Quick start

```bash
cp backend/.env.example backend/.env
# Edit backend/.env — at minimum, set SECRET_KEY to a strong value:
#   python -c "import secrets; print(secrets.token_urlsafe(64))"

docker compose up --build
```

The backend listens on http://localhost:8000. Interactive docs at http://localhost:8000/docs.

Alembic migrations run automatically on container start.

## Seed users

```bash
docker compose exec backend python -m scripts.seed
```

Creates:
- `instructor@gradeops.dev` / `instructor123` (INSTRUCTOR)
- `ta@gradeops.dev` / `ta12345678` (TA)

## Smoke test

```bash
# Login (form-encoded, OAuth2 password flow)
TOKEN=$(curl -s -X POST http://localhost:8000/api/v1/auth/login \
  -d "username=instructor@gradeops.dev&password=instructor123" \
  | python -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

# Whoami
curl -s http://localhost:8000/api/v1/users/me -H "Authorization: Bearer $TOKEN"

# Role-gated endpoint (200 for instructor, 403 for TA token)
curl -s http://localhost:8000/api/v1/instructor/ping -H "Authorization: Bearer $TOKEN"
```

## Layout

```
backend/
├── app/
│   ├── core/         # config, security (JWT + bcrypt)
│   ├── db/           # SQLAlchemy base + async session
│   ├── models/       # ORM models
│   ├── schemas/      # Pydantic in/out shapes
│   └── api/v1/       # routers, deps, endpoints
├── alembic/          # migrations
├── scripts/seed.py   # local dev seed
├── Dockerfile
└── requirements.txt
```

## Roles

Two roles for now: `INSTRUCTOR`, `TA`. Add new role-gated endpoints with:

```python
from app.api.v1.deps import require_role
from app.models.user import Role

@router.get("/some-path")
async def handler(user = Depends(require_role(Role.INSTRUCTOR))):
    ...
```
