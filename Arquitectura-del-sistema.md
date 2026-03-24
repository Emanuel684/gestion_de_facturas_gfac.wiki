# 🏗️ Arquitectura del sistema

> El sistema está compuesto por tres servicios orquestados con Docker Compose que se comunican entre sí.

---

## 📐 Diagrama general
```
┌─────────────────────────────────────────────────────────────┐
│                        Docker Compose                       │
│                                                             │
│  ┌─────────────┐    ┌──────────────────┐    ┌───────────┐  │
│  │  frontend   │───▶│       api        │───▶│    db     │  │
│  │ React+Nginx │    │ FastAPI + uvicorn │    │ Postgres  │  │
│  │  port 5173  │    │    port 8000     │    │ port 5433 │  │
│  └─────────────┘    └──────────────────┘    └───────────┘  │
│         │                    │                             │
│    /api/* proxy         ASGI async                         │
│  (dev: Vite proxy)   JWT + SQLAlchemy                      │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔄 Flujo de una solicitud

1. El frontend hace una petición a `/api/*`
2. En desarrollo Vite la proxea a `http://localhost:8000`, en producción Nginx la redirige al servicio `api`
3. FastAPI valida el JWT en el middleware `get_current_user`
4. El router ejecuta la lógica de negocio con verificación RBAC
5. SQLAlchemy 2.0 async ejecuta la consulta contra PostgreSQL vía `asyncpg`
6. La respuesta se serializa con Pydantic v2 y se devuelve como JSON

---

## 🗂️ Estructura del proyecto
```
gestion_de_facturas_gfac/
│
├── docker-compose.yml          # Orquestación: db + api + frontend
├── Dockerfile                  # Imagen del backend
├── pyproject.toml              # Dependencias y configuración de pytest
│
├── src/                        # Código fuente del backend
│   ├── main.py                 # Punto de entrada FastAPI
│   ├── models.py               # Modelos ORM
│   ├── schemas.py              # Esquemas Pydantic
│   ├── auth.py                 # JWT y bcrypt
│   ├── config.py               # Variables de entorno
│   ├── db.py                   # Conexión a la base de datos
│   ├── dependencies.py         # Middlewares de autenticación
│   ├── extraction.py           # OCR y extracción de datos
│   └── routers/
│       ├── auth.py             # POST /api/auth/login
│       ├── invoices.py         # CRUD /api/invoices
│       └── users.py            # GET|POST /api/users
│
├── tests/                      # Suite de pruebas
│   ├── conftest.py
│   ├── test_auth.py
│   ├── test_invoices.py
│   ├── test_users.py
│   ├── test_upload.py
│   └── test_extraction.py
│
└── frontend/
    ├── Dockerfile
    ├── nginx.conf
    └── src/
        ├── api.js
        ├── App.jsx
        ├── context/
        │   └── AuthContext.jsx
        ├── components/
        │   ├── Navbar.jsx
        │   ├── InvoiceModal.jsx
        │   ├── UploadModal.jsx
        │   ├── UserModal.jsx
        │   └── ProtectedRoute.jsx
        └── pages/
            ├── LoginPage.jsx
            ├── InvoicesPage.jsx
            └── UsersPage.jsx
```

---

## 🛠️ Decisiones técnicas

| Decisión | Justificación |
|----------|---------------|
| **Backend async-first** | FastAPI está construido sobre ASGI — usar asyncpg y AsyncSession evita bloquear el event loop y mejora la concurrencia |
| **SQLAlchemy 2.0 con Mapped** | El estilo `Mapped[T]` da cobertura completa del type-checker sin boilerplate extra |
| **bcrypt directo sin passlib** | passlib está sin mantenimiento activo y falla con bcrypt >= 4.1 |
| **Tests con SQLite in-memory** | Elimina la dependencia de PostgreSQL en CI — los tests corren sin servidor externo |
| **Ruta /upload antes de /{id}** | FastAPI evalúa rutas en orden — si /{id} va primero, "upload" se interpreta como un entero y genera error 422 |

---

## 🔗 Servicios y puertos

| Servicio | Puerto | Descripción |
|---------|--------|-------------|
| Frontend | 5173 | React + Vite (dev) / Nginx (prod) |
| API | 8000 | FastAPI + uvicorn |
| Base de datos | 5433 | PostgreSQL 17 |