# 🧪 Pruebas

> La suite de pruebas cubre autenticación, CRUD de facturas, gestión de usuarios, carga de documentos y extracción OCR. Usa SQLite en memoria para correr sin necesidad de PostgreSQL instalado.

---

## ▶️ Cómo ejecutar

```bash
# Ejecutar toda la suite
pytest -v

# Solo un módulo específico
pytest tests/test_invoices.py -v

# Solo tests de extracción (sin dependencias externas)
pytest tests/test_extraction.py -v

# Con reporte de cobertura
pytest --cov=src --cov-report=term-missing
```

---

## 📊 Resumen de la suite

| Archivo | Tests | Qué cubre |
|---------|:-----:|-----------|
| `test_auth.py` | 6 | Login, tokens JWT, rutas protegidas |
| `test_invoices.py` | ~22 | CRUD completo, filtros, RBAC, asignaciones |
| `test_users.py` | 12 | Listar, crear, duplicados, permisos, validaciones |
| `test_upload.py` | 12 | Endpoint upload: tipos, errores, permisos (mocks) |
| `test_extraction.py` | ~30 | Regex de campos, parseo de montos y fechas |
| **Total** | **~82** | |

---

## 🗄️ Base de datos en tests

Los tests usan **SQLite en memoria** (`aiosqlite`) en lugar de PostgreSQL. Esto permite:

- ✅ Correr la suite sin servidor externo
- ✅ Cada test arranca con una BD limpia
- ✅ Integración continua (CI) sin dependencias de infraestructura

> ⚠️ La única incompatibilidad real es `ilike` en SQLite — los unit tests de filtros de búsqueda por proveedor no se testean directamente con esta operación.

---

## ⚙️ Fixture principal (conftest.py)

```python
# Base de datos in-memory por cada test
@pytest_asyncio.fixture()
async def db_session():
    engine = create_async_engine("sqlite+aiosqlite:///:memory:", ...)
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    ...

# Usuarios de prueba con tokens listos
@pytest_asyncio.fixture()
async def admin_token(client, admin_user) -> str: ...

@pytest_asyncio.fixture()
async def contador_token(client, contador_user) -> str: ...

@pytest_asyncio.fixture()
async def asistente_token(client, asistente_user) -> str: ...
```

---

## 🎭 Mocks en tests de upload

El endpoint `POST /api/invoices/upload` usa `unittest.mock.patch` para simular `extract_from_file`. Esto permite testear toda la lógica HTTP sin necesitar Tesseract, pdfplumber ni python-docx instalados en el entorno de CI.

```python
with patch("src.routers.invoices.extract_from_file") as mock_extract:
    mock_extract.return_value = {
        "invoice_number": "FAC-TEST-001",
        "supplier": "Proveedor Test",
        "amount": 500000.0
    }
    response = await client.post("/api/invoices/upload", ...)
```

---

## 🔍 Cobertura por módulo

| Módulo | Qué se prueba |
|--------|---------------|
| `src/auth.py` | Creación y decodificación de tokens JWT, hash de contraseñas |
| `src/routers/auth.py` | Login exitoso, credenciales incorrectas, token expirado |
| `src/routers/invoices.py` | CRUD completo, filtros por estado y proveedor, permisos por rol |
| `src/routers/users.py` | Crear usuario, duplicados, validaciones, restricción de rol |
| `src/extraction.py` | Regex para número, proveedor, monto en COP/USD, fechas en múltiples formatos |