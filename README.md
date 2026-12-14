# mediconnect-docs

Documentación formal y versionada del proyecto **MediConnect** (UTN FRC — Proyecto Final 2026).
Todo artefacto que requiere historial de cambios, revisión vía Pull Request y constituye
decisión o registro permanente vive acá.

## Estructura

```
mediconnect-docs/
├── README.md                  # este archivo
├── 01-inicio-proyecto/        # estudio inicial, plan de proyecto
├── 02-sprint-0/               # working agreement, gestión config, arquitectura, testing, USM
├── 03-sprints/                # informes y retrospectivas por sprint
├── documentacion-tecnica/     # ⭐ ADRs (`adr/`), spikes (`spikes/`) y seguridad (`seguridad/`)
├── modelo-de-datos/           # ⭐ esquema de base de datos, DER y normalización
├── diagrams/                  # fuentes de diagramas (C4, DER)
├── assets/                    # imágenes y recursos
└── glossary.md                # glosario del dominio
```

## Modelo de datos

El diseño completo de la base de datos PostgreSQL (Supabase) está en
[`modelo-de-datos/`](./modelo-de-datos/README.md):

- [Diagrama Entidad-Relación (DER)](./modelo-de-datos/der.md)
- [Esquema detallado tabla por tabla](./modelo-de-datos/esquema.md)
- [Justificación de la normalización (3FN)](./modelo-de-datos/normalizacion.md)

## Seguridad

Dónde está parado el sistema frente a lo que prometió el Sprint 0, y qué se revisa al
cerrar cada release:

- [Estado de seguridad frente al Sprint 0](./documentacion-tecnica/seguridad/estado-de-seguridad.md)
  (ENG-167): compromiso por compromiso, con evidencia, más la ubicación de los datos
  frente a la Ley 25.326 art. 12.
- [Checklist de seguridad al cierre de una release](./documentacion-tecnica/seguridad/checklist-cierre-de-release.md)
  (Sprint 0 §4.8.3): se copia en el PR de cada release.

## Enmiendas al Sprint 0 y al Plan de Proyecto

Los dos documentos viven en el Drive, así que lo que se enmienda se versiona acá
y después se pega allá:

- [Addendum — Alcance de la aplicación mobile](./02-sprint-0/addendum-alcance-mobile.md)
  (ENG-111): el alcance mobile acordado en la Planning del 15/08/2026, el paquete de
  WBS que faltaba y el presupuesto sin las cuentas de developer.

## Convenciones

- Archivos y carpetas en `kebab-case`, en español.
- Los diagramas se escriben en **Mermaid** (renderiza nativo en GitHub y en Confluence con el
  macro Mermaid) y se versionan como texto, no como imágenes binarias.
- Cambios vía Pull Request siguiendo la política del Working Agreement.

## Protección de la rama `main`

`main` tiene un ruleset activo (ENG-127), igual al de los repos de código salvo que
acá no se exigen checks, porque el repo no tiene CI:

| Regla | Qué impide |
| --- | --- |
| Pull request obligatorio, **1 aprobación** | Pushear directo a `main` o mergear sin que nadie haya revisado. |
| Sin borrado | Eliminar la rama `main`. |
| Sin force push | Reescribir el historial de `main`. |

**Bypass:** desde el 21/11/2026 los administradores del repo pueden mergear un PR a
`main` sin cumplir el ruleset (`bypass_actors`: rol Admin, modo `pull_request`). Lo mismo
vale para el ruleset de `main` de backend, web y mobile. No permite pushear directo a
`main`. El ruleset `release/*` de los repos de código **no tiene bypass para nadie**:
toda actualización de una rama `release/*` entra por PR, con su aprobación y sus checks.

### Qué pasa con un PR después de aprobado (ENG-128)

Decisión del equipo, 10/12/2026: **las dos opciones quedan en `false`** en el ruleset
de `main` de los cuatro repos y en el de `release/*` de backend, web y mobile (docs no
tiene ruleset `release/*`, y como no exige checks, la segunda opción no aplica).

| Regla | Valor | Qué implica |
| --- | --- | --- |
| `dismiss_stale_reviews_on_push` | `false` | Una aprobación sigue valiendo aunque después se pusheen commits nuevos. |
| `strict_required_status_checks_policy` | `false` | Se puede mergear con checks que corrieron contra una base anterior. |

**Por qué.** La votación de ENG-128 (14/10) planteaba cuatro opciones y nadie pidió
cambiar nada. Con el proyecto en su tramo final y las reviews como recurso escaso, las
dos protecciones cuestan más de lo que cuidan:

- La caducidad obliga a pedir la aprobación de nuevo tras cada push, y con pocos
  revisores empuja a aprobar sin mirar.
- La rama al día deja desactualizados a todos los PRs abiertos con cada merge, y cada
  uno tiene que actualizarse y esperar el CI.
- La otra mitad del problema ya está resuelta: el CI corre en todo PR y al cambiarle la
  base, igual en los tres repos de código (ENG-38, mobile#14).

**A cambio, una convención que cumple quien mergea:**

> Antes de mergear, confirmar que todo lo que se pusheó después de la última aprobación
> fue revisado, y que el CI corrió contra una base reciente si mientras tanto entró a
> `main` otro PR que toca los mismos archivos. Si no, se pide review de nuevo o se
> actualiza la rama.

**Diferencia conocida:** el ruleset `release/*` de backend tiene
`require_last_push_approval: true` (el último push lo tiene que aprobar alguien distinto
de quien lo hizo). El trabajo diario va a `main`, pero las ramas `release/*` se siguen
actualizando al cerrar cada versión, con un PR de `main` a `release/X.Y.Z` (por ejemplo,
`release/2.0.0` en ENG-148). En backend, ese PR lo tiene que aprobar alguien distinto de
quien hizo el último push. Por ahora no se iguala en web y mobile.

Si el ritmo de reviews mejora, activar `strict_required_status_checks_policy` es el
primer paso razonable: lo resuelve el CI y no depende de nadie.

Para comparar esta descripción contra lo que hay cargado en GitHub (cambiando el repo),
primero se listan los rulesets y después se pide cada uno por su `id`:

```sh
gh api repos/Proyecto-final-Mediconnect/mediconnect-backend/rulesets
gh api repos/Proyecto-final-Mediconnect/mediconnect-backend/rulesets/<id>
```

El detalle de cada ruleset trae las reglas con sus parámetros. `bypass_actors` solo lo
devuelve GitHub a quien administra el repo.

### Los ADR llevan dos aprobaciones

El ruleset exige una aprobación para todo el repo: GitHub no permite pedir más
aprobaciones según el tipo de archivo. Por eso esto es una **convención**, y la cumple quien
mergea:

> Un PR que agrega o modifica un ADR, o que cambia el estado de uno (por ejemplo, de
> *Propuesto* a *Aceptado*), no se mergea con menos de **dos aprobaciones** de
> desarrolladores distintos del autor.

Sale del Sprint 0 §1.7.4, que exige validación de al menos dos desarrolladores para
cualquier decisión de seguridad, arquitectura o cumplimiento normativo asistida por IA. Un
ADR es por definición una decisión de arquitectura, y en la práctica casi toda la
documentación del proyecto se escribe con asistencia de IA. Distinguir PR por PR si hubo IA
de por medio es más frágil que aplicar la regla siempre, así que se aplica siempre.
