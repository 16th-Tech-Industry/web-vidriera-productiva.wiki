[text](url)https://docs.google.com/document/d/1im3CpiyLif4TxP4kEzbHuv5oOgdJWVdS/edit
# 📚 Documentación Técnica & Estructura de Trabajo

---

## 🌿 1. Estrategia de Ramas (Feature Branching)

El equipo utiliza un modelo de **Feature Branching** estructurado sobre dos ramas permanentes:

* **`main`**: Rama estable de producción. Solo recibe código desde `dev` al cerrar un Sprint mediante PR aprobado.
* **`dev`**: Rama central de desarrollo e integración continua (QA).
* **`feature/<módulo>-<descripción>`**: Ramas individuales para nuevas funcionalidades (ej: `feature/dashboard-sidebar`).
* **`fix/<módulo>-<descripción>`**: Ramas para corrección de bugs puntuales (ej: `fix/navbar-mobile`).

```mermaid
flowchart TD
    subgraph DEV_TEAM ["👥 Ramas Personales"]
        F["🌿 Franco-dev (Frontend)"]
        V["🌿 valen-dev (Dashboard/QA)"]
        B["🌿 bauti_dev (Backend/PM)"]
        L["🌿 lcanas-dev (Fullstack/Doc)"]
        G["🌿 guillermo_dev (DevOps/Docker)"]
        H["🌿 heyme_dev (Database/DBA)"]
    end

    DEV["🚀 dev (Integración / QA)"]
    MAIN["⭐ main (Producción)"]

    F --> DEV
    V --> DEV
    B --> DEV
    L --> DEV
    G --> DEV
    H --> DEV

    DEV -- "Pull Request + Review" --> MAIN