# 📋 Manual de usuario

> Guía paso a paso para usar el Sistema de Gestión de Facturas desde el punto de vista del usuario final.

---

## 🚀 Acceder al sistema

1. Abrir el navegador y entrar a `http://localhost:5173`
2. Ingresar usuario y contraseña
3. Hacer clic en **Iniciar sesión**

### Cuentas disponibles para pruebas

| Usuario | Contraseña | Rol |
|---------|------------|-----|
| `admin` | `admin123` | 👑 Administrador |
| `maria` | `maria123` | 📊 Contador |
| `carlos` | `carlos123` | 📋 Asistente |

> ⚠️ Una vez dentro, en la barra de navegación verás tu nombre de usuario y rol activo.

---

## 🧾 Gestionar facturas

### Ver el listado de facturas

1. Después de iniciar sesión llegas directamente al **dashboard de facturas**
2. La tabla muestra todas las facturas según tu rol:
   - **Administrador y Contador** — ven todas las facturas
   - **Asistente** — solo ve las que creó o tiene asignadas
3. Puedes filtrar por **estado** (pendiente, pagada, vencida) o buscar por **proveedor**

---

### Crear una factura manualmente

1. Hacer clic en el botón **Nueva factura**
2. Completar el formulario:

| Campo | Descripción |
|-------|-------------|
| Número de factura | Debe ser único (ej: `FAC-2025-001`) |
| Proveedor | Nombre de la empresa proveedora |
| Descripción | Detalle opcional del concepto |
| Monto | Valor en COP — debe ser mayor a 0 |
| Estado | `pendiente`, `pagada` o `vencida` |
| Fecha de vencimiento | Fecha límite de pago (opcional) |
| Responsables | Usuarios asignados al seguimiento |

3. Hacer clic en **Guardar**

---

### Crear una factura desde un documento (OCR)

1. Hacer clic en **Cargar documento**
2. Seleccionar el archivo — formatos aceptados:

| Formato | Tipo |
|---------|------|
| `JPEG`, `PNG`, `WEBP` | Imagen de la factura |
| `PDF` | Documento PDF nativo o escaneado |
| `DOCX` | Documento Word |

3. El sistema extrae automáticamente los datos del documento
4. Revisar los campos pre-rellenados y corregir si es necesario
5. Hacer clic en **Guardar**

> 💡 El OCR detecta automáticamente: número de factura, proveedor, monto, fecha de vencimiento y descripción.

---

### Editar una factura

1. En la tabla hacer clic en el botón de editar de la factura
2. Modificar los campos necesarios
3. Hacer clic en **Guardar**

> ⚠️ Solo el **administrador** puede editar cualquier factura. El **contador** solo puede editar las suyas o las que tiene asignadas. El **asistente** no puede editar.

---

### Eliminar una factura

1. En la tabla hacer clic en el botón de eliminar
2. Confirmar la acción en el modal de confirmación
3. La factura se elimina permanentemente

> ⚠️ Solo el **administrador** puede eliminar facturas.

---

## 📊 Dashboard financiero

El dashboard muestra un resumen en tiempo real de los montos totales por estado:

| Tarjeta | Descripción |
|---------|-------------|
| 🟡 Pendientes | Suma total en COP de facturas con estado `pendiente` |
| 🔴 Vencidas | Suma total en COP de facturas con estado `vencida` |
| 🟢 Pagadas | Suma total en COP de facturas con estado `pagada` |

---

## 👥 Gestionar usuarios

> ⚠️ Esta sección solo está disponible para el rol **administrador**.

### Ver usuarios

1. En la barra de navegación hacer clic en **Usuarios**
2. Se muestra la lista de todos los usuarios activos del sistema

### Crear un usuario

1. En la página de usuarios hacer clic en **Nuevo usuario**
2. Completar el formulario:

| Campo | Regla |
|-------|-------|
| Usuario | Mínimo 3 caracteres — debe ser único |
| Email | Formato válido — debe ser único |
| Contraseña | Mínimo 6 caracteres |
| Rol | `administrador`, `contador` o `asistente` |

3. Hacer clic en **Guardar**

---

## 🔑 Cerrar sesión

1. En la barra de navegación hacer clic en tu nombre de usuario
2. Seleccionar **Cerrar sesión**
3. El token JWT se elimina y serás redirigido al login

---

## ❓ Preguntas frecuentes

**¿Por qué no puedo ver todas las facturas?**
Tu rol es `asistente` — solo puedes ver las facturas que creaste o tienes asignadas.

**¿Por qué no puedo editar esta factura?**
Solo puedes editar facturas que tú mismo creaste o tienes asignadas. Si necesitas editar otra, contacta al administrador.

**¿El sistema extrae mal los datos del documento?**
El OCR puede tener errores dependiendo de la calidad del documento. Siempre revisa y corrige los campos antes de guardar.

**¿Olvidé mi contraseña, qué hago?**
Contacta al administrador del sistema para que restablezca tu contraseña.