# ⚙️ Instalación y configuración

> Guía para levantar el proyecto en entorno local desde cero.

---

## 📋 Requisitos previos

| Herramienta | Versión mínima | Descarga |
|-------------|---------------|---------|
| Docker | 24+ | [docker.com](https://www.docker.com/) |
| Docker Compose | 2.0+ | Incluido con Docker Desktop |
| Node.js | 18+ | [nodejs.org](https://nodejs.org/) |
| Python | 3.13 | [python.org](https://www.python.org/) |
| uv | Latest | [github.com/astral-sh/uv](https://github.com/astral-sh/uv) |

> ⚡ Si usas Docker no necesitas Node.js ni Python instalados localmente.

---

## 🐳 Opción 1 — Con Docker (recomendado)
```bash
# 1. Clonar el repositorio
git clone https://github.com/[usuario]/gestion_de_facturas_gfac.git
cd gestion_de_facturas_gfac

# 2. Construir y levantar todos los servicios
docker compose up --build
```

✅ Listo. Acceder en:

| Servicio | URL |
|---------|-----|
| Frontend | http://localhost:5173 |
| API docs (Swagger) | http://localhost:8000/docs |
| API docs (ReDoc) | http://localhost:8000/redoc |

---

## 💻 Opción 2 — Sin Docker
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

## 🔧 Variables de entorno

Crear un archivo `.env` en la raíz del proyecto:
```env
DATABASE_URL=postgresql+asyncpg://sgfuser:sgfpass@localhost:5433/sgf_db
SECRET_KEY=dev-secret-key-change-in-production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=1440
CORS_ORIGINS=http://localhost:5173
```

| Variable | Descripción |
|----------|-------------|
| `DATABASE_URL` | Cadena de conexión a PostgreSQL |
| `SECRET_KEY` | Clave de firma JWT — cambiar en producción |
| `ALGORITHM` | Algoritmo JWT |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Duración del token (1440 = 24h) |
| `CORS_ORIGINS` | Orígenes permitidos separados por coma |

---

## 👤 Cuentas por defecto

Se crean automáticamente al iniciar el sistema por primera vez.

| Usuario | Contraseña | Rol |
|---------|------------|-----|
| `admin` | `admin123` | administrador |
| `maria` | `maria123` | contador |
| `carlos` | `carlos123` | asistente |

> ⚠️ Cambiar estas contraseñas antes de llevar el sistema a producción.