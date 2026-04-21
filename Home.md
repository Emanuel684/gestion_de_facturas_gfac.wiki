# 🧾 Sistema de Gestión de Facturas (SGF)

![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688?style=flat&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat&logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat&logo=docker&logoColor=white)

> Sistema web para digitalizar y automatizar el procesamiento de facturas en PYMEs. Incluye autenticación JWT, control de acceso por roles (RBAC), extracción automática de datos por OCR y dashboard financiero en tiempo real.

---

## 👥 Equipo

| Nombre | Rol |
|--------|-----|
| Emanuel Acevedo Muñoz | Desarrollador |
| Juan José Ospina Arroyave | Desarrollador |
| Jhon Sebastián Rayo Posada | Desarrollador |
| Nicolas Agudelo | Desarrollador |

---

## 📊 Estado actual del proyecto

| Módulo | Estado |
|--------|--------|
| Arquitectura | ✅ Completado |
| Base de datos | ✅ Completado |
| Backend | ✅ Completado |
| Frontend | ✅ Completado |
| Login y RBAC | ✅ Completado |
| OCR y carga de documentos | ✅ Completado |
| Notificaciones | ✅ Completado |
| Despliegue | ✅ Completado |
| Plan de pruebas | 🔄 En progreso |

---

## 🗂️ Páginas del wiki

| Página | Descripción |
|--------|-------------|
| [[Instalación y configuración]] | Cómo levantar el proyecto desde cero |
| [[Arquitectura del sistema]] | Diagrama y decisiones técnicas |
| [[Modelo de base de datos]] | Tablas, campos y relaciones |
| [[Control de acceso (RBAC)]] | Roles y permisos del sistema |
| [[Referencia de la API]] | Endpoints disponibles |
| [[Pruebas]] | Cómo correr los tests |
| [[Guía de contribución]] | Flujo de trabajo del equipo |
| [[Manual de usuario]] | Cómo usar el sistema |

---

## 🛠️ Stack tecnológico

| Capa | Tecnologías |
|------|-------------|
| Backend | Python 3.13, FastAPI, SQLAlchemy 2.0 |
| Base de datos | PostgreSQL 17 |
| Frontend | React 18, Vite |
| OCR | Tesseract, pdfplumber |
| Infraestructura | Docker, Docker Compose, Nginx |
| Testing | pytest, pytest-asyncio |