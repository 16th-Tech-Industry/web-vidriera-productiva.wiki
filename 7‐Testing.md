# Verificación y Validación de programas
## Plan de Pruebas
 
Documento maestro que contiene la estrategia de pruebas, alcance, criterios de aceptación y entregables del proyecto.
 
[Plan de Pruebas de Software](https://docs.google.com/document/d/1WNidR3-DGpKCicXDQYRxpILKtuMfK14s/edit?usp=sharing&ouid=117368072453478349062&rtpof=true&sd=true)
 
## Planilla de Casos de Prueba
 
Registro detallado de todos los casos de prueba ejecutados, con resultados reales, estados y evidencias.
 
[Planilla de Casos de Prueba](https://docs.google.com/spreadsheets/d/1ENyRXLkmyaJzQcB2Sb0phZQG56cvTZKT/edit?usp=drive_link&ouid=117368072453478349062&rtpof=true&sd=true)
 
## Casos de Pruebas - Ejemplos
 
Ejemplos de estructura y redacción de casos de prueba para los módulos principales (Ingreso sin Registro, Login, CRUD, Base de Datos).
 
[Casos de Pruebas Ejemplos](https://docs.google.com/document/d/1avwx6CxjmgCRuO7uTZV56Uy2qJyY3SYh/edit?usp=sharing&ouid=117368072453478349062&rtpof=true&sd=true)
 
## Documentación de Testing y Control de Calidad — Sprint 4

#1. Resumen de la Estrategia de Pruebas En este Sprint 4, el esfuerzo de calidad evoluciona hacia una estrategia de automatización en tres capas apoyada en una pirámide de testing bien definida, además de incorporar la evaluación y corrección de accesibilidad web.

Capa 1 - Backend (FastAPI / Pytest):* Pruebas unitarias y de integración sobre los endpoints y esquemas de validación de datos utilizando pytest y TestClient.

Capa 2 - Contrato de API (Postman / Newman):** Automatización de pruebas de caja negra y contrato de la API mediante colecciones v2.1 ejecutadas con Newman, generando reportes en formato HTML y JUnit.

Capa 3 - End-to-End (Playwright):* Pruebas E2E sobre la aplicación frontend (React) aplicando el patrón Page Object Model (POM) para cubrir los flujos críticos del usuario y la vista pública.

Evaluación de Accesibilidad:Auditorías automatizadas y manuales bajo el estándar WCAG 2.2 nivel AA utilizando axe-core y Google Lighthouse.

#2. Herramientas y Stack Tecnológico *Backend:Pytest, TestClient, FastAPI.

API Testing:Postman v2.1, Newman (con reporteros HTML y JUnit).
E2E Testing:Playwright con Page Object Model (POM).
Accesibilidad: Google Lighthouse y axe-core.
Gestión y Control:Git, GitHub Actions, Tablero Kanban / Milestones de GitHub.

#3. Matriz de Cobertura y Trazabilidad (Sprint 4) La trazabilidad entre los requerimientos, los casos de prueba manuales de la planilla y las pruebas automatizadas se estructura de la siguiente manera:

*Módulo de Autenticación y Registro (AUT-BE-xx / AUT-API-xx):Validados mediante tests en FastAPI y colecciones de Postman/Newman. *Flujos Críticos E2E (AUT-E2E-01 a AUT-E2E-07):Cubiertos por las suites de Playwright con evidencias de ejecución (reportes, capturas y trazas de fallos). Accesibilidad (ACC-01 a ACC-05):Auditoría completa de las 13 vistas principales (Landing, Login, Registro, Panel de Usuario, Productos, Eventos y Panel Administrador) logrando el 100% de aprobación en modo claro y oscuro.

#4. Responsables del Equipo ("16th Tech Industry") Bautista Bustos:Project Manager & Backend Dev. Franco Ávila:UI/UX Designer & Frontend Dev. Valentín Juárez:QA Tester & Frontend Dev. *Heyme Coraspe Bueno: DBA. Guillermo Giraudo:DevOps & Cloud Engineer. Luciano Cañas:Fullstack Dev & Documenter.

---
## Informe de Accesibilidad Web
https://docs.google.com/document/d/1ditkJjIOnZHQCSuuR187Fb-udCHzoBONsoMchk3E_uc/edit?tab=t.0 

## Poster
https://drive.google.com/file/d/15SB-6w_GuCq6PEv3t8spC4EbgseKQ1Xe/view?usp=sharing 

## Proyecto ABP
https://docs.google.com/document/d/1DKwWtbbAeO0ex9wLNH8mS4ygb7CRzhes/edit?usp=sharing&ouid=117368072453478349062&rtpof=true&sd=true

## Presentación
https://docs.google.com/presentation/d/1orXwwnIZuQLD-XHD2aEw-TrmbAX1583Y/edit?usp=sharing&ouid=113635300833762174111&rtpof=true&sd=true 


*Última actualización:29/10/2026  
*Proyecto:Córdoba Vidriera Productiva