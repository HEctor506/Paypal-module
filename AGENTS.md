# AGENTS.md — Proyecto PayPal x HubSpot x n8n x Supabase (Grupo Inducom)

> Este archivo es el resumen portable de todas las sesiones de trabajo sobre este proyecto.
> Sirve para retomar el proyecto en otra computadora / otra sesión de Claude sin perder contexto.
> El documento normativo completo es `PLAN_MAESTRO_PAYPAL_HUBSPOT_INDUCOM.md` (4184 líneas, 47 secciones) — este archivo es un mapa de qué se hizo, qué se decidió y qué falta, no un reemplazo del plan.

## Archivos del proyecto

| Archivo | Qué es |
|---|---|
| `PLAN_MAESTRO_PAYPAL_HUBSPOT_INDUCOM.md` | Documento normativo completo (47 secciones). Fuente de verdad de reglas de negocio, arquitectura, SQL, pseudocódigo. |
| `FLUJO_PAYPAL_INDUCOM.html` | Diagrama operativo interactivo complementario. |
| `CRONOGRAMA_PAYPAL_INDUCOM.xlsx` | Cronograma día a día con horas y dependencias. |
| `Apuntes Paypal.txt` | Internal names reales de las propiedades del Deal en HubSpot (ya verificadas contra el portal). |
| `CLAUDE.md` | Log narrativo de la sesión de revisión del plan (más informal que este archivo). |
| `AGENTS.md` | Este archivo. |

## ⚠️ Discrepancia de fecha sin resolver

El plan fija el cierre del MVP el **viernes 14 de agosto de 2026**, con cronograma día a día (§39.1). Durante la sesión hubo inconsistencia entre "miércoles 11" (dicho por el usuario / `CLAUDE.md`) y la fecha real del sistema (jueves 13 de agosto). Según la tabla oficial del plan:

| Fecha | Día | Entregable |
|---|---|---|
| 8 ago | Sábado | Infra + Supabase desplegado |
| 10 ago | Lunes | W1 + motor económico + fingerprints |
| 11 ago | Martes | PayPal Orders + Smart Link |
| 12 ago | Miércoles | Ciclo de publicación + anti-loop + **Go/No-Go** |
| 13 ago | Jueves | Captura, webhooks, persistencia |
| 14 ago | Viernes | QA + corte a producción + go-live |

**Acción pendiente**: confirmar la fecha real actual y recalcular cuánto margen queda antes de decidir si se sigue por la ruta de automatización completa o se activa el plan de contingencia del §39.4 (salir a producción en modo manual, sin ciclo automático).

## Decisión de arquitectura clave (desviación autorizada del plan original)

El plan asume que **toda** la lógica de W1 (`HUBSPOT_QUOTE_PAYPAL_SYNC`) vive en un nodo Code de n8n. El usuario tiene autorización para partir esa responsabilidad así:

```
HubSpot (webhook de suscripción, app privada via HubSpot CLI)
        │
        ▼
Función serverless en el proyecto de HubSpot CLI   ← "W1 front-end"
  - Gate de hs_status (§7.2)
  - Fetch de Quote/Deal/Company/Contact/Line Items (§11.2)
  - Motor económico calculateInducomQuoteFinancials (§11.3)
  - Validación cruzada TOTAL_MISMATCH (§11.4)
  - Snapshot normalizado (§11.5)
  - Fingerprints payment/metadata (§12)
        │
        │ HTTP POST (no al revés)
        ▼
n8n — webhook "fase1"                              ← "W1 back-end" + W2, W3...
  - claim_quote_for_processing (lock, §10.7)
  - SELECT del registro existente en Supabase
  - decideAction (§19.3, máquina de estados §13)
  - Switch → ramas de actualización en Supabase
  - (pendiente) disparo a W2/W3 para todo lo que toca PayPal
```

**Regla acordada** para no violar "una sola implementación, no se duplica" (§11.3): si algún workflow de n8n necesita el mismo cálculo económico más adelante, debe llamar a la lógica de la CLI vía HTTP, nunca reimplementarla.

El webhook de suscripción de HubSpot (§6.6, Opción B — app privada) apunta **directo a la función de la CLI**, no a n8n.

## Estado real de avance (última sesión registrada)

Estimado: **~10-15%** del proyecto total.

### Hecho

- **§6.3** — Las 10 propiedades del Deal ya existen en HubSpot. Internal names reales (en `Apuntes Paypal.txt`):
  `paid_link_paypal`, `estado_pago_paypal`, `paypal_order_id`, `paypal_capture_id`, `monto_paypal`, `comision_paypal`, `fecha_de_pago_paypal`, `ultima_sincronizacion_paypal`, `version_paypal`, `ultimo_error_paypal`.
- **§6.4** — Automatización nativa (via HubSpot CLI) que asigna el link fallback (`https://www.grupo-inducom.com/pago-en-paypal/`) al crear el Deal.
- **§6.5** — Plantilla HubL de la firma de cotización editada, lee `DEAL.paid_link_paypal`:
  ```jinja
  {% set paypal_link = DEAL.paid_link_paypal %}
  {% if paypal_link %}
    <p style="margin: 0 0 5px 0;"><strong>También puedes pagar aquí</strong></p>
    <a href="{{ paypal_link }}" target="_blank">
      <img src="https://no-cache.hubspot.com/cta/default/23373233/interactive-138181575948.png"
           alt="Pagar con PayPal" style="max-width: 180px;">
    </a>
  {% endif %}
  ```
  Estilo pedido por el usuario: sin comparar contra el link genérico, solo chequea que no esté vacío.
- **§6.6 (Opción B)** — App privada armada con HubSpot CLI, con webhook subscription sobre `quote.propertyChange` de `hs_status`, apuntando a la función serverless propia.
- **§7.2 + §11.2 + §11.3 + §11.4 + §11.5 + §12** — Implementados en la función serverless de la CLI (`processQuoteStatusChangePaypal`). Ver bloque de código completo más abajo.
- **§8-10 Supabase** — Esquema `payments` desplegado completo: 6 tablas (`paypal_quote_payments`, `paypal_order_versions`, `paypal_payment_events`, `customer_payment_profiles`, `customer_payments`, `paypal_sync_log`) + 3 RPC (`claim_quote_for_processing`, `register_payment`, `resolve_payment_link`) corriendo y probadas con datos mock.
- **§13 (parcial)** — Workflow de n8n armado (webhook `fase1` recibiendo el POST de la CLI, lock, SELECT, `decideAction`, Switch, updates). Tiene bugs pendientes de corregir (ver sección de bugs abajo).

### Pendiente (no iniciado)

- §14 PayPal Orders (OAuth2, Create/GET/PATCH, matriz de reconciliación).
- §15 Comisión PayPal (bloqueada por R11 — sin fórmula de negocio aprobada).
- §16-19 Cambio de link, despublicación, republicación, anti-loop (4 barreras).
- §20 Smart Payment Link + resolutor (W4).
- §21 Captura validada server-side.
- §22 Webhooks de PayPal + verificación de firma.
- §23 Payment completed + actualización de HubSpot.
- §24-25 Base de clientes + preparación Portal (Fase 3, fuera de MVP).
- §27-28 Idempotencia completa en los 4 niveles + concurrencia.
- §29-31 Seguridad, RLS (aplicado ya en el esquema, falta auditar políticas), logging con `correlation_id` (el CLI ya lo genera, falta propagarlo en el payload a n8n — ver nota abajo).
- §38 QA completo (24 casos obligatorios).
- §42-43 Deployment checklist y plan de rollback.

## Código ya escrito — proyecto HubSpot CLI (función serverless)

Vive en el proyecto de HubSpot CLI del usuario, no en este repo. Reproducido acá para poder reconstruirlo en otra máquina si hace falta.

```javascript
/**
 * LÓGICA 3: QUOTE STATUS CHANGE - PAYPAL DOORWAY AKA. WF1 (front-end en la CLI)
 */

const round2 = (n) => Math.round((Number(n) + Number.EPSILON) * 100) / 100;

// --- Fetch a HubSpot (§11.2) ---
const getQuote = async (quoteId) => hubspotRequest(
  `/crm/v3/objects/quotes/${quoteId}?properties=${QUOTE_PROPERTIES.join(",")}&archived=false`,
  { method: "GET" }
);

const getDealAssociationForQuote = async (quoteId) => hubspotRequest(
  `/crm/v3/objects/quotes/${quoteId}/associations/deals`, { method: "GET" }
);

const getDealProperties = async (dealId) => hubspotRequest(
  `/crm/v3/objects/deals/${dealId}?properties=${DEAL_PROPERTIES.join(",")}`, { method: "GET" }
);

const getCompanyAssociationForDeal = async (dealId) => hubspotRequest(
  `/crm/v3/objects/deals/${dealId}/associations/companies`, { method: "GET" }
);

const getContactAssociationForDeal = async (dealId) => hubspotRequest(
  `/crm/v3/objects/deals/${dealId}/associations/contacts`, { method: "GET" }
);

const getLineItemAssociationToQuote = async (quoteId) => hubspotRequest(
  `/crm/v4/objects/quotes/${quoteId}/associations/line_items`, { method: "GET" }
);

const readBatchOfLineItems = async (lineItemIds) => hubspotRequest(
  `/crm/v3/objects/line_items/batch/read`,
  { method: "POST", body: JSON.stringify({
      inputs: (lineItemIds || []).map((id) => ({ id })),
      properties: LINE_ITEM_PROPERTIES, propertiesWithHistory: [] }) }
);

// --- Motor económico (§11.3) ---
// ⚠️ PENDIENTE CONFIRMAR: orden real de descuento vs impuesto y redondeo contra
// la plantilla real de Inducom (§46-P1). Implementado con la lógica genérica del plan.
const calculateInducomQuoteFinancials = (lineItems, quoteProps) => {
  let subtotal = 0, discount = 0, tax = 0;
  for (const li of lineItems) {
    const qty = Number(li.quantity ?? 0);
    const unitPrice = Number(li.price ?? 0);
    const gross = round2(qty * unitPrice);
    const lineDiscount = li.hs_discount_percentage
      ? round2(gross * Number(li.hs_discount_percentage) / 100)
      : round2(Number(li.discount ?? 0));
    const net = round2(gross - lineDiscount);
    const lineTax = li.hs_tax_rate
      ? round2(net * Number(li.hs_tax_rate) / 100)
      : round2(Number(li.tax ?? 0));
    subtotal += gross; discount += lineDiscount; tax += lineTax;
  }
  subtotal = round2(subtotal); discount = round2(discount); tax = round2(tax);
  const total = round2(subtotal - discount + tax);
  return { subtotal, discount, tax, total, currency: quoteProps.hs_currency || "USD" };
};

// --- Snapshot normalizado (§11.5) ---
const buildNormalizedSnapshot = ({ quote, dealId, computed, lineItems, companies, contacts }) => ({
  schema_version: 1,
  quote: {
    quote_number: quote.properties.hs_quote_number,
    hubspot_quote_id: quote.id,
    hubspot_deal_id: dealId,
    currency: computed.currency,
    expiration_date: quote.properties.hs_expiration_date || null,
  },
  economics: {
    subtotal: computed.subtotal, discount: computed.discount, tax: computed.tax, total: computed.total,
    paypal_fee: 0, // R11: fijo en 0 mientras PAYPAL_FEE_ENABLED = false
    paypal_total: computed.total, fee_formula_version: null,
  },
  line_items: lineItems.map((li) => {
    const props = li.properties || {};
    const quantity = Number(props.quantity ?? 0);
    const unitPrice = Number(props.price ?? 0);
    const gross = round2(quantity * unitPrice);
    const discount = props.hs_discount_percentage
      ? round2((gross * Number(props.hs_discount_percentage)) / 100)
      : round2(Number(props.discount ?? 0));
    const net = round2(gross - discount);
    const tax = props.hs_tax_rate
      ? round2((net * Number(props.hs_tax_rate)) / 100)
      : round2(Number(props.tax ?? 0));
    return { sku: props.hs_sku || null, name: props.name, quantity, unit_price: unitPrice,
             discount, tax, line_total: round2(net + tax) };
  }).sort((a, b) => (a.sku + a.name).localeCompare(b.sku + b.name)),
  metadata: {
    company_id: companies[0]?.id || null, company_name: companies[0]?.properties?.name || null,
    tax_id: companies[0]?.properties?.tax_id || null, contact_id: contacts[0]?.id || null,
    contact_name: contacts[0]?.properties?.firstname || null, email: contacts[0]?.properties?.email || null,
    phone: contacts[0]?.properties?.phone || null, country: contacts[0]?.properties?.country || "EC",
  },
  captured_at: new Date().toISOString(),
});

// --- Fingerprints (§12) ---
const crypto = require("crypto");

const stableStringify = (value) => {
  if (Array.isArray(value)) return "[" + value.map(stableStringify).join(",") + "]";
  if (value && typeof value === "object") {
    return "{" + Object.keys(value).sort()
      .map((k) => JSON.stringify(k) + ":" + stableStringify(value[k])).join(",") + "}";
  }
  return JSON.stringify(value);
};

const paymentFingerprint = (snapshot) => {
  const payload = {
    currency: snapshot.quote.currency, subtotal: snapshot.economics.subtotal,
    discount: snapshot.economics.discount, tax: snapshot.economics.tax, total: snapshot.economics.total,
    paypal_fee: snapshot.economics.paypal_fee, paypal_total: snapshot.economics.paypal_total,
    fee_formula_version: snapshot.economics.fee_formula_version, items: snapshot.line_items,
  };
  return crypto.createHash("sha256").update(stableStringify(payload)).digest("hex");
};

const metadataFingerprint = (snapshot) =>
  crypto.createHash("sha256").update(stableStringify(snapshot.metadata)).digest("hex");

// --- Notificar a n8n (fase 1) ---
const notifyN8nFase1 = async (payload) => {
  const response = await fetch(N8N_FASE1_WEBHOOK_URL, {
    method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify(payload),
  });
  const text = await response.text();
  return { ok: response.ok, statusCode: response.status, body: text || null };
};

// --- Orquestador principal ---
const processQuoteStatusChangePaypal = async (quoteId) => {
  const result = {
    module: "logic_3_quote_status_change_paypal", quoteId, dealId: null, status: "pending",
    hs_status: null, hs_quote_number: null, hs_quote_link: null, deal: null, companies: [],
    contacts: [], lineItems: [], financials: null, snapshot: null, paymentFingerprint: null,
    metadataFingerprint: null, n8nNotification: null, newPaidLinkPaypal: null, sync_status: null,
    last_error_code: null, action: null,
  };

  const quote = await getQuote(quoteId);
  if (!quote) { result.status = "skipped_quote_not_found"; result.action = "no_change"; return result; }

  const quoteStatus = quote?.properties?.hs_status || null;
  const quoteLink = quote?.properties?.hs_quote_link || null;
  const quoteNumber = quote?.properties?.hs_quote_number || null;
  result.hs_status = quoteStatus; result.hs_quote_number = quoteNumber; result.hs_quote_link = quoteLink;

  if (!quoteStatus) { result.status = "skipped_no_quote_status"; result.action = "no_change"; return result; }

  // Puerta hs_status (§7.2) — filtrada acá, n8n nunca recibe quotes no publicadas
  if (String(quoteStatus) !== HS_STATUS.APPROVAL_NOT_NEEDED) {
    result.status = "skipped_quote_is_approval_not_needed";
    result.action = "no_change";
    return result; // TODO: upsert de solo-estado en Supabase cuando exista ese hook desde la CLI
  }

  const dealAssociation = await getDealAssociationForQuote(quoteId);
  const dealId = dealAssociation?.results?.[0]?.id || null;
  if (!dealId) { result.status = "skipped_no_deal_associated"; result.action = "no_change"; return result; }
  result.dealId = dealId;

  const [deal, companyAssociation, contactAssociation, lineItemAssociations] = await Promise.all([
    getDealProperties(dealId), getCompanyAssociationForDeal(dealId),
    getContactAssociationForDeal(dealId), getLineItemAssociationToQuote(quoteId),
  ]);

  const lineItemIds = (lineItemAssociations?.results || []).map((a) => a?.toObjectId).filter(Boolean);
  const lineItemsBatch = lineItemIds.length ? await readBatchOfLineItems(lineItemIds) : { results: [] };

  result.deal = deal || null;
  result.companies = companyAssociation?.results || [];
  result.contacts = contactAssociation?.results || [];
  result.lineItems = lineItemsBatch?.results || [];

  const computed = calculateInducomQuoteFinancials(result.lineItems, quote.properties);
  result.financials = computed;

  // Validación cruzada (§11.4) — corta acá si no coincide, sin retry automático
  const hubspotTotal = Number(quote.properties.hs_quote_amount ?? 0);
  if (Math.abs(computed.total - hubspotTotal) > 0.01) {
    result.status = "error"; result.sync_status = "ERROR";
    result.last_error_code = "TOTAL_MISMATCH"; result.action = "no_change";
    return result;
  }

  const snapshot = buildNormalizedSnapshot({
    quote, dealId, computed, lineItems: result.lineItems,
    companies: result.companies, contacts: result.contacts,
  });
  result.snapshot = snapshot;
  result.paymentFingerprint = paymentFingerprint(snapshot);
  result.metadataFingerprint = metadataFingerprint(snapshot);

  // PENDIENTE: agregar correlation_id (§31.1) — todavía no está en el payload real:
  // const correlationId = `quote:${quoteNumber}:incoming`;
  // result.correlationId = correlationId;
  // y sumarlo dentro del objeto que recibe notifyN8nFase1 como `correlation_id: correlationId`.

  try {
    result.n8nNotification = await notifyN8nFase1({
      quoteId, dealId, hs_status: quoteStatus, hs_quote_number: quoteNumber, hs_quote_link: quoteLink,
      deal: result.deal, companies: result.companies, contacts: result.contacts, lineItems: result.lineItems,
      financials: computed, snapshot, paymentFingerprint: result.paymentFingerprint,
      metadataFingerprint: result.metadataFingerprint,
    });
  } catch (error) {
    result.n8nNotification = { ok: false, error: error.message || "Unexpected error notifying n8n." };
  }

  result.newPaidLinkPaypal = LINK_FALLBACK_PAYPAL_DEAL;
  result.sync_status = "OK";
  result.status = "completed";
  return result;
};
```

**Nota**: el `correlation_id` (§31.1) se discutió pero, según el último payload real visto en sesión, todavía no está incorporado — queda pendiente agregarlo antes de seguir construyendo trazabilidad en n8n.

## Payload real que llega a n8n (ejemplo de producción/sandbox)

```json
{
  "quoteId": "42105572389",
  "dealId": "63836973581",
  "hs_status": "APPROVAL_NOT_NEEDED",
  "hs_quote_number": "20260813-173133139",
  "hs_quote_link": null,
  "deal": { "id": "63836973581", "properties": {
    "paid_link_paypal": "https://www.grupo-inducom.com/pago-en-paypal/",
    "estado_pago_paypal": null, "paypal_order_id": null, "paypal_capture_id": null,
    "monto_paypal": null, "comision_paypal": null, "fecha_de_pago_paypal": null,
    "ultimo_error_paypal": null, "version_paypal": null, "..." : "..." } },
  "companies": [{ "id": "45470786843", "type": "deal_to_company" }],
  "contacts": [{ "id": "194432371212", "type": "deal_to_contact" }],
  "lineItems": [ { "id": "57935017501", "properties": { "hs_sku": "BO-RAEVU07590520-1", "price": "182.470", "quantity": "1", "...": "..." } } ],
  "financials": { "subtotal": 839.47, "discount": 0, "tax": 0, "total": 839.47, "currency": "USD" },
  "snapshot": { "schema_version": 1, "quote": { "...": "..." }, "economics": { "...": "..." }, "line_items": [ "..." ], "metadata": { "...": "..." }, "captured_at": "2026-08-13T21:40:50.333Z" },
  "paymentFingerprint": "2e85584998dbd0d727729a7527aa828cd4d4e7831043d5cf1a6729f03d9a162c",
  "metadataFingerprint": "9179f0848e87cdcd93dc0b829e1f32ff90e6168a937bec7576209d65b435058f"
}
```

Nota importante detectada en sesión: `hs_quote_link` llegó `null` con la quote ya en `APPROVAL_NOT_NEEDED` — puede ser normal (publicación reciente, §7.3 dice que la URL pública puede tardar en poblarse) pero hay que vigilarlo si más adelante se necesita ese link.

## Supabase — mock data para pruebas

Script completo en el scratchpad de la sesión (no en este repo): inserts para las 6 tablas + pruebas de las 3 RPC, usando la quote real `20260813-173133139` / deal `63836973581` / `quote_payment_id = 822ecebe-dff6-406e-84ec-973dcb6736ee`. Si se pierde, se puede regenerar pidiéndole a Claude "dame mock data para las tablas de payments.*, usando esta quote real: [...]".

Resultado de pruebas ya confirmado en sesión:
- `claim_quote_for_processing('42105572389')` → primera llamada `claimed: true`; segunda llamada (antes de 120s) → `claimed: false` (anti-concurrencia funcionando).

## n8n — workflow "fase1" (estado actual y bugs detectados)

Estructura de nodos ya armada:

```
Webhook (path: fase1)
  → Postgres: claim_quote_for_processing($1 = quoteId)
  → IF: claimed === false
      TRUE  → NoOp (CONCURRENT_SKIP)
      FALSE → Postgres: SELECT paypal_quote_payments WHERE hubspot_quote_id = $1
                → Code: decideAction (implementa §19.3 completo)
                  → Switch (9 ramas, una por valor de decideAction)
                      END_NOT_PUBLISHED / END_ALREADY_PAID / NO_ACTION_REQUIRED → Postgres UPDATE (hs_status, last_sync_at) → Liberar lock
                      UPDATE_METADATA_ONLY → Postgres UPDATE (metadata_fingerprint, quote_snapshot) → Liberar lock
                      ERROR_LOOP_DETECTED → Postgres UPDATE (sync_status=ERROR) → Liberar lock
                      CREATE_NEW / RECONCILE_PAYPAL / REPAIR_LINK / CONFIRM_REPUBLISH → NoOp placeholder (TODO §14)
```

### Bugs confirmados pendientes de corregir (detectados en revisión de sesión, NO corregidos todavía en n8n)

1. **Parámetros de query faltantes**: los nodos Postgres `Execute a SQL query2`, `Execute a SQL query3`, `Execute a SQL query4` y las 3 `Liberar el lock*` tienen `options: {}` — sin `queryReplacement` — a pesar de que sus queries usan `$1`/`$2`/`$3`. Van a fallar en ejecución. Hay que setear:
   - `query2`: `={{ [$json.body.hs_status, $json.body.quoteId] }}`
   - `query3`: `={{ $json.body.quoteId }}`
   - `query4`: `={{ [$json.body.metadataFingerprint, JSON.stringify($json.body.snapshot), $json.body.quoteId] }}`
   - Las 3 de liberar lock: ver punto 3.

2. **Espacios finales en 4 reglas del Switch** que rompen el matching: `"END_NOT_PUBLISHED "`, `"END_ALREADY_PAID "`, `"NO_ACTION_REQUIRED "`, `"CONFIRM_REPUBLISH "` (con espacio) nunca van a igualar los strings exactos que devuelve `decideAction` (sin espacio). Esos 4 casos se pierden silenciosamente — sin error visible, sin liberar el lock, y `CONFIRM_REPUBLISH` en particular nunca resetea el contador anti-loop (§19.5). Sacar el espacio final de las 4.

3. **Referencia rota en `Liberar el lock*`**: están conectados después de un UPDATE sin `RETURNING`, así que `$json.body.quoteId` ya no existe en ese punto de la cadena (el UPDATE no pasa el body original). Corregir a `={{ $('decideAction').item.json.body.quoteId }}`, o agregar `returning hubspot_quote_id;` a los UPDATE previos.

**Ninguno de estos 3 bugs está corregido todavía** — quedaron identificados en la última sesión, pendientes de aplicar en n8n.

## Reglas de negocio que no se pueden perder de vista (R1-R15, resumen)

- R1-R6: Supabase=DB, n8n=orquestador, HubSpot=CRM, PayPal=proveedor, 1 Deal=1 Quote, publicada=`hs_status==APPROVAL_NOT_NEEDED`.
- R8: nunca confiar en el payload del webhook más allá del ID — siempre re-consultar (ya implementado en la CLI).
- R11: comisión PayPal apagada (`paypal_fee: 0` fijo) hasta que exista fórmula de negocio aprobada — **decisión de negocio abierta, no técnica**.
- R14: el historial de versiones de órdenes nunca se borra ni se sobrescribe.
- R15: la captura del pago solo ocurre server-side.

## decideAction — las 9 salidas posibles (§19.3)

`END_NOT_PUBLISHED`, `END_ALREADY_PAID`, `CREATE_NEW`, `ERROR_LOOP_DETECTED`, `CONFIRM_REPUBLISH`, `NO_ACTION_REQUIRED`, `UPDATE_METADATA_ONLY`, `RECONCILE_PAYPAL`, `REPAIR_LINK`. Implementado tal cual el pseudocódigo del plan, tanto en el Code node de n8n como documentado arriba.

## Próximo paso inmediato

1. Corregir los 3 bugs de n8n listados arriba.
2. Agregar `correlation_id` al payload de la CLI (pendiente, no bloqueante).
3. Empezar §14 (PayPal Orders: OAuth2 + Create/GET/PATCH) — es lo que activa las ramas `CREATE_NEW`, `RECONCILE_PAYPAL`, `REPAIR_LINK`, `CONFIRM_REPUBLISH` que hoy son placeholders.
4. Confirmar la fecha real y recalcular el cronograma restante contra §39.

## Preferencias de trabajo del usuario (para cualquier sesión futura)

- Respuestas breves y directas para preguntas puntuales (%, significado de un atributo, sí/no).
- No agregar condicionales innecesarias en código de plantilla — solo lo mínimo necesario.
- Prefiere que se lo guíe nodo por nodo / paso a paso cuando se trata de armar algo en n8n o HubSpot CLI, con el código ya listo para copiar/pegar.
- Usa nodo **Postgres** de n8n (conexión directa, no HTTP+REST/RPC) para hablar con Supabase.
- Trabaja el código de la función serverless en **otra sesión de Claude** (otro proyecto), distinta a la que tiene abierto este plan maestro — esta sesión actúa como referencia normativa antes de pedirle a la otra instancia que codifique.
