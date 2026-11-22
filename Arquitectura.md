<div align="center">
  <h1>🏗️ Arquitectura</h1>
  <p><b>Cómo se conectan la tienda, la API, Postgres, Stripe y la facturación.</b></p>
</div>

<table align="center">
  <tr>
    <td align="center"><a href="Home">🏠<br><b>Inicio</b></a></td>
    <td align="center"><a href="Guia-rapida">🚀<br><b>Guía rápida</b></a></td>
    <td align="center"><a href="Operacion">🚢<br><b>Operación</b></a></td>
    <td align="center"><a href="FAQ">❓<br><b>FAQ</b></a></td>
  </tr>
</table>

---

## 🧭 Vista general

```mermaid
flowchart LR
  subgraph Client["Frontend · Vercel (Next.js 16 + React 19)"]
    Web["Tienda & Checkout\nPanel Admin · Facturación\nPanel Repartidor\nSandbox Demo (30 min)"]
  end

  subgraph API["Backend · Render (NestJS 10)"]
    Controllers["REST Controllers\nGuards JWT + RBAC + Throttler"]
    Services["Domain Services\nOrders · Payments · Delivery · Inventory · Invoicing"]
    Providers["Invoicing Providers\nDIAN_SIMULATED · DIAN_FREE · DIAN_OWN · FACTUS"]
    Worker["BullMQ Worker & Cron\n(Producción: auto-run · Dev: envío directo)"]
    MemCache[("In-Memory Fallback Cache\nLogin · Rate Limit · Auto-recovery")]
  end

  subgraph Infra["Datos & Infraestructura"]
    PG[("Supabase PostgreSQL\nRLS + RPCs FOR UPDATE")]
    Redis[("Render Key Value (Redis)\n(Local: Docker 6379 o memoria RAM)")]
    Stripe["Stripe API\nPaymentIntents · Webhooks · Refunds"]
    Resend["Resend (Cloudflare DNS)\nno-reply@arshop.arc03.online"]
    DIAN["DIAN\n(solo DIAN_OWN real)"]
  end

  Web <-->|"HTTPS + Cookies httpOnly"| Controllers
  Controllers --> Services
  Services --> Providers
  Services <-->|"Service Role / Auth"| PG
  Services <-->|"SETNX / TTL / Queues"| Redis
  Services -.->|"Fallback si Redis offline"| MemCache
  Services <-->|"HMAC Webhook / Refunds"| Stripe
  Worker <--> Redis
  Worker --> Resend
  Providers -.->|"Solo DIAN_OWN real"| DIAN
```

> El adaptador por defecto (`DIAN_SIMULATED`) genera XML/CUFE/QR localmente y **no transmite** a la DIAN. Sólo `DIAN_OWN` usaría un certificado real.

---

<a name="flujo-transaccional"></a>

## 💳 Flujo transaccional

```mermaid
sequenceDiagram
  autonumber
  actor C as Cliente
  participant API as NestJS API
  participant DB as Postgres (RPC atómico)
  participant R as Redis (Idempotencia)
  participant S as Stripe
  participant I as Facturación
  actor D as Repartidor

  C->>API: POST /orders (Idempotency-Key + cupón)
  API->>R: SETNX idem:order:{userId}:{key}
  API->>DB: reserve_variant_stock (FOR UPDATE, TTL 15 min)
  DB-->>API: Reserva activa + Orden PENDING_PAYMENT (IVA 19 %)
  C->>S: Confirmar pago (Stripe Elements)
  S->>API: Webhook payment_intent.succeeded (firma HMAC)
  API->>DB: confirm_order_reservation + assign_delivery (Haversine)
  DB-->>API: Orden PAID + Domiciliario asignado
  API->>I: issueForOrder (número atómico + XML/CUFE/QR)
  I-->>API: Factura ISSUED/PENDING_MANUAL (nunca bloquea el pago)
  C->>API: GET /orders/:id/qr
  API-->>C: QR JWT-lite (jti único) + Código 4 dígitos (HMAC)
  D->>API: POST /delivery/scan-qr (o verify-code) + confirm/:id
  API->>DB: Consume QR + Marca DELIVERED + Liquida bono km extra
```

**Regla de oro:** la facturación y las notificaciones son efectos secundarios. Si fallan, la orden sigue `PAID` y queda pendiente de reintento; nunca se revierte un pago por un fallo de la DIAN o del correo.

---

<details open>
<summary><b>🧩 Capas del sistema</b></summary>

| Capa | Responsabilidad | Dónde vive |
|---|---|---|
| **Frontend** | UI, carrito, checkout, paneles y sandbox demo | `apps/web/` |
| **API** | Contratos REST, guards, validación y reglas de negocio | `backend/src/modules/` |
| **Datos** | Tablas, RLS, triggers y RPCs atómicas | `db/` |
| **Integraciones** | Stripe, Resend, Web Push, Elasticsearch y DIAN | `backend/src/modules/` |
| **Infra** | Vercel, Render, Render Key Value y Cloudflare DNS | Paneles + `docs/DEPLOY.md` |

</details>

<a name="modulos-del-backend"></a>

<details>
<summary><b>📚 Módulos del backend</b></summary>

| Módulo | Qué resuelve |
|---|---|
| `auth` | Login, cookies `httpOnly`, refresh rotation, MFA y verificación de correo. |
| `users` | Perfiles, direcciones y CRUD administrativo. |
| `products` | Catálogo, variantes, drops e imágenes. |
| `orders` | Checkout, estados, RMA y retracto (Ley 1480). |
| `payments` | PaymentIntents, webhooks y reembolsos de Stripe. |
| `inventory` | Reservas `FOR UPDATE` y cron de liberación. |
| `delivery` | QR/PIN, bonos, asignación y provisioning de repartidores. |
| `invoicing` | Emisión DIAN, numeración, XML/CUFE y notas crédito. |
| `notifications` | Colas BullMQ + Resend y plantillas transaccionales. |
| `reviews` | Reseñas verificadas y moderación. |
| `guest` | Tokens HMAC para compras sin cuenta. |
| `push` | Web Push con VAPID. |
| `qr`, `search`, `uploads`, `exchange-rates`, `audit-logs`, `health` | Servicios de apoyo. |

</details>

<details>
<summary><b>🗄️ Decisiones de datos e integridad</b></summary>

- **Reserva con bloqueo pesimista:** `reserve_variant_stock` bloquea filas de `product_variants` con `FOR UPDATE` y crea un TTL de 15 minutos. Evita sobreventa con checkouts concurrentes.
- **Asignación geográfica:** `assign_delivery` prioriza repartidores de la misma ciudad y usa Haversine para reasignar desde el departamento, con tope de 80 km.
- **Idempotencia:** `POST /orders` usa `Idempotency-Key` + `SETNX`; los webhooks de Stripe validan firma HMAC y transición de estado.
- **RLS y escrituras:** el navegador nunca escribe directo en Supabase; las migraciones `026` y `027` revocan `UPDATE` sobre `profiles` y `orders` a roles de cliente.
- **Facturación idempotente:** `unique(order_id)`, numeración atómica con `FOR UPDATE` y `jobId` determinista para el correo.
- **Una sola instancia (v1.0):** el estado compartido vive en Redis con fallback a `Map`. La v1.1 retira Redis y asume una réplica; si se escala horizontalmente habrá que volver a un almacén distribuido.

</details>

<details>
<summary><b>🔐 Seguridad en una mirada</b></summary>

- Cookies `httpOnly` + refresh rotation con gracia y deduplicación.
- Verificación local de JWT (HS256/ES256 vía JWKS) con fallback remoto.
- MFA TOTP, código por email y códigos de respaldo.
- Lockout por email y throttle por IP.
- Gate de rutas privadas en `apps/web/src/proxy.ts` y `RolesGuard` en la API.
- CSP con allowlist, HSTS, `X-Frame-Options` y `Permissions-Policy`.
- Secretos sólo en el backend; logs con redacción de campos sensibles.

Detalle completo: [README → Seguridad](https://github.com/aruiz3122004/arshop#seguridad).

</details>

---

<table align="center">
  <tr>
    <td align="center"><a href="Guia-rapida">🚀<br><b>Guía rápida</b></a></td>
    <td align="center"><a href="Operacion">🚢<br><b>Siguiente: Operación</b></a></td>
    <td align="center"><a href="Home">🏠<br><b>Inicio</b></a></td>
  </tr>
</table>
