# Roland D-110 · Ficha 0.1

[Referencia MIDI completa](Roland_D-110_MIDI_Implementation.docx) · D-110_OM.pdf, PDF 114–120 · [Contrato común](../../../docs/descriptors/format.md) · [Cutoff en detalle](../../../docs/descriptors/cutoff.md)

[Descriptor JSON de ejemplo (cutoff)](cutoff.descriptor.json) · [Convenciones de los ejemplos](../../../docs/descriptors/examples.md)

**Identidad** roland.d-110. Serie D. Implementación MIDI 1.00 del 1 de marzo de 1988. Ficha parcial, sin verificación física.

## Entidades y áreas

Un Patch contiene parámetros de ocho partes melódicas y ajustes de ritmo. Un Timbre selecciona un Tone y añade transposición, afinación y otras condiciones de interpretación. Un Tone contiene Common y cuatro parciales. La parte de ritmo se describe con asignaciones de tecla 24–108. No tratar Tone y Timbre como sinónimos.

| Área | Base hex | Selección o paso |
|---|---|---|
| Tone Temporary por canal básico | 02 00 00 | Canal de la parte |
| Timbre Temporary | 03 00 00 | Paso 00 00 10 para partes 1–8 |
| Timbre de ritmo y Rhythm Setup | 03 01 00 y 03 01 10 | Cuatro bytes por tecla en Rhythm Setup |
| Tone Temporary por unidad | 04 00 00 | 246 bytes por Tone |
| Timbre Memory | 05 00 00 | 128 posiciones de 8 bytes |
| Patch Memory | 06 00 00 | 64 posiciones, paso 00 01 00 |
| Tone Memory | 08 00 00 | 64 posiciones, paso 00 02 00 |
| System, Display y Write Request | 10 00 00, 20 00 00 y 40 00 00 | Operaciones independientes |

## Enlace representativo

| Propiedad | Valor |
|---|---|
| Identidad musical y nativa | filter.cutoff · tone.partial.tvf.cutoff |
| Contexto | Tone Temporary, parte melódica 1–8, parcial 1–4 |
| Parámetro | TVF Cutoff Freq, entero 0–100, un byte |
| Perfil | Roland 41, modelo 16 hex, RQ1 11 y DT1 12, dirección y tamaño de tres bytes |
| Selectores | Unit # 17–32 menos uno para el conjunto. Canal básico menos uno para acceso por canal. No combinar las dos bases |
| Localización | Bases relativas de parciales 00 0E, 00 48, 01 02, 01 3C. Sumar 00 17 al parcial elegido |
| Capacidades | Lectura solicitada y escritura temporal condicionadas a SysEx habilitado. Persistencia separada. No asumir emisión automática por cada movimiento |
| Evidencia | Manual, PDF 116–118. Dirección derivada para parte 2 y parcial 2, 04 02 55 |

## Restricciones

La transferencia unidireccional requiere al menos 20 ms entre mensajes según PDF 110. El modo con confirmación necesita su propia secuencia WSD, RQD, DAT, ACK, EOD, ERR y RJC. Para Partial Reserve se envían a la vez nueve valores cuya suma máxima es 32. Write Request graba en memoria y no se representa como un control continuo. Program Change por el canal de control selecciona patches y por otros canales puede cambiar timbres.

**Pendiente.** Revisar escalas de seguimiento de teclado, etiquetas de Output Assign, reset de Display y ejemplo 2 del PDF 120. Los campos afectados no deben alimentar una escritura automática.
