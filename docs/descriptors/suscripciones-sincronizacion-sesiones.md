# Suscripciones y sincronización entre vistas y sesiones · Propuesta TVF

[Ediciones concurrentes y conflictos](ediciones-concurrentes-conflictos.md) · [Resolución de vínculos en ejecución](resolucion-vinculos-ejecucion.md) · [Componentes vinculables](componentes-vinculables-lazarus.md) · [Contenedor y sesiones](contenedor-vistas-sesiones-transporte.md) · [Presentaciones TVF](presentation-tvf.md)

Esta propuesta define el comportamiento observable que necesitamos al conectar vistas LCL con sesiones. Los nombres de estados, mensajes y mecanismos son de diseño, sin clases ni código implementados. La terminología «instantánea» de esta propuesta designa una copia coherente del estado de la sesión. En el caso del JD-08, una instantánea procedente de SVD es además una copia de un archivo y tiene su propia procedencia.

## 1. Objetivo

Una vista debe poder abrirse, mostrar el estado conocido y seguir recibiendo cambios de la instancia que representa. Dos controles que observan la misma instancia deben mostrar el mismo estado de sesión. Dos vistas que seleccionan instancias diferentes no deben intercambiar sus valores.

El flujo de datos se separa en tres responsabilidades.

| Pieza | Responsabilidad |
|---|---|
| Sesión o documento | Mantener estado, revisiones y procedencia por instancia |
| Suscripción | Asociar una vista o adaptador con una selección y su generación |
| Adaptador visual | Presentar estado y convertir acciones del usuario en intenciones |

La sesión es fuente del estado compartido. La vista puede conservar estado visual propio, como foco, posición o selección. Un campo que el usuario está editando puede mantener temporalmente una entrada local sin que esa entrada sea todavía un valor enviado o confirmado.

## 2. Qué se identifica

La clave de una instancia incluye lo necesario para distinguir el dato: sesión o documento, revisión aplicable, área, parámetro y sus selectores resueltos. Parte, tono, parcial, tecla y canal se incluyen cuando correspondan al propietario. No se asignan selectores de tono a un estado cuyo propietario sea un canal.

| Identidad | Ejemplo | Uso |
|---|---|---|
| Sesión | JV-2080 A | Aislar una unidad de trabajo |
| Documento | Backup JD-08 abierto | Diferenciar una instantánea de otra |
| Instancia | Sesión D, área temporal, parte 2, parcial 2, cutoff | Identificar el valor compartido |
| Vista | Apertura concreta de TVF | Mantener selección y ciclo de vida visual |
| Elemento | tvf.cutoff.slider | Localizar el control y su referencia semántica |
| Suscripción | Vista, selección y generación locales | Entregar solo cambios de la instancia vigente |
| Operación | Petición local con contexto congelado | Registrar solicitud y su resultado |

La identidad de un documento no se deduce únicamente de su nombre o ruta. Dos aperturas o revisiones de un backup pueden ser distintas. El foco identifica la vista que recibe una orden contextual nueva y no cambia la instancia o el destino de una operación ya creada.

## 3. Qué estado se sincroniza

Una actualización puede afectar a una o varias dimensiones. Se presentan de forma independiente cuando corresponda.

| Dimensión | Ejemplos |
|---|---|
| Valor confirmado | Último valor leído o confirmado con evidencia suficiente en su ámbito |
| Observación | Dato recibido, canal, momento, candidatos y procedencia |
| Solicitud | Valor solicitado, operación local y estado del envío |
| Documento | Valor importado o modificado localmente y revisión del archivo |
| Disponibilidad | Desconocido, conocido, parcial, inválido o conflicto |
| Capacidad | Lectura, observación, escritura o persistencia, cada una con su condición |
| Evidencia | Fuente documental, estado de interpretación y validación física |
| Diagnóstico | Error de validación, timeout, desconexión, ambigüedad o dato fuera de dominio |

Un estado de presentación como «solicitado» no reemplaza el último valor confirmado. Un dato observado puede carecer de conversión a valor musical. Un documento importado puede estar íntegro y seguir siendo una instantánea distinta del estado actual del instrumento. «Documentado» y «verificado en hardware» son afirmaciones separadas.

La selección de parte o tono de una vista no es automáticamente estado global de la sesión. La información que deban compartir varias vistas se define explícitamente. Foco, desplazamiento y posición de ventanas permanecen en la vista.

## 4. Instantánea inicial y actualizaciones

Una suscripción necesita una instantánea inicial coherente y, desde un límite bien definido, los cambios posteriores. El requisito funcional es que un cambio no se pierda en la ventana entre obtener la instantánea y empezar a escuchar, y que un mismo cambio no se aplique dos veces.

Se propone un contrato observable:

1. La vista declara sesión o documento, consulta de instancias y generación de selección. La consulta se valida contra el descriptor y el contexto.
2. La fuente registra la suscripción y obtiene una instantánea consistente con una **revisión de referencia**. El registro y el límite de esa instantánea deben formar una operación lógica indivisible desde la perspectiva del suscriptor.
3. Se entrega la instantánea con esa revisión. Los cambios posteriores relevantes se entregan en orden definido para la misma fuente. La implementación puede almacenar temporalmente los cambios ocurridos durante la entrega inicial.
4. El suscriptor aplica cada cambio una vez y conserva la revisión o posición de entrega que le permite detectar una actualización repetida o una interrupción comunicada.
5. Si la fuente no puede garantizar continuidad, lo comunica y la vista solicita una nueva instantánea. Mientras se resincroniza, el estado afectado se indica como desactualizado o sin confirmar según corresponda.

Este contrato puede implementarse con una suscripción que entregue la instantánea como primer evento, o con una instantánea más un registro y barrera de revisión. La elección técnica queda abierta. Cualquier alternativa debe cumplir el mismo comportamiento. No basta con leer primero y suscribirse después sin coordinar ambas operaciones.

### Revisiones y alcance

Se propone que cada fuente de estado, sesión o documento mantenga una revisión monotónica local. Una actualización confirmada por esa fuente avanza su revisión. Una revisión es un mecanismo interno de orden y no significa que el instrumento haya confirmado un valor.

Una actualización de fuente puede contener cambios en varias claves que deban presentarse de forma coherente. Su entrega debe preservar ese conjunto como una unidad lógica para la vista interesada, sin exponer una mitad como si fuera el estado final. La implementación decidirá si usa un evento compuesto o un mecanismo equivalente.

Las revisiones de dos sesiones, o de una sesión y un documento, no son comparables entre sí. Una vista que combine varias fuentes mantiene la revisión de cada una. No se promete una instantánea atómica entre el instrumento MIDI y un archivo SVD. Si una operación necesita coherencia entre fuentes, deberá definir su propio contrato y evidencia.

### Filtrado y continuidad

Una suscripción puede recibir solo las instancias que le interesan. Por ello, que dos eventos visibles tengan números de revisión no consecutivos **no implica por sí mismo pérdida**, ya que pueden existir cambios no relacionados en la fuente. La continuidad se garantiza mediante el contrato de entrega de la suscripción, un cursor o una señal explícita de pérdida. La representación concreta del cursor queda por diseñar.

Si se agota una cola, se pierde conectividad interna, se descarta un evento necesario o no se puede continuar desde el cursor, la fuente comunica una discontinuidad. La vista no extrapola valores. Solicita o recibe una nueva instantánea consistente y sustituye su estado derivado bajo una nueva barrera.

## 5. Ciclo de una suscripción

| Fase propuesta | Comportamiento |
|---|---|
| Preparación | Resolver sesión, identidad visual, referencia y selección |
| Pendiente | Faltan selector, compatibilidad o condición. No hay instancia atribuida |
| Inicialización | Registrar la suscripción y obtener la instantánea con una barrera consistente |
| Activa | Aplicar cambios relevantes ordenados y mostrar sus estados |
| Resincronización | Existe discontinuidad o cambio incompatible. Obtener de nuevo el estado de la fuente |
| Cierre | Desconectar la suscripción y descartar entregas visuales obsoletas |
| Cerrada | No actualizar componentes de esa vista |

Un control puede estar asociado al parámetro como definición y aún no tener una instancia suscrita. Un error de referencia afecta al elemento o superficie según su alcance. Una regla de visibilidad o selección desconocida se comunica conforme a la gramática propuesta y no se transforma en un valor por defecto.

Cada suscripción captura id de vista, clave o consulta de instancia y una generación local de selección. Al procesar una entrega en la interfaz se comprueba que la vista y la generación sigan vigentes. Ese control evita actualizar un componente o selección antiguos. No identifica el origen de una respuesta MIDI externa.

## 6. Cambio de selección

1. La vista solicita cambiar de parte, parcial, tono, área, documento o modo según su diseño. Validar que la selección sea representable y resolver las condiciones aplicables.
2. Se incrementa la generación de esa selección visual y se deja de presentar la instancia anterior como activa.
3. Se cierra o invalida la suscripción anterior y se inicia la nueva mediante el contrato de instantánea y actualizaciones.
4. Mientras se establece la nueva suscripción, el control muestra selección pendiente o valor desconocido. No copia automáticamente el valor de la instancia anterior.
5. Una actualización de la instancia anterior solo se incorpora a su estado de sesión o historial si su atribución es fiable. Una entrega destinada a la generación visual anterior se descarta de esa vista.
6. Si una operación anterior ya se había transmitido, mantiene su contexto congelado. La selección nueva no modifica su destino.

Un cambio de foco por sí solo no cambia los selectores de una vista ni cancela sus operaciones. Dos vistas de la misma sesión pueden seleccionar tonos diferentes y suscribirse a instancias diferentes.

## 7. Varias vistas y controles

### Misma instancia

Si el deslizador y el campo numérico muestran el mismo cutoff de D-110, ambos obtienen el mismo estado de sesión. Un gesto del usuario genera una sola intención sobre esa instancia. La vista refleja el estado de la solicitud en ambos elementos, sin que la actualización programática del segundo genere otro envío.

Si otra vista muestra la misma instancia, recibe la actualización compartida. Sus características visuales y foco permanecen independientes. La implementación puede compartir una suscripción subyacente por eficiencia, siempre que conservar referencias y ciclo de vida de cada observador no cambie el comportamiento observable.

### Instancias distintas

Si una vista muestra el tono 1 y otra el tono 2 del JV-2080, cada una se suscribe a su propia instancia. Cambiar el tono de una vista no debe cambiar la selección de la otra salvo que una función de selección compartida lo indique expresamente.

Una acción lanzada desde el contenedor se dirige a la sesión y contexto de la vista activa al invocarla. Una acción sobre un control se dirige a la sesión y la instancia asociadas a esa vista. En ambos casos la operación conserva su destino después de iniciarse.

## 8. Edición local y cambios concurrentes

El adaptador diferencia una actualización procedente del modelo de un gesto iniciado por el usuario. La primera no produce por sí misma una nueva intención ni retransmite MIDI. Un control compuesto coordina sus elementos para que un solo gesto produzca una sola intención.

Mientras el usuario edita texto o arrastra un control puede llegar otra actualización de la misma instancia. No se debe sobrescribir silenciosamente una entrada en curso ni fingir que ambas versiones son la misma.

Se propone conservar:

- El valor confirmado o observado más reciente de la sesión y su revisión.
- La entrada local en curso, su valor base y la revisión desde la que se inició, cuando exista.
- Las solicitudes emitidas, su operación y su resultado, separadas de la entrada local.

La interfaz informa de una modificación externa concurrente y conserva las dos perspectivas cuando puedan diferir. El usuario o una política explícita por operación decide cómo resolverla. La política concreta para fusionar, sustituir, aplicar o descartar una edición queda pendiente. No se aplica una regla general de «el último gana» a datos cuyo efecto o persistencia se desconozcan.

Si una edición local no necesita conexión y la aplicación decide ofrecerla, se identifica como local. El envío posterior vuelve a resolver capacidades y precondiciones. Los bindings SVD del JD-08 actualmente no habilitan la escritura de campo, aunque se pueda mostrar un control representativo.

## 9. D-110 · Dos parciales

Dos vistas usan la sesión D y Tone Temporary por unidad. La vista A selecciona parte 2 y parcial 2. La vista B selecciona parte 2 y parcial 1.

| Evento | Comportamiento |
|---|---|
| A se abre | Se suscribe al cutoff de parte 2, parcial 2. Hasta tener evidencia muestra «sin leer» |
| B se abre | Se suscribe a otra instancia. Su valor no se copia de A |
| Lectura D1 de A | La operación conserva la dirección 04 02 55 hex y el contexto original |
| A cambia al parcial 1 antes de la respuesta | Se inicia otra suscripción. Un resultado atribuible a parcial 2 no se presenta como valor del parcial 1 |
| A y B muestran ahora la misma instancia | Reciben el mismo estado compartido, con selecciones y componentes propios |
| Se cierra A | Se desconectan sus entregas. B y la sesión continúan si siguen abiertas |

Los datos solo pasan a «confirmados» si la lectura y su atribución cumplen el perfil. Una respuesta compatible recibida después de timeout puede ser ambigua. El cambio de generación visual no resuelve esa ambigüedad del protocolo.

## 10. JV-2080 · Valor base y ajuste por canal

El cutoff base patch.tone.filter.cutoff y el ajuste part.soundController5 son instancias distintas. El primero se selecciona por tono y área. El segundo se selecciona por canal receptor.

Supongamos que una lectura atribuible confirma cutoff base 50. Una acción de usuario solicita +6 en el control de interpretación J2. El dato MIDI correspondiente es 70.

| Estado | Valor que se presenta |
|---|---|
| Cutoff base | 50, confirmado en el ámbito consultado |
| Ajuste J2 | +6 solicitado o enviado según el resultado local |
| Confirmación J2 | No disponible mediante ese CC |
| Segunda vista del mismo tono | Recibe el estado del cutoff base |
| Vista que sigue el mismo canal | Puede presentar el estado solicitado de J2, sin convertirlo en cutoff confirmado |

Una segunda solicitud +6 no se acumula como +12. Las vistas no suman ambos valores para calcular una frecuencia. En Performance parte 10 se necesita la ruta de Rhythm Setup y una tecla. La vista Patch no cambia a esa ruta por inferencia.

## 11. JD-08 · Documento y monitor MIDI

La vista SVD selecciona documento, patch y tono. Si B1 puede leer la instantánea bajo sus condiciones, publica su resultado con procedencia de archivo y revisión del documento. La edición de campo sigue deshabilitada por el descriptor actual. Si dos representaciones discrepan, se publica un conflicto que conserva ambas.

El monitor MIDI puede observar un CC 3 de valor 64 en un canal. Ese dato se publica como observación de puerto y canal, con las posibles partes y momento. No se publica automáticamente como cutoff 64 del tono seleccionado ni se modifica el SVD. Si CH.A y CH.B comparten canal se mantiene la ambigüedad. CC 9 sigue las mismas cautelas respecto a su relación candidata con resonancia.

Una vista que muestre archivo y monitor a la vez mantiene las revisiones de ambas fuentes por separado. Su coincidencia temporal aparente no demuestra que representen el mismo estado del instrumento.

## 12. Cierre, desconexión y sobrecarga

| Evento | Comportamiento propuesto |
|---|---|
| Cierre de control o vista | Desconectar suscripciones y evitar callbacks a componentes destruidos. La sesión puede seguir abierta |
| Cierre de última vista | Aplicar la política de sesión elegida. No perder cambios u operaciones sin informarlo |
| Cierre de sesión | Impedir nuevas acciones, resolver o invalidar suscripciones y operaciones según fase |
| Desconexión de puerto | Actualizar disponibilidad y clasificar operaciones afectadas. No afirmar que los bytes ya aceptados no llegaron |
| Reconexión | Nueva generación de ruta. El estado actual del instrumento sigue sin confirmar hasta nueva evidencia |
| Cola de entrega llena o pérdida de eventos | Comunicar discontinuidad y resincronizar la fuente afectada. No simular continuidad |
| Eventos duplicados | Evitar aplicar dos veces el mismo evento identificable. Si no puede identificarse la duplicación, conservar incertidumbre |
| Estado o descriptor incompatible | Invalidar suscripciones afectadas y mostrar diagnóstico, sin sustituir el contexto |

El cierre de una suscripción no borra automáticamente el estado de la sesión. La aplicación debe liberar las referencias que no correspondan, evitar retener vistas destruidas y no mantener un crecimiento ilimitado de colas o historial. Los límites concretos, políticas de retención y mecanismo de recuperación quedan por definir y medir.

## 13. Condensación de actualizaciones visuales

Una interfaz puede necesitar evitar repintados excesivos, especialmente al arrastrar un control. Puede condensar representaciones intermedias solo si conserva el último estado coherente y no oculta transiciones necesarias para el usuario o para las operaciones.

Los cambios de conflicto, error, resultado incierto, confirmación, capacidad o procedencia no deben descartarse silenciosamente. La condensación visual no elimina eventos de protocolo, no altera una transacción y no convierte un valor solicitado en confirmado. La política y sus límites se probarán con el widgetset y el transporte elegidos.

## 14. Trazas y diagnóstico

Cada entrega diagnóstica puede registrar ids locales de sesión, vista y suscripción, clave de instancia, generación visual, revisión de fuente, operación cuando exista, procedencia, estado y motivo de rechazo o discontinuidad. Los datos se vinculan al [formato de trazas propuesto](formato-trazas-escenarios-midi.md) cuando se formalice.

Un registro local puede correlacionar el trabajo interno. No debe añadirse un id a un mensaje MIDI ni utilizarse como evidencia de que una respuesta externa corresponde a una solicitud. Las capturas reales y configuraciones de puertos permanecen en la ubicación que el usuario elija.

## 15. Casos de aceptación propuestos

| ID | Escenario | Resultado esperado |
|---|---|---|
| U01 | Abrir una vista sin valor conocido | La instantánea muestra desconocido sin producir envío |
| U02 | Cambio de estado entre registro y entrega inicial | El cambio aparece una vez, sin pérdida entre instantánea y suscripción |
| U03 | Dos cambios de la misma fuente | Se aplican en el orden garantizado y no se retrocede a una revisión anterior |
| U04 | Dos claves cambiadas en una unidad lógica | Una vista interesada no presenta la mitad como estado final |
| U05 | Suscripción filtrada salta revisiones de otras claves | No interpreta la diferencia numérica como pérdida por sí sola |
| U06 | Discontinuidad comunicada | Marca estado afectado como desactualizado y solicita una instantánea nueva |
| U07 | Entrega duplicada identificable | No aplica dos veces el cambio |
| U08 | D-110, cambio de parcial durante lectura | Una respuesta anterior atribuible no modifica el parcial nuevo |
| U09 | Callback de generación anterior llega al hilo de interfaz | No actualiza la selección o el componente actual |
| U10 | Dos controles muestran la misma instancia | Un gesto produce una intención y ambos reflejan el estado |
| U11 | Dos vistas de un instrumento en tonos distintos | Cada una muestra solo la instancia que selecciona |
| U12 | Dos vistas muestran la misma instancia y una se cierra | La otra continúa, sin callbacks a la vista cerrada |
| U13 | Edición local y cambio externo simultáneo | Conservar entrada local y nuevo estado de sesión; indicar conflicto o cambio concurrente |
| U14 | JV-2080, cutoff 50 y J2 +6 solicitado | Mantener ambos estados independientes sin confirmar J2 |
| U15 | JD-08, archivo abierto y CC 3 observado | El dato bruto no actualiza la instantánea ni el tono por inferencia |
| U16 | JD-08, canales de parte coinciden | Presentar destinos candidatos sin elegir uno automáticamente |
| U17 | Timeout y respuesta indistinguible posterior | No confirmar automáticamente una solicitud nueva |
| U18 | Desconexión tras entrega al backend | Resultado incierto cuando corresponda. Sin retracción supuesta |
| U19 | Reconexión o pérdida de continuidad | Revalidar ruta y resincronizar estado interno sin afirmar estado físico del instrumento |
| U20 | Sesión y archivo con revisiones diferentes | No compararlas como un reloj único ni afirmar instantánea conjunta |
| U21 | Estado unknown o referencia inválida | Mostrar diagnóstico y no crear una instancia por defecto |
| U22 | Actualización del modelo modifica un control | No se emite una intención MIDI de retorno |
| U23 | Cola visual saturada | Comunicar discontinuidad o aplicar política segura. No ocultar conflicto, error o confirmación |
| U24 | Vista cerrada con mensajes en curso | No acceder a componentes destruidos ni cancelar implícitamente otra vista |
| U25 | Ejecución en el diseñador Lazarus | No abrir puertos ni enviar mensajes. Vista previa identificada como sintética |

Son criterios de diseño, no pruebas ejecutadas. Deben realizarse por capas, primero con fuentes y reloj controlados, después con backend y, cuando corresponda, con hardware.

## 16. Decisiones abiertas

Mecanismo concreto para la barrera de instantánea y suscripción, formato de cursor, acceso concurrente y entrega en LCL, reglas de reconciliación de ediciones, límites de colas e historial, política al cerrar la última vista y estrategia de retención. Quedan pendientes el simulador, el backend, las pruebas con instrumentos y la elección de componentes LCL. Ninguna regla de este documento modifica una capacidad de los descriptores existentes.
