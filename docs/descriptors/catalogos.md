# Catálogos de parámetros · borrador 0.2

Los archivos model.descriptor.json amplían los ejemplos de cutoff y recogen los mapas MIDI disponibles, sus ámbitos y controles, junto a parámetros de panel y candidatos SVD del JD-08. Son borradores para revisión, sin validación en hardware ni garantía de cobertura completa de los manuales.

| Modelo | Parámetros | Bindings | Parámetros pendientes |
|---|---:|---:|---:|
| [D-110](../../models/roland/d-110/model.descriptor.json) | 130 | 285 | 15 |
| [JV-2080](../../models/roland/jv-2080/model.descriptor.json) | 452 | 971 | 31 |
| [JD-08](../../models/roland/jd-08/model.descriptor.json) | 278 | 245 | 135 |

Cada ficha distingue evidencia documental y comprobación física. El estado documented significa que se ha encontrado información en la documentación, no que un instrumento se haya probado. Pending identifica aspectos que requieren interpretación, correspondencia, rango o contraste. Los valores desconocidos no deben interpretarse como cero.

Las fichas incluyen parámetros de diferentes ámbitos, por lo que las cifras no equivalen a un número de mandos editables. Las escrituras en memoria persistente y los campos SVD candidatos requieren revisión específica. En JD-08 el CC, el campo del backup y el valor nativo se mantienen separados cuando falta evidencia. El mapa SVD y sus discrepancias están referenciados en el modelo.

La sintaxis JSON, las referencias internas y la continuidad de los principales bloques de direcciones se han revisado automáticamente. No se ha contrastado cada fila de los manuales escaneados con su ficha ni se ha probado comunicación MIDI. Quedan pendientes las tablas específicas de algoritmos EFX del JV-2080, la interpretación de campos con escalas o etiquetas incompletas, el comportamiento de operaciones especiales del D-110 y la verificación de los campos, escalas y dependencias del JD-08 con backups y hardware. Los parámetros ajenos al mapa MIDI pueden requerir una extracción adicional de los manuales escaneados.

La revisión 0.1 de cutoff se conserva como ejemplo independiente. No hay intérprete de descriptores ni aplicación MIDI en esta entrega.

[Revisión de parámetros pendientes](revision-parametros.md). Las cifras de esta tabla corresponden a la primera versión 0.2 y no reflejan necesariamente revisiones posteriores.
