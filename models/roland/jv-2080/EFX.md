# JV-2080 · Catálogo EFX

[Descriptor del modelo](model.descriptor.json) · [Tablas EFX](efx.descriptor.json) · Roland JV-2080 Owner’s Manual, pp. 168–172 y 189–190.

Las 40 tablas contienen 351 entradas de parámetros de presentación. El archivo conserva los nombres, rangos y opciones que se distinguen en el manual. Algunos valores son extremos documentados, no una lista completa ni una resolución de paso. En las tablas de frecuencia se conservan las opciones explícitas, incluyendo BYPASS cuando corresponde.

El MIDI Implementation Map define EFX Type y doce campos EFX Parameter en Performance y Patch. La lista de parámetros de las pp. 168–172 no identifica por sí misma qué posición SysEx corresponde a cada control ni la conversión de sus valores. El orden de presentación se conserva para facilitar el cotejo, sin utilizarlo como asignación MIDI. Los 24 parámetros genéricos de ambos ámbitos y sus bindings continúan pendientes, con escritura deshabilitada para esta interpretación.

El mapa indica un tipo EFX de 0–39 que se muestra como 1–40. El vínculo de cada entrada con ese tipo es una deducción por numeración, pendiente de validación en equipo. La tabla de STEREO-FLANGER de la p. 169 imprime los dos rangos de ganancia como «15–+15 dB». El signo inicial se marca como dudoso y no se sustituye por una suposición.

La lista es una transcripción para revisión, sin pruebas en hardware ni garantía de equivalencia de transporte. Para completar los bindings hacen falta fuentes que documenten cada posición y codificación o un ensayo controlado por lectura SysEx con el dispositivo.
