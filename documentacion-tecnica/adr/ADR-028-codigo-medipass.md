# ADR-028 — Formato y uso del código MediPass

- **Estado:** Propuesto
- **Fecha:** 2026-10-20 (decisión tomada al implementarse; registrada el 2026-12-10)
- **Issue:** ENG-72, ENG-73 (spike ENG-105, ratificación ENG-137, endurecimiento ENG-170) · registro: [ENG-157](https://linear.app/summercamp-pasantes/issue/ENG-157)
- **Autor:** Juan Cruz García Amadey
- **Aceptado por:** _pendiente — requiere un segundo desarrollador (Sprint 0 §1.7.4)_
- **Relación con otros ADR:** **reemplaza** la definición de "Código MediPass" del glosario del Sprint 0 (§6.1): "código numérico de un solo uso".

## Contexto

El MediPass es el único lugar que entrega datos de salud sin sesión: la
autorización es el código. Se usa en urgencias, y a veces se dicta por teléfono.

## Decisión

- 8 caracteres de un alfabeto de 28, sin vocales ni caracteres ambiguos
  (≈38 bits, contra ≈20 de un numérico de 6 dígitos), generado con `randomInt`.
- Vence a los 5 minutos.
- **No es de un solo uso** (decisión D7, ratificada el 04/11/2026): cada canje
  abre su propia sesión de 30 minutos, revocable por separado.
- `code` es único, y el canje tiene límite por IP y un techo global de 120 por
  minuto.

La tarjeta de emergencia (ENG-176) es un mecanismo aparte, descripto en el spike.

## Alternativas consideradas

- **Numérico de un solo uso** (Sprint 0). Más fácil de adivinar; y un solo uso
  deja afuera al médico que recarga la página o a la segunda persona de la
  guardia.
- **Código de 10 caracteres.** Rompe el contrato con web y mobile.
- **Guardar el hash del código.** El backend tiene que poder mostrarlo al
  paciente.

## Consecuencias

**Positivas**

- Se puede cortar un acceso sin cortar los demás, y cada canje queda registrado.

**Negativas**

- Un QR fotografiado sirve hasta que vence.
- El consultante no está autenticado: nombre y matrícula son declarados.
- Un volcado de la base expone los códigos vigentes.
- El techo global permite, con abuso deliberado, bloquear canjes nuevos.
