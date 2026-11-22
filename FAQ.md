<div align="center">
  <h1>❓ Preguntas frecuentes</h1>
  <p><b>Respuestas cortas a los tropiezos más comunes. Abre sólo la que necesites.</b></p>
</div>

<table align="center">
  <tr>
    <td align="center"><a href="Home">🏠<br><b>Inicio</b></a></td>
    <td align="center"><a href="Guia-rapida">🚀<br><b>Guía rápida</b></a></td>
    <td align="center"><a href="Arquitectura">🏗️<br><b>Arquitectura</b></a></td>
    <td align="center"><a href="Operacion">🚢<br><b>Operación</b></a></td>
  </tr>
</table>

---

<a name="errores-comunes"></a>

## 🧯 Errores comunes

<details open>
<summary><b>¿Cómo pruebo la app sin configurar Supabase, Stripe ni Resend?</b></summary>

Entra a [`/cuenta`](https://arshop.arc03.online/cuenta) y usa **Modo Demo Portafolio · Acceso 1-Clic**. Corre sobre una base en memoria en el navegador y ofrece los roles cliente, admin y repartidor. No toca la base real y la sesión dura 30 minutos.

Más detalle: [Guía rápida → Modo demo](Guia-rapida#modo-demo).

</details>

<details>
<summary><b>El login devuelve 404 o el frontend muestra "Error HTTP 404"</b></summary>

Casi siempre es el proxy `/api` apuntando a un servicio que no es la API.

1. Comprueba el destino:

```bash
curl -i https://arshop-api.onrender.com/health
```

2. Si devuelve HTML o un 404 de Next, Render está sirviendo el frontend. El Start Command correcto es:

```bash
pnpm --filter @arshop/api start:prod
```

3. Si el health responde JSON pero `/api/health` del dominio falla, revisa `BACKEND_URL` en Vercel y redeploya (los rewrites se evalúan en build time).

Diagnóstico completo: [Operación → Runbook](Operacion#runbook).

</details>

<details>
<summary><b>La API tarda 20-50 segundos en responder la primera vez</b></summary>

Es el cold start del plan free de Render: la instancia se duerme a los 15 minutos de inactividad. El frontend dispara un warm-up con `GET /health` y hay un workflow de keep-alive cada 10 minutos, pero el primer acceso tras un periodo largo puede tardar.

Detalle: [`docs/PERFORMANCE.md`](https://github.com/aruiz3122004/arshop/blob/main/docs/PERFORMANCE.md).

</details>

<details>
<summary><b>La API se cayó y los logs mencionan Redis, Upstash o BullMQ</b></summary>

Un error de conexión de BullMQ sin listener termina el proceso de Node. El proyecto ya registra `@OnWorkerEvent("error")` en los workers y listeners `error` en las colas; si añades una cola nueva, regístralo también.

Además, la instancia anterior de Upstash agotó su cuota (`500.003 / 500.000` requests). Producción usa **Render Key Value** con `REDIS_TLS=false` y sin password en la conexión interna.

Postmortem: [`docs/INCIDENTE_2026-11-18.md`](https://github.com/aruiz3122004/arshop/blob/main/docs/INCIDENTE_2026-11-18.md).

</details>

<details>
<summary><b>¿Cómo reseteo los datos del modo demo?</b></summary>

Usa **Reiniciar datos** en el widget flotante del modo demo. También puedes salir del modo demo y volver a entrar: las mutaciones viven en `sessionStorage` y se descartan al cerrar la sesión.

</details>

<details>
<summary><b>¿Cómo aplico las migraciones de base de datos?</b></summary>

Aplica el esquema base y después todas las migraciones en orden numérico. Son idempotentes.

```bash
psql "$DATABASE_URL" -f db/schema.sql
psql "$DATABASE_URL" -f db/functions.sql
psql "$DATABASE_URL" -f db/rls.sql
psql "$DATABASE_URL" -f db/data/co_city_centroids.sql

for f in $(ls db/migrations/[0-9]*.sql | sort); do
  psql "$DATABASE_URL" -f "$f"
done
```

Rango actual: `001-030` (004-009 reservadas). En PowerShell hay una versión equivalente en la [Guía rápida](Guia-rapida).

</details>

<details>
<summary><b>¿Cómo pruebo los webhooks de Stripe en local?</b></summary>

```bash
stripe listen --forward-to localhost:4000/payments/webhook
```

Copia el `whsec_...` que imprime el CLI a `STRIPE_WEBHOOK_SECRET` en `backend/.env`. Para pagar usa la tarjeta de prueba `4242 4242 4242 4242`.

</details>

<details>
<summary><b>¿Dónde se configura la facturación electrónica?</b></summary>

En `/admin/facturacion/configuracion` (con una cuenta ADMIN). El proveedor por defecto es `DIAN_SIMULATED` en ambiente `HABILITACION`: genera XML UBL 2.1, CUFE, QR y una representación imprimible, pero **no firma ni transmite** a la DIAN.

Análisis completo: [`docs/FACTURACION_DIAN.md`](https://github.com/aruiz3122004/arshop/blob/main/docs/FACTURACION_DIAN.md).

</details>

<details>
<summary><b>El deploy pasó pero `pnpm check:prod` falla</b></summary>

Ejecuta el script y lee el diagnóstico: distingue entre API caída, proxy mal configurado y login roto. Los tres chequeos esperados son `200` JSON en `/health`, `200` JSON en `/api/health` de ambos dominios y `401` JSON en `POST /auth/sign-in`.

Si el proxy devuelve HTML, el problema está en Render o en `BACKEND_URL`, no en las credenciales.

</details>

<details>
<summary><b>¿Cómo publico cambios en esta wiki?</b></summary>

Las páginas viven en `wiki/` dentro del repositorio. Desde la raíz:

```bash
pnpm wiki:publish
```

El script clona el repositorio de la wiki, copia las páginas y hace push. Requiere que la wiki tenga al menos una página creada desde la web de GitHub (GitHub no permite inicializarla por push).

</details>

---

<a name="alcance-del-proyecto"></a>

## 🎯 Alcance del proyecto

<details>
<summary><b>¿Esto es una tienda real?</b></summary>

No. ARShop es un **portafolio funcional end-to-end**. ARShop es una marca ficticia y los datos demo no representan una operación comercial. Antes de usarlo con clientes reales hay que resolver la Fase 1 del plan de escalabilidad y la habilitación fiscal.

</details>

<details>
<summary><b>¿Por qué no hay pagos locales (PSE, Nequi, COD) ni transportadoras reales?</b></summary>

Porque dependen de contratos, credenciales y cuentas de comercio reales. Stripe Sandbox cubre el flujo técnico y el despacho con guía manual cubre el seguimiento. La regla del proyecto es: si depende de un contrato real, se documenta; no se simula como si estuviera listo.

</details>

<details>
<summary><b>¿Por qué la facturación DIAN es simulada?</b></summary>

Para demostrar el modelo fiscal completo (XML UBL 2.1, CUFE, numeración atómica, notas crédito y representación gráfica) sin pagar un proveedor habilitado ni un certificado. El adaptador real `DIAN_OWN` está documentado pero no configurado.

</details>

<details>
<summary><b>¿Dónde reporto un bug o una duda?</b></summary>

Abre un issue en [GitHub Issues](https://github.com/aruiz3122004/arshop/issues) con pasos para reproducirlo, resultado esperado y resultado actual. Si es un problema de producción, incluye la salida de `pnpm check:prod`.

</details>

---

<table align="center">
  <tr>
    <td align="center"><a href="Operacion">🚢<br><b>Operación</b></a></td>
    <td align="center"><a href="Home">🏠<br><b>Inicio</b></a></td>
    <td align="center"><a href="https://github.com/aruiz3122004/arshop/issues">🐙<br><b>Issues</b></a></td>
  </tr>
</table>
