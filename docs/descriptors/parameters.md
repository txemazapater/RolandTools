# Parámetros, tipos de datos y enlaces · Borrador 0.1

[Contrato general](format.md) · [Fichas de cutoff](cutoff.md) · [Comparativa de modelos](comparison.md)

Esta ampliación define el significado de los datos antes de elegir su serialización. Las tablas expresan decisiones de diseño. Un nombre de campo sirve para discutir su función y no obliga a usar una clase, componente o tipo de Pascal determinado.

## 1. Qué representa un parámetro

Un parámetro describe una propiedad nativa de una entidad, o un ajuste de interpretación con efecto propio. Tiene una identidad estable y un dominio de valores. Un enlace, o binding, describe cómo se accede a ese parámetro en un contexto concreto. El concepto musical agrupa propiedades afines para búsquedas y presentación.

La prueba para decidir si dos accesos corresponden al mismo parámetro es preguntar qué dato quedaría confirmado tras leer cada uno. Si ambos identifican el mismo estado de la misma instancia y existe una correspondencia conocida, pueden compartir parámetro. Si uno modifica la interpretación de otro, tienen estados separados. Si la relación aún se investiga, se conserva como candidata sin sincronización automática.

| Nivel | Contenido | Ejemplo en el JV-2080 |
|---|---|---|
| Concepto | Afinidad musical, sin unidad ni escala implícitas | filter.cutoff |
| Definición | Propiedad del modelo y su propietario | patch.tone.filter.cutoff |
| Instancia | Propiedad localizada en un instrumento y un ámbito | Dispositivo 1, Patch temporal, tono 2 |
| Enlace | Acceso concreto y significado de sus datos | SysEx nativo, dirección 03 00 12 51 hex |
| Evidencia de estado | Valor obtenido, momento, alcance y procedencia | Un DT1 válido devolvió 50 en esa dirección, supuesto de ensayo |

Una definición se declara una sola vez aunque existan cuatro tonos o 256 posiciones. Las instancias se distinguen por dispositivo o documento, área, selección y propietario. El mismo patch cargado en dos partes puede tener ediciones temporales distintas. Dos unidades idénticas conectadas a puertos diferentes nunca comparten automáticamente el estado.

## 2. Contrato de parameters

| Campo | Presencia | Semántica |
|---|---|---|
| id | Obligatoria | Ruta estable y única dentro del modelo. Sin ordinal de instancia, traducción, número de CC ni dirección física |
| nativeName | Obligatoria | Etiqueta original y localizador de la fuente. Los alias de panel y manual pueden coexistir |
| owner | Obligatoria | Referencia a la entidad de la ficha. Determina los índices necesarios para resolver una instancia |
| concept | Opcional | Término compartido para búsqueda. Su igualdad no autoriza copiar valores |
| role | Obligatoria | Valor base, ajuste de interpretación, selector, control de efecto pendiente de determinar o representación derivada. Un derivado sin edición independiente se conserva como componente del enlace |
| valueKind | Obligatoria | Clase lógica de valor según la tabla de tipos |
| domain | Obligatoria | Dominio nativo, total o parcial. Indicar lo desconocido y aportar fuente para cada límite |
| display | Opcional | Etiqueta, forma de presentar el valor y unidad visible. Sin coordenadas de interfaz |
| default | Opcional | Solo valor inicial documentado para un contexto. No sustituye una lectura pendiente |
| dependencies | Condicional | Relaciones con selectores, restricciones o conjuntos de actualización. Cada una debe declarar su efecto |
| evidence | Obligatoria | Una o más referencias que permitan auditar identidad, tipo, límites y relaciones por separado |

La identidad completa combina fabricante, modelo y ruta de parámetro. Un cambio de etiqueta conserva la identidad. Si cambia el significado de una ruta, se crea una identidad nueva y se documenta la migración. El firmware delimita la validez de una definición o enlace cuando hay divergencias conocidas.

### Dominio lógico

Para cantidades se indican mínimo y máximo inclusivos, paso, origen del paso y unidad. Si el paso es uno, 0–100 admite 101 posiciones. La unidad puede ser un índice sin dimensión física. Si se desconoce una curva en hercios, se mantiene el índice. Los extremos del dominio no implican una respuesta acústica lineal.

El dominio puede incluir intervalos disjuntos, valores especiales con identidad propia y exclusiones explícitas. OFF puede ser una opción legítima en un selector de canales. No equivale a desconocido, ausencia de datos ni a una orden de poner el canal a cero. Un hueco sin documentación se deja sin clasificar. Los valores reservados conocidos se conservan al leer y se excluyen al editar.

## 3. Tipos lógicos

| valueKind | Qué debe declarar el descriptor | Comparación y caso de uso |
|---|---|---|
| Entero | Intervalos, paso y unidad o índice | Igualdad exacta. Cutoff 0–100 o 0–127 |
| Decimal exacto | Escala decimal o fracción, paso y unidad | Comparar en la escala declarada. Una indicación con decimales no demuestra resolución adicional |
| Booleano | Dos estados con etiquetas inequívocas | Los valores MIDI que significan activado y desactivado se definen en el enlace |
| Enumeración | Identificadores estables por opción, etiquetas y orden de presentación | Comparar por identidad de opción. Un modo de filtro es una categoría, aunque se codifique con un entero |
| Máscara | Identidad de cada indicador, combinaciones válidas y bits conocidos | Comparar indicadores de forma independiente. Partial Mute del D-110 precisa conservar bits ajenos |
| Texto | Repertorio admitido, longitud lógica y reglas de presentación | El enlace especifica bytes, relleno y terminador. El nombre SVD ocupa 16 bytes |
| Bytes opacos | Longitud o referencia al bloque que la fija | Comparación binaria y conservación. Sin edición semántica mientras falte evidencia |

Los valores especiales complementan un tipo y no obligan a inventar equivalencias numéricas. Un grupo repetido pertenece a la estructura de entidades. Una reserva de nueve parciales puede exigir una operación indivisible aunque cada reserva sea un entero. Una petición, un volcado y una grabación son operaciones.

### Cuatro dominios que conviene separar

| Dominio | Pregunta | Ejemplo JD-08 |
|---|---|---|
| Nativo | ¿Qué ajuste entiende el músico en este instrumento? | Posición de cutoff 0–100 |
| Presentación | ¿Qué etiqueta y representación verá? | CUTOFF FREQ, índice sin unidad Hz demostrada |
| Transporte | ¿Qué datos admite el mensaje? | CC 3 con dato MIDI de siete bits. Conversión efectiva pendiente |
| Archivo | ¿Qué debe conservarse o calcularse? | Un byte visible y un entero little endian de dos bytes según JDTools |

El tipo lógico nunca impone el ancho del transporte. Una magnitud con signo puede viajar con sesgo en un byte positivo. Dos bytes pueden ser un entero little endian, dos nibbles o dos dígitos en base 128. El tamaño por sí solo no permite elegir.

## 4. Contrato de bindings

Cada enlace apunta a un solo parámetro u operación. Un parámetro admite cero o más enlaces. Un enlace puede tener varios componentes si representan juntos una sola propiedad. Cada componente lleva su propio localizador, codificación, transformación y evidencia. Una operación puede afectar a varios parámetros y debe declarar el conjunto.

| Campo | Presencia | Pregunta que resuelve |
|---|---|---|
| id y target | Obligatoria | ¿Qué enlace es y a qué definición se refiere? |
| profile | Obligatoria | ¿Qué reglas versionadas rigen el mensaje o contenedor? |
| context, area y selector | Según ámbito | ¿En qué modo, memoria, canal, parte y conjunto de elementos es válido? |
| effect | Obligatoria | ¿Sustituye el valor base, fija un desplazamiento, aporta un evento, selecciona un destino o representa una instantánea? |
| locator | Obligatoria por componente | ¿Es un CC, dirección SysEx o campo relativo a un registro? |
| encoding | Obligatoria por componente | ¿Cómo se separan bytes, signo, sesgo, máscara, ancho y orden? |
| mapping | Obligatoria por sentido | ¿Cómo se traduce entre dato decodificado y dominio nativo? Puede declararse desconocida |
| capabilities | Obligatoria | ¿Qué permite este acceso y con qué condiciones, según el contrato general? |
| consistency | Condicional | ¿Qué componentes deben coincidir, preservarse o cambiar juntos? ¿Cómo se comprueban? |
| evidence | Obligatoria | ¿Qué fuente respalda cada afirmación y para qué revisión? |

Un perfil describe el procedimiento común de intercambio. Para un campo SysEx se declaran conjuntamente la lectura RQ1 y la recepción o emisión DT1 cuando comparten localización y valor. Una transacción puede generar varios mensajes. El enlace hereda del perfil el checksum y la segmentación. El descriptor del modelo fija las excepciones. El dispositivo conectado aporta el número de unidad y el canal efectivo.

### Codificaciones y transformaciones

Primero se distingue el soporte físico del valor decodificado. Después se aplica el significado musical. La lectura y la escritura se especifican independientemente.

| Transformación | Evidencia necesaria | Ejemplo |
|---|---|---|
| Identidad | Mismo dominio y mismo significado | Campo temporal del D-110, 50 decimal viaja como 32 hex |
| Sesgo y escala | Punto neutro, paso y extremos | CC 74 del JV-2080, 64 equivale a desplazamiento cero |
| Enumeración o umbral | Códigos, intervalos y estados | Si varios datos representan ON, declarar el dato de envío preferido |
| Tabla | Fuente, versión, índices válidos y valores repetidos | Cutoff de JDTools, 50 se representa como 511 |
| Sin determinar | Localizador conocido y prueba pendiente | CC 3 del JD-08 frente al índice nativo |

Un mapeo se clasifica por sentido como exacto, con pérdida o desconocido. Una tabla muchos a uno no proporciona una inversa única. Si una conversión exige redondeo, el enlace declara regla y error admisible. Sin esa regla se rechaza la edición ambigua. No redimensionar automáticamente 0–100 a 0–127, recortar al límite ni seleccionar la primera opción disponible.

## 5. Resolución y estado de sesión

1. Identificar la intención. Leer un estado, editar el temporal, modificar la interpretación, editar un archivo y grabar en memoria son operaciones distintas.
2. Resolver propietario, área e índices. Conservar el conjunto de destinos cuando una acción pueda afectar a varios tonos. Si falta un selector, impedir la edición individual.
3. Elegir los enlaces válidos para el modo, alcance, dirección y evidencia. Si quedan dos alternativas con efectos distintos, pedir una elección explícita. Si ninguna cumple, mostrar el motivo.
4. Validar dominio, restricciones, transformación y representación física antes del envío. Una herramienta de diagnóstico puede registrar datos en bruto sin atribuirles un valor musical.
5. Conservar por separado el último valor confirmado, el solicitado y las observaciones pendientes. Verificar por respuesta o relectura si el perfil lo permite. Una transmisión correcta solo prueba que el envío fue aceptado por el transporte.
6. Cambiar de contexto invalida las atribuciones incompatibles. Mantener el histórico y la información del documento abierto. Una respuesta tardía de otro patch no actualiza la selección actual.

**Conflictos.** Un dato fuera de dominio se conserva en bruto y se marca como inválido o pendiente de interpretar. Un timeout deja el valor sin confirmar. Si las dos representaciones SVD discrepan, mostrar el conflicto, conservar ambas y evitar reparaciones implícitas. La comparación binaria incluye incluso campos invisibles para el editor.

**Persistencia.** Guardar una biblioteca local, modificar el temporal y grabar en el instrumento tienen efectos diferentes. Ningún enlace de archivo debe disparar una restauración ni ninguna edición de panel una escritura permanente por defecto.

## 6. Revisión mínima de una ficha

Una ficha está lista para una operación cuando la identidad es única, todas sus referencias se resuelven, las condiciones de selección son comprobables, el dominio y la conversión de ese sentido están respaldados y hay un criterio de aceptación. Si falta información, queda disponible la parte documentada. El JD-08 puede registrar CC 3 y mostrar su dato bruto aunque la sincronización con el tono siga pendiente.

La evidencia se evalúa por afirmación. Una fuente técnica puede demostrar la codificación de un conversor sin demostrar el comportamiento del firmware. Los [casos de cutoff](cutoff.md) muestran cómo aplicar esta distinción.
