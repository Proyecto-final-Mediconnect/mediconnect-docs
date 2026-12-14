# Defensa — guion del video, exposición y preguntas

**Ticket:** [ENG-162](https://linear.app/summercamp-pasantes/issue/ENG-162) · **Estado:** borrador para acordar entre los cinco.
Reemplaza al material del 07/09. Verificado contra `main` de backend, web y mobile el 14/12/2026: si el código cambia, hay que repasar los nombres de pantallas y botones.

**Qué no está hecho:** el video no está grabado, la demo no se ensayó de punta a punta, el APK no se probó en un Android, las respuestas no se acordaron entre los cinco y los relevos no se ensayaron. Nada de eso figura como hecho en este documento.

## 1. Preparación

Todo sin marcar: lo tiene que ir tildando el equipo cuando lo haga.

### Datos y cuentas

- [ ] `pnpm db:seed:demo` en `mediconnect-backend`, **justo antes de cada toma o ensayo**: todos los datos son relativos a `now()`. El turno de la videoconsulta del paso 4 es el sembrado para 4 minutos después de correrlo (no el que se reserva en el paso 2) y su sala cierra unos 49 minutos después de la corrida.
- [ ] Variables del seed: `DEMO_SEED_PASSWORD`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` y la `DATABASE_URL` de la base a la que apunta Prisma. Sin catálogo de especialidades corta con un mensaje: correr antes `pnpm db:seed`.
- [ ] **Decidir contra qué base se graba.** El script no distingue entornos: está escrito para la base de desarrollo y crea o resetea cuentas `@mediconnect.test`, profesionales, turnos y pagos ficticios. La app desplegada y el APK `preview` hablan con producción. Ver "Decisiones pendientes".
- [ ] Cuentas que deja el seed (todas con `DEMO_SEED_PASSWORD`): paciente `paciente.demo@mediconnect.test` (la del turno en vivo y el MediPass) y profesional `pro.demo@mediconnect.test` (Clínica Médica, con agenda los siete días).
- [ ] Rol de administración: el seed **no** lo crea y el rol se llama `ADMINISTRADOR` (no existe "moderador": las reseñas se publican sin moderación). Se asigna con `scripts/grant-admin.ts` (ENG-240), primero sin `--apply` (dry run) y solo sobre una cuenta de paciente recién registrada, sin perfil completo. Los dos diferenciales no lo usan: solo hace falta si se quiere mostrar el panel de administración.
- [ ] Consultante externo del MediPass: **no necesita cuenta**; carga su nombre y una matrícula declarada con el formato de la web (sigla opcional de hasta 6 letras y de 3 a 8 dígitos, por ejemplo `MN 123456`). Alternativa con cuenta: `pro.demo` entra con "Entrar con mi cuenta de profesional" y el acceso queda marcado como verificado (ENG-139).
- [ ] Datos de emergencia de `paciente.demo`: **el seed no los carga**. Sin ellos la ficha muestra solo el nombre. Cargarlos antes desde la app (Perfil, sección "Para una emergencia", "Cargar mis datos de emergencia", y al final "Guardar datos de emergencia") con datos sintéticos.
- [ ] Aceptar los términos con las dos cuentas, en la web y en la app, antes de grabar: si no, la primera pantalla es el pedido de aceptación y no la demo. Sin verificación en dos pasos en las cuentas demo.

### Dispositivos y entorno

- [ ] Dos celulares reales: uno muestra el QR y el otro lo escanea (la cámara abre el navegador, no hace falta instalar nada).
- [ ] APK del perfil `preview` (`npx eas-cli build --profile preview --platform android`, unos 15 minutos) **descargado y guardado aparte** antes (ADR-017): el link de EAS vence (el del build del 21/10 venció a los 14 días) y no se depende de él en el momento. Instalarlo y probarlo en un Android físico o emulador. El APK opera contra producción: solo cuentas y datos sintéticos.
- [ ] Verificar `GET /health` del backend unos minutos antes. Render Free duerme a los 15 minutos sin requests y el primer pedido tarda 30 a 50 segundos; el keepalive y el scheduler lo mitigan, pero se comprueba.
- [ ] Una corrida del job de integridad hecha (workflow "Integrity Check", a mano con `workflow_dispatch` si hace falta) para mostrar el resumen en GitHub Actions y el ancla en Slack.
- [ ] **Confirmar el entorno del pago.** Desde el 09/12 producción cobra plata real con MercadoPago. La demo usa credenciales de prueba (cuentas y tarjetas de prueba); si se graba sobre producción, acordar antes contra qué entorno y con qué credenciales, y no pagar con una tarjeta real. Una opción segura: llegar hasta el botón "Pagar" sin completar el cobro.
- [ ] Confirmar si la IA clínica está encendida en el entorno de la grabación (ver nota debajo del guion).

## 2. Guion del video (sobre la aplicación desplegada)

| # | Quién ve | Acción en pantalla | Qué se dice |
|---|---|---|---|
| 1 | — | Portada y landing | "MediConnect: el consultorio del profesional independiente, y el paciente dueño de su información." |
| 2 | Paciente (web) | "Buscar profesionales", elegir un profesional, "Confirmar reserva" y "Pagar" con credenciales de prueba (ver §1). El turno sembrado "sin pagar" sirve para mostrar el checkout | "Reserva y pago en un solo recorrido." |
| 3 | Paciente (app) | Pestaña "Turnos": el mismo turno en el celular | "La app es del rol paciente." |
| 4 | Profesional (web) | "Mis turnos": el turno sembrado, "Entrar a la sala" | "La sala se abre solo para este turno." |
| 5 | Profesional (web) | **Diferencial 1.** Al "Finalizar" aparece "Evolución de la consulta"; o directo desde "Mis pacientes", "Ver historia clínica", "Agregar entrada". Completar "Motivo de consulta" (obligatorio) y el resto, "Guardar en la historia clínica" | "Una vez guardada, no se edita ni se borra." Se ve el aviso del formulario y la leyenda "Registro sellado" |
| 6 | Editor SQL de la base de la demo | Sobre esa entrada: `update`, `delete` y `truncate` en `clinical_record_entries` (dentro de `begin; ... rollback;`). Responde SQLSTATE `42501`: "es append-only (Ley 26.529 art. 15)" | "No lo impide la pantalla: lo impide la base, incluso al dueño de la tabla." |
| 7 | Profesional (web) | "Corregir esta entrada", completar y "Guardar la corrección". La corrección dice "Corrige un registro anterior, que se conserva sin cambios" y la original ofrece "Ver versión original" | "Se corrige agregando, y quedan las dos." |
| 8 | GitHub Actions y Slack | Resumen de la corrida semanal (lunes 06:00 UTC) con el título "Ancla de integridad" y el mensaje "Ancla de integridad de la Historia Clínica" | "Y una copia de la huella queda fuera de la base." |
| 9 | Paciente (app) | **Diferencial 2.** Pestaña "MediPass" (al centro de la barra), "Mostrar código": aparece el QR | "En una urgencia, sin instalar nada del otro lado." |
| 10 | Segundo celular | Escanear con la cámara: abre `/medipass/emergencia`. Completar "Tu nombre y apellido" y "Matrícula", "Ver información vital": aparece la ficha de emergencia | "Código de 8 caracteres, vence a los 5 minutos. El acceso dura 30 y queda registrado." |
| 11 | Paciente (app) | En "Accediendo ahora" aparece el acceso con la marca "EN VIVO" (la lista se refresca cada 30 segundos). "Revocar" y "Revocar acceso" en la confirmación | "El paciente ve quién entró y lo corta." |
| 12 | Segundo celular | La ficha se cierra al próximo refresco (hasta 60 segundos) y vuelve al formulario con el motivo | Dejar la espera editada, y decir el límite. |

**Notas de verificación del recorrido**

- El paso 4 depende de Daily (videollamada). Si el entorno la tiene en problemas, el paso 5 se hace por "Mis pacientes" y el video lo dice como atajo.
- El paso 6 se hace en la base de la demo. Si esa base es producción, hay que acordarlo antes: el trigger bloquea el cambio, pero no se prueba nunca una escritura contra datos reales. Las entradas tienen que ser sintéticas.
- Las entradas que siembra `db:seed:demo` se escriben en claro (no pasan por el cifrado de ENG-216); las que se cargan en el paso 5 sí se cifran si el backend tiene `DATA_ENCRYPTION_KEYS`.
- La cadena y el ancla del paso 8 son lo que se ve en la corrida semanal; el límite del ancla (Slack, 90 días) está en la pregunta de la base modificada por fuera.

**IA clínica (transcripción y resumen).** El pipeline está mergeado en `main` (ENG-214, ENG-125; el diseño es el ADR-020) pero apagado por defecto: necesita `CONSULTATION_RECORDING_ENABLED=true` y `DATA_ENCRYPTION_KEYS`, el consentimiento es por turno y opcional, y el pipeline corre en GitHub Actions con las claves de OpenAI y Anthropic. Qué pasa en la grabación es una decisión: si el día de la grabación no está encendida y probada en ese entorno, **no entra en el video** y en la exposición se presenta como diseño más lo que esté en `main`. La captura de audio por participante (ADR-029, PR #41) y el borrador desde un PDF (ADR-030, PR #42; ENG-269 en backend#200 y web#181, ambos en draft) todavía no están en `main` y se presentan solo como diseño.

## 3. Exposición

Cinco tramos, uno por orador. Los nombres quedan como marcador hasta que los cinco acuerden el reparto.

| Tramo | Orador | Contenido | Minutos (propuesta) |
|---|---|---|---|
| 1 | [ORADOR 1] | Problema, usuarios y alcance | 3 |
| 2 | [ORADOR 2] | Arquitectura, seguridad y despliegue (cifrado de la HC y rol del backend, con sus límites) | 4 |
| 3 | [ORADOR 3] | Diferencial 1: historia clínica inalterable (trigger, cadena de hash, job semanal, ancla) y la IA clínica como diseño o lo que esté en `main` | 4 |
| 4 | [ORADOR 4] | Turnos y pagos; el split de MercadoPago es un piloto con una sola profesional | 3 |
| 5 | [ORADOR 5] | Diferencial 2: MediPass; mobile (ADR-017), proceso y cierre | 4 |

Total propuesto: 18 minutos. **Tiempo asignado por la cátedra: PENDIENTE.** Hay que ajustar los minutos, cronometrar y ensayar los relevos.

Sobre el split: si la cuenta de la demo no es la profesional del piloto, en la demo el pago no se divide. Decirlo así y no mostrarlo como algo activo para todos.

### Métricas

Salen de los informes de sprint ([`02-informes-de-sprint/README.md`](../02-informes-de-sprint/README.md)), que son una foto de Linear del **03/11/2026**: el Sprint 10 figura "en curso" y el 11 "planificado".

| Métrica | Valor | Fuente |
|---|---|---|
| Velocity promedio de los sprints cerrados | 26,6 SP por sprint | informes de sprint, foto del 03/11 |
| Avance sobre 316 SP estimados | 89 % | informes de sprint, foto del 03/11 |
| Issues terminadas | 109 de 145 | informes de sprint, foto del 03/11 |
| PRs mergeados (sprints 1 a 10) | 199 (suma de los informes) | informes de sprint, foto del 03/11 |
| Issues terminadas al día de la defensa | MÉTRICA PENDIENTE: la versión anterior del borrador decía 177 de 222 al 10/12 (Linear), cifra que no se pudo contrastar con ningún archivo del repo; reconfirmar y reconciliar la suma con Linear | Linear |
| Velocity y avance de los sprints 10 y 11 cerrados | MÉTRICA PENDIENTE: regenerar los informes | `02-informes-de-sprint/datos/generar.py` |
| Cantidad de tests y cobertura (backend, web, mobile) | MÉTRICA PENDIENTE: tomar del CI de `main` el día de la defensa | CI de cada repo |
| Tiempo de cada tramo y total | MÉTRICA PENDIENTE: cronometrar en el ensayo | ensayo |

Los informes aclaran sus límites (las issues de octubre casi no tienen estimación, así que la velocity de los sprints 9 y 10 subestima el trabajo): decirlo si preguntan. **Antes de la defensa:** exportar la foto de Linear, regenerar los informes y actualizar esta tabla.

## 4. Preguntas difíciles

**Son una propuesta de respuesta. Hay que acordarlas entre los cinco** antes de usarlas; cada una se verificó contra el código o los documentos, y cita dónde.

**¿Por qué la app no está en App Store ni en Google Play?**
Publicar son cuentas pagas, fichas y revisiones que no dependen del equipo, y la Planning del 15/08 recortó el alcance mobile al rol paciente. La distribuimos con EAS Build como APK de Android, perfil `preview` (ADR-017). La app existe y se instala; no hay build instalable para iOS (solo Expo Go, que sirve para mostrarla, no para entregarla). El APK opera contra el backend real.

**¿Por qué la planilla de catalogación lista Detox si no se ejecutó?**
La herramienta está elegida y la tarea escrita (ENG-120), pero está en el backlog y no hubo capacidad para ejecutarla; el addendum de alcance mobile lo deja dicho. No afirmamos que corra en CI: el CI de mobile corre lint, typecheck y los tests de Vitest. Aun si ENG-120 queda con un PR en draft, sigue sin correr ahí. El testing mobile de punta a punta es manual en emulador, con el checklist de ENG-121.

**¿Qué pasa si alguien modifica la base por fuera de la aplicación?**
Tres capas: triggers que rechazan `UPDATE`, `DELETE` y `TRUNCATE` sobre la historia clínica (SQLSTATE `42501`); la cadena de hash, que delata una alteración al verificarla cada semana; y el ancla semanal fuera de la base (ENG-123, Slack y el resumen de GitHub Actions). Los límites, sin maquillar:
- El dueño de las tablas puede apagar un trigger. Hoy el backend conecta como `postgres`, y ni los triggers ni RLS lo frenan. El rol `mediconnect_backend`, que no es dueño y no tiene `UPDATE` ni `DELETE` sobre las tablas append-only (ENG-138, parte 1), está escrito pero **todavía no está aplicado en producción**: se dice como trabajo pendiente.
- **RLS por usuario no está resuelto**: el rol propuesto sigue con `BYPASSRLS`, y que RLS filtre cada consulta por usuario es la parte 2 de ENG-138, un ticket aparte. Hoy esa protección es del código de la aplicación.
- El ancla es débil: un administrador del workspace de Slack puede borrar mensajes, se compara a mano, solo avisa si la raíz cambia sin que la HC haya crecido, y la retención corta la serie a los 90 días.

**¿Cómo se atiende un pedido de borrado de datos con tablas append-only?**
`DELETE /me` (ENG-86, Ley 25.326 art. 16) da de baja y anonimiza todo lo que la ley no obliga a conservar, y cierra el acceso en Supabase Auth; con turnos pendientes pide cancelarlos primero. La historia clínica se guarda 10 años (Ley 26.529, art. 18): se conservan el nombre, el apellido, el DNI y la fecha de nacimiento del paciente, y el nombre y la matrícula del profesional que firmó. También se conservan la constancia de consentimiento y los registros contables de pagos. Se suprime el contacto, los datos de emergencia del MediPass, las reseñas, los avisos, los dispositivos y los documentos que aportó el paciente. El acceso a los propios datos se atiende con `GET /me/data-export`. Una corrección de un dato de la HC es una entrada nueva, nunca un `UPDATE`.

**¿Los datos clínicos están cifrados?** (ENG-216, ENG-263)
Desde ENG-216, con `DATA_ENCRYPTION_KEYS` cargada, el contenido clínico nuevo se guarda cifrado con una clave por paciente (cifrado de sobre, ADR-020 §8), y la cadena de hash se calcula sobre el contenido en claro para que la verificación siga funcionando. Es cifrado a nivel de aplicación, no de extremo a extremo: el backend lo descifra para mostrarlo. **El contenido anterior al 24/11 en producción todavía no está cifrado** hasta que se corra `pnpm keys:encrypt-existing --apply` (ENG-263): el script está mergeado (backend#193), pero correrlo en producción necesita backup y el OK del equipo, y el ticket sigue en "Todo". El ticket habla de 24 entradas al 12/12; reconfirmar el conteo con el dry run antes de la defensa. Decirlo como pendiente, no como hecho.

**¿Cómo se protegen los datos de salud cuando entra la IA?** (ENG-214, ENG-269)
Es opcional y apagada por defecto. El consentimiento se pide por turno y se puede rechazar: la consulta se hace igual. El audio se transcribe con OpenAI, el texto se seudonimiza antes de llegar al modelo de lenguaje, el resumen lo genera Claude (Anthropic) y queda como borrador: el profesional lo corrige y lo valida, y recién ahí entra a la historia clínica marcado como asistido por IA. El audio se borra al guardar la transcripción o a las 72 horas si falló. Límites honestos: el audio no se puede anonimizar porque la voz identifica; los proveedores están en EE. UU., que no figura entre los países adecuados de la Ley 25.326, y la transferencia se cubre con el consentimiento expreso y las cláusulas modelo de la AAIP (ADR-020). Hay que decir si el día de la defensa está encendida o es diseño. El borrador de HC desde un estudio en PDF (ENG-269, ADR-030) todavía es un PR en draft, apagado por defecto y sin el consentimiento del paciente para enviar el estudio: no se muestra como funcionando.

## 5. Decisiones pendientes del equipo

- Contra qué base y qué entorno se graba la demo (desarrollo o producción), y qué hacer con los profesionales y pagos ficticios del seed en producción (ENG-150 pide no mostrar datos inventados).
- Si la IA clínica entra en el video o se presenta solo como diseño, según esté encendida y probada.
- El reparto de los cinco oradores y el tiempo de cada tramo.
- Las respuestas de §4, y si se mantiene la que habla de ENG-263 tal como está.
- Quién tiene y prueba el APK, y qué Android se usa.

## 6. Pendiente para cerrar ENG-162

- [ ] Grabar y editar el video.
- [ ] Acordar entre los cinco las respuestas y el reparto.
- [ ] Probar el APK en un Android físico o emulador y ensayar la demo completa, con dos celulares reales para el MediPass.
- [ ] Regenerar los informes de sprint y completar las métricas pendientes.
- [ ] Cronometrar la exposición y ensayar los relevos.
- [ ] Verificar ENG-150 y ENG-151 en el entorno desplegado (sin datos inventados ni rutas de spike).
