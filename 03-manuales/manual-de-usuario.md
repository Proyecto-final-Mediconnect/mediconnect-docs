# Manual de usuario de MediConnect

- **Ticket:** ENG-159 · Rama 1 de la WBS (Documentación y entregables)
- **Estado del contenido:** verificado contra el código de `mediconnect-web`, `mediconnect-mobile` y `mediconnect-backend` en `main` al **14/12/2026**. Los textos entre comillas están copiados de la aplicación.
- **Dónde se mantiene:** este archivo es la fuente. El PDF para el Drive lo exporta el equipo a partir de acá (ver [Pendientes](#pendientes-de-este-manual)).

MediConnect es una plataforma de telemedicina: los pacientes reservan y pagan turnos con profesionales de la salud y se atienden por videoconsulta; el profesional carga la historia clínica y el paciente la ve; el paciente guarda sus datos de emergencia en un **MediPass** que un médico puede consultar sin cuenta.

## Quién usa qué

| Rol | Cuenta | Dónde se usa | Sección |
| --- | --- | --- | --- |
| **Paciente** | Se registra solo | **Web** y **app mobile** (Android) | [1](#1-paciente) |
| **Profesional** | Se registra solo; la matrícula la valida el equipo | **Solo web**. No tiene app mobile (ADR-017 y addendum de alcance mobile) | [2](#2-profesional) |
| **Administrador** (el ticket lo llamaba "Moderador") | La habilita el equipo a mano; no hay registro | **Solo web** | [3](#3-administrador-el-rol-que-el-ticket-llamaba-moderador) |
| **Consultante externo del MediPass** | **Sin cuenta** | **Web** | [4](#4-consultante-externo-del-medipass-sin-cuenta) |

## Antes de empezar

- **La app mobile es solo para pacientes y solo Android.** No está publicada en App Store ni en Google Play: se instala con un APK que reparte el equipo (ADR-017). Un profesional que necesite atender, ver su agenda, cargar historia clínica o ver sus cobros lo hace desde la web.
- **Textos legales.** Para usar MediConnect hay que aceptar los términos y condiciones, la política de privacidad y el consentimiento para el tratamiento de datos de salud. Si cambian, te los vuelve a pedir antes de seguir.
- **Funciones que dependen de la configuración del servidor.** Algunas funciones se prenden o apagan con interruptores del servidor. En el código el valor por defecto de los tres que importan acá es **apagado**, y desde este documento **no podemos confirmar su valor en producción**. Preguntale al equipo antes de prometerle algo a un usuario:

  | Interruptor | Qué cambia | Dónde se explica |
  | --- | --- | --- |
  | `PAYMENTS_SPLIT_ENABLED` | Cobro dividido: el pago va a la cuenta de MercadoPago de cada profesional, y quien no la vinculó sale del catálogo. Apagado, el cobro entra a la cuenta de la plataforma. | [1.4](#14-buscar-un-profesional), [2.9](#29-cobros-y-cuenta-de-cobro) y [3.9](#39-cobro-dividido-split-qué-cambia-con-el-flag) |
  | `CONSULTATION_RECORDING_ENABLED` | Grabación del audio de la videoconsulta, con consentimiento del paciente, para armar el resumen con IA. | [1.8](#18-entrar-a-la-videoconsulta) y [2.6](#26-atender-la-videoconsulta) |
  | `SISA_USER` y `SISA_PASSWORD` | Consulta de la matrícula en el REFEPS. Sin ellas la validación es 100 % manual. | [3.3](#33-validar-la-matrícula-de-un-profesional-adminmatriculas) |

- **Datos de ejemplo.** Este manual no incluye datos reales de salud. Cuando tenga capturas, serán de cuentas de demostración con datos sintéticos.
- **Capturas.** Cada flujo tiene un marcador `CAPTURA PENDIENTE` que dice qué pantalla, con qué cuenta demo y en qué estado. Todavía no se sacaron: ver [Pendientes](#pendientes-de-este-manual).

> **En revisión (no disponible todavía, no se documenta como función).** Hay tres funciones en pull requests abiertos que **no están en la versión vigente**:
>
> - **Exportación en formato FHIR** de la historia clínica y el MediPass (ENG-265).
> - **Borrador de historia clínica a partir de un PDF** del paciente (ENG-269, en borrador).
> - **Grabación desde mobile** (consentimiento antes de entrar a la sala en la app) y sala propia del profesional con pista de respaldo de la voz (ENG-268).
>
> Cuando se mergeen, este manual se actualiza.

## 1. Paciente

El paciente usa MediConnect desde la **web** y desde la **app mobile** (Android). Casi todo se puede hacer en las dos; las diferencias están en [1.15](#115-la-app-mobile-qué-cambia-y-qué-no-existe). Los pasos de las secciones 1.2 a 1.14 describen la web y dicen cuando la app hace algo distinto.

### 1.1 Qué podés hacer y qué no

**Podés:** registrarte, completar tu perfil, buscar profesionales, reservar, pagar con MercadoPago, cancelar y reprogramar, entrar a la videoconsulta, ver tu historia clínica y subir tus propios documentos, cargar y mostrar tu MediPass, chatear con tus profesionales, dejar reseñas, descargar tus datos y darte de baja.

**No podés:**

- **Reservar sin tener el perfil completo.**
- **Pagar con otro medio que no sea MercadoPago.** No hay efectivo ni transferencia a MediConnect.
- **Editar ni borrar la historia clínica.** Solo la escribe el profesional, y una corrección es una entrada nueva.
- **Reprogramar más de una vez** el mismo turno.
- **Editar ni borrar una reseña** después de enviarla.
- **Chatear con un profesional con el que no tuviste un turno pagado.**
- **Usar la cuenta de paciente para atender**: el rol profesional es una cuenta aparte.
- **Usar MediConnect para una urgencia.** En una urgencia llamá al 107 o andá a la guardia más cercana.
### 1.2 Registrarte e ingresar

**Registro (web: `/registro`).**

1. En la pantalla de inicio tocá el botón para crear tu cuenta de paciente o entrá directo a `/registro`.
2. Completá **Email**, **Contraseña** y **Confirmar contraseña**. La contraseña necesita al menos 8 caracteres, una mayúscula y un número (la pantalla va tildando "Al menos 8 caracteres", "Una mayúscula", "Un número").
3. Marcá la casilla de aceptación de los textos legales (términos y condiciones, política de privacidad y consentimiento para el tratamiento de tus datos de salud). Podés leerlos antes en `/legales`.
4. Tocá **Crear cuenta**. Aparece "Revisá tu email": "Si tu email todavía no estaba registrado, te enviamos un enlace para confirmar tu cuenta."
5. Abrí el mail y tocá el enlace. Volvés a la pantalla de ingreso con el aviso "Tu email quedó confirmado. Ya podés ingresar, acá o desde la app de MediConnect."

**Ingreso (`/ingresar`).** Completá **Email** y **Contraseña** y tocá **Ingresar**. Si activaste la verificación en dos pasos, el sistema te pide el código: "Abrí tu app autenticadora y escribí el código de seis números de MediConnect." (botón **Verificar e ingresar**; si querés cambiar de cuenta, **Ingresar con otra cuenta**).

**Recuperar la contraseña.** En el ingreso, tocá **¿Olvidaste tu contraseña?** (`/recuperar-contrasena`), escribí tu email y seguí el enlace que te llega. El sistema responde siempre lo mismo, exista o no la cuenta: "Si hay una cuenta con ese email, te mandamos un enlace para elegir una contraseña nueva. Revisá tu correo."

**Cuando el sistema dice no**

| Mensaje | Qué pasó | Qué hacer |
| --- | --- | --- |
| "El email no tiene un formato válido" | Escribiste mal el email. | Corregilo. |
| "La contraseña debe tener al menos 8 caracteres" / "…incluir al menos una mayúscula" / "…incluir al menos un número" | La contraseña no cumple las reglas. | Armá una que las cumpla. |
| "Las contraseñas no coinciden" | La confirmación es distinta. | Escribila de nuevo. |
| "Para usar MediConnect tenés que aceptar los términos y condiciones, la política de privacidad y el consentimiento para el tratamiento de tus datos de salud." | No marcaste la casilla legal. | Marcala para poder registrarte. Lo mismo si cambian los textos: se te vuelve a pedir la aceptación. |
| "Email o contraseña incorrectos." | Datos erróneos **o** cuenta sin confirmar (el mensaje es el mismo a propósito). | Revisá los datos; si recién te registraste, abrí el mail de confirmación. |
| "Demasiados intentos. Probá de nuevo en unos minutos." | Superaste el límite de intentos. | Esperá unos minutos. |
| "El enlace para confirmar tu cuenta venció o ya se usó." | El enlace del mail ya no sirve. | Si ya confirmaste, ingresá. Si no, escribinos a soporte. |
| "El enlace para restablecer la contraseña no es válido o ya venció. Pedí uno nuevo." / "Este enlace ya se usó" | El enlace de recuperación es de un solo uso. | Tocá **Pedir un enlace nuevo**. |
| "La contraseña nueva tiene que ser distinta de la anterior." | Repetiste la contraseña. | Elegí otra. |
| "Tu cuenta tiene activa la verificación en dos pasos y por ahora no se puede restablecer la contraseña con el enlace del mail. Escribinos a soporte para recuperar el acceso." | La recuperación por mail no funciona con 2FA activo. | Escribí a soporte. |
| "Demasiados códigos incorrectos. Ingresá de nuevo con tu email y contraseña en unos minutos." / "Tu sesión venció. Ingresá de nuevo." | Falló el código de dos pasos. | Volvé a ingresar desde el principio. |

> **CAPTURA PENDIENTE:** Pantalla "Crear cuenta" de `/registro` (web) con la cuenta demo de paciente sin crear, mostrando las reglas de contraseña; y la pantalla "Revisá tu email".

### 1.3 Completar tu perfil de paciente

**Hasta que no completes el perfil no podés reservar.** Si lo intentás: "Completá tu perfil de paciente antes de reservar un turno."

1. Entrá a **Mi perfil** (`/perfil/paciente`). Mientras falte, el aviso dice: "Todavía no completaste tu perfil. Cargá tus datos para que los profesionales puedan atenderte: sin esto no vas a poder reservar un turno."
2. Completá **Nombre**, **Apellido**, **Fecha de nacimiento**, **DNI** (podés escribirlo con puntos: se guardan solo los números) y **Teléfono** (por ejemplo `+54 11 5555-5555`).
3. Tocá **Guardar cambios**. Aparece "Perfil guardado ✓".

| Mensaje | Qué hacer |
| --- | --- |
| "El nombre es obligatorio" / "El apellido es obligatorio" | Completalos (hasta 80 caracteres). |
| "La fecha de nacimiento es obligatoria" / "La fecha de nacimiento no puede ser futura" | Ingresá una fecha válida. |
| "El DNI debe tener 7 u 8 dígitos (sin puntos ni letras)" | Corregí el DNI. |
| "El teléfono solo puede tener números, espacios, guiones y +" | Corregí el teléfono (de 6 a 20 caracteres). |
| "Tenés cambios sin guardar." | Tocá **Guardar cambios** antes de salir. |

En la misma pantalla, la tarjeta **Datos de emergencia** (o "Tu MediPass está vacío") te lleva a cargar alergias, medicación, condiciones, grupo sanguíneo y contacto de emergencia (ver [1.10](#110-medipass-del-paciente)).

> **CAPTURA PENDIENTE:** `/perfil/paciente` con la cuenta demo de paciente, perfil sin completar (aviso "Todavía no completaste tu perfil") y otra con el perfil completo.

### 1.4 Buscar un profesional

1. Entrá a **Buscar profesionales** (`/buscar`). Desde afuera de tu cuenta también se puede ver el catálogo en `/profesionales`: "Todos tienen la matrícula verificada."
2. Escribí en el buscador "¿A quién necesitás ver?" (podés escribir una especialidad o el nombre de un profesional) o filtrá con **Especialidades** y **Precio de consulta** (mínimo y máximo). **Limpiar** borra los filtros.
3. Tocá un profesional para ver su perfil público: foto, "Matrícula verificada", especialidades, "Servicios" ("Consulta por video desde la plataforma, sin moverte de tu casa.") y precio.
4. Tocá **Sacar un turno**.

Solo en el catálogo aparecen profesionales con la matrícula validada por el equipo. Si el enlace es viejo: "No encontramos este profesional. Puede que ya no esté disponible en el catálogo o que el enlace sea incorrecto." (botón **Volver al catálogo**). Si entrás con una cuenta de profesional: "Las reservas son para cuentas de paciente. Tenés la sesión abierta como profesional."

> **Cobro dividido (flag `PAYMENTS_SPLIT_ENABLED`).** Cuando el servidor tiene prendido el cobro dividido, los profesionales que todavía no vincularon su cuenta de MercadoPago **no aparecen en el catálogo**. Con el flag apagado (valor por defecto) aparecen todos los validados. No podemos confirmar desde acá el valor en producción.

> **CAPTURA PENDIENTE:** `/buscar` con la cuenta demo de paciente: catálogo con profesionales demo y filtros abiertos, y el perfil público de un profesional demo.

### 1.5 Reservar un turno

La reserva tiene cinco pasos en la pantalla: **Servicio, Horario, Revisión, Pago, Listo**.

1. Desde el perfil del profesional tocá **Sacar un turno** (`/profesionales/<id>/turnos`).
2. En **Elegir día y horario** navegá la agenda por semana (flechas) o saltá a un día. La agenda se publica hasta 60 días adelante y tiene que faltar al menos 15 minutos para el horario. Tocá un horario libre.
3. En el panel **Revisá la información** controlá profesional, fecha, hora, duración y total. La plataforma no te cobra cargo de servicio ("Sin cargo"): pagás el precio publicado. Leé la **política de cancelación** del profesional que aparece abajo.
4. Tocá **Confirmar reserva**. Aparece "Reservamos tu turno para el … a las …". El turno queda **reservado sin pagar**.
5. Tocá **Pagar la consulta**. **Tenés 15 minutos para pagar**: pasado ese plazo el horario se libera y vuelve a estar disponible para otra persona.

| Mensaje | Qué pasó | Qué hacer |
| --- | --- | --- |
| "Completá tu perfil de paciente antes de reservar un turno." | Tu perfil está incompleto. | Completalo en [1.3](#13-completar-tu-perfil-de-paciente). |
| "Ese turno lo acaba de reservar otra persona. Elegí otro horario." / "Ese turno ya está reservado." | Alguien se te adelantó. | Elegí otro horario. |
| "Ese horario ya pasó o empieza en menos de 15 minutos." | Reservar exige 15 minutos de anticipación. | Elegí un horario más lejano. |
| "El profesional no atiende en ese horario ese día." | El profesional bloqueó ese horario. | Elegí otro. |
| "Ya tenés otro turno reservado que se superpone con ese horario." | Tenés otro turno a esa hora. | Elegí otro horario o cancelá el otro turno. |
| "El profesional todavía no publicó su precio de consulta, así que no se puede reservar." | Sin precio no hay reserva. | Probá con otro profesional o más tarde. |
| "La agenda se publica hasta … (60 días)." / "Solo se pueden reservar turnos dentro de los próximos 60 días." | Estás pidiendo una fecha muy lejana. | Elegí una fecha más cercana. |

> **CAPTURA PENDIENTE:** `/profesionales/<id>/turnos` con la cuenta demo de paciente: agenda con un horario elegido y el panel "Revisá la información".

### 1.6 Pagar con MercadoPago

El pago se hace en MercadoPago: **los datos de tu tarjeta no pasan por MediConnect**.

1. En la pantalla de pago (`/turnos/<id>/pago`) revisá "Qué estás pagando" y el "Detalle del importe". Mirá el aviso del plazo: "Tenés hasta las HH:MM para pagarlo".
2. Elegí cómo pagar:
   - **Pagar $X**: abre MercadoPago en otra pestaña. Esta pantalla queda en "Esperando el pago" y se actualiza sola cuando se acredita. Si el navegador bloquea la pestaña, te llevamos a MercadoPago en la misma pestaña (**Pagar en esta pestaña** / **Volver a abrir MercadoPago**).
   - **Pagar con QR desde el celular** (solo en computadora): se muestra un QR para escanear con la app de MercadoPago. Si no podés escanearlo, **Copiar el link** y abrilo en el celular. Si el QR vence, **Generar otro QR**.
3. Cuando el pago se acredita aparece la pantalla de confirmación (`/turnos/<id>/confirmado`, "Qué sigue") con tu comprobante, y el turno pasa a **Confirmado**.
4. Si preferís pagar después: **Pagar más tarde**. El turno queda en **Sin pagar** en **Mis turnos** y desde ahí se retoma con **Pagar el turno**, siempre dentro de los 15 minutos.

| Mensaje | Qué pasó | Qué hacer |
| --- | --- | --- |
| "MercadoPago rechazó el pago. Tu turno sigue reservado: podés intentar de nuevo con otro medio." | El medio de pago fue rechazado. | **Reintentar el pago** con otro medio. |
| "El pago no se completó. Tu turno sigue reservado: podés intentar de nuevo cuando quieras." | Cerraste MercadoPago sin pagar. | Reintentá antes de que venza el plazo. |
| "Todavía no nos llegó la confirmación. Puede tardar unos minutos: el turno se confirma solo y lo vas a ver en Mis turnos." | El pago salió pero la confirmación demora. | Esperá o tocá **Volver a consultar**; no pagues dos veces. |
| "El turno se canceló o se liberó mientras pagabas, así que no lo pudimos confirmar. Vamos a devolverte el pago. Si no lo ves en unos días, escribinos con el comprobante de MercadoPago." | Pagaste después de que venciera el plazo. | Esperá la devolución; si no llega, escribí a soporte con el comprobante. |
| "La reserva venció porque no se pagó a tiempo. Volvé a reservar el turno." | Pasaron los 15 minutos. | Reservá de nuevo. |
| "Este profesional todavía no puede recibir pagos. Probá más tarde." | El profesional no tiene cuenta de cobro operativa. | Probá más tarde u otro profesional. |
| "Ese turno ya está pago." / "Ese turno ya tiene un pago registrado." | Ya pagaste. | No hace falta pagar de nuevo: mirá **Mis turnos**. |
| "No pudimos preparar el pago de este turno. Probá de nuevo en unos minutos." | Falla al abrir MercadoPago. | Reintentá. |
| "MercadoPago rechazó el último intento de pago. Podés reintentar desde el celular con otro medio, generar otro QR o pagar en esta computadora." | Falló el pago por QR. | Elegí una de las tres opciones. |

> **CAPTURA PENDIENTE:** `/turnos/<id>/pago` con la cuenta demo de paciente y un turno demo en estado "Sin pagar"; y la pantalla "Esperando el pago" (MercadoPago en modo prueba).

### 1.7 Ver, cancelar y reprogramar tus turnos

**Mis turnos** (`/mis-turnos`) lista tus turnos en **Próximos** y por mes. El estado de cada uno es: **Sin pagar**, **Confirmado**, **Completado**, **Cancelado**, **Liberado por falta de pago**, **No asistió** o **A reprogramar**. Tocá un turno para ver su detalle (`/turnos/<id>`). Desde el detalle podés **Agregar al calendario** (Google Calendar o archivo `.ics`; solo para turnos confirmados).

**Cancelar.**

1. Abrí el turno y tocá **Cancelar turno**.
2. El diálogo "¿Cancelar el turno?" te dice cuánto te devuelven según la política del profesional ("Según la política del profesional, te corresponde … Te lo devolvemos por MercadoPago, al mismo medio con el que pagaste." o "…si cancelás ahora no te corresponde devolución.").
3. Confirmá con **Sí, cancelar el turno** (o **Mantener el turno**).
4. Un aviso te cuenta el resultado del reembolso. Si es a tarjeta, el banco puede tardar unos días en mostrarlo.

La política por defecto, si el profesional no la cambió, es **100 % hasta 24 horas antes y 50 % hasta 6 horas antes**.

**Reprogramar.** Un turno se puede reprogramar **una sola vez**, es el mismo turno (no se vuelve a cobrar), y solo hasta el límite de horas de la devolución total de la política del profesional.

1. En el detalle tocá **Reprogramar** ("Pasalo a otro horario. Se puede una sola vez.").
2. Elegí el nuevo horario y confirmá con **Confirmar nuevo horario**. Aparece "Movimos tu turno para el …".

**Si cancela el profesional.** Tu turno pasa a **A reprogramar** y recibís el reembolso del 100 % automáticamente. Tenés 48 horas para elegir: **Elegir otro horario** (sin volver a pagar, y no cuenta como tu reprogramación) o **Pedir el reembolso del 100 %** (diálogo "¿Pedir el reembolso del 100 %?", botón **Sí, quiero el reembolso**). Si no elegís antes del plazo, te devolvemos igual.

| Mensaje | Qué pasó | Qué hacer |
| --- | --- | --- |
| "Ese turno ya pasó: no se puede cancelar." / "…reprogramar." | El turno ya fue. | Reservá uno nuevo. |
| "Ese turno ya no está activo." | Ya estaba cancelado o completado. | Actualizá la lista. |
| "Este turno ya se reprogramó una vez. Si necesitás otro horario, cancelalo y reservá uno nuevo." | Solo se reprograma una vez. | Cancelalo y reservá otro. |
| "Un turno pagado se puede reprogramar hasta N horas antes. Si necesitás otro horario, cancelalo (…) y reservá uno nuevo." | Pasaste el límite de reprogramación. | Cancelá y reservá de nuevo. |
| "Ese horario lo acaba de reservar otra persona. Elegí otro." | El nuevo horario se ocupó. | Elegí otro. |
| "Venció el plazo para elegir otro horario: te devolvemos el 100 % de lo que pagaste." | Pasaron las 48 horas tras la cancelación del profesional. | Esperá el reembolso. |
| "El turno cambió de estado mientras lo cancelabas. Actualizá la lista." | Se movió el turno mientras operabas. | Recargá. |

> **CAPTURA PENDIENTE:** `/mis-turnos` con la cuenta demo de paciente (un turno confirmado, uno sin pagar y uno cancelado) y el diálogo "¿Cancelar el turno?" con la devolución estimada.

### 1.8 Entrar a la videoconsulta

1. En **Mis turnos** o en el detalle del turno confirmado, tocá **Entrar a la sala** (o **Esperar en la sala** si todavía no abrió). La videoconsulta es por **web**, dentro de la plataforma (Daily).
2. **La sala abre 10 minutos antes del turno** y podés entrar hasta 15 minutos después de que termine. Antes de la hora, la sala de espera cuenta el tiempo y entrás sola/o apenas se abre, sin recargar.
3. Antes, hacé la prueba con **Probar cámara y micrófono**. El navegador te va a pedir permiso para la cámara y el micrófono: si lo negaste alguna vez, habilitalos desde el candado de la barra de direcciones.
4. Si la grabación está habilitada en el servidor, antes de entrar te pregunta "¿Permitís grabar el audio de la consulta?" (ver más abajo).
5. Hablá con el profesional. Cuando el profesional termina, te lleva a una pantalla de cierre donde podés dejar tu **reseña** (ver [1.11](#111-reseñas)).

**Grabación del audio con consentimiento.** Solo existe cuando el servidor tiene prendido `CONSULTATION_RECORDING_ENABLED` (apagado por defecto) y el cifrado configurado. Entonces, antes de entrar, **el paciente** decide: **Permitir y entrar** o **Entrar sin grabación**. Qué dice el texto: se graba **solo el audio, no el video**; el audio se guarda cifrado y se transcribe para armar un borrador de resumen que el profesional revisa antes de guardarlo en tu historia clínica; el audio se borra apenas se transcribe (o a las 72 horas si el proceso falla) y la transcripción se borra 30 días después de que el profesional valide o descarte el resumen. Es opcional y podés cambiar tu decisión hasta que empiece la consulta; si no aceptás, la consulta se hace igual. Mensaje si ya empezó: "La consulta ya empezó o el turno no está activo: la decisión no se puede cambiar."

> **En revisión.** La grabación del respaldo de la voz del paciente grabada por el profesional (ENG-268, PRs de backend #202 y de web #183) y el consentimiento de grabación en la app mobile (ENG-268, PR de mobile #87) **todavía no están en la versión vigente**. No se documentan acá.

| Mensaje | Qué pasó | Qué hacer |
| --- | --- | --- |
| "Pagá el turno para entrar a la consulta." / "La sala se abre cuando el pago está confirmado." | El turno está sin pagar. | Pagalo desde **Pagar el turno**. Si ya pagaste, puede demorar la confirmación. |
| "La sala se abre 10 minutos antes del turno." | Es muy temprano. | Esperá en la sala de espera: entrás sola/o. |
| "La videoconsulta de ese turno ya terminó." | Pasó la ventana de entrada. | Reservá otro turno. |
| "Ese turno ya no está activo, así que no tiene videoconsulta." | El turno se canceló o venció. | Mirá el estado en **Mis turnos**. |
| "No pudimos abrir la videoconsulta. Probá de nuevo en unos minutos." / "No pudimos abrir la sala de la videoconsulta. Probá de nuevo en unos minutos." | Falla del servicio de video. | Reintentá; si persiste, avisale al profesional. |
| "La sala de prueba no es válida. Intentá de nuevo." | Falló la prueba de dispositivos. | Reintentá. |

> **CAPTURA PENDIENTE:** Sala de espera de `/turnos/<id>/videoconsulta` con la cuenta demo de paciente y un turno demo confirmado; y el diálogo "¿Permitís grabar el audio de la consulta?" (con la grabación habilitada en el entorno de demostración).

### 1.9 Tu historia clínica y tus documentos

**Mi historia clínica** (`/mi-historia-clinica`) muestra las entradas que cargaron los profesionales que te atendieron. Cada una indica "Firmada por <profesional>" y queda sellada en una cadena de verificación (hash SHA-256): **no se puede borrar ni modificar**; una corrección es una entrada nueva. Podés filtrar entradas y **Exportar PDF**.

- **Quién vio mi historia clínica**: cada vez que un profesional abre tu historia queda registrado y nadie lo puede borrar. Si nadie la abrió: "Todavía nadie más que vos abrió tu historia clínica."
- **Documentos propios**: con **Subir documento** sumás estudios, informes, recetas o epicrisis de otros lugares (PDF, JPG o PNG hasta 10 MB; hasta 200 MB en total). Elegí el archivo, el tipo, un nombre ("Ponele un nombre al documento."), y opcionalmente fecha e institución. Los ven los profesionales que te atienden. Podés retirarlos: "Deja de verse para vos y para tus profesionales, pero queda registrado que lo subiste."
- **Resumen de salud (IPS)**: podés subir un resumen IPS (máximo 1 MB) y **Sumar a mi MediPass** los datos que quieras (alergias, medicación, condiciones). "Lo que ya tenías no se borra."

| Mensaje | Qué hacer |
| --- | --- |
| "Elegí el archivo que querés subir." | Seleccioná un archivo. |
| "Solo se pueden subir PDF, JPG, PNG o un resumen de salud IPS." | Convertí el archivo. |
| "El archivo no puede pasar los 10 MB." / "El resumen de salud no puede pasar 1 MB." / "El archivo está vacío." | Reducí o cambiá el archivo. |
| "La fecha no puede ser futura." | Corregí la fecha. |

> **En revisión.** El **borrador de historia clínica a partir de un PDF** (ENG-269, PR de backend #200 y de web #181, en borrador) y la **descarga en FHIR** (ENG-265) todavía no están disponibles y no se documentan acá.

> **CAPTURA PENDIENTE:** `/mi-historia-clínica` con la cuenta demo de paciente y entradas sintéticas, con "Quién vio mi historia clínica" abierto y la hoja "Subir un documento".

### 1.10 MediPass del paciente

El **MediPass** (`/medipass`) es tu ficha de emergencia: "Mostraselo a un médico de guardia: lo escanea con la cámara y ve tu información vital durante 30 minutos, sin instalar nada." Un médico lo consulta **sin cuenta** (ver la [sección 4](#4-consultante-externo-del-medipass-sin-cuenta)).

**Cargá tus datos de emergencia.**

1. Entrá a **MediPass** y bajá a **Tus datos de emergencia**. Tu nombre, edad y sexo siempre se ven; el resto lo prendés o apagás vos con un interruptor por bloque (también vale para quien ya está mirando).
2. Completá los bloques con **Agregar** o **Editar**: **Alergias** ("A qué", "Qué te pasa"), **Medicación** ("Remedio", "Dosis", "Nota"), **Condiciones** ("Condición", "Código (opcional)"), **Grupo sanguíneo y sexo** y **Contacto de emergencia** (nombre, vínculo y teléfono). Hasta 30 filas por lista.
3. Tocá **Guardar**. Aparece "Guardado: ya se ve en tu MediPass."
4. Tocá **Ver como lo ve un médico** para comprobar qué se muestra. Lo que apagaste aparece como "no compartido"; **tus consultas y estudios no se ven nunca**.

Si el MediPass está vacío, aparece "Tu MediPass está casi vacío. Si te escanean hoy, solo ven tu nombre y tu edad. Empezá por las alergias y un contacto."

**Mostrar el código.**

1. En la parte de arriba de **MediPass** hay un QR y un código de 8 caracteres (por ejemplo `ABCD-1234`).
2. El **código cambia cada 5 minutos** ("Se renueva en mm:ss") y **cada acceso dura 30 minutos**. Queda registrado quién entró.
3. Mostrale el QR al médico para que lo escanee con la cámara, o dictale el código.
4. En **Accediendo ahora** ves quién está mirando tu MediPass ("Entró con tu código" o "Entró con tu tarjeta", y su matrícula "verificada" o "declarada, sin verificar"). Para cortarlo tocá **Revocar** y confirmá con **Revocar acceso**: "{Nombre} deja de ver tu MediPass en este momento."
5. En **Quién abrió tu MediPass** queda el historial: nombre, matrícula si la dio, fecha y qué información vio. Si no hay accesos: "Nadie abrió tu MediPass todavía."

**Tarjeta de emergencia (para cuando no podés mostrar el código).** Es un QR fijo e impreso, para llevar en la billetera.

1. En **Tarjeta de emergencia** tocá **Generar mi tarjeta**.
2. Aparece el aviso "Guardala ahora. Por seguridad no la vamos a volver a mostrar: imprimila o sacale una foto y llevala en la billetera." **La tarjeta se muestra una sola vez.**
3. Tocá **Descargar PDF para imprimir** (`tarjeta-de-emergencia-medipass.pdf`, A4, recortar por la línea punteada) y después **Listo, ya la guardé**.
4. Si la perdés: **Desactivar**, o **Generar una nueva** (la anterior deja de funcionar en el acto y se corta el acceso de quien estuviera entrando con ella).

**Cuando el sistema dice no**

| Mensaje | Qué hacer |
| --- | --- |
| "Completá tu perfil para poder usar el MediPass." | Completá tu perfil de paciente ([1.3](#13-completar-tu-perfil-de-paciente)). |
| "No pudimos cargar tu código MediPass." + **Probá de nuevo** | Reintentá. |
| "No pudimos cortar el acceso. Probá de nuevo." | Reintentá la revocación. |
| "Ya se estaba generando una tarjeta. Recargá la página y probá de nuevo." | Recargá. |
| "No pudimos guardar el cambio, probá de nuevo." | Reintentá. |
| "Decí a qué sos alérgico" / "Falta el nombre del remedio" / "Falta el nombre de la condición" / "Falta el nombre del contacto" / "Falta el teléfono" | Completá el dato que falta. |

Cada vez que alguien abre tu MediPass te llega el aviso "Abrieron tu MediPass". Si no lo reconocés, cortá el acceso con **Revocar**.

> **CAPTURA PENDIENTE:** `/medipass` con la cuenta demo de paciente (perfil completo, datos de emergencia sintéticos cargados), mostrando el QR, el código y "Accediendo ahora" con una sesión de ejemplo.

### 1.11 Reseñas

Después de una consulta podés calificar al profesional.

1. Te lo pedimos de tres maneras: una tarjeta en tu panel ("¿Cómo fue tu consulta con {Nombre}?", con cinco estrellas) para las consultas de los últimos 30 días; la pantalla de cierre al salir de la videoconsulta ("¿Cómo te fue en tu consulta?"); y un mail unas 3 horas después de la consulta, que se manda una sola vez. También podés entrar al detalle del turno y tocar **Dejar una reseña**.
2. Elegí de 1 a 5 estrellas y, si querés, escribí un comentario de hasta 1000 caracteres.
3. Tocá **Enviar reseña**.

**La reseña se publica en el acto**, con tu nombre y la inicial de tu apellido. **Una sola por turno, y no se puede editar ni borrar.** Podés descartar la tarjeta del panel con la cruz ("No calificar la consulta con …"): no vuelve a aparecer. No hay moderación humana.

| Mensaje | Qué hacer |
| --- | --- |
| "Elegí de 1 a 5 estrellas." | Elegí una calificación. |
| "Tu comentario tiene palabras que no podemos publicar. Reformulalo sin insultos: las críticas son bienvenidas." | Reescribí el comentario. Lo que escribiste se conserva. |
| "Tu comentario no puede incluir links, mails ni teléfonos. Reformulalo, por favor." | Sacá los datos de contacto. |
| "Solo se puede reseñar una consulta que ya se hizo." | Esperá a que se haga la consulta. |
| "Ya dejaste una reseña para esta consulta." | No se puede repetir. |

> **CAPTURA PENDIENTE:** `/medipass` pendiente más abajo ya cubierta; ver también la pantalla de reseña en el cierre de la consulta ("¿Cómo te fue en tu consulta?").

### 1.12 Chat con tu profesional

El chat (`/mensajes`) habilita **después de un turno pagado** con ese profesional (un turno sin pagar, cancelado o liberado no lo habilita). Cualquiera de los dos puede iniciarlo, y hay una conversación por persona.

1. Entrá a **Mensajes** y tocá **Nuevo chat**. Elegí al profesional ("Podés escribirles a los profesionales con los que tuviste un turno.") o buscalo por nombre.
2. Escribí en "Escribile a {Nombre}…" y mandá con **Enter** (Shift+Enter hace un salto de línea) o con el botón **Enviar mensaje**. Hasta 2000 caracteres.
3. Para adjuntar tocá el clip ("Adjuntar una foto o un PDF (hasta 10 MB)"). Solo PDF, JPG o PNG, hasta 10 MB por archivo y **200 MB en total** por persona. Podés sumar un comentario opcional.
4. Los mensajes llegan en vivo y se marcan como "Leído". Tenés un aviso por conversación con mensajes sin leer.
5. **Borrar chat** lo saca de tu bandeja pero el otro lo sigue viendo: "los mensajes no se borran".

| Mensaje | Qué hacer |
| --- | --- |
| "Solo podés escribirle a alguien con quien tuviste un turno." | Reservá y pagá un turno primero. |
| "Todavía no tuviste turnos, así que no hay con quién chatear. El chat se habilita después de un turno pagado." | Ídem. |
| "Solo se pueden mandar PDF, JPG o PNG." / "El archivo está vacío." / "El archivo no puede pasar los 10 MB." | Cambiá el archivo. |
| "Los archivos que mandaste por chat no pueden pasar los 200 MB en total." | Ya no tenés espacio para adjuntar. |
| "Ese PDF trae contenido activo (como JavaScript o archivos adjuntos) y no lo aceptamos por seguridad. Abrilo, imprimilo como PDF y usá esa copia." | Generá una copia limpia. |
| "No pudimos revisar ese PDF (por ejemplo, porque está protegido con contraseña). Abrilo, imprimilo como PDF y usá esa copia." | Sacale la contraseña o imprimilo como PDF. |
| "El mensaje no puede superar los 2000 caracteres" | Acortá el mensaje. |
| "No pudimos conectar el chat en vivo." | Recargá; los mensajes se siguen enviando. |

> **Importante:** el chat **no es para urgencias**. En una urgencia llamá al 107 o andá a la guardia más cercana (así lo dicen los términos).

> **CAPTURA PENDIENTE:** `/mensajes` con la cuenta demo de paciente y una conversación sintética con un profesional demo.

### 1.13 Tus datos y tu privacidad (`/privacidad`)

Entrá a **Privacidad y datos**. Desde ahí:

1. **Descargar tus datos** (derecho de acceso): **Descargar mis datos** baja un archivo `mediconnect-mis-datos-AAAA-MM-DD.json` con tu cuenta, turnos y pagos, historia clínica completa, quién la leyó, MediPass, mensajes y reseñas. Si falla: "No pudimos preparar tus datos."
2. **Corregir tus datos** (rectificación): tus datos personales los corregís en **Mi perfil**. La historia clínica no se edita: "si una entrada tiene un error, el profesional que la escribió la corrige con una entrada nueva, y las dos quedan a la vista. Pedíselo por mensaje."
3. **Recordatorios por email**: el interruptor "Recibir recordatorios por email" apaga los avisos de 24 horas y 1 hora y el pedido de reseña. La confirmación de la reserva te sigue llegando.
4. **Verificación en dos pasos**: activala escaneando el QR con una app autenticadora y confirmando con el primer código.
5. **Dar de baja tu cuenta** (supresión). Antes, cancelá los turnos pendientes. Se borran tu email, teléfono y domicilio, tus datos de emergencia y tu MediPass, tus reseñas, tus documentos y tus avisos; **por ley se conservan** la historia clínica (10 años desde la última atención, Ley 26.529), la constancia de tu consentimiento y los pagos. Para confirmar tenés que escribir exactamente **ELIMINAR MI CUENTA** y tocar **Dar de baja mi cuenta**. No se puede deshacer.

| Mensaje | Qué hacer |
| --- | --- |
| "Tenés un turno pendiente. Cancelalo antes de dar de baja la cuenta." / "Tenés N turnos pendientes. Cancelalos antes de dar de baja la cuenta." | Cancelá los turnos pendientes y volvé a intentar. |
| "Escribí "ELIMINAR MI CUENTA" para confirmar." | Escribí la frase exacta. |
| "La baja de cuentas no está disponible en este momento. Escribinos y la hacemos a mano." | Escribí a soporte. |
| "Tus datos ya se borraron, pero no pudimos cerrar tu acceso. Probá de nuevo en unos minutos." | Reintentá: es seguro repetirlo. |

Plazos legales: 10 días corridos para responder un pedido de acceso y 5 días hábiles para una rectificación o supresión (Ley 25.326). No hay una pantalla separada para "oposición" más allá del interruptor de recordatorios.

> **CAPTURA PENDIENTE:** `/privacidad` con la cuenta demo de paciente: tarjetas "Descargar tus datos" y "Dar de baja tu cuenta".

### 1.14 Avisos que vas a recibir

La campana (**Avisos**) muestra tus últimos 30 avisos; **Marcar todas como leídas** los limpia. Además te llegan mails y, en la app mobile, notificaciones push:

- **Turno confirmado** (mail de confirmación) y **Pago acreditado**, cuando se acredita el pago.
- **Recordatorio 24 h** ("Tu turno es mañana") y **1 h** ("Tu turno empieza en una hora").
- **Cancelaciones y reembolsos**: "{Profesional} no va a poder atenderte", "Elegí qué hacer con tu turno", "Te devolvemos el 100 %", "Se acreditó tu reembolso".
- **Mensaje nuevo** del profesional.
- **Abrieron tu MediPass**.
- Pedido de reseña (solo por mail).

### 1.15 La app mobile: qué cambia y qué no existe

La app es **solo para pacientes** y **solo Android** (APK interno, no está en Google Play ni en App Store). Si un profesional o un administrador intenta ingresar ve: "La app de MediConnect es para pacientes. Si sos profesional o administrás la plataforma, ingresá desde la web."

**Navegación.** La barra de abajo tiene cinco pestañas: **Inicio**, **Turnos**, **MediPass** (al centro), **Reservar** y **Perfil**. Historia clínica, Mensajes y los avisos (la campanita, arriba a la derecha del Inicio) se abren desde el Inicio.

**Qué se hace igual, con otros nombres**

| Flujo | En la app |
| --- | --- |
| Registro | Pantalla "Crear cuenta" (subtítulo "Tu cuenta de paciente, gratis."). Mismos campos y reglas de contraseña. Después: "Revisá tu email" y botón **Ir a ingresar**. El enlace del mail abre la web, que confirma tu email; después ingresás desde la app. |
| Ingreso | "Ingresá a tu cuenta". Si tenés verificación en dos pasos: "Verificación en dos pasos" / **Verificar e ingresar** / **Volver**. Si venció: "Tu verificación venció. Ingresá de nuevo con tu email y contraseña." |
| Perfil | Pestaña **Perfil**: **Completar mis datos** (nombre, apellido, fecha de nacimiento `DD/MM/AAAA`, DNI, teléfono) y **Cargar mis datos de emergencia**. Mientras falte: "Todavía no completaste tus datos. Los necesitás para sacar turnos y usar tu MediPass." |
| Buscar | Pestaña **Reservar** ("Sacar un turno" / "Elegí con quién atenderte."), buscador "Nombre o especialidad" y filtros por precio y especialidad. Perfil del profesional con **Ver turnos disponibles**. |
| Reservar | "Elegí un horario" → hoja "¿Reservar el turno?" → **Reservar turno**. Luego "Reservaste tu turno" / "Se confirma cuando pagás." con **Pagar ahora**. |
| Pagar | "Pagar el turno" → **Pagar con MercadoPago** (tras un rechazo, **Reintentar el pago**). MercadoPago se abre en el navegador dentro de la app. Al volver, la pantalla "Esperando el pago" consulta sola hasta 60 segundos; si no llega, "Todavía no nos llegó la confirmación." y **Volver a consultar**. Si rechazan el pago: "MercadoPago rechazó el pago / Tu turno sigue reservado. Podés intentar de nuevo con otro medio de pago." |
| Mis turnos | Pestaña **Turnos**, con buscador y filtros. Detalle "Tu turno": **Pagar el turno**, **Entrar a la sala**, **Probar cámara y micrófono**, **Agregar al calendario**, **Escribirle a {nombre}**, **Reprogramar**, **Cancelar el turno**. |
| Cancelar / reprogramar | Hoja "¿Cancelar el turno?" con la devolución estimada y **Sí, cancelar el turno** / **Mantener el turno**. Reprogramar: "Reprogramar turno" → "¿Mover el turno?" → **Mover el turno**. Si cancela el profesional: **Elegir otro horario** o **Pedir el reembolso del 100 %**. |
| Videoconsulta | **Entrar a la sala** abre la sala en el navegador de la app y te pide la cámara y el micrófono. Al volver, la pantalla "Consulta terminada" te pide la reseña. |
| Historia clínica | Desde el Inicio (tile **Historia clínica**), solo lectura, con búsqueda y filtros. Cada entrada abre su detalle ("Registro sellado: no se puede editar ni borrar (Ley 26.529)."). |
| Documentos | Dentro de la historia clínica: **Mis documentos** → **Subir documento** (sacar una foto, elegir de la galería, elegir un PDF o un resumen de salud IPS). |
| MediPass | Pestaña **MediPass**: código y QR que se renuevan cada 5 minutos, **Accediendo ahora** con **Revocar**, "Quién abrió tu MediPass", "Lo que ve quien lo escanea" y **Tarjeta de emergencia**. |
| Chat | Inicio → **Mensajes**, o **Escribirle a {nombre}** desde un turno. Adjuntos de foto o PDF de hasta 10 MB. |
| Reseñas | Hoja "Dejar una reseña", desde la pantalla de cierre, las tarjetas "Calificá tu consulta" del Inicio o el detalle del turno. |
| Avisos | Campanita **Avisos** y notificaciones push (se piden con el diálogo "Avisos de mensajes"; se activan o desactivan en **Perfil** → "Avisos en este celular"). |

**Qué no existe en la app (hacelo desde la web)**

- **Recuperar o cambiar la contraseña**: el enlace "¿Olvidaste tu contraseña?" abre la web.
- **Activar o desactivar la verificación en dos pasos**: la app solo la usa si ya la activaste en la web.
- **Descargar tus datos**: "Privacidad y datos" → **Abrir en la web**. La **baja de cuenta** sí se puede hacer desde la app (frase `ELIMINAR MI CUENTA`).
- **Exportar a PDF la historia clínica** y **descargar el PDF de la tarjeta de emergencia**.
- **Pantalla de espera propia** de la videoconsulta: la sala de espera y la prueba de dispositivos son las de la sala web dentro del navegador. **Probar cámara y micrófono** abre una sala de prueba de una sola persona, sin turno, por 10 minutos.
- **Agregar al calendario con archivo**: la app abre un enlace de Google Calendar (hace falta una sesión de Google); no genera `.ics`.
- **Escáner del MediPass**: quien consulta tu MediPass usa la cámara de su propio teléfono y se abre en la web.

**Consentimiento de grabación en mobile.** En esta versión, cuando el servidor tiene prendida la grabación, la app muestra un aviso antes de entrar ("El audio de esta consulta se graba para tu historia clínica." con **Entrar a la sala** / **Ahora no**), pero **no registra tu decisión** y no graba tu voz desde el teléfono: el consentimiento y la grabación funcionan al entrar a la sala **desde la web**. La grabación desde mobile está **en revisión** (ENG-268).

**Mensajes de la app que difieren de la web**

| Mensaje | Qué hacer |
| --- | --- |
| "Tu sesión terminó. Iniciá sesión de nuevo." | Volvé a ingresar. |
| "No pudimos crear tu cuenta. Intentá de nuevo." | Reintentá. |
| "No pudimos abrir MercadoPago. Probá de nuevo." | Reintentá el pago. |
| "No pudimos iniciar el pago. Probá de nuevo." | Reintentá. |
| "Este turno ya no se puede pagar: se canceló o la reserva venció." | Reservá de nuevo. |
| "El turno ya no está reservado" — "Se liberó porque no se pagó a tiempo…" o "El pago se acreditó, pero el turno se canceló o se liberó mientras pagabas. Te devolvemos el pago entero por MercadoPago…" | Tocá **Reservar otro turno**; si pagaste, esperá la devolución. |
| "No pudimos abrir el navegador. Probá de nuevo." / "No se pudo abrir la videoconsulta." | Reintentá. |
| "Esa foto está en formato HEIC y no se puede subir. Sacala desde acá con la cámara o elegí una en JPG o PNG." | Cambiá el formato. |
| "Llegaste al máximo de documentos. Retirá alguno para subir otro." | Retirá un documento. |
| "No hay horarios libres" | Probá con otro profesional (**Buscar otro profesional**). |

> **CAPTURA PENDIENTE:** App mobile (APK, emulador Android) con la cuenta demo de paciente: Inicio, pantalla "Elegí un horario", "Pagar el turno" (antes de abrir MercadoPago), pestaña MediPass con el QR, y el detalle de un turno confirmado.
## 2. Profesional

El profesional usa MediConnect **solo desde la web**. **No existe app mobile para profesionales** (ADR-017 y el addendum de alcance mobile): la app es solo del paciente. Si un profesional intenta ingresar a la app ve "La app de MediConnect es para pacientes. Si sos profesional o administrás la plataforma, ingresá desde la web."

Menú de la web, en este orden: **Panel**, **Mi agenda**, **Mis turnos**, **Mis pacientes**, **Mensajes**; y abajo **Mi perfil público**, **Mis reseñas**, **Mis cobros**, **Privacidad y datos**.

### 2.1 Qué podés hacer y qué no

**Podés:** registrarte, cargar tu perfil público y tu precio, definir tu agenda y tus bloqueos, definir tu política de cancelación, ver y cancelar tus turnos, atender la videoconsulta, cargar y corregir entradas en la historia clínica de tus pacientes, revisar el resumen con IA (si la grabación está habilitada), chatear con tus pacientes, responder reseñas, vincular tu cuenta de cobro de MercadoPago y ver tus cobros.

**No podés:**

- **Aparecer en el catálogo ni recibir reservas sin la matrícula validada por el equipo.** Con la matrícula pendiente, rechazada o con la cuenta suspendida, tu perfil no aparece y nadie puede reservarte. Sí podés iniciar sesión y dejar todo preparado (perfil, precio, foto, agenda, política de cancelación, cuenta de MercadoPago).
- **Reservar turnos como paciente** con la cuenta de profesional: "Las reservas son para cuentas de paciente. Tenés la sesión abierta como profesional."
- **Editar ni borrar entradas de la historia clínica.** Solo se puede agregar una **corrección** a una entrada que firmaste vos, y la original se conserva.
- **Ver el historial de accesos a la historia clínica**: lo ve el paciente.
- **Ver la historia clínica de un paciente con el que no tenés ni tuviste un turno**: "Solo podés ver la historia clínica de un paciente con el que tenés un turno."
- **Editar ni borrar las reseñas** que te dejan. Solo podés responderlas.
- **Usar una app mobile.**

### 2.2 Registrarte y que validen tu matrícula

**Pasos**

1. Entrá a `/registro/profesional` ("Tu consultorio, tu agenda y tus pacientes.").
2. Completá **Nombre** y **Apellido** (de 2 a 60 caracteres), **Especialidad** ("Elegí tu especialidad"), **Número de matrícula** (por ejemplo `MP-12345`), **Jurisdicción de la matrícula** ("Elegí dónde estás matriculado": Nación, CABA o una provincia), **DNI** (7 u 8 dígitos), **Email**, **Contraseña** y **Confirmar contraseña**.
3. Marcá la aceptación de los textos legales.
4. Tocá **Crear cuenta profesional**. Aparece "Revisá tu email" / "Te enviamos un enlace para confirmar tu cuenta."
5. Confirmá tu email con el enlace. Vas a ver "Tu email quedó confirmado. Ya podés ingresar…".
6. Ingresá. Mientras tu matrícula no esté validada, el panel dice **"Tu matrícula está en validación"** / "El equipo de MediConnect la revisa a mano. Hasta que la aprobemos, tu perfil no aparece en el catálogo y nadie puede reservarte."
7. Cuando el equipo la valida te llega un mail ("Tu matrícula fue validada") y tu perfil pasa a estar visible **si tiene precio y agenda**.

**Cómo se valida la matrícula (qué es automático y qué no).** El DNI que cargás "lo usamos solo para verificar tu matrícula en el registro nacional (REFEPS). No se muestra en tu perfil público."

- **Automático:** al registrarte, el sistema consulta el REFEPS (Ministerio de Salud, vía SISA) en segundo plano. Eso **solo deja una evidencia** para quien revisa: no cambia tu estado. Después de validada, el sistema vuelve a consultar tu matrícula cada 7 días; si el REFEPS cambia lo que informa, **no te suspende solo**: la marca "a revisar" para que decida una persona.
- **Manual:** **la decisión de validar o rechazar la toma siempre una persona del equipo** (la pantalla de registro lo dice así: "Tu matrícula se valida a mano"). También son manuales las jurisdicciones que no informan al REFEPS, los registros sin DNI y los casos en que SISA no responde. Si el servidor no tiene las credenciales de SISA, todo el chequeo es manual.

**Estados de tu matrícula**

| Estado (chip) | Qué ves | Qué significa y qué hacer |
| --- | --- | --- |
| **En validación** | "Tu matrícula está en validación" | Esperá. Mientras tanto cargá tu perfil, precio, agenda y cuenta de cobro. |
| **Verificada** | "Tu perfil aparece en el catálogo y los pacientes pueden reservarte." | Todo habilitado. |
| **Rechazada** | "Tu matrícula fue rechazada" / "Escribinos para revisar el caso. Tu perfil no aparece en el catálogo." | Te llega un mail con el motivo ("No pudimos validar tu matrícula"). Escribí al equipo; la decisión no se revierte desde la pantalla. |
| **Suspendida** | "Tu cuenta está suspendida" / "Tu perfil no aparece en el catálogo y no podés recibir turnos nuevos." | Los turnos pendientes se cancelan con reembolso del 100 % a quienes pagaron. Escribí al equipo. |

**Cuando el sistema dice no**

| Mensaje | Qué hacer |
| --- | --- |
| "El número de matrícula no tiene un formato válido" | De 3 a 20 caracteres: letras, números, puntos, barras o guiones. |
| "Elegí la jurisdicción que otorgó tu matrícula" / "Elegí tu especialidad" | Elegí una opción de la lista. |
| "El DNI debe tener 7 u 8 dígitos (sin puntos ni letras)" | Corregilo. |
| "El nombre debe tener al menos 2 caracteres" / "El nombre es demasiado largo" | Corregilo. |
| "No pudimos cargar las especialidades." | Tocá **Reintentar**. |
| "No pudimos completar el registro. Intentá de nuevo." | Reintentá en unos minutos. |
| "Email o contraseña incorrectos." / "Demasiados intentos. Probá de nuevo en unos minutos." | El mensaje es el mismo si tu cuenta no está confirmada. Ver [1.2](#12-registrarte-e-ingresar). |

> **CAPTURA PENDIENTE:** Panel del profesional (`/profesional`) con la cuenta demo de profesional con matrícula pendiente, mostrando "Tu matrícula está en validación"; y otra captura con la cuenta demo validada.

### 2.3 Tu perfil público (`/perfil`)

1. Entrá a **Mi perfil público**.
2. En **Tu foto y tu presentación** tocá **Cambiar foto** (JPG, PNG o WEBP; el sistema la reduce solo, pero tiene que quedar de hasta 2 MB) y escribí tu **biografía** (hasta 500 caracteres).
3. En **Especialidades** elegí hasta 3.
4. En **Formación** tocá **+ Agregar título** (hasta 10; título e institución de 2 a 150 caracteres y año desde 1950 hasta hoy).
5. En **Precio de consulta (ARS)** ingresá tu precio (hasta 2 decimales). Abajo ves **"Lo que te queda de cada consulta"**: primera consulta de un paciente y consultas siguientes, con la comisión de MediConnect descontada. "El paciente paga {precio}, sin cargos extra."
6. Tocá **Guardar cambios**. Aparece "Perfil guardado ✓".

No hay botón "publicar": tu perfil aparece en el catálogo cuando la **matrícula está validada**, tenés **precio** y tenés **agenda**. El panel te va marcando lo que falta ("Publicá tu precio de consulta", "Definí tus horarios de atención", "Elegí tus especialidades", "Escribí tu bio"). Si vaciás el precio, nadie puede reservarte.

| Mensaje | Qué hacer |
| --- | --- |
| "La foto debe ser JPG, PNG o WEBP." / "La foto no puede superar los 2 MB." / "Elegí una imagen de menos de 12 MB." | Usá otra imagen. |
| "No pudimos subir la foto. Probá de nuevo en unos minutos." | Reintentá. |
| "Podés elegir hasta 3 especialidades" / "Podés cargar hasta 10 títulos" | Quitá alguna. |
| "El precio no puede ser negativo" / "El precio puede tener hasta 2 decimales" / "Ingresá un precio válido" | Corregí el precio. |
| "La bio no puede superar los 500 caracteres" | Acortá el texto. |
| "Tenés cambios sin guardar." | Guardá antes de salir. |
| "No pudimos calcular lo que te queda. Probá de nuevo en un rato." | Reintentá más tarde. |

### 2.4 Tu agenda semanal y tus bloqueos (`/profesional/agenda`)

**Agenda semanal**

1. Entrá a **Mi agenda**, sección **Días y horarios de atención**.
2. Activá los días que atendés. Un día nuevo arranca de 09:00 a 13:00 con turnos de 30 minutos. Elegí la duración del turno (15, 30, 45 o 60 minutos). Con **+ Agregar franja** sumás una franja más el mismo día (por ejemplo mañana y tarde).
3. Mirá el contador ("N turnos") y el total semanal ("N turnos por semana, antes de los bloqueos").
4. Tocá **Guardar agenda**. Aparece "Agenda guardada."

Los pacientes ven tu agenda hasta **60 días adelante** y solo pueden reservar con al menos **15 minutos de anticipación**. Cambiar la agenda no toca los turnos ya reservados. Una franja que no entra un turno completo no genera ninguno.

| Mensaje | Qué hacer |
| --- | --- |
| "{Día}: la hora de fin (…) tiene que ser posterior a la de inicio (…)." | Corregí las horas. |
| "{Día}: las franjas A y B se superponen." | Juntá o separá las franjas. |
| "{Día}: la franja de X a Y es más corta que un turno de N min, así que no genera ninguno." | Alargá la franja o achicá el turno. |
| "No se pueden definir más de 28 franjas por semana" | Reducí la cantidad de franjas. |
| "No pudimos guardar tu agenda. Probá de nuevo en unos minutos." | Reintentá. |

**Bloqueos puntuales** (feriados, licencias, un rato del día)

1. En **Bloqueos puntuales** elegí la **Fecha** y, si querés bloquear solo una franja, **Desde** y **Hasta** (sin horario se bloquea el día completo). Podés sumar un **Motivo (opcional)** de hasta 200 caracteres.
2. Tocá **Agregar bloqueo**. "Bloqueo agregado."
3. **Si en ese horario ya hay turnos tomados**, el sistema te avisa antes: "Ese horario tiene un turno tomado" (o "N turnos tomados"). Tenés que escribir un **Motivo para los pacientes** (de 10 a 500 caracteres) y confirmar con **Bloquear y cancelar el turno** (o "…los turnos"). Los pacientes que ya pagaron pueden elegir otro horario tuyo sin volver a pagar o pedir el reembolso del 100 %; las reservas sin pagar se cancelan. A todos se les avisa. Borrar el bloqueo después **no** devuelve esos turnos.

| Mensaje | Qué hacer |
| --- | --- |
| "Elegí una fecha" | Completá la fecha. |
| "Indicá las dos horas para bloquear una franja, o ninguna para el día completo." | Completá las dos horas o ninguna. |
| "Ya tenés un bloqueo que se superpone con ese horario ese día." | Borrá o ajustá el anterior. |
| "Contales a los pacientes por qué cancelás: el motivo es obligatorio." | Escribí el motivo (10 a 500 caracteres). |
| "Un turno de ese horario cambió mientras lo bloqueabas. Revisá la lista y probá de nuevo." | Volvé a intentar. |

### 2.5 Tu política de cancelación (`/profesional/agenda`)

La política define **cuánto le devolvés a un paciente que cancela un turno pagado**, según la anticipación. Los pacientes la ven antes de reservar y al cancelar, y **queda fija en cada turno desde que se reserva**.

1. En **Política de cancelación** (muestra "Por defecto" si no la cambiaste: 100 % hasta 24 horas antes y 50 % hasta 6 horas antes) completá:
   - **Devolución total si cancela con al menos** (horas),
   - **Devolución parcial si cancela con al menos** (horas),
   - **Porcentaje de la devolución parcial**.
2. Mirá **"Así la ve el paciente"**.
3. Tocá **Guardar política**. "Guardamos tu política."

**Límites de MediConnect:** la devolución total tiene que aplicar **al menos desde 24 horas antes** del turno (podés pedir menos anticipación, no más); la parcial es de **al menos el 30 %**; y la devolución total tiene que pedir más anticipación que la parcial. **Si cancelás vos un turno, el paciente siempre recupera el 100 %.**

| Mensaje | Qué hacer |
| --- | --- |
| "La devolución total tiene que aplicar al menos desde 24 horas antes del turno: podés pedir menos anticipación, no más." | Bajá las horas a 24 o menos. |
| "La devolución parcial tiene que ser de al menos el 30 %." | Subí el porcentaje. |
| "La devolución total tiene que pedir más anticipación que la parcial: si no, la parcial nunca se aplica." | Ajustá las horas. |
| "El porcentaje tiene que estar entre 0 y 100." | Corregí el porcentaje. |
| "No pudimos guardar la política. Probá de nuevo en unos minutos." | Reintentá. |

> **CAPTURA PENDIENTE:** `/profesional/agenda` con la cuenta demo de profesional validada: agenda semanal con dos franjas, un bloqueo y la política de cancelación con la vista "Así la ve el paciente".

### 2.6 Tus turnos y la videoconsulta

**Mis turnos** (`/mis-turnos`) lista tus turnos en "Próximo turno", "Próximos" y por mes, con búsqueda "Buscar por paciente" y filtros. Los estados son: **Sin pagar**, **Confirmado**, **Completado**, **Cancelado**, **Liberado por falta de pago**, **No asistió** y **A reprogramar**. Tocá **Ver detalle** para ver "Qué pasó" y las acciones. En cada turno ves **"Lo que te queda"**: precio, comisión de MediConnect (con el porcentaje de primera consulta o de seguimiento), cargo de MercadoPago y saldo descontado.

**Atender la videoconsulta**

1. En **Mis turnos** o en el detalle del turno confirmado tocá **Entrar a la sala** (o **Esperar en la sala**). La sala **abre 10 minutos antes** del turno y podés entrar hasta **15 minutos después** del final.
2. Antes de la hora, la **Sala de espera** muestra la cuenta regresiva y entrás solo o sola apenas se abre. Aprovechá para **Probar cámara y micrófono** (una sala solo tuya, que se cierra a los 10 minutos) y para abrir la historia clínica del paciente ("Abrir la historia clínica").
3. Durante la consulta ves la barra **En consulta** con el cronómetro y si el audio está **Grabando audio** o **Sin grabar**, y el panel **Ficha del paciente** (alergias, medicación y condiciones).
4. Al terminar tocá **Finalizar**. Si todavía no es la hora de fin: "Todavía no es la hora de fin del turno. Si finalizás, el turno queda completado y ya no se puede volver a entrar a la sala." Confirmá con **Sí, finalizar**.
5. Se abre **Evolución de la consulta**: cargá la entrada de historia clínica ([2.7](#27-la-historia-clínica-de-tus-pacientes)) o, si hay un resumen con IA, revisalo ([2.8](#28-el-resumen-con-ia-de-la-consulta)).

**Grabación del audio.** Solo funciona si el servidor tiene prendida `CONSULTATION_RECORDING_ENABLED` y el cifrado (apagada por defecto). **El consentimiento es solo del paciente**: vos no ves ninguna pantalla de consentimiento. Se graba solo el audio, no el video, y cada navegador graba su propia pista, solo cuando están los dos en la sala. Si no está habilitada: "Esta consulta no se está grabando." Avisos que podés ver: "Se está grabando el audio de esta consulta para generar la transcripción y el resumen clínico…", "Tu audio todavía no se está grabando: empieza cuando estén los dos en la sala." y "Tu audio no se graba en esta pestaña: tenés la consulta abierta en otra, que es la que graba."

> **En revisión.** La sala propia del profesional con pista de respaldo de la voz del paciente (ENG-268) **no está disponible**: hoy la videoconsulta es solo la sala de video estándar (Daily), una por turno, de hasta 2 personas, sin chat de la sala.

**Cancelar un turno vos**

1. En el detalle del turno tocá **Cancelar turno**. (No hay botón de cancelar en la lista.)
2. Escribí el **Motivo** (de 10 a 500 caracteres; el paciente lo ve en el aviso).
3. Confirmá con **Sí, cancelar el turno**. Si estaba pagado: "{paciente} ya lo pagó: va a poder elegir otro horario tuyo sin volver a pagar o pedir el reembolso del 100 %. No se le cobra ninguna penalidad." El turno pasa a **A reprogramar** con **48 horas** de plazo (o hasta la hora original del turno, lo que ocurra antes); si no elige, se le devuelve el 100 % solo. Si estaba sin pagar, se cancela.

**Marcar "No asistió".** Desde la hora del turno hasta 24 horas después del final, si **vos entraste a la sala y el paciente no**: **Marcar como no asistió** → "¿El paciente no se presentó?" → **Sí, no asistió**. "El turno queda como no asistió y no se reembolsa."

**Informar una falla técnica.** Si la consulta se hizo pero no se pudo completar: **La consulta no se pudo hacer** → "¿La consulta no se pudo hacer?" → escribí **Qué pasó** (10 a 500 caracteres) → **Sí, informar la falla**. Solo hasta 24 horas después del final. Deja de contar como completada y el paciente elige otro horario o el reembolso.

**Si nadie cierra la consulta**, el sistema la cierra solo pasada la ventana: entraron los dos → Completado; solo entraste vos → No asistió; vos no entraste → **A reprogramar** (el paciente elige otro horario o el reembolso) y te avisa "No te conectaste a una consulta".

| Mensaje | Qué pasó | Qué hacer |
| --- | --- | --- |
| "El paciente todavía no pagó este turno." / "La sala se abre cuando el pago está confirmado." | Turno sin pagar. | No se puede atender hasta que se pague. |
| "La sala se abre 10 minutos antes del turno." | Muy temprano. | Esperá en la sala de espera. |
| "La videoconsulta de ese turno ya terminó." | Pasó la ventana. | Cerrá con las acciones del turno si hace falta. |
| "No pudimos abrir la sala de la videoconsulta. Probá de nuevo en unos minutos." | Falla del servicio de video. | **Reintentar**; si persiste, informá la falla técnica. |
| "Contale al paciente por qué, en al menos 10 caracteres." | Falta el motivo. | Completalo. |
| "Ese turno ya empezó o ya pasó: no se puede cancelar." | Ya empezó. | Usá las acciones de cierre. |
| "No entraste a la sala de este turno, así que no se puede marcar que el paciente no asistió." | Vos no entraste. | No corresponde marcarlo. |
| "El paciente entró a la sala, así que no se puede marcar como no asistido." | El paciente sí entró. | No corresponde. |
| "Pasaron más de 24 horas desde el turno: ya no se puede cerrar." | Venció el plazo. | Escribí al equipo. |
| "Todavía no entraste a la sala de esta consulta." / "El paciente no entró a la sala. Si no se presentó, marcalo como no asistió." | No se puede finalizar sin que estén los dos. | Marcá "no asistió" si corresponde. |
| "El turno cambió de estado mientras lo hacías. Actualizá la pantalla." | Se movió mientras operabas. | Recargá y reintentá. |

> **CAPTURA PENDIENTE:** `/turnos/<id>` (detalle) con la cuenta demo de profesional validada y un turno confirmado de un paciente demo: acciones disponibles y "Lo que te queda". Otra: la Sala de espera de `/turnos/<id>/videoconsulta`.

### 2.7 La historia clínica de tus pacientes

La historia clínica de un paciente (`/pacientes/<id>/historia-clinica`) se abre desde el detalle del turno (**Historia clínica**), desde **Mis pacientes** (**Ver historia clínica**) o desde la sala de espera.

- **Ves** la historia completa, incluidas las entradas de otros profesionales, **si tenés un turno** reservado, confirmado o completado con ese paciente (o si ya firmaste una entrada). Sin turno solo ves lo que firmaste.
- **Escribís** solo si atendiste (o tenés turno) con el paciente.
- **Cada vez que abrís la historia queda registrado** (nadie puede borrarlo) y el paciente lo ve en "Quién vio mi historia clínica". Descargar el PDF también queda registrado.

**Cargar una entrada**

1. Tocá **Agregar entrada**.
2. Elegí el tipo: **Consulta**, **Diagnóstico**, **Prescripción** o **Estudio**.
3. Completá **Motivo de consulta** (obligatorio, hasta 2000 caracteres), **Evolución y hallazgos** (5000), **Diagnóstico** (2000) y **Plan e indicaciones** (5000).
4. Tocá **Guardar en la historia clínica**. **No se puede editar ni borrar**: queda firmada por vos y sellada en una cadena de verificación.

**Corregir una entrada.** Solo quien la firmó puede corregirla, y solo la corrección más reciente.

1. En la entrada tocá **Corregir esta entrada**.
2. Escribí **Qué estás corrigiendo** (obligatorio, hasta 1000 caracteres: explica por qué hay dos registros) y completá los campos corregidos.
3. Tocá **Guardar la corrección**. La original se conserva sin cambios, y las dos quedan vinculadas ("Corregida").

También podés buscar, filtrar por tipo y **Descargar PDF**.

| Mensaje | Qué hacer |
| --- | --- |
| "El motivo es obligatorio." | Completá el motivo de consulta. |
| "Solo podés ver la historia clínica de un paciente con el que tenés un turno." | No tenés relación con ese paciente: no podés abrirla. |
| "Solo podés escribir en la historia clínica de un paciente al que atendiste." | Solo escribís si atendiste al paciente. |
| "Solo el profesional que firmó una entrada puede corregirla. Si el dato es tuyo y está mal, agregá una entrada nueva." | Agregá una entrada nueva. |
| "Esa entrada ya tiene una corrección. Corregí la corrección más reciente, así queda claro cuál es el dato vigente." | Corregí la entrada más reciente. |
| "Hay que indicar qué se está corrigiendo y por qué" | Completá el motivo de la corrección. |
| "La historia clínica está recibiendo otra entrada en este momento. Probá de nuevo." | Reintentá. |
| "No pudimos registrar el acceso a la historia clínica, así que no la mostramos. Probá de nuevo en unos minutos." | Reintentá: si no se puede registrar el acceso, no se muestra. |

> **En revisión.** El **borrador de historia clínica a partir de un PDF** del paciente (ENG-269, en borrador) y la **exportación FHIR** (ENG-265) todavía no existen en la versión vigente.

> **CAPTURA PENDIENTE:** `/pacientes/<id>/historia-clinica` con la cuenta demo de profesional y un paciente demo con entradas sintéticas (una corregida), y el modal "Agregar una entrada".

### 2.8 El resumen con IA de la consulta

Cuando la grabación está habilitada y el paciente aceptó, el sistema transcribe el audio y arma un **borrador** de la evolución que **vos revisás antes de que entre a la historia clínica**. Nada se guarda sin tu aprobación.

1. Terminada la consulta, el sistema prepara el borrador (puede tardar unos minutos). Cuando está listo recibís el aviso **"Resumen listo para revisar"** en la campanita y una alerta de 20 segundos con **Revisar el resumen**.
2. Entrá a `/consultas/<id>/resumen-ia` ("Resumen de la consulta"). Mientras se prepara: "Estamos preparando el resumen de la consulta. Puede tardar unos minutos: te avisamos cuando esté listo para revisar."
3. Leé el banner: "Borrador generado con IA. Revisalo y corregí lo que haga falta: lo que guardes queda en la historia clínica firmado por vos, marcado como asistido por IA, y no se puede editar ni borrar."
4. Si aparece **"Revisá estos términos que interpretó la IA"**, confirmá que sean los correctos.
5. Editá **Motivo de consulta** (obligatorio), **Evolución y hallazgos**, **Diagnóstico** y **Plan e indicaciones**. Podés abrir **Ver la transcripción**.
6. Tocá **Guardar en la historia clínica** (queda con la marca **Asistida por IA**) o **Descartar** (confirmá con **Descartar**; no queda nada y cargás la evolución a mano).

El borrador sin revisar se descarta solo a los **30 días**. El audio se borra apenas se transcribe (o a las 72 horas si falla) y la transcripción 30 días después de que valides o descartes.

| Mensaje | Qué hacer |
| --- | --- |
| "Esta consulta no se grabó, así que no hay resumen con IA." | Cargá la evolución a mano. |
| "No pudimos preparar el resumen. {motivo}" | Tocá **Volver a intentar** si aparece; si no, **Escribir la evolución yo**. Motivos posibles: "No encontramos la grabación de la consulta.", "En la grabación no se escuchan voces para transcribir.", "No pudimos transcribir la grabación.", "El servicio de resumen no respondió.", "El resumen salió incompleto.", "Algo falló de nuestro lado.", y "No pudimos ocultar todos los datos personales de la transcripción, así que no la mandamos a resumir." |
| "Esta consulta ya tiene una evolución en la historia clínica. Descartá el resumen." | Descartá el borrador. |
| "El audio de esta consulta ya se borró (se guarda hasta 72 h). Escribí la evolución a mano." | Cargá la evolución a mano. |
| "El borrador venció porque pasaron 30 días sin revisarlo. No quedó nada en la historia clínica." | Cargá la evolución a mano. |
| "Este resumen ya no está pendiente de revisión. Actualizá la pantalla." | Recargá. |

> **CAPTURA PENDIENTE:** `/consultas/<id>/resumen-ia` con la cuenta demo de profesional y un resumen en estado listo con datos sintéticos.

### 2.9 Cobros y cuenta de cobro

**Cuenta de cobro de MercadoPago** (`/profesional/cobros`, tarjeta **Cuenta de cobro**).

1. Entrá a **Mis cobros**.
2. En **Cuenta de cobro** marcá la casilla "Acepto los términos de cobro: MediConnect descuenta su comisión de cada pago (… % en la primera consulta de cada paciente y … % en las siguientes), y las deudas por reembolsos se descuentan de mis próximos cobros." (los porcentajes los define el equipo y se leen de la pantalla).
3. Tocá **Vincular MercadoPago**. Entrás a MercadoPago con tu usuario y autorizás a MediConnect a cobrar en tu nombre; volvés a la misma pantalla.
4. Estados: **Vinculada**, **Sin permiso**, **Con problemas** o **Sin vincular**.

| Mensaje al volver de MercadoPago | Qué hacer |
| --- | --- |
| "Listo: tu cuenta de MercadoPago quedó vinculada." | Nada. |
| "Cancelaste la vinculación en MercadoPago." / "El pedido de vinculación venció. Volvé a intentarlo." / "MercadoPago no confirmó la vinculación. Volvé a intentarlo." | Volvé a vincular. |
| "Esa cuenta de MercadoPago ya está vinculada a otro profesional." | Usá otra cuenta. |
| "No cambiamos la cuenta: tenés turnos pagados con la actual que todavía se pueden cancelar, y sus reembolsos salen de ella." | Esperá a que esos turnos pasen o se cancelen. |
| "La vinculación con MercadoPago todavía no está habilitada. Te avisamos cuando puedas hacerlo." | El servidor no la tiene habilitada: esperá el aviso. |
| "MercadoPago ya no nos deja cobrar en tu cuenta (se quitó el permiso). Volvé a vincularla…" / "No pudimos renovar el acceso a tu cuenta de MercadoPago. Lo reintentamos solos; si sigue así, volvé a vincularla." | Volvé a vincular. |

**Desvincular.** **Desvincular** → "¿Desvincular tu cuenta de MercadoPago?": "Mientras no vincules otra cuenta, tus pacientes no van a poder pagar turnos nuevos. Los turnos ya pagados no cambian." **No se puede desvincular ni cambiar la cuenta mientras tengas turnos pagados que todavía se pueden cancelar**: "Tenés 1 turno pagado que todavía se puede cancelar. Vas a poder desvincular la cuenta cuando ese turno pase o se cancele." (con "N turnos" si son más).

**Cobro dividido (`PAYMENTS_SPLIT_ENABLED`).** Es un interruptor del servidor, **apagado por defecto**; no podemos confirmar su valor en producción.

| | Con el flag **apagado** | Con el flag **prendido** |
| --- | --- | --- |
| Adónde va el pago | A la cuenta de la plataforma (la comisión se calcula y descuenta igual). | Directo a **tu** cuenta de MercadoPago, con la comisión retenida. |
| Vincular tu cuenta | Opcional. | **Obligatoria para aparecer en el catálogo y recibir reservas.** |
| Aviso | Si hay fecha anunciada: "Desde el DD/MM necesitás tu cuenta de MercadoPago vinculada para recibir reservas." | "Tu perfil no aparece en el catálogo hasta que vincules tu cuenta de MercadoPago." |

El aviso aparece en el **Panel** y en **Mis cobros** mientras tu cuenta esté sin vincular o sin permiso. Si un paciente quiere reservarte y no tenés una cuenta que sirva, ve: "Este profesional todavía no puede recibir pagos. Probá más tarde."

**Mis cobros.** Elegí el **Período** (Por mes, Últimos 30 días, Últimos 90 días, Este año o Elegir fechas, hasta un año) y filtrá por estado (Cobrado, Reembolsado en parte, Reembolsado, Reembolso pendiente, Contracargo) y paciente. Arriba ves **Cobrado**, **Reembolsado**, **Comisión y costos** y **Neto**. La tabla muestra monto, reembolso, comisión, "Cargo de MercadoPago" y neto, y si el dinero está **Disponible** o "Se libera el {fecha}". **Exportar a Excel** baja `mis-cobros-<desde>-a-<hasta>.xlsx`.

- **Comisión:** 10 % en la primera consulta de un paciente con vos y 5 % en las siguientes (valores por defecto; los define el equipo y se congelan en cada turno al reservarse). El paciente paga el precio publicado: la comisión la absorbés vos. El cargo de MercadoPago se descuenta aparte, al acreditarse el pago.
- **Deuda con MediConnect.** Si la plataforma le devolvió plata a un paciente porque tu cuenta no podía, se crea una deuda: "Debés {saldo} por reembolsos que les hicimos a tus pacientes cuando tu cuenta de MercadoPago no tenía saldo. Lo vamos descontando de tus próximos cobros…". Podés transferirlo y avisar al equipo para que lo registre. Si no se salda antes de la fecha indicada, tu perfil deja de aparecer en el catálogo hasta que se salde.
- **Contracargo.** Si un paciente desconoce un pago ante su banco, el cobro figura como **Contracargo** y recibís el aviso "Un paciente desconoció un pago".

| Mensaje | Qué hacer |
| --- | --- |
| "Elegí las dos fechas." / "La fecha de inicio tiene que ser anterior a la de fin." / "Elegí un rango de hasta un año." | Corregí el período. |
| "Ningún cobro coincide con los filtros" | Tocá **Limpiar filtros**. |
| "Solo los profesionales tienen cobros." | Estás con otra cuenta. |

> **CAPTURA PENDIENTE:** `/profesional/cobros` con la cuenta demo de profesional validada, con la cuenta de cobro "Sin vincular" y cobros sintéticos en la tabla.

### 2.10 Mis pacientes, mensajes y reseñas

**Mis pacientes** (`/profesional/pacientes`). Lista a los pacientes que tienen o tuvieron turnos con vos. Buscá por nombre o apellido ("Buscar por nombre o apellido"), filtrá por "Próximo turno" y "Última consulta", ordená las columnas y tocá **Ver historia clínica**. **Exportar a Excel** baja `mis-pacientes-<fecha>.xlsx`. Vacío: "Todavía no atendiste pacientes".

**Mensajes** (`/mensajes`). Funciona como se explica en [1.12](#112-chat-con-tu-profesional): el chat se habilita después de un turno **pagado** con el paciente, y cualquiera de los dos puede iniciarlo. Los avisos de chat te llegan por la campanita (la web del profesional no tiene notificaciones push).

**Mis reseñas** (`/profesional/resenas`). Ves el promedio y cada reseña publicada. **No podés editar ni borrar una reseña**, pero sí **responderla**:

1. Tocá **Responder**.
2. Escribí tu respuesta (hasta 1000 caracteres). Aviso: "No incluyas datos de salud ni información que identifique al paciente."
3. Tocá **Publicar respuesta**. Se publica en tu perfil apenas la guardás. Después podés **Editar** o **Borrar** tu respuesta ("¿Borrar tu respuesta?": la reseña del paciente sigue publicada).

| Mensaje | Qué hacer |
| --- | --- |
| "La respuesta no puede estar vacía." / "La respuesta no puede pasar los 1000 caracteres." | Corregí el texto. |
| "Tu respuesta tiene palabras que no podemos publicar. Reformulala, por favor." | Reescribila sin insultos. |
| "Tu respuesta no puede incluir links, mails ni teléfonos." | Sacá esos datos. |
| "Solo se puede responder una reseña publicada." | Esa reseña no está publicada. |

Las reseñas **no tienen moderación** y no existe el reporte de una reseña desde la pantalla: si una reseña tiene que bajarse, escribile al equipo.

### 2.11 Tus datos y tu privacidad

Entrá a **Privacidad y datos**. Podés **descargar tus datos** (tu perfil y tus turnos), activar la **verificación en dos pasos** y **dar de baja tu cuenta**. Al darte de baja se borran tu perfil público, tu agenda y tus datos de cobro, y quedás suspendido; **por ley se conservan las entradas de historia clínica que firmaste** (Ley 26.529) y los pagos. Antes tenés que cancelar tus turnos pendientes: "Tenés N turnos pendientes. Cancelalos antes de dar de baja la cuenta." La confirmación es escribir **ELIMINAR MI CUENTA**.

**Verificación en dos pasos.** Opcional: **Activar verificación en dos pasos** → escaneá el QR con una app autenticadora → escribí el primer código de seis números → **Activar**. Desde ahí el ingreso pide el código. Con 5 códigos incorrectos seguidos, el segundo paso se bloquea 15 minutos. **No hay códigos de respaldo**: si perdés el teléfono, el equipo de MediConnect tiene que desactivarla. Mensaje: "El código no es válido o ya venció. Probá con el que muestra ahora la app."
## 3. Administrador (el rol que el ticket llamaba "Moderador")

> **Aclaración importante.** El ticket ENG-159 habla de un **Moderador** con una cola de moderación de reseñas. Ese rol **ya no existe**: ENG-240 lo renombró a **Administrador** y la moderación de reseñas se sacó (ver [3.10](#310-qué-quedó-de-la-moderación-de-reseñas) y la sección de reseñas del paciente). Esta sección documenta lo que el Administrador hace de verdad hoy.

El Administrador es el equipo de MediConnect. Usa **solo la web**, no hay app mobile para este rol.

**Cómo se obtiene la cuenta.** No hay registro ni alta desde la pantalla: nadie puede registrarse como administrador. Una persona del equipo con acceso a la base la habilita a mano con el script `scripts/grant-admin.ts` del repo backend, sobre una cuenta de paciente nueva (sin perfil de paciente completado y sin turnos). Eso queda registrado en la auditoría (`ADMIN_ROLE_GRANTED`). No hay herramienta para sacarle el rol.

**Verificación en dos pasos.** Es opcional para todos los roles. Se activa en `/privacidad`, pero el menú del Administrador no tiene el acceso "Privacidad y datos": hay que escribir la dirección a mano. Si el Administrador pierde el teléfono no hay códigos de respaldo; otro administrador tiene que quitarle el factor desde Supabase.

### 3.1 Menú y límites del rol

El menú lateral tiene siete entradas, en este orden: **Panel**, **Profesionales**, **Matrículas**, **Plataforma**, **Recaudación**, **Comisiones**, **Deudas**.

Lo que el Administrador **no** puede hacer:

- **No ve historias clínicas** de nadie, ni escribe en ellas. Si lo intentara por la API, el sistema responde: "Solo podés ver la historia clínica de un paciente con el que tenés un turno."
- **No tiene turnos, mensajes ni videoconsulta**: no atiende ni se atiende.
- **No ve datos de pacientes**, con una sola excepción: en la lista de reembolsos para devolver a mano ve nombre, mail y teléfono del paciente, porque necesita contactarlo para transferirle.
- **No puede revertir una decisión de matrícula** desde la pantalla: una matrícula rechazada no tiene botones, y una ya decidida responde "La matrícula de ese profesional ya tiene una decisión."
- **No puede editar el perfil ni el precio de un profesional.**
- **No puede bajar una reseña ni volver a correr la verificación de integridad desde la pantalla.** Ambas cosas las resuelve el equipo de ingeniería.
- Si entra a una dirección de otro rol, la web lo manda a su propio panel. Si lo intenta por la API: "No tenés permiso para entrar acá."

Toda acción crítica (decidir una matrícula, suspender, registrar un pago o una devolución, cambiar comisiones) queda en el registro de auditoría con quién la hizo.

### 3.2 Panel (`/admin`)

Muestra tres tarjetas que llevan a otras pantallas: **Matrículas** (cuenta cuántos profesionales esperan validación: "No hay profesionales esperando validación." / "1 profesional espera la validación de su matrícula." / "N profesionales esperan la validación de su matrícula."), **Profesionales** y **Plataforma**. Si no carga: "No pudimos abrir el panel de administración." con el botón **Reintentar**.

> **CAPTURA PENDIENTE:** Panel del Administrador (`/admin`) con la cuenta demo de administrador y al menos un profesional con matrícula pendiente.

### 3.3 Validar la matrícula de un profesional (`/admin/matriculas`)

Cuando un profesional se registra, queda con la matrícula **pendiente** y no aparece en el catálogo hasta que alguien del equipo la valide. La consulta al REFEPS ayuda, pero **la decisión es siempre del Administrador**.

**Qué es automático y qué es manual**

| Automático | Manual |
| --- | --- |
| Al registrarse el profesional, el sistema consulta el REFEPS (Ministerio de Salud, servicio de SISA) en segundo plano y guarda el resultado. | Decidir **Validar** o **Rechazar**. El REFEPS "informa, no decide". |
| Cada profesional ya validado se vuelve a consultar cada 7 días. Si el REFEPS cambió lo que informa, la matrícula aparece en "Matrículas a revisar". | Confirmar que la persona registrada es quien dice ser. |
| | Verificar a mano las jurisdicciones que no informan al REFEPS, y los casos en que no hay consulta posible (sin DNI, sin credenciales de SISA, SISA caído). |
| | Decidir qué hacer con una matrícula "a revisar": el sistema **nunca suspende solo**. |

> **Depende de la configuración del servidor.** La consulta al REFEPS necesita las credenciales de SISA (`SISA_USER` y `SISA_PASSWORD`) cargadas en el backend. Sin ellas, la pantalla muestra "Todavía no tenemos la cuenta de SISA: verificala en el buscador público." y la reverificación semanal no corre: todo queda manual, como en el procedimiento original de ENG-109.

**Pasos para validar o rechazar**

1. Entrá a **Matrículas** en el menú. Se abre la pestaña **Pendientes** (las pestañas son Pendientes, Validadas y Rechazadas; la insignia de Pendientes muestra el conteo). Las pendientes están ordenadas de la más vieja a la más nueva.
2. En la tarjeta del profesional, mirá nombre, especialidades, matrícula, jurisdicción, DNI y mail.
3. Leé el bloque **REFEPS** de la tarjeta. Los resultados posibles son:
   - **Coincide en el REFEPS**: "Misma matrícula y jurisdicción, habilitada y con el mismo apellido. Igual confirmá que sea esa persona."
   - **No coincide en el REFEPS**: "En el REFEPS …" seguido de las diferencias (no tiene una matrícula con ese número; es de otra jurisdicción; no figura como habilitada; el apellido es otro).
   - **No figura en el REFEPS**: "No hay nadie con ese DNI. Puede ser una jurisdicción que no informa al REFEPS: verificala a mano."
   - **No se pudo consultar el REFEPS**: con el motivo (sin DNI, sin cuenta de SISA, "SISA no respondió a tiempo.", etc.).
4. Si hace falta, tocá **Consultar de nuevo** (solo en pendientes con DNI) o **Verificar en el REFEPS ↗**, que abre el buscador público de SISA en otra pestaña. Si pedís demasiadas consultas seguidas: "Hiciste muchas consultas seguidas. Esperá un minuto y probá de nuevo."
5. Tocá **Validar** o **Rechazar**.
   - **Validar**: el diálogo "¿Validar a Nombre Apellido?" pide "Confirmá que la verificaste en el registro público." Confirmá con **Sí, validar la matrícula**. Resultado: "Validaste a X. Ya aparece en el catálogo."
   - **Rechazar**: el diálogo "¿Rechazar la matrícula de X?" exige un **Motivo** de al menos 10 caracteres (máximo 500; si falta: "Explicale el motivo en al menos 10 caracteres."). Confirmá con **Sí, rechazar la matrícula**. Resultado: "Rechazaste la matrícula de X. Le avisamos por mail con el motivo."

**Matrículas a revisar.** Arriba de la lista puede aparecer el recuadro "Matrículas a revisar (N)": "Están validadas, pero el REFEPS cambió lo que informa sobre ellas. No se suspendió a nadie: revisalas y decidí." Cada fila tiene **Ver profesional** (para ir al detalle y **Suspender** si corresponde) y **Ya lo revisé** (deja la matrícula validada y registra la revisión).

**Cuando el sistema dice no**

| Mensaje | Qué pasó | Qué hacer |
| --- | --- | --- |
| "La matrícula de ese profesional ya tiene una decisión." | Otro administrador decidió antes, o ya estaba decidida. | Recargá la pantalla. Si hay que corregir una decisión, no se puede desde la pantalla: escalalo a ingeniería. |
| "No pudimos guardar la decisión. Probá de nuevo." | Falla genérica. | Reintentá. |
| "No pudimos consultar el REFEPS. Probá de nuevo." | Falla de la consulta. | Reintentá o verificá a mano en el buscador público. |
| "No pudimos cargar las matrículas." | Falla al cargar la lista. | Botón **Reintentar**. |

> **CAPTURA PENDIENTE:** Pestaña Pendientes de `/admin/matriculas` con la cuenta demo de administrador, un profesional pendiente con resultado "Coincide en el REFEPS" y otro con "No pudo consultarse".

### 3.4 Lista y detalle de profesionales; suspender y reactivar

1. Entrá a **Profesionales** (`/admin/profesionales`). Podés filtrar por **Todos / Validados / Pendientes / Suspendidos / Rechazados** y buscar por nombre, apellido o matrícula (placeholder "Nombre o matrícula", botón **Buscar**). La lista muestra 20 por página (**Anterior** / **Siguiente**).
2. Cada fila tiene un chip de estado: "Validado", "Matrícula pendiente", "Matrícula rechazada" o "Suspendido".
3. Tocá un profesional para ver el detalle: matrícula, jurisdicción, DNI, especialidades, mail, precio y "Actividad de los últimos 3 meses" (consultas completadas, cancelación, ausentismo, calificación, fallas técnicas, turnos por venir).

**Suspender** (solo a un profesional con la matrícula validada):

1. En el detalle, tocá **Suspender**.
2. El diálogo "¿Suspender a Nombre Apellido?" explica: "Sale del catálogo y no puede recibir turnos nuevos hasta que lo reactives." y muestra la vista previa del impacto: cuántos turnos pagados se reembolsan al 100 %, cuántas reservas sin pagar se cancelan, y "A cada paciente le avisamos. Si lo reactivás, estos turnos no vuelven."
3. Escribí el **Motivo** (de 10 a 500 caracteres; si falta: "Escribí el motivo en al menos 10 caracteres."). Queda registrado y el profesional lo recibe por mail. Los pacientes no ven este motivo: ven "El profesional dejó de atender por MediConnect."
4. Confirmá con **Sí, suspender**. Resultado: "Suspendiste a X." y, si había turnos, cuántos se resolvieron.

**Reactivar** (solo a un profesional suspendido): tocá **Reactivar**, escribí el motivo y confirmá con **Sí, reactivar**. Resultado: "Reactivaste a X. Ya aparece en el catálogo." Los turnos que se cancelaron al suspender no vuelven.

| Mensaje | Qué hacer |
| --- | --- |
| "Solo se puede suspender a un profesional con la matrícula validada." | Un profesional pendiente o rechazado no se suspende: se decide su matrícula en **Matrículas**. |
| "Ese profesional ya está suspendido." / "Ese profesional no está suspendido." | Recargá: otro administrador ya lo hizo. |
| "No pudimos suspender al profesional. Probá de nuevo." / "No pudimos reactivar al profesional. Probá de nuevo." | Reintentá. |

### 3.5 Plataforma (`/admin/plataforma`)

Muestra cómo se usa MediConnect en un período que se elige con los botones **Este mes**, **Últimos 3 meses** (por defecto) o **Últimos 12 meses**: usuarios nuevos, turnos del período, cobrado neto, reseñas (promedio), turnos por mes, profesionales por estado y turnos por estado.

Arriba siempre está la tarjeta de **integridad de la historia clínica**, que se verifica sola cada semana:

- "La historia clínica está íntegra": nada que hacer.
- "Se encontró una inconsistencia" / "Se encontraron N inconsistencias": hay historias cuya cadena no cierra. **Hay que avisar a ingeniería**: no hay botón para volver a correr la verificación desde la pantalla.
- "El ancla externa no coincide": también se escala a ingeniería.
- "La última verificación no pudo terminar": no se sabe si está íntegra; se escala a ingeniería.

> **CAPTURA PENDIENTE:** `/admin/plataforma` con la cuenta demo de administrador, período "Últimos 3 meses" y la tarjeta de integridad en estado "íntegra".

### 3.6 Recaudación (`/admin/recaudacion`)

1. Elegí el **Período**: Por mes (por defecto), Últimos 30 días, Últimos 90 días, Este año o Elegir fechas (campos **Desde** y **Hasta**, hasta un año; errores: "Elegí las dos fechas.", "La fecha de inicio tiene que ser anterior a la de fin.", "Elegí un rango de hasta un año.").
2. Leé las tarjetas: **Cobrado**, **Reembolsado**, **Neto a profesionales** y **Comisión MediConnect**.
3. En la tabla "Recaudación por profesional" ordená con clic en cada encabezado. Cada nombre lleva al detalle del profesional.
4. Tocá **Exportar a Excel** para bajar `recaudacion-<desde>-a-<hasta>.xlsx`. Si falla: "No pudimos generar el Excel."
5. Al pie, **Diferencias con MercadoPago** lista, solo para leer, las diferencias que la comparación diaria con MercadoPago dejó abiertas. Se cierran solas cuando los dos lados coinciden. Si no hay: "No hay diferencias con MercadoPago".

Si no hubo cobros en el período, se ve "No hay cobros en este período". Con el cobro dividido (split) no hay liquidaciones manuales: el neto va directo a la cuenta de MercadoPago del profesional.

> **CAPTURA PENDIENTE:** `/admin/recaudacion` con la cuenta demo de administrador, mes con cobros sintéticos de al menos dos profesionales.

### 3.7 Comisiones y reglas de deuda (`/admin/comisiones`)

1. Entrá a **Comisiones**.
2. Editá los cuatro valores: **Comisión de la primera consulta** (%), **Comisión de las consultas siguientes** (%), **Tope de recupero de deuda** (%) y **Días hasta la baja del catálogo**.
3. Tocá **Guardar cambios**. Se abre el diálogo "¿Guardar los cambios?" con cada valor "antes → después". Confirmá con **Guardar**. Resultado: "Guardamos los cambios."

Alcance: las comisiones y el plazo de baja rigen para las reservas nuevas; los turnos ya reservados conservan su comisión. El tope de recupero se aplica de inmediato, también a las deudas abiertas.

| Mensaje | Qué hacer |
| --- | --- |
| "Ingresá un porcentaje, por ejemplo 10 o 12,5." | Escribí un número. |
| "No puede ser mayor a 50 %." | Las comisiones y el tope no pueden superar el 50 %. |
| "Tiene que ser mayor a 0 %." | El tope de recupero no puede ser 0. |
| "Ingresá un porcentaje con hasta 2 decimales." | Redondeá. |
| "Ingresá un número entero de días, de 1 a 365." | Corregí los días. |
| "No pudimos guardar los cambios. Probá de nuevo." | Reintentá. |

### 3.8 Deudas y reembolsos a devolver a mano (`/admin/deudas`)

**Reembolsos para devolver a mano.** Si MercadoPago no puede devolverle la plata a un paciente, el reembolso aparece arriba como "N reembolsos para devolver a mano". Hay que transferirle al paciente por fuera de la app y después registrarlo.

1. Mirá la fila: paciente (mail y teléfono para pedirle CBU o alias), profesional, monto y motivo del fallo. Si la fila advierte "Verificá en MercadoPago el reembolso <id> antes de transferir: lo puede acreditar igual.", hacelo antes de seguir.
2. Transferile al paciente.
3. Tocá **Registrar devolución**. En el diálogo "¿Ya le devolviste la plata a …?", escribí la **Nota** (de 5 a 500 caracteres, por ejemplo el número de comprobante). Si aparece una casilla de confirmación (porque el profesional ya no tiene la cuenta de MercadoPago vinculada), marcala solo si lo verificaste de verdad.
4. Confirmá con **Registrar devolución**. Resultado: "Registraste la devolución a X."

| Mensaje | Qué hacer |
| --- | --- |
| "MercadoPago ya le devolvió este reembolso al paciente: lo marcamos como acreditado y no hay que devolverlo a mano." | No transferir. |
| "MercadoPago todavía tiene este reembolso en proceso (…). Esperá a que lo resuelva…" | Esperar y volver a mirar. |
| "En MercadoPago el pago figura como "…" (por ejemplo, devuelto o en contracargo): no lo devuelvas a mano." | No transferir. |
| "Ese reembolso ya está marcado como devuelto." | Recargá: ya está registrado. |
| "Confirmalo antes de registrar la devolución. Anotá en la nota cómo lo verificaste." | Marcá la casilla solo si lo verificaste, y dejalo escrito en la nota. |
| "No pudimos consultar MercadoPago (…). Probá de nuevo en unos minutos." | Reintentá más tarde. |
| "Escribí al menos 5 caracteres: queda en la auditoría." | Completá la nota. |

**Deudas abiertas.** Una deuda nace cuando MediConnect le devuelve al paciente un reembolso que debía salir de la cuenta del profesional. Se recupera sola de sus próximos cobros, hasta el tope de recupero. Si sigue abierta pasado el plazo, el profesional sale del catálogo.

1. En "N deudas abiertas" mirá monto, recuperado, saldo y "Vence el <fecha>" o "Dado de baja del catálogo".
2. Si el profesional pagó por fuera de la app, tocá **Registrar pago**, escribí la nota (5 a 500 caracteres) y confirmá. Resultado: "Registraste el pago de X." Si era su última deuda vencida, vuelve al catálogo.

Errores: "Esa deuda ya está saldada." / "El saldo de esa deuda cambió recién. Volvé a cargar la pantalla." (recargá); "No pudimos registrar el pago. Probá de nuevo." (reintentá).

**Contracargos.** No hay pantalla para gestionarlos: son automáticos. El Administrador los ve en la campana de notificaciones ("Contracargo de un pago"), en la tarjeta Reembolsado de Recaudación y en el estado "Contracargo" de las diferencias con MercadoPago.

> **CAPTURA PENDIENTE:** `/admin/deudas` con la cuenta demo de administrador, con un reembolso a devolver a mano y una deuda abierta sintéticos.

### 3.9 Cobro dividido (split): qué cambia con el flag

El cobro dividido se prende en el servidor con `PAYMENTS_SPLIT_ENABLED`. **Por defecto está apagado** y, con el flag apagado, todo el cobro entra a la cuenta de la plataforma. Con el flag prendido, el pago va a la cuenta de MercadoPago de cada profesional y quien no la vinculó **sale del catálogo**. Las columnas "A liberar" y "Cargo de MercadoPago" y los avisos de cuenta desvinculada solo tienen sentido con el split prendido. Este manual no puede decir si en este momento está prendido en producción: se consulta con el equipo (ver la nota al comienzo del documento).

### 3.10 Qué quedó de la moderación de reseñas

Las reseñas **se publican en el acto**: no hay cola de moderación. La única barrera automática es un filtro de lenguaje. No existe pantalla ni botón para bajar una reseña: si hay que sacar una, lo hace ingeniería en la base (queda con estado `RECHAZADA`, no se muestra ni cuenta para el promedio). Una cuenta que todavía tenga un rol viejo ve "Tu cuenta no tiene acceso. El rol de esta cuenta ya no existe en MediConnect. Escribinos a soporte para que lo actualicemos."
## 4. Consultante externo del MediPass (sin cuenta)

Es el médico o la médica de guardia que atiende a un paciente que no puede hablar. **No tiene cuenta ni descarga nada**: usa un navegador. Solo ve la **información vital** que el paciente dejó visible. No ve consultas, estudios ni la historia clínica, nunca.

### 4.1 Entrar a la ficha de emergencia

Hay tres formas de llegar a la pantalla `/medipass/emergencia`:

- **Escanear el QR** del MediPass que le muestra el paciente en la app o la web. El código llega precargado.
- **Tipear el código** de 8 caracteres que dicta el paciente (con o sin guion, en mayúsculas o minúsculas): abrí `/medipass/emergencia` y escribilo en **Código MediPass**.
- **Escanear la tarjeta de emergencia** impresa del paciente (QR fijo). La pantalla dice "Tarjeta de emergencia del paciente" y no pide código.

**Pasos**

1. En la pantalla "Información vital del paciente" leé el aviso: "Ingresá tu nombre y matrícula para ver alergias, medicación y contacto de emergencia. El acceso dura 30 minutos y queda registrado."
2. Completá **Código MediPass** (si no vino precargado), **Tu nombre y apellido** y **Matrícula** (por ejemplo `MN 123456`: sigla opcional y de 3 a 8 dígitos, sin puntos ni espacios).
3. Tocá **Ver información vital**.
4. Si tenés una cuenta de profesional validada en MediConnect, podés tocar **Entrar con mi cuenta de profesional**: no pide nombre ni matrícula y la matrícula figura como verificada.

La matrícula que se escribe a mano queda registrada como **"declarada, sin verificar"**: el paciente la ve en su historial. Solo la matrícula de una cuenta validada figura como verificada.

### 4.2 Qué se ve y cuánto dura

- La ficha es de **solo lectura**: nombre, sexo, edad, grupo sanguíneo, **alergias**, **medicación activa**, **condiciones** y **contacto de emergencia** (con enlace para llamar). Lo que el paciente apagó dice "No compartido por el paciente".
- Pie de la ficha: "Este acceso queda registrado y se limita al bloque vital. Las notas clínicas completas requieren la autorización explícita del paciente."
- **El acceso dura 30 minutos** ("El acceso vence en mm:ss"). Se puede terminar antes con **Terminar acceso**. La ficha se actualiza sola cada minuto: si el paciente cambia lo que comparte, lo ves en vivo. Si recargás la pestaña seguís adentro; si la cerrás, hay que volver a entrar.
- **El código del paciente cambia cada 5 minutos.** Dentro de esos 5 minutos el mismo código sirve para entrar más de una vez (cada persona abre su propio acceso de 30 minutos). **No hay un error de "código ya usado".**
- Cada entrada queda registrada con tu nombre y matrícula y **el paciente recibe el aviso "Abrieron tu MediPass"**. El paciente puede cortar tu acceso en cualquier momento.

### 4.3 Cuando el sistema dice no

| Mensaje | Qué pasó | Qué hacer |
| --- | --- | --- |
| "Código inválido o vencido." | El código no existe, venció (dura 5 minutos) o el paciente lo revocó. Es el mismo mensaje para los tres casos a propósito. | Pedile al paciente (o a quien lo acompañe) el código vigente: cambia cada 5 minutos. |
| "Esta tarjeta de emergencia no es válida o el paciente la desactivó." | La tarjeta impresa se desactivó o se reemplazó por una nueva. | Usá el código de la app del paciente o su tarjeta nueva. |
| "Completá el código, tu nombre y tu matrícula." / "Completá tu nombre y tu matrícula." | Falta un dato. | Completalo. |
| "La matrícula no es válida. Ejemplo: MN 123456" | Formato inválido. | Escribila sin puntos, espacios ni guiones, con 3 a 8 dígitos. |
| "El nombre es obligatorio" / "El nombre es demasiado largo" | El nombre tiene de 2 a 120 caracteres. | Corregilo. |
| "El código tiene 8 caracteres" / "El código tiene caracteres que no corresponden" | Código mal tipeado. | Revisalo. |
| "Demasiados intentos. Esperá un minuto y probá de nuevo." | Superaste el límite de intentos (10 por minuto por conexión). | Esperá un minuto. |
| "No pudimos conectarnos. Revisá la conexión e intentá de nuevo." | Sin internet. | Reintentá. |
| "No pudimos abrir el MediPass. Intentá de nuevo." | Falla del servidor. | Reintentá. |
| "Tu matrícula todavía no está validada. Mientras tanto, entrá con tu nombre y matrícula." | Tu cuenta de profesional no está validada. | Entrá con nombre y matrícula. |
| "Tu cuenta de profesional no está habilitada. Entrá con tu nombre y matrícula." | Cuenta rechazada o suspendida. | Entrá con nombre y matrícula. |
| "Tu sesión venció. Completá tu nombre y matrícula para entrar sin la cuenta." | La sesión de la cuenta venció. | Entrá con nombre y matrícula. |
| "El acceso venció. Pedile al paciente que te muestre el código de nuevo." | Pasaron los 30 minutos o el paciente cortó el acceso. | Pedí un código nuevo. |
| "No pudimos actualizar el acceso. Reintentando…" | Falla de red momentánea. | La ficha se mantiene y reintenta sola. |

> **Importante.** Si el paciente no puede mostrar el código ni la tarjeta, **no hay otra vía de acceso**: ni el equipo de MediConnect puede abrir un MediPass por otro camino.

> **CAPTURA PENDIENTE:** Pantalla de ingreso de `/medipass/emergencia` (sin sesión) con un código de un paciente demo sintético, y la ficha abierta (alergias, medicación, condiciones, contacto) con datos sintéticos.

## Errores comunes a todos los roles

| Mensaje | Qué pasó | Qué hacer |
| --- | --- | --- |
| "No pudimos conectarnos. Revisá tu conexión e intentá de nuevo." | Sin internet. | Revisá la conexión y reintentá. |
| "Despertando el servidor… puede tardar un minuto." | El servidor estaba dormido. | Esperá un minuto. |
| "No tenés permiso para entrar acá." | Tu rol no puede usar esa pantalla. | Volvé a tu panel. La web te redirige sola. |
| "No pudimos verificar tu sesión. Probá de nuevo en unos minutos." / "Token inválido o expirado." / "No se encontró un token de sesión." | La sesión venció o el servicio de ingreso no responde. | Ingresá de nuevo. |
| "Demasiados intentos. Probá de nuevo en unos minutos." | Se superó el límite de pedidos. | Esperá un minuto. |
| "Tu cuenta no tiene acceso. El rol de esta cuenta ya no existe en MediConnect. Escribinos a soporte para que lo actualicemos." | Cuenta con el rol viejo "Moderador". | Escribí a soporte. |

## Pendientes de este manual

Estos puntos **no están hechos** y los tiene que resolver el equipo:

1. **Capturas de pantalla.** Cada flujo tiene un marcador `CAPTURA PENDIENTE` con la pantalla, la cuenta demo y el estado que hay que mostrar. No se sacaron porque la aplicación solo funciona con el servicio de ingreso real (Supabase Auth): el login, el registro y las pruebas de sesión pasan por ahí, el seed de demostración crea las cuentas contra Supabase, y el pago y la videoconsulta dependen de MercadoPago y Daily. No hay forma de levantar la web contra el Postgres local de Docker sin credenciales de un entorno real, y **no se sacan capturas de producción** porque tiene datos reales de salud. Hay que armar un entorno de demostración propio (proyecto de Supabase de prueba, `pnpm run db:seed:demo` con una contraseña de demo, MercadoPago en modo prueba) y sacar las capturas con las cuentas demo.
2. **PDF para el Drive.** Se exporta a partir de este archivo una vez que estén las capturas.
3. **Prueba con una persona que no conoce el sistema** (el caso de prueba del ticket: reservar y pagar un turno solo con este manual). No se hizo.
4. **Revisar el manual cuando se mergeen** FHIR (ENG-265), el borrador de historia clínica desde PDF (ENG-269) y la grabación desde mobile y la sala propia del profesional (ENG-268).
5. **Confirmar con el equipo** el valor en producción de `PAYMENTS_SPLIT_ENABLED`, `CONSULTATION_RECORDING_ENABLED` y de las credenciales de SISA, y ajustar las notas de este manual.
