# 🌾 Córdoba Vidriera Productiva — Wiki del Proyecto

Bienvenido a la Wiki oficial del proyecto **Digitalización y Gestión Integral del Programa "Córdoba Vidriera Productiva"**, desarrollado para el **Ministerio de Bioagroindustria** y el **Ministerio de Producción, Ciencia e Innovación Tecnológica de la Provincia de Córdoba**, en articulación con el **Instituto Superior Politécnico de Córdoba (ISPC)**.

---

## 📌 Enlaces Rápidos y Accesos Clave

| Recurso | Descripción | Enlace |
| :--- | :--- | :---: |
| 📋 **Product Backlog** | Gestión de Historias de Usuario, Sprints y tareas | [Abrir Backlog](https://github.com/orgs/16th-Tech-Industry/projects) |
| 🎨 **Diseño en Figma** | Wireframes, User Flows y Prototipos interactivos | [Abrir Figma](https://www.figma.com) |
| ⚙️ **Plan de Gestión de la Configuración** | Versionado SemVer, Monorepo y Líneas Base | [6-Plan de Gestión de la Configuración](https://github.com/16th-Tech-Industry/web-vidriera-productiva/wiki/6%E2%80%90Plan-de-Gesti%C3%B3n-de-la-Configuraci%C3%B3n-(PGC)) |
| 🌿 **Estructura de Trabajo y Git** | Flujo Feature Branching, Commits y PRs | [3 Documentacion](https://github.com/16th-Tech-Industry/web-vidriera-productiva/wiki/3%E2%80%90Documentacion-T%C3%A9cnica-&-Estructura-de-Trabajo) |

*(Nota: actualizá los enlaces directos o nombres de página interna entre corchetes dobles `[[...]]` según los links de tu equipo).*

---

## 👥 Equipo de Desarrollo y Roles

| Integrante | Rol Principal | Responsabilidad sobre el Repositorio |
| :--- | :--- | :--- |
| **Bustos, Bautista** | Project Manager & Backend Developer | Administra el repo, aprueba y ejecuta merges de `dev` a `main`, genera tags de versión. |
| **Ávila, Franco** | UI/UX Designer & Frontend Developer | Diseña prototipos en Figma y maqueta vistas y componentes en React. |
| **Juarez, Valentín** | Frontend Developer & QA Tester | Desarrolla componentes de Dashboard, mapa provincial y ejecuta pruebas de navegación SPA. |
| **Coraspe Bueno, Heyme** | Database Administrator (DBA) | Modela esquemas relacionales, scripts DDL/DML y optimización en Oracle SQL (`/db`). |
| **Giraudo, Guillermo** | DevOps & Cloud Engineer | Diseña y mantiene Dockerfiles, `docker-compose` y la infraestructura monolítica. |
| **Cañas, Luciano** | Fullstack Developer & Documenter | Desarrolla endpoints de soporte, mantiene `CHANGELOG.md` y documentación OpenAPI. |

---

## 🛠️ Stack Tecnológico

* **Frontend:** React (Vite + TypeScript) — Single Page Application (SPA), arquitectura basada en componentes modulares.
* **Backend:** FastAPI (Python) — Rutas asíncronas de alto rendimiento, validadores Pydantic, WebSockets y Swagger.
* **Base de Datos:** Oracle Database (`USR_VIDRIERA_PROD`) — Motor corporativo/gubernamental de alta disponibilidad.
* **DevOps:** Docker & Docker Compose — Empaquetado monolítico listo para infraestructura ministerial.

---

## 🚀 Entorno y Ejecución Rápida

### Desarrollo Local (Frontend)
```bash
git checkout dev
npm install
npm run dev
# URL local: http://localhost:5173
# Credenciales dev: admin@admin.com / Admin987654