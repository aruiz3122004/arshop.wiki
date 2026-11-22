<div align="center">
  <h1>🚢 Operación</h1>
  <p><b>Producción, despliegue, variables, Redis y runbook de diagnóstico.</b></p>
</div>

<table align="center">
  <tr>
    <td align="center"><a href="Home">🏠<br><b>Inicio</b></a></td>
    <td align="center"><a href="Guia-rapida">🚀<br><b>Guía rápida</b></a></td>
    <td align="center"><a href="Arquitectura">🏗️<br><b>Arquitectura</b></a></td>
    <td align="center"><a href="FAQ">❓<br><b>FAQ</b></a></td>
  </tr>
</table>

---

<a name="produccion"></a>

<details open>
<summary><b>🌐 Producción</b> &nbsp;·&nbsp; URLs y verificación de humo</summary>

| Componente | URL |
|---|---|
| Frontend canónico | <https://arshop.arc03.online> |
| Frontend alterno (Vercel) | <https://arshop-snowy.vercel.app> |
| API (Render) | <https://arshop-api.onrender.com> |
| Health check | <https://arshop-api.onrender.com/health> |

Vercel reescribe `/api/:path*` hacia `BACKEND_URL`, así que ambos dominios comparten API y cookies `httpOnly` same-origin.

```bash
pnpm check:prod
```

El script comprueba, en orden:

1. `GET /health` de la API → `200` JSON con `status: "ok"`.
2. `GET <frontend>/api/health` en **los dos** dominios → `200` JSON.
3. `POST /auth/sign-in` con credenciales falsas → `401` JSON (nunca `404` HTML).

</details>

<a name="despliegue"></a>

<details>
<summary><b>⚙️ Despliegue: Vercel + Render</b> &nbsp;·&nbsp; configuración exacta</summary>

### Render (`arshop-api`)

| Ajuste | Valor |
|---|---|
| Runtime | Node |
| Root Directory | raíz del repo |
| Build Command | `pnpm install --frozen-lockfile && pnpm --filter @arshop/api build` |
| Start Command | `pnpm --filter @arshop/api start:prod` |
| Health Check Path | `/health` |

> **No uses `pnpm run start` en Render.** El script raíz levanta el frontend y todas las rutas `/api/*` responderían `404`.

### Vercel (frontend)

| Variable | Valor |
|---|---|
| `BACKEND_URL` | `https://arshop-api.onrender.com` (sin `/` final, sin `/api`) |
| `NEXT_PUBLIC_SUPABASE_URL` | URL pública de Supabase |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Anon key (nunca `service_role`) |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Publishable key de Stripe |
| `NEXT_PUBLIC_SITE_URL` | `https://arshop.arc03.online` (opcional, SEO) |

`rewrites()` se evalúa en **build time**: tras cambiar `BACKEND_URL` hay que hacer un deployment nuevo.

Detalle completo: [`docs/DEPLOY.md`](https://github.com/aruiz3122004/arshop/blob/main/docs/DEPLOY.md).

</details>

<a name="variables-de-entorno"></a>

<details>
<summary><b>🔑 Variables de entorno</b> &nbsp;·&nbsp; mínimos para producción</summary>

### Render (API)

| Grupo | Variables |
|---|---|
| Supabase | `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_JWT_SECRET` |
| Stripe | `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_CURRENCY` |
| Resend | `RESEND_API_KEY`, `RESEND_FROM` |
| Redis | `REDIS_HOST`, `REDIS_PORT`, `REDIS_TLS` (sin `REDIS_PASSWORD` en la conexión interna) |
| Runtime | `CORS_ORIGIN=https://arshop.arc03.online,https://arshop-snowy.vercel.app`, `APP_URL=https://arshop.arc03.online` |
| Seguridad | `DEMO_MODE_DISABLED=true`, `QR_HMAC_SECRET` (32+ caracteres) |
| Opcionales | `ADMIN_SETUP_TOKEN`, `INVOICE_PUBLIC_SECRET`, `GUEST_ORDER_SECRET`, `VAPID_*`, `ELASTICSEARCH_*` |

`CORS_ORIGIN` y `APP_URL` las lee el **backend**. Si sólo están en Vercel, la API usa `localhost:3000` para CORS y para los enlaces de correo.

</details>

<details>
<summary><b>🟥 Redis / BullMQ</b> &nbsp;·&nbsp; Render Key Value y el incidente del 2026-11-18</summary>

Estado actual: **Render Key Value** (plan free, región Oregon), no Upstash.

| Variable | Valor en Render |
|---|---|
| `REDIS_HOST` | host interno de la instancia Key Value |
| `REDIS_PORT` | `6379` |
| `REDIS_TLS` | `false` (conexión interna) |
| `REDIS_PASSWORD` | *(no se define)* |

Para recrearla: **Render → New → Key Value → plan free → misma región que la API**, copiar el host de la *Internal Connection String* y actualizar las variables. Usar `maxmemoryPolicy=noeviction` para no perder jobs de BullMQ.

**Qué pasó el 2026-11-18:** Upstash llegó a `500.003 / 500.000` requests; el error de BullMQ sin listener tumbó el arranque de la API. Correcciones: listeners `@OnWorkerEvent("error")` en workers y `error` en colas, migración a Render Key Value y verificación con `pnpm check:prod`.

Postmortem: [`docs/INCIDENTE_2026-11-18.md`](https://github.com/aruiz3122004/arshop/blob/main/docs/INCIDENTE_2026-11-18.md).

> La v1.1 retira Redis y BullMQ por completo. Mientras tanto, un Redis caído debe degradar a fallback, nunca tumbar el proceso.

</details>

<a name="runbook"></a>

<details open>
<summary><b>🩺 Runbook rápido</b> &nbsp;·&nbsp; si algo falla en producción</summary>

```bash
# ¿La API responde JSON?
curl -i https://arshop-api.onrender.com/health

# ¿El proxy de los dominios apunta bien?
curl -i https://arshop.arc03.online/api/health
curl -i https://arshop-snowy.vercel.app/api/health

# ¿El login existe (401) o está roto (404/HTML)?
curl -i -X POST https://arshop-api.onrender.com/auth/sign-in \
  -H "Content-Type: application/json" \
  -d '{"email":"nadie@example.com","password":"invalida-123"}'

# Verificación completa con diagnóstico
pnpm check:prod
```

| Síntoma | Causa probable | Acción |
|---|---|---|
| `/api/*` devuelve `404` o HTML | Render sirve el frontend | Corregir Start Command a `pnpm --filter @arshop/api start:prod` |
| Login `404`, health OK | `BACKEND_URL` mal en Vercel | Corregir y redeployar |
| API tarda 20-50 s | Cold start de Render free | Esperar o revisar keep-alive |
| API cae al arrancar | Redis sin listener / cuota | Revisar logs y listeners; migrar a Key Value |
| CORS bloquea el dominio | `CORS_ORIGIN` incompleto | Listar ambos dominios, sin espacios |
| Enlaces de correo a localhost | `APP_URL` mal | Apuntar al dominio canónico |

</details>

<details>
<summary><b>✅ Checklist de release</b></summary>

1. **Migraciones**: aplicar en Supabase todas las de `db/migrations/` que falten (rango `001-030`).
2. **Resend**: `REQUIRE_EMAIL_VERIFY=true`, `RESEND_API_KEY`, `RESEND_FROM` y `APP_URL`; agregar `https://<dominio>/verificar` en Supabase → *Authentication → URL Configuration*.
3. **Variables**: `SIMULATED_DELIVERY_HOURS=48`, `SIMULATED_DELIVERY_REMINDER_HOURS=24`, `DEMO_MODE_DISABLED=true`, `QR_HMAC_SECRET` aleatorio.
4. **Facturación**: `INVOICE_PUBLIC_SECRET`, proveedor `DIAN_SIMULATED` y ambiente `HABILITACION`. No cambiar a `PRODUCCION` sin proveedor real.
5. **Stripe**: webhook a `POST /payments/webhook` con su `STRIPE_WEBHOOK_SECRET`.
6. **Humo**: registro → correo → OTP → login → checkout → PAID → factura `ISSUED` → QR → entrega.
7. **Verificación**: `pnpm check:prod` debe devolver `Todo OK`.

</details>

---

<table align="center">
  <tr>
    <td align="center"><a href="Arquitectura">🏗️<br><b>Arquitectura</b></a></td>
    <td align="center"><a href="FAQ">❓<br><b>Siguiente: FAQ</b></a></td>
    <td align="center"><a href="Home">🏠<br><b>Inicio</b></a></td>
  </tr>
</table>
