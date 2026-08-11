# CLAUDE.md — Log de sesión: revisión de PLAN_MAESTRO_PAYPAL_HUBSPOT_INDUCOM.md

## Contexto de la sesión

- Fecha: miércoles 11 de agosto de 2026
- Documento de referencia: `PLAN_MAESTRO_PAYPAL_HUBSPOT_INDUCOM.md`
- Ventana del proyecto: sábado 8 de agosto → viernes 14 de agosto de 2026 (MVP)
- Objetivo de la sesión: repasar el plan maestro sección por sección y contrastarlo contra el avance real.

## Recorrido del documento (secciones revisadas)

- §1 Resumen ejecutivo — las 5 decisiones estructurales, hallazgo del Smart Link estable por `quote_number`.
- §2 Contexto (hasta 2.4) — situación actual, problemas, actores, 10 principios rectores.
- §4 Reglas definitivas del negocio (R1–R15) — cerradas, no se reabren durante implementación.
- §5 Arquitectura — componentes, flujos direccionales, tabla de responsabilidad por capa, ambientes DEV/PROD.
- §6 HubSpot — objetos, propiedades de Quote y Deal, plantilla HubL, mecanismo de disparo del evento a n8n.
- §7 `hs_status` — puerta de entrada única (`APPROVAL_NOT_NEEDED`), mecánica real de publicar/despublicar.
- Se verificó contra el documento completo (no solo lo leído hasta el momento): confirmado que son **6 tablas** en Supabase (`create table payments.*`) y **10 workflows de n8n** (§26.2), no 9 — el diagrama de §5.1 omite `PAYPAL_MAINTENANCE_JOB` (W10, cron cada 10 min). §26 es la fuente de verdad para el conteo de workflows, no el diagrama de §5.

## Avance real confirmado por el usuario (a la fecha)

- §6.3 — Propiedades del Deal ya creadas en HubSpot, con internal names reales documentados en `Apuntes Paypal.txt` (`paid_link_paypal`, `estado_pago_paypal`, `paypal_order_id`, `paypal_capture_id`, `monto_paypal`, `comision_paypal`, `fecha_de_pago_paypal`, `ultima_sincronizacion_paypal`, `version_paypal`, `ultimo_error_paypal`).
- §6.4 — Automatización nativa de HubSpot (CLI) que asigna el link fallback al crear el Deal: ya implementada.
- §6.5 — Plantilla HubL de la firma de la cotización, editada para leer `DEAL.paid_link_paypal` con lógica condicional simple: `{% set paypal_link = DEAL.paid_link_paypal %} {% if paypal_link %} ... {% endif %}` (sin comparar contra el link genérico, solo verifica que no esté vacío).
- Estimación de avance total del proyecto: **~8-10%** (todo dentro de §6, la parte más liviana del plan).

## Pendiente grande (no iniciado a la fecha de esta sesión)

- §8-10 Supabase: esquema `payments`, 6 tablas, funciones RPC críticas (`claim_quote_for_processing`, `register_payment`, `resolve_payment_link`), RLS.
- §11 Motor económico único (`calculateInducomQuoteFinancials`) — pendiente confirmar contra la plantilla real de Inducom (orden de descuento vs impuesto, redondeo).
- §20 Smart Payment Link y su resolutor (W4).
- §26 Los 10 workflows de n8n (W1–W10), especialmente W1 (`HUBSPOT_QUOTE_PAYPAL_SYNC`), que es el más complejo.
- Integración PayPal: OAuth2, Orders v2, captura server-side, webhooks + verificación de firma.
- §27 Idempotencia en los 4 niveles.
- QA funcional, de concurrencia, de reconciliación.

## Decisiones / verificaciones aún abiertas (marcadas en el propio plan)

- Confirmar el internal name real de la propiedad de número de cotización (no asumir `hs_quote_number`).
- Prueba empírica pendiente (§7.3): publicar una quote de prueba y cambiar `paid_link_paypal` en el Deal **sin despublicar** la quote, para verificar si la plantilla resuelve el valor dinámicamente. El resultado determina si el ciclo completo de despublicación/republicación es la ruta normal o solo de contingencia.
- Definir si se usa Opción A (workflow nativo HubSpot + Operations Hub Professional) u Opción B (app privada con webhooks firmados) para disparar eventos hacia n8n (§6.6).
- R11: fórmula de comisión PayPal no definida — permanece desactivada (`PAYPAL_FEE_ENABLED = false`) hasta aprobación de negocio.

## Notas de estilo pedidas por el usuario

- Prefiere código de plantilla simple, sin condicionales innecesarias (evitar comparar contra el link genérico; solo chequear que la propiedad no esté vacía).
- Prefiere respuestas breves y directas cuando pregunta datos puntuales (p. ej. porcentaje de avance, significado de un atributo HTML).
