# ADR-025 — Sesión mobile con tokens en el body; la web sigue con cookies

- **Estado:** Propuesto
- **Fecha:** 2026-09-25 (decisión tomada al implementarse; registrada el 2026-12-10)
- **Issue:** ENG-114 · registro: [ENG-157](https://linear.app/summercamp-pasantes/issue/ENG-157)
- **Autor:** Juan Cruz García Amadey
- **Aceptado por:** _pendiente — requiere un segundo desarrollador (Sprint 0 §1.7.4)_
- **Relación con otros ADR:** amplía el ADR-007 (Sprint 0). Detalle operativo en `mediconnect-backend/docs/security/mobile-session.md`.

## Contexto

La web guarda la sesión en cookies httpOnly y el JavaScript nunca ve los tokens.
React Native no tiene un almacén de cookies que la app controle y que el sistema
cifre. El lugar seguro es Keychain o Keystore (`expo-secure-store`), y para
guardarlos ahí la app tiene que recibir los tokens.

## Decisión

Rutas aparte, `POST /auth/mobile/login` y `POST /auth/mobile/refresh`, que
devuelven los tokens en el body y no leen ni escriben cookies. La app los manda
como `Authorization: Bearer`. Con verificación en dos pasos (ENG-88), el login
no entrega el refresh token, solo un `mfaToken`; la sesión la devuelve
`POST /auth/mobile/mfa/verify`.

## Alternativas consideradas

- **Un flag o header en `/auth/login`.** Cualquiera puede mandarlo, y rompe la
  garantía verificada de que en la web los tokens no llegan al body.
- **Reusar las cookies en la app.** No hay almacén controlado ni cifrado.

## Consecuencias

**Positivas**

- El contrato de la web no cambia y una sesión vive en un solo lugar.

**Negativas**

- El logout no revoca el refresh token en Supabase (ni en web ni en mobile).
- El límite de 5 refresh por minuto es por IP, y con CGNAT varios pacientes
  pueden compartirlo.
