# 🗄️ Modelo de base de datos

> El sistema utiliza PostgreSQL 17 con tres tablas principales gestionadas mediante SQLAlchemy 2.0 async.

---

## 📊 Diagrama de relaciones

```
users
  │
  ├──< invoices (creator_id)
  │
  └──< invoice_assignees (user_id)
                │
                └──> invoices (invoice_id)
```

---

## 👤 Tabla: users

Almacena los usuarios del sistema con su rol y estado de cuenta.

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `id` | `integer PK` | Identificador único |
| `username` | `varchar(64) UNIQUE` | Nombre de usuario |
| `email` | `varchar(255) UNIQUE` | Correo electrónico |
| `hashed_password` | `varchar(255)` | Hash bcrypt de la contraseña |
| `role` | `enum` | `administrador` / `contador` / `asistente` |
| `is_active` | `boolean` | Estado de la cuenta |
| `created_at` | `timestamptz` | Fecha de creación |

---

## 🧾 Tabla: invoices

Almacena toda la información de cada factura registrada en el sistema.

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `id` | `integer PK` | Identificador único |
| `invoice_number` | `varchar(100) UNIQUE` | Número de factura |
| `supplier` | `varchar(255)` | Nombre del proveedor |
| `description` | `text` | Descripción opcional |
| `amount` | `numeric(12,2)` | Monto en COP |
| `status` | `enum` | `pendiente` / `pagada` / `vencida` |
| `due_date` | `timestamptz` | Fecha de vencimiento (nullable) |
| `creator_id` | `integer FK → users` | Usuario que registró la factura |
| `created_at` | `timestamptz` | Fecha de creación |
| `updated_at` | `timestamptz` | Última modificación |

---

## 🔗 Tabla: invoice_assignees

Tabla de relación que permite asignar varios usuarios responsables a una misma factura.

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `id` | `integer PK` | Identificador único |
| `invoice_id` | `integer FK → invoices` | Factura asociada |
| `user_id` | `integer FK → users` | Usuario responsable |
| `assigned_at` | `timestamptz` | Fecha de asignación |

> 🔒 Restricción: `UNIQUE(invoice_id, user_id)` — un usuario no puede ser asignado dos veces a la misma factura.

---

## 🔄 Relaciones entre tablas

| Relación | Tipo | Descripción |
|----------|------|-------------|
| `users` → `invoices` | Uno a muchos | Un usuario puede crear múltiples facturas |
| `invoices` → `invoice_assignees` | Uno a muchos | Una factura puede tener múltiples responsables |
| `users` → `invoice_assignees` | Uno a muchos | Un usuario puede estar asignado a múltiples facturas |

---

## ⚙️ Decisiones técnicas

| Decisión | Justificación |
|----------|---------------|
| **SQLAlchemy 2.0 con `Mapped[T]`** | Cobertura completa del type-checker sin boilerplate extra — enfoque moderno sobre la API legacy `Column()` |
| **asyncpg como driver** | Driver asíncrono nativo para PostgreSQL — evita bloquear el event loop en consultas |
| **`numeric(12,2)` para montos** | Evita errores de redondeo de punto flotante en valores monetarios en COP |
| **`timestamptz` para fechas** | Almacena fechas con zona horaria para evitar ambigüedades en entornos multi-región |