# 📡 Referencia de la API

> La documentación interactiva completa está disponible en:
> - 📘 Swagger UI: `http://localhost:8000/docs`
> - 📗 ReDoc: `http://localhost:8000/redoc`

---

## 🔐 Autenticación

| Método | Endpoint | Descripción | Auth requerida |
|--------|----------|-------------|:-:|
| `POST` | `/api/auth/login` | Login — devuelve JWT | ❌ |

### Request
```
Content-Type: application/x-www-form-urlencoded

username=admin&password=admin123
```

### Response 200
```json
{
  "access_token": "eyJhbGci...",
  "token_type": "bearer"
}
```

> 🔑 Incluir el token en todas las peticiones protegidas:
> `Authorization: Bearer <access_token>`

---

## 🧾 Facturas

| Método | Endpoint | Descripción | Roles permitidos |
|--------|----------|-------------|-----------------|
| `GET` | `/api/invoices` | Listar facturas | Todos |
| `POST` | `/api/invoices` | Crear factura | Todos |
| `POST` | `/api/invoices/upload` | Cargar documento y extraer datos por OCR | Todos |
| `GET` | `/api/invoices/{id}` | Obtener factura por ID | Todos* |
| `PUT` | `/api/invoices/{id}` | Actualizar factura | administrador, contador* |
| `DELETE` | `/api/invoices/{id}` | Eliminar factura | Solo administrador |

> *Sujeto a restricciones de visibilidad por rol — ver [[Control de acceso (RBAC)]].

### GET /api/invoices — Parámetros de filtro

| Parámetro | Tipo | Ejemplo | Descripción |
|-----------|------|---------|-------------|
| `status` | `string` | `pendiente` | Filtrar por estado: `pendiente`, `pagada`, `vencida` |
| `supplier` | `string` | `acme` | Búsqueda parcial por proveedor (insensible a mayúsculas) |

### POST /api/invoices — Cuerpo

```json
{
  "invoice_number": "FAC-2025-001",
  "supplier": "Distribuciones ABC S.A.S",
  "description": "Compra de insumos de oficina",
  "amount": 1500000.50,
  "status": "pendiente",
  "due_date": "2026-06-15T00:00:00Z",
  "assigned_user_ids": [2, 3]
}
```

### Validaciones

| Campo | Regla |
|-------|-------|
| `invoice_number` | No puede estar vacío — debe ser único en la BD |
| `supplier` | No puede estar vacío ni ser solo espacios |
| `amount` | Debe ser mayor que `0` |
| `status` | Uno de: `pendiente`, `pagada`, `vencida` |

### Response 200

```json
{
  "id": 1,
  "invoice_number": "FAC-2025-001",
  "supplier": "Distribuciones ABC S.A.S",
  "description": "Compra de insumos de oficina",
  "amount": "1500000.50",
  "status": "pendiente",
  "due_date": "2026-06-15T00:00:00Z",
  "creator_id": 1,
  "created_at": "2026-03-04T10:00:00Z",
  "updated_at": "2026-03-04T10:00:00Z",
  "assigned_users": [
    { "id": 2, "username": "maria" }
  ]
}
```

---

## 📤 Carga de documentos (OCR)

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `POST` | `/api/invoices/upload` | Cargar documento — devuelve campos extraídos |

### Request
```
Content-Type: multipart/form-data

file: <archivo> (máx. 10 MB)
```

### Formatos soportados

| Formato | Extracción |
|---------|------------|
| `JPEG`, `PNG`, `WEBP`, `BMP`, `TIFF` | OCR con Tesseract (spa+eng) |
| `PDF` | pdfplumber — fallback OCR para PDFs escaneados |
| `DOCX` | python-docx — párrafos y tablas |

### Response 200

```json
{
  "message": "Datos extraídos exitosamente",
  "filename": "factura_enero.pdf",
  "extracted": {
    "invoice_number": "FAC-2025-042",
    "supplier": "Distribuidora Nacional S.A.S",
    "amount": 10115000.0,
    "description": "Compra de materiales de construcción",
    "due_date": "2026-04-30T00:00:00+00:00",
    "raw_text": "FACTURA DE VENTA\nFactura No. FAC-2025-042..."
  }
}
```

---

## 👥 Usuarios

| Método | Endpoint | Descripción | Roles permitidos |
|--------|----------|-------------|-----------------|
| `GET` | `/api/users/me` | Perfil del usuario autenticado | Todos |
| `GET` | `/api/users` | Listar todos los usuarios activos | Todos |
| `POST` | `/api/users` | Crear nuevo usuario | Solo administrador |

### POST /api/users — Cuerpo

```json
{
  "username": "nuevo_usuario",
  "email": "nuevo@empresa.com",
  "password": "contraseña_segura",
  "role": "contador"
}
```

### Validaciones

| Campo | Regla |
|-------|-------|
| `username` | Mínimo 3 caracteres — único en la BD |
| `email` | Formato de email válido — único en la BD |
| `password` | Mínimo 6 caracteres |
| `role` | Uno de: `administrador`, `contador`, `asistente` (default: `asistente`) |