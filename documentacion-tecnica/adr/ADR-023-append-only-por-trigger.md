# ADR-023 — Inmutabilidad append-only por trigger en la base

- **Estado:** Propuesto
- **Fecha:** 2026-08-26 (decisión tomada al implementarse; registrada el 2026-12-10)
- **Issue:** ENG-57, ENG-126, ENG-87, ENG-164 · registro: [ENG-157](https://linear.app/summercamp-pasantes/issue/ENG-157)
- **Autor:** Juan Cruz García Amadey
- **Aceptado por:** _pendiente — requiere un segundo desarrollador (Sprint 0 §1.7.4)_
- **Relación con otros ADR:** complementa y corrige en parte el ADR-014 (Sprint 0): el append-only no se logra con RLS sino con triggers.

## Contexto

El ADR-014 decidió la cadena de hash y, además, impedir `UPDATE` y `DELETE` con
políticas de RLS. El dueño de las tablas saltea RLS, y el backend se conecta como
dueño: esa política no lo frena. La cadena de hash detecta una alteración, pero
después de que ocurrió.

## Decisión

Las tablas que son registro legal rechazan `UPDATE`, `DELETE` y `TRUNCATE` con
triggers que lanzan `42501`: `clinical_record_entries`, `audit_logs`,
`medipass_access_logs` y, después, `legal_acceptances` (ADR-026) y
`patient_documents` (ENG-164). La única excepción es retirar un documento del
paciente: un `UPDATE` que solo completa `withdrawn_at`, una vez. Las funciones
son `security definer` con `search_path` fijo. En `audit_logs` y
`medipass_access_logs` los triggers van además `ENABLE ALWAYS`.

## Alternativas consideradas

- **Solo RLS (ADR-014).** No alcanza al dueño de la tabla.
- **Solo la cadena de hash.** Detecta, no impide, y no cubre los registros de
  accesos.

## Consecuencias

**Positivas**

- Un bug o un `truncate ... cascade` no pueden borrar la historia clínica ni el
  registro de accesos.

**Negativas**

- En `clinical_record_entries`, `legal_acceptances` y `patient_documents` los
  triggers no son `ENABLE ALWAYS`: un script con
  `session_replication_role = replica` los saltea. En `audit_logs` y
  `medipass_access_logs`, no.
- No frena a quien tenga las credenciales del dueño: puede deshabilitar o borrar
  el trigger. Contra eso están el rol sin privilegios de dueño (ENG-138) y el
  ancla externa (ADR-024).
- Una cuenta con filas en estas tablas no se puede borrar físicamente. La
  supresión (Ley 25.326, art. 16) se atiende anonimizando.
