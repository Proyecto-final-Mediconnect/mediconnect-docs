# Defensa — guion del video, exposición y preguntas

**Ticket:** [ENG-162](https://linear.app/summercamp-pasantes/issue/ENG-162) · **Estado:** borrador para acordar entre los cinco.
Reemplaza al material del 07/09.

## 1. Preparación (antes de cada toma o ensayo)

- [ ] `pnpm db:seed:demo` en `mediconnect-backend` **justo antes de cada toma o ensayo**: los datos son relativos a `now()`. El turno de la videoconsulta del paso 4 es el sembrado para 4 minutos después de correrlo (no el que se reserva en el paso 2), y su sala cierra unos 49 minutos después de la corrida.
- [ ] El seed pide `DEMO_SEED_PASSWORD`, `SUPABASE_URL` y `SUPABASE_SERVICE_ROLE_KEY`, y tiene que apuntar a la misma base que usa la app que se graba. Está pensado para la base de desarrollo: en producción dejaría profesionales, turnos y pagos ficticios, así que hay que acordarlo antes.
- [ ] Probar el ingreso con `pro.demo@mediconnect.test` y `paciente.demo@mediconnect.test`, y preparar una cuenta administradora. El consultante del MediPass no necesita cuenta.
- [ ] Dos celulares reales: uno muestra el QR y el otro lo escanea.
- [ ] APK del perfil `preview` descargado y probado antes (ADR-017). No depender del link de EAS.
- [ ] Despertar el backend de Render unos minutos antes (el plan gratuito tiene arranque en frío).
- [ ] Una corrida del job de integridad hecha, para mostrar su resumen en GitHub Actions y el ancla en Slack.
- [ ] **Confirmar el entorno del pago.** Desde el 09/12 producción cobra plata real con MercadoPago. La demo usa credenciales de prueba (cuentas y tarjetas de prueba de MercadoPago); si se graba sobre producción, acordar antes contra qué entorno y con qué credenciales, y no pagar con una tarjeta real.

## 2. Guion del video (sobre la aplicación desplegada)

| # | Quién ve | Acción en pantalla | Qué se dice |
|---|---|---|---|
| 1 | — | Portada y landing | "MediConnect: el consultorio del profesional independiente, y el paciente dueño de su información." |
| 2 | Paciente (web) | Buscar un profesional, reservar y pagar con credenciales de prueba (ver §1) | "Reserva y pago en un solo recorrido." |
| 3 | Paciente (app) | Ver el mismo turno en el celular | "La app es del rol paciente." |
| 4 | Profesional | Abrir el turno sembrado (ver §1) y entrar a la videoconsulta | "La sala se abre solo para este turno." |
| 5 | Profesional | **Diferencial 1:** cargar una entrada en la historia clínica | "Una vez guardada, no se edita ni se borra." |
| 6 | Editor SQL | `update` sobre esa entrada: el trigger responde `42501` | "No lo impide la pantalla: lo impide la base." |
| 7 | Profesional | Cargar una corrección que apunta a la original | "Se corrige agregando, y quedan las dos." |
| 8 | GitHub Actions y Slack | Resumen de la verificación semanal y raíz anclada | "Y una copia de la huella queda fuera de la base." |
| 9 | Paciente (app) | **Diferencial 2:** mostrar el QR del MediPass | "En una urgencia, sin instalar nada del otro lado." |
| 10 | Segundo celular | Escanear: aparece la ficha de emergencia | "Código de 8 caracteres, vence a los 5 minutos." |
| 11 | Paciente (app) | Ver el acceso en curso y revocarlo | "El paciente ve quién entró y lo corta." |
| 12 | Segundo celular | La ficha se cierra (hasta 60 segundos) | Dejar la espera editada, y decir el límite. |

El resumen con IA **no** entra en el video: la transcripción y el resumen no están mergeados en `main`. En la exposición se presentan como diseño (ADR-020 y ADR-029). Si el día de la grabación ya están en `main`, se muestra solo lo que esté ahí.

## 3. Exposición

| Tramo | Orador (propuesto) | Contenido | Minutos |
|---|---|---|---|
| 1 | Felipe Becerra | Problema, usuarios y alcance | 3 |
| 2 | Santino Magris | Arquitectura, seguridad y despliegue | 4 |
| 3 | Valentino Sangenis | Historia clínica inalterable, y la IA como diseño (ADR-020 y ADR-029, no mergeada) | 4 |
| 4 | Ignacio Patriarca | Turnos y pagos; el split de MercadoPago es un piloto con una sola profesional | 3 |
| 5 | Juan Cruz García Amadey | MediPass, mobile, proceso y cierre | 4 |

El reparto y los tiempos hay que ajustarlos al tiempo que asigne la cátedra y ensayar los relevos.

Sobre el split: si la cuenta de la demo no es la profesional del piloto, en la demo el pago no se divide. Decirlo así y no mostrarlo como algo activo para todos.

### Métricas

| Métrica | Valor | Fuente |
|---|---|---|
| Issues en Linear | 177 terminadas de 222 (22 en revisión, 3 en curso, 17 pendientes y 3 canceladas o duplicadas) | Linear, 10/12/2026 |
| Velocity promedio de sprints cerrados | 26,6 SP | informes de sprint, foto del 03/11 |
| Avance sobre 316 SP estimados | 89 % | informes de sprint, foto del 03/11 |

**Antes de la defensa:** regenerar los informes (`02-informes-de-sprint/README.md`) y actualizar esta tabla. Las dos últimas filas son del 03/11 y no coinciden en fecha con la primera.

## 4. Preguntas difíciles

**¿Por qué la app no está en App Store ni en Google Play?**
Publicar son cuentas pagas, fichas y revisiones que no dependen del equipo. La distribuimos con EAS Build en Android (ADR-017). La app existe y se instala.

**¿Por qué la planilla de catalogación lista Detox si no se ejecutó?**
La herramienta está elegida y la tarea escrita (ENG-120), pero quedó en el backlog por capacidad. El testing mobile es manual en emulador, con checklist (ENG-121).

**¿Qué pasa si alguien modifica la base por fuera de la aplicación?**
Tres capas: triggers que rechazan `UPDATE`, `DELETE` y `TRUNCATE`; la cadena de hash, que delata una alteración; y el ancla semanal fuera de la base. El límite: el dueño de las tablas puede apagar un trigger, y hoy el backend conecta como `postgres`, así que tampoco lo frena RLS. Pasar el backend a un rol que no sea dueño ni saltee RLS está **pendiente** (ENG-138); decirlo como trabajo pendiente, no como hecho. El ancla externa es débil: se compara a mano, solo sirve entre semanas sin entradas nuevas y retiene 90 días.

**¿Cómo se atiende un pedido de borrado con tablas append-only?**
`DELETE /me` da de baja y anonimiza todo lo que la ley no obliga a conservar. La historia clínica se guarda 10 años (Ley 26.529, art. 18) y la constancia de consentimiento también se conserva.

## 5. Pendiente para cerrar ENG-162

- [ ] Grabar y editar el video.
- [ ] Acordar entre los cinco las cuatro respuestas y el reparto.
- [ ] Probar el APK y ensayar la demo completa.
- [ ] Verificar ENG-150 y ENG-151 en el entorno desplegado (sin datos inventados ni rutas de spike).
