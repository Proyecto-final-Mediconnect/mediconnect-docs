# ADR-030 — Borrador de historia clínica a partir de un estudio en PDF, con IA

- **Estado:** Propuesto
- **Fecha:** 2026-12-13
- **Issue:** Épicas EP-06 (Historia Clínica) y EP-07 (IA Clínica)
- **Autor:** juanchi44681
- **Aceptado por:** _pendiente — requiere un segundo desarrollador (Sprint 0 §1.7.4)_
- **Relacionado:**
  - [ADR-020](ADR-020-arquitectura-ia-cifrado.md): IA, seudonimización y cifrado.
  - [ADR-022](ADR-022-carga-automatica-historia-clinica.md): carga automática de la historia clínica.
- **Reemplaza:** solo la parte de ADR-022 que descartaba leer los PDF de estudios con
  IA (lectura 3 del alcance y su fila en "Alternativas consideradas"). El resto de
  ADR-022 (importación IPS-AR y MediPass) sigue igual. El OCR sigue descartado.

## Contexto y planteo del problema

Los estudios que sube el paciente quedan como archivos: lo que el profesional quiera
asentar de ellos lo tipea a mano.

ADR-022 descartó leerlos porque los PDF traen nombre, DNI y membrete en el texto,
seudonimizarlos es más difícil que seudonimizar una consulta, ADR-020 no permite
mandar datos identificables a un proveedor y un valor de laboratorio mal leído es un
error clínico. Dijo que se reconsideraría **con un modelo local** y la revisión del
profesional.

## Decisión

El profesional puede pedir un borrador de entrada de historia clínica a partir de un
estudio en PDF:

1. El paciente sube el PDF como hasta ahora. Al subir no se procesa nada.
2. Un profesional con permiso de lectura de la historia clínica del paciente toca
   "Armar borrador con IA".
3. Un proceso en segundo plano (GitHub Actions, como los resúmenes de consulta: el
   modelo de entidades no entra en Render) extrae el texto. Si no hay texto (estudio
   escaneado) responde "No se pudo leer este estudio". No hay OCR.
4. Se comprueba que el DNI o el nombre del PDF sean del paciente. Si no, se rechaza.
5. Se recortan encabezado y pie y se seudonimiza el resto con
   `src/ai/pseudonymization` más patrones propios de estudios (número de protocolo,
   médico solicitante, matrículas de terceros). Si queda un dato conocido a la vista,
   no se manda nada.
6. El profesional ve el texto tapado y confirma el envío. Recién entonces va al
   proveedor.
7. Claude Haiku (`claude-haiku-5-5`, configurable) devuelve un JSON de forma fija:
   tipo de estudio, fecha, resultados (analito, valor, unidad, rango de referencia) y
   conclusión.
8. El sistema marca todo valor que no figure tal cual en el texto extraído.
9. El profesional compara con el PDF, corrige y firma, o descarta (el borrador se
   borra).
10. Al firmar se crea una entrada de historia clínica cifrada y en la cadena de hash,
    marcada "extraído del documento X con IA, revisado por Y". **La IA nunca escribe
    la historia clínica sola.**

### Controles

- Al proveedor no va el archivo ni ningún identificador, tampoco los ids de paciente
  o de documento.
- El texto y el borrador se guardan cifrados con la clave del paciente. Cada paso se
  audita y los logs no llevan contenido.
- La purga de datos de IA se extiende a los textos y borradores, descartados y
  abandonados.
- Un documento retirado, o sin permiso vigente, no se procesa ni se firma.
- Apagado por defecto con un flag.
- Las pruebas usan PDF ficticios y el CI falla si se escapa un identificador.

## Por qué cambia respecto de ADR-022

ADR-020 sigue vigente: lo que se agrega son controles para que el texto de un estudio
pueda cumplirlo.

| Objeción de ADR-022 | Respuesta |
| --- | --- |
| Nombre, DNI y membrete en el texto | Se envía solo texto, sin encabezado ni pie, seudonimizado; ante un dato conocido a la vista no se manda nada, y el profesional ve lo que sale. |
| Un valor mal leído es un error clínico | Marca de los valores que no figuran en el texto, comparación con el PDF y firma del profesional. |
| Estudios escaneados | No se leen: no hay OCR. |

**La condición de ADR-022 no se cumple.** Pedía un modelo local y acá el modelo de
lenguaje es de un proveedor externo, con el texto seudonimizado. La seudonimización no
es anonimización: queda un riesgo residual que se asume explícitamente si este ADR se
acepta. En el diseño no se evaluó un modelo local para la extracción.

## Alternativas consideradas

| Alternativa | Por qué no |
| --- | --- |
| **Mantener ADR-022 (no leer los PDF)** | Sin transferencia ni riesgo nuevo, pero el profesional sigue tipeando los resultados. |
| **Modelo de lenguaje local** | Evita la transferencia. No se evaluó, y la infraestructura actual no aloja en Render ni el modelo de entidades. |
| **Mandar el PDF al proveedor** | Lleva identificadores; ADR-020 no lo permite. |
| **OCR para los escaneados** | Fuera de alcance. |
| **Crear la entrada sin revisión** | Una entrada necesita un autor que responda por ella. |

## Riesgos residuales

| Riesgo | Mitigación |
| --- | --- |
| Un identificador no conocido por el sistema, o no detectado, llega al proveedor externo | Recorte, seudonimización y vista previa con confirmación. No lo elimina. |
| Reidentificación por combinaciones raras de datos | Solo sale texto seudonimizado. No lo elimina. |
| Transferencia internacional de datos de salud (Ley 25.326, art. 12) | Seudonimización. El diseño no define un consentimiento del paciente para este uso, que ADR-020 sí exige para la consulta: **queda pendiente antes de encender el flag.** |
| El texto del estudio se procesa en GitHub Actions | Igual que los resúmenes de consulta; logs sin contenido. |
| Un valor presente en el texto pero asignado a otro analito, unidad o rango | La marca no lo detecta: depende de la comparación del profesional con el PDF. |

## Consecuencias

- **Positivas:** el profesional parte de un borrador y la historia clínica deja
  registrado el documento de origen y quién lo revisó.
- **Negativas:** hay otro dato sensible que cifrar, auditar y purgar, patrones de
  seudonimización que mantener y una transferencia más a un proveedor externo.
