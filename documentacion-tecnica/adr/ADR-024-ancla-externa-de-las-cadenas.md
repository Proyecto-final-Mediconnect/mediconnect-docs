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
resumen de GitHub Actions, junto con la cantidad de pacientes y de entradas. Se
guarda también en `integrity_checks.details`, dentro de la base: la corrida
siguiente compara contra esa copia, que no es el ancla. Ningún proceso lee lo
publicado en Slack ni en Actions: contrastarlo es manual.

Alerta si la raíz cambia sin que suba el total de entradas. No se ancla una
corrida con inconsistencias.

## Alternativas consideradas

- **Transacción en un blockchain o timestamping legal** (mitigación que sugería
  el ADR-014) y **repositorio git aparte con rama protegida**. Son anclas más
  fuertes; no hacen falta para el MVP.
- **Publicar un hash por paciente.** Ilegible a escala: nadie lo miraría.

## Consecuencias

**Positivas**

- Queda una copia de la raíz fuera de la base, contra la que se puede comparar a
  mano.
- La alerta automática detecta una reescritura que no toque la copia guardada en
  `integrity_checks`.

**Negativas**

- Quien pueda escribir en Supabase puede reescribir una cadena, su snapshot y la
  fila de `integrity_checks`, y la corrida da `OK`. La copia externa permite
  detectarlo solo comparando a mano, y solo entre semanas sin entradas nuevas:
  si las hubo, la raíz cambia legítimamente y, como se publica solo la raíz, no
  se puede distinguir.
- Ancla débil: un administrador de Slack puede borrar mensajes, y Slack gratuito
  y los logs de Actions retienen 90 días.
