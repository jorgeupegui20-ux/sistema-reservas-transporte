# Sistema de reservas con asistente conversacional para una empresa de transporte

> **Vitrina del proyecto.** El código fuente es privado porque pertenece a un cliente real. Aquí se explica qué hace, cómo está construido y qué decisiones técnicas se tomaron.
>
> *English summary below.*

Sistema en producción para una empresa de transporte de pasajeros en Quebec, Canadá. Los clientes reservan traslados escribiendo por **WhatsApp o SMS** en francés, inglés o español. Un asistente con IA entiende el pedido, calcula el precio con la distancia real y crea la reserva. Las reservas con anticipación se confirman solas; las de último momento esperan la aprobación del dueño desde un **panel web** o Telegram.

## El problema

El dueño atendía cada reserva a mano por teléfono y mensajes, a cualquier hora. Se perdían clientes fuera del horario y los precios variaban según quién respondiera.

## Qué hace

- **Asistente conversacional trilingüe (FR / EN / ES)**: entiende fechas, direcciones, número de pasajeros e ida y vuelta, y pide lo que falta.
- **Cotización automática** con la distancia real entre direcciones y tarifas fijas del negocio.
- **Panel del dueño**: aprobar, rechazar, cambiar o cancelar reservas; tomar el control de una conversación y devolverla al asistente.
- **Avisos**: confirmaciones al cliente, alertas al dueño y aviso cuando un mensaje de WhatsApp no llega (con callbacks firmados).
- **Calendario**: cada reserva aprobada se agrega al calendario del negocio.
- **Privacidad (Ley 25 de Quebec)**: consentimiento, aviso de chat, exportación y borrado de datos de una persona, y purgas automáticas programadas.
- **Protección contra bots y abuso** en el formulario web y en los webhooks.

## Capturas

> Datos de demostración: clientes, teléfonos (555) y reservas son inventados, y la marca del cliente se reemplazó por «Transporte Demo». Las conversaciones son ilustrativas del flujo, no transcripciones reales.

**Panel del dueño: reservas próximas**

![Lista de reservas](capturas/01-panel-reservas.png)

**Detalle de una reserva con desglose de precio e impuestos (TPS/TVQ)**

![Detalle de reserva](capturas/02b-detalle-reserva-completo.png)

**Conversaciones atendidas por el asistente (francés y español)**

| | |
|---|---|
| ![Conversación en francés](capturas/03-conversacion.png) | ![Conversación en español](capturas/03b-conversacion-es.png) |

![Lista de conversaciones](capturas/06-lista-conversaciones.png)

**Formulario web público: trayecto y precio estimado**

| | |
|---|---|
| ![Formulario: trayecto](capturas/04-formulario-web.png) | ![Formulario: precio y día](capturas/04b-formulario-precio.png) |

**Vista en celular**

<img src="capturas/05-movil.png" alt="Panel en celular" width="300">

## Arquitectura

**Monolito modular** con **arquitectura hexagonal (puertos y adaptadores)**, desplegado como funciones *serverless*.

```mermaid
flowchart LR
    Cliente([Cliente<br/>WhatsApp / SMS / Web]) --> Twilio
    Twilio -->|webhook firmado| HTTP
    Dueno([Dueño<br/>panel web]) --> HTTP

    subgraph App["Aplicación Next.js (monolito modular)"]
        HTTP[Capa HTTP<br/>rutas y validación] --> CU[Casos de uso<br/>reservar · cotizar · cambiar · cancelar · atender]
        CU --> DOM[Dominio y reglas<br/>tarifas · horarios · ventanas]
        CU --> P[Puertos<br/>interfaces]
    end

    P --> A1[Adaptador BD] --> DB[(PostgreSQL<br/>Neon)]
    P --> A2[Adaptador IA] --> OpenAI
    P --> A3[Adaptador rutas] --> Maps[Google Maps]
    P --> A4[Adaptador calendario] --> Cal[Google Calendar]
    P --> A5[Adaptador mensajería] --> Twilio
    Cron[[Tareas programadas]] --> CU
```

- **Dominio y casos de uso** no dependen de ningún proveedor. Twilio, OpenAI o la base de datos se conectan mediante adaptadores intercambiables.
- En las pruebas, los adaptadores reales se reemplazan por **falsos**, así que ninguna prueba llama a servicios pagos.
- **Validación de todo lo que entra** con esquemas (zod) y firmas de webhooks verificadas.
- **Sin secretos en el código**: toda llave vive en variables de entorno.

## Tecnologías

| Área | Herramientas |
|---|---|
| Lenguaje y framework | TypeScript, Next.js 16 (App Router), React 19 |
| Base de datos | PostgreSQL (Neon), migraciones SQL versionadas, conexión por *pooler* |
| Mensajería | Twilio (WhatsApp y SMS) |
| IA | OpenAI (comprensión del mensaje y extracción de datos estructurados) |
| Integraciones | Google Maps (rutas), Google Calendar, Telegram (alertas), Cloudflare Turnstile (anti-bots) |
| Pruebas | Vitest (unitarias e integración con Postgres en Docker), Playwright (end-to-end) |
| Infraestructura | Vercel (serverless + cron), GitHub Actions |

## Calidad y forma de trabajo

- **Desarrollo guiado por pruebas (TDD)**: primero la prueba que falla, después el código.
- **≈ 2.670 pruebas automáticas**: unitarias, de integración contra Postgres real y end-to-end.
- **Integración continua con 5 controles** en cada cambio: calidad (lint + tipos + pruebas), base de datos, base de datos vía *pooler*, end-to-end y seguridad.
- **Una rama por funcionalidad** y revisión de código antes de unir.
- Más de **740 commits** entre octubre y diciembre de 2026.

## Mi rol

Diseñé y construí el sistema de punta a punta: levantamiento de requisitos con el cliente, arquitectura, desarrollo, pruebas, despliegue a producción, cumplimiento de privacidad y soporte técnico. El desarrollo se hizo orquestando agentes de IA (Claude Code), con revisión de código y pruebas obligatorias antes de cada cambio.

---

## English summary

Production booking system for a passenger transportation company in Quebec, Canada. Customers book rides by chatting over **WhatsApp or SMS** in French, English or Spanish. An AI assistant understands the request, quotes a price from real driving distance and creates the booking. Advance bookings are confirmed automatically; last-minute ones wait for the owner's approval from a **web dashboard** or Telegram.

- **Architecture:** modular monolith with hexagonal architecture (ports & adapters), deployed serverless on Vercel.
- **Stack:** TypeScript, Next.js 16, React 19, PostgreSQL (Neon), Twilio, OpenAI, Google Maps and Calendar, Vitest, Playwright, GitHub Actions.
- **Quality:** test-driven development, ~2,670 automated tests, 5-job CI pipeline, branch-per-feature with code review.
- **Privacy:** built to comply with Quebec's Law 25 (consent, data export and deletion, scheduled purges).
- **My role:** end-to-end design, development, deployment and ongoing technical support, orchestrating AI coding agents (Claude Code) with mandatory tests and code review.

*The source code is private because it belongs to a client.*
