# 👥 Guía de contribución

> Convenciones y flujo de trabajo que sigue el equipo para mantener el repositorio organizado y colaborativo.

---

## 🌿 Convención de ramas

| Rama | Uso |
|------|-----|
| `main` | Código estable y funcional — solo se actualiza desde PRs aprobados |
| `develop` | Rama de integración — aquí se mezclan los features antes de ir a main |
| `feature/nombre` | Nueva funcionalidad (ej: `feature/login-jwt`) |
| `fix/nombre` | Corrección de bug (ej: `fix/error-upload-pdf`) |
| `docs/nombre` | Cambios de documentación (ej: `docs/wiki-rbac`) |

---

## 💬 Convención de commits

Seguimos el formato **Conventional Commits**:

```
tipo(alcance): descripción corta en minúsculas

Ejemplos:
feat(auth): agregar validación de token expirado
fix(invoices): corregir filtro por proveedor con caracteres especiales
docs(wiki): agregar página de control de acceso RBAC
test(users): agregar casos para duplicado de email
refactor(extraction): simplificar regex de detección de montos
```

### Tipos permitidos

| Tipo | Cuándo usarlo |
|------|---------------|
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de bug |
| `docs` | Cambios en documentación |
| `test` | Agregar o modificar tests |
| `refactor` | Cambio de código sin nueva funcionalidad ni bug fix |
| `chore` | Tareas de mantenimiento (dependencias, configuración) |

---

## 🔁 Flujo para abrir un PR

```
1. Crear una rama desde develop
   git checkout develop
   git pull origin develop
   git checkout -b feature/nombre-de-la-feature

2. Hacer los cambios y commitear
   git add .
   git commit -m "feat(módulo): descripción del cambio"

3. Subir la rama
   git push origin feature/nombre-de-la-feature

4. Abrir el Pull Request en GitHub
   - Base: develop
   - Comparar: feature/nombre-de-la-feature
   - Agregar título descriptivo
   - Referenciar el issue relacionado con #número

5. Esperar revisión de al menos un compañero

6. Una vez aprobado → hacer merge a develop
```

---

## 📋 Checklist antes de abrir un PR

```
- [ ] El código corre sin errores localmente
- [ ] Se ejecutó la suite de pruebas y pasan todos los tests (pytest -v)
- [ ] El PR referencia el issue correspondiente (#número)
- [ ] El título del PR sigue la convención de commits
- [ ] No se subieron archivos .env ni credenciales
```

---

## 🔗 Vincular PR con issues

Para cerrar un issue automáticamente al hacer merge, incluir en la descripción del PR:

```
Closes #12
Fixes #7
Resolves #4
```

---

## 🚫 Qué no subir al repositorio

| Archivo | Por qué |
|---------|---------|
| `.env` | Contiene credenciales y claves secretas |
| `__pycache__/` | Archivos generados automáticamente por Python |
| `node_modules/` | Dependencias de Node — se instalan con `npm install` |
| `*.pyc` | Bytecode compilado de Python |
| Archivos de BD local | Datos locales que no deben compartirse |

> ✅ Verificar que el `.gitignore` cubra todos estos archivos antes de hacer push.