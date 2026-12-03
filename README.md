# Hola, soy Renzo Valencia Pinedo 

**Desarrollador Full-Stack & Mobile** | Bachiller en Ingeniería de Sistemas y Computación — Chiclayo, Perú.

Diseño y despliego plataformas **End-to-End** (APIs REST/WebSockets, aplicaciones web y apps móviles) enfocadas en **arquitectura offline-first**, **telemetría GPS en tiempo real**, **Sistemas de Información Geográfica (GIS)** y **pipelines ETL**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/renzo-valencia-801682258/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:renzovalencia195@gmail.com)

---

## Proyectos Destacados en Producción (Sector Eléctrico — ENSA)

> **Nota:** El código fuente de estos sistemas pertenece a repositorios corporativos privados. A continuación detallo la arquitectura y los principales retos técnicos resueltos en cada plataforma.

### 1. Sistema de Auditoría y Telemetría de Conexiones Clandestinas
**Stack:** `Flutter` · `Dart` · `FastAPI` · `React` · `PostgreSQL (Supabase)`
* **App Móvil Offline-First:** Desarrollada en Flutter (`Riverpod`, `SQFlite`) para más de 10 usuarios operativos, con sincronización transaccional por etapas de fotos, notas de voz y GPS sin pérdida de evidencias en zonas sin cobertura.
* **Telemetría GPS Optimizada:** Rastreo en vivo con caché *Write-Through* en RAM y filtrado espacial (*Haversine*, umbral de 10 m) para reducir escrituras en PostgreSQL y disparar alertas automáticas de inactividad (>15 min en radios <20 m).
* **Analítica SQL y Reportes:** Detección de suministros reincidentes mediante *CTEs y SQL Window Functions*, conversión asíncrona de imágenes (`HEIC` a `JPEG`) y exportación ejecutiva en Excel (`OpenPyXL`).

### 2. Sistema Core de Despacho de Interrupciones Eléctricas
**Stack:** `Node.js` · `Express` · `TypeScript` · `PostGIS` · `Socket.io` · `React` · `React Native (Expo)`
* **Centro de Control GIS en Tiempo Real:** Cartografía en `React-Leaflet` y `HTML5 Canvas` con mapas de calor ponderados, renderizado adaptativo por zoom y asignación masiva de cuadrillas mediante polígonos (*algoritmo Ray-Casting*).
* **Telemetría Dual (<15 s):** Integración simultánea de rastreadores vehiculares por hardware (API MiCODUS) y app móvil vía WebSockets, priorizando órdenes por cercanía (*Haversine*) con navegación nativa giro a giro en Google Maps.
* **Ingesta ETL y BI:** Procesamiento masivo de reportes históricos en Excel, dashboards de subestaciones críticas (SED) y seguridad JWT/RBAC multi-sede.

### 3. Plataforma de Control y Analítica de Pérdidas Eléctricas
**Stack:** `Python` · `FastAPI` · `MySQL` · `React` · `Pandas` · `NumPy` · `Scikit-Learn` · `GeoPandas`
* **Pipelines ETL y Detección de Anomalías:** Clasificación heurística de reportes con *rollback* por lotes para auditar desbalances de energía superiores al 30% aplicando validación estacional interanual (*YoY*).
* **Optimización Geoespacial:** Reducción del **88%** en transferencia cartográfica KMZ/GeoJSON (de 25 MB a 3 MB) mediante compresión GZip e indexación en memoria `O(1)`.
* **Ruteo Inteligente con ML:** Zonificación de cuadrillas con `K-Means` y secuencia óptima de visitas con *Nearest Neighbor*, dashboards en `Recharts` y reportes automatizados en `OpenPyXL`.

---

## Stack Tecnológico

| Área | Tecnologías |
| :--- | :--- |
| **Lenguajes** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) |
| **Backend & APIs** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=flat-square&logo=socketdotio&logoColor=white) ![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white) |
| **Frontend & GIS** | ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Leaflet](https://img.shields.io/badge/Leaflet_GIS-199900?style=flat-square&logo=leaflet&logoColor=white) |
| **Mobile** | ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) ![React Native](https://img.shields.io/badge/React_Native-61DAFB?style=flat-square&logo=react&logoColor=black) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) |
| **Bases de Datos & Cloud** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_&_PostGIS-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black) |
| **Data & ML** | ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) |

---

## Contacto

Abierto a oportunidades como **Desarrollador Full-Stack, Front End, Backend o Mobile**.  
Si deseas conocer más detalles técnicos o conversar sobre una vacante, escríbeme por [LinkedIn](https://www.linkedin.com/in/renzo-valencia-801682258/) o a `renzovalencia195@gmail.com`.
