<div align="center">
  <img src="https://raw.githubusercontent.com/aruiz3122004/arshop/main/logos/favicon.jpg" alt="ARShop" width="84" />

  <h1>ARShop Wiki</h1>

  <p><b>Portal de navegación del proyecto: guía rápida, arquitectura, operación y preguntas frecuentes.</b></p>

  <p>Documentación pensada para leerse por bloques. Nada de scroll infinito: abre sólo lo que necesitas.</p>
</div>

<table align="center">
  <tr>
    <td align="center"><a href="Guia-rapida">🚀<br><b>Guía rápida</b></a></td>
    <td align="center"><a href="Arquitectura">🏗️<br><b>Arquitectura</b></a></td>
    <td align="center"><a href="Operacion">🚢<br><b>Operación</b></a></td>
    <td align="center"><a href="FAQ">❓<br><b>FAQ</b></a></td>
    <td align="center"><a href="https://github.com/aruiz3122004/arshop#indice">📖<br><b>README</b></a></td>
    <td align="center"><a href="https://arshop.arc03.online">🛍️<br><b>Demo</b></a></td>
  </tr>
</table>

---

## 🚀 Empieza por aquí

| Si quieres… | Ve a |
|---|---|
| Levantar el proyecto en tu máquina | [Guía rápida](Guia-rapida) |
| Probar los 3 roles sin configurar Supabase | [Guía rápida → Modo demo](Guia-rapida#modo-demo) |
| Entender cómo se hablan frontend, API, Postgres y Stripe | [Arquitectura](Arquitectura) |
| Ver el flujo de un pago hasta la entrega | [Arquitectura → Flujo transaccional](Arquitectura#flujo-transaccional) |
| Desplegar o diagnosticar producción | [Operación](Operacion) |
| Resolver un error concreto | [FAQ](FAQ) |
| Leer el detalle completo del proyecto | [README del repositorio](https://github.com/aruiz3122004/arshop#indice) |

---

<details open>
<summary><b>🧭 Índice de la wiki</b> &nbsp;·&nbsp; pulsa para plegar</summary>

| Bloque | Páginas |
|:--|:--|
| **Empezar** | [Inicio](Home)<br>[Guía rápida](Guia-rapida)<br>[Modo demo](Guia-rapida#modo-demo) |
| **Diseño** | [Arquitectura](Arquitectura)<br>[Flujo transaccional](Arquitectura#flujo-transaccional)<br>[Módulos del backend](Arquitectura#modulos-del-backend) |
| **Operar** | [Producción](Operacion#produccion)<br>[Despliegue](Operacion#despliegue)<br>[Variables de entorno](Operacion#variables-de-entorno)<br>[Runbook](Operacion#runbook) |
| **Soporte** | [FAQ](FAQ)<br>[Errores comunes](FAQ#errores-comunes)<br>[Contacto y alcance](FAQ#alcance-del-proyecto) |

</details>

---

## 📌 Estado del proyecto

**ARShop** es un portafolio funcional end-to-end de e-commerce y logística de última milla para moda minimalista en Colombia. No es una tienda en operación comercial.

| Dato | Valor |
|---|---|
| Frontend | Next.js 16 · React 19 · Tailwind v4 |
| Backend | NestJS 10 · Supabase/PostgreSQL · Stripe · Resend |
| Pruebas | 19 suites · 90 pruebas |
| Deploy | Vercel (web) + Render (API) |
| Facturación | DIAN simulada en ambiente de habilitación |

> [!IMPORTANT]
> **v1.1 retira Redis y BullMQ.** La v1.0 actual todavía los usa con fallback en memoria. El detalle está en el [README → v1.1](https://github.com/aruiz3122004/arshop#v11).

---

<p align="center"><sub>ARShop © 2026 · <a href="https://github.com/aruiz3122004/arshop">Repositorio</a> · <a href="https://arshop.arc03.online">Demo</a></sub></p>
