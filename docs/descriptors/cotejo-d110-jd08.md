# Cotejo del D-110 y JD-08

[Catálogos](catalogos.md) · [D-110](../../models/roland/d-110/model.descriptor.json) · [JD-08](../../models/roland/jd-08/model.descriptor.json)

Esta revisión se apoya en D-110_OM.pdf, páginas PDF 117–118, y JD-08_reference_eng01_W.pdf, páginas 8, 10, 35–38 y 48. Los rangos de presentación se registran por separado de su traducción a MIDI y a archivos.

## D-110

- TVF Bias Level aparece con valores binarios 0–14 y presentación −7…+7. El descriptor expresa el desplazamiento de siete unidades en ambos sentidos. La escritura temporal sigue condicionada por el contexto y la configuración.
- Reverb Mode enumera Room 1 y 2, Hall 1 y 2, Plate, Tap Delay 1, 2 y 3, y Off. Los nueve valores 0–8 se registran en el orden de la tabla.
- Tone Group conserva la indicación i/c del tercer valor, cuya interpretación depende del contexto y sigue pendiente.
- En Panpot se registran extremos y puntos expresamente documentados. No se asigna una curva o una etiqueta central al mapa de timbre por analogía.
- Las fracciones de Pitch Keyfollow y TVF Keyfollow, las etiquetas iniciales de Output Assign, Master Tune y las operaciones Display y Write Request requieren un cotejo adicional con un original más legible o con el equipo.

## JD-08

- Se separan los rangos de frecuencia mostrados en EQ y Phaser, expresados en Hz y kHz. El paso y la codificación siguen sin determinarse.
- Reverb Time tiene dos rangos según el tipo de efecto. Early Reflection Level queda sujeto a la condición de desactivación indicada en la p. 38.
- La p. 8 indica −10…+10 para el control compartido de seguimiento de tiempo. No se infiere su codificación. Para TVF Key Follow, la p. 10 da extremos −100…+150 %, sin resolver los valores intermedios.
- La p. 8 atribuye la fila −50…+50 tanto a TVF como a TVA e incluye L4 para TVA. Se conserva esa lectura como información del panel, con el uso, la correspondencia SVD y la existencia práctica de L4 pendientes de confirmación.
- **Corrección de la revisión anterior.** Las tablas de delay central, izquierdo y derecho (p. 36) y chorus delay (p. 37) imprimen límites numéricos, pero en esas filas no indican unidad. Se elimina la unidad ms asignada previamente. El paso y la codificación también permanecen pendientes.
- La escala y el destino del CC 3, las correspondencias entre CC y archivo, las dependencias de campos precalculados y las diferencias entre esquemas continúan pendientes de contraste. Ningún backup representa por sí solo el estado actual del instrumento.

## Alcance

Los estados documentados distinguen el contenido del manual de su verificación física. Los datos dudosos siguen marcados como pendientes. Esta revisión no agota el cotejo de todos los parámetros ni demuestra el comportamiento de ninguno de los dos instrumentos. Las cifras de parámetros pendientes están calculadas sobre el descriptor, no sobre todas las posibles lagunas del manual.
