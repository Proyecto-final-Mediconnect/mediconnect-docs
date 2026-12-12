# ADR-024 — Ancla externa semanal del hash de cabeza

- **Estado:** Propuesto
- **Fecha:** 2026-09-07 (decisión tomada al implementarse; registrada el 2026-12-10)
- **Issue:** ENG-123 (recomendado por el spike ENG-45) · registro: [ENG-157](https://linear.app/summercamp-pasantes/issue/ENG-157)
- **Autor:** Juan Cruz García Amadey
- **Aceptado por:** _pendiente — requiere un segundo desarrollador (Sprint 0 §1.7.4)_
- **Relación con otros ADR:** complementa el ADR-014 (Sprint 0): implementa la mitigación que dejaba pendiente ante un compromiso de la base.

## Contexto

El job de verificación (ENG-85) compara cada cadena contra `chain_head_snapshots`.
Esa tabla vive en la misma base que protege: quien pueda escribir en Supabase
puede cambiar la historia clínica y el snapshot a la vez.

## Decisión

Cada corrida semanal sana calcula una sola raíz SHA-256 sobre las cabezas de
todas las cadenas, ordenadas por `patient_id`, y la publica en Slack y en el
resumen de GitHub Actions. Se guarda también en `integrity_checks.details` para
comparar la corrida siguiente; esa copia no es el ancla.

Alerta si la raíz cambia sin que suba el total de entradas. No se ancla una
corrida con inconsistencias.

## Alternativas consideradas

- **Transacción en un blockchain o timestamping legal** (mitigación que sugería
  el ADR-014) y **repositorio git aparte con rama protegida**. Son anclas más
  fuertes; no hacen falta para el MVP.
- **Publicar un hash por paciente.** Ilegible a escala: nadie lo miraría.

## Consecuencias

**Positivas**

- Para ocultar una alteración hace falta acceso a Supabase, a Slack y al
  historial de Actions.
- La ventana de detección queda acotada a una semana.

**Negativas**

- Ancla débil: un administrador de Slack puede borrar mensajes, y Slack gratuito
  y los logs de Actions retienen 90 días.
