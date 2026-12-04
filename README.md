<div align="center">

# corporate-app · ERP corporativo

**Compras, activos, Service Desk ITIL v4 y personas en una sola plataforma.**
**Microservicios, alta disponibilidad, seguridad y observabilidad desde el primer día.**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-Tailwind_v4-61DAFB?logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-AG-CC2927?logo=microsoftsqlserver&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Prometheus_·_Loki-F46800?logo=grafana&logoColor=white)

**[📄 Ver dossier](https://xkh4n.github.io/corporate-app-showcase/)** · **[⬇️ Dossier en PDF](docs/dossier.pdf)** · **[💼 Kit LinkedIn](linkedin/)**

</div>

> [!NOTE]
> Este repositorio es una **vitrina** del proyecto. El código fuente de `corporate-app` es
> **privado** porque está en desarrollo activo y ya opera con funcionalidades reales.
> Si quieres ver una demo en vivo o conversar sobre la arquitectura, escríbeme por
> [LinkedIn](https://www.linkedin.com/in/orojasg/) o abre un *issue* en este repositorio.

---

## ¿Qué es?

`corporate-app` es un **ERP corporativo** construido desde cero para resolver la operación
diaria de una empresa: quién pide qué, quién lo aprueba, a quién se le compra, dónde está cada
equipo, cuánto vale, quién lo tiene y qué pasa cuando falla.

Cubre el ciclo completo **solicitud → compra → recepción → activo → soporte → baja**, con
trazabilidad de punta a punta y permisos granulares por rol.

## En números

| | |
|---|---|
| **~74.000** líneas de TypeScript | **215** endpoints REST |
| **90** pantallas React | **159** permisos RBAC (recurso + acción) |
| **54** modelos de datos | **4** motores de base de datos, todos replicados |
| **5** stacks Docker Compose independientes | **3** réplicas de API detrás de NGINX |
| **3** ambientes (`dev` / `test` / `prod`) aislados y validados en vivo | **19** planes de diseño aprobados antes de codificar |

## Módulos

| Módulo | Qué resuelve |
|---|---|
| 🛒 **Compras end-to-end** | `Solicitud → Cotización → Autorización → Orden de Compra → Recepción`, con máquina de estados, folios que nunca se reutilizan, aprobador asignado y envío automático de la OC al proveedor. |
| 🏷️ **Gestión de activos** | Kardex con costo promedio móvil, etiquetas **ZPL**, asignación a colaboradores, acta de entrega en **PDF**, movimientos, devoluciones con guía de despacho y carga masiva por **CSV** tolerante a caídas. |
| 📋 **Toma de inventario** | Auditoría física por TAG (lector USB/Bluetooth) o serie: actualiza, crea o marca faltantes, y genera informe PDF y etiquetas nuevas. |
| 📊 **Contabilidad de activos** | Política contable, clasificación activo fijo / gasto, costeo, capitalización, depreciación mensual y baja contable. |
| 🎧 **Service Desk ITIL v4** | Incidentes, solicitudes, problemas, cambios con CAB y base de conocimiento. SLA en horario hábil con feriados, matriz urgencia × impacto, grupos de soporte y auditoría. |
| 👥 **Personas y remuneraciones** | Personas ≠ cuentas de acceso, contratos, gratificación legal, AFP, Isapre, CCAF y mutualidades con tasas versionadas por vigencia. |
| 🤝 **Terceros** | Clientes y proveedores sobre una entidad base común (sin duplicar razón social ni RUT). |
| 🔐 **Identidad y acceso** | Sesión + JWT en el mismo guard, rotación de refresh tokens, MFA, historial de contraseñas, invalidación inmediata de sesiones y menú dinámico según permisos. |

## Arquitectura

```mermaid
flowchart LR
    U([Usuario]) -->|HTTPS| F[NGINX + React 19]
    F -->|HTTPS| N[NGINX TLS]
    N --> A1[API 1] & A2[API 2] & A3[API 3]
    A1 & A2 & A3 --> PG[(PostgreSQL<br/>RBAC · activos)]
    A1 & A2 & A3 --> MS[(SQL Server AG<br/>PII · compras)]
    A1 & A2 & A3 --> MG[(MongoDB RS<br/>catálogo)]
    A1 & A2 & A3 --> RD[(Redis<br/>sesiones · tiempo real)]
    A1 & A2 & A3 --> M[Mailer] -->|SMTP| I((Internet))
    P[Prometheus · Loki · Grafana] -.-> A1 & A2 & A3
```

**Cada dato vive en el motor que corresponde a su sensibilidad**, no al que era más cómodo:

- **SQL Server con Availability Group** → datos personales y flujo de compras (consistencia fuerte).
- **PostgreSQL con streaming replication** → RBAC y activos (relacional puro).
- **MongoDB replica set** → catálogo de productos (esquema flexible: variantes y atributos).
- **Redis primario + réplica** → sesiones, refresh tokens, límites de tasa y estado de procesos largos.

## Decisiones de ingeniería que vale la pena contar

- **Multi-réplica de verdad.** Migraciones y *seeds* idempotentes y seguros frente a 3 réplicas
  arrancando al mismo tiempo contra una base vacía. Se encontró y corrigió una condición de
  carrera real en la migración de SQL Server.
- **Procesos largos que sobreviven a caídas.** La carga masiva de activos guarda su avance en
  Redis: si una réplica muere, otra la retoma donde iba, sin duplicar filas.
- **Tiempo real sin *polling*.** `socket.io` con adaptador de Redis para notificar a usuarios
  conectados a cualquiera de las 3 réplicas.
- **Superficie de ataque mínima.** Ningún motor de base de datos publica puertos; todo pasa por
  NGINX con TLS. Prometheus llega solo a los *exporters* por una red dedicada. El mailer es el
  único contenedor con salida a internet, en su propia red aislada.
- **Secretos fuera del código.** Un archivo por credencial, montado como Docker secret.
- **Seguridad como paso obligatorio.** Ningún push a `master` pasa sin una revisión de seguridad
  vigente para ese commit exacto. Pipeline `develop → testing → master` con una guardia de CI que
  impide que código de prueba llegue a producción.
- **Bugs que solo se ven en vivo.** Los 3 ambientes se validan con `curl` real contra TLS, no solo
  con `docker compose ps`. Así apareció un HSTS que NGINX no heredaba a la SPA, algo que ni
  `nginx -t` ni un linter detectan.

## Stack

**Backend:** Node.js · TypeScript · Express 5 · Sequelize · Mongoose · Zod · JWT · bcrypt ·
helmet · pino · prom-client · socket.io · multer · pdfkit · qpdf
**Frontend:** React 19 · TypeScript · Vite · Tailwind CSS v4 · react-router · socket.io-client
**Datos:** PostgreSQL · SQL Server (Availability Group) · MongoDB (replica set PSA) · Redis
**Infra:** Docker Compose · NGINX (L4 y L7) · PowerShell / Bash · GitHub Actions
**Observabilidad:** Prometheus · Grafana · Loki · Alloy · exporters por motor

## Capturas

> Las capturas se publican con **datos de prueba**. Ver [`assets/screenshots/`](assets/screenshots/).

<!-- Descomenta cuando subas las imágenes:
| Dashboard | Flujo de compras | Service Desk |
|---|---|---|
| ![](assets/screenshots/01-dashboard.png) | ![](assets/screenshots/03-orden-compra.png) | ![](assets/screenshots/07-service-desk.png) |
-->

## Contenido de este repositorio

```
├── README.md              ← estás aquí
├── docs/
│   ├── index.html         ← dossier (publicado con GitHub Pages)
│   └── dossier.pdf        ← el mismo dossier para descargar o adjuntar
├── linkedin/
│   ├── README.md          ← textos listos para publicar y para el perfil
│   ├── carrusel.pdf       ← carrusel de 8 láminas (formato documento de LinkedIn)
│   ├── banner.png         ← portada de perfil 1584×396
│   └── post-imagen.png    ← imagen 1200×627 para publicación o sección Destacados
└── assets/screenshots/    ← capturas del sistema (con datos de prueba)
```

---

<div align="center">

Diseñado y desarrollado por **[xkh4n](https://github.com/xkh4n)** · Chile · 2026

<sub>© 2026 xkh4n. Contenido de esta vitrina con todos los derechos reservados. El código fuente del ERP no se distribuye.</sub>

</div>
