# Plan de Gestión de la Configuración (PGC)
🔗 https://docs.google.com/document/d/1HCQaE12mq5kq9_av9NAJcGNjqvGEMMCeZ4YmMFtUosY/edit?tab=t.0#heading=h.4x0gmg7c60of

**Proyecto:** Digitalización y Gestión Integral del Programa "Córdoba Vidriera Productiva"  
**Equipo:** Ávila Franco Ivan, Bustos Bautista, Cañas Luciano Adolfo, Coraspe Bueno Heyme Geraldine, Giraudo Guillermo, Juarez Valentín  
**Repositorio:** `web-vidriera-productiva`

---

## 1. Criterio de Versionado del Producto
El equipo adopta **Versionado Semántico (SemVer)** bajo el formato `vMAJOR.MINOR.PATCH` (ej: `v1.2.0`), coordinado con las entregas planificadas en los Sprints de la EDT:

* **MAJOR (Versión Mayor):** Se incrementa cuando se realizan modificaciones estructurales críticas o cambios incompatibles en los contratos de la API de FastAPI, esquemas principales de la base de datos Oracle o arquitectura general que rompan retrocompatibilidad. La entrega final del proyecto para el Ministerio/ISPC se etiqueta como `v1.0.0`.
* **MINOR (Versión Menor):** Se incrementa al cerrar cada Sprint formal al incorporar nuevas funcionalidades completas y retrocompatibles (tales como la integración del mapa interactivo provincial, autenticación/CRUD del Core o el módulo de notificaciones).
* **PATCH (Versión de Parche):** Se incrementa para correcciones de bugs, optimizaciones en componentes de UI en React o ajustes menores de mantenimiento que no alteran la funcionalidad principal ni agregan nuevos contratos.

Cada versión estable se asocia a un tag de Git (`git tag`) sobre la rama `main`, garantizando que cualquier integrante o stakeholder pueda recuperar el estado exacto del sistema en ese punto.

### Mapeo de Versiones con los Sprints de la EDT

| Versión | Sprint / Hito | Alcance / Entregable |
| :--- | :--- | :--- |
| **v0.1.0** | Cierre Sprint 1 | Diseño y Modelado (Wireframes Figma, diagramas de flujo/casos de uso, esquemas relacionales preliminares). |
| **v0.2.0** | Cierre Sprint 2 | Core del Sistema (Autenticación, validaciones Pydantic, CRUD de productores, Dashboard funcional). |
| **v0.3.0** | Cierre Sprint 3 | Módulos Avanzados (Mapa interactivo/geolocalización, WebSockets, servicio de notificaciones y correos). |
| **v1.0.0** | Cierre Sprint 4 | Entrega Final y Cierre (QA, empaquetado monolítico Docker, manuales técnicos y documentación final). |

---

## 2. Componentes del Producto y Organización en el Repositorio
El proyecto se organiza bajo la modalidad de **monorepo**, estructurando los elementos en capas modulares independientes para permitir el trabajo en paralelo y la sincronización directa entre los integrantes del equipo:

| Componente | Carpeta | Descripción Técnica |
| :--- | :--- | :--- |
| **Frontend** | `/frontend` | SPA desarrollada en **React (Vite + TypeScript)** con arquitectura de componentes modulares reutilizables. Incluye Login, Registro, Recuperación de contraseña, Mapa Interactivo y Dashboard Administrador (`/src/components`). |
| **Backend** | `/backend` | API asíncrona construida en **FastAPI**, estructurada con rutas modulares, validadores de esquemas con **Pydantic** y documentación interactiva automática en **OpenAPI / Swagger**. |
| **Base de Datos** | `/db` | Scripts DDL/DML de modelado, migraciones y procedimientos almacenados para el motor relacional **Oracle SQL** (esquema `USR_VIDRIERA_PROD`). |
| **Despliegue** | `/docker` | Archivos de configuración, `docker-compose` y Dockerfiles diseñados para el empaquetado y despliegue unificado de la solución. |
| **Documentación** | `/docs` | Propuesta técnica, PGC, `CHANGELOG.md`, manuales de usuario y técnicos, diagramas UML/EDT, Customer Journey Map y enlaces a tableros/Figma. |

*Nota:* No se utilizan submódulos de Git; todos los componentes se versionan de forma unificada en el repositorio para agilizar la integración continua del equipo.

---

## 3. Criterio para el Establecimiento de Líneas Base (Baseline)
Una versión se congela formalmente como **Línea Base** cuando se cumplen simultáneamente los siguientes criterios:

1. **Integración formal de código:** La rama `dev` es mergeada a la rama `main` mediante un Pull Request (PR) revisado y aprobado por al menos un integrante distinto al autor.
2. **Cumplimiento de la Definition of Done (DoD):** El incremento no presenta errores críticos de compilación ni ejecución, cumple los estándares de código limpio del equipo, cuenta con validaciones/pruebas superadas y está documentado en los issues/sub-issues correspondientes.
3. **Validación de Criterios de Aceptación:** El incremento funcional es validado manualmente frente a los criterios de aceptación del Sprint durante la reunión de revisión con el equipo y stakeholders.
4. **Etiquetado (Tagging) y Registro:** Se genera la etiqueta oficial en Git (`git tag vX.Y.Z`) sobre el commit de merge en `main` y se registran detalladamente los cambios en el archivo `CHANGELOG.md`.

A partir de este punto, la versión se considera un punto de referencia estable e inalterable, sirviendo como respaldo seguro ante cualquier regresión en fases posteriores de desarrollo.