# ADR-029 — Cada participante graba su propio micrófono

- **Estado:** Propuesto
- **Fecha:** 2026-12-10
- **Issue:** [ENG-125](https://linear.app/summercamp-pasantes/issue/ENG-125) · Épica EP-07 (IA Clínica)
- **Autor:** Juan Cruz García Amadey
- **Aceptado por:** _pendiente — requiere un segundo desarrollador (Sprint 0 §1.7.4)_
- **Relación con otros ADR:** reemplaza el punto 2 del ADR-020 (captura en el navegador del profesional). El resto del ADR-020 sigue igual.

## Contexto

El ADR-020 decidió que el navegador del profesional grabara las dos voces,
leyendo las pistas de Daily Prebuilt. La prueba de esa captura (ENG-239, prueba 3)
quedó pendiente. Al implementarla: Prebuilt corre en un iframe de otro origen y
sus pistas de audio no llegan a la página
([referencia de Daily](https://docs.daily.co/reference/daily-react/use-call-frame)).

## Decisión

- Cada navegador abre su micrófono y graba **solo su voz**, con `MediaRecorder`
  (Opus, 32 kbps, un fragmento por minuto).
- Graba solo con consentimiento y con las dos personas en la sala.
- El backend no recibe audio hasta que registra el ingreso de los dos
  (`joined_at`); que se grabe solo con las dos personas en la sala lo aplica el
  navegador. Y mientras no hayan entrado los dos, el paciente puede cambiar su
  decisión sobre la grabación.
- Si el paciente rechaza la grabación, el backend borra el audio que hubiera
  subido: los fragmentos y el objeto del bucket. Si el bucket falla, lo levanta
  la purga de 72 h. Una consulta sin consentimiento aceptado no se transcribe ni
  se resume.
- Silenciar en Daily silencia la grabación.
- El backend decide la pista según el turno, cifra cada fragmento y guarda cuándo
  empezó cada grabación, para intercalar las dos por tiempo.

## Alternativas consideradas

- **Dejar Prebuilt y armar la llamada con el call object de Daily.** Da acceso a
  las dos pistas, pero obliga a rehacer la pantalla de videoconsulta.
- **Transcripción de Daily.** Es paga y suma un proveedor al audio.
- **Grabación en la nube de Daily.** Ya descartada en el ADR-020.

## Consecuencias

**Positivas**

- Se mantiene Prebuilt, sin costo y sin audio en un tercero antes del proveedor
  de transcripción.

**Negativas**

- La voz del paciente depende de su navegador. **En la app mobile y en iOS no se
  graba:** la transcripción queda solo con la voz del profesional.
- El navegador puede pedir permiso de micrófono dos veces.
- La alineación entre pistas es aproximada: incluye la demora de la subida.
- Los modelos de transcripción actuales de OpenAI figuran con baja anunciada para
  febrero de 2027: confirmarlo y elegir reemplazo.
