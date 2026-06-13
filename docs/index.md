# API Inventario Municipal

Bienvenido a la documentación oficial de la **API REST de Inventario Municipal**, desarrollada para la gestión de activos, bienes y recursos de la Alcaldía de La Libertad Este.

![Logo Inventario Municipal](img/banner.png)

## ¿Qué es esta API?

Esta API proporciona acceso programático al sistema de inventario municipal, permitiendo registrar, consultar, actualizar y dar de baja activos institucionales como vehículos, mobiliario, equipo informático y herramientas.

---

## Características principales

| Característica         | Descripción                                              |
|------------------------|----------------------------------------------------------|
| Autenticación          | JWT con refresh tokens y roles                           |
| Formato de datos       | JSON (UTF-8)                                             |
| Versionado             | URI versioning (`/api/v1/`)                              |
| Paginación             | Cursor-based y offset disponibles                        |
| Documentación OpenAPI  | Swagger UI en `/api/docs`                                |
| Rate limiting          | 100 solicitudes / minuto por token                       |

---

## Stack tecnológico

El backend está construido con:

- **Spring Boot 3** – Framework principal
- **PostgreSQL 15** – Base de datos relacional
- **Docker + Nginx** – Contenedores y proxy inverso
- **JWT** – Autenticación sin estado

---

## Inicio rápido

1. Revisa los [requisitos de instalación](getting-started.md).
2. Obtén tus credenciales siguiendo la [guía de autenticación](auth.md).
3. Consulta los [endpoints de activos](assets.md) para empezar a interactuar con la API.

!!! tip "¿Primera vez aquí?"
    Te recomendamos comenzar con la [Guía de Instalación](getting-started.md) para configurar tu entorno local y probar la API con datos de ejemplo.

---

## Versión actual

**v1.2.0** · Última actualización: junio 2026
