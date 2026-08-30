# Estructura de Trabajo del Repositorio
## Proyecto: Córdoba Vidriera Productiva

---

## 1. Estrategia de ramas

El equipo adopta **Feature Branching** (ramificación por funcionalidad) sobre dos ramas permanentes, en lugar de un GitFlow completo:

- **`main`**: rama estable. Solo recibe merges desde `dev` una vez validado el Sprint. Cada merge a `main` genera un tag de versión (ver PGC).
- **`dev`**: rama de integración. Todas las features terminadas se integran acá primero para probarse en conjunto antes de pasar a `main`.
- **`feature/<módulo>-<descripción-corta>`**: una rama por tarea/historia de usuario (ej: `feature/dashboard-admin-sidebar`, `feature/auth-login-cidi`).
- **`fix/<módulo>-<descripción-corta>`**: para corrección de bugs puntuales (ej: `fix/navbar-dropdown-mobile`).

**Por qué esta estrategia y no GitFlow completo:** GitFlow (con ramas `release/` y `hotfix/` adicionales) está pensado para productos con múltiples versiones en producción simultáneamente y ciclos de release largos. Este proyecto tiene un equipo de 6 personas, un cronograma de 6 semanas y una sola versión en producción al final (para el Ministerio), por lo que agregar esa complejidad no aporta valor y sí introduce fricción. Feature Branching sobre `main`/`dev` da la trazabilidad necesaria (una rama = una tarea) sin sobrecargar el flujo de un equipo chico trabajando por Sprints.

## 2. Convenciones acordadas

### Mensajes de commit
Se usa el formato de **Conventional Commits**: `tipo(alcance): descripción breve`

Tipos utilizados: `feat` (nueva funcionalidad), `fix` (corrección de bug), `docs` (documentación), `style` (cambios de estilo/CSS sin lógica), `refactor`, `test`, `chore` (tareas de mantenimiento/config).

Ejemplos:
```
feat(dashboard): agregar sidebar colapsable
fix(navbar): corregir dropdown que desaparecía en mobile
docs(pgc): agregar plan de gestión de configuración
```

### Nomenclatura de ramas
`tipo/modulo-descripcion-corta`, todo en minúsculas y con guiones medios: `feature/mapa-geolocalizacion`, `fix/login-validacion-cidi`.

### Proceso de revisión antes de integrar (Pull Request)
1. El integrante abre un PR desde su rama `feature/...` o `fix/...` hacia `dev`.
2. El PR debe describir brevemente qué resuelve y, si aplica, un link a la Issue/Sub-Issue del Product Backlog.
3. Al menos **un integrante distinto al autor** revisa y aprueba el PR antes del merge (par revisor rotativo según el módulo afectado).
4. Solo el/la Project Manager (o el DevOps en el caso de configuración de despliegue) aprueba los merges de `dev` hacia `main`, y es quien crea el tag de versión correspondiente.

## 3. Roles y responsabilidades sobre el repositorio

| Integrante | Rol | Responsabilidad sobre el repositorio |
|---|---|---|
| Bustos, Bautista | Project Manager & Backend Developer | Administra el repositorio, aprueba y ejecuta los merges de `dev` a `main`, crea los tags de versión. |
| Ávila, Franco | UI/UX Designer & Frontend Developer | Abre y revisa PRs de ramas `feature/` del frontend (React). |
| Juarez, Valentín | Frontend Developer & QA Tester | Valida (QA) las ramas antes de aprobar su merge a `dev`; ejecuta pruebas de navegación de la SPA. |
| Coraspe Bueno, Heyme | Database Administrator (DBA) | Gestiona las ramas y PRs relacionados a `/db` (esquemas, migraciones, procedimientos Oracle). |
| Giraudo, Guillermo | DevOps & Cloud Engineer | Mantiene los archivos de configuración Docker y despliegue; revisa PRs relacionados a infraestructura. |
| Cañas, Luciano | Fullstack Developer & Documenter | Mantiene actualizado `CHANGELOG.md` y la documentación en `/docs`; revisa PRs de endpoints de soporte. |
