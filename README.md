# ⚽ Mundial 2026 — Arquitectura Técnica de una PWA en producción

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-async-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-cache-DC382D?logo=redis&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-Service%20Worker-5A0FC8?logo=pwa&logoColor=white)
![Status](https://img.shields.io/badge/Estado-Finalizado%20con%20éxito-brightgreen)
![License](https://img.shields.io/badge/Licencia-Propietaria-lightgrey)

Arquitectura y diseño técnico de una **Progressive Web App de resultados en tiempo real** desarrollada para el Mundial 2026, con sistema de porra/quiniela entre usuarios. Este repositorio documenta las decisiones de arquitectura, infraestructura y producto — el código fuente de producción es privado.

> 📊 **En producción durante el torneo completo (13 junio – 20 julio 2026): 402 usuarios activos, 508 usuarios nuevos, más de 10.000 eventos registrados**, con alcance desde Córdoba hasta Suecia e Irlanda.

---

## 🎯 Objetivo del proyecto

Ofrecer una PWA instalable con resultados del Mundial 2026 en tiempo real, más una capa social de competición entre usuarios:

- Resultados y estadísticas en directo por partido
- Sistema de "porra" (quiniela) con ranking en vivo entre usuarios registrados
- Animaciones de celebración dinámicas según el resultado real (final)
- Sección de patrocinadores locales
- Instalable como app nativa (PWA) desde el navegador

---

## 🧠 Arquitectura general

```mermaid
flowchart LR
    Client["PWA / Navegador"] -->|HTTPS| Nginx["Nginx (reverse proxy + Let's Encrypt)"]
    Nginx --> Uvicorn["Uvicorn (worker ASGI)"]
    Uvicorn --> FastAPI["App FastAPI"]
    FastAPI --> DB[("PostgreSQL 16")]
    FastAPI --> Redis[("Redis (caché)")]
    FastAPI --> Scheduler["APScheduler (live_sync / full_sync / resolve_porra cada 60s)"]
    Scheduler -->|"football-data.org API v4"| External["API externa de datos deportivos"]
```

### Backend
- **Python 3.x** + **FastAPI** (async)
- **Uvicorn** como servidor ASGI
- **PostgreSQL 16** — persistencia de partidos, usuarios, apuestas y ranking
- **Redis** — caché de datos en vivo
- **APScheduler** — sincronización periódica de resultados en tiempo real (cada 60s) y resolución automática de la porra

### Frontend
- **PWA** con Service Worker (instalable, funciona offline para contenido cacheado)
- SPA en HTML/CSS/JS vanilla (sin framework) — una única plantilla servida por FastAPI

### Infraestructura
- VPS Linux (Hetzner)
- Nginx como reverse proxy con HTTPS (Let's Encrypt)
- Despliegue exclusivamente vía Git (`git pull` en servidor, sin `scp`)
- Analítica con Google Analytics 4

---

## 🏆 Sistema de porra (quiniela)

- 23 partidos configurados a lo largo del torneo (fase de grupos, eliminatorias, semifinales, 3º puesto y final)
- 14 usuarios registrados, 164 apuestas totales
- Resolución automática de puntos vía scheduler al finalizar cada partido
- Ranking en vivo ordenado por puntos, con celebración especial al ganador al finalizar el torneo

---

## 🎉 Celebraciones dinámicas

Uno de los retos técnicos más interesantes del proyecto: el sistema detecta en tiempo real el resultado del partido final y dispara automáticamente:

- Un banner de celebración en la pantalla de inicio con el equipo campeón real (leído desde base de datos, no hardcodeado)
- Confeti y animación de bandera
- Revelado del ganador de la porra con su premio
- Sustitución automática de la sección de patrocinadores por un mensaje de agradecimiento

Todo con un mecanismo de prueba aislado (`window.__testFinal(...)` accesible solo por consola del navegador) que permitió verificar el comportamiento en producción **antes** de que el partido terminase de verdad, sin riesgo de disparo accidental para los usuarios reales.

---

## 📊 Resultados reales del proyecto

| Métrica | Dato |
|---|---|
| Usuarios activos | 402 |
| Usuarios nuevos | 508 |
| Eventos registrados | 10.000+ |
| Tiempo medio de interacción | 2 min 18s por usuario |
| Ciudad con más usuarios | Córdoba (110), seguida de Sevilla (91), Madrid (54) |
| Alcance geográfico | España, Suecia, Irlanda |
| Periodo activo | 13 junio – 20 julio 2026 |

---

## 🔄 Estado actual y evolución

El torneo finalizó con España campeona del Mundo 2026. Tras el cierre del evento, el scheduler de sincronización en vivo fue desactivado (todos los datos quedan persistidos en PostgreSQL) y la base técnica del proyecto está siendo reconvertida en una nueva PWA de seguimiento de fútbol multi-competición (ligas europeas, segundas divisiones, copas domésticas y Champions League).

---

## 🛠️ Sobre este repositorio

Este repositorio documenta la **arquitectura y diseño técnico** del proyecto, sin exponer el código fuente completo de producción. El objetivo es mostrar las decisiones de arquitectura, el modelo de datos y los retos técnicos resueltos en una PWA real que operó con éxito durante un evento de alta demanda y visibilidad.

---

## 👨‍💻 Autor

**Alejandro Luque**
Desarrollador Backend Python · SaaS y automatización
📍 Córdoba, España

- 🌐 [sialweb.com](https://sialweb.com)
- 💼 [LinkedIn](https://linkedin.com/in/alejandroluqueextremera)
- 🐙 [GitHub](https://github.com/aluquex)
- ✉️ aluquex@gmail.com
