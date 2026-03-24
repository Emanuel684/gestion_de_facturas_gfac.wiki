# Instalación y configuración

## Requisitos previos

- [Docker](https://www.docker.com/) y Docker Compose instalados
- [Node.js](https://nodejs.org/) 18 o superior (solo si levanta sin Docker)
- [Python](https://www.python.org/) 3.13 (solo si levanta sin Docker)
- [uv](https://github.com/astral-sh/uv) para manejo de dependencias Python

---

## Opción 1 — Levantar con Docker (recomendado)
```bash
# 1. Clonar el repositorio
git clone https://github.com/[usuario]/gestion_de_facturas_gfac.git
cd gestion_de_facturas_gfac

# 2. Construir y levantar todos los servicios
docker compose up --build

# 3. Acceder
#    Frontend:  http://localhost:5173
#    API docs:  http://localhost:8000/docs
```

---

## Opción 2 — Levantar sin Docker
```bash
# 1. Levantar solo la base de datos
docker compose up -d db

# 2. Instalar dependencias del backend
uv pip install -e ".[dev]"

# 3. Levantar el backend
uvicorn src.main:app --reload

# 4. En otra terminal, levantar el frontend
cd frontend
npm install
npm run dev
```

---

## Variables de entorno

Crear un archivo `.env` en la raíz del proyecto con estas variables:

| Variable | Valor por defecto | Descripción |
|----------|-------------------|-------------|
| `DATABASE_URL` | `postgresql+asyncpg://sgfuser:sgfpass@localhost:5433/sgf_db` | Conexión a PostgreSQL |
| `SECRET_KEY` | `dev-secret-key-change-in-production` | Clave de firma JWT |
| `ALGORITHM` | `HS256` | Algoritmo JWT |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `1440` | Duración del token (24h) |
| `CORS_ORIGINS` | `http://localhost:5173` | Orígenes CORS permitidos |

---

## Cuentas por defecto

Se crean automáticamente al iniciar el sistema por primera vez.

| Usuario | Contraseña | Rol |
|---------|------------|-----|
| `admin` | `admin123` | administrador |
| `maria` | `maria123` | contador |
| `carlos` | `carlos123` | asistente |

> ⚠️ Cambiar estas contraseñas en entornos de producción.