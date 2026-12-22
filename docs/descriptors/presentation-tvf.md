# Borrador de presentación · Página TVF

[Vínculos visuales en ejecución](resolucion-vinculos-ejecucion.md) · [Diseño LCL y resolución de bindings](lcl-presentacion-estados-bindings.md) · [Condiciones y compatibilidad](condiciones-compatibilidad.md) · [Catálogo visual](catalogo-visual.md) · [Descriptor de parámetros](parameters.md) · [Comparativa del cutoff](cutoff.md)

Este borrador propone cómo describir una página de edición a partir de los parámetros existentes. La sintaxis es provisional. Las tres fichas son datos de diseño y no requieren modificar la aplicación Lazarus.

| Instrumento | Ficha | Controles | Selección principal |
|---|---|---:|---|
| D-110 | [TVF](../../models/roland/d-110/tvf.presentation.json) | 18 | Área, parte o canal y parcial |
| JV-2080 | [Filtro](../../models/roland/jv-2080/tvf.presentation.json) | 22 | Área, parte si corresponde y tono |
| JD-08 | [TVF](../../models/roland/jd-08/tvf.presentation.json) | 21 | Instantánea SVD y tono, o monitor MIDI y parte |

## Contrato propuesto

- La identidad de modelo y descriptorFile sitúan la ficha. Cada control referencia un id de parameters existente. No se repiten rangos, opciones, direcciones ni capacidad de escritura.
- selectors declara las selecciones que requiere la vista. Las expresiones requiredWhen son etiquetas explicativas en este borrador, no una gramática ejecutable.
- groups y controls ordenan la página. control es una preferencia visual, no una clase LCL. auto significa que aún no se ha decidido el componente. Las etiquetas pueden traducirse sin alterar las identidades.
- La selección del binding se realiza por intención, contexto y área. bindingPreference identifica una vía concreta cuando su semántica lo requiere, pero no sustituye la comprobación de sus capacidades. Ninguna selección dispara envíos.
- El dominio y las opciones proceden del parámetro. Una presentación no convierte un índice en hercios o porcentaje por semejanza. Un dato con conversión desconocida permanece en bruto.
- Las capacidades, condiciones, verificación y relación con otros estados proceden del descriptor y de la sesión. La ficha visual no puede habilitar una escritura que el descriptor mantiene deshabilitada.
- Los estados unknown, imported-snapshot, observed, requested, confirmed, invalid y conflict son propuestas de presentación. El estado de validación documental y la validación física se muestran independientemente. Requested no equivale a confirmed.
- Un control con información insuficiente se muestra con una explicación y sin edición dependiente de ese dato. En el monitor MIDI puede mostrarse una observación bruta aunque la conversión a valor musical esté pendiente.

## Cómo quedarían las páginas

### D-110

Una cabecera de fuente y selección da acceso a parte y parcial para Tone Temporary por unidad, canal y parcial para el acceso por canal, o posición de Tone Memory y parcial. Debajo aparecen filtro, sensibilidad de envolvente, cinco tiempos y cuatro niveles. La vista se limita a un parcial cada vez. Key Follow y Bias Point conservan sus dudas. El rango de Resonance procede del descriptor, 0–30.

### JV-2080

La vista Patch ofrece tipo de filtro, cutoff, resonancia, seguimiento, cuatro tiempos, cuatro niveles y dos profundidades LFO. En Performance se exige parte y tono. La parte 10 se excluye de esta vista y se propone una página Rhythm Setup independiente, con selección de tecla y sus propios parámetros. El control de interpretación CC 74 se presenta aparte y requiere canal receptor. Una solicitud de desplazamiento no cambia el valor base ni se declara confirmada por el mero envío.

### JD-08

En la vista de instantánea se seleccionan patch y tono A–D. La existencia de un rango de panel no garantiza que el binding SVD permita leer o editar ese parámetro. Cada control evalúa la capacidad y evidencia de su acceso. La edición de campos SVD continúa pendiente.

En el monitor se selecciona una parte y se muestran CC 3 y CC 9 como observaciones brutas cuando se reciban. La correspondencia con los campos de tono sigue siendo candidata. Si CH.A y CH.B coinciden, se muestra la ambigüedad. La vista no deduce un estado actual del instrumento a partir de un backup.

## Criterios de aceptación del diseño

1. Toda referencia a parámetro, entidad, área o binding debe existir en el descriptor de su modelo. La ficha no incorpora rangos duplicados.
2. Cambiar de selección no transmite ni interpreta una respuesta anterior como si fuera de la nueva instancia. Si una respuesta no puede atribuirse de forma fiable, invalidar el valor activo.
3. D-110, parte 2 y parcial 2 en Tone Temporary por unidad. El cutoff usa D1 y resuelve 04 02 55 hex.
4. JV-2080, tono 2. El cutoff usa J1.patch en modo Patch y J1.performance en Performance parte 2. La parte 10 no se trata como Patch melódico.
5. JV-2080, base 50 y CC 74 con dato 70. Mostrar +6 como último ajuste solicitado. Conservar base 50 y no mostrar confirmación inexistente.
6. JD-08, CC 3 con dato 64. Mostrar el dato observado sin atribuirlo a un tono ni calcular su posición en el panel. Si los canales coinciden, conservar la ambigüedad.
7. JD-08, discrepancia entre representaciones SVD. Mostrar conflicto y preservar ambos campos sin reparar ni escribir.
8. En dominios o conversiones pendientes, la explicación identifica la evidencia que falta. Las capacidades del descriptor prevalecen sobre cualquier preferencia visual.

## Decisiones aún abiertas

El catálogo completo, los nombres de widgets, la composición adaptable, la accesibilidad y la gramática formal de condiciones se decidirán al revisar estos ejemplos. Una envolvente gráfica y una vista de comparación de múltiples tonos o parciales se dejan para otra iteración. El diseño no presupone que una presentación ejecutable o un motor LCL ya existan.
