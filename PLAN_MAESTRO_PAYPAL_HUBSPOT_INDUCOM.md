# PLAN MAESTRO — PAGOS PAYPAL SOBRE COTIZACIONES HUBSPOT
## Grupo Inducom · HubSpot + n8n + Supabase + PayPal

| Campo | Valor |
|---|---|
| Documento | `PLAN_MAESTRO_PAYPAL_HUBSPOT_INDUCOM.md` |
| Versión | 1.2 — ventana al 14 de agosto · estrategia de entornos sandbox → producción |
| Estado | Especificación oficial para implementación |
| Fecha de emisión | 7 de agosto de 2026 |
| Inicio de ejecución | Sábado 8 de agosto de 2026 |
| Cierre MVP previsto | **Viernes 14 de agosto de 2026** (fecha máxima) |
| Audiencia | Responsable de automatizaciones, desarrollo backend, QA |
| Documento complementario | `FLUJO_PAYPAL_INDUCOM.html` (diagrama operativo interactivo) |
| Cronograma | `CRONOGRAMA_PAYPAL_INDUCOM.xlsx` (documento aparte, con seguimiento diario) |
| Entorno de desarrollo | **PayPal Sandbox** — credenciales ya disponibles. La cuenta principal no se toca hasta el corte |
| Validación en producción | Cotización real de **USD 1,00**, supervisada (§47.6) |

> Este documento es autosuficiente. Quien lo implemente no debería necesitar explicaciones verbales adicionales, salvo por los ítems listados en **§46 Decisiones técnicas pendientes**, que están explícitamente marcados y no bloquean el desarrollo.

---

# 1. RESUMEN EJECUTIVO

## 1.1 Qué se construye

Un sistema de cobro con PayPal acoplado al ciclo de vida de las **cotizaciones (Quotes) de HubSpot** de Grupo Inducom, de modo que cada cotización publicada exponga un botón de pago que cobra **exactamente el monto de esa cotización**, y que un pago confirmado se convierta en un **evento reutilizable** (estado en el CRM + perfil de cliente en Supabase, base del futuro Portal de Clientes).

Hoy existe una única página genérica `https://www.grupo-inducom.com/pago-en-paypal/`, sin monto ni trazabilidad. El proyecto sustituye ese comportamiento por un pago identificado por cotización.

## 1.2 Las cinco decisiones que estructuran todo el diseño

| # | Decisión | Consecuencia directa |
|---|---|---|
| 1 | **`hs_status == APPROVAL_NOT_NEEDED` es la única puerta de entrada** | Ningún otro estado dispara lógica PayPal. Primera validación de todo workflow. |
| 2 | **1 Deal = 1 Quote** | El link de pago puede vivir en una propiedad del **Deal**; no hacen falta múltiples links simultáneos. |
| 3 | **Supabase es el sistema de estado técnico** | HubSpot no almacena máquina de estados; solo refleja resultados de cara al comercial. |
| 4 | **Smart Payment Link estable por cotización** (recomendación técnica de este plan, §20) | El valor del link **no cambia** cuando cambia el monto ⇒ la republicación deja de ser un evento recurrente y pasa a ser excepcional. Es la mitigación estructural del riesgo de loop. |
| 5 | **Una orden PayPal obsoleta nunca se captura** | La validación de captura es servidor-side, contra Supabase, y revalida fingerprint, versión, monto y estado de la quote. |

## 1.3 El hallazgo más importante del análisis

El prompt de requerimientos describe un ciclo obligatorio de **despublicar → cambiar link → republicar** cada vez que cambia el monto. Ese ciclo es correcto pero peligroso: es exactamente el que produce el loop descrito en §19, y además **bloquea la cotización** (`hs_locked`) y regenera su URL pública, lo que es visible e incómodo para el comercial y el cliente.

La causa raíz es acoplar el valor del link al identificador de la orden PayPal (que cambia cuando cambia el monto). Si en cambio el link es **determinista y derivado del `quote_number`**, el valor almacenado en el Deal es constante durante toda la vida de la cotización:

```text
https://www.grupo-inducom.com/pago-en-paypal/?q={quote_number}&t={link_token}
```

Con esto:

* el link se escribe **una sola vez**, cuando la cotización entra por primera vez al sistema;
* un cambio de precio, cantidad o producto **no requiere republicar**: solo actualiza la orden PayPal detrás del mismo link;
* el ciclo de republicación queda implementado igual (es obligatorio para el primer link y para contingencias), pero se ejecuta de forma excepcional en lugar de en cada edición;
* la protección anti-loop sigue siendo obligatoria y se implementa completa.

Este plan implementa **ambas cosas**: el ciclo completo de despublicación/republicación exigido por el requerimiento, y el Smart Link que hace que ese ciclo casi nunca tenga que dispararse.

## 1.4 Alcance del MVP en una frase

Del evento de cotización publicada en HubSpot hasta el perfil de cliente creado en Supabase después de un pago capturado, con idempotencia, anti-loop, validación pre-capture y trazabilidad de versiones.

---

# 2. CONTEXTO

## 2.1 Situación actual

* Grupo Inducom opera HubSpot como CRM y emite cotizaciones con una **plantilla personalizada** (HubL) que contiene lógica económica propia.
* Existe una página de pago PayPal genérica, sin monto asociado ni vínculo con la cotización.
* n8n ya es el orquestador de automatizaciones de la empresa (existen flujos previos HubSpot ↔ Odoo).
* Supabase es la base de datos elegida para este proyecto y para el futuro Portal de Clientes.

## 2.2 Problemas que resuelve el proyecto

| Problema actual | Efecto |
|---|---|
| El cliente paga un monto que él mismo escribe | Pagos incompletos, sobrepagos, conciliación manual |
| No hay relación pago ↔ cotización | Imposible saber qué cotización se pagó sin revisar correo |
| El estado de pago no llega al CRM | El comercial pregunta a contabilidad |
| No existe base de clientes que hayan pagado | No hay insumo para el Portal de Clientes ni para beneficios |

## 2.3 Actores

| Actor | Rol |
|---|---|
| Comercial Inducom | Crea el Deal, arma la cotización, la publica |
| Cliente final | Abre la cotización, presiona el botón de pago, aprueba en PayPal |
| n8n | Orquestador: reacciona a eventos, reconcilia, escribe en Supabase y HubSpot |
| Supabase | Verdad operativa: estado, versiones, eventos, perfiles |
| PayPal | Procesa el pago y emite webhooks |
| Responsable de automatizaciones | Implementa y opera los workflows |

## 2.4 Principios rectores

1. HubSpot administra la relación comercial y la cotización.
2. `hs_status = APPROVAL_NOT_NEEDED` habilita el análisis PayPal.
3. Supabase conserva estado técnico, versiones, eventos y trazabilidad.
4. n8n orquesta; no almacena estado propio.
5. PayPal procesa el pago; no es fuente de verdad del negocio.
6. Una modificación de la cotización puede provocar actualización de link, despublicación y republicación.
7. La automatización debe reconocer su propia republicación y evitar loops.
8. Una PayPal Order obsoleta nunca debe poder capturarse.
9. Un pago completado es un evento reutilizable.
10. La base de clientes post-pago es el cimiento del Portal General de Clientes.

---

# 3. ALCANCE

## 3.1 Dentro del alcance (MVP)

* Sincronización HubSpot Quote → Supabase disparada por evento.
* Validación estricta de `hs_status`.
* Snapshot normalizado y fingerprints económico y de metadata.
* Motor económico único (`calculateInducomQuoteFinancials`).
* Comisión PayPal desacoplada y desactivada por defecto.
* Creación, PATCH, reemplazo y versionado de PayPal Orders.
* Smart Payment Link con resolución y validación Just-In-Time.
* Ciclo de despublicación / actualización de propiedad del Deal / republicación.
* Protección anti-loop.
* Captura validada servidor-side.
* Recepción y verificación de webhooks PayPal, con idempotencia.
* Persistencia de pagos y actualización del estado de pago en HubSpot.
* Creación y deduplicación de `customer_payment_profiles` y `customer_payments`.
* RLS, logging con `correlation_id`, catálogo de errores, retries, KPIs.
* QA funcional, de seguridad, de concurrencia y de reconciliación.

## 3.2 Fuera del alcance (MVP)

* Reembolsos y disputas (Fase 2).
* Dashboards y alertas operativas (Fase 2).
* Portal de Clientes: UI, autenticación, invitaciones (Fase 3). Solo se deja **preparado el modelo de datos**.
* Pagos parciales, planes de pago, suscripciones.
* Múltiples cotizaciones activas por Deal.
* Métodos de pago distintos de PayPal.
* Facturación electrónica / SRI.

## 3.3 Supuestos

| # | Supuesto | Si es falso |
|---|---|---|
| S1 | La cuenta HubSpot permite crear una app privada con scopes de quotes, deals, contacts, companies, line items | Se requiere Operations Hub / permisos de admin; ver §46 |
| S2 | Existe dominio conectado en HubSpot para publicar quotes | La publicación por API falla; hay que conectar dominio antes del día 2 |
| S3 | La página `pago-en-paypal` puede alojar lógica servidor-side (o redirigir a un endpoint controlado) | El Smart Link necesita un resolutor; ver §20.6 |
| S4 | La cuenta PayPal es Business y admite webhooks | Sin webhooks el pago no se confirma automáticamente |
| S5 | Moneda única USD (Ecuador) | Multi-moneda exige extender fingerprint y fee |

---

# 4. REGLAS DEFINITIVAS DEL NEGOCIO

Estas reglas están **cerradas**. No se reabren durante la implementación.

```text
R1  DATABASE            = SUPABASE
R2  ORQUESTADOR         = n8n
R3  CRM                 = HubSpot
R4  PAYMENT PROVIDER    = PayPal
R5  1 DEAL              = 1 QUOTE
R6  QUOTE PUBLICADA     = hs_status == "APPROVAL_NOT_NEEDED"
```

Reglas derivadas, igualmente vinculantes:

| ID | Regla |
|---|---|
| R7 | Ningún `hs_status` distinto de `APPROVAL_NOT_NEEDED` ejecuta lógica PayPal (ni crear, ni PATCH, ni cambiar link). |
| R8 | Recibir un webhook **no** equivale a "la cotización está publicada". Siempre se re-consulta la quote en HubSpot y se valida `hs_status`. |
| R9 | El identificador comercial principal es `quote_number`. Además se persisten `hubspot_deal_id`, `hubspot_quote_id`, `hubspot_portal_id`. |
| R10 | El monto mostrado al cliente, el calculado por n8n y el almacenado en Supabase deben coincidir. Discrepancia ⇒ `TOTAL_MISMATCH` y el pago se detiene. |
| R11 | La comisión PayPal está **desactivada** (`PAYPAL_FEE_ENABLED = false`) hasta que exista fórmula aprobada. `paypal_fee_amount = 0`, `paypal_total = quote_total`. |
| R12 | Una orden marcada `SUPERSEDED` nunca puede capturarse. |
| R13 | Una cotización con `is_paid = true` no genera nuevas órdenes ni acepta nuevas capturas. |
| R14 | El historial de versiones de órdenes nunca se borra ni se sobrescribe. |
| R15 | La captura solo ocurre servidor-side, nunca disparada directamente por el navegador con datos del navegador. |

---

# 5. ARQUITECTURA

## 5.1 Vista de componentes

```text
┌──────────────────────────────────────────────────────────────────────┐
│                              HUBSPOT                                 │
│  Deal ──1:1── Quote ──*── Line Items                                 │
│   │             │                                                    │
│   │             └─ hs_status, hs_quote_link, plantilla HubL          │
│   └─ Propiedad "Link de pago de Paypal" + props de estado PayPal     │
└───────────┬──────────────────────────────────────────▲───────────────┘
            │ evento (workflow → webhook)              │ PATCH props
            ▼                                          │
┌──────────────────────────────────────────────────────┴───────────────┐
│                                n8n                                   │
│  HUBSPOT_QUOTE_PAYPAL_SYNC · PAYPAL_ORDER_RECONCILIATION             │
│  PAYPAL_LINK_UPDATE_AND_REPUBLISH · PAYPAL_SMART_LINK_RESOLVER       │
│  PAYPAL_CAPTURE_VALIDATION · PAYPAL_WEBHOOK_HANDLER                  │
│  PAYPAL_PAYMENT_COMPLETED · CUSTOMER_PAYMENT_PROFILE_SYNC            │
│  HUBSPOT_PAYMENT_STATUS_SYNC                                         │
└───────┬──────────────────────────────────────────────┬───────────────┘
        │ SQL / RPC                                    │ REST
        ▼                                              ▼
┌───────────────────────────────┐        ┌─────────────────────────────┐
│           SUPABASE            │        │           PAYPAL            │
│ paypal_quote_payments         │        │ OAuth2 client_credentials   │
│ paypal_order_versions         │        │ Orders v2: POST/GET/PATCH   │
│ paypal_payment_events         │        │ Capture                     │
│ customer_payment_profiles     │◀───────│ Webhooks + verify-signature │
│ customer_payments             │        └─────────────────────────────┘
│ paypal_sync_log               │
└───────────────────────────────┘
        │
        ▼
  Futuro Portal de Clientes (Fase 3)
```

## 5.2 Flujo de sincronización (dirección CRM → pago)

```text
HubSpot  →  n8n  →  Supabase  →  PayPal
```

## 5.3 Flujo de confirmación (dirección pago → CRM y base de clientes)

```text
PayPal Webhooks → n8n → Supabase → HubSpot
                            └────→ Base general de clientes → Portal futuro
```

## 5.4 Responsabilidad por capa (regla de no duplicación)

| Capa | Es responsable de | **No** es responsable de |
|---|---|---|
| HubSpot | Relación comercial, contenido de la cotización, publicación | Máquina de estados técnica, versiones de orden |
| n8n | Orquestación, llamadas API, decisiones de flujo | Persistir estado propio, cálculos duplicados |
| Supabase | Estado, versiones, eventos, idempotencia, locks | Lógica de negocio comercial |
| PayPal | Autorización y captura del dinero | Saber si la cotización sigue vigente |

## 5.5 Ambientes

| Ambiente | HubSpot | PayPal | Supabase | n8n |
|---|---|---|---|---|
| DEV | Sandbox portal o portal real con Deals de prueba marcados | Sandbox | Proyecto `inducom-payments-dev` | Workflows con sufijo `_DEV` |
| PROD | Portal productivo | Live | Proyecto `inducom-payments` | Workflows productivos |

Regla: **una credencial nunca se comparte entre ambientes**, y el `PAYPAL_ENV` se resuelve por variable, nunca por rama de código.

---

# 6. HUBSPOT

## 6.1 Objetos involucrados

| Objeto | Uso | Endpoint base |
|---|---|---|
| Quote | Fuente del monto y del estado de publicación | `/crm/v3/objects/quotes/{id}` |
| Deal | Portador del link de pago y del estado de pago | `/crm/v3/objects/deals/{id}` |
| Line Items | Detalle económico | asociaciones de la quote |
| Company | Datos fiscales del cliente | `/crm/v3/objects/companies/{id}` |
| Contact | Persona que paga | `/crm/v3/objects/contacts/{id}` |

## 6.2 Propiedades de Quote a leer

```text
hs_object_id
hs_quote_number        (o la propiedad real que Inducom usa como número de cotización)
hs_title
hs_status
hs_quote_link
hs_quote_amount
hs_currency
hs_expiration_date
hs_locked
hs_esign_enabled
hs_sign_status
hs_lastmodifieddate
```

> ⚠️ **Verificar en el portal real** el nombre interno de la propiedad que Inducom usa como número de cotización visible al cliente. No asumir `hs_quote_number` sin comprobarlo (§46-P2).

## 6.3 Propiedades de Deal a crear o confirmar

| Nombre visible | Internal name propuesto | Objeto | Tipo | Función |
|---|---|---|---|---|
| Link de pago de Paypal | *(obtener el real del portal)* | Deal | Single-line text / URL | Valor que consume la plantilla de cotización para renderizar el botón |
| Estado de pago PayPal | `paypal_payment_status` | Deal | Dropdown | `PENDIENTE`, `LINK_GENERADO`, `APROBADO`, `PAGADO`, `ERROR` |
| PayPal Order ID | `paypal_order_id` | Deal | Single-line text | Orden vigente |
| PayPal Capture ID | `paypal_capture_id` | Deal | Single-line text | Captura del pago confirmado |
| Monto PayPal | `paypal_amount` | Deal | Number (currency) | Monto efectivamente cobrado |
| Comisión PayPal | `paypal_fee_amount` | Deal | Number (currency) | 0 mientras `PAYPAL_FEE_ENABLED = false` |
| Fecha de pago PayPal | `paypal_paid_at` | Deal | Date picker | Fecha de captura |
| Última sincronización PayPal | `paypal_last_sync_at` | Deal | Date picker | Diagnóstico |
| Versión PayPal | `paypal_payment_version` | Deal | Number | Versión económica vigente |
| Último error PayPal | `paypal_last_error` | Deal | Single-line text | Código de §32 |

> ⚠️ **No asumir el internal name de "Link de pago de Paypal".** Antes de escribir cualquier workflow, obtenerlo con:
> `GET /crm/v3/properties/deals` y filtrar por `label` que contenga "Paypal". Registrar el valor real en la variable de entorno `HS_DEAL_PAYPAL_LINK_PROP`.

## 6.4 Workflow interno de HubSpot (valor inicial)

Al crearse un Deal, un workflow nativo de HubSpot escribe en la propiedad de link:

```text
https://www.grupo-inducom.com/pago-en-paypal/
```

Este es el **fallback**. La página de fallback debe mostrar un mensaje claro del tipo "Esta cotización aún no tiene un pago asociado. Contacte a su asesor." y **nunca** un formulario de monto libre.

## 6.5 Plantilla de cotización (HubL)

La plantilla personalizada de Inducom debe:

1. Leer la propiedad de link desde el **Deal asociado**, no desde la Quote.
2. Renderizar el botón de pago solo si el valor difiere del fallback.
3. No calcular el monto para el pago: el monto lo determina el backend. La plantilla solo enlaza.

Bloque conceptual:

```jinja
{% set paypal_link = deal.HS_DEAL_PAYPAL_LINK_PROP %}
{% if paypal_link and paypal_link != "https://www.grupo-inducom.com/pago-en-paypal/" %}
  <a class="btn-paypal" href="{{ paypal_link }}">Pagar con PayPal</a>
{% else %}
  <p>El pago en línea de esta cotización aún no está habilitado.</p>
{% endif %}
```

> ⚠️ **Tarea del día 1**: revisar la plantilla real y documentar de dónde salen `subtotal`, `discount`, `tax`, `total`. El motor económico de §11.3 debe reproducir esa lógica exactamente (§46-P1).

## 6.6 Eventos: cómo llega el disparo a n8n

Dos alternativas, en orden de preferencia:

| Opción | Mecanismo | Ventaja | Requisito |
|---|---|---|---|
| **A (recomendada)** | Workflow de HubSpot sobre Quote con acción **Webhook** hacia n8n cuando `hs_status` cambia | Control fino, filtrable, sin app privada para eventos | Operations Hub Professional |
| B | Suscripción de webhooks de app privada a `quote.propertyChange` de `hs_status` | No depende de Operations Hub | Requiere app y validación de firma `X-HubSpot-Signature-v3` |

En ambos casos aplica **R8**: el payload del evento se usa solo para obtener el `quoteId`; el resto se re-consulta contra la API.

Endpoint receptor en n8n:

```text
POST https://{n8n-host}/webhook/hubspot/quote-event
Header: X-Inducom-Token: {secreto compartido}
Body mínimo: { "quoteId": "...", "portalId": "...", "subscriptionType": "..." }
```

---

# 7. `hs_status` — LA PUERTA DE ENTRADA

## 7.1 Estados posibles

| `hs_status` | Significado en HubSpot | ¿Ejecuta lógica PayPal? |
|---|---|---|
| `DRAFT` | Borrador, editable | **No** |
| `PENDING_APPROVAL` | Esperando aprobación interna | **No** |
| `APPROVED` | Aprobada internamente | **No** (fuera del uso de Inducom) |
| `REJECTED` | Rechazada | **No** |
| `APPROVAL_NOT_NEEDED` | **Publicada y disponible para el cliente** | **Sí** |

Para Inducom: `APPROVAL_NOT_NEEDED` ≡ cotización publicada.

## 7.2 Comportamiento cuando el estado no es el esperado

```javascript
// Primera validación real del workflow, después de re-consultar la quote.
if (quote.hs_status !== 'APPROVAL_NOT_NEEDED') {
  await supabase.upsertQuoteStatusOnly({
    hubspot_quote_id: quote.id,
    hs_status: quote.hs_status,
    last_processed_hubspot_status: quote.hs_status,
    last_sync_at: now()
  });
  log('QUOTE_NOT_PUBLISHED', { quote_id: quote.id, hs_status: quote.hs_status });
  return END; // NO crear orden, NO PATCH, NO tocar el link
}
```

Registrar el estado es útil para diagnóstico y **no** viola la regla: no se crea ni modifica nada de PayPal.

## 7.3 Efecto colateral de publicar y despublicar

Comportamiento confirmado de la API de Quotes de HubSpot, relevante para §17 y §18:

* Publicar es `PATCH` con `{"properties": {"hs_status": "APPROVAL_NOT_NEEDED"}}`; la cotización queda accesible en una URL pública (`hs_quote_link`) y `hs_locked` pasa a `true`.
* **Para modificar cualquier propiedad de una quote publicada hay que devolverla antes a `DRAFT`, `PENDING_APPROVAL` o `REJECTED`.** Esa es la mecánica real de "despublicar".
* La publicación puede tardar: el estado intermedio se refleja en la UI como "Publicando cotización" y la URL pública puede no estar disponible de inmediato. El workflow **no debe asumir disponibilidad instantánea** (ver política de espera en §18.4).
* Publicar exige que existan las asociaciones requeridas (plantilla, line items, deal) y un dominio conectado en el portal.

> Nota importante: el link de pago vive en el **Deal**, no en la Quote. Actualizar una propiedad del Deal **no requiere despublicar la Quote**. La despublicación solo es necesaria si la plantilla renderizó el valor de forma estática al momento de publicar. **Esto debe verificarse empíricamente el día 1** (§46-P3): si la plantilla resuelve la propiedad del Deal en cada carga de la página pública, todo el ciclo de despublicación/republicación se vuelve innecesario en el caso normal, y el sistema gana enormemente en simplicidad y seguridad. El plan implementa el ciclo de todos modos, porque debe existir como capacidad.

---

# 8. SUPABASE COMO ORQUESTADOR DE ESTADO

## 8.1 Rol

Supabase (PostgreSQL gestionado) es la **verdad operativa**. Responde, en cualquier momento y sin consultar a HubSpot ni a PayPal:

* ¿esta cotización ya fue procesada?
* ¿qué versión económica tiene vigente?
* ¿qué link PayPal está publicado y cuál debería estarlo?
* ¿qué PayPal Order corresponde a la versión vigente?
* ¿qué monto exacto debe cobrarse?
* ¿alguna orden fue reemplazada?
* ¿el pago ya se realizó?
* ¿qué eventos PayPal se procesaron?
* ¿qué cliente pagó?

## 8.2 Funcionalidades de Supabase que sí se usan, y por qué

| Funcionalidad | Uso concreto | Justificación |
|---|---|---|
| PostgreSQL | Todo el modelo | Base del proyecto |
| `uuid` (`gen_random_uuid()`) | PK de todas las tablas | Identificadores no adivinables |
| `JSONB` | `quote_snapshot`, `payload`, `normalized_snapshot` | Auditoría fiel sin esquematizar HubSpot |
| Índices | Búsquedas por `quote_number`, `paypal_order_id`, `email` | Resolución del Smart Link en <50 ms |
| Constraints | `UNIQUE` sobre identificadores, `CHECK` sobre estados | Idempotencia declarativa |
| Funciones SQL + RPC | `resolve_payment_link()`, `claim_quote_for_processing()`, `register_payment()` | Atomicidad real; n8n no puede garantizarla |
| Triggers | `updated_at`, versionado automático, log de transiciones | Consistencia sin depender del orquestador |
| Row Level Security | Todas las tablas operativas | Ninguna tabla de pagos accesible con `anon` |

## 8.3 Funcionalidades que **no** se usan en el MVP

| Funcionalidad | Decisión | Motivo |
|---|---|---|
| Edge Functions | No en MVP | n8n ya cubre la orquestación. Se reevalúa solo si el resolutor del Smart Link necesita latencia menor o si la página no puede llamar a n8n (§20.6). |
| Supabase Auth | No en MVP | No hay usuarios finales todavía; entra en Fase 3 (Portal). |
| Realtime | No | Ningún consumidor lo necesita. |
| Storage | No | No se almacenan archivos en esta fase. |

---

# 9. MODELO DE DATOS

## 9.1 Diagrama entidad-relación

```text
                     paypal_quote_payments (1 por cotización)
                     PK id · UQ hubspot_quote_id · UQ hubspot_deal_id · UQ quote_number
                              │
             ┌────────────────┼─────────────────────┐
             │ 1:N            │ 1:N                 │ 1:N
             ▼                ▼                     ▼
   paypal_order_versions  paypal_payment_events  paypal_sync_log
   (historial inmutable)  (webhooks, UQ event_id)  (auditoría)
             │
             │ 1:1 (cuando se captura)
             ▼
      customer_payments ──N:1──▶ customer_payment_profiles
```

## 9.2 `paypal_quote_payments` — estado actual de la cotización

| Campo | Tipo | Notas |
|---|---|---|
| `id` | `uuid` PK | `gen_random_uuid()` |
| `hubspot_portal_id` | `text` | Multi-portal a futuro |
| `hubspot_deal_id` | `text` | **UNIQUE** (por R5) |
| `hubspot_quote_id` | `text` | **UNIQUE** |
| `quote_number` | `text` | **UNIQUE**, identificador comercial |
| `hs_status` | `text` | Último valor leído |
| `last_processed_hubspot_status` | `text` | Para detectar transiciones |
| `quote_public_url` | `text` | `hs_quote_link` |
| `currency` | `char(3)` | `USD` |
| `quote_subtotal` | `numeric(14,2)` | |
| `quote_discount` | `numeric(14,2)` | |
| `quote_tax` | `numeric(14,2)` | |
| `quote_total` | `numeric(14,2)` | Monto de la cotización |
| `paypal_fee_enabled` | `boolean` | `false` por R11 |
| `paypal_fee_formula_version` | `text` | `null` mientras no exista fórmula |
| `paypal_fee_amount` | `numeric(14,2)` | `0` por R11 |
| `paypal_total` | `numeric(14,2)` | Monto que efectivamente se cobra |
| `payment_fingerprint` | `char(64)` | SHA-256 económico |
| `metadata_fingerprint` | `char(64)` | SHA-256 de datos de cliente |
| `payment_version` | `integer` | Se incrementa con cada cambio económico |
| `link_version` | `integer` | Se incrementa solo si cambia el valor del link |
| `current_paypal_order_id` | `text` | Orden vigente |
| `current_paypal_order_status` | `text` | `CREATED`/`APPROVED`/`COMPLETED`/`VOIDED`/`PAYER_ACTION_REQUIRED` |
| `link_token` | `text` | **UNIQUE**, secreto de alta entropía del Smart Link |
| `payment_link` | `text` | Valor actualmente presente en el Deal |
| `expected_payment_link` | `text` | Valor que **debería** estar en el Deal |
| `last_synced_payment_link` | `text` | Último valor confirmado como sincronizado |
| `sync_status` | `text` | Máquina de estados de §13 |
| `republish_required` | `boolean` | |
| `republish_in_progress` | `boolean` | Bandera anti-loop |
| `republish_attempts` | `integer` | Corta el loop en el intento N (§19.5) |
| `republish_started_at` | `timestamptz` | Para expirar republicaciones colgadas |
| `is_paid` | `boolean` | |
| `quote_snapshot` | `jsonb` | Snapshot normalizado vigente |
| `last_error_code` | `text` | Catálogo §32 |
| `last_error_at` | `timestamptz` | |
| `created_at` / `updated_at` / `last_sync_at` / `paid_at` | `timestamptz` | |

## 9.3 `paypal_order_versions` — historial inmutable

Una fila por versión económica. **Nunca se borra ni se sobrescribe** (R14).

| Campo | Tipo | Notas |
|---|---|---|
| `id` | `uuid` PK | |
| `quote_payment_id` | `uuid` FK | → `paypal_quote_payments.id` |
| `payment_version` | `integer` | Único junto con `quote_payment_id` |
| `paypal_order_id` | `text` | Puede repetirse si se hizo PATCH sobre la misma orden |
| `paypal_approve_url` | `text` | HATEOAS `rel=approve` / `payer-action` |
| `quote_total` | `numeric(14,2)` | Congelado |
| `paypal_fee_amount` | `numeric(14,2)` | Congelado |
| `paypal_total` | `numeric(14,2)` | Congelado |
| `currency` | `char(3)` | |
| `payment_fingerprint` | `char(64)` | El fingerprint que originó esta versión |
| `payment_link` | `text` | Link vigente en esa versión |
| `status` | `text` | `ACTIVE`, `SUPERSEDED`, `COMPLETED`, `VOIDED`, `EXPIRED`, `FAILED` |
| `is_current` | `boolean` | Solo una fila `true` por cotización (índice parcial único) |
| `line_items_snapshot` | `jsonb` | Detalle congelado |
| `created_at` | `timestamptz` | |
| `superseded_at` | `timestamptz` | |
| `approved_at` | `timestamptz` | |
| `captured_at` | `timestamptz` | |

Ejemplo del historial esperado:

```text
Quote 100025
  ├─ v1 → Order A → SUPERSEDED
  ├─ v2 → Order B → SUPERSEDED
  └─ v3 → Order C → COMPLETED   (is_current = true)
```

## 9.4 `paypal_payment_events` — webhooks

| Campo | Tipo | Notas |
|---|---|---|
| `id` | `uuid` PK | |
| `paypal_event_id` | `text` | **UNIQUE** — pilar de la idempotencia |
| `event_type` | `text` | `PAYMENT.CAPTURE.COMPLETED`, etc. |
| `paypal_order_id` | `text` | |
| `capture_id` | `text` | |
| `quote_payment_id` | `uuid` FK NULL | Puede llegar antes de poder resolverse |
| `signature_verified` | `boolean` | |
| `processed` | `boolean` | |
| `processing_attempts` | `integer` | |
| `processing_error` | `text` | |
| `payload` | `jsonb` | Cuerpo íntegro |
| `received_at` / `processed_at` | `timestamptz` | |

## 9.5 `customer_payment_profiles` — base general de clientes

| Campo | Tipo | Notas |
|---|---|---|
| `id` | `uuid` PK | |
| `hubspot_contact_id` | `text` | |
| `hubspot_company_id` | `text` | |
| `email_normalized` | `text` | `lower(trim(email))`, **UNIQUE** |
| `email` | `text` | Valor original |
| `first_name` / `last_name` | `text` | |
| `company_name` | `text` | |
| `tax_id` | `text` | RUC / cédula |
| `phone` | `text` | |
| `country` | `char(2)` | |
| `first_payment_at` / `last_payment_at` | `timestamptz` | |
| `payments_count` | `integer` | |
| `total_paid` | `numeric(14,2)` | |
| `portal_status` | `text` | §25 |
| `portal_user_id` | `uuid` | Reservado Fase 3 |
| `portal_invited_at` / `portal_registered_at` | `timestamptz` | |
| `created_at` / `updated_at` | `timestamptz` | |

## 9.6 `customer_payments` — historial de pagos

| Campo | Tipo | Notas |
|---|---|---|
| `id` | `uuid` PK | |
| `customer_id` | `uuid` FK | → `customer_payment_profiles.id` |
| `quote_payment_id` | `uuid` FK | |
| `quote_number` / `hubspot_quote_id` / `hubspot_deal_id` | `text` | |
| `paypal_order_id` | `text` | |
| `paypal_capture_id` | `text` | **UNIQUE** |
| `quote_amount` / `paypal_fee` / `paid_amount` | `numeric(14,2)` | |
| `currency` | `char(3)` | |
| `payment_status` | `text` | `COMPLETED`, `PENDING`, `DENIED`, `REFUNDED` |
| `paid_at` | `timestamptz` | |
| `raw_capture` | `jsonb` | |

## 9.7 `paypal_sync_log` — auditoría

Una fila por decisión relevante del orquestador: `correlation_id`, workflow, quote, deal, `hs_status`, fingerprint, versión, order id, capture id, monto, link anterior, link nuevo, estado de republicación, acción, código de error, timestamp.

## 9.8 Constraints definitivos propuestos

```text
UNIQUE (hubspot_quote_id)                         -- 1 registro por cotización
UNIQUE (hubspot_deal_id)                          -- válido por R5; ver nota
UNIQUE (quote_number)
UNIQUE (link_token)
UNIQUE (quote_payment_id, payment_version)        -- versiones
UNIQUE INDEX ... WHERE is_current                 -- una sola versión vigente
UNIQUE (paypal_event_id)                          -- idempotencia de webhooks
UNIQUE (paypal_capture_id)                        -- un capture = un pago
UNIQUE (lower(trim(email)))                       -- deduplicación de clientes
CHECK (paypal_total >= 0)
CHECK (sync_status IN (...))
```

> Nota sobre `UNIQUE (hubspot_deal_id)`: es correcto bajo R5, y es deseable porque convierte la regla de negocio en una garantía de la base. Riesgo operativo: si alguien crea una segunda cotización sobre el mismo Deal en HubSpot (que la UI no impide), el `INSERT` fallará. Ese fallo es el comportamiento deseado — debe registrarse como error `DEAL_ALREADY_HAS_QUOTE` y notificarse, **no** resolverse relajando el constraint.

---

# 10. SQL (Supabase / PostgreSQL)

Todo el DDL vive en un esquema dedicado `payments`, no en `public`, para que ninguna tabla quede expuesta por defecto a la API REST de Supabase.

## 10.1 Esquema, tipos y utilidades

```sql
create schema if not exists payments;

create type payments.sync_status as enum (
  'NEW',
  'ANALYZING',
  'PAYPAL_SYNC_REQUIRED',
  'LINK_UPDATE_REQUIRED',
  'REPUBLISH_REQUIRED',
  'REPUBLISH_IN_PROGRESS',
  'SYNCED',
  'PAID',
  'ERROR'
);

create type payments.order_version_status as enum (
  'ACTIVE', 'SUPERSEDED', 'COMPLETED', 'VOIDED', 'EXPIRED', 'FAILED'
);

create type payments.portal_status as enum (
  'NOT_ELIGIBLE', 'ELIGIBLE', 'PENDING_INVITATION',
  'INVITED', 'REGISTERED', 'ACTIVE', 'DISABLED'
);

create or replace function payments.touch_updated_at()
returns trigger language plpgsql as $$
begin
  new.updated_at = now();
  return new;
end $$;
```

## 10.2 Tabla principal

```sql
create table payments.paypal_quote_payments (
  id                            uuid primary key default gen_random_uuid(),

  hubspot_portal_id             text not null,
  hubspot_deal_id               text not null,
  hubspot_quote_id              text not null,
  quote_number                  text not null,

  hs_status                     text,
  last_processed_hubspot_status text,
  quote_public_url              text,

  currency                      char(3) not null default 'USD',
  quote_subtotal                numeric(14,2) not null default 0,
  quote_discount                numeric(14,2) not null default 0,
  quote_tax                     numeric(14,2) not null default 0,
  quote_total                   numeric(14,2) not null default 0,

  paypal_fee_enabled            boolean not null default false,
  paypal_fee_formula_version    text,
  paypal_fee_amount             numeric(14,2) not null default 0,
  paypal_total                  numeric(14,2) not null default 0,

  payment_fingerprint           char(64),
  metadata_fingerprint          char(64),
  payment_version               integer not null default 0,
  link_version                  integer not null default 0,

  current_paypal_order_id       text,
  current_paypal_order_status   text,

  link_token                    text,
  payment_link                  text,
  expected_payment_link         text,
  last_synced_payment_link      text,

  sync_status                   payments.sync_status not null default 'NEW',
  republish_required            boolean not null default false,
  republish_in_progress         boolean not null default false,
  republish_attempts            integer not null default 0,
  republish_started_at          timestamptz,

  is_paid                       boolean not null default false,

  quote_snapshot                jsonb,
  last_error_code               text,
  last_error_at                 timestamptz,

  processing_lock_id            uuid,
  processing_lock_at            timestamptz,

  created_at                    timestamptz not null default now(),
  updated_at                    timestamptz not null default now(),
  last_sync_at                  timestamptz,
  paid_at                       timestamptz,

  constraint uq_pqp_quote_id  unique (hubspot_quote_id),
  constraint uq_pqp_deal_id   unique (hubspot_deal_id),
  constraint uq_pqp_quote_num unique (quote_number),
  constraint uq_pqp_token     unique (link_token),
  constraint ck_pqp_totals    check (paypal_total >= 0 and quote_total >= 0),
  constraint ck_pqp_fee       check (
    (paypal_fee_enabled = false and paypal_fee_amount = 0)
    or paypal_fee_enabled = true
  )
);

create index ix_pqp_sync_status on payments.paypal_quote_payments (sync_status);
create index ix_pqp_order_id    on payments.paypal_quote_payments (current_paypal_order_id);
create index ix_pqp_unpaid      on payments.paypal_quote_payments (updated_at)
  where is_paid = false;

create trigger tg_pqp_touch before update on payments.paypal_quote_payments
for each row execute function payments.touch_updated_at();
```

## 10.3 Versiones de órdenes

```sql
create table payments.paypal_order_versions (
  id                  uuid primary key default gen_random_uuid(),
  quote_payment_id    uuid not null references payments.paypal_quote_payments(id) on delete restrict,
  payment_version     integer not null,

  paypal_order_id     text,
  paypal_approve_url  text,

  quote_total         numeric(14,2) not null,
  paypal_fee_amount   numeric(14,2) not null default 0,
  paypal_total        numeric(14,2) not null,
  currency            char(3) not null default 'USD',

  payment_fingerprint char(64) not null,
  payment_link        text,

  status              payments.order_version_status not null default 'ACTIVE',
  is_current          boolean not null default true,

  line_items_snapshot jsonb,

  created_at          timestamptz not null default now(),
  superseded_at       timestamptz,
  approved_at         timestamptz,
  captured_at         timestamptz,

  constraint uq_pov_version unique (quote_payment_id, payment_version)
);

-- Solo una versión vigente por cotización.
create unique index uq_pov_current
  on payments.paypal_order_versions (quote_payment_id)
  where is_current;

create index ix_pov_order_id on payments.paypal_order_versions (paypal_order_id);
```

`on delete restrict` es intencional: el historial no puede desaparecer por un borrado accidental de la cabecera.

## 10.4 Eventos PayPal

```sql
create table payments.paypal_payment_events (
  id                  uuid primary key default gen_random_uuid(),
  paypal_event_id     text not null,
  event_type          text not null,
  paypal_order_id     text,
  capture_id          text,
  quote_payment_id    uuid references payments.paypal_quote_payments(id),

  signature_verified  boolean not null default false,
  processed           boolean not null default false,
  processing_attempts integer not null default 0,
  processing_error    text,

  payload             jsonb not null,

  received_at         timestamptz not null default now(),
  processed_at        timestamptz,

  constraint uq_ppe_event_id unique (paypal_event_id)
);

create index ix_ppe_pending on payments.paypal_payment_events (received_at)
  where processed = false;
```

## 10.5 Clientes y pagos

```sql
create table payments.customer_payment_profiles (
  id                    uuid primary key default gen_random_uuid(),
  hubspot_contact_id    text,
  hubspot_company_id    text,

  email                 text,
  email_normalized      text generated always as (lower(btrim(email))) stored,
  first_name            text,
  last_name             text,
  company_name          text,
  tax_id                text,
  phone                 text,
  country               char(2),

  first_payment_at      timestamptz,
  last_payment_at       timestamptz,
  payments_count        integer not null default 0,
  total_paid            numeric(14,2) not null default 0,

  portal_status         payments.portal_status not null default 'NOT_ELIGIBLE',
  portal_user_id        uuid,
  portal_invited_at     timestamptz,
  portal_registered_at  timestamptz,

  created_at            timestamptz not null default now(),
  updated_at            timestamptz not null default now()
);

create unique index uq_cpp_email on payments.customer_payment_profiles (email_normalized)
  where email_normalized is not null;
create unique index uq_cpp_contact on payments.customer_payment_profiles (hubspot_contact_id)
  where hubspot_contact_id is not null;
create index ix_cpp_tax_id on payments.customer_payment_profiles (tax_id);

create trigger tg_cpp_touch before update on payments.customer_payment_profiles
for each row execute function payments.touch_updated_at();

create table payments.customer_payments (
  id                  uuid primary key default gen_random_uuid(),
  customer_id         uuid not null references payments.customer_payment_profiles(id),
  quote_payment_id    uuid not null references payments.paypal_quote_payments(id),

  quote_number        text not null,
  hubspot_quote_id    text,
  hubspot_deal_id     text,

  paypal_order_id     text not null,
  paypal_capture_id   text not null,

  quote_amount        numeric(14,2) not null,
  paypal_fee          numeric(14,2) not null default 0,
  paid_amount         numeric(14,2) not null,
  currency            char(3) not null default 'USD',

  payment_status      text not null default 'COMPLETED',
  paid_at             timestamptz not null,
  raw_capture         jsonb,

  created_at          timestamptz not null default now(),

  constraint uq_cp_capture unique (paypal_capture_id)
);

create index ix_cp_customer on payments.customer_payments (customer_id, paid_at desc);
```

## 10.6 Log de sincronización

```sql
create table payments.paypal_sync_log (
  id                 bigserial primary key,
  correlation_id     text not null,
  workflow           text not null,
  quote_payment_id   uuid references payments.paypal_quote_payments(id),
  quote_number       text,
  hubspot_deal_id    text,
  hs_status          text,
  payment_fingerprint char(64),
  payment_version    integer,
  paypal_order_id    text,
  paypal_capture_id  text,
  amount             numeric(14,2),
  previous_link      text,
  new_link           text,
  republish_state    text,
  action             text not null,
  error_code         text,
  detail             jsonb,
  created_at         timestamptz not null default now()
);

create index ix_psl_correlation on payments.paypal_sync_log (correlation_id);
create index ix_psl_created on payments.paypal_sync_log (created_at desc);
```

## 10.7 RPC crítica: tomar la cotización para procesar (lock)

Evita que dos ejecuciones simultáneas de n8n procesen la misma cotización.

```sql
create or replace function payments.claim_quote_for_processing(
  p_hubspot_quote_id text,
  p_lock_ttl_seconds integer default 120
) returns table (claimed boolean, quote_payment_id uuid, lock_id uuid)
language plpgsql security definer as $$
declare
  v_lock uuid := gen_random_uuid();
  v_id   uuid;
begin
  update payments.paypal_quote_payments q
     set processing_lock_id = v_lock,
         processing_lock_at = now()
   where q.hubspot_quote_id = p_hubspot_quote_id
     and (
       q.processing_lock_at is null
       or q.processing_lock_at < now() - make_interval(secs => p_lock_ttl_seconds)
     )
  returning q.id into v_id;

  if v_id is null then
    return query select false, null::uuid, null::uuid;
  else
    return query select true, v_id, v_lock;
  end if;
end $$;
```

El TTL de 120 s libera locks huérfanos si una ejecución de n8n muere a mitad de camino.

## 10.8 RPC crítica: registrar un pago de forma atómica

Una sola transacción hace todo lo que debe ocurrir o no ocurrir junto.

```sql
create or replace function payments.register_payment(
  p_quote_payment_id  uuid,
  p_order_id          text,
  p_capture_id        text,
  p_paid_amount       numeric,
  p_currency          char(3),
  p_paid_at           timestamptz,
  p_customer          jsonb,     -- {email, first_name, last_name, company_name, tax_id, phone, country, hubspot_contact_id, hubspot_company_id}
  p_raw_capture       jsonb
) returns uuid
language plpgsql security definer as $$
declare
  v_customer_id uuid;
  v_payment_id  uuid;
  v_quote       payments.paypal_quote_payments;
begin
  select * into v_quote
    from payments.paypal_quote_payments
   where id = p_quote_payment_id
   for update;                                   -- lock de fila

  if v_quote.is_paid then
    raise exception 'QUOTE_ALREADY_PAID';
  end if;

  -- Deduplicación: contacto de HubSpot primero, email después.
  select id into v_customer_id
    from payments.customer_payment_profiles
   where (p_customer->>'hubspot_contact_id' is not null
          and hubspot_contact_id = p_customer->>'hubspot_contact_id')
      or (p_customer->>'email' is not null
          and email_normalized = lower(btrim(p_customer->>'email')))
   limit 1;

  if v_customer_id is null then
    insert into payments.customer_payment_profiles (
      hubspot_contact_id, hubspot_company_id, email, first_name, last_name,
      company_name, tax_id, phone, country, first_payment_at, last_payment_at,
      payments_count, total_paid, portal_status
    ) values (
      p_customer->>'hubspot_contact_id', p_customer->>'hubspot_company_id',
      p_customer->>'email', p_customer->>'first_name', p_customer->>'last_name',
      p_customer->>'company_name', p_customer->>'tax_id', p_customer->>'phone',
      coalesce(p_customer->>'country','EC'), p_paid_at, p_paid_at,
      1, p_paid_amount, 'ELIGIBLE'
    ) returning id into v_customer_id;
  else
    update payments.customer_payment_profiles
       set last_payment_at = greatest(coalesce(last_payment_at, p_paid_at), p_paid_at),
           first_payment_at = least(coalesce(first_payment_at, p_paid_at), p_paid_at),
           payments_count = payments_count + 1,
           total_paid = total_paid + p_paid_amount,
           hubspot_contact_id = coalesce(hubspot_contact_id, p_customer->>'hubspot_contact_id'),
           hubspot_company_id = coalesce(hubspot_company_id, p_customer->>'hubspot_company_id'),
           tax_id = coalesce(tax_id, p_customer->>'tax_id'),
           portal_status = case when portal_status = 'NOT_ELIGIBLE'
                                then 'ELIGIBLE' else portal_status end
     where id = v_customer_id;
  end if;

  insert into payments.customer_payments (
    customer_id, quote_payment_id, quote_number, hubspot_quote_id, hubspot_deal_id,
    paypal_order_id, paypal_capture_id, quote_amount, paypal_fee, paid_amount,
    currency, payment_status, paid_at, raw_capture
  ) values (
    v_customer_id, p_quote_payment_id, v_quote.quote_number,
    v_quote.hubspot_quote_id, v_quote.hubspot_deal_id,
    p_order_id, p_capture_id, v_quote.quote_total, v_quote.paypal_fee_amount,
    p_paid_amount, p_currency, 'COMPLETED', p_paid_at, p_raw_capture
  )
  on conflict (paypal_capture_id) do nothing      -- idempotencia dura
  returning id into v_payment_id;

  if v_payment_id is null then
    return null;                                   -- ya estaba registrado
  end if;

  update payments.paypal_quote_payments
     set is_paid = true, paid_at = p_paid_at,
         sync_status = 'PAID',
         current_paypal_order_status = 'COMPLETED'
   where id = p_quote_payment_id;

  update payments.paypal_order_versions
     set status = 'COMPLETED', captured_at = p_paid_at
   where quote_payment_id = p_quote_payment_id and is_current;

  return v_payment_id;
end $$;
```

## 10.9 RPC de resolución del Smart Link (solo lectura)

```sql
create or replace function payments.resolve_payment_link(
  p_quote_number text,
  p_token        text
) returns table (
  quote_payment_id uuid, hubspot_quote_id text, hubspot_deal_id text,
  paypal_order_id text, paypal_total numeric, currency char(3),
  payment_version integer, sync_status payments.sync_status, is_paid boolean
) language sql security definer stable as $$
  select q.id, q.hubspot_quote_id, q.hubspot_deal_id,
         q.current_paypal_order_id, q.paypal_total, q.currency,
         q.payment_version, q.sync_status, q.is_paid
    from payments.paypal_quote_payments q
   where q.quote_number = p_quote_number
     and q.link_token = p_token;
$$;
```

Devuelve cero filas si el token no coincide: el resolutor no distingue entre "no existe" y "token inválido", lo que evita enumeración de cotizaciones.

---

# 11. SNAPSHOTS Y MOTOR ECONÓMICO

## 11.1 Por qué un snapshot normalizado

El JSON crudo de HubSpot **no sirve** para comparar versiones: cambia el orden de claves, incluye timestamps de modificación, campos calculados y metadatos que se mueven sin que cambie nada económico. Comparar crudo produce falsos positivos permanentes y, con ellos, republicaciones innecesarias.

Regla: **nunca comparar JSON bruto de HubSpot**. Siempre normalizar primero.

## 11.2 Qué se consulta cuando `hs_status = APPROVAL_NOT_NEEDED`

En este orden, y siempre contra la API (nunca contra el payload del webhook):

1. `GET /crm/v3/objects/quotes/{quoteId}` con `properties` y `associations=deals,line_items`
2. `GET /crm/v3/objects/deals/{dealId}` con las propiedades PayPal
3. `GET /crm/v3/objects/deals/{dealId}/associations/companies` → `GET companies/{id}`
4. `GET /crm/v3/objects/deals/{dealId}/associations/contacts` → `GET contacts/{id}`
5. `GET /crm/v3/objects/line_items/batch/read` con los ids asociados a la quote

## 11.3 Motor económico único: `calculateInducomQuoteFinancials()`

Existe **una sola** implementación de este cálculo, en un nodo Code de n8n reutilizado por todos los workflows (o publicado como sub-workflow invocable). No se duplica.

```javascript
/**
 * Reproduce exactamente la lógica económica de la plantilla de cotización de Inducom.
 * ⚠️ Los operadores concretos (orden de descuento vs impuesto, redondeo, base
 *    imponible) deben confirmarse contra la plantilla real el día 1. Ver §46-P1.
 */
function calculateInducomQuoteFinancials(lineItems, quoteProps) {
  const round2 = n => Math.round((Number(n) + Number.EPSILON) * 100) / 100;

  let subtotal = 0, discount = 0, tax = 0;

  for (const li of lineItems) {
    const qty       = Number(li.quantity ?? 0);
    const unitPrice = Number(li.price ?? 0);
    const gross     = round2(qty * unitPrice);

    const lineDiscount = li.hs_discount_percentage
      ? round2(gross * Number(li.hs_discount_percentage) / 100)
      : round2(Number(li.discount ?? 0));

    const net       = round2(gross - lineDiscount);
    const lineTax   = li.hs_tax_rate
      ? round2(net * Number(li.hs_tax_rate) / 100)
      : round2(Number(li.tax ?? 0));

    subtotal += gross;
    discount += lineDiscount;
    tax      += lineTax;
  }

  subtotal = round2(subtotal);
  discount = round2(discount);
  tax      = round2(tax);
  const total = round2(subtotal - discount + tax);

  return { subtotal, discount, tax, total, currency: quoteProps.hs_currency || 'USD' };
}
```

## 11.4 Validación cruzada obligatoria

```javascript
const computed = calculateInducomQuoteFinancials(lineItems, quote.properties);
const hubspotTotal = Number(quote.properties.hs_quote_amount ?? 0);

if (Math.abs(computed.total - hubspotTotal) > 0.01) {
  throw new PaymentError('TOTAL_MISMATCH', {
    computed: computed.total, hubspot: hubspotTotal, quote: quote.id
  });
}
```

Ante `TOTAL_MISMATCH`: **no** se crea orden, **no** se toca el link, se marca `sync_status = ERROR`, se escribe `last_error_code` y se notifica. No hay retry automático (§33).

Se garantiza así la cadena:

```text
Monto mostrado al cliente = Monto calculado por n8n = Monto en Supabase = Monto en PayPal
```

## 11.5 Estructura del snapshot normalizado

```json
{
  "schema_version": 1,
  "quote": {
    "quote_number": "COT-100025",
    "hubspot_quote_id": "123456789",
    "hubspot_deal_id": "987654321",
    "currency": "USD",
    "expiration_date": "2026-09-30"
  },
  "economics": {
    "subtotal": 1200.00,
    "discount": 100.00,
    "tax": 132.00,
    "total": 1232.00,
    "paypal_fee": 0,
    "paypal_total": 1232.00,
    "fee_formula_version": null
  },
  "line_items": [
    { "sku": "IND-0001", "name": "Bomba centrífuga 2HP",
      "quantity": 2, "unit_price": 500.00, "discount": 50.00,
      "tax": 60.00, "line_total": 1010.00 }
  ],
  "metadata": {
    "company_id": "111", "company_name": "Cliente S.A.", "tax_id": "0999999999001",
    "contact_id": "222", "contact_name": "Juan Pérez",
    "email": "juan@cliente.com", "phone": "+593999999999", "country": "EC"
  },
  "captured_at": "2026-08-10T14:03:22Z"
}
```

Reglas de normalización, sin excepción:

1. Line items ordenados por `sku`, luego por `name`.
2. Todos los importes con exactamente 2 decimales, como número, no string.
3. Claves ordenadas alfabéticamente antes de serializar.
4. Se excluyen `hs_lastmodifieddate`, `hs_createdate`, `updatedAt` y cualquier metadato de auditoría de HubSpot.
5. Strings con `trim()`; `null` y `""` se normalizan a `null`.

---

# 12. FINGERPRINTS

## 12.1 Dos fingerprints, dos consecuencias distintas

| Fingerprint | Cubre | Si cambia |
|---|---|---|
| `payment_fingerprint` | Todo lo económico | Nueva versión, reconciliación PayPal, posible nueva orden |
| `metadata_fingerprint` | Datos del cliente | Solo se actualiza Supabase; **no** se toca PayPal |

Un cambio de teléfono no debe costarle a nadie una orden nueva ni una republicación. Esa es la razón de separar los dos.

## 12.2 Cálculo

```javascript
const crypto = require('crypto');

function stableStringify(value) {
  if (Array.isArray(value)) return '[' + value.map(stableStringify).join(',') + ']';
  if (value && typeof value === 'object') {
    return '{' + Object.keys(value).sort()
      .map(k => JSON.stringify(k) + ':' + stableStringify(value[k]))
      .join(',') + '}';
  }
  return JSON.stringify(value);
}

function paymentFingerprint(snapshot) {
  const payload = {
    currency: snapshot.quote.currency,
    subtotal: snapshot.economics.subtotal,
    discount: snapshot.economics.discount,
    tax: snapshot.economics.tax,
    total: snapshot.economics.total,
    paypal_fee: snapshot.economics.paypal_fee,
    paypal_total: snapshot.economics.paypal_total,
    fee_formula_version: snapshot.economics.fee_formula_version,
    items: snapshot.line_items
      .map(i => ({ sku: i.sku, name: i.name, quantity: i.quantity,
                   unit_price: i.unit_price, discount: i.discount,
                   tax: i.tax, line_total: i.line_total }))
      .sort((a, b) => (a.sku + a.name).localeCompare(b.sku + b.name))
  };
  return crypto.createHash('sha256').update(stableStringify(payload)).digest('hex');
}

function metadataFingerprint(snapshot) {
  const m = snapshot.metadata;
  return crypto.createHash('sha256').update(stableStringify({
    company_id: m.company_id, company_name: m.company_name, tax_id: m.tax_id,
    contact_id: m.contact_id, contact_name: m.contact_name,
    email: m.email, phone: m.phone, country: m.country
  })).digest('hex');
}
```

## 12.3 Propiedades exigidas

| Propiedad | Cumplimiento |
|---|---|
| Determinista | `stableStringify` ordena claves; los items se ordenan explícitamente |
| Sensible al cambio de producto con mismo monto | Incluye `sku` y `name`, no solo el total ⇒ **Caso QA 5 pasa** |
| Insensible a metadatos de HubSpot | Se excluyen en la normalización |
| Versionado | `fee_formula_version` forma parte del hash ⇒ cambiar la fórmula de comisión invalida todos los fingerprints y fuerza reconciliación (**Caso QA 18**) |

## 12.4 Interpretación

```text
nuevo == almacenado   →  no hay cambio económico  →  no crear ni modificar orden
nuevo != almacenado   →  nueva versión económica  →  reconciliar contra PayPal
```

---

# 13. MÁQUINA DE ESTADOS

## 13.1 Estados de `sync_status`

| Estado | Significado | Salidas posibles |
|---|---|---|
| `NEW` | Registro recién creado, aún no analizado | `ANALYZING` |
| `ANALYZING` | n8n está evaluando el snapshot | `SYNCED`, `PAYPAL_SYNC_REQUIRED`, `ERROR` |
| `PAYPAL_SYNC_REQUIRED` | Cambió el fingerprint; hay que reconciliar la orden | `LINK_UPDATE_REQUIRED`, `SYNCED`, `ERROR` |
| `LINK_UPDATE_REQUIRED` | El link del Deal difiere del esperado | `REPUBLISH_REQUIRED`, `SYNCED`, `ERROR` |
| `REPUBLISH_REQUIRED` | Hay que despublicar/republicar | `REPUBLISH_IN_PROGRESS`, `ERROR` |
| `REPUBLISH_IN_PROGRESS` | Ciclo en curso; se espera el webhook propio | `SYNCED`, `ERROR` |
| `SYNCED` | Todo consistente; nada por hacer | `ANALYZING` (nuevo evento), `PAID` |
| `PAID` | Cotización pagada; estado terminal operativo | — (solo Fase 2: refunds) |
| `ERROR` | Requiere intervención | `ANALYZING` (tras corrección manual) |

## 13.2 Diagrama de transiciones

```text
        ┌────────┐
        │  NEW   │
        └───┬────┘
            ▼
      ┌───────────┐   sin cambios     ┌────────┐
      │ ANALYZING ├──────────────────▶│ SYNCED │◀──────────┐
      └─────┬─────┘                   └───┬────┘           │
            │ fingerprint distinto        │ webhook nuevo  │
            ▼                             └────────────────┘
  ┌──────────────────────┐
  │ PAYPAL_SYNC_REQUIRED │──── link igual ──────────────▶ SYNCED
  └──────────┬───────────┘
             │ link distinto
             ▼
  ┌───────────────────────┐
  │ LINK_UPDATE_REQUIRED  │
  └──────────┬────────────┘
             ▼
  ┌───────────────────────┐      ┌───────────────────────┐
  │  REPUBLISH_REQUIRED   ├─────▶│ REPUBLISH_IN_PROGRESS │
  └───────────────────────┘      └───────────┬───────────┘
                                             │ webhook propio detectado
                                             ▼
                                          SYNCED
                                             │ PAYMENT.CAPTURE.COMPLETED
                                             ▼
                                           PAID

  Cualquier estado ── excepción ──▶ ERROR ── corrección manual ──▶ ANALYZING
```

## 13.3 Invariantes

| # | Invariante | Se verifica en |
|---|---|---|
| I1 | Si `is_paid = true` entonces `sync_status = PAID` y no se crean órdenes | RPC `register_payment`, §21 |
| I2 | Como máximo una fila `is_current = true` por cotización | índice único parcial |
| I3 | Si `republish_in_progress = true`, ningún workflow inicia otro ciclo de republicación | §19 |
| I4 | `expected_payment_link` se escribe **antes** de tocar HubSpot | §18 |
| I5 | `payment_version` es estrictamente creciente | RPC de versionado |
| I6 | Nunca se captura una versión con `status = SUPERSEDED` | §21 |

---

# 14. PAYPAL ORDERS

## 14.1 Autenticación

```http
POST https://api-m.paypal.com/v1/oauth2/token
Authorization: Basic base64(CLIENT_ID:CLIENT_SECRET)
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
```

El token dura ~9 horas. Se cachea en Supabase o en la credencial de n8n con margen de renovación de 5 minutos. **Nunca** se pide un token por cada llamada.

Sandbox: `https://api-m.sandbox.paypal.com`.

## 14.2 Crear orden

```http
POST /v2/checkout/orders
Authorization: Bearer {token}
PayPal-Request-Id: {correlation_id}     ← idempotencia (§27)
Prefer: return=representation
```

```json
{
  "intent": "CAPTURE",
  "purchase_units": [{
    "reference_id": "default",
    "custom_id": "COT-100025:v3",
    "invoice_id": "COT-100025-V3",
    "description": "Cotizacion COT-100025 - Grupo Inducom",
    "amount": { "currency_code": "USD", "value": "1232.00" }
  }],
  "payment_source": {
    "paypal": {
      "experience_context": {
        "brand_name": "Grupo Inducom",
        "locale": "es-EC",
        "user_action": "PAY_NOW",
        "return_url": "https://www.grupo-inducom.com/pago-en-paypal/retorno",
        "cancel_url": "https://www.grupo-inducom.com/pago-en-paypal/cancelado"
      }
    }
  }
}
```

### Decisión de diseño: no enviar `items`

PayPal **no permite** hacer PATCH del array `items` de un `purchase_unit`; sí permite hacer PATCH del `amount`. Si se envía el detalle de productos, cualquier cambio de línea obliga a crear una orden nueva aunque el total no cambie.

**Decisión: el MVP envía solo `amount`, `description`, `custom_id` e `invoice_id`.** El detalle de productos ya lo ve el cliente en la cotización de HubSpot, que es el documento comercial. Esto mantiene el PATCH viable y reduce el número de órdenes reemplazadas.

`invoice_id` incluye la versión (`COT-100025-V3`) porque PayPal rechaza un `invoice_id` duplicado ya pagado — protección adicional contra doble cobro.

## 14.3 Consultar orden

```http
GET /v2/checkout/orders/{order_id}
```

Se ejecuta **siempre antes de decidir** cualquier acción sobre una orden existente. Nunca se confía en `current_paypal_order_status` almacenado.

## 14.4 Actualizar orden (PATCH)

```http
PATCH /v2/checkout/orders/{order_id}
```

```json
[{
  "op": "replace",
  "path": "/purchase_units/@reference_id=='default'/amount",
  "value": { "currency_code": "USD", "value": "1350.00" }
}]
```

Restricciones confirmadas de la API:

* Se puede actualizar una orden en estado `CREATED` o `APPROVED`; **no** una en `COMPLETED`.
* `items` y `payee` no son parcheables; `amount` sí.
* PayPal recomienda expresamente determinar el monto final **antes** de la aprobación y evitar el PATCH cuando sea posible.
* Si se cobra más de lo aprobado por el comprador, la captura devuelve `422 PAYER_ACTION_REQUIRED` con una URL `payer-action` para que el comprador vuelva a aprobar.

**Política de Inducom, derivada de lo anterior:**

| Estado de la orden | Acción |
|---|---|
| `CREATED` | PATCH del `amount`. Se conserva la misma orden y la misma URL de aprobación. |
| `APPROVED` | **No** se hace PATCH del monto. Se marca `SUPERSEDED` y se crea una orden nueva. |
| Cualquier otro | Ver matriz §14.6. |

El motivo de no parchear en `APPROVED`: el cliente aprobó un monto concreto: cambiarlo por detrás es incorrecto comercialmente y además desemboca en `PAYER_ACTION_REQUIRED` en el momento más caro del flujo, la captura.

## 14.5 Capturar

```http
POST /v2/checkout/orders/{order_id}/capture
PayPal-Request-Id: {correlation_id}:capture
```

Solo se ejecuta después de superar **todas** las validaciones de §21.

## 14.6 Matriz de reconciliación PayPal

Se aplica cuando `payment_fingerprint` cambió, después de un `GET` de la orden vigente.

| Estado real de la orden | Acción sobre PayPal | Acción sobre versiones | ¿Cambia el link? |
|---|---|---|---|
| `CREATED` | `PATCH` del `amount` | Se mantiene la versión, se actualizan montos y fingerprint; se registra una nueva fila de versión con el mismo `paypal_order_id` | **No** (misma orden, mismo approve URL, mismo Smart Link) |
| `CREATED` y el PATCH falla | Crear orden nueva | Versión anterior → `SUPERSEDED`; nueva versión `ACTIVE` | No con Smart Link; sí con link directo |
| `APPROVED` | No capturar. Crear orden nueva | Versión anterior → `SUPERSEDED` (`superseded_at = now()`); nueva versión `ACTIVE`; se solicita nueva aprobación | No con Smart Link; sí con link directo |
| `COMPLETED` | No modificar nada | `is_paid = true`, `sync_status = PAID` | No |
| `VOIDED` | Crear orden nueva | Versión anterior → `VOIDED`; nueva `ACTIVE` | No con Smart Link |
| `PAYER_ACTION_REQUIRED` | Crear orden nueva | Anterior → `SUPERSEDED` | No con Smart Link |
| `404` / expirada / no encontrada | Crear orden nueva | Anterior → `EXPIRED`; nueva `ACTIVE` | No con Smart Link |
| Error 5xx / timeout | **No decidir**. Retry con backoff (§33); si persiste → `ERROR` | Sin cambios | No |

Regla transversal: **ante duda sobre el estado real de una orden, nunca se captura y nunca se asume que quedó vieja.** Se consulta otra vez.

## 14.7 Anulación lógica

PayPal no ofrece un mecanismo universal para "borrar" una orden anterior. La garantía la da Inducom, del lado de Supabase:

```text
is_current            = false
status                = 'SUPERSEDED'
payment_version       < versión vigente
payment_fingerprint  != fingerprint vigente
```

Cualquiera de esas cuatro condiciones basta para rechazar una captura (§21). La orden puede seguir existiendo en PayPal y estar aprobada: **nunca se capturará**, porque la captura la ejecuta Inducom, no el cliente.

---

# 15. COMISIÓN PAYPAL DESACOPLADA

## 15.1 Estado actual

La fórmula **no está definida** y no se inventa. El diseño no se bloquea por ella.

## 15.2 Configuración

```text
PAYPAL_FEE_ENABLED          = false
PAYPAL_FEE_FORMULA_VERSION  = null
PAYPAL_FEE_PERCENT          = null
PAYPAL_FEE_FIXED_AMOUNT     = null
```

Mientras `PAYPAL_FEE_ENABLED = false`:

```text
paypal_fee_amount = 0
paypal_total      = quote_total
```

## 15.3 Función desacoplada

```javascript
/**
 * Único punto del sistema donde se calcula la comisión.
 * Ningún workflow debe calcular comisión por su cuenta.
 */
function calculatePayPalFee({ quote_total, currency = 'USD', country = 'EC' }) {
  const cfg = {
    enabled:         env.PAYPAL_FEE_ENABLED === 'true',
    formula_version: env.PAYPAL_FEE_FORMULA_VERSION || null,
    percent:         Number(env.PAYPAL_FEE_PERCENT ?? 0),
    fixed:           Number(env.PAYPAL_FEE_FIXED_AMOUNT ?? 0),
    mode:            env.PAYPAL_FEE_MODE || 'SURCHARGE'   // SURCHARGE | GROSS_UP
  };

  if (!cfg.enabled) {
    return { fee_enabled: false, fee_formula_version: null,
             fee_amount: 0, final_paypal_amount: round2(quote_total) };
  }

  const round2 = n => Math.round((n + Number.EPSILON) * 100) / 100;
  let fee, final;

  if (cfg.mode === 'GROSS_UP') {
    // El cliente paga de modo que Inducom reciba quote_total neto.
    final = round2((quote_total + cfg.fixed) / (1 - cfg.percent / 100));
    fee   = round2(final - quote_total);
  } else {
    fee   = round2(quote_total * cfg.percent / 100 + cfg.fixed);
    final = round2(quote_total + fee);
  }

  return { fee_enabled: true, fee_formula_version: cfg.formula_version,
           fee_amount: fee, final_paypal_amount: final };
}
```

Contrato de entrada/salida:

```json
// entrada
{ "quote_total": 0, "currency": "USD", "country": "EC" }
// salida
{ "fee_enabled": false, "fee_formula_version": null,
  "fee_amount": 0, "final_paypal_amount": 0 }
```

## 15.4 Fórmulas futuras soportadas sin rehacer workflows

Porcentaje · porcentaje + fijo · gross-up · por país · por moneda · por rango de monto. Cualquiera de ellas se implementa dentro de `calculatePayPalFee()` y se identifica con un `PAYPAL_FEE_FORMULA_VERSION` nuevo.

## 15.5 Efecto del versionado de la fórmula

`fee_formula_version` forma parte del `payment_fingerprint`. Consecuencia deliberada: **activar o cambiar la fórmula invalida los fingerprints de todas las cotizaciones abiertas y dispara reconciliación automática.** Es el comportamiento correcto — el monto a cobrar cambió.

Antes de activar la comisión en producción:

1. Se acuerda la fórmula por escrito con Inducom.
2. Se define si es recargo al cliente (`SURCHARGE`) o absorción (`GROSS_UP`); tiene implicaciones legales y tributarias en Ecuador que **debe validar Inducom, no el equipo técnico**.
3. Se verifica en sandbox con al menos 3 montos distintos.
4. Se activa fuera de horario comercial y se monitorea la ola de reconciliaciones.

---

# 16. CAMBIO DEL LINK DE PAGO

## 16.1 Cuándo cambia

| Situación | ¿Cambia el link? (Smart Link, §20) | ¿Cambia el link? (link directo PayPal) |
|---|---|---|
| Primera vez que la cotización entra al sistema | **Sí** (de fallback a personalizado) | Sí |
| Cambia el monto y se hace PATCH de la orden | No | No (mismo approve URL) |
| Cambia el monto y se crea orden nueva | **No** | **Sí** |
| Cambia solo metadata del cliente | No | No |
| La cotización se paga | No | No |
| Rotación manual del `link_token` por incidente de seguridad | Sí | — |

Esta tabla es la justificación cuantitativa de la recomendación de §20: con Smart Link, el link cambia **una vez en la vida de la cotización**.

## 16.2 Comparación de valores

```javascript
const needsLinkUpdate =
  normalizeUrl(deal.properties[HS_DEAL_PAYPAL_LINK_PROP]) !==
  normalizeUrl(row.expected_payment_link);
```

`normalizeUrl` recorta espacios, unifica el esquema a `https`, elimina la barra final ambigua y ordena los query params. Sin esta normalización, diferencias cosméticas producirían republicaciones falsas — una de las causas más probables de loop.

## 16.3 Orden obligatorio de escritura

```text
1. Supabase: expected_payment_link = nuevo_link   ← SIEMPRE PRIMERO
2. Supabase: republish_in_progress = true
3. HubSpot:  despublicar quote
4. HubSpot:  actualizar propiedad del Deal
5. HubSpot:  republicar quote
6. Supabase: confirmar SYNCED cuando llegue el webhook propio
```

Si el paso 1 se hiciera después de tocar HubSpot, el webhook de republicación podría llegar antes de que Supabase supiera qué link esperar, y el sistema no reconocería su propia republicación. **Ese es exactamente el origen del loop infinito.**

---

# 17. DESPUBLICACIÓN

## 17.1 Mecánica real

HubSpot no tiene un endpoint "unpublish". Despublicar es devolver la quote a un estado editable:

```http
PATCH /crm/v3/objects/quotes/{quoteId}
{ "properties": { "hs_status": "DRAFT" } }
```

Efectos: la quote deja de ser accesible públicamente, `hs_locked` vuelve a `false` y las propiedades se pueden modificar.

## 17.2 Precondiciones

```text
sync_status              = LINK_UPDATE_REQUIRED
republish_in_progress    = false            (aún no iniciado)
is_paid                  = false            ← nunca despublicar una cotización pagada
expected_payment_link    ya escrito en Supabase
republish_attempts       < 3
```

## 17.3 Riesgos operativos y mitigaciones

| Riesgo | Mitigación |
|---|---|
| El cliente abre la cotización justo mientras está despublicada y ve un error | Ventana de segundos; además el Smart Link (§20) elimina la necesidad de despublicar en el caso normal |
| El cliente está pagando en PayPal en ese instante | La validación pre-capture (§21) bloquea la captura; el dinero no se cobra |
| La republicación falla y la cotización queda en `DRAFT` | Alerta inmediata + `sync_status = ERROR` + procedimiento de §43.3 |
| Se pierde `hs_quote_link` al republicar | Se registra la URL anterior en el log; si cambia, se notifica al comercial |

## 17.4 Regla dura

**Nunca se despublica una cotización cuando `is_paid = true` o `current_paypal_order_status = 'COMPLETED'`.** Un pago cerrado no se toca.

---

# 18. REPUBLICACIÓN

## 18.1 Secuencia de 8 pasos

| Paso | Acción | Sistema |
|---|---|---|
| 1 | `sync_status = LINK_UPDATE_REQUIRED` | Supabase |
| 2 | Despublicar la cotización (`hs_status = DRAFT`) | HubSpot |
| 3 | `PATCH` de la propiedad del Deal con el nuevo link | HubSpot |
| 4 | `expected_payment_link = nuevo_link`, `republish_in_progress = true`, `republish_attempts += 1`, `republish_started_at = now()` | Supabase |
| 5 | Republicar (`hs_status = APPROVAL_NOT_NEEDED`) | HubSpot |
| 6 | Esperar el nuevo evento | — |
| 7 | El nuevo evento llega con `hs_status = APPROVAL_NOT_NEEDED` | HubSpot → n8n |
| 8 | El workflow consulta Supabase y reconoce su propia republicación | Supabase |

> Nota de implementación: los pasos 1 y 4 se ejecutan **antes** de las escrituras en HubSpot que dependen de ellos. El orden efectivo de escritura es el de §16.3.

## 18.2 Condición de cierre

```javascript
if (
  quote.hs_status === 'APPROVAL_NOT_NEEDED' &&
  currentFingerprint === row.payment_fingerprint &&
  normalizeUrl(dealPaymentLink) === normalizeUrl(row.expected_payment_link) &&
  row.republish_in_progress === true
) {
  await supabase.update(row.id, {
    sync_status: 'SYNCED',
    republish_in_progress: false,
    republish_required: false,
    republish_attempts: 0,
    last_synced_payment_link: dealPaymentLink,
    link_version: row.link_version + 1,
    last_sync_at: now()
  });
  return 'REPUBLISH_CONFIRMED';   // ← NO se vuelve a generar nada de PayPal
}
```

## 18.3 Verificación de que la publicación realmente ocurrió

La publicación en HubSpot no siempre es instantánea. Después del paso 5:

```javascript
const deadline = Date.now() + 90_000;
let published = false;
while (Date.now() < deadline) {
  await sleep(5_000);
  const q = await hubspot.getQuote(quoteId, ['hs_status', 'hs_quote_link']);
  if (q.properties.hs_status === 'APPROVAL_NOT_NEEDED' && q.properties.hs_quote_link) {
    published = true; break;
  }
}
if (!published) {
  await markError(row.id, 'REPUBLISH_FAILED');
  await alert('Cotización quedó despublicada', { quote_number: row.quote_number });
}
```

Este polling es la red de seguridad ante el escenario documentado en el que la publicación queda colgada y la URL pública no se genera.

## 18.4 Timeout de republicación colgada

Un job cada 10 minutos:

```sql
update payments.paypal_quote_payments
   set sync_status = 'ERROR',
       last_error_code = 'REPUBLISH_FAILED',
       last_error_at = now(),
       republish_in_progress = false
 where republish_in_progress = true
   and republish_started_at < now() - interval '15 minutes';
```

Sin esto, una republicación fallida dejaría la cotización bloqueada para siempre en `REPUBLISH_IN_PROGRESS`.

---

# 19. PROTECCIÓN ANTI-LOOP

## 19.1 El loop que hay que evitar

```text
publicar → webhook → n8n analiza → cambia link → despublicar
       → publicar → webhook → n8n analiza → cambia link → ...
```

## 19.2 Las cuatro barreras

| # | Barrera | Qué corta |
|---|---|---|
| **B1** | Fingerprint estable | Si nada económico cambió, no hay motivo para tocar PayPal. Corta el 95 % de los casos. |
| **B2** | `expected_payment_link` vs link real del Deal | Después de republicar, ambos coinciden ⇒ no hay nada que actualizar. |
| **B3** | `republish_in_progress` | Bandera explícita: "este webhook lo causé yo". |
| **B4** | `republish_attempts` | Corte duro: al tercer intento se declara `REPUBLISH_LOOP_DETECTED` y se detiene. |

## 19.3 Evaluación de no-acción

```javascript
function decideAction(ctx) {
  const { quote, deal, row, currentFingerprint, currentMetaFingerprint } = ctx;

  // Puerta 0 — hs_status
  if (quote.hs_status !== 'APPROVAL_NOT_NEEDED') return 'END_NOT_PUBLISHED';

  // Puerta 1 — ya pagada
  if (row?.is_paid) return 'END_ALREADY_PAID';

  // Puerta 2 — no existe registro
  if (!row) return 'CREATE_NEW';

  // Puerta 3 — corte duro anti-loop
  if (row.republish_attempts >= 3) return 'ERROR_LOOP_DETECTED';

  // Puerta 4 — este webhook es consecuencia de mi propia republicación
  if (row.republish_in_progress &&
      currentFingerprint === row.payment_fingerprint &&
      normalizeUrl(deal.paypal_link) === normalizeUrl(row.expected_payment_link)) {
    return 'CONFIRM_REPUBLISH';
  }

  // Puerta 5 — todo sincronizado
  if (currentFingerprint === row.payment_fingerprint &&
      normalizeUrl(deal.paypal_link) === normalizeUrl(row.expected_payment_link) &&
      row.sync_status === 'SYNCED') {
    return currentMetaFingerprint === row.metadata_fingerprint
      ? 'NO_ACTION_REQUIRED'
      : 'UPDATE_METADATA_ONLY';        // no toca PayPal
  }

  // Puerta 6 — cambio económico real
  if (currentFingerprint !== row.payment_fingerprint) return 'RECONCILE_PAYPAL';

  // Puerta 7 — el link del Deal no es el esperado (edición manual, fallo previo)
  return 'REPAIR_LINK';
}
```

## 19.4 Trazabilidad de cada decisión

Cada retorno de `decideAction` se escribe en `paypal_sync_log` con su `correlation_id`. Al depurar un supuesto loop, la secuencia de acciones en el log muestra exactamente en qué puerta se está reentrando.

## 19.5 Corte duro

```javascript
if (row.republish_attempts >= 3) {
  await supabase.update(row.id, {
    sync_status: 'ERROR',
    last_error_code: 'REPUBLISH_LOOP_DETECTED',
    last_error_at: now(),
    republish_in_progress: false
  });
  await alert('Posible loop de republicación detenido', {
    quote_number: row.quote_number, attempts: row.republish_attempts
  });
  return END;
}
```

El contador se reinicia a 0 únicamente cuando una republicación se confirma con éxito (§18.2).

## 19.6 Protección adicional a nivel de n8n

* **Deduplicación de eventos de entrada**: si llegan dos webhooks para el mismo `quoteId` con menos de 5 s de diferencia, se procesa uno solo (el lock de §10.7 lo garantiza).
* **Concurrencia 1 por cotización**: el workflow `HUBSPOT_QUOTE_PAYPAL_SYNC` no ejecuta dos veces en paralelo sobre la misma quote, porque `claim_quote_for_processing` devuelve `claimed = false` a la segunda.

---

# 20. SMART PAYMENT LINK

## 20.1 Las dos alternativas

### Alternativa A — Approval link directo de PayPal

Se guarda en el Deal la URL HATEOAS `rel=approve` de la orden vigente:

```text
https://www.paypal.com/checkoutnow?token=5O190127TN364715T
```

| Ventaja | Desventaja |
|---|---|
| Cero infraestructura adicional | El valor cambia cada vez que se crea una orden nueva ⇒ despublicar/republicar recurrente |
| Un salto menos para el cliente | Sin validación Just-In-Time: si la cotización cambió hace 10 segundos, el cliente paga el monto viejo |
| — | La orden puede expirar (las órdenes PayPal no aprobadas caducan) y el link queda muerto sin que nadie lo sepa |
| — | Expone el token de la orden en una propiedad del CRM |

### Alternativa B — Smart Payment Link controlado por Inducom

```text
https://www.grupo-inducom.com/pago-en-paypal/?q=COT-100025&t={link_token}
```

| Ventaja | Desventaja |
|---|---|
| **Valor estable**: no cambia aunque cambie la orden | Requiere un resolutor servidor-side |
| Permite validación Just-In-Time antes de mandar al cliente a PayPal | Un salto más |
| Permite revocar el acceso rotando `link_token` | — |
| Permite mostrar un mensaje claro cuando la cotización ya se pagó o venció | — |
| No expone identificadores de PayPal en el CRM | — |
| Reduce la republicación a un evento excepcional | — |

## 20.2 Recomendación

**Se adopta la Alternativa B.** Los criterios pedidos —seguridad, control de expiración y capacidad de revalidación— apuntan los tres en la misma dirección, y como beneficio adicional resuelve estructuralmente el problema de loops de republicación, que es el riesgo técnico más alto del proyecto.

## 20.3 El token

```javascript
const linkToken = crypto.randomBytes(24).toString('base64url'); // 32 chars, 192 bits
```

* Se genera una vez por cotización y se guarda en `link_token` (`UNIQUE`).
* No es derivable del `quote_number` ni de ningún dato del negocio.
* Rotarlo invalida el link anterior de inmediato (procedimiento de incidente, §43.4).
* Se transmite solo por HTTPS y aparece únicamente en la propiedad del Deal y en la cotización publicada.

## 20.4 Flujo de resolución

```text
Cliente hace clic en el botón de la cotización
        │
        ▼
GET /pago-en-paypal/?q=COT-100025&t={token}
        │
        ▼
Resolutor (n8n webhook o Edge Function)
        │
        ├─ payments.resolve_payment_link(q, t)
        │      0 filas → 404 genérico "Enlace no válido"
        │
        ├─ ¿is_paid = true?           → "Esta cotización ya fue pagada"
        ├─ ¿sync_status = ERROR?      → "Pago temporalmente no disponible"
        ├─ ¿REPUBLISH_IN_PROGRESS?    → "Actualizando cotización, reintente en 1 minuto"
        │
        ▼
Validación Just-In-Time (§20.5)
        │
        ├─ inconsistente → reconciliar → esperar → reintentar una vez
        │
        ▼
302 → approve_url de la orden vigente
```

## 20.5 Validación Just-In-Time

Siete verificaciones, en este orden, antes de redirigir a PayPal:

| # | Verificación | Falla ⇒ |
|---|---|---|
| 1 | La cotización existe en Supabase con ese token | `404` genérico |
| 2 | `hs_status` en HubSpot sigue siendo `APPROVAL_NOT_NEEDED` | `QUOTE_NOT_PUBLISHED` |
| 3 | `sync_status ∈ {SYNCED, PAYPAL_SYNC_REQUIRED}` y no `ERROR` | Mensaje de espera |
| 4 | El fingerprint recalculado coincide con el almacenado | Reconciliar antes de continuar |
| 5 | `paypal_total` coincide con el total de la versión vigente | `TOTAL_MISMATCH` |
| 6 | `GET` de la orden en PayPal devuelve `CREATED` o `APPROVED` | Crear orden nueva y continuar |
| 7 | La versión vigente tiene `is_current = true` y `status = 'ACTIVE'` | `PAYPAL_ORDER_SUPERSEDED` |

Si HubSpot cambió y el webhook aún no se procesó, la verificación 4 lo detecta y **reconcilia en línea antes de permitir el pago**. Esta es la garantía de que el cliente nunca paga un monto obsoleto, incluso con webhooks retrasados.

Presupuesto de latencia: la resolución completa debe responder en menos de 3 s. Si la reconciliación en línea no termina en ese plazo, se muestra "Estamos actualizando su cotización, intente en un momento" en lugar de dejar la petición colgada.

## 20.6 Dónde vive el resolutor

| Opción | Cuándo elegirla |
|---|---|
| **Webhook de n8n** (recomendado) | El resolutor comparte lógica con el resto de los workflows y la reconciliación en línea es una llamada a un sub-workflow existente |
| Supabase Edge Function | Si la latencia de n8n resulta insuficiente o se necesita independencia operativa del orquestador |
| Página del sitio con lógica servidor-side | Solo si el CMS de `grupo-inducom.com` lo permite; hay que replicar validaciones ⇒ se desaconseja |

La URL pública `pago-en-paypal` debe hacer proxy o redirección 302 al resolutor. **El navegador nunca debe hablar directamente con la API de PayPal ni con Supabase con credenciales privilegiadas.**

---

# 21. CAPTURE

## 21.1 Regla fundamental

La captura la ejecuta **el servidor de Inducom**, nunca el navegador. Ningún parámetro que venga del cliente (order id, monto, número de cotización) se acepta sin ser revalidado contra Supabase.

## 21.2 Checklist obligatorio pre-capture

```text
[ ] La cotización existe en Supabase
[ ] hs_status en HubSpot = APPROVAL_NOT_NEEDED          (consulta en vivo)
[ ] La cotización no está vencida (hs_expiration_date)
[ ] La orden a capturar es la current (is_current = true)
[ ] payment_version del intento == payment_version almacenado
[ ] payment_fingerprint recalculado == almacenado
[ ] currency coincide
[ ] amount de la orden en PayPal == paypal_total en Supabase (tolerancia 0.00)
[ ] is_paid = false
[ ] La versión no está SUPERSEDED / VOIDED / EXPIRED
[ ] El estado real de la orden en PayPal es APPROVED
```

Si falla **cualquiera** de los once puntos: `NO CAPTURE`. Se registra el motivo y se muestra al cliente un mensaje neutro ("No pudimos procesar el pago; su asesor se pondrá en contacto"). El detalle técnico va al log, no a la pantalla.

## 21.3 Implementación

```javascript
async function validateAndCapture({ quoteNumber, token, orderId, correlationId }) {
  // 1. Resolver por token, nunca por parámetros del navegador.
  const row = await supabase.rpc('resolve_payment_link', {
    p_quote_number: quoteNumber, p_token: token
  });
  if (!row) throw new PaymentError('QUOTE_NOT_FOUND');
  if (row.is_paid) throw new PaymentError('QUOTE_ALREADY_PAID');

  // 2. El orderId del navegador debe coincidir con el vigente.
  if (orderId !== row.current_paypal_order_id) {
    throw new PaymentError('PAYPAL_ORDER_SUPERSEDED', { received: orderId });
  }

  // 3. Estado en vivo de la cotización.
  const quote = await hubspot.getQuote(row.hubspot_quote_id,
    ['hs_status', 'hs_expiration_date']);
  if (quote.properties.hs_status !== 'APPROVAL_NOT_NEEDED')
    throw new PaymentError('QUOTE_NOT_PUBLISHED');
  if (isExpired(quote.properties.hs_expiration_date))
    throw new PaymentError('QUOTE_EXPIRED');

  // 4. Fingerprint en vivo.
  const snapshot = await buildSnapshot(row.hubspot_quote_id);
  if (paymentFingerprint(snapshot) !== row.payment_fingerprint)
    throw new PaymentError('PAYPAL_AMOUNT_MISMATCH');   // cambió durante el checkout

  // 5. Versión vigente.
  const version = await supabase.getCurrentVersion(row.quote_payment_id);
  if (!version.is_current || version.status !== 'ACTIVE')
    throw new PaymentError('PAYPAL_ORDER_SUPERSEDED');

  // 6. Estado y monto reales en PayPal.
  const order = await paypal.getOrder(orderId);
  if (order.status !== 'APPROVED')
    throw new PaymentError('PAYPAL_ORDER_NOT_FOUND', { status: order.status });
  const amount = order.purchase_units[0].amount;
  if (amount.currency_code !== row.currency ||
      Number(amount.value) !== Number(row.paypal_total))
    throw new PaymentError('PAYPAL_AMOUNT_MISMATCH', { paypal: amount.value });

  // 7. Capturar con idempotencia.
  return paypal.capture(orderId, { 'PayPal-Request-Id': `${correlationId}:capture` });
}
```

## 21.4 Escenario crítico: la cotización cambia durante el checkout

**Caso QA 16.** El cliente está en PayPal aprobando 1 232,00 y el comercial edita la cotización a 1 350,00.

1. El webhook de HubSpot llega y marca `PAYPAL_SYNC_REQUIRED`; la versión anterior pasa a `SUPERSEDED`.
2. El cliente aprueba y vuelve al `return_url`.
3. La validación pre-capture falla en el punto 5 (`PAYPAL_ORDER_SUPERSEDED`).
4. **No se captura.** No se cobra nada.
5. El cliente ve: "Su cotización fue actualizada. Vuelva a abrir el enlace de pago para ver el monto vigente."
6. Al reabrir el Smart Link, la resolución lo lleva a la orden nueva con el monto correcto.

Nótese que con el link directo de PayPal (Alternativa A) el paso 6 sería imposible: el cliente tendría en su navegador una URL muerta.

## 21.5 Qué hacer si PayPal responde `422 PAYER_ACTION_REQUIRED`

Significa que el monto a capturar supera lo aprobado por el comprador. No se reintenta la captura: se toma la URL `payer-action` de la respuesta y se redirige al cliente para que reapruebe. En el diseño de Inducom esto no debería ocurrir nunca, porque no se hace PATCH de órdenes `APPROVED`; si ocurre, es señal de un bug y se registra como `PAYPAL_CAPTURE_FAILED` con severidad alta.

---

# 22. PAYPAL WEBHOOKS

## 22.1 Endpoint

```text
POST https://{n8n-host}/webhook/paypal/events
```

Debe responder `200` en menos de 5 segundos. El procesamiento pesado se hace después (§22.4).

## 22.2 Verificación de firma — obligatoria

```http
POST /v1/notifications/verify-webhook-signature
```

```json
{
  "auth_algo":        "{{ $json.headers['paypal-auth-algo'] }}",
  "cert_url":         "{{ $json.headers['paypal-cert-url'] }}",
  "transmission_id":  "{{ $json.headers['paypal-transmission-id'] }}",
  "transmission_sig": "{{ $json.headers['paypal-transmission-sig'] }}",
  "transmission_time":"{{ $json.headers['paypal-transmission-time'] }}",
  "webhook_id":       "{{ $env.PAYPAL_WEBHOOK_ID }}",
  "webhook_event":    "{{ $json.body }}"
}
```

Si `verification_status !== 'SUCCESS'`: se persiste el evento con `signature_verified = false`, se registra `PAYPAL_WEBHOOK_INVALID` y **no se procesa**. Un webhook sin firma válida no modifica ningún estado, jamás.

Validación adicional: `cert_url` debe pertenecer a un dominio de PayPal. Rechazar cualquier otro origen.

## 22.3 Eventos suscritos

| Evento | Acción |
|---|---|
| `CHECKOUT.ORDER.APPROVED` | Marca `approved_at` en la versión; no captura por sí solo |
| `PAYMENT.CAPTURE.COMPLETED` | **Pago confirmado** → dispara `PAYPAL_PAYMENT_COMPLETED` |
| `PAYMENT.CAPTURE.DENIED` | `sync_status = ERROR`, `PAYPAL_CAPTURE_FAILED`, notificar |
| `PAYMENT.CAPTURE.PENDING` | Registrar; el pago no se da por completado |
| `PAYMENT.CAPTURE.REFUNDED` | Persistir. Procesamiento completo en Fase 2 |
| `CHECKOUT.ORDER.COMPLETED` | Confirmación redundante; útil para conciliación |

## 22.4 Patrón recibir-luego-procesar

```text
1. Recibir POST
2. INSERT en paypal_payment_events (paypal_event_id UNIQUE)
   └─ ON CONFLICT DO NOTHING → duplicado → responder 200 y terminar
3. Responder 200 a PayPal
4. Procesar de forma asíncrona (sub-workflow)
5. Marcar processed = true, processed_at = now()
```

Ventajas: PayPal nunca ve un timeout, los reintentos de PayPal son inofensivos y ningún evento se pierde aunque el procesamiento falle — queda en `processed = false` y lo recoge el reintento programado.

## 22.5 Reintento de eventos no procesados

Job cada 5 minutos:

```sql
select * from payments.paypal_payment_events
 where processed = false
   and signature_verified = true
   and processing_attempts < 5
   and received_at < now() - interval '2 minutes'
 order by received_at
 limit 50;
```

Tras 5 intentos fallidos: alerta manual. No se descarta el evento nunca.

## 22.6 Resolución del evento a una cotización

```text
1. paypal_order_id del evento → paypal_order_versions.paypal_order_id
2. → quote_payment_id
3. Si no resuelve: buscar por custom_id ("COT-100025:v3")
4. Si sigue sin resolver: persistir con quote_payment_id = null,
   error PAYPAL_ORDER_NOT_FOUND, alerta. NUNCA descartar el evento.
```

Un pago sin cotización identificable es un problema de conciliación, no un evento desechable.

---

# 23. PAYMENT COMPLETED

## 23.1 Responsabilidades del workflow `PAYPAL_PAYMENT_COMPLETED`

1. Validar el evento (firma ya verificada, tipo correcto).
2. Verificar idempotencia (`paypal_event_id`, `paypal_capture_id`).
3. Identificar la PayPal Order.
4. Identificar la cotización.
5. Identificar el Deal.
6. Guardar la transacción.
7. Marcar la cotización como pagada.
8. Actualizar HubSpot.
9. Crear o actualizar el perfil de cliente.
10. Disparar procesos desacoplados futuros.

Los pasos 6, 7 y 9 ocurren **dentro de una única transacción** vía `payments.register_payment()` (§10.8): o pasan los tres, o no pasa ninguno.

## 23.2 Secuencia

```javascript
async function onPaymentCaptureCompleted(event) {
  const capture   = event.resource;
  const captureId = capture.id;
  const orderId   = capture.supplementary_data?.related_ids?.order_id;
  const amount    = Number(capture.amount.value);
  const currency  = capture.amount.currency_code;
  const paidAt    = capture.create_time;

  const version = await supabase.findVersionByOrderId(orderId);
  if (!version) return markEventError(event.id, 'PAYPAL_ORDER_NOT_FOUND');

  const row = await supabase.getQuotePayment(version.quote_payment_id);

  // El monto capturado debe ser el esperado. Una diferencia es un incidente.
  if (Math.abs(amount - Number(row.paypal_total)) > 0.01) {
    await alert('Monto capturado distinto del esperado', {
      quote: row.quote_number, esperado: row.paypal_total, recibido: amount
    });
    // Se registra igual: el dinero entró y debe quedar trazado.
  }

  const customer = await buildCustomerPayload(row, capture);

  const paymentId = await supabase.rpc('register_payment', {
    p_quote_payment_id: row.id, p_order_id: orderId, p_capture_id: captureId,
    p_paid_amount: amount, p_currency: currency, p_paid_at: paidAt,
    p_customer: customer, p_raw_capture: capture
  });

  if (paymentId === null) return markEventProcessed(event.id); // ya registrado

  await enqueue('HUBSPOT_PAYMENT_STATUS_SYNC', { quote_payment_id: row.id });
  await enqueue('CUSTOMER_PAYMENT_PROFILE_SYNC', { quote_payment_id: row.id });
  await markEventProcessed(event.id);
}
```

## 23.3 Actualización de HubSpot

`HUBSPOT_PAYMENT_STATUS_SYNC` escribe en el Deal:

```json
{
  "properties": {
    "paypal_payment_status": "PAGADO",
    "paypal_order_id": "5O190127TN364715T",
    "paypal_capture_id": "3C679366HH908993F",
    "paypal_amount": "1232.00",
    "paypal_fee_amount": "0.00",
    "paypal_paid_at": "2026-08-20",
    "paypal_payment_version": "3",
    "paypal_last_sync_at": "2026-08-20"
  }
}
```

Opcionalmente, mover la etapa del Deal a "Cerrado ganado". **Esta automatización requiere aprobación comercial explícita antes de activarse** (§46-P5): un pago puede ser un anticipo y no significar necesariamente el cierre del negocio.

Si HubSpot falla, el pago **ya está registrado en Supabase**. La sincronización con el CRM se reintenta; nunca se revierte el registro del pago por un fallo del CRM.

## 23.4 El pago como evento reutilizable

`PAYPAL_PAYMENT_COMPLETED` no conoce a sus consumidores. Publica y sigue. Los consumidores del MVP son la actualización del CRM y el perfil de cliente. Los consumidores futuros —invitación al portal, cashback del 1 %, garantía extendida, facturación— se enganchan sin tocar este workflow.

---

# 24. BASE GENERAL DE CLIENTES

## 24.1 Propósito

`customer_payment_profiles` es la primera capa de la base general de clientes de Inducom, y el insumo directo del Portal de Clientes.

## 24.2 Estrategia de deduplicación

En orden estricto de confianza:

| Prioridad | Criterio | Confianza |
|---|---|---|
| 1 | `hubspot_contact_id` | Alta — identificador del CRM |
| 2 | `email_normalized` | Alta — `lower(btrim(email))` |
| 3 | `tax_id` (RUC/cédula) | Media-alta — solo para vincular a la empresa, no para fusionar personas |
| 4 | Nombre + teléfono | **No se usa para deduplicar automáticamente** |

Regla explícita: **nunca deduplicar por nombre.** "Juan Pérez" no identifica a nadie. Si dos perfiles parecen la misma persona pero difieren en email y contact id, se marcan para revisión manual; no se fusionan solos.

## 24.3 Datos que se guardan y de dónde salen

| Campo | Fuente preferida | Alternativa |
|---|---|---|
| `email` | Contact de HubSpot | `payer.email_address` de PayPal |
| `first_name` / `last_name` | Contact de HubSpot | `payer.name` de PayPal |
| `company_name` | Company de HubSpot | — |
| `tax_id` | Company de HubSpot (RUC) | — |
| `phone` | Contact de HubSpot | — |
| `country` | Company / Contact | `EC` por defecto |

Se prefiere HubSpot porque el pagador de PayPal puede ser distinto del contacto comercial (paga el gerente con su cuenta personal). Si difieren, se guarda el dato de HubSpot y el email del pagador queda en `raw_capture` para conciliación.

## 24.4 Agregados

`payments_count` y `total_paid` se mantienen dentro de `register_payment()`, en la misma transacción que inserta el pago. Nunca se recalculan desde n8n: eso introduciría condiciones de carrera con dos pagos simultáneos.

Consulta de verificación (debe devolver cero filas):

```sql
select p.id, p.payments_count, count(cp.id) as real_count
  from payments.customer_payment_profiles p
  left join payments.customer_payments cp on cp.customer_id = p.id
 group by p.id, p.payments_count
having p.payments_count <> count(cp.id);
```

---

# 25. FUTURO PORTAL DE CLIENTES

## 25.1 Alcance en este proyecto

El Portal **no se desarrolla ahora**. Solo se deja preparado el modelo de datos. No se construye UI, ni autenticación, ni envío de invitaciones.

## 25.2 Estados de elegibilidad

```text
NOT_ELIGIBLE → ELIGIBLE → PENDING_INVITATION → INVITED → REGISTERED → ACTIVE
                                                                         ↓
                                                                     DISABLED
```

| Estado | Significado |
|---|---|
| `NOT_ELIGIBLE` | Existe el perfil pero aún no hay pago confirmado |
| `ELIGIBLE` | Pagó al menos una vez; podría ser invitado |
| `PENDING_INVITATION` | Aprobado para invitar, invitación no enviada |
| `INVITED` | Invitación enviada, sin registro |
| `REGISTERED` | Creó su cuenta |
| `ACTIVE` | Usa el portal |
| `DISABLED` | Acceso revocado |

## 25.3 Flujo conceptual

```text
PAYMENT_COMPLETED
       ↓
Customer Profile creado/actualizado
       ↓
Evaluar elegibilidad para el portal
       ↓
   ¿existe usuario?
    ┌──┴──┐
   Sí     No
    │      │
Actualizar  → ELIGIBLE
             │
             ▼
      Invitación futura (requiere aprobación manual)
```

**La invitación automática no se activa en este proyecto.** El sistema deja el perfil en `ELIGIBLE` y ahí termina. Encender el envío automático es una decisión de negocio posterior.

## 25.4 Capacidades futuras que este modelo ya soporta

Historial de compras y cotizaciones · facturas · pagos · productos adquiridos · números de serie · garantías y garantías extendidas · documentación · solicitudes · soporte · beneficios (cashback) · nuevas compras.

De estas, `customer_payments` ya cubre pagos e historial de compras. Series, garantías y documentos exigirán tablas adicionales en Fase 3; no se crean ahora para no arrastrar estructuras sin uso.

---

# 26. WORKFLOWS n8n

## 26.1 Principio

No existe un workflow gigante. Cada uno tiene una responsabilidad, un disparador y un contrato de entrada.

## 26.2 Catálogo

| # | Workflow | Disparador | Entrada | Salida |
|---|---|---|---|---|
| W1 | `HUBSPOT_QUOTE_PAYPAL_SYNC` | Webhook de HubSpot | `{ quoteId, portalId }` | Decisión de `decideAction` |
| W2 | `PAYPAL_ORDER_RECONCILIATION` | Sub-workflow desde W1 | `{ quote_payment_id, snapshot, fingerprint }` | Orden vigente + versión |
| W3 | `PAYPAL_LINK_UPDATE_AND_REPUBLISH` | Sub-workflow desde W1/W2 | `{ quote_payment_id, nuevo_link }` | `REPUBLISH_IN_PROGRESS` |
| W4 | `PAYPAL_SMART_LINK_RESOLVER` | Webhook público `GET` | `{ q, t }` | `302` a PayPal o página de estado |
| W5 | `PAYPAL_CAPTURE_VALIDATION` | Webhook desde el retorno de PayPal | `{ q, t, orderId }` | Captura o rechazo |
| W6 | `PAYPAL_WEBHOOK_HANDLER` | Webhook de PayPal | Evento crudo | `200` + persistencia |
| W7 | `PAYPAL_PAYMENT_COMPLETED` | Cola desde W6 | `{ event_id }` | Pago registrado |
| W8 | `CUSTOMER_PAYMENT_PROFILE_SYNC` | Cola desde W7 | `{ quote_payment_id }` | Perfil creado/actualizado |
| W9 | `HUBSPOT_PAYMENT_STATUS_SYNC` | Cola desde W7 | `{ quote_payment_id }` | Deal actualizado |
| W10 | `PAYPAL_MAINTENANCE_JOB` | Cron cada 10 min | — | Timeouts, reintentos, KPIs |
| Futuro | `CUSTOMER_PORTAL_INVITATION` | Manual (Fase 3) | — | — |

## 26.3 Estructura interna de W1

```text
[Webhook HubSpot]
   → [Validar token compartido]
   → [Extraer quoteId]
   → [HubSpot: GET Quote + associations]        ← R8: no confiar en el payload
   → [IF hs_status != APPROVAL_NOT_NEEDED] ──▶ [Registrar estado] → [END]
   → [Supabase: claim_quote_for_processing]
   → [IF !claimed] ─────────────────────────▶ [Log CONCURRENT_SKIP] → [END]
   → [HubSpot: GET Deal / Company / Contact / Line Items]
   → [Code: calculateInducomQuoteFinancials]
   → [Code: calculatePayPalFee]
   → [IF TOTAL_MISMATCH] ───────────────────▶ [Marcar ERROR] → [Alerta] → [END]
   → [Code: normalizar snapshot]
   → [Code: fingerprints]
   → [Supabase: SELECT paypal_quote_payments]
   → [Code: decideAction]
   → [Switch]
        ├─ NO_ACTION_REQUIRED   → [UPDATE last_sync_at] → [END]
        ├─ UPDATE_METADATA_ONLY → [UPDATE metadata]     → [END]
        ├─ CONFIRM_REPUBLISH    → [UPDATE SYNCED]       → [END]
        ├─ CREATE_NEW           → [W2] → [W3]
        ├─ RECONCILE_PAYPAL     → [W2] → [IF link cambió] → [W3]
        ├─ REPAIR_LINK          → [W3]
        └─ ERROR_LOOP_DETECTED  → [Marcar ERROR] → [Alerta] → [END]
   → [Supabase: liberar lock]
```

## 26.4 Convenciones para todos los workflows

| Convención | Regla |
|---|---|
| Nombres | `MAYUSCULAS_CON_GUION_BAJO`, prefijo por dominio |
| `correlation_id` | Se genera en el nodo de entrada y se propaga a todos los sub-workflows |
| Credenciales | Siempre desde el gestor de credenciales de n8n; nunca literales en nodos |
| Error Workflow | Todos apuntan a un `PAYPAL_ERROR_HANDLER` común que registra en `paypal_sync_log` y notifica |
| Timeout | 120 s por ejecución de W1; el lock usa el mismo TTL |
| Concurrencia | W1, W2 y W3: máximo 1 ejecución por cotización (garantizado por el lock) |
| Nodos Code | JavaScript, sin dependencias externas más allá de `crypto` |

---

# 27. IDEMPOTENCIA

Cuatro niveles, cada uno con su mecanismo:

## 27.1 HubSpot

Un webhook duplicado no genera órdenes duplicadas porque:

* la primera acción es `claim_quote_for_processing` (lock);
* la segunda ejecución evalúa `decideAction` sobre un estado ya actualizado y obtiene `NO_ACTION_REQUIRED`;
* la creación de la fila usa `INSERT ... ON CONFLICT (hubspot_quote_id) DO UPDATE`.

## 27.2 Supabase

```sql
UNIQUE (hubspot_quote_id)
UNIQUE (hubspot_deal_id)
UNIQUE (quote_number)
UNIQUE (paypal_event_id)
UNIQUE (paypal_capture_id)
UNIQUE (quote_payment_id, payment_version)
UNIQUE INDEX ... WHERE is_current
```

La idempotencia es **declarativa**: aunque el orquestador se equivoque, la base rechaza el duplicado.

## 27.3 PayPal API

```text
PayPal-Request-Id: quote:COT-100025:payment-v3
```

Determinista y ligado a la versión: reintentar la creación de la orden de la versión 3 devuelve la misma orden, no una segunda. PayPal conserva las claves ~6 horas, suficiente para cualquier reintento razonable.

Para la captura: `quote:COT-100025:payment-v3:capture`.

## 27.4 PayPal Webhooks

```sql
insert into payments.paypal_payment_events (paypal_event_id, ...)
values (...)
on conflict (paypal_event_id) do nothing;
```

Si no se insertó ninguna fila, el evento ya se recibió: responder `200` y terminar. **Caso QA 15 resuelto por construcción.**

---

# 28. CONCURRENCIA

## 28.1 El escenario a prueba de balas

```text
t0  El comercial edita la cotización en HubSpot
t0  El cliente pulsa "Pagar" en la cotización
t0  Llega un webhook de PayPal de una aprobación anterior
```

## 28.2 Mecanismos

| Mecanismo | Dónde | Protege contra |
|---|---|---|
| `claim_quote_for_processing` (lock con TTL) | RPC Supabase | Dos ejecuciones de W1 sobre la misma quote |
| `SELECT ... FOR UPDATE` | `register_payment` | Doble registro del mismo pago |
| `UNIQUE (paypal_capture_id)` | Tabla | Doble inserción de pago |
| Índice único parcial `is_current` | Tabla | Dos versiones vigentes simultáneas |
| Comparación de `payment_version` en pre-capture | W5 | Captura de una versión vieja |
| `ON CONFLICT DO NOTHING` en eventos | W6 | Webhooks duplicados |

## 28.3 Resolución de conflictos por caso

| Conflicto | Resolución |
|---|---|
| Edición vs pago en curso | Gana la edición. La captura se rechaza con `PAYPAL_ORDER_SUPERSEDED`; el cliente no pierde dinero |
| Dos ejecuciones de W1 | La segunda no obtiene el lock, se registra `CONCURRENT_SKIP` y termina. El evento no se pierde: si hubiera cambios, el siguiente webhook los procesará |
| Webhook de pago durante una republicación | El pago siempre gana: `register_payment` marca `is_paid = true`; la republicación pendiente se aborta al detectar `is_paid` |
| Dos capturas simultáneas de la misma orden | `PayPal-Request-Id` idéntico ⇒ PayPal devuelve la misma captura; `UNIQUE (paypal_capture_id)` impide el doble registro |

## 28.4 Regla de precedencia

```text
PAGO CONFIRMADO  >  EDICIÓN DE COTIZACIÓN  >  REPUBLICACIÓN  >  SINCRONIZACIÓN DE METADATA
```

Ante cualquier duda de orden, un pago confirmado tiene prioridad absoluta y nunca se revierte por una operación posterior de menor jerarquía.

---

# 29. SEGURIDAD

## 29.1 Prohibiciones absolutas

```text
✗ PayPal Client Secret en el frontend
✗ Token de HubSpot en el frontend
✗ Supabase service_role key en el frontend
✗ Confiar en un monto enviado desde el navegador
✗ Permitir la captura desde el frontend
✗ Confiar en un webhook de PayPal sin verificar la firma
✗ Aceptar un Order ID arbitrario del navegador sin revalidarlo
✗ Tokens predecibles o derivados de datos del negocio
```

## 29.2 Claves de Supabase

| Clave | Dónde puede vivir | Qué puede hacer |
|---|---|---|
| `anon` | Frontend público | Nada en el esquema `payments` (sin políticas RLS que lo permitan) |
| `authenticated` | Sesión de usuario (Fase 3) | Solo sus propios pagos, vía RLS |
| `service_role` | **Solo** en n8n, en credenciales cifradas | Todo. Nunca sale del backend |

## 29.3 Superficie de exposición

| Endpoint | Público | Protección |
|---|---|---|
| `GET /pago-en-paypal/?q&t` | Sí | Token de 192 bits; respuesta genérica ante fallo; rate limit |
| `POST /webhook/paypal/events` | Sí (PayPal) | Verificación de firma obligatoria |
| `POST /webhook/hubspot/quote-event` | Sí (HubSpot) | Secreto compartido o firma `X-HubSpot-Signature-v3` |
| Retorno de captura | Sí | Revalidación completa (§21) |
| API de Supabase | No | RLS + esquema fuera de `public` |

## 29.4 Rate limiting

| Endpoint | Límite sugerido |
|---|---|
| Resolutor del Smart Link | 20 req/min por IP; 60 req/hora por `quote_number` |
| Endpoint de captura | 5 req/min por `quote_number` |
| Webhook de PayPal | Sin límite (es PayPal), pero con verificación de firma |

Un pico de intentos fallidos sobre el resolutor con tokens inválidos es señal de enumeración: alerta.

## 29.5 Datos sensibles

* No se almacenan números de tarjeta ni credenciales del pagador. PayPal no los entrega y no se piden.
* `raw_capture` se guarda íntegro por trazabilidad; contiene email y nombre del pagador. Está protegido por RLS y no es accesible con `anon`.
* Los logs no imprimen `link_token` completo: solo los primeros 6 caracteres.

## 29.6 Gestión de secretos

| Secreto | Ubicación | Rotación |
|---|---|---|
| PayPal Client ID/Secret | Credenciales de n8n | Anual o ante incidente |
| PayPal Webhook ID | Variable de entorno de n8n | Al recrear el webhook |
| HubSpot Private App Token | Credenciales de n8n | Semestral |
| Supabase `service_role` | Credenciales de n8n | Ante incidente |
| Secreto del webhook de HubSpot | Variable de entorno | Semestral |

---

# 30. ROW LEVEL SECURITY

## 30.1 Postura

**Deny by default.** RLS activo en todas las tablas y ninguna política permisiva para `anon`.

```sql
alter table payments.paypal_quote_payments      enable row level security;
alter table payments.paypal_order_versions      enable row level security;
alter table payments.paypal_payment_events      enable row level security;
alter table payments.customer_payment_profiles  enable row level security;
alter table payments.customer_payments          enable row level security;
alter table payments.paypal_sync_log            enable row level security;

alter table payments.paypal_quote_payments      force row level security;
alter table payments.customer_payments          force row level security;
```

Sin políticas creadas, ningún rol excepto `service_role` (que las omite) puede leer nada. Ese es el estado deseado para el MVP.

## 30.2 Revocación explícita del esquema

```sql
revoke all on schema payments from anon, authenticated;
revoke all on all tables in schema payments from anon, authenticated;
alter default privileges in schema payments
  revoke all on tables from anon, authenticated;
```

## 30.3 Acceso del resolutor sin exponer tablas

El resolutor no consulta tablas: llama a la función `resolve_payment_link`, declarada `security definer`, que devuelve solo los campos necesarios y únicamente si el token coincide.

```sql
grant execute on function payments.resolve_payment_link(text, text) to service_role;
```

En el MVP el resolutor corre en n8n con `service_role`, así que ni siquiera se expone a `anon`.

## 30.4 Políticas preparadas para Fase 3

Cuando exista Supabase Auth y usuarios del portal:

```sql
create policy portal_own_payments on payments.customer_payments
for select to authenticated
using (
  customer_id in (
    select id from payments.customer_payment_profiles
     where portal_user_id = auth.uid()
  )
);

create policy portal_own_profile on payments.customer_payment_profiles
for select to authenticated
using (portal_user_id = auth.uid());
```

`paypal_quote_payments`, `paypal_order_versions`, `paypal_payment_events` y `paypal_sync_log` **nunca** se exponen al usuario final, ni en Fase 3.

---

# 31. LOGGING

## 31.1 `correlation_id`

```text
quote:{quote_number}:payment-v{version}
```

Ejemplos: `quote:COT-100025:payment-v3`, `quote:COT-100025:payment-v3:capture`, `quote:COT-100025:payment-v3:webhook`.

Se genera en el nodo de entrada de cada workflow y viaja hasta el último sub-workflow. Con un solo `correlation_id` se reconstruye la historia completa de una versión de pago.

## 31.2 Qué se registra en cada decisión

| Campo | Ejemplo |
|---|---|
| `workflow` | `HUBSPOT_QUOTE_PAYPAL_SYNC` |
| `quote_number` | `COT-100025` |
| `hubspot_deal_id` | `987654321` |
| `hs_status` | `APPROVAL_NOT_NEEDED` |
| `payment_fingerprint` | `a3f5...` (primeros 12 caracteres) |
| `payment_version` | `3` |
| `paypal_order_id` | `5O190127TN364715T` |
| `paypal_capture_id` | `3C679366HH908993F` |
| `amount` | `1232.00` |
| `previous_link` / `new_link` | URLs con el token enmascarado |
| `republish_state` | `REPUBLISH_IN_PROGRESS` |
| `action` | `RECONCILE_PAYPAL` |
| `error_code` | `null` |
| `created_at` | `2026-08-20T14:03:22Z` |

## 31.3 Niveles

| Nivel | Uso | Retención |
|---|---|---|
| `INFO` | Decisiones normales, no-acción | 90 días |
| `WARN` | Reintentos, reconciliaciones, mismatches tolerados | 180 días |
| `ERROR` | Códigos de §32, requiere atención | 1 año |
| `AUDIT` | Todo lo relacionado con dinero (órdenes, capturas, pagos) | **Permanente** |

## 31.4 Enmascaramiento

```javascript
const maskToken = url => url ? url.replace(/([?&]t=)([^&]+)/, (_, p, t) => p + t.slice(0, 6) + '…') : null;
```

---

# 32. CATÁLOGO DE ERRORES

| Código | Severidad | Reintentable | Significado | Acción |
|---|---|---|---|---|
| `QUOTE_NOT_FOUND` | Alta | No | La cotización no existe en HubSpot o Supabase | Alerta |
| `QUOTE_NOT_PUBLISHED` | Baja | No | `hs_status` distinto de `APPROVAL_NOT_NEEDED` | Terminar en silencio |
| `QUOTE_NOT_ACTIVE` | Media | No | Cotización archivada o eliminada | Marcar `ERROR` |
| `QUOTE_EXPIRED` | Media | No | Pasó `hs_expiration_date` | Bloquear pago, avisar al comercial |
| `TOTAL_MISMATCH` | **Crítica** | No | El total calculado difiere del de HubSpot | Detener, alertar, revisar el motor económico |
| `PAYPAL_ORDER_NOT_FOUND` | Media | Sí (1 vez) | La orden no existe en PayPal | Crear una nueva |
| `PAYPAL_ORDER_SUPERSEDED` | Media | No | Se intentó operar sobre una versión vieja | Rechazar, redirigir a la vigente |
| `PAYPAL_AMOUNT_MISMATCH` | **Crítica** | No | El monto de PayPal difiere del esperado | `NO CAPTURE`, alerta inmediata |
| `PAYPAL_CAPTURE_FAILED` | Alta | Según causa | La captura falló en PayPal | Analizar respuesta; no reintentar a ciegas |
| `QUOTE_ALREADY_PAID` | Baja | No | Ya existe un pago confirmado | Terminar; mostrar mensaje al cliente |
| `PAYPAL_WEBHOOK_INVALID` | Alta | No | Firma inválida | Persistir sin procesar, alerta de seguridad |
| `PAYPAL_WEBHOOK_DUPLICATE` | Info | No | Evento ya recibido | `200` y terminar |
| `REPUBLISH_LOOP_DETECTED` | **Crítica** | No | Se alcanzaron 3 intentos de republicación | Detener, alerta, revisión manual |
| `REPUBLISH_FAILED` | Alta | Sí (1 vez) | La cotización no volvió a publicarse | Reintentar; si falla, alerta urgente (quedó despublicada) |
| `DEAL_PAYMENT_LINK_MISMATCH` | Media | Sí | El link del Deal no coincide con el esperado | Reparar link |
| `DEAL_ALREADY_HAS_QUOTE` | Alta | No | Violación de R5 detectada por la base | Alerta; revisión comercial |
| `SUPABASE_ERROR` | Alta | Sí | Fallo de base de datos | Backoff exponencial |
| `HUBSPOT_API_ERROR` | Media | Sí | 429 o 5xx de HubSpot | Backoff con respeto a `Retry-After` |
| `PAYPAL_API_ERROR` | Media | Sí | 429 o 5xx de PayPal | Backoff exponencial |
| `CUSTOMER_SYNC_FAILED` | Media | Sí | No se pudo crear el perfil | Reintentar; el pago ya está registrado |
| `CONCURRENT_SKIP` | Info | No | Otra ejecución tiene el lock | Terminar en silencio |

---

# 33. RETRIES

## 33.1 Política

| Condición | Reintentos | Estrategia |
|---|---|---|
| HTTP `429` | 5 | Respetar `Retry-After`; si no viene, backoff exponencial desde 2 s |
| HTTP `5xx` | 3 | Backoff exponencial 2 s → 8 s → 32 s + jitter |
| Timeout de red | 3 | Igual que 5xx |
| Fallo de conexión | 3 | Igual que 5xx |

## 33.2 Nunca se reintenta automáticamente

```text
TOTAL_MISMATCH
QUOTE_ALREADY_PAID
QUOTE_NOT_PUBLISHED
PAYPAL_ORDER_SUPERSEDED
PAYPAL_AMOUNT_MISMATCH
REPUBLISH_LOOP_DETECTED
PAYPAL_WEBHOOK_INVALID
```

Todos ellos son errores **de estado**, no de transporte. Reintentarlos repite el mismo resultado y, en el caso de los relacionados con montos, arriesga un cobro incorrecto.

## 33.3 Jitter

```javascript
const delay = Math.min(base * 2 ** attempt, 60_000) * (0.75 + Math.random() * 0.5);
```

Sin jitter, N ejecuciones que fallan a la vez reintentan a la vez y vuelven a saturar la API.

## 33.4 Límites de tasa conocidos

| API | Consideración |
|---|---|
| HubSpot | ~100–190 req/10 s según plan. El batch read de line items reduce llamadas notablemente |
| PayPal | Sin límite público estricto, pero se cachea el token OAuth |
| Supabase | Depende del plan; el pooler puede saturarse con muchas ejecuciones simultáneas de n8n |

---

# 34. MONITOREO

## 34.1 KPIs técnicos

| KPI | Fuente | Alerta si |
|---|---|---|
| Cotizaciones procesadas | `paypal_sync_log` | — |
| Cotizaciones ignoradas por `hs_status` | log `QUOTE_NOT_PUBLISHED` | — |
| Órdenes creadas | `paypal_order_versions` | > 3 por cotización en un día |
| Órdenes modificadas (PATCH) | log | — |
| Órdenes reemplazadas (`SUPERSEDED`) | tabla | — |
| Republicaciones ejecutadas | log | > 2 por cotización |
| **Loops prevenidos** | `REPUBLISH_LOOP_DETECTED` | **≥ 1** |
| Pagos aprobados | eventos `CHECKOUT.ORDER.APPROVED` | — |
| Pagos completados | `customer_payments` | — |
| Capturas rechazadas | log | > 5 % del total diario |
| Webhooks duplicados | conflictos de `paypal_event_id` | — |
| Errores por código | `paypal_sync_log` | Cualquier crítico |
| Clientes creados | `customer_payment_profiles` | — |
| Perfiles actualizados | log | — |

## 34.2 Alertas inmediatas (canal de Slack o correo del responsable)

```text
TOTAL_MISMATCH
PAYPAL_AMOUNT_MISMATCH
REPUBLISH_LOOP_DETECTED
REPUBLISH_FAILED
PAYPAL_WEBHOOK_INVALID
Cotización despublicada más de 5 minutos
Evento sin procesar con más de 30 minutos de antigüedad
Monto capturado distinto del esperado
```

## 34.3 Consultas de salud

```sql
-- Cotizaciones atascadas
select quote_number, sync_status, updated_at
  from payments.paypal_quote_payments
 where sync_status not in ('SYNCED','PAID')
   and updated_at < now() - interval '30 minutes';

-- Eventos sin procesar
select paypal_event_id, event_type, received_at, processing_attempts
  from payments.paypal_payment_events
 where processed = false and received_at < now() - interval '30 minutes';

-- Cotizaciones con más de 3 versiones (posible inestabilidad comercial)
select p.quote_number, count(v.id) as versiones
  from payments.paypal_quote_payments p
  join payments.paypal_order_versions v on v.quote_payment_id = p.id
 group by p.quote_number having count(v.id) > 3;

-- Pagados en Supabase pero no reflejados en HubSpot (requiere columna de control)
select quote_number, paid_at from payments.paypal_quote_payments
 where is_paid = true and paid_at < now() - interval '1 hour'
   and sync_status <> 'PAID';
```

## 34.4 Conciliación diaria

Un job compara, para el día anterior, los pagos en `customer_payments` contra el reporte de transacciones de PayPal. Toda diferencia se reporta. En el MVP el reporte se descarga manualmente; automatizarlo es trabajo de Fase 2.

---

# 35. PAYLOADS DE REFERENCIA

## 35.1 Evento entrante de HubSpot

```json
[{
  "eventId": 1234567890,
  "subscriptionId": 111111,
  "portalId": 12345678,
  "occurredAt": 1786104202000,
  "subscriptionType": "quote.propertyChange",
  "attemptNumber": 0,
  "objectId": 987654321,
  "propertyName": "hs_status",
  "propertyValue": "APPROVAL_NOT_NEEDED",
  "changeSource": "CRM"
}]
```

Del payload solo se usan `objectId` y `portalId`. Todo lo demás se re-consulta (R8).

## 35.2 Quote consultada (extracto)

```json
{
  "id": "987654321",
  "properties": {
    "hs_object_id": "987654321",
    "hs_title": "Cotización COT-100025",
    "hs_status": "APPROVAL_NOT_NEEDED",
    "hs_quote_amount": "1232.00",
    "hs_currency": "USD",
    "hs_quote_link": "https://app.grupo-inducom.com/quotes/xxxx",
    "hs_expiration_date": "2026-09-30",
    "hs_locked": "true"
  },
  "associations": {
    "deals":      { "results": [{ "id": "123456789" }] },
    "line items": { "results": [{ "id": "555" }, { "id": "556" }] }
  }
}
```

## 35.3 Creación de orden PayPal — request y response

Request: ver §14.2.

```json
{
  "id": "5O190127TN364715T",
  "status": "CREATED",
  "purchase_units": [{
    "reference_id": "default",
    "custom_id": "COT-100025:v3",
    "invoice_id": "COT-100025-V3",
    "amount": { "currency_code": "USD", "value": "1232.00" }
  }],
  "links": [
    { "href": "https://api-m.paypal.com/v2/checkout/orders/5O190127TN364715T",
      "rel": "self", "method": "GET" },
    { "href": "https://www.paypal.com/checkoutnow?token=5O190127TN364715T",
      "rel": "payer-action", "method": "GET" }
  ]
}
```

Se persiste el `href` de `rel = payer-action` (o `approve`, según la variante de integración) en `paypal_order_versions.paypal_approve_url`.

## 35.4 Webhook de captura completada (extracto)

```json
{
  "id": "WH-2WR32451HC0233532-67976317FL4543714",
  "event_version": "1.0",
  "create_time": "2026-08-20T14:03:22.000Z",
  "resource_type": "capture",
  "event_type": "PAYMENT.CAPTURE.COMPLETED",
  "summary": "Payment completed for $ 1232.00 USD",
  "resource": {
    "id": "3C679366HH908993F",
    "status": "COMPLETED",
    "amount": { "currency_code": "USD", "value": "1232.00" },
    "custom_id": "COT-100025:v3",
    "invoice_id": "COT-100025-V3",
    "create_time": "2026-08-20T14:03:22Z",
    "seller_receivable_breakdown": {
      "gross_amount":   { "currency_code": "USD", "value": "1232.00" },
      "paypal_fee":     { "currency_code": "USD", "value": "64.63" },
      "net_amount":     { "currency_code": "USD", "value": "1167.37" }
    },
    "supplementary_data": { "related_ids": { "order_id": "5O190127TN364715T" } }
  }
}
```

> Nota: `seller_receivable_breakdown.paypal_fee` es la comisión **real que PayPal descuenta**, distinta de `paypal_fee_amount` (el recargo de Inducom al cliente, hoy `0`). Conviene almacenarla dentro de `raw_capture` para conciliación financiera y como insumo empírico para definir la fórmula pendiente (§46-P4).

## 35.5 `PATCH` del Deal en HubSpot

```json
{
  "properties": {
    "HS_DEAL_PAYPAL_LINK_PROP": "https://www.grupo-inducom.com/pago-en-paypal/?q=COT-100025&t=Xk8s...",
    "paypal_payment_status": "LINK_GENERADO",
    "paypal_order_id": "5O190127TN364715T",
    "paypal_payment_version": "3",
    "paypal_last_sync_at": "2026-08-20"
  }
}
```

---

# 36. PSEUDOCÓDIGO INTEGRAL

## 36.1 W1 — `HUBSPOT_QUOTE_PAYPAL_SYNC`

```javascript
async function hubspotQuotePaypalSync(event) {
  const quoteId = event.objectId;
  let correlationId = `quote:${quoteId}:incoming`;

  // 1. Re-consultar SIEMPRE (R8)
  const quote = await hubspot.getQuote(quoteId, QUOTE_PROPS, ['deals', 'line_items']);
  if (!quote) return fail('QUOTE_NOT_FOUND', { quoteId });

  // 2. Puerta hs_status
  if (quote.properties.hs_status !== 'APPROVAL_NOT_NEEDED') {
    await supabase.recordStatusOnly(quoteId, quote.properties.hs_status);
    return log('QUOTE_NOT_PUBLISHED');
  }

  // 3. Lock
  const claim = await supabase.rpc('claim_quote_for_processing',
                                   { p_hubspot_quote_id: quoteId });
  if (!claim.claimed && claim.quote_payment_id) return log('CONCURRENT_SKIP');

  try {
    // 4. Contexto completo
    const dealId    = quote.associations.deals.results[0].id;
    const deal      = await hubspot.getDeal(dealId, DEAL_PROPS);
    const lineItems = await hubspot.batchReadLineItems(
                        quote.associations['line items'].results.map(r => r.id));
    const company   = await hubspot.getAssociatedCompany(dealId);
    const contact   = await hubspot.getAssociatedContact(dealId);

    // 5. Economía
    const fin = calculateInducomQuoteFinancials(lineItems, quote.properties);
    if (Math.abs(fin.total - Number(quote.properties.hs_quote_amount)) > 0.01) {
      return failAndAlert('TOTAL_MISMATCH', { computed: fin.total });
    }
    const fee = calculatePayPalFee({ quote_total: fin.total,
                                     currency: fin.currency, country: 'EC' });

    // 6. Snapshot + fingerprints
    const snapshot = buildNormalizedSnapshot({ quote, deal, lineItems,
                                               company, contact, fin, fee });
    const fp     = paymentFingerprint(snapshot);
    const metaFp = metadataFingerprint(snapshot);

    // 7. Estado actual
    const row = await supabase.findByQuoteId(quoteId);
    correlationId = `quote:${snapshot.quote.quote_number}:payment-v${(row?.payment_version ?? 0) + 1}`;

    // 8. Decisión
    const action = decideAction({ quote: quote.properties, deal: dealPaypalView(deal),
                                  row, currentFingerprint: fp,
                                  currentMetaFingerprint: metaFp });
    await logDecision(correlationId, action, { row, fp });

    switch (action) {
      case 'END_NOT_PUBLISHED':
      case 'END_ALREADY_PAID':
      case 'NO_ACTION_REQUIRED':
        return supabase.touchSync(row.id, { hs_status: quote.properties.hs_status });

      case 'UPDATE_METADATA_ONLY':
        return supabase.update(row.id, { metadata_fingerprint: metaFp,
                                         quote_snapshot: snapshot,
                                         last_sync_at: now() });

      case 'CONFIRM_REPUBLISH':
        return supabase.update(row.id, {
          sync_status: 'SYNCED', republish_in_progress: false,
          republish_required: false, republish_attempts: 0,
          last_synced_payment_link: deal.paypal_link,
          link_version: row.link_version + 1, last_sync_at: now()
        });

      case 'CREATE_NEW': {
        const created = await supabase.createQuotePayment({
          snapshot, fp, metaFp, quote, deal, fin, fee,
          link_token: generateLinkToken()
        });
        const order = await runWorkflow('PAYPAL_ORDER_RECONCILIATION',
                        { quote_payment_id: created.id, snapshot, fp, correlationId });
        const link  = buildSmartLink(snapshot.quote.quote_number, created.link_token);
        return runWorkflow('PAYPAL_LINK_UPDATE_AND_REPUBLISH',
                 { quote_payment_id: created.id, nuevo_link: link, correlationId });
      }

      case 'RECONCILE_PAYPAL': {
        await runWorkflow('PAYPAL_ORDER_RECONCILIATION',
                 { quote_payment_id: row.id, snapshot, fp, correlationId });
        const expected = buildSmartLink(row.quote_number, row.link_token);
        if (normalizeUrl(deal.paypal_link) !== normalizeUrl(expected)) {
          return runWorkflow('PAYPAL_LINK_UPDATE_AND_REPUBLISH',
                   { quote_payment_id: row.id, nuevo_link: expected, correlationId });
        }
        return supabase.update(row.id, { sync_status: 'SYNCED', last_sync_at: now() });
      }

      case 'REPAIR_LINK':
        return runWorkflow('PAYPAL_LINK_UPDATE_AND_REPUBLISH', {
          quote_payment_id: row.id,
          nuevo_link: buildSmartLink(row.quote_number, row.link_token), correlationId });

      case 'ERROR_LOOP_DETECTED':
        return failAndAlert('REPUBLISH_LOOP_DETECTED', { quote: row.quote_number });
    }
  } finally {
    await supabase.releaseLock(quoteId, claim.lock_id);
  }
}
```

## 36.2 W2 — `PAYPAL_ORDER_RECONCILIATION`

```javascript
async function paypalOrderReconciliation({ quote_payment_id, snapshot, fp, correlationId }) {
  const row = await supabase.get(quote_payment_id);
  if (row.is_paid) return { action: 'SKIP_PAID' };

  const amount = snapshot.economics.paypal_total.toFixed(2);
  const nextVersion = row.payment_version + 1;

  // Sin orden previa: crear.
  if (!row.current_paypal_order_id) {
    const order = await paypal.createOrder({
      amount, currency: snapshot.quote.currency,
      quoteNumber: snapshot.quote.quote_number, version: nextVersion,
      requestId: `quote:${snapshot.quote.quote_number}:payment-v${nextVersion}`
    });
    await supabase.createVersion({ quote_payment_id, payment_version: nextVersion,
      paypal_order_id: order.id, approve_url: approveUrl(order),
      fingerprint: fp, snapshot, status: 'ACTIVE', is_current: true });
    return { action: 'ORDER_CREATED', order_id: order.id };
  }

  // Estado real, siempre.
  const order = await paypal.getOrder(row.current_paypal_order_id).catch(() => null);
  const status = order?.status ?? 'NOT_FOUND';

  switch (status) {
    case 'COMPLETED':
      await supabase.markPaid(quote_payment_id, order);
      return { action: 'ALREADY_PAID' };

    case 'CREATED': {
      try {
        await paypal.patchAmount(order.id, amount, snapshot.quote.currency);
        await supabase.supersedeAndCreateVersion({
          quote_payment_id, payment_version: nextVersion,
          paypal_order_id: order.id, approve_url: approveUrl(order),
          fingerprint: fp, snapshot, reason: 'PATCHED' });
        return { action: 'ORDER_PATCHED', order_id: order.id };
      } catch (e) {
        log('PATCH_FAILED_FALLBACK_CREATE', e);
        // cae a creación de orden nueva
      }
    }
    // fallthrough intencional
    case 'APPROVED':
    case 'VOIDED':
    case 'PAYER_ACTION_REQUIRED':
    case 'NOT_FOUND':
    default: {
      const newOrder = await paypal.createOrder({
        amount, currency: snapshot.quote.currency,
        quoteNumber: snapshot.quote.quote_number, version: nextVersion,
        requestId: `quote:${snapshot.quote.quote_number}:payment-v${nextVersion}`
      });
      await supabase.supersedePreviousVersion(quote_payment_id,
        status === 'VOIDED' ? 'VOIDED'
        : status === 'NOT_FOUND' ? 'EXPIRED' : 'SUPERSEDED');
      await supabase.createVersion({ quote_payment_id, payment_version: nextVersion,
        paypal_order_id: newOrder.id, approve_url: approveUrl(newOrder),
        fingerprint: fp, snapshot, status: 'ACTIVE', is_current: true });
      return { action: 'ORDER_REPLACED', order_id: newOrder.id, previous_status: status };
    }
  }
}
```

## 36.3 W3 — `PAYPAL_LINK_UPDATE_AND_REPUBLISH`

```javascript
async function paypalLinkUpdateAndRepublish({ quote_payment_id, nuevo_link, correlationId }) {
  const row = await supabase.get(quote_payment_id);

  if (row.is_paid) return { action: 'SKIP_PAID' };
  if (row.republish_attempts >= 3)
    return failAndAlert('REPUBLISH_LOOP_DETECTED', { quote: row.quote_number });

  // PASO 1 y 4 — SIEMPRE ANTES DE TOCAR HUBSPOT
  await supabase.update(quote_payment_id, {
    sync_status: 'LINK_UPDATE_REQUIRED',
    expected_payment_link: nuevo_link,
    republish_required: true,
    republish_in_progress: true,
    republish_attempts: row.republish_attempts + 1,
    republish_started_at: now()
  });

  try {
    // PASO 2 — despublicar
    await hubspot.patchQuote(row.hubspot_quote_id, { hs_status: 'DRAFT' });
    await supabase.update(quote_payment_id, { sync_status: 'REPUBLISH_IN_PROGRESS' });

    // PASO 3 — actualizar la propiedad del Deal
    await hubspot.patchDeal(row.hubspot_deal_id, {
      [HS_DEAL_PAYPAL_LINK_PROP]: nuevo_link,
      paypal_payment_status: 'LINK_GENERADO',
      paypal_order_id: row.current_paypal_order_id,
      paypal_payment_version: String(row.payment_version),
      paypal_last_sync_at: today()
    });

    // PASO 5 — republicar
    await hubspot.patchQuote(row.hubspot_quote_id, { hs_status: 'APPROVAL_NOT_NEEDED' });

    // Verificación activa (§18.3)
    const ok = await waitForPublication(row.hubspot_quote_id, 90_000);
    if (!ok) return failAndAlert('REPUBLISH_FAILED', { quote: row.quote_number });

    await supabase.update(quote_payment_id, { payment_link: nuevo_link });
    // PASOS 6-8: los cierra el webhook propio en W1 → CONFIRM_REPUBLISH
    return { action: 'REPUBLISH_TRIGGERED' };

  } catch (e) {
    await supabase.update(quote_payment_id, {
      sync_status: 'ERROR', last_error_code: 'REPUBLISH_FAILED',
      last_error_at: now(), republish_in_progress: false
    });
    await alert('Fallo al republicar. Verificar si la cotización quedó despublicada.',
                { quote: row.quote_number, error: e.message });
    throw e;
  }
}
```

## 36.4 W4 — `PAYPAL_SMART_LINK_RESOLVER`

```javascript
async function smartLinkResolver({ q, t }) {
  const row = await supabase.rpc('resolve_payment_link',
                                 { p_quote_number: q, p_token: t });
  if (!row) return page(404, 'Enlace no válido');
  if (row.is_paid) return page(200, 'Esta cotización ya fue pagada');
  if (row.sync_status === 'ERROR') return page(200, 'Pago temporalmente no disponible');
  if (row.sync_status === 'REPUBLISH_IN_PROGRESS')
    return page(200, 'Estamos actualizando su cotización. Intente en un minuto.');

  // Validación Just-In-Time (§20.5)
  const quote = await hubspot.getQuote(row.hubspot_quote_id,
                                       ['hs_status', 'hs_expiration_date']);
  if (quote.properties.hs_status !== 'APPROVAL_NOT_NEEDED')
    return page(200, 'Esta cotización no está disponible para pago en línea');
  if (isExpired(quote.properties.hs_expiration_date))
    return page(200, 'Esta cotización venció. Contacte a su asesor.');

  const snapshot = await buildSnapshot(row.hubspot_quote_id);
  if (paymentFingerprint(snapshot) !== (await supabase.get(row.quote_payment_id)).payment_fingerprint) {
    await runWorkflow('PAYPAL_ORDER_RECONCILIATION',
      { quote_payment_id: row.quote_payment_id, snapshot,
        fp: paymentFingerprint(snapshot) });
    const refreshed = await supabase.get(row.quote_payment_id);
    return redirect(302, await currentApproveUrl(refreshed));
  }

  const order = await paypal.getOrder(row.paypal_order_id).catch(() => null);
  if (!order || !['CREATED', 'APPROVED'].includes(order.status)) {
    await runWorkflow('PAYPAL_ORDER_RECONCILIATION',
      { quote_payment_id: row.quote_payment_id, snapshot,
        fp: paymentFingerprint(snapshot) });
  }
  return redirect(302, await currentApproveUrl(await supabase.get(row.quote_payment_id)));
}
```

## 36.5 W6 — `PAYPAL_WEBHOOK_HANDLER`

```javascript
async function paypalWebhookHandler(req) {
  const verification = await paypal.verifyWebhookSignature(req.headers, req.body);
  const verified = verification.verification_status === 'SUCCESS';

  const inserted = await supabase.insertEvent({
    paypal_event_id: req.body.id,
    event_type: req.body.event_type,
    paypal_order_id: extractOrderId(req.body),
    capture_id: req.body.resource?.id,
    signature_verified: verified,
    payload: req.body
  }); // ON CONFLICT (paypal_event_id) DO NOTHING

  if (!inserted) return respond(200, 'duplicate');     // Caso QA 15
  if (!verified) { await alert('Webhook PayPal con firma inválida', { id: req.body.id });
                   return respond(200, 'invalid-signature'); }

  respond(200, 'accepted');                             // primero responder

  if (req.body.event_type === 'PAYMENT.CAPTURE.COMPLETED')
    await enqueue('PAYPAL_PAYMENT_COMPLETED', { event_id: req.body.id });
  else
    await enqueue('PAYPAL_EVENT_SECONDARY', { event_id: req.body.id });
}
```

---

# 37. DIAGRAMAS MERMAID

## 37.1 Arquitectura general

```mermaid
flowchart TB
    subgraph HS["HubSpot"]
        DEAL["Deal<br/>Link de pago PayPal"]
        QUOTE["Quote<br/>hs_status"]
        LI["Line Items"]
        TPL["Plantilla HubL"]
    end

    subgraph N8N["n8n"]
        W1["W1 Quote Sync"]
        W2["W2 Order Reconciliation"]
        W3["W3 Link Update + Republish"]
        W4["W4 Smart Link Resolver"]
        W5["W5 Capture Validation"]
        W6["W6 Webhook Handler"]
        W7["W7 Payment Completed"]
    end

    subgraph SB["Supabase"]
        T1["paypal_quote_payments"]
        T2["paypal_order_versions"]
        T3["paypal_payment_events"]
        T4["customer_payment_profiles"]
        T5["customer_payments"]
    end

    subgraph PP["PayPal"]
        ORD["Orders v2"]
        WHK["Webhooks"]
    end

    CLI["Cliente"]

    QUOTE -->|evento| W1
    DEAL --- QUOTE
    LI --- QUOTE
    TPL --- QUOTE
    W1 --> T1
    W1 --> W2
    W2 --> ORD
    W2 --> T2
    W1 --> W3
    W3 --> DEAL
    W3 --> QUOTE
    CLI -->|clic en boton| W4
    W4 --> T1
    W4 -->|302| ORD
    CLI -->|aprueba| ORD
    W5 --> ORD
    ORD --> WHK
    WHK --> W6
    W6 --> T3
    W6 --> W7
    W7 --> T5
    W7 --> T4
    W7 --> DEAL
    T4 --> PORTAL["Portal de Clientes<br/>Fase 3"]
```

## 37.2 Ciclo de vida de la cotización en HubSpot

```mermaid
stateDiagram-v2
    [*] --> DRAFT: comercial arma la cotizacion
    DRAFT --> APPROVAL_NOT_NEEDED: publicar
    APPROVAL_NOT_NEEDED --> DRAFT: despublicar para editar
    DRAFT --> PENDING_APPROVAL: flujo de aprobacion interno
    PENDING_APPROVAL --> APPROVED: aprobada
    PENDING_APPROVAL --> REJECTED: rechazada
    APPROVAL_NOT_NEEDED --> [*]: cotizacion pagada

    note right of APPROVAL_NOT_NEEDED
        UNICO estado que
        habilita logica PayPal
    end note
```

## 37.3 Flujo de `hs_status`

```mermaid
flowchart TD
    EV["Evento de cotizacion"] --> GET["GET Quote desde la API"]
    GET --> CHK{"hs_status igual a<br/>APPROVAL_NOT_NEEDED"}
    CHK -->|No| REG["Registrar estado en Supabase"]
    REG --> END1["FIN: sin logica PayPal"]
    CHK -->|Si| PAID{"is_paid"}
    PAID -->|Si| END2["FIN: cotizacion pagada"]
    PAID -->|No| LOCK{"Lock obtenido"}
    LOCK -->|No| END3["FIN: otra ejecucion en curso"]
    LOCK -->|Si| CONT["Continuar con snapshot y fingerprint"]
```

## 37.4 Publicación, despublicación y republicación

```mermaid
sequenceDiagram
    participant N as n8n
    participant S as Supabase
    participant H as HubSpot

    N->>S: expected_payment_link = nuevo
    N->>S: republish_in_progress = true
    N->>S: republish_attempts += 1
    N->>H: PATCH Quote hs_status = DRAFT
    H-->>N: 200 despublicada
    N->>H: PATCH Deal link de pago
    H-->>N: 200 actualizado
    N->>H: PATCH Quote hs_status = APPROVAL_NOT_NEEDED
    H-->>N: 200 publicando
    N->>H: GET Quote polling hasta 90s
    H-->>N: hs_status publicada + hs_quote_link
    H->>N: webhook propio de la republicacion
    N->>S: leer estado
    S-->>N: republish_in_progress = true y links coinciden
    N->>S: sync_status = SYNCED, attempts = 0
    Note over N,S: NO se genera nada nuevo en PayPal
```

## 37.5 Protección anti-loop

```mermaid
flowchart TD
    WH["Webhook de cotizacion publicada"] --> B4{"republish_attempts >= 3"}
    B4 -->|Si| STOP["ERROR REPUBLISH_LOOP_DETECTED<br/>+ alerta"]
    B4 -->|No| B3{"republish_in_progress"}
    B3 -->|Si| B2{"fingerprint igual Y<br/>link del Deal igual a esperado"}
    B2 -->|Si| CONF["CONFIRM_REPUBLISH<br/>sync_status = SYNCED<br/>attempts = 0"]
    B2 -->|No| RECON["Reconciliar de nuevo"]
    B3 -->|No| B1{"fingerprint igual al almacenado"}
    B1 -->|Si| LNK{"link del Deal igual a esperado"}
    LNK -->|Si| NOOP["NO_ACTION_REQUIRED"]
    LNK -->|No| REPAIR["REPAIR_LINK"]
    B1 -->|No| RECON
    CONF --> ENDX["FIN"]
    NOOP --> ENDX
    STOP --> ENDX
```

## 37.6 Fingerprint

```mermaid
flowchart LR
    A["Quote + Deal + Company<br/>+ Contact + Line Items"] --> B["Normalizacion<br/>orden, redondeo, limpieza"]
    B --> C["Snapshot JSON estable"]
    C --> D["Bloque economico"]
    C --> E["Bloque metadata"]
    D --> F["SHA-256<br/>payment_fingerprint"]
    E --> G["SHA-256<br/>metadata_fingerprint"]
    F --> H{"igual al almacenado"}
    G --> I{"igual al almacenado"}
    H -->|Si| J["sin cambio economico"]
    H -->|No| K["nueva version<br/>reconciliar PayPal"]
    I -->|No| L["actualizar solo metadata<br/>NO tocar PayPal"]
```

## 37.7 Ciclo de vida de la PayPal Order

```mermaid
stateDiagram-v2
    [*] --> CREATED: POST /v2/checkout/orders
    CREATED --> CREATED: PATCH amount
    CREATED --> APPROVED: el cliente aprueba
    CREATED --> SUPERSEDED_I: cambio economico y PATCH falla
    APPROVED --> COMPLETED: capture validado
    APPROVED --> SUPERSEDED_I: cambio economico
    CREATED --> EXPIRED_I: caduca sin aprobacion
    CREATED --> VOIDED_I: anulada
    SUPERSEDED_I --> [*]: nunca capturable
    EXPIRED_I --> [*]
    VOIDED_I --> [*]
    COMPLETED --> [*]: is_paid = true

    state "SUPERSEDED" as SUPERSEDED_I
    state "EXPIRED" as EXPIRED_I
    state "VOIDED" as VOIDED_I
```

## 37.8 Captura

```mermaid
flowchart TD
    R["Retorno desde PayPal<br/>q, t, orderId"] --> V1{"token valido"}
    V1 -->|No| X["NO CAPTURE 404"]
    V1 -->|Si| V2{"is_paid = false"}
    V2 -->|No| X2["QUOTE_ALREADY_PAID"]
    V2 -->|Si| V3{"orderId igual al vigente"}
    V3 -->|No| X3["PAYPAL_ORDER_SUPERSEDED"]
    V3 -->|Si| V4{"hs_status publicada<br/>y no vencida"}
    V4 -->|No| X4["QUOTE_NOT_PUBLISHED / EXPIRED"]
    V4 -->|Si| V5{"fingerprint en vivo coincide"}
    V5 -->|No| X5["PAYPAL_AMOUNT_MISMATCH"]
    V5 -->|Si| V6{"version is_current y ACTIVE"}
    V6 -->|No| X3
    V6 -->|Si| V7{"orden APPROVED y monto exacto"}
    V7 -->|No| X5
    V7 -->|Si| CAP["POST capture con PayPal-Request-Id"]
    CAP --> OK["Pago capturado"]
```

## 37.9 Webhook de PayPal

```mermaid
sequenceDiagram
    participant P as PayPal
    participant N as n8n W6
    participant S as Supabase
    participant W as W7 Payment Completed

    P->>N: POST evento
    N->>P: verify-webhook-signature
    P-->>N: verification_status
    N->>S: INSERT evento ON CONFLICT DO NOTHING
    alt evento duplicado
        S-->>N: 0 filas
        N-->>P: 200 duplicate
    else evento nuevo y firma valida
        S-->>N: insertado
        N-->>P: 200 accepted
        N->>W: encolar procesamiento
        W->>S: register_payment transaccional
        W->>S: marcar processed = true
    else firma invalida
        N->>S: signature_verified = false
        N-->>P: 200 sin procesar
        N->>N: alerta de seguridad
    end
```

## 37.10 Modelo Supabase

```mermaid
erDiagram
    PAYPAL_QUOTE_PAYMENTS ||--o{ PAYPAL_ORDER_VERSIONS : "versiona"
    PAYPAL_QUOTE_PAYMENTS ||--o{ PAYPAL_PAYMENT_EVENTS : "recibe"
    PAYPAL_QUOTE_PAYMENTS ||--o{ CUSTOMER_PAYMENTS : "genera"
    CUSTOMER_PAYMENT_PROFILES ||--o{ CUSTOMER_PAYMENTS : "acumula"
    PAYPAL_QUOTE_PAYMENTS ||--o{ PAYPAL_SYNC_LOG : "audita"

    PAYPAL_QUOTE_PAYMENTS {
        uuid id PK
        text hubspot_quote_id UK
        text hubspot_deal_id UK
        text quote_number UK
        text link_token UK
        numeric paypal_total
        char payment_fingerprint
        int payment_version
        text sync_status
        bool republish_in_progress
        bool is_paid
    }
    PAYPAL_ORDER_VERSIONS {
        uuid id PK
        int payment_version
        text paypal_order_id
        text status
        bool is_current
    }
    PAYPAL_PAYMENT_EVENTS {
        uuid id PK
        text paypal_event_id UK
        bool signature_verified
        bool processed
    }
    CUSTOMER_PAYMENT_PROFILES {
        uuid id PK
        text email_normalized UK
        int payments_count
        numeric total_paid
        text portal_status
    }
    CUSTOMER_PAYMENTS {
        uuid id PK
        text paypal_capture_id UK
        numeric paid_amount
        timestamptz paid_at
    }
```

## 37.11 Perfil de cliente y deduplicación

```mermaid
flowchart TD
    PC["PAYMENT.CAPTURE.COMPLETED"] --> RES["Resolver cotizacion y Deal"]
    RES --> DATA["Reunir datos de Contact y Company de HubSpot"]
    DATA --> D1{"existe hubspot_contact_id"}
    D1 -->|Si| UPD["Actualizar perfil existente"]
    D1 -->|No| D2{"existe email normalizado"}
    D2 -->|Si| UPD
    D2 -->|No| NEW["Crear perfil<br/>portal_status = ELIGIBLE"]
    UPD --> AGG["payments_count += 1<br/>total_paid += monto"]
    NEW --> AGG
    AGG --> PAY["INSERT customer_payments<br/>UNIQUE por capture_id"]
    PAY --> HS["Actualizar Deal en HubSpot"]
```

## 37.12 Portal de Clientes futuro

```mermaid
flowchart LR
    P["Pago completado"] --> CP["customer_payment_profiles"]
    CP --> EL{"elegible"}
    EL -->|No| NE["NOT_ELIGIBLE"]
    EL -->|Si| E["ELIGIBLE"]
    E -.->|requiere aprobacion manual| PI["PENDING_INVITATION"]
    PI -.-> INV["INVITED"]
    INV -.-> REG["REGISTERED"]
    REG -.-> ACT["ACTIVE"]
    ACT -.-> DIS["DISABLED"]

    ACT -.-> F1["Historial de compras"]
    ACT -.-> F2["Garantias y extendidas"]
    ACT -.-> F3["Documentos y facturas"]
    ACT -.-> F4["Beneficios y cashback"]
    ACT -.-> F5["Soporte y solicitudes"]
```

> Las líneas punteadas indican capacidades de Fase 3, fuera del alcance de este MVP.

---

# 38. QA — MATRIZ DE PRUEBAS

Todas se ejecutan en sandbox de PayPal y con Deals de prueba marcados en HubSpot.

## 38.1 Casos obligatorios

| # | Caso | Precondición | Resultado esperado | Verificación |
|---|---|---|---|---|
| 1 | Quote nueva publicada | Deal sin registro previo | Se crea fila, orden, link, se republica y queda `SYNCED` | 1 fila en `paypal_quote_payments`, 1 en `paypal_order_versions`, link en el Deal |
| 2 | Quote con otro `hs_status` | `hs_status = DRAFT` | Se ignora; no hay orden PayPal | 0 órdenes; log `QUOTE_NOT_PUBLISHED` |
| 3 | Republicación sin cambios | Quote ya `SYNCED`, se despublica y publica manualmente | No se crea orden | `payment_version` sin cambios |
| 4 | Cambio de cantidad | 2 → 3 unidades | Nuevo fingerprint, nueva versión | `payment_version + 1` |
| 5 | Cambio de producto, mismo monto | SKU A 100 → SKU B 100 | **El fingerprint cambia** | Fingerprint distinto; nueva versión |
| 6 | Cambio de total | 1 232 → 1 350 | Reconciliación PayPal | Orden con monto nuevo |
| 7 | Cambio de link | Primera generación del link | Despublicar → actualizar Deal → publicar | `hs_status` recorre DRAFT y vuelve; link nuevo en el Deal |
| 8 | Webhook de la propia republicación | `republish_in_progress = true` | `SYNCED`, sin nueva orden | `republish_attempts = 0`; sin nuevas filas de versión |
| 9 | Intento de loop | Forzar 3 republicaciones seguidas | Bloqueado en el tercer intento | `REPUBLISH_LOOP_DETECTED` + alerta |
| 10 | Orden `CREATED` + cambio de quote | Orden sin aprobar | `PATCH` del monto; misma orden | Mismo `order_id`, monto nuevo |
| 11 | Orden `APPROVED` + cambio de quote | Cliente ya aprobó | Anterior `SUPERSEDED`, orden nueva | 2 versiones; la vieja no capturable |
| 12 | Orden `COMPLETED` | Pago hecho | No se modifica nada | `is_paid = true`, `sync_status = PAID` |
| 13 | Quote despublicada durante el pago | Despublicar mientras el cliente está en PayPal | Captura bloqueada | `QUOTE_NOT_PUBLISHED`; sin cobro |
| 14 | Webhook duplicado de HubSpot | Enviar el mismo evento 2 veces | Una sola ejecución efectiva | `CONCURRENT_SKIP` o `NO_ACTION_REQUIRED` |
| 15 | Webhook duplicado de PayPal | Reenviar el mismo `event_id` | Ignorado | Conflicto en `paypal_event_id`; 1 sola fila |
| 16 | Cambio de quote justo antes del capture | Editar entre la aprobación y el retorno | `NO CAPTURE` | `PAYPAL_ORDER_SUPERSEDED`; sin cobro |
| 17 | Orden antigua | Intentar capturar una versión `SUPERSEDED` | Rechazado | Error registrado; sin cobro |
| 18 | Cambio de fórmula de comisión | Activar `PAYPAL_FEE_ENABLED` | Fingerprints invalidados; reconciliación masiva | Nuevas versiones con `fee_formula_version` |
| 19 | `PAYMENT_COMPLETED` crea perfil | Primer pago de un cliente | Perfil creado en `ELIGIBLE` | 1 fila en `customer_payment_profiles` |
| 20 | Segundo pago del mismo cliente | Cliente ya con perfil | No se duplica el perfil | `payments_count = 2`; 1 sola fila de perfil |
| 21 | Falla Supabase | Cortar la conexión | Retry con backoff; no se pierde el evento | Evento en `processed = false` y luego procesado |
| 22 | Falla HubSpot | Simular 500 | Retry; el pago no se revierte | Pago en Supabase; Deal se actualiza al reintentar |
| 23 | Falla PayPal | Simular 503 en `GET` orden | No se toma ninguna decisión; retry | Sin cambios de estado hasta obtener respuesta |
| 24 | Dos ejecuciones simultáneas de n8n | Disparar W1 dos veces a la vez | Solo una procesa | La otra registra `CONCURRENT_SKIP` |

## 38.2 Casos adicionales identificados en este análisis

| # | Caso | Resultado esperado |
|---|---|---|
| 25 | Deal con dos cotizaciones (violación de R5) | `INSERT` rechazado; `DEAL_ALREADY_HAS_QUOTE`; alerta al comercial |
| 26 | `TOTAL_MISMATCH` entre plantilla y motor económico | Sin orden, sin link; `ERROR` + alerta crítica |
| 27 | Token del Smart Link inválido o adivinado | `404` genérico; sin filtración de existencia |
| 28 | Republicación que queda colgada más de 15 minutos | Job de mantenimiento la marca `REPUBLISH_FAILED` + alerta |
| 29 | Pagador de PayPal distinto del contacto de HubSpot | Perfil con los datos de HubSpot; email del pagador en `raw_capture` |
| 30 | Cotización vencida (`hs_expiration_date` pasada) | Resolutor bloquea el pago con mensaje al cliente |
| 31 | Monto capturado distinto del esperado | Se registra el pago (el dinero entró) + alerta crítica de conciliación |
| 32 | Evento de PayPal cuya orden no existe en Supabase | Se persiste con `quote_payment_id = null` + alerta; nunca se descarta |

## 38.3 QA de seguridad (viernes 14)

```text
[ ] Ningún secreto en el HTML de la página de pago (inspección del bundle)
[ ] service_role key ausente del frontend
[ ] Webhook de PayPal con firma manipulada → rechazado
[ ] Webhook de PayPal con cert_url de dominio ajeno → rechazado
[ ] POST directo al endpoint de captura con orderId ajeno → rechazado
[ ] POST de captura con monto manipulado → el monto del body se ignora
[ ] Enumeración de tokens (1 000 intentos) → todos 404 + alerta de rate limit
[ ] SELECT con anon key sobre el esquema payments → 0 filas / permiso denegado
[ ] Logs sin tokens completos ni datos de tarjeta
[ ] Acceso al Smart Link de una cotización pagada → mensaje, no pago
```

## 38.4 QA de concurrencia y reconciliación (viernes 14)

```text
[ ] 10 webhooks simultáneos de la misma quote → 1 procesamiento efectivo
[ ] Captura y edición de la cotización en la misma ventana de 2 s → sin doble estado
[ ] Dos capturas simultáneas de la misma orden → 1 solo customer_payment
[ ] Caída de n8n a mitad de la republicación → job de timeout la recupera
[ ] Conciliación diaria: pagos de PayPal vs customer_payments → diferencia = 0
[ ] Suma de total_paid por perfil == suma de customer_payments → diferencia = 0
```

## 38.5 Criterio de aprobación

Los casos 1–24 son **bloqueantes**: ninguno puede fallar para pasar a producción. Los casos 25–32 son deseables; si alguno falla se documenta el riesgo aceptado y se planifica su corrección en Fase 2.

Todos se ejecutan **en sandbox**. Ninguno de los 32 casos toca la cuenta principal de PayPal.

## 38.6 Casos de producción (prueba de humo)

Se ejecutan una sola vez, después del corte a la cuenta principal, y son igual de bloqueantes que los 24 anteriores.

| # | Caso | Precondición | Resultado esperado |
|---|---|---|---|
| 33 | Pago real de USD 1,00 | Cotización creada para la prueba, en un Deal identificado como tal | El dólar entra; se registra en las cinco tablas; el Deal queda con estado de pago |
| 34 | Cambio de monto en producción | La misma cotización, de USD 1,00 a USD 2,00, antes de pagar | Republicación sin loop; orden reconciliada; se cobra el monto nuevo, nunca el viejo |

El caso 34 es el que importa. El 33 prueba el camino feliz, que casi nunca es el que falla.

---

# 39. CRONOGRAMA

> El cronograma detallado, con horas, dependencias y seguimiento día por día, vive en el documento aparte **`CRONOGRAMA_PAYPAL_INDUCOM.xlsx`**. Esta sección fija las reglas; el Excel es la herramienta de trabajo.

## 39.1 Ventana de ejecución

| Campo | Valor |
|---|---|
| Inicio | Sábado 8 de agosto de 2026 (excepción acordada) |
| **Fecha máxima de cierre** | **Viernes 14 de agosto de 2026** |
| Días efectivos | 6 — sábado 8, y lunes 10 a viernes 14. El domingo 9 no se trabaja |
| Entorno de trabajo | PayPal Sandbox del día 1 al 5. El corte a la cuenta principal es el viernes 14 (§47) |
| Horas planificadas | 46,5 h |

| Fecha | Día | Bloque | Entregable | Horas |
|---|---|---|---|---|
| 8 ago | Sábado | **Decisiones bloqueantes e infraestructura** | P1–P4 y P6 respondidas · esquema de Supabase desplegado · sandbox de PayPal operativo · **barrera de desarrollo activa** (§47.3) | 6,5 |
| 10 ago | Lunes | **Ingesta y motor económico** | W1 · `calculateInducomQuoteFinancials` validado 5/5 · snapshot · dos fingerprints | 8 |
| 11 ago | Martes | **PayPal Orders y Smart Link** | OAuth · Create/GET/PATCH · matriz de estados · resolutor del link · página de pago | 8 |
| 12 ago | Miércoles | **Ciclo de publicación y anti-loop** | W3 completo · orden de escritura de §16.3 · 4 barreras · lock TTL · **Go/No-Go** | 8 |
| 13 ago | Jueves | **Captura, webhooks y persistencia** | Validación JIT · capture · firma de webhooks · `register_payment` · perfil de cliente | 8 |
| 14 ago | Viernes | **QA, corte a producción y aprobación** | Casos 1–24 en sandbox · seguridad · concurrencia · **corte a la cuenta principal** (§47.5) · **prueba de humo de USD 1,00** (§47.6) · go-live | 8 |

## 39.2 Lo que significa comprimir de 15 días a 6

El plan original ocupaba **15 días hábiles**, del 8 al 28 de agosto. La nueva fecha máxima deja **6 días efectivos**. Esa diferencia no se cubre trabajando más rápido: se cubre **sacando alcance**, y conviene decirlo antes de arrancar, no el jueves 13.

El alcance que sale está listado, uno por uno, en la hoja **«Alcance diferido»** del Excel. En resumen:

1. Cambio automático de la etapa del Deal → Fase 2, queda manual.
2. Job de conciliación diaria automática → Fase 2, queda como consulta SQL manual.
3. Dashboard de KPIs → Fase 2, quedan consultas SQL directas.
4. Deduplicación avanzada y fusión de perfiles → Fase 2; queda la deduplicación simple por `hubspot_contact_id` y email.
5. Reembolsos y disputas → Fase 2; el webhook se persiste pero no dispara lógica.
6. Rescate automático de republicaciones colgadas → Fase 2; queda la marca `REPUBLISH_FAILED` con revisión manual diaria.
7. Los tres días dedicados de QA (25, 26 y 27) → un solo día concentrado más QA continuo dentro de cada jornada.

**Lo que no se recorta, en ningún escenario:**

* Los 24 casos de QA bloqueantes de §38.1.
* El checklist de seguridad de §38.3: RLS deny-by-default, esquema fuera de `public`, `revoke all` a `anon` y `authenticated`.
* La verificación de firma de los webhooks de PayPal.
* La validación Just-In-Time del monto antes de capturar.
* El orden de escritura de §16.3 — es lo único que separa el sistema de un loop infinito.
* El desarrollo en sandbox y la barrera por pipeline de §47.3. Desarrollar directo contra la cuenta principal ahorraría media hora del sábado y pondría cotizaciones de clientes en manos de código sin probar.

Reducir cualquiera de estos cinco no acelera el proyecto: cambia un retraso visible por una falla silenciosa en un sistema que mueve dinero.

## 39.3 Congelamiento de alcance (sábado 8, tarea D1.7)

La compresión solo es válida si alguien de Inducom **firma la lista del punto anterior el mismo sábado 8**. Sin esa firma, el equipo llega al viernes 14 con siete funcionalidades que alguien esperaba y nadie planificó.

Después del congelamiento no se agrega alcance. Todo pedido nuevo entra a Fase 2, sin excepción, hasta el go-live.

## 39.4 Go / No-Go del miércoles 12

Al cierre del miércoles 12 se toma una decisión explícita y se registra:

```text
¿Tres ediciones consecutivas de la misma cotización producen
3 versiones de orden y 0 republicaciones en cascada?

  SÍ  → GO. Se continúa hacia el go-live del viernes 14.
  NO  → NO-GO. No hay go-live el viernes 14.
```

El anti-loop es el corazón del riesgo del proyecto. Si el miércoles no cierra, el jueves y el viernes no alcanzan para cerrarlo **y además** capturar pagos, hacer QA y salir a producción. En ese caso:

1. El sistema queda en sandbox, con el disparo desactivado. La cuenta principal nunca se tocó, así que un NO-GO no deja nada que limpiar.
2. Se sale a producción en modo manual: el link se genera a pedido, sin ciclo automático de republicación.
3. Se renegocia una fecha para el ciclo automático.

Salir el viernes 14 con el anti-loop a medias es la única forma de convertir un retraso de días en un incidente de producción con dinero de por medio.

## 39.5 Ruta crítica

```text
D1.3 plantilla de cotización
  → D2.3 motor económico exacto        ← si falla aquí, no hay proyecto
    → D2.5 fingerprints
      → D3.2 orden de PayPal
        → D4.3 anti-loop               ← Go/No-Go del miércoles 12
          → D5.1 validación JIT
            → D5.2 capture
              → D6.1 QA bloqueante en sandbox
                → D6.5 corte a la cuenta principal
                  → D6.6 prueba de humo de USD 1,00
                    → D6.7 go-live
```

Once tareas encadenadas sin holgura. Un día perdido en cualquiera de ellas se traslada íntegro al viernes 14, porque no hay colchón que lo absorba. Las tareas fuera de esta ruta (D3.5, D5.5, D5.6) son las primeras candidatas a recortarse si aparece un atraso. El corte y la prueba de humo no se recortan: sin ellos no hay producción.

---

# 40. MVP

## 40.1 Contenido obligatorio del MVP

```text
HubSpot Quote Sync
hs_status validation
Supabase
Snapshot
Fingerprint
PayPal Orders
PayPal Link
Despublicación / republicación
Protección anti-loop
Capture seguro
PayPal Webhooks
Payment storage
HubSpot payment status
Customer payment profile
```

## 40.2 Definición de terminado

Una funcionalidad está terminada cuando:

1. Está implementada en n8n con su workflow nombrado según §26.2.
2. Escribe en `paypal_sync_log` con `correlation_id`.
3. Tiene su caso de prueba en §38 ejecutado y aprobado.
4. Tiene su código de error en §32 cuando aplica.
5. Funciona en sandbox de punta a punta.
6. Está documentada en este archivo o en un anexo referenciado.

## 40.3 Lo que el MVP **no** incluye

Reembolsos, disputas, dashboards, alertas automatizadas más allá de las notificaciones básicas, conciliación automatizada, portal de clientes, invitaciones, pagos parciales, multi-moneda.

---

# 41. FASES FUTURAS

## 41.1 Fase 2

| Ítem | Descripción | Dependencia |
|---|---|---|
| Refunds | `PAYMENT.CAPTURE.REFUNDED` procesado; nueva tabla `customer_refunds`; ajuste de `total_paid` | MVP en producción |
| Disputes | `CUSTOMER.DISPUTE.*`; estado del Deal; alerta al comercial | Refunds |
| Dashboards | Vistas SQL + herramienta de BI sobre los KPIs de §34 | Datos de 1 mes |
| Alertas | Canal de Slack o correo con reglas configurables | — |
| Conciliación | Descarga automática del reporte de PayPal y cruce diario | — |
| Métricas | Tasa de conversión de cotización a pago, tiempo hasta el pago, ticket promedio | Datos de 1 mes |
| Fórmula de comisión | Activación de `calculatePayPalFee` con fórmula aprobada | Decisión comercial (§46-P4) |

## 41.2 Fase 3 — Portal General de Clientes

| Ítem | Descripción |
|---|---|
| Portal | Aplicación con Supabase Auth sobre `customer_payment_profiles` |
| Invitaciones | Códigos de invitación; flujo `ELIGIBLE → INVITED → REGISTERED` |
| Usuarios | Vinculación de `portal_user_id` con `auth.uid()`; políticas RLS de §30.4 |
| Historial | Compras, cotizaciones, facturas, pagos |
| Garantías | Productos adquiridos, números de serie, garantías extendidas |
| Documentos | Documentación técnica y comercial por cliente |
| Beneficios | Cashback y programas de fidelización |
| Soporte | Solicitudes y seguimiento |

El modelo de datos del MVP ya soporta pagos e historial de compras. El resto requerirá tablas nuevas que se diseñarán en su momento; **no se crean ahora** para no arrastrar estructuras muertas.

---

# 42. DEPLOYMENT CHECKLIST

## 42.1 Antes de desplegar

```text
[ ] Internal name real de la propiedad "Link de pago de Paypal" confirmado y en variable
[ ] Propiedades PayPal de §6.3 creadas en HubSpot Deals
[ ] Plantilla de cotización actualizada con el botón condicional
[ ] Dominio conectado en HubSpot (requisito para publicar quotes por API)
[ ] Esquema payments desplegado en Supabase productivo
[ ] RLS habilitado y verificado con anon key (0 filas)
[ ] Funciones RPC creadas y con grants correctos
[ ] Credenciales PayPal Live cargadas en n8n (nunca en nodos)
[ ] Webhook de PayPal creado en Live y PAYPAL_WEBHOOK_ID configurado
[ ] Endpoint del resolutor accesible por HTTPS con certificado válido
[ ] Redirección de /pago-en-paypal/ hacia el resolutor configurada
[ ] PAYPAL_FEE_ENABLED = false confirmado en producción
[ ] Todos los workflows con Error Workflow asignado
[ ] Job de mantenimiento (cron 10 min) activo
[ ] Alertas configuradas hacia el canal del responsable
[ ] Backup automático de Supabase habilitado
```

## 42.2 Despliegue

```text
[ ] Desplegar en ventana de baja actividad comercial
[ ] Activar workflows en orden: W6, W7, W8, W9 (entrantes) → W4, W5 → W2, W3 → W1
[ ] W1 se activa último: es el que genera carga sobre todo lo demás
[ ] Prueba de humo con una cotización real de monto bajo (USD 1,00)
[ ] Verificar el pago completo de punta a punta con dinero real
[ ] Verificar el registro en las 5 tablas
[ ] Verificar la actualización del Deal en HubSpot
```

## 42.3 Después de desplegar

```text
[ ] Monitorear las primeras 24 horas con revisión cada 2 horas
[ ] Revisar paypal_sync_log en busca de errores inesperados
[ ] Confirmar que no hay cotizaciones atascadas (consulta §34.3)
[ ] Confirmar 0 loops detectados
[ ] Conciliar manualmente el primer día de pagos
[ ] Capacitar al equipo comercial: qué significa cada estado en el Deal
[ ] Documentar el procedimiento de escalamiento
```

## 42.4 Orden de activación por ambiente

```text
SANDBOX  → días 1 a 5 de desarrollo completo
         → casos 1 a 32 en verde
         → aprobación funcional
LIVE     → corte de credenciales (§47.5)
         → prueba de humo: casos 33 y 34
         → operación normal supervisada
```

El detalle del corte y de la prueba de humo está en **§47 Estrategia de entornos**.

---

# 43. ROLLBACK

## 43.1 Principio

El rollback **nunca revierte un pago registrado**. El dinero cobrado se queda cobrado; lo que se revierte es la automatización.

## 43.2 Rollback total (la automatización falla de forma generalizada)

```text
1. Desactivar W1 (HUBSPOT_QUOTE_PAYPAL_SYNC)     ← corta la entrada de nuevos casos
2. Desactivar W3 (LINK_UPDATE_AND_REPUBLISH)     ← evita más despublicaciones
3. MANTENER ACTIVOS W4, W5, W6, W7               ← los pagos en curso deben poder cerrarse
4. Verificar que ninguna cotización quedó en DRAFT:
     select quote_number, hubspot_quote_id from payments.paypal_quote_payments
      where republish_in_progress = true;
   Republicar manualmente las que aparezcan.
5. Restaurar el link de fallback en los Deals afectados si es necesario.
6. Comunicar al equipo comercial.
```

Nótese el orden: W4 a W7 siguen vivos porque un cliente que ya está pagando debe poder terminar y ese pago debe registrarse.

## 43.3 Recuperación de una cotización despublicada

```sql
select quote_number, hubspot_quote_id, republish_started_at, republish_attempts
  from payments.paypal_quote_payments
 where republish_in_progress = true
    or sync_status = 'ERROR';
```

Para cada una:

```http
PATCH /crm/v3/objects/quotes/{quoteId}
{ "properties": { "hs_status": "APPROVAL_NOT_NEEDED" } }
```

Después:

```sql
update payments.paypal_quote_payments
   set republish_in_progress = false, republish_attempts = 0,
       sync_status = 'ANALYZING', last_error_code = null
 where hubspot_quote_id = '...';
```

## 43.4 Incidente de seguridad: token filtrado

```sql
update payments.paypal_quote_payments
   set link_token = encode(gen_random_bytes(24), 'base64'),
       sync_status = 'LINK_UPDATE_REQUIRED'
 where quote_number = 'COT-100025';
```

Luego se ejecuta W3 para propagar el nuevo link. El link anterior queda muerto de inmediato.

## 43.5 Rollback del esquema

Las migraciones se versionan. El rollback de una migración **nunca hace `DROP` de tablas con datos de pagos**. Si una columna nueva causa problemas, se deja de escribir en ella; no se elimina.

## 43.6 Qué nunca se hace

```text
✗ Borrar filas de customer_payments
✗ Borrar filas de paypal_order_versions
✗ Borrar eventos de paypal_payment_events
✗ Marcar is_paid = false en una cotización realmente pagada
✗ Capturar manualmente una orden sin pasar por las validaciones de §21
```

---

# 44. RIESGOS

| # | Riesgo | Prob. | Impacto | Mitigación |
|---|---|---|---|---|
| R1 | **Loop de republicación en producción** | Media | Alto | Cuatro barreras (§19), corte a los 3 intentos, alerta; el Smart Link reduce la frecuencia del ciclo casi a cero |
| R2 | **Cotización queda despublicada tras un fallo** | Media | Alto | Verificación activa post-publicación (§18.3), job de timeout, alerta a los 5 minutos |
| R3 | **El motor económico no reproduce la plantilla** | Media | **Crítico** | `TOTAL_MISMATCH` bloquea el pago antes de cobrar; validación contra 5 cotizaciones reales el día 3 |
| R4 | **Cobro de un monto obsoleto** | Baja | **Crítico** | Validación JIT (§20.5) + 11 validaciones pre-capture (§21.2) |
| R5 | **Doble cobro** | Baja | **Crítico** | `PayPal-Request-Id`, `UNIQUE (paypal_capture_id)`, `is_paid`, `invoice_id` versionado |
| R6 | La publicación de HubSpot se cuelga | Media | Medio | Polling de 90 s + alerta; procedimiento manual en §43.3 |
| R7 | El internal name de la propiedad es distinto del supuesto | Alta | Bajo | Se obtiene por API el día 1 y se guarda en variable de entorno |
| R8 | Límite de tasa de HubSpot | Media | Medio | Batch read de line items, backoff con `Retry-After`, caché del token |
| R9 | Webhooks de PayPal perdidos | Baja | Alto | Reintento propio de PayPal + job de reproceso + conciliación diaria |
| R10 | Token del Smart Link filtrado | Baja | Medio | 192 bits, rate limit, rotación (§43.4). El impacto está acotado: quien tenga el token solo puede pagar una cotización ajena |
| R11 | Dos cotizaciones en un mismo Deal | Media | Medio | Constraint `UNIQUE` + error explícito + capacitación comercial |
| R12 | Fórmula de comisión definida tarde | Alta | Bajo | Abstracción `calculatePayPalFee` lista desde el día 1; activarla no toca los workflows |
| R13 | El comercial edita la cotización durante un pago | Media | Medio | Precedencia de §28.4; el cliente ve un mensaje claro y reintenta con el monto vigente |
| R15 | El desarrollo ocurre contra el CRM productivo, porque HubSpot no tiene un gemelo con la plantilla y el dominio conectado | Media | **Alto** | Barrera por pipeline de pruebas en `W1` desde la primera línea (§47.3); se retira solo en el corte |
| R16 | Corte a producción con el identificador de webhook de sandbox | Media | **Alto** | Verificación de firma con un evento real de Live antes de tocar cotizaciones (§47.5); es un ítem propio del checklist |
| R14 | Cronograma comprimido (6 días efectivos, no 15) | **Alta** | **Alto** | Recorte de alcance firmado en §39.3 antes de arrancar; Go/No-Go del miércoles 12 en §39.4; el QA bloqueante y el checklist de seguridad no se recortan |
| R15 | La plantilla no resuelve dinámicamente la propiedad del Deal | Media | Medio | Se verifica el día 1; si no lo hace, el ciclo de republicación se ejecuta más seguido y está implementado para ello |

## 44.1 Riesgos aceptados conscientemente

| Riesgo aceptado | Justificación |
|---|---|
| Un salto adicional (Smart Link) antes de PayPal | La validación JIT que habilita vale más que el medio segundo de latencia |
| No enviar `items` a PayPal | El detalle está en la cotización; permite PATCH y reduce órdenes reemplazadas |
| Conciliación diaria manual en el MVP | El volumen inicial lo permite; se automatiza en Fase 2 |

---

# 45. CRITERIOS DE ACEPTACIÓN

El proyecto se considera aceptado cuando **todos** los criterios siguientes se cumplen y son verificables.

## 45.1 Funcionales

```text
CA-01  Una cotización publicada genera automáticamente un link de pago personalizado
       en menos de 2 minutos desde la publicación.
CA-02  Ninguna cotización con hs_status distinto de APPROVAL_NOT_NEEDED genera
       actividad en PayPal. Verificable en paypal_sync_log.
CA-03  El monto cobrado coincide exactamente con el total de la cotización vigente.
       Tolerancia: 0,00.
CA-04  Un cambio económico en la cotización se refleja en la orden PayPal
       en menos de 2 minutos.
CA-05  Un cambio no económico (teléfono, nombre) NO genera una orden nueva.
CA-06  Una republicación causada por el propio sistema no genera una segunda
       republicación. Verificable con el caso 8.
CA-07  Un pago completado marca la cotización como pagada y actualiza el Deal
       en menos de 5 minutos.
CA-08  Un pago completado crea o actualiza el perfil de cliente sin duplicarlo.
CA-09  Una cotización pagada no admite un segundo pago.
CA-10  Una orden SUPERSEDED nunca se captura.
```

## 45.2 Técnicos

```text
CA-11  Cero pérdidas de eventos: todo webhook de PayPal recibido queda persistido.
CA-12  Cero duplicados: reenviar cualquier evento no produce efectos adicionales.
CA-13  Cero loops: los casos 8 y 9 pasan; el contador de loops detectados
       en operación normal es 0.
CA-14  Toda decisión del sistema es rastreable por correlation_id.
CA-15  Ninguna tabla del esquema payments es legible con la anon key.
CA-16  Ningún secreto es visible desde el navegador.
CA-17  El resolutor del Smart Link responde en menos de 3 segundos en el p95.
CA-18  Los casos QA 1-24 pasan al 100 %.
```

## 45.3 Operativos

```text
CA-20  Ninguna llamada a la cuenta principal de PayPal ocurre antes del corte del
       viernes 14. Verificable en el historial de la cuenta.
CA-21  Los casos 33 y 34 (prueba de humo de USD 1,00) pasan antes de activar W1.
CA-22  Una orden de sandbox no resuelve ni se captura en producción, y viceversa.
CA-19  Existe alerta automática para: TOTAL_MISMATCH, PAYPAL_AMOUNT_MISMATCH,
       REPUBLISH_LOOP_DETECTED, REPUBLISH_FAILED, PAYPAL_WEBHOOK_INVALID.
CA-20  Existe un procedimiento documentado de rollback y de recuperación de
       cotizaciones despublicadas.
CA-21  El equipo comercial sabe interpretar los estados del Deal.
CA-22  La conciliación del primer día de operación arroja diferencia cero.
```

## 45.4 De negocio

```text
CA-23  El cliente puede pagar desde la cotización sin escribir el monto.
CA-24  El comercial ve el estado de pago sin salir de HubSpot.
CA-25  Existe una base de clientes que pagaron, lista para el Portal de Clientes.
```

---

# 46. DECISIONES TÉCNICAS PENDIENTES

Ninguna de estas bloquea el inicio del desarrollo. Todas deben resolverse antes de la fecha indicada.

| ID | Pendiente | Quién decide | Fecha límite | Impacto si no se resuelve |
|---|---|---|---|---|
| **P1** | **Lógica económica exacta de la plantilla de cotización de Inducom**: orden de aplicación de descuento e impuesto, base imponible, política de redondeo, tratamiento de descuentos a nivel de cotización vs línea | Equipo técnico + comercial, revisando la plantilla real | **Sáb 8 ago** | El motor económico no reproduce el total ⇒ `TOTAL_MISMATCH` permanente ⇒ ningún pago funciona |
| **P2** | **Internal name real** de la propiedad "Link de pago de Paypal" y de la propiedad que contiene el número de cotización | Se obtiene por API | **Sáb 8 ago** | Los workflows escriben en la propiedad equivocada |
| **P3** | **¿La plantilla resuelve la propiedad del Deal en cada carga de la página pública, o la congela al publicar?** | Prueba empírica | **Sáb 8 ago** | Determina si el ciclo de despublicación/republicación es excepcional o recurrente. Cambia el perfil de riesgo del proyecto |
| **P4** | **Fórmula de comisión PayPal**: existencia, porcentaje, monto fijo, modalidad recargo vs absorción, y su tratamiento tributario en Ecuador | **Inducom** (decisión comercial y tributaria, no técnica) | Antes de activar la comisión; **no bloquea el MVP** | Se opera con `PAYPAL_FEE_ENABLED = false` y `paypal_total = quote_total` |
| **P5** | ¿El pago debe mover automáticamente la etapa del Deal a "Cerrado ganado"? | Inducom comercial | **Jue 13 ago** | Se deja desactivado; el comercial mueve la etapa a mano |
| **P6** | Mecanismo de disparo definitivo: workflow de HubSpot con acción webhook (requiere Operations Hub Pro) vs app privada con suscripción a `quote.propertyChange` | Equipo técnico según el plan contratado | **Mar 11 ago** | Sin disparador no hay automatización; hay que confirmar el plan de HubSpot |
| **P7** | Dónde se aloja el resolutor del Smart Link: webhook de n8n, Edge Function o el propio sitio | Equipo técnico según latencia y capacidades del CMS | **Mar 11 ago** | Por defecto se implementa en n8n |
| **P8** | Política de vencimiento: ¿una cotización vencida bloquea el pago o solo advierte? | Inducom comercial | **Mié 12 ago** | Por defecto **bloquea** (opción conservadora) |
| **P9** | Canal de alertas: Slack, correo o ambos, y quién los recibe | Inducom | **Jue 13 ago** | Por defecto, correo al responsable de automatizaciones |
| **P10** | ¿Se requiere multi-moneda? | Inducom | Fase 2 | El MVP asume USD |

## 46.1 Preguntas que NO se reabren

```text
DATABASE          = SUPABASE
1 DEAL            = 1 QUOTE
QUOTE PUBLICADA   = hs_status == APPROVAL_NOT_NEEDED
ORQUESTADOR       = n8n
CRM               = HubSpot
PAYMENT PROVIDER  = PayPal
```

---

# 47. ESTRATEGIA DE ENTORNOS

## 47.1 Principio

**La cuenta principal de PayPal no recibe una sola llamada hasta que los 24 casos bloqueantes estén en verde.** Todo el desarrollo, del día 1 al día 5, ocurre contra la cuenta de sandbox, cuyas credenciales ya están disponibles. En sandbox, una orden mal calculada, un doble cobro o un loop de republicación cuestan un rato de depuración; en la cuenta principal cuestan dinero de un cliente y una fila en el historial que no se borra.

El paso a producción no es un despliegue silencioso: es una prueba con dinero real de **USD 1,00**, supervisada, sobre una cotización creada para eso.

## 47.2 Qué aísla el sandbox y qué no

Esta es la parte que suele darse por sentada y no debería:

| Componente | ¿Aislado durante el desarrollo? | Consecuencia |
|---|---|---|
| PayPal | **Sí** — cuenta de sandbox independiente | Ningún cobro real; órdenes y webhooks de prueba |
| Supabase | **Sí** — filas marcadas por entorno (§47.4) | Los datos conviven sin mezclarse |
| n8n | **Sí** — variables de entorno por credencial | Un cambio de variable mueve todo el sistema |
| **HubSpot** | **NO** | Es el portal productivo, con cotizaciones reales de clientes reales |

HubSpot no tiene un gemelo utilizable: una cuenta de prueba no lleva la plantilla de cotización de Inducom ni el dominio conectado, y sin dominio conectado no se pueden publicar cotizaciones por API. Es decir, **el desarrollo se hace necesariamente contra el CRM de producción**.

Eso convierte el ciclo de despublicación en un riesgo concreto durante el desarrollo: un `W1` sin filtro puede despublicar la cotización de un cliente que la está mirando en ese momento.

## 47.3 Barrera de desarrollo (obligatoria del día 1 al 5)

Mientras `PAYPAL_ENV=sandbox`, `W1` descarta todo Deal que no pertenezca al pipeline de pruebas:

```text
si PAYPAL_ENV == 'sandbox':
    si deal.pipeline NOT IN DEV_ALLOWED_PIPELINES:
        log('DEV_MODE_DEAL_SKIPPED', deal_id)
        terminar sin efectos
```

Reglas de la barrera:

1. Se implementa **antes** que cualquier otra lógica de `W1`, no después.
2. El pipeline de pruebas se crea el sábado 8 y se marca visiblemente para el equipo comercial.
3. La barrera se retira **solo** en la tarea del corte (§47.5), como un paso explícito y registrado.
4. Ningún Deal de cliente entra al sistema antes del viernes 14.

## 47.4 Separación de datos por entorno

```sql
create type payments.payment_environment as enum ('sandbox','live');

alter table payments.paypal_quote_payments
  add column environment payments.payment_environment not null default 'sandbox';

alter table payments.paypal_order_versions
  add column environment payments.payment_environment not null default 'sandbox';

-- La regla 1 Deal = 1 Quote ahora se evalúa dentro de cada entorno
alter table payments.paypal_quote_payments
  drop constraint paypal_quote_payments_hubspot_deal_id_key;

alter table payments.paypal_quote_payments
  add constraint uq_deal_per_environment unique (hubspot_deal_id, environment);
```

Dos guardas derivadas, ambas obligatorias:

* `resolve_payment_link` devuelve `404` si el entorno de la fila no coincide con el entorno en ejecución. Un link de sandbox nunca resuelve en producción.
* La validación pre-capture rechaza con `ENVIRONMENT_MISMATCH` cualquier orden cuyo entorno no sea el vigente. Los identificadores de orden de sandbox no existen en la cuenta principal, así que el intento fallaría igual — pero fallaría con un error opaco de PayPal en lugar de uno propio y trazable.

Las filas de sandbox **no se borran** al pasar a producción: son el registro de qué se probó y con qué resultado.

## 47.5 Corte a la cuenta principal (viernes 14, tarea D6.5)

Lo que cambia es solo configuración. Ninguna línea de lógica se modifica en el corte; si hace falta tocar código, el corte no está listo.

```text
[ ] PAYPAL_ENV = live
[ ] PAYPAL_API_BASE = https://api-m.paypal.com  (sandbox: https://api-m.sandbox.paypal.com)
[ ] PAYPAL_CLIENT_ID y PAYPAL_CLIENT_SECRET de la aplicación Live
[ ] Webhook creado en la cuenta Live, apuntando al endpoint productivo
[ ] PAYPAL_WEBHOOK_ID actualizado con el de Live
[ ] Token de OAuth cacheado invalidado (el de sandbox no sirve y no falla de forma obvia)
[ ] DEV_ALLOWED_PIPELINES vaciado — se retira la barrera de desarrollo
[ ] Verificación de firma probada con un evento real de Live antes de tocar cotizaciones
[ ] W1 todavía DESACTIVADO — se activa recién después del caso 33
```

**El olvido más común es el identificador del webhook.** Es distinto en cada entorno, y su síntoma no es un error visible: PayPal cobra con normalidad y ningún pago se registra, porque la verificación de firma rechaza todos los eventos en silencio. Por eso la verificación con un evento real es un paso propio del checklist y no una comprobación de paso.

Si algo falla en el corte, se revierte cambiando las mismas variables al valor de sandbox. Como `W1` sigue desactivado, ninguna cotización de cliente se vio afectada.

## 47.6 Prueba de humo de USD 1,00 (tarea D6.6)

**Preparación**

1. Se crea un Deal en el pipeline de pruebas, con nombre explícito (`PRUEBA DE HUMO — NO FACTURAR`).
2. Se crea una cotización de un solo ítem por **USD 1,00**.
3. Paga alguien de Inducom con una cuenta o tarjeta propia. Nunca un cliente.

**Caso 33 — el dólar entra**

```text
Publicar la cotización
  → verificar que el link aparece en el Deal
  → abrir el link y confirmar que muestra USD 1,00
  → pagar
  → verificar: customer_payments · paypal_order_versions · paypal_webhook_events
               customer_payment_profiles · paypal_sync_log
  → verificar el estado de pago en el Deal
```

**Caso 34 — el monto cambia (el que importa)**

```text
Con la cotización ya publicada y antes de pagar:
  cambiar el ítem de USD 1,00 a USD 2,00
  → verificar: fingerprint nuevo, versión nueva, orden reconciliada
  → verificar: 0 republicaciones en cascada
  → pagar
  → verificar que se cobró USD 2,00 y nunca USD 1,00
```

**Qué se hace con el dinero**

La comisión de PayPal sobre montos así de bajos se lleva la mayor parte del cobro. Ese es el costo de la prueba, y **conviene darlo por gastado en lugar de reembolsarlo**: el reembolso ejercita un camino que este MVP no implementa (los reembolsos están diferidos a Fase 2), de modo que el evento se registraría pero la base seguiría diciendo que la cotización está pagada. Se cierra con una inconsistencia gratuita a cambio de recuperar dos dólares.

Si aun así se decide reembolsar, se hace desde el panel de PayPal, después de documentar el resultado de los casos 33 y 34, y se deja anotado en `paypal_sync_log` que la inconsistencia es conocida y deliberada.

**Criterio de salida**

`W1` se activa únicamente si los casos 33 y 34 pasan completos. Si alguno falla, se aplica §43: el sistema queda desplegado e inerte, y el dólar cobrado se queda cobrado — el rollback nunca revierte un pago.

## 47.7 Lo que no se migra de sandbox

| Elemento | Qué pasa al cortar |
|---|---|
| Identificadores de orden de PayPal | No existen en Live. Quedan en la base marcados como `sandbox` |
| Perfiles de cliente creados en pruebas | Se conservan marcados; no cuentan para los agregados de producción |
| Deals y cotizaciones de prueba | Se conservan en el pipeline de pruebas, nunca se archivan sin revisar |
| Webhooks recibidos en sandbox | Se conservan como evidencia de las pruebas |
| Credenciales de sandbox | Se conservan en n8n bajo otro nombre: siguen siendo el entorno de todo desarrollo posterior |

**Fase 2 se desarrolla igual: primero sandbox, después corte.** El sandbox no es un andamio que se retira al terminar el MVP; es el entorno permanente de desarrollo.

---

# ANEXO A — VARIABLES DE ENTORNO

```bash
# HubSpot
HS_PORTAL_ID=
HS_PRIVATE_APP_TOKEN=
HS_DEAL_PAYPAL_LINK_PROP=          # ⚠️ obtener el real (P2)
HS_QUOTE_NUMBER_PROP=              # ⚠️ obtener el real (P2)
HS_WEBHOOK_SHARED_SECRET=

# PayPal — un juego completo por entorno (§47)
PAYPAL_ENV=sandbox                 # sandbox durante el desarrollo | live desde el corte
PAYPAL_API_BASE=https://api-m.sandbox.paypal.com   # live: https://api-m.paypal.com
PAYPAL_CLIENT_ID=                  # ⚠️ distinto en sandbox y en live
PAYPAL_CLIENT_SECRET=              # ⚠️ distinto en sandbox y en live
PAYPAL_WEBHOOK_ID=                 # ⚠️ distinto en sandbox y en live — el olvido más común del corte
PAYPAL_BRAND_NAME=Grupo Inducom
PAYPAL_LOCALE=es-EC

# Barrera de desarrollo (§47.3) — se vacía en el corte a producción
DEV_ALLOWED_PIPELINES=             # ids de los pipelines de prueba; aplica solo si PAYPAL_ENV=sandbox

# Comisión (desactivada por R11)
PAYPAL_FEE_ENABLED=false
PAYPAL_FEE_FORMULA_VERSION=
PAYPAL_FEE_PERCENT=
PAYPAL_FEE_FIXED_AMOUNT=
PAYPAL_FEE_MODE=SURCHARGE          # SURCHARGE | GROSS_UP

# Supabase
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=         # solo en n8n
SUPABASE_SCHEMA=payments

# Aplicación
PAYMENT_BASE_URL=https://www.grupo-inducom.com/pago-en-paypal/
PAYMENT_FALLBACK_URL=https://www.grupo-inducom.com/pago-en-paypal/
REPUBLISH_MAX_ATTEMPTS=3
REPUBLISH_TIMEOUT_MINUTES=15
LOCK_TTL_SECONDS=120
ALERT_CHANNEL=
```

# ANEXO B — GLOSARIO

| Término | Definición |
|---|---|
| **Fingerprint** | Hash SHA-256 determinista del contenido económico de la cotización |
| **Snapshot** | Representación normalizada de la cotización en un instante dado |
| **Smart Link** | Link de pago controlado por Inducom, estable, que resuelve a la orden PayPal vigente |
| **Superseded** | Versión de orden reemplazada; nunca capturable |
| **Republicación** | Ciclo despublicar → editar → publicar en HubSpot |
| **Anti-loop** | Conjunto de barreras que impiden que el sistema reaccione infinitamente a sus propios cambios |
| **JIT (Just-In-Time)** | Validación ejecutada justo antes de enviar al cliente a pagar |
| **Correlation ID** | Identificador que hilvana todos los registros de una misma operación |
| **Idempotencia** | Propiedad por la cual repetir una operación no cambia el resultado |
| **Corte** | Paso de las credenciales de sandbox a las de la cuenta principal. Solo cambia configuración, nunca lógica |
| **Prueba de humo** | Cotización real de USD 1,00 pagada de punta a punta en producción, supervisada, antes de activar el sistema |
| **Barrera de desarrollo** | Filtro por pipeline que impide que W1 toque cotizaciones de clientes mientras se desarrolla contra el CRM productivo |
| **Gross-up** | Modalidad de comisión en la que el cliente paga de más para que el comercio reciba el neto íntegro |

---

*Fin del documento. Lo acompañan el diagrama operativo interactivo `FLUJO_PAYPAL_INDUCOM.html` y el cronograma `CRONOGRAMA_PAYPAL_INDUCOM.xlsx`.*
