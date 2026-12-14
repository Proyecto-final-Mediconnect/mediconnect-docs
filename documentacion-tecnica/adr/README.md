# ADRs — Architecture Decision Records

Decisiones de arquitectura del proyecto, en formato [MADR](https://adr.github.io/madr/).

## Por qué esta carpeta existe

Los **ADR-001 a ADR-015** se tomaron durante el Sprint 0 y viven dentro del
documento de Google del Sprint 0 (§3.4). El **ADR-016 es el primero versionado
acá**, por dos motivos:

- El Sprint 0 §3.4.6 difirió esa decisión "al ADR-016", sin decir dónde iba a
  escribirse. Un ADR que bloquea trabajo tiene que poder revisarse por Pull
  Request, como cualquier otro cambio.
- Mismo criterio que `documentacion-tecnica/spikes/` (§2.7 del Working
  Agreement): mientras el equipo no tenga Confluence en uso, se versiona acá
  para no perder el trabajo y poder discutirlo en un PR.

Los ADR-001 a ADR-015 **no se migran** en este PR. Si en algún momento se
migran, el orden natural es hacerlo de a uno, cuando alguno haya que tocar.

## Convenciones

- Un archivo por decisión: `ADR-NNN-<tema-en-kebab-case>.md`.
- La numeración continúa la del Sprint 0; el próximo libre es el **ADR-023**.
- **Estados:** `Propuesto` · `Aceptado` · `Rechazado` · `Reemplazado por ADR-NNN`.
  Un ADR nace `Propuesto` y pasa a `Aceptado` cuando se aprueba el PR.
- Sprint 0 §1.7.4: **las decisiones de arquitectura las toman dos
  desarrolladores.** El campo `Aceptado por` deja registro de quién fue el
  segundo; sin eso, el ADR no se mergea.
- Un ADR aceptado **no se edita para cambiar la decisión**: se escribe uno nuevo
  que lo reemplace y se actualiza el estado del viejo.

## Índice

| ADR | Decisión | Estado |
| --- | --- | --- |
| [016](ADR-016-navegacion-mobile.md) | Tecnología de navegación de la app mobile | Aceptado |
| [017](ADR-017-recorte-alcance-mobile.md) | Distribución mobile sin publicación en stores | Aceptado |
| [018](ADR-018-politicas-reprogramacion-cancelacion.md) | Políticas de reprogramación, cancelación y ausencias de turnos pagados | Aceptado |
| [019](ADR-019-modelo-de-cobro.md) | Modelo de cobro: split de MercadoPago, comisión y conciliación | Aceptado |
| [020](ADR-020-arquitectura-ia-cifrado.md) | Arquitectura segura para la IA clínica y el cifrado de datos sensibles | Aceptado |
| [021](ADR-021-validacion-de-matriculas.md) | Validación de la matrícula de los profesionales contra el REFEPS | Aceptado |
| [022](ADR-022-carga-automatica-historia-clinica.md) | Carga automática de la historia clínica: el resumen IPS como documento del paciente | Aceptado |

## ADR del Sprint 0 ampliados o reemplazados

El documento del Sprint 0 es un entregable cerrado (Instancia 2) y no se edita.
Cuando un ADR versionado acá amplía o reemplaza a uno de los ADR-001 a ADR-015,
o a una definición del Sprint 0, la relación queda en esta tabla y en el ADR nuevo.

| Sprint 0 | Qué cambia | ADR |
| --- | --- | --- |
| ADR-003 (Framework mobile, §3.3.3) | Reemplazado parcialmente: solo la distribución. La app no se publica en App Store ni en Google Play, se distribuye como build interno de EAS. La elección de React Native + Expo sigue vigente; se leen juntos. | [017](ADR-017-recorte-alcance-mobile.md) |
| ADR-013 (Pasarela de pagos, §3.3.13) | Ampliado: se mantiene MercadoPago como pasarela; se suman el split con el profesional, la comisión de la plataforma y la conciliación. | [019](ADR-019-modelo-de-cobro.md) |
