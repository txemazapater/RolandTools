# Puertos MIDI, colas e identificación · Propuesta de diseño

[Transacciones SysEx D-110 y JV-2080](transacciones-sysex-d110-jv2080.md) · [Contenedor y sesiones](contenedor-vistas-sesiones-transporte.md) · [Parámetros y bindings](parameters.md) · [D-110](../../models/roland/d-110/README.md) · [JV-2080](../../models/roland/jv-2080/README.md) · [JD-08](../../models/roland/jd-08/README.md)

Esta propuesta desarrolla el transporte para los tres modelos. Los límites de sus perfiles proceden de las fichas y manuales del proyecto. Las reglas de gestión de sesiones, colas y diagnóstico son decisiones de diseño pendientes de implementación y verificación. Ningún ejemplo demuestra que el equipo esté conectado o que una ruta física exista.

## 1. Identidades distintas

| Identidad | Contenido | Función |
|---|---|---|
| Modelo | Fabricante, modelo y revisión del descriptor | Elegir definiciones y perfiles |
| Sesión | Identificador local y origen de trabajo | Separar instancias, vistas y operaciones |
| Puerto | Entrada o salida conocida por el backend | Abrir y compartir un recurso del sistema |
| Ruta | Salida, entrada esperada, conexiones conocidas y perfil | Resolver un recorrido de operación |
| Destino | Canal, parte o identificador SysEx según el perfil | Construir el mensaje y delimitar receptores posibles |
| Origen observado | Puerto de entrada y campos realmente presentes | Determinar candidatos, sin inventar procedencia |
| Operación | Id local y contexto congelado | Registrar intención y correlación interna |
| Documento | Archivo y revisión de contenido | Mantener una instantánea fuera de línea |

El id de operación pertenece a la aplicación. Los protocolos MIDI aquí descritos no lo llevan como correlación de respuestas. La sesión puede incluir conexiones y documentos diferentes. Un documento SVD no demuestra el estado actual del JD-08.

## 2. Registro de puertos y rutas

El backend informa qué entradas y salidas puede enumerar y abrir. El registro mantiene para cada puerto la dirección, identificador ofrecido por el backend, nombre visible, disponibilidad, capacidades conocidas y estado de apertura. Los nombres visibles pueden repetirse o cambiar. Los identificadores persistentes dependen de la plataforma y el backend; no se presupone que sobrevivan a una reconexión.

La configuración local asigna puertos de entrada y salida por separado, y conserva la topología conocida con su fuente y fecha de comprobación. Dos puertos con nombre parecido no quedan emparejados automáticamente. Una ruta puede ser salida sin entrada o entrada de monitor. Si se desconoce una conexión o hay fusiones MIDI externas no observables, el alcance real se declara desconocido.

Cuando una ruta desaparece, las sesiones afectadas quedan desconectadas o degradadas. Si reaparece un puerto parecido, el backend puede proponerlo al usuario. No se asigna automáticamente a otra ruta si la identidad no es fiable. Reabrir un recurso no demuestra que el dispositivo ni su estado sean los mismos.

## 3. Identificación y descubrimiento

La aplicación registra modelo y sesión de forma explícita o mediante evidencia disponible. El transporte conserva por separado:

- Identidad configurada por el usuario, con puerto, canal o número de unidad y topología declarada.
- Identidad observada en un mensaje y el puerto donde se recibió.
- Evidencia de correspondencia entre ambas, su método, condiciones y fecha.
- Estado de confianza y ambigüedad, sin afirmar una identidad física única cuando no se puede demostrar.

No se presupone una consulta universal de identidad, un número de serie MIDI ni una respuesta de descubrimiento para ninguno de los tres. Un perfil solo puede usar un procedimiento de identidad si está respaldado por su propia documentación y se ha integrado. La ausencia de respuesta no demuestra qué modelo hay conectado. Una lectura SysEx válida aporta evidencia limitada a esa ruta y a los campos recibidos; no permite distinguir dos unidades que respondan con los mismos datos en una entrada fusionada.

Cada canal se presenta como 1–16 y se convierte al nibble MIDI 0–15 en el perfil. Los números de Device ID y Unit # se guardan en la forma y ámbito documentados por cada modelo. No confundir canal de parte, canal básico y número de unidad.

## 4. Tabla de los tres equipos

| Característica | D-110 | JV-2080 | JD-08 |
|---|---|---|---|
| MIDI de canal | Depende de canales y partes configurados | Depende del modo, canal y filtros de recepción | CH.A y CH.B para partes. CH de sistema cumple otra función |
| SysEx documentado | Roland 41, modelo 16 hex. RQ1/DT1 y un protocolo con confirmación separado | Roland 41, modelo 6A hex. RQ1/DT1 bajo condiciones del perfil | MIDI Chart suministrado indica SysEx no admitido |
| Identificador relevante | Acceso por canal básico o Unit # según área. Valores y codificación se resuelven desde el perfil | Device ID y condiciones del perfil, incluyendo recepción SysEx y modo | CC por canal. No se atribuye un identificador SysEx |
| Lectura de parámetro | RQ1/DT1 si están habilitados y el área lo permite | RQ1/DT1 si Rx.Sys.Excl y modo lo permiten | Sin consulta de patch documentada por MIDI |
| Temporización | Manual, PDF 110, al menos 20 ms entre mensajes unidireccionales | Manual, pp. 187–194, DT1 con grupos de hasta 128 bytes y al menos 20 ms entre envíos | No se deduce una cadencia segura para edición a partir del MIDI Chart |
| Verificación | Respuesta o relectura válidas según operación | Respuesta o relectura válidas según operación | CC observado o archivo importado, cada uno con su alcance |

El D-110 permite en la documentación Unit # 17–32 para acceso por unidad, codificado como Unit # menos uno. En el acceso por canal básico se aplica la forma correspondiente a esa ruta. El descriptor debe resolver área y método; no se usan simultáneamente ambas bases. En JV-2080 se respetan el Device ID y las restricciones del manual y del perfil. GS Scale Tune usa un perfil distinto y no se extrapola al mapa normal.

El JD-08 tiene canales de parte A y B y canal de sistema. Una parte no equivale a un tono A–D. CC 3 puede registrarse como dato observado; su escala y destino sobre tonos siguen pendientes. El modo USB de almacenamiento corresponde a archivos, no a una petición MIDI.

## 5. Recursos compartidos

Un único gestor lógico coordina las aperturas y referencias de cada puerto cuando el backend admite compartirlo. El cierre de una vista no cierra un puerto aún utilizado por otra sesión. Si el backend exige apertura exclusiva, se informa y se adopta una única apertura compartida en la aplicación cuando sea posible; si no lo es, se comunica el conflicto.

Se distinguen tres ámbitos de coordinación:

1. **Puerto de salida**, con una cola que ordena la entrega de mensajes completos al backend. No se intercalan bytes de dos mensajes por accidente. El comportamiento de mensajes de tiempo real durante SysEx depende del protocolo y del backend y debe probarse.
2. **Ruta o dominio de colisión**, que representa el conjunto de entradas, salidas y equipos que podrían producir respuestas o recibir mensajes indistinguibles. Puede agrupar varios puertos si una fusión o una conexión externa los hace confluir. Si la topología es desconocida, se conserva esa incertidumbre.
3. **Operación o transacción**, que conserva sesión, intención, contexto y exclusiones necesarias durante su ciclo de vida. Una secuencia con confirmación no se reduce a una serie independiente de mensajes.

La cola por puerto impide competencia interna sobre ese recurso. No evita por sí sola colisiones entre puertos que terminan en la misma red MIDI. Las exclusiones y la atribución deben considerar el dominio de colisión conocido. Si este no puede determinarse, no se promete aislamiento.

## 6. Unidad de trabajo y estados

Una unidad de trabajo registra id local, sesión, ruta y generación, intención, binding y revisión, área, selectores congelados, prioridad o clase, mensajes previstos, restricciones de fragmentación y temporización, criterio de respuesta, plazo y evidencia. Los valores actuales de selección y foco no sustituyen ese contexto.

| Estado | Significado |
|---|---|
| Preparada | Validada localmente, todavía no entregada a la cola |
| En cola | Espera turno y condiciones |
| Enviando | Entrega al backend en curso; puede haber salida parcial |
| Enviada | Backend ha aceptado la entrega según sus garantías. No confirma recepción física |
| Esperando | Existe una respuesta o relectura esperada |
| Completada y confirmada | Se ha recibido evidencia válida y atribuible que satisface el criterio definido |
| Enviada sin confirmación disponible | El perfil no define un acuse o lectura aplicable |
| Cancelada antes de enviar | Ningún mensaje de esa unidad se entregó al backend |
| Error antes de enviar | No se inició la entrega |
| Resultado incierto | Hubo entrega parcial o completa sin evidencia suficiente, pérdida de ruta, timeout o cancelación posterior |
| Rechazada | La validación o una respuesta identificable impide completar la operación |

Una operación que no espera respuesta puede terminar como enviada sin confirmación disponible. Una operación que requiere varios mensajes no se declara completa por la aceptación del primer mensaje. La persistencia requiere su propia operación y confirmación aplicable. Los estados de valor confirmado, observado y solicitado de la sesión se mantienen separados.

## 7. Planificación de salida

**Propuesta inicial de ordenación.** Dentro de un puerto, usar orden de llegada por defecto. Aplicar las restricciones y exclusiones del perfil antes de entregar cada mensaje. Las secuencias indivisibles o con confirmación mantienen su contexto durante la transacción. No imponer prioridades fijas entre interpretación y edición hasta medir requisitos reales y definir el comportamiento de cada backend.

Para los mensajes unidireccionales del D-110 y DT1 del JV-2080 se aplican los intervalos documentados. El punto de referencia debe ser la mejor señal de finalización o entrega realmente disponible en el backend. Si solo existe aceptación en un búfer, se conserva esa limitación; no se afirma que el intervalo físico entre tramas esté garantizado sin medición. La cola puede usar un margen configurable de forma local cuando el backend lo requiera, sin alterar los límites del descriptor ni inventar una garantía.

El fraccionamiento JV-2080 respeta el máximo documentado de 128 bytes de datos por DT1, junto al direccionamiento y checksum del perfil. La cola no divide una operación arbitrariamente para ajustarla a su propio tamaño. El D-110 con handshake WSD/RQD/DAT/ACK/EOD/ERR/RJC necesita una máquina de estados propia y límites definidos por el protocolo. Una cola de mensajes sueltos no representa esa transacción.

No se inventan plazos universales para respuesta, número de reintentos o velocidad del JD-08. Los plazos configurables de la aplicación son decisiones de espera, no garantías del equipo. No se reintenta automáticamente una operación de escritura o grabación si el resultado podría haber sido aplicado. La recuperación de ERR y RJC de handshake se limita a lo documentado por el protocolo y a una implementación verificada.

## 8. Edición continua y combinación de mensajes

Un slider puede generar muchos cambios locales. El estado visual puede actualizarse inmediatamente como valor solicitado. La política de transmisión continua queda configurable y debe respetar el perfil y las condiciones del dispositivo.

Solo se puede plantear sustituir un mensaje aún no enviado por otro cuando la operación esté declarada como reemplazable y ambos coincidan en sesión, ruta y generación, destino físico, contexto, parámetro, binding, efecto y tipo de mensaje. El protocolo y la intención deben permitirlo. La combinación se desactiva si hay dudas, si cambia el destino, si existe un cambio intermedio con efecto relevante o si otra operación depende del orden.

No se combinan ni reordenan de forma implícita mensajes de lectura RQ1, secuencias con confirmación, Bank Select junto a Program Change, selección RPN/NRPN y Data Entry, operaciones de varios componentes, eventos de notas, cambios de modo, almacenamiento o restauración. Los mensajes ya entregados al backend no se consideran retirables. Al combinar solicitudes aún locales, se conserva el historial y se marca la solicitud anterior como sustituida antes del envío.

Para JD-08, la recepción o el envío bruto de CC no prueba la escala nativa. El envío calibrado desde el control de tono permanece deshabilitado hasta verificar escala y destino. La cadencia segura de CC también queda por medir.

## 9. Entrada y atribución

La entrada se registra primero con puerto, instante, bytes o mensaje decodificado, generación de conexión y estado de integridad. Se mantiene una representación bruta cuando el backend la proporciona. Un monitor de diagnóstico puede verla aunque no haya una sesión atribuible.

El encaminador determina un conjunto de candidatos por puerto de entrada, topología conocida y campos del mensaje. Para CC usa canal y controlador, y para SysEx utiliza únicamente fabricante, modelo, Device ID, comando, dirección y demás campos que realmente existan. Una misma entrada puede tener varias sesiones candidatas. El foco no elimina candidatos.

Para una respuesta solicitada, además se cotejan la operación pendiente, tamaño esperado, dirección o intervalo, fragmentos, identidad y checksum cuando corresponda. Se comprueba que la respuesta sea compatible con el contexto y la generación de ruta. Coincidir en dirección no demuestra por sí solo que la respuesta pertenezca a la última solicitud.

| Resultado de atribución | Tratamiento |
|---|---|
| Un candidato y correlación suficiente | Actualizar la instancia correspondiente con procedencia y evidencia |
| Varios candidatos o correlación insuficiente | Conservar el conjunto o dato bruto y marcar ambigüedad. No confirmar una sesión arbitraria |
| Sin candidato | Mantener en monitor si está habilitado. No alterar una sesión |
| Trama inválida o incompleta | Conservar diagnóstico disponible y no aplicar como valor válido |
| Contexto anterior identificado | Asociar al historial o instancia anterior, no a la selección actual |

Una entrada espontánea y una respuesta solicitada pueden ser indistinguibles. El sistema no las clasifica por el mero hecho de existir una solicitud activa. La selección de la vista no decide el origen. Un CC transmitido por el panel no implica que el parámetro consultable o la posición de archivo tengan el mismo valor.

## 10. Timeout, cuarentena y reconexión

La serialización impide solapar solicitudes indistinguibles dentro de un dominio coordinado, pero no garantiza una correlación inequívoca después de timeout. Un DT1 tardío puede coincidir con una solicitud nueva del mismo destino, dirección y longitud.

Tras timeout o cancelación posterior al envío, se marca resultado incierto y se impide confirmar una solicitud posterior indistinguible mediante una respuesta que podría pertenecer a la anterior. Puede definirse una ventana de espera o drenaje configurable para reducir la probabilidad de confusión, sin presentarla como prueba. Un criterio de recuperación fiable requiere una garantía del protocolo, una nueva ruta verificable, evidencia adicional o una decisión explícita de asumir incertidumbre mostrada al usuario. Si no existe tal criterio, el estado permanece sin confirmar.

Un cambio de foco no cancela nada. Un cambio de contexto conserva el destino de las operaciones ya enviadas. El cierre de una vista elimina solo sus suscripciones. El cierre de una sesión y la desconexión de un puerto impiden nuevas entregas por esa ruta y clasifican las operaciones según la fase alcanzada.

La generación local de una apertura ayuda a rechazar entregas que ya estaban en colas internas. No prueba que bytes recibidos tras reabrir el puerto sean nuevos, ni elimina respuestas retrasadas fuera de la aplicación. La reconexión invalida atribuciones activas que no puedan demostrarse, conserva el historial y no reintenta automáticamente escrituras o acciones persistentes.

## 11. Ejemplos de identificación y colisión

| Situación | Resultado |
|---|---|
| D-110 en entrada y salida exclusivas, Unit # configurado correctamente | Una respuesta compatible aporta evidencia para esa ruta; se validan comando, dirección, longitud y checksum |
| Dos D-110 con mismo Unit # y ruta de entrada fusionada | Respuesta potencialmente de cualquiera. No se declara unidad individual |
| D-110 y JV-2080 comparten puerto | Sus modelos SysEx documentados ayudan a filtrar candidatos. Se mantienen sus IDs, áreas, perfiles y temporización propios |
| Dos JV-2080 con mismo Device ID detrás de una fusión | Sus respuestas pueden resultar indistinguibles aunque las vistas o sesiones sean diferentes |
| JD-08 con CH.A 1 y CH.B 2 | Un CC en canal 1 es candidato a la parte A según configuración; no identifica automáticamente un tono |
| JD-08 con CH.A y CH.B en 1 | Un CC en canal 1 conserva ambas partes como posibles destinos |
| JD-08 y JV-2080 reciben canal 1 en una salida compartida | Un CC 74 u otro CC podría afectar a ambos según sus tablas, filtros y topología. El control de destino debe advertir la posible difusión |
| JD-08 recibe un backup por USB de almacenamiento | Es una operación de archivo independiente de las colas MIDI. La restauración es otra acción |

Estos ejemplos suponen que la configuración de rutas y canales es conocida y correcta. Una configuración local no prueba el cableado ni las fusiones externas.

## 12. Criterios de aceptación

1. Dos sesiones pueden compartir puerto si el backend lo permite, sin que cerrar una vista cierre el recurso de la otra.
2. Dos vistas de una sesión generan una sola operación por acción. Cambiar foco o selección no cambia el destino congelado.
3. Los mensajes SysEx completos mantienen su integridad y una transacción con handshake conserva su secuencia y exclusiones.
4. Los fragmentos DT1 del JV-2080 y los mensajes unidireccionales del D-110 respetan las restricciones de sus perfiles. Los resultados se miden en el backend y, cuando sea posible, en el cable.
5. Se registra cuál es la garantía real de entrega del backend. La aceptación en búfer no se muestra como recepción del equipo.
6. Dos solicitudes indistinguibles no se confirman simultáneamente con una sola respuesta. La respuesta tardía posterior a un timeout no confirma automáticamente una solicitud nueva.
7. Si la topología no permite distinguir dos unidades, el monitor conserva el mensaje y la interfaz muestra candidatos o incertidumbre.
8. En JD-08, CC 3 y CC 9 se registran con puerto y canal. Un canal compartido no identifica por sí mismo parte ni tono. No se convierte el dato al rango del panel sin validación.
9. El ajuste CC 74 del JV-2080 queda separado del cutoff base. El envío no se representa como lectura o confirmación.
10. Una desconexión tras entrega parcial produce resultado incierto. Reabrir el puerto no garantiza que las respuestas posteriores sean nuevas.
11. La combinación solo afecta a mensajes declarados reemplazables y aún no entregados. Nunca altera una secuencia protegida.
12. Un error de checksum, tamaño o contexto no actualiza un valor confirmado. Un mensaje sin atribución permanece disponible para diagnóstico sin alterar una sesión arbitraria.
13. La cola no da por garantizado el intervalo físico cuando el backend solo informa aceptación de búfer. El diagnóstico indica la limitación.
14. Los mensajes que pueden alcanzar varios receptores se describen con su alcance conocido. Una operación de difusión futura mantiene resultados por destinatario solo si existe evidencia.
15. Cerrar una sesión o vista con resultados en curso no produce acceso a componentes destruidos. La entrega a LCL ocurre en el hilo adecuado.

Son casos de diseño, no pruebas ejecutadas. No se selecciona backend MIDI ni se modifican la aplicación, los descriptores de parámetros o el formato de presentación.

## 13. Decisiones y validaciones pendientes

Backend MIDI y plataformas, identificación persistente de puertos, topología física y fusiones, granularidad de exclusión, plazos y criterios de recuperación tras timeout, política de envíos continuos, prioridades, medición de intervalos, manejo de mensajes de tiempo real, persistencia de configuración y pruebas con los tres equipos. Las acciones para varios dispositivos y la interfaz para resolver ambigüedades se diseñarán con casos reales.
