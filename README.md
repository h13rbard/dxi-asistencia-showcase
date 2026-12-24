<p align="center">
  <img src="./assets/cover.png" alt="dxi-asistencia — Control de asistencia laboral STPS/LFT" width="100%" />
</p>

<h1 align="center">dxi-asistencia</h1>

<p align="center">
  Plataforma de control de asistencia laboral y cumplimiento <strong>STPS / LFT / LFPDPPP</strong>.<br/>
  Arquitectura de grado productivo en Rust, PostgreSQL, hardware biométrico, QR dinámico TOTP y automatización con n8n.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Rust-Axum%200.7-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust Axum" />
  <img src="https://img.shields.io/badge/PostgreSQL-17-336791?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL 17" />
  <img src="https://img.shields.io/badge/SQLx-Async-2B5B84?style=flat-square" alt="SQLx" />
  <img src="https://img.shields.io/badge/Containers-Podman-892CA0?style=flat-square&logo=podman&logoColor=white" alt="Podman" />
  <img src="https://img.shields.io/badge/Reverse%20Proxy-Nginx%20HTTPS-009639?style=flat-square&logo=nginx&logoColor=white" alt="Nginx" />
  <img src="https://img.shields.io/badge/Workflows-n8n%20Outbox-EA4B71?style=flat-square&logo=n8n&logoColor=white" alt="n8n" />
  <img src="https://img.shields.io/badge/RBAC%20Matrix-137%2F137%20PASS-2E7D32?style=flat-square" alt="RBAC 137/137 PASS" />
</p>

<p align="center">
  <em>Repositorio público de arquitectura, galería y documentación funcional. El código fuente es propietario y vive en un repositorio privado.</em>
</p>

-* **Casos de uso detallados:** [docs/casos-de-uso.md](./docs/casos-de-uso.md)--

## ¿Qué problema resuelve?

Muchas empresas siguen registrando asistencia en hojas de cálculo o terminales aisladas, lo que abre la puerta a suplantaciones ("checar por otro"), desorden ante inspecciones laborales y falta de trazabilidad de datos biométricos.

**dxi-asistencia** centraliza todo el ciclo de asistencia en una sola plataforma:

* **Antifraude por diseño:** kiosco con QR dinámico TOTP de corta duración, validación de geocerca GPS (fórmula Haversine) y verificación estricta de identidad en servidor.
* **Cumplimiento laboral y de privacidad (México):** bitácora orientada a **STPS**, cálculo de horas extra bajo **LFT**, consentimiento biométrico **LFPDPPP** y sellos de integridad **SHA-256** por registro.
* **Operación multi-sucursal e híbrida:** convivencia real entre checadores **ZKTeco (ADMS)**, **Hikvision**, kiosco en tablet y checaje móvil para personal presencial, híbrido o remoto.
* **Automatización confiable:** alertas desacopladas mediante el patrón **Transactional Outbox** hacia **n8n** con deduplicación temporal.

---

## Demo visual

<p align="center">
  <img src="./assets/demo/flujo-qr-checaje.gif" alt="Rotación de QR dinámico TOTP y confirmación de asistencia móvil" width="820" />
</p>

---

## Galería del sistema

### Panel administrativo y operación diaria

| Inicio de sesión | Dashboard de KPIs y tiempo real |
| :---: | :---: |
| <img src="./assets/screenshots/01-login.png" alt="Pantalla de acceso" width="440" /> | <img src="./assets/screenshots/02-dashboard-kpis.png" alt="Dashboard de KPIs" width="440" /> |

### Plantilla, edición y expedientes digitales

| Directorio de personal y filtros | Edición completa y modalidades |
| :---: | :---: |
| <img src="./assets/screenshots/03-empleados-tabla.png" alt="Directorio de empleados" width="440" /> | <img src="./assets/screenshots/04-empleado-edicion-modal.png" alt="Modal de edición de empleado" width="440" /> |

| Expediente digital (LFPDPPP / SHA-256) | Gestión de usuarios y roles RBAC |
| :---: | :---: |
| <img src="./assets/screenshots/05-expediente-digital.png" alt="Expediente digital por empleado" width="440" /> | <img src="./assets/screenshots/08-usuarios-roles.png" alt="Gestión de usuarios y roles" width="440" /> |

### Kiosco QR dinámico, app móvil y reportes

| Kiosco QR TOTP en recepción | Checaje móvil con geocerca GPS |
| :---: | :---: |
| <img src="./assets/screenshots/06-kiosco-qr-totp.png" alt="Kiosco QR dinámico TOTP" width="440" /> | <img src="./assets/screenshots/07-app-movil-geocerca.png" alt="Checaje móvil con GPS" width="260" /> |

| Bitácora STPS / horas extra LFT | Verificación automatizada RBAC |
| :---: | :---: |
| <img src="./assets/screenshots/09-reportes-stps.png" alt="Reportes STPS y LFT" width="440" /> | <img src="./assets/screenshots/10-rbac-verificacion.png" alt="Pruebas RBAC PASS=137 FAIL=0 SKIP=0" width="440" /> |

---

## Arquitectura

```mermaid
flowchart LR
    subgraph Clientes["Clientes Web y Móvil"]
        PANEL["Panel Admin / RH / Supervisor"]
        KIOSK["Kiosco QR TOTP<br/>(recepción / tablet)"]
        APP["App Web Móvil<br/>(escaneo QR + GPS)"]
    end

    subgraph Hardware["Terminales Biométricas"]
        ZK["ZKTeco (ADMS Push)"]
        HIK["Hikvision (Webhook)"]
    end

    subgraph API["Backend · Rust / Axum"]
        AUTH["Capa RBAC<br/>JWT HttpOnly · API Key Bot"]
        CORE["Dominio de asistencia<br/>TOTP · Haversine · SHA-256 · Outbox"]
    end

    DB[("PostgreSQL 17")]
    N8N["n8n<br/>Alertas y automatizaciones"]

    PANEL --> AUTH
    KIOSK --> AUTH
    APP --> AUTH
    ZK --> CORE
    HIK --> CORE
    AUTH --> CORE
    CORE --> DB
    CORE -.->|Outbox deduplicado| N8N
    N8N -->|X-Dxi-Api-Key| AUTH
```

### Decisiones técnicas clave

* **Backend compilado y seguro:** Rust con Axum y SQLx asíncrono para baja latencia, tipado fuerte y consultas parametrizadas contra PostgreSQL 17.
* **Autenticación endurecida:** sesiones web en cookies **`HttpOnly`** (no expuestas a `localStorage`), CORS restringido por origen y clave dedicada de solo lectura/auditoría para automatizaciones.
* **Cero confianza en el cliente:**
  * Una cuenta `KIOSCO` solo puede emitir tokens QR de su propia sucursal.
  * Una cuenta `EMPLEADO` no envía su identidad como verdad absoluta: el servidor deriva su `empleado_id` directamente del JWT y rechaza intentos de suplantación (`403`).
* **Integración biométrica real:** soporte para push ZKTeco ADMS, eventos Hikvision y monitoreo TCP de disponibilidad de terminales con registro de último latido.
* **Resiliencia en notificaciones:** eventos como intentos fuera de geocerca o alertas de integridad pasan por una tabla **Outbox** con deduplicación temporal antes de despacharse a n8n.
* **Frontend ligero sin frameworks pesados:** HTML5, CSS y JavaScript modular (ES Modules) servido detrás de Nginx con HTTPS y unificación de origen.

---

## Matriz de control de acceso (RBAC)

El sistema implementa cinco perfiles de usuario más un canal de automatización controlado, verificado con una suite automatizada de **137 pruebas (`PASS=137 · FAIL=0 · SKIP=0`)**:

| Capacidad | `ADMIN` | `RH` | `SUPERVISOR` | `KIOSCO` | `EMPLEADO` | Bot n8n |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| KPIs, últimos fichajes y estado en tiempo real | Sí | Sí | Sí | — | — | Solo tiempo real |
| Bitácora STPS y horas extra LFT | Sí | Sí | Sí | — | — | Sí |
| Exportación CSV de nómina | Sí | Sí | — | — | — | — |
| Gestión de personal, consentimiento y expedientes | Sí | Sí | — | — | — | — |
| Catálogos (centros, departamentos, turnos) | Lectura/Escritura | Lectura/Escritura | Solo lectura | — | — | — |
| Configuración de empresa | Lectura/Escritura | Solo lectura | — | — | — | — |
| Terminales biométricas y diagnóstico TCP | Sí | — | — | — | — | — |
| Auditoría de integridad SHA-256 | Sí | Sí | — | — | — | Sí |
| Generación de QR dinámico TOTP | Sí | — | — | Solo su centro | — | — |
| Checaje QR móvil con GPS | Sí | — | — | — | Solo su registro | — |

---

## Stack tecnológico

| Capa | Tecnologías |
|---|---|
| **Backend & API** | Rust, Axum 0.7, Tokio, SQLx, Serde, Tower-HTTP |
| **Base de datos** | PostgreSQL 17 |
| **Frontend** | HTML5, CSS3, JavaScript (ES Modules), QRCode / Html5Qrcode |
| **Hardware biométrico** | ZKTeco (ADMS Push), Hikvision (Webhooks) |
| **Automatización** | n8n + patrón Transactional Outbox |
| **Infraestructura** | Linux, Podman, Nginx (HTTPS / reverse proxy) |
| **Seguridad y cumplimiento** | JWT en cookies `HttpOnly`, RBAC por middleware y extractor, TOTP, Haversine GPS, sellos SHA-256, consentimiento biométrico LFPDPPP |

--- 

## Arquitectura y flujos

### Arquitectura general del sistema
![Arquitectura del sistema dxi-asistencia](./assets/diagrams/arquitectura-sistema.svg)

### Flujo anti-suplantación (QR TOTP + Geocerca GPS)
![Flujo de checaje con QR TOTP y geocerca Haversine](./assets/diagrams/flujo-qr-geocerca.svg)

### Alertas resilientes (Transactional Outbox + n8n)
![Flujo Transactional Outbox con worker Rust y n8n](./assets/diagrams/flujo-outbox-n8n.svg)

---

## Estado del proyecto y demostraciones

* **Estado:** Core funcional y matriz RBAC verificada (`137/137` pruebas en verde). En preparación para despliegue productivo unificado bajo HTTPS con Podman y Nginx.
* **¿Te interesa una demo en vivo, implementación a medida o hablar sobre el perfil técnico?**
  * Desarrollado por **CORE-76 CONSULTING** — [core-77.com](https://core-76.com)
