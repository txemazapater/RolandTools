# Roland Boutique JD-08 · Ficha 0.1

[Referencia MIDI completa](Roland_JD-08_MIDI_Implementation.docx) · JD-08_reference_eng01_W.pdf, pp. 3, 10, 32, 50 y 59–62 · [Contrato común](../../../docs/descriptors/format.md) · [Cutoff en detalle](../../../docs/descriptors/cutoff.md)

[Descriptor JSON de ejemplo (cutoff)](cutoff.descriptor.json) · [Convenciones de los ejemplos](../../../docs/descriptors/examples.md)

**Identidad** roland.jd-08. Etiquetas JD y Boutique. Implementación MIDI 1.00 del 13 de octubre de 2021. Ficha parcial. El mapa de archivo se deriva de investigación externa y está pendiente de validación física.

## Tres selecciones independientes

| Selección | Función |
|---|---|
| CH del sistema | 1–16 u OFF. Program Change selecciona patrón del secuenciador |
| CH.A y CH.B | Canal 1–16 por parte. CC y selección de patch por parte. Banco MSB 0–1, LSB 0, programa 0–127 |
| Tone A–D | Capas del patch. Una parte A no identifica al tono A. Registrar el conjunto activo por separado |

Hay 85 CC en la tabla Part. El módulo reconoce 81 y transmite 67. De ellos, 63 son bidireccionales, 18 solo RX y 4 solo TX. Los CC 68–71 de Tone Palette solo se transmiten. El ajuste CC del panel afecta a la emisión. Las dos tablas marcan SysEx como no admitido. Se excluyen RQ1 y DT1. El modo de almacenamiento USB se trata como intercambio de archivos fuera de línea.

## Ejemplo de enlace y evidencia

El control CUTOFF FREQ del panel tiene un dominio documentado de 0 a 100 (p. 10). La selección de la capa se describe en la p. 3. La correspondencia del CC 3 con ese dominio y su efecto sobre tonos individuales quedan pendientes de medición.

| Propiedad | MIDI | Archivo |
|---|---|---|
| Identidad | part.tvf.cutoff | patch.tone.tvf.cutoffFreq |
| Concepto | filter.cutoff | filter.cutoff |
| Localización | CC 3 por canal de parte | Offset 1692 + 80 × t, t de 0 a 3 |
| Segundo campo | Ninguno declarado en la tabla CC | Offset 256 + 124 × t, entero de dos bytes little endian |
| Dominio | Byte MIDI de 7 bits. Escala efectiva y selección de tonos pendientes | Índices 0–100 de la tabla Cutoff de JDTools, valores calculados 0–1023 |
| Capacidades | RX y TX documentados. No hay petición del estado actual | Lectura de instantánea. Edición de campo pendiente de comprobación |
| Evidencia | Manual p. 59 | Derivado de JDTools 0.20. La equivalencia entre ambas rutas es hipótesis |

## Operaciones de archivo

Exigir un directorio SVD5 interpretable, una entrada PATa compatible DD07, límites válidos y cabecera de sección de 16 bytes. Obtener la cantidad real. Para el formato estudiado, cada registro mide 2.048 bytes. Calcular su posición desde el inicio de PATa más 16 más el índice multiplicado por 2.048. El índice de B42 es 89. Nunca dar por supuesto un offset fijo del bloque.

- **Copiar un patch** traslada el registro completo entre respaldos compatibles. Verificar primero sobre duplicados de una misma unidad. Conservar todo el exterior del registro destino.
- **Renombrar** sustituye solo los bytes 16–31 relativos al registro. Verificar longitud codificada y conservar el tamaño. El repertorio real de caracteres sigue pendiente.
- **Editar un parámetro** exige validar sus dependencias y sus dos representaciones. La edición de campos permanece deshabilitada en este borrador.
- **Exportar** crea una versión nueva que se relee y compara. Restaurar en hardware constituye otra operación.

[Mapa de 2.048 bytes](JD08_Mapa_SVD.csv) · [161 discrepancias de interpretación](JD08_Diferencias_Esquemas.csv) · [JDTools](../../../docs/research/JDTools_Revision_JD08.md) · [PatchManager](../../../docs/research/JD08PatchManager_Revision.md). Las 76 relaciones candidatas de CC con campos del archivo no constituyen una calibración de escala.
