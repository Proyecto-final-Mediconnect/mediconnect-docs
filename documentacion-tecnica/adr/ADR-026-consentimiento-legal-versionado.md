# ADR-026 — Consentimiento legal versionado y append-only

- **Estado:** Propuesto
- **Fecha:** 2026-10-13 (decisión tomada al implementarse; registrada el 2026-12-10)
- **Issue:** ENG-140 (mobile: ENG-143) · registro: [ENG-157](https://linear.app/summercamp-pasantes/issue/ENG-157)
- **Autor:** Juan Cruz García Amadey
- **Aceptado por:** _pendiente — requiere un segundo desarrollador (Sprint 0 §1.7.4)_
- **Relación con otros ADR:** complementa el ADR-007 (Sprint 0): suma una condición de acceso a las rutas autenticadas. Usa el mecanismo del ADR-023.

## Contexto

Los datos de salud son datos sensibles (Ley 25.326, arts. 2 y 7): tratarlos exige
consentimiento expreso e informado, y hay que poder probarlo.

## Decisión

- Tabla `legal_acceptances`: una fila por perfil y versión, con fecha, canal
  (`REGISTER` o `REACCEPT`), IP y user-agent. Append-only.
- `LegalAcceptedGuard` responde 403 `LEGAL_NOT_ACCEPTED` en toda ruta autenticada
  sin aceptación de la versión vigente, salvo las marcadas `@SkipLegal()`.
- La exigencia se activa con `LEGAL_ENFORCEMENT`, para no bloquear usuarios
  mientras web y mobile se despliegan por separado.

## Alternativas consideradas

- **Guardar la aceptación al confirmar el email o en el primer login**, para no
  dejar filas indelebles de cuentas sin usar. Se planteó en la revisión y quedó
  sin decidir.
- **Exigir el consentimiento sin flag.** Rompe en cualquier orden de deploy.

## Consecuencias

**Positivas**

- Se puede demostrar quién aceptó qué texto, cuándo y desde dónde.

**Negativas**

- Una cuenta con aceptación no se borra: se anonimiza y la fila se conserva.
- Cambiar los textos obliga a subir la versión en backend, web y mobile (con un
  build nuevo de la app): el backend exige la versión vigente, así que un build
  viejo no puede registrar pacientes ni reaceptar.
- Mientras el flag esté apagado, el consentimiento se registra pero no se exige.
