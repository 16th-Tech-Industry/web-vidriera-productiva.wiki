[text](url)https://docs.google.com/document/d/1im3CpiyLif4TxP4kEzbHuv5oOgdJWVdS/edit
# 📚 Documentación Técnica & Estructura de Trabajo

---

## 🌿 1. Estrategia de Ramas (Feature Branching)

El equipo adopta un modelo de Feature Branching estructurado sobre dos ramas permanentes:

* **main**: Rama estable de producción. Solo recibe merges desde dev al finalizar y validar un Sprint mediante Pull Request aprobado.
* **dev**: Rama central de integración continua y QA. Todas las features terminadas convergen acá para probarse en conjunto antes del paso a main.
* **feature/<módulo>-<descripción-corta>**: Ramas individuales por tarea o historia de usuario.
* **fix/<módulo>-<descripción-corta>**: Ramas para corrección de bugs puntuales.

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
```

---

## 📝 2. Convenciones de Código y Commits

Se adopta el estándar Conventional Commits bajo el formato: tipo(alcance): descripción breve

* feat(...): Nueva funcionalidad añadida.
* fix(...): Corrección de un error o fallo técnico.
* docs(...): Modificaciones exclusivas en documentación.
* style(...): Cambios visuales o de formato CSS sin alterar la lógica.
* refactor(...): Reestructuración o limpieza de código sin alterar su comportamiento.
* test(...): Incorporación o ajuste de pruebas unitarias/integrales.
* chore(...): Tareas de mantenimiento, configuración de dependencias o Docker.

### Ejemplos de uso:
- feat(dashboard): agregar sidebar colapsable
- fix(navbar): corregir dropdown que desaparecía en mobile
- docs(pgc): agregar plan de gestión de configuración
- chore(docker): actualizar dependencias del contenedor

### Nomenclatura de ramas:
Formato: tipo/modulo-descripcion-corta (todo en minúsculas y separado por guiones medios)
- feature/mapa-geolocalizacion
- fix/login-validacion-cidi

### Proceso de revisión (Pull Request):
1. El integrante abre un PR desde su rama feature/... o fix/... hacia dev.
2. El PR debe describir brevemente los cambios y vincularse a la Issue correspondiente del Backlog.
3. Al menos un integrante distinto al autor revisa y aprueba el PR antes de realizar el merge a dev.
4. Solo el Project Manager (o DevOps para despliegue) aprueba los merges de dev a main y genera el tag de versión formal.

---

## 📐 3. Patrones de Diseño Aplicados

* **Singleton (Creacional):** Gestión centralizada del pool de conexiones hacia Oracle SQL (USR_VIDRIERA_PROD) para evitar aperturas redundantes.
* **Factory Method (Creacional):** Creación dinámica y modular de reportes administrativos en formatos PDF o Excel.
* **Facade & Adapter (Estructural):** Interfaz unificada para el consumo de endpoints en dashboards y traducción de coordenadas externas a la estructura relacional local (ZONAS / DEPARTAMENTOS).
* **Observer & Strategy (Comportamiento):** Manejo de la reactividad del cliente ante eventos de interfaz y encapsulamiento modular de las reglas de validación de archivos (imágenes/PDFs).

## 4. Informe Avance Proyecto Sprint 4
https://docs.google.com/document/d/1n6we8NyHipTo9mkgYM7Pdub9kusfDyG5/edit?usp=sharing&ouid=113635300833762174111&rtpof=true&sd=true