# ADR-027 — Emails transaccionales con Resend

- **Estado:** Propuesto
- **Fecha:** 2026-10-17 (decisión tomada al implementarse; registrada el 2026-12-10)
- **Issue:** ENG-68 · registro: [ENG-157](https://linear.app/summercamp-pasantes/issue/ENG-157)
- **Autor:** Juan Cruz García Amadey
- **Aceptado por:** _pendiente — requiere un segundo desarrollador (Sprint 0 §1.7.4)_
- **Relación con otros ADR:** no reemplaza ningún ADR del Sprint 0.

## Contexto

ENG-68 pide mail de confirmación y recordatorios a 24 h y 1 h del turno. El
backend no tenía proveedor de email transaccional.

## Decisión

Resend, por su API HTTP con `fetch` y sin SDK. Cada envío lleva
`Idempotency-Key` y se reclama antes en `notifications`, con unicidad
`(appointment_id, type, channel)`. Sin `RESEND_API_KEY` o `EMAIL_FROM` el
servicio queda apagado.

> **Estado en producción (diciembre 2026):** hoy el servicio está **apagado** en
> producción: faltan las variables y un dominio verificado en Resend, así que no
> sale ningún mail (ni la confirmación, ni los recordatorios de 24 h y 1 h, ni el
> pedido de reseña). Se sigue en [ENG-262](https://linear.app/summercamp-pasantes/issue/ENG-262).

## Alternativas consideradas

- **SDK de Resend.** Se descartó: es un solo endpoint y evita una dependencia.
- No quedó registrada una comparación con otros proveedores.

## Consecuencias

**Positivas**

- Sin dependencia nueva, y los entornos sin clave no mandan mails reales.

**Negativas**

- Sin un dominio verificado, solo entrega a la casilla dueña de la cuenta.
- Un tercero recibe el email del paciente y los datos del turno.
