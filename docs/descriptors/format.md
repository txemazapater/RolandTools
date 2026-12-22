# Descriptores Roland · Borrador 0.1

**Decisión propuesta, 22 de diciembre de 2026.** La unidad que se publica y versiona es un modelo concreto. La ubicación canónica es `models/roland/<modelo>/`. El fabricante delimita el catálogo. Las series y líneas comerciales permiten buscar instrumentos. Los perfiles de protocolo se eligen expresamente para cada modelo.

Un modelo puede pertenecer a más de una clasificación. Por ejemplo, JD-08 puede figurar en JD y en Boutique sin que eso le asigne el protocolo del JD-800. D-110 y JV-2080 pueden compartir las reglas de checksum aunque sus direcciones tengan longitudes distintas. Para proponer una plantilla de serie harán falta dos modelos comparados campo por campo y excepciones identificadas. No se requiere esa comparación para documentar un modelo individual.

## Alcance del formato

El borrador describe datos mediante tablas y reglas. Se propone JSON UTF-8 para la futura serialización, por su representación explícita de listas, objetos, enteros y booleanos. La elección queda abierta hasta revisar las tres fichas. Esta fase no contiene esquemas ejecutables, clases, formularios ni controladores.

Se distinguen tres identidades. El concepto musical sirve para buscar controles equivalentes, por ejemplo `filter.cutoff`. El identificador nativo distingue el corte de un parcial del de un tono. Cada vía de acceso tiene su propia identidad, por ejemplo CC, parámetro temporal SysEx o campo de un archivo. En [la comparación](comparison.md) se desarrolla el mismo concepto en tres equipos.

## 1. Composición del descriptor

Cada sección tiene identificadores locales únicos. Las referencias externas incluyen identificador y revisión del perfil. Los nombres visibles se pueden traducir sin cambiar las referencias. Una lista vacía significa que la revisión no declara elementos de ese tipo. La ausencia de evidencia se conserva explícitamente.

| Sección | Cantidad | Contenido mínimo |
|---|---|---|
| formatVersion | 1 | Versión mayor y menor de este contrato. Un cambio incompatible aumenta la mayor |
| identity | 1 | manufacturerId textual, modelId textual, nombre de panel, revision del descriptor, series y variantes de firmware si se conocen |
| sources | 1 o más | Identificador, título, edición o commit, localizador de página, tabla, símbolo o ensayo |
| contexts | 1 o más | Modos, condiciones y roles de canal que determinan el significado de una operación |
| entities | 1 o más | Elementos nativos, relaciones, cardinalidad, etiqueta, índice y excepciones |
| areas | 0 o más | Memoria activa, usuario, tarjeta, preset o archivo. Persistencia, contenedor, permisos y unidad de direccionamiento |
| profiles | 0 o más | Dialectos y revisión, reglas de mensajes o contenedores, codificación, límites y temporización |
| parameters | 0 o más | Magnitudes o estados editables, observables o de solo lectura |
| bindings | 0 o más | Relación de un parámetro u operación con un perfil, contexto, área y destino |
| operations | 0 o más | Acciones con argumentos, precondiciones, efectos, respuesta esperada y comprobación |
| constraints | 0 o más | Sumas, conjuntos indivisibles, exclusiones, campos ligados y dependencias de cálculo |
| cases | 1 o más | Contexto de entrada, selección, posición o mensaje esperado y evidencia de aceptación |

Una ficha parcial declara su cobertura. Un parámetro sin acceso documentado puede aparecer en el catálogo, con la edición deshabilitada. Toda referencia interna debe resolver a un único destino. Si dos perfiles reclaman el mismo acceso en el mismo contexto, la revisión queda en conflicto hasta aclararlo. El orden de los archivos nunca decide la precedencia.

## 2. Parámetro musical

[Contrato detallado de parámetros, tipos y enlaces](parameters.md) · [Aplicación al cutoff en los tres modelos](cutoff.md)


| Campo | Regla |
|---|---|
| id | Identificador nativo estable, único dentro del modelo. No contiene posiciones de dispositivos conectados |
| nativeName | Etiqueta original del manual. Conservar erratas si ayudan a localizar la fuente |
| concept | Alias semántico opcional. No implica identidad de unidad, escala o curva |
| owner | Entidad que posee el parámetro. Sus índices se resuelven al seleccionar una instancia |
| role | Valor base, ajuste de interpretación, selector, control por determinar o representación derivada |
| valueKind | Entero, decimal de precisión declarada, booleano, enumeración, máscara, texto o bytes opacos |
| domain | Mínimo, máximo, paso, unidad, valores especiales y reservados cuando se conozcan. Un valor desconocido no equivale a cero |
| display | Etiqueta, escala y orden de la enumeración. Puede diferir del valor binario y del valor MIDI |
| dependencies | Campos afectados, condición de validez y grupo que debe actualizarse conjuntamente |
| evidence | Estado y fuentes por propiedad. Puede haber certeza sobre el nombre e incertidumbre sobre la escala |

Las colecciones se indexan desde cero internamente. La etiqueta física se conserva por separado. Una entidad repetida puede declarar una lista explícita de bases, una base y un paso, o una tabla de excepciones. El perfil debe indicar dónde empieza el desplazamiento. No extrapolar un paso entre bloques distintos.

## 3. Enlace con el equipo o con el archivo

| Campo | Regla |
|---|---|
| id, target | Identidad del enlace y referencia a un parámetro u operación |
| profile, context, area | Perfil exacto, modo, rol de canal y área cuando corresponda |
| selector | Índices requeridos, estado de selección y posible efecto sobre varios elementos |
| effect | Cambio o información que aporta el enlace |
| consistency | Condiciones entre componentes que se deben preservar o actualizar juntos |
| locator | CC decimal, dirección SysEx por bytes, campo de un registro o relación con otra operación |
| encoding | Anchura en bytes, signo, orden, máscara, bits útiles y valores reservados. Conservar los bits no editados |
| mapping | Identidad, desplazamiento, enumeración o tabla versionada. Declarar los sentidos conocidos y si la conversión pierde información |
| capabilities | Matriz de capacidades independientes y condicionadas |
| evidence | Fuente para el transporte, la escala y el destino físico. Un CC documentado puede tener una correspondencia SVD hipotética |

**Convenciones.** Los identificadores textuales del catálogo se distinguen de los IDs binarios del fabricante, modelo y unidad. Los canales se expresan al usuario como 1–16. El perfil MIDI transforma el canal al nibble 0–15. Los CC, cantidades y offsets de archivo se dan en decimal salvo prefijo 0x. Las direcciones SysEx en las fichas se muestran como secuencias hexadecimales con el ancho original. Cada byte de dirección admite 00–7F y el acarreo se realiza en base 128. Un campo codificado mediante dos nibbles usa base 16 para su valor. El archivo SVD usa offsets lineales en bytes. No mezclar estos tres dominios.

**Perfiles propuestos.** Canal MIDI para CC, Program Change y mensajes de interpretación. Roland RQ1/DT1 para la regla de solicitud, datos y checksum. Cada modelo fija ID, ancho, condiciones y ritmo. Handshake D-110 y GS Scale Tune del JV-2080 se declaran aparte. SVD del JD-08 representa un archivo fuera de línea. USB MIDI, DIN y almacenamiento USB son rutas distintas. La selección real de puerto, canal, número de unidad y directorio pertenece a la configuración local de cada instrumento.

## 4. Capacidades y evidencia

Desde el punto de vista del editor, cada capacidad admite sí, no, condicional o desconocida. Una condición debe tener nombre y fuente. Un dato desconocido no autoriza envíos.

| Capacidad | Pregunta que resuelve |
|---|---|
| writable | ¿El equipo acepta el cambio por esta vía? |
| readable | ¿Se puede decodificar el dato recibido o almacenado? |
| requestable | ¿Puede el editor pedir el valor actual mediante un mensaje definido? |
| observable | ¿Puede detectarse un cambio procedente del instrumento? |
| panelTransmitted | ¿La acción en el panel produce un mensaje documentado? |
| persistent | ¿La operación modifica memoria que se conserva al apagar? |
| realtimeSafe | ¿Se ha documentado o medido su uso durante la interpretación? |
| invokable | ¿Hay una acción definida que pueda solicitar el usuario? |

TX y RX del MIDI Chart se leen desde el instrumento. RX puede habilitar escritura desde el editor. TX puede permitir observación. Ninguna dirección garantiza lectura bajo demanda, persistencia o confirmación de entrega.

Se registra por separado el estado de cada afirmación. **Documentado** exige fuente y página. **Derivado** indica un cálculo o código referenciado. **Hipótesis** identifica una correspondencia todavía sin contrastar. **Verificado en equipo** exige registro de prueba y configuración. **Dudoso**, **ilegible**, **contradictorio** o **desconocido** dejan bloqueada la operación que dependa de ese dato. Si dos fuentes discrepan se conservan ambas y el caso de prueba necesario para resolverlo.

El estado de sesión distingue lo importado de un archivo, lo observado en MIDI, lo solicitado por el usuario y lo confirmado mediante respuesta. Después de un cambio de programa se invalidan los valores activos que ya no pueden atribuirse al nuevo sonido. Un archivo importado conserva su origen y su fecha. Una copia offline nunca demuestra por sí sola el estado actual del sintetizador.

## 5. Operaciones y límites

Cada operación declara finalidad, ámbito de escritura, efectos secundarios, requisitos de modo y selector, información que debe preservarse, unidades transferidas, política de fragmentación y forma de comprobar el resultado. Si se desconoce el comportamiento ante una interrupción, no reintentar automáticamente una grabación.

Separar lectura temporal, edición temporal, grabación persistente, envío de controles, selección de programa, importación de archivo, copia de registro, renombrado, exportación y restauración en hardware. Una misma acción musical puede necesitar varios mensajes. Una modificación de archivo puede exigir mantener campos derivados. El perfil indica si la respuesta es un mensaje, una relectura, una comparación binaria o si no se dispone de confirmación.

El diseñador gráfico podrá referirse a un parámetro por su identidad y elegir una presentación adecuada. Las coordenadas, colores y componentes Lazarus se definen en otra capa. Un monitor MIDI y un editor gráfico deben poder consultar la misma ficha.
