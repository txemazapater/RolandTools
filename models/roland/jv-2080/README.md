# Roland JV-2080 · Ficha 0.1

[Referencia MIDI completa](Roland_JV-2080_MIDI_Implementation.docx) · JV-2080_OM.pdf, pp. 184–195 · [Contrato común](../../../docs/descriptors/format.md) · [Cutoff en detalle](../../../docs/descriptors/cutoff.md)

[Descriptor JSON de ejemplo (cutoff)](cutoff.descriptor.json) · [Convenciones de los ejemplos](../../../docs/descriptors/examples.md)

**Identidad** roland.jv-2080. Serie JV. Implementación MIDI 1.00 del 30 de octubre de 1996. Ficha parcial, sin verificación física.

[Catálogo EFX y estado de verificación](EFX.md) · [Descriptor EFX](efx.descriptor.json)

## Entidades y áreas

Patch contiene Common y cuatro tonos. Performance contiene Common y 16 partes. En el mapa temporal de Performance, la parte 10 corresponde a Rhythm Setup, con teclas 35–98. El perfil del modo decide si una selección de programa modifica Performance, Patch o Rhythm Set. Los bancos requieren también MSB y LSB.

| Área | Base hex | Selector |
|---|---|---|
| System | 00 00 00 00 | Common y Scale Tune |
| Temporary Performance | 01 00 00 00 | Common y ajustes de las 16 partes |
| Patches de Performance | 02 pp 00 00 | pp = parte menos uno. En 09 usar Rhythm Setup |
| Temporary Patch | 03 00 00 00 | Modo Patch |
| User Performance | 10 pp 00 00 | pp 00–1F |
| User Rhythm Setup | 10 pp 00 00 | pp 40–41 |
| User Patch | 11 pp 00 00 | pp 00–7F |

## Dos accesos diferentes al filtro

| Propiedad | Acceso al campo | Control de interpretación |
|---|---|---|
| Concepto | filter.cutoff | filter.cutoff |
| Identidad nativa | patch.tone.filter.cutoff | part.soundController5 |
| Perfil | Roland 41, modelo 6A hex, RQ1 y DT1 | MIDI CC 74, según recepción y contexto |
| Valor | Cutoff Frequency absoluto 0–127 | Modificación relativa −64…+63, centro 64 |
| Selector | Tono 1–4, offsets 10 00, 12 00, 14 00, 16 00. Sumar 00 51 | Canal y parte receptora. No equivale por sí solo a seleccionar un tono |
| Capacidades | Lectura solicitada y escritura del temporal condicionadas a Rx.Sys.Excl y modo distinto de GM | RX documentado. Sin consulta del valor absoluto por este CC |
| Fuente | pp. 187–190 | pp. 185 y 195 |

El modelo 6A emplea cuatro bytes de dirección y cuatro de tamaño. Dividir los datos DT1 en grupos de hasta 128 bytes y espaciar los envíos al menos 20 ms. Los campos señalados con # en el manual separan dos nibbles, alto primero. Un tono ocupa 129 bytes, aunque la separación de bases es mayor. El perfil GS 42 de tres bytes se limita a Scale Tune y debe comenzar en la nota C.

**Pendiente.** Performance Part mide 1A hex en la tabla de la p. 189 y 19 en los ejemplos 2 y 3. El último campo Output Select está en 19. El ejemplo GS de la p. 194 imprime checksum 50 y los bytes publicados dan 76. Mantener ambos conflictos fuera de las escrituras y volcados automáticos hasta contrastarlos.
