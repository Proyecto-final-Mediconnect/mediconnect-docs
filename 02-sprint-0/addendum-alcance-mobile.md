# Addendum — Alcance de la aplicación mobile

**Fecha del acuerdo:** 15/08/2026 (Planning del Sprint 5)
**Redactado:** 27/08/2026
**Ticket:** [ENG-111](https://linear.app/summercamp-pasantes/issue/ENG-111) · Épica EP-10 (Plataforma e Infraestructura)
**Enmienda a:** documento de **Sprint 0** y **Plan de Proyecto** (los dos en el Drive)
**Decisión técnica asociada:** [ADR-017](../documentacion-tecnica/adr/ADR-017-recorte-alcance-mobile.md)

---

## Por qué existe este documento

Los documentos entregados y el backlog dicen cosas distintas sobre la app mobile.
Este addendum los pone de acuerdo y deja por escrito la diferencia con lo que ya se
entregó y no se puede cambiar.

No es un cambio de rumbo: es registrar uno que ya se tomó. El riesgo de no hacerlo es
concreto — en la defensa, la pregunta "¿por qué la app no está en las stores si el
paper dice que es una plataforma web y mobile?" llega igual, y conviene que no sea una
sorpresa.

## 1. El alcance mobile acordado

**La app mobile cubre únicamente el rol paciente.**

### Pantallas comprometidas

| Bloque | Qué incluye | Historias |
| --- | --- | --- |
| Shell y navegación | Navegación raíz, tema, layout base | ENG-113 |
| Cuenta | Registro, login con sesión persistida, consentimiento legal y datos personales | ENG-114, ENG-143, ENG-235, ENG-236 |
| Turnos | Ver los turnos propios, cancelar y reprogramar | ENG-115, ENG-66, ENG-173 |
| Reserva y pago | Buscar profesionales, reservar y pagar con MercadoPago | ENG-132, ENG-133, ENG-168 |
| Videoconsulta | Probar cámara y micrófono, y entrar a la consulta propia | ENG-131, ENG-188 |
| Chat | Mensajes y archivos con el profesional | ENG-152, ENG-102, ENG-250 |
| Historia clínica | Lectura de la HC propia, carga de documentos y resumen de salud | ENG-116, ENG-164, ENG-246 |
| MediPass | QR propio, tarjeta de emergencia, datos vitales y accesos | ENG-117, ENG-176 |
| Notificaciones push | EP-09 · mensajes nuevos | ENG-71 |
| Build distribuible | El APK con el que se hace la demo | ENG-119, ENG-232 |

> **Ampliación del alcance.** El acuerdo del 15/08 era más chico: dejaba en la web
> la reserva, la cancelación, el pago y el chat. Esas funciones se sumaron después
> a la app y están en `main` de `mediconnect-mobile` (relevado el 10/12/2026).
> Siguen siendo **solo del rol paciente**. La tabla y el Anexo A reflejan lo
> construido; la aprobación del Pull Request que las actualiza es la confirmación
> del equipo.

> **ENG-118** (escanear un MediPass como consultante externo desde la app) se
> canceló. Era la única historia mobile que no era del rol paciente: el consultante
> usa la web.

### Lo que queda explícitamente afuera

- **El rol profesional entero.** Agenda, la videoconsulta del lado del profesional,
  carga de historia clínica y cobros son web. No hay pantalla mobile para
  profesionales, y no la va a haber en este proyecto.
- **El rol administrador**, que reemplazó al moderador (ENG-240). Es solo web.
- **La publicación en App Store y Google Play.** Ver ADR-017.
- **Build instalable de iOS.** No es solo la store: sin cuenta de Apple Developer paga
  no hay build propio que se instale en un iPhone, ni siquiera para distribución
  interna. Lo que sí funciona es **Expo Go** desde la App Store, que corre la app en
  modo desarrollo mientras su versión del SDK coincida con la del proyecto — sirve
  para mostrarla, no para entregarla.
- **Detox (E2E mobile) no se implementa en este proyecto.** La historia existe
  (ENG-120) y **queda en el backlog**, sin sprint asignado: el Sprint 0 §4.2.3 ya
  preveía que durante los primeros cinco sprints el testing mobile fuera manual en
  emulador Android, y el checklist que lo hace verificable es ENG-121. Si alguien
  pregunta por qué la planilla de catalogación lista Detox, la respuesta es que la
  herramienta está elegida y la tarea escrita; lo que no hay es capacidad para
  ejecutarla.

### Cómo se distribuye

Internamente, con EAS Build: **Expo Go** para desarrollo, perfil `development` para
probar lo que Expo Go no cubre y perfil `preview` para la demo y la defensa. Solo
Android. El detalle está en ADR-017.

## 2. Los tres conflictos con lo ya entregado, y cómo se resuelve cada uno

### 2.1 ADR-003 justifica el stack con una premisa que ya no aplica

ADR-003 (Aceptado, 17/05/2026) dice textualmente que *"MediConnect requiere una app
mobile descargable desde App Store y Google Play"* y lista como primera consecuencia
positiva *"Apps descargables reales en stores oficiales, requisito explícito del
cliente"*.

**Resolución:** ADR-017 lo reemplaza **parcialmente**, solo en lo referido a
distribución, y argumenta por qué React Native + Expo sigue siendo la decisión
correcta sin publicación — el motivo real siempre fue EAS Build y el SDK, no las
stores. El estado de ADR-003 pasa a `Reemplazado parcialmente por ADR-017` la próxima
vez que se toque el documento de Sprint 0.

### 2.2 La WBS del Plan de Proyecto no tiene ningún módulo mobile

La WBS §3.1.1 descompone Desarrollo en 12 módulos y ninguno es mobile. El mismo
documento dice: *"Todo trabajo que no esté en la WBS se considera fuera del alcance."*
O sea que, formalmente, **todo el trabajo mobile del proyecto está hoy fuera del
alcance**, incluido el que ya se hizo.

**Resolución:** se agrega el paquete de trabajo **1.3.13 Aplicación Mobile** a la WBS.
El texto exacto para pegar en el Plan de Proyecto está en el [Anexo A](#anexo-a--texto-para-el-plan-de-proyecto).

### 2.3 El presupuesto incluye las cuentas de developer

El presupuesto del Plan (§5.3.1) tiene Apple Developer (USD 99/año) y Google Play
(USD 25). Con este recorte no se compra ninguna de las dos.

**Resolución:** se quitan las dos líneas. El costo monetario del primer año pasa de
**USD 0–144** a **USD 0–20**. El texto exacto está en el
[Anexo A](#anexo-a--texto-para-el-plan-de-proyecto).

---

## 3. La diferencia con el paper y el póster

**El paper y el póster ya están entregados y no se pueden modificar.** Dicen:

| Documento | Qué dice | Qué es en realidad |
| --- | --- | --- |
| Paper y póster | "plataforma web y mobile" | Correcto, pero la app mobile es solo del rol paciente y no se publica |
| Planilla de catalogación | "Expo Go y EAS Build" | Correcto y sin cambios |
| Planilla de catalogación | "Detox (E2E mobile)" | **No se ejecuta en este proyecto.** La tarea existe (ENG-120) y queda en el backlog; el testing mobile es manual en emulador con el checklist de ENG-121 |

### La justificación, para decirla igual en todas partes

El recorte es de **capacidad**, no de diseño ni de viabilidad técnica:

1. **Quedan 11 sprints** y el core web todavía tiene historias abiertas en EP-06
   (Historia Clínica) y EP-07 (IA Clínica), que son los dos diferenciales del
   proyecto.
2. **El equipo es de cinco personas** y ninguna tenía experiencia previa en React
   Native. El bloque mobile arrancó en el Sprint 5.
3. **Publicar en stores no es trabajo de desarrollo**: son cuentas pagas, fichas de
   tienda, capturas, política de privacidad y ciclos de revisión que se miden en días
   y que no dependen del equipo. Poner eso en el camino crítico de la entrega era
   aceptar un riesgo que no controlamos.
4. **La prioridad es el core web**, que es donde están las 48 historias del backlog y
   donde se demuestra lo que el proyecto propone: la historia clínica inalterable y el
   MediPass.

Lo que **no** cambia: la app mobile existe, funciona, se instala y se puede mostrar
funcionando. Lo que no hay es una app publicada en una tienda.

---

## 4. El paciente inconsciente: la tarjeta de emergencia (ENG-176)

El Estudio Inicial §2.5 dice: *"Si el paciente está inconsciente, el
profesional usa el QR físico o el chip NFC para acceder al nivel de
emergencia."* El Sprint 0 cambió el diseño a un código que rota cada cinco
minutos y que solo se ve en la pantalla del paciente, y dejó ese caso sin
cubrir.

**Decisión (04/11/2026): se implementa la opción A de ENG-176, la tarjeta de
emergencia.** Es un QR fijo que el paciente genera desde la web o la app y que
imprime o guarda. Abre lo mismo que el código: 30 minutos de información vital,
con registro, aviso al paciente y el mismo rate limit. El paciente la puede
regenerar, lo que invalida la anterior y corta a quien haya entrado con ella, o
desactivar.

Se descartaron las otras dos opciones del ticket:

- **B, el QR en la pantalla de bloqueo:** depende del sistema operativo y no
  cubre al paciente sin celular, que es la mitad del problema.
- **C, dejarlo fuera de alcance:** era la respuesta a una pregunta segura de la
  defensa, y la opción A entraba en el tiempo.

**El chip NFC del Estudio Inicial queda fuera de alcance:** la tarjeta impresa
cubre el mismo caso sin hardware adicional. El análisis de seguridad está en
`documentacion-tecnica/spikes/ENG-105-medipass-cripto.md`, sección "Decisiones
posteriores al spike".

## Anexo A — Texto para el Plan de Proyecto

> Estas dos secciones hay que **pegarlas en el Plan de Proyecto del Drive**: son
> documentos formales que no viven en el repositorio. Quedan acá versionadas para que
> el texto que se pegó sea revisable y para que el repositorio y el Drive no digan
> cosas distintas.

### A.1 — WBS §3.1.1: paquete de trabajo nuevo

```
1.3.13  Aplicación Mobile (rol paciente)

  1.3.13.1  Configuración del proyecto y toolchain
            Bootstrap de Expo + TypeScript, ESLint/Prettier, Vitest,
            CI en GitHub Actions.

  1.3.13.2  Builds y distribución interna
            Inicialización de EAS, perfiles development/preview/production,
            generación del primer build de desarrollo Android.

  1.3.13.3  Shell de la aplicación
            Navegación raíz (ADR-016), tema y layout base.

  1.3.13.4  Cuenta del paciente
            Registro, login con sesión persistente en secure storage,
            consentimiento legal, datos personales y logout.

  1.3.13.5  Turnos y pagos
            Búsqueda de profesionales, disponibilidad, reserva, pago con
            MercadoPago, cancelación y reprogramación.

  1.3.13.6  Videoconsulta del paciente
            Prueba de cámara y micrófono e ingreso a la consulta propia.

  1.3.13.7  Historia clínica del paciente
            Lectura de la HC propia, carga de documentos y resumen de salud.

  1.3.13.8  MediPass
            Código QR, tarjeta de emergencia, datos vitales e historial de
            accesos.

  1.3.13.9  Chat y notificaciones push
            Mensajes y archivos con el profesional; push (EP-09).

  1.3.13.10 Verificación manual en emulador
            Ejecución del checklist de testing manual en emulador Android
            por cada historia mobile.

Exclusiones explícitas de este paquete:
  - Pantallas del rol profesional y del rol administrador.
  - Escaneo de un MediPass como consultante externo (se hace por web).
  - Publicación en App Store y Google Play (ADR-017).
  - Build instalable de iOS.
  - Suite E2E automatizada con Detox: la tarea queda en el backlog.
```

### A.2 — Presupuesto (§5.3.1 y §5.4)

```
§5.3.1, tabla — QUITAR las filas:
  Apple Developer Program ......... $99 / año
  Google Play Developer ........... $25 (una vez)

§5.3.1, párrafo de introducción — REEMPLAZAR por:
  El desarrollo no tiene costos monetarios fijos. La app mobile no se publica
  en App Store ni en Google Play (ADR-017): se distribuye internamente con EAS
  Build, solo para Android.

§5.3.1, párrafo del total — REEMPLAZAR por:
  Costo monetario total de desarrollo (MVP académico): aproximadamente $0 a
  $20 USD, según el consumo de IA.

§5.4, fila "Infraestructura del MVP (primer año)":
  antes ..... $0 - $144 USD
  ahora ..... $0 - $20 USD
```

### A.3 — Historial de revisión

```
| 1.1 | <fecha en que se pega> | Equipo MediConnect | Se agrega el paquete
de trabajo 1.3.13 Aplicación Mobile a la WBS y se quitan las cuentas de
desarrollador del presupuesto (ADR-017). |
```

El diagrama de la §3.1.2 (`WBS_MediConnect.png`) tampoco tiene el módulo mobile:
hay que agregar la caja "Aplicación Mobile" en la rama Desarrollo.
