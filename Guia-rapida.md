<div align="center">
  <h1>🚀 Guía rápida</h1>
  <p><b>De cero a la tienda corriendo en local, y de ahí al modo demo sin configurar nada.</b></p>
</div>

<table align="center">
  <tr>
    <td align="center"><a href="Home">🏠<br><b>Inicio</b></a></td>
    <td align="center"><a href="Arquitectura">🏗️<br><b>Arquitectura</b></a></td>
    <td align="center"><a href="Operacion">🚢<br><b>Operación</b></a></td>
    <td align="center"><a href="FAQ">❓<br><b>FAQ</b></a></td>
  </tr>
</table>

---

<details open>
<summary><b>✅ Requisitos</b> &nbsp;·&nbsp; qué necesitas antes de clonar</summary>

| Herramienta | Versión / nota |
|---|---|
| **Node.js** | 20 o superior (el CI usa Node 22) |
| **pnpm** | 11 (`corepack enable` o `npm i -g pnpm`) |
| **Docker Desktop** | Opcional. Sólo para Redis local; sin Docker el backend usa fallback en memoria. |
| **Supabase** | Proyecto con las migraciones aplicadas. |
| **Stripe** | Cuenta en modo test y sus claves. |
| **Resend** | API key y remitente (necesarios para que el backend arranque). |

</details>

<details>
<summary><b>📦 1. Clonar e instalar</b></summary>

```bash
git clone https://github.com/aruiz3122004/arshop.git
cd arshop
pnpm install
```

</details>

<details>
<summary><b>🔑 2. Variables de entorno</b></summary>

```bash
cp backend/.env.example backend/.env
cp apps/web/.env.example apps/web/.env.local
```

En PowerShell:

```powershell
Copy-Item backend/.env.example backend/.env
Copy-Item apps/web/.env.example apps/web/.env.local
```

Completa como mínimo **Supabase**, **Stripe** y **Resend** en `backend/.env`, y las claves públicas en `apps/web/.env.local`.

> Los `.env` están en `.gitignore`. Nunca los subas al repositorio.

Detalle completo: [README → Variables de entorno](https://github.com/aruiz3122004/arshop#variables).

</details>

<details>
<summary><b>🗄️ 3. Preparar la base de datos</b></summary>

Aplica el esquema base y después todas las migraciones en orden. `DATABASE_URL` es la conexión directa de Postgres (Supabase → *Settings → Database*), no la URL de la API.

```bash
psql "$DATABASE_URL" -f db/schema.sql
psql "$DATABASE_URL" -f db/functions.sql
psql "$DATABASE_URL" -f db/rls.sql
psql "$DATABASE_URL" -f db/data/co_city_centroids.sql

for f in $(ls db/migrations/[0-9]*.sql | sort); do
  psql "$DATABASE_URL" -f "$f"
done

psql "$DATABASE_URL" -f db/seed.sql   # opcional
```

En PowerShell:

```powershell
psql $env:DATABASE_URL -f db/schema.sql
psql $env:DATABASE_URL -f db/functions.sql
psql $env:DATABASE_URL -f db/rls.sql
psql $env:DATABASE_URL -f db/data/co_city_centroids.sql

Get-ChildItem db/migrations/[0-9]*.sql | Sort-Object Name | ForEach-Object {
  psql $env:DATABASE_URL -f $_.FullName
}

psql $env:DATABASE_URL -f db/seed.sql   # opcional
```

Rango actual: **001–030** (004–009 están reservadas). Después promueve un administrador:

```sql
update public.profiles set role = 'ADMIN' where id = '<uuid>';
```

Más detalle en [`db/README.md`](https://github.com/aruiz3122004/arshop/blob/main/db/README.md).

</details>

<details>
<summary><b>▶️ 4. Arrancar frontend y backend</b></summary>

```bash
pnpm dev:all
```

El comando comprueba si Docker está activo; si lo está, levanta Redis (`arshop-redis`, `6379`) y arranca frontend y backend en paralelo. Si no hay Docker, el backend usa el fallback en memoria.

| Servicio | URL |
|---|---|
| Frontend | `http://localhost:3000` |
| Backend API | `http://localhost:4000` |
| Health check | `http://localhost:4000/health` |

</details>

<a name="modo-demo"></a>

<details open>
<summary><b>🧪 5. Modo demo: los 3 roles en 1 clic</b> &nbsp;·&nbsp; sin Supabase ni Stripe</summary>

Entra a [`/cuenta`](http://localhost:3000/cuenta) y usa **Modo Demo Portafolio · Acceso 1-Clic**.

| Rol | Cuenta | Qué probar |
|---|---|---|
| **Cliente** | `demo.cliente@arshop.co` | Catálogo, filtros, cupones, checkout, QR de recepción, retracto y cambio de talla. |
| **Admin** | `demo.admin@arshop.co` | CRUD de productos, drops, despacho, disputas, RMA y facturación simulada. |
| **Repartidor** | `demo.repartidor@arshop.co` | Entregas, escáner QR, código de 4 dígitos, PIN y billetera de bonos. |

**Garantías:**

- Corre sobre una base reactiva en memoria (`demo-store.ts`); las mutaciones viven en `sessionStorage`.
- La sesión demo dura **30 minutos** y se puede reiniciar desde el widget flotante.
- `DEMO_MODE_DISABLED=true` bloquea el modo demo en producción.

</details>

<details>
<summary><b>💳 6. Probar el flujo real con Stripe</b></summary>

1. Regístrate y verifica el correo.
2. Agrega productos al carrito y paga con `4242 4242 4242 4242`.
3. Para recibir webhooks en local:

```bash
stripe listen --forward-to localhost:4000/payments/webhook
```

Copia el `whsec_...` que imprime el CLI a `STRIPE_WEBHOOK_SECRET` en `backend/.env`.

</details>

<details>
<summary><b>⌨️ Comandos útiles</b></summary>

| Comando | Qué hace |
|---|---|
| `pnpm dev:all` | Redis (si hay Docker) + frontend + backend. |
| `pnpm dev` / `pnpm dev:web` | Sólo el frontend. |
| `pnpm dev:backend` | Sólo el backend. |
| `pnpm build` | Build de todos los paquetes. |
| `pnpm start` / `pnpm start:web` | Sirve el frontend compilado. |
| `pnpm start:api` | Sirve la API compilada (equivalente a Render). |
| `pnpm check:prod` | Verifica API, proxy `/api` y login en producción. |
| `pnpm --filter @arshop/api test` | Suite Jest + Supertest (19 suites, 90 pruebas). |
| `pnpm --filter @arshop/api typecheck` | TypeScript del backend. |
| `pnpm --filter @arshop/web exec tsc --noEmit` | TypeScript del frontend. |

</details>

---

<table align="center">
  <tr>
    <td align="center"><a href="Home">🏠<br><b>Inicio</b></a></td>
    <td align="center"><a href="Arquitectura">🏗️<br><b>Siguiente: Arquitectura</b></a></td>
    <td align="center"><a href="FAQ">❓<br><b>FAQ</b></a></td>
  </tr>
</table>
