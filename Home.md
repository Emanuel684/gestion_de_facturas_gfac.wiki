# Sistema de Gestión de Facturas (SGF)

Sistema web para digitalizar y automatizar el procesamiento de facturas en PYMEs. Incluye autenticación con JWT, control de acceso por roles (RBAC), extracción automática de datos desde documentos mediante OCR y un dashboard financiero en tiempo real.

---

## Equipo

| Nombre | Rol |
|--------|-----|
| Emanuel Acevedo Muñoz | Desarrollador |
| Juan José Ospina Arroyave | Desarrollador |
| Jhon Sebastián Rayo Posada | Desarrollador |
| Nicolas Agudelo | Desarrollador |

---

## Estado actual del proyecto

| Módulo | Estado |
|--------|--------|
| Arquitectura | ✅ Completado |
| Base de datos | ✅ Completado |
| Backend básico | 🔄 En progreso |
| Frontend básico | 🔄 En progreso |
| Login y RBAC | 🔄 En progreso |
| OCR y lectura de facturas | 🔄 En progreso |
| Notificaciones | 🔄 En progreso |
| Despliegue | 🔄 En progreso |

---

## Páginas del wiki

- [[Instalación y configuración]]
- [[Arquitectura del sistema]]
- [[Modelo de base de datos]]
- [[Control de acceso (RBAC)]]
- [[Referencia de la API]]
- [[Pruebas]]
- [[Guía de contribución]]
- [[Manual de usuario]]

---

## Stack tecnológico

| Capa | Tecnologías |
|------|-------------|
| Backend | Python 3.13, FastAPI, SQLAlchemy 2.0 |
| Base de datos | PostgreSQL 17 |
| Frontend | React 18, Vite |
| OCR | Tesseract, pdfplumber |
| Infraestructura | Docker, Docker Compose, Nginx |
| Testing | pytest, pytest-asyncio |