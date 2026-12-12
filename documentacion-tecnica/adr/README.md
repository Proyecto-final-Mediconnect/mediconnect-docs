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
- La numeración continúa la del Sprint 0; el próximo libre es el **ADR-030**.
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
| [016](ADR-016-navegacion-mobile.md) | Tecnología de navegación de la app mobile | Propuesto |
| [017](ADR-017-recorte-alcance-mobile.md) | Distribución mobile sin publicación en stores | Propuesto |
| [018](ADR-018-politicas-reprogramacion-cancelacion.md) | Políticas de reprogramación, cancelación y ausencias de turnos pagados | Propuesto |
| [019](ADR-019-modelo-de-cobro.md) | Modelo de cobro: split de MercadoPago, comisión y conciliación | Propuesto |
| [020](ADR-020-arquitectura-ia-cifrado.md) | Arquitectura segura para la IA clínica y el cifrado de datos sensibles | Propuesto |
| [021](ADR-021-validacion-de-matriculas.md) | Validación de la matrícula de los profesionales contra el REFEPS | Propuesto |
| [022](ADR-022-carga-automatica-historia-clinica.md) | Carga automática de la historia clínica: el resumen IPS como documento del paciente | Propuesto |
| [023](ADR-023-append-only-por-trigger.md) | Inmutabilidad append-only por trigger en la base | Propuesto |
| [024](ADR-024-ancla-externa-de-las-cadenas.md) | Ancla externa semanal del hash de cabeza | Propuesto |
| [025](ADR-025-sesion-mobile-con-tokens-en-el-body.md) | Sesión mobile con tokens en el body; la web sigue con cookies | Propuesto |
| [026](ADR-026-consentimiento-legal-versionado.md) | Consentimiento legal versionado y append-only | Propuesto |
| [027](ADR-027-emails-transaccionales-con-resend.md) | Emails transaccionales con Resend | Propuesto |
| [028](ADR-028-codigo-medipass.md) | Formato y uso del código MediPass | Propuesto |
| [029](ADR-029-captura-del-audio-por-participante.md) | Cada participante graba su propio micrófono | Propuesto |

## ADR del Sprint 0 ampliados o reemplazados

El documento del Sprint 0 es un entregable cerrado (Instancia 2) y no se edita.
Cuando un ADR versionado acá amplía o reemplaza a uno de los ADR-001 a ADR-015,
o a una definición del Sprint 0, la relación queda en esta tabla y en el ADR nuevo.

| Sprint 0 | Qué cambia | ADR |
| --- | --- | --- |
| ADR-003 (Framework mobile, §3.3.3) | Reemplazado parcialmente: solo la distribución. La app no se publica en App Store ni en Google Play, se distribuye como build interno de EAS. La elección de React Native + Expo sigue vigente; se leen juntos. | [017](ADR-017-recorte-alcance-mobile.md) |
| ADR-007 | Sesión mobile y consentimiento como condición de acceso | [025](ADR-025-sesion-mobile-con-tokens-en-el-body.md), [026](ADR-026-consentimiento-legal-versionado.md) |
| ADR-013 (Pasarela de pagos, §3.3.13) | Ampliado: se mantiene MercadoPago como pasarela; se suman el split con el profesional, la comisión de la plataforma y la conciliación. | [019](ADR-019-modelo-de-cobro.md) |
| ADR-014 | Append-only por trigger en lugar de RLS, y ancla externa | [023](ADR-023-append-only-por-trigger.md), [024](ADR-024-ancla-externa-de-las-cadenas.md) |
| Glosario §6.1 | Definición del código MediPass (reemplazada) | [028](ADR-028-codigo-medipass.md) |
