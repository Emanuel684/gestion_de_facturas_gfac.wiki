# 🔐 Control de acceso (RBAC)

> El sistema implementa control de acceso basado en roles (Role-Based Access Control). Cada usuario tiene un rol asignado que determina exactamente qué puede ver y hacer dentro del sistema.

---

## 👥 Los tres roles

| Rol | Descripción |
|-----|-------------|
| 👑 `administrador` | Acceso total al sistema. Puede hacer todo. |
| 📊 `contador` | Gestión y edición de sus propias facturas. No puede eliminar ni crear usuarios. |
| 📋 `asistente` | Solo puede crear y ver las facturas que registró o tiene asignadas. |

---

## 📋 Tabla de permisos

| Acción | 👑 Administrador | 📊 Contador | 📋 Asistente |
|--------|:-:|:-:|:-:|
| Ver todas las facturas | ✅ | ✅ | ❌ |
| Ver sus propias facturas | ✅ | ✅ | ✅ |
| Ver facturas asignadas | ✅ | ✅ | ✅ |
| Crear facturas | ✅ | ✅ | ✅ |
| Cargar documentos OCR | ✅ | ✅ | ✅ |
| Editar cualquier factura | ✅ | ❌ | ❌ |
| Editar sus propias facturas | ✅ | ✅ | ❌ |
| Editar facturas asignadas | ✅ | ✅ | ❌ |
| Eliminar facturas | ✅ | ❌ | ❌ |
| Crear usuarios | ✅ | ❌ | ❌ |
| Ver usuarios | ✅ | ✅ | ✅ |

---

## 🔄 Flujo de autenticación

```
1. Usuario envía usuario y contraseña → POST /api/auth/login
2. El sistema valida credenciales con bcrypt
3. Si son correctas genera un token JWT válido por 24 horas
4. El token se incluye en cada petición → Authorization: Bearer <token>
5. FastAPI valida el token en el middleware get_current_user
6. Se verifica el rol antes de ejecutar cada acción
```

---

## 🛠️ Implementación

### Validación de rol administrador

```python
# src/dependencies.py
async def require_admin(current_user: User = Depends(get_current_user)) -> User:
    if current_user.role != UserRole.administrador:
        raise HTTPException(status_code=403, detail="Se requiere rol de administrador")
    return current_user
```

### Visibilidad de facturas para el asistente

El asistente solo puede ver las facturas que él mismo creó o tiene asignadas. Esto se implementa directamente a nivel de consulta SQL:

```python
# Solo ve facturas que creó o tiene asignadas
assigned_subq = select(InvoiceAssignee.invoice_id).where(
    InvoiceAssignee.user_id == current_user.id
)
query = query.where(
    or_(Invoice.creator_id == current_user.id, Invoice.id.in_(assigned_subq))
)
```

---

## 🔑 Cuentas predeterminadas

El sistema crea estos usuarios automáticamente al iniciar por primera vez:

| Usuario | Contraseña | Rol |
|---------|------------|-----|
| `admin` | `admin123` | 👑 administrador |
| `maria` | `maria123` | 📊 contador |
| `carlos` | `carlos123` | 📋 asistente |

> ⚠️ Cambiar estas contraseñas antes de llevar el sistema a producción.

---

## 🔒 Seguridad del token

| Parámetro | Valor |
|-----------|-------|
| Algoritmo | `HS256` |
| Duración | 24 horas (1440 minutos) |
| Tipo | Bearer token en header `Authorization` |
| Hash de contraseñas | `bcrypt` directo sin passlib |