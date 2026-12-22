# Descriptores JSON de ejemplo · Cutoff

[Borrador general](format.md) · [Parámetros y tipos](parameters.md) · [Estudio de cutoff](cutoff.md)

Tres fichas declarativas parciales para revisar el formato 0.1. Se ha elegido JSON UTF-8 como primera materialización del diseño. Los nombres de campos y los identificadores de tipos son una propuesta de serialización. No existe todavía un esquema definitivo, un intérprete ni código de comunicación.

| Modelo | Ficha | Parámetros | Bindings |
|---|---|---:|---:|
| D-110 | [cutoff.descriptor.json](../../models/roland/d-110/cutoff.descriptor.json) | 1 | 1 |
| JV-2080 | [cutoff.descriptor.json](../../models/roland/jv-2080/cutoff.descriptor.json) | 2 | 3 |
| JD-08 | [cutoff.descriptor.json](../../models/roland/jd-08/cutoff.descriptor.json) | 2 | 2 |

## Cómo leer las fichas

- Cada modelo declara su identidad, alcance, fuentes, contextos, entidades, áreas y perfiles. Cada elemento de parameters se define una sola vez; bindings lo referencia por target. Un binding contiene uno o más components.
- Los índices de entidad se cuentan desde cero. El selector part = 1 representa la parte 2 del D-110 o JV-2080. Los nombres físicos se mantienen en labels. Los canales MIDI efectivos y Unit # proceden de la sesión, fuera del descriptor.
- Las cadenas terminadas en Hex contienen bytes hexadecimales con el ancho original. Las cantidades JSON son decimales. Para una dirección Roland, sumar los desplazamientos en base 128. Para SVD, sumar offsets lineales desde el registro resuelto.
- En domain, min y max son inclusivos, step es el paso y origin el origen del paso. Null indica información desconocida. Un índice de corte no se declara en Hz ni como porcentaje.
- En mapping, read describe la transformación desde el componente físico al parámetro o la comprobación auxiliar; write describe la transformación inversa o la representación derivada necesaria. Su definición no habilita por sí misma la operación.
- Las capacidades usan yes, no, conditional y unknown. Se evalúan desde el editor. En el JD-08, B2 tiene soporte de transporte CC documentado, mientras que la edición del parámetro nativo y la lectura de su valor efectivo quedan sin habilitar. El registro de datos MIDI brutos sigue siendo posible.
- Las evidencias son locales a cada propiedad relevante. Las fuentes y sus localizadores se conservan incluso cuando un campo es desconocido. Las referencias de perfil son locales al modelo y la revisión se encuentra en la definición correspondiente.
- Los casos de aceptación muestran entradas y resultados esperados derivados de las fuentes y decisiones del diseño. No representan pruebas superadas en hardware.

## Diferencias que revela la comparación

El D-110 resuelve un único campo para cada combinación de parte y parcial. El JV-2080 reutiliza una misma definición base desde dos áreas temporales, con un binding adicional para el ajuste de interpretación mediante CC 74. El JD-08 declara el parámetro del tono y el control CC de parte como identidades separadas, con una relación candidata. El archivo requiere conservar dos componentes coherentes para un solo parámetro.

El binding B1 del JD-08 remite a la tabla Cutoff de JDTools en una revisión concreta. La referencia incluye cuatro puntos verificables en el código original. La tabla completa no está incorporada en esta ficha y su comportamiento en el hardware sigue pendiente. La comparación completa requiere disponer de los 101 valores; no interpolarlos a partir de los ejemplos. Las escrituras del SVD permanecen fuera del alcance de esta revisión.

## Límite del ejemplo

Los descriptores no cubren todos los modos, áreas ni transportes de los modelos. Las listas vacías de operaciones se refieren a esta muestra, no al instrumento completo. Las reglas de condiciones y verificación se expresan como datos y texto de diseño, sin expresiones ejecutables. Antes de implementar habrá que acordar la gramática definitiva de selectores, condiciones, operaciones y transformaciones. No se incluyen valores actuales de un instrumento, configuración personal ni archivos de backup.
