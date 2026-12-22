# Ediciones concurrentes y resolución de conflictos · Propuesta TVF

[Primer prototipo TVF simulado](primer-prototipo-tvf-simulado.md) · [Suscripciones y sincronización](suscripciones-sincronizacion-sesiones.md) · [Resolución de vínculos en ejecución](resolucion-vinculos-ejecucion.md) · [Transacciones SysEx](transacciones-sysex-d110-jv2080.md) · [Puertos y colas](puertos-colas-identidad-midi.md) · [Páginas TVF](presentation-tvf.md)

Esta propuesta aborda varias vistas de una misma sesión. También contempla observaciones externas y archivos que puedan modificar el estado mostrado. Sus estados y mecanismos son de diseño; no existen todavía como código ni se han probado en la aplicación o en los instrumentos.

## 1. Objetivo y alcance

Dos vistas pueden mostrar y editar un parámetro de la misma sesión sin perder silenciosamente la entrada de una de ellas. También pueden editar instancias distintas sin bloquearse innecesariamente.

Una edición de interfaz, una modificación local de sesión o documento, un mensaje MIDI enviado y una escritura persistente son acciones distintas. La resolución de conflictos decide cómo tratar propuestas y estado conocido. Las capacidades y precondiciones de acceso siguen correspondiendo al descriptor, la sesión y el perfil de transporte.

El prototipo podrá comenzar con un conjunto reducido de reglas y un simulador. Los casos que exijan transacciones complejas de hardware, fusión automática de bloques o restauración se mantienen como trabajo posterior.

## 2. Identificar dónde existe concurrencia

Una edición se refiere a una **instancia**, no solo a un nombre de parámetro. La clave incluye fuente de estado, sesión o documento, revisión aplicable, área, parámetro y selectores de su propietario.

| Situación | Relación |
|---|---|
| Dos vistas, misma sesión, área, parte, parcial y parámetro | Misma instancia. Puede existir conflicto |
| Mismo D-110, parcial 1 frente a parcial 2 | Instancias distintas |
| Mismo JV-2080, cutoff por tono frente a CC 74 por canal | Estados distintos con una relación musical |
| Mismo JD-08, tono de archivo frente a CC 3 observado | Fuentes y estados diferentes, relación pendiente |
| Dos equipos idénticos en sesiones distintas | Instancias distintas, aunque una ruta compartida pueda crear ambigüedad física |
| Dos aperturas o revisiones de backup | Documentos distintos o revisiones distintas según la gestión de archivos |

La igualdad del concepto musical no convierte dos propiedades en la misma instancia. Por el contrario, parámetros diferentes pueden estar sujetos a una restricción o a un conjunto de actualización compartido. En ese caso hay que considerar también esa dependencia.

## 3. Elementos que conserva una edición

Una edición propuesta registra identidad de vista y elemento, instancia y contexto congelado, intención, valor base cuando se conoce, revisión de la instancia o conjunto pertinente, valor propuesto y estado de la edición. También conserva la evidencia de origen si procede de un archivo o lectura.

| Dato | Finalidad |
|---|---|
| Fuente e instancia | Saber qué propiedad y ámbito se pretende cambiar |
| Revisión de base | Detectar cambios locales relevantes desde que comenzó la edición |
| Valor base | Facilitar la comparación, si está disponible |
| Propuesta | Conservar la entrada del usuario sin presentarla como confirmada |
| Restricciones y dependencias | Identificar valores que deben validarse conjuntamente |
| Intención | Distinguir edición local, envío temporal, ajuste de interpretación, exportación y persistencia |
| Operación asociada | Seguir cola, entrega, respuesta y resultado por separado |

Una edición puede comenzar con valor base desconocido si la operación y la interfaz lo permiten. En ese caso no se inventa un valor anterior. Las operaciones que requieran preservar bits, comprobar una dependencia o conocer una base necesitan la información correspondiente. Un intento de editar un parámetro cuya conversión o dominio necesarios están pendientes permanece local o deshabilitado según la intención y la capacidad existente.

La revisión local demuestra orden dentro de una fuente de estado. No demuestra que el instrumento no haya cambiado por su panel, otro ordenador o una ruta MIDI ajena a la aplicación. La identidad de operación local no viaja en las respuestas SysEx.

## 4. Estados que pueden coexistir

Los estados son dimensiones, no una lista excluyente.

| Dimensión | Ejemplos |
|---|---|
| Dato de sesión | Desconocido, valor confirmado, observado, inválido o conflicto |
| Entrada de vista | Sin edición, edición en curso, propuesta válida o entrada inválida |
| Integración local | Sin aplicar, aceptada localmente, desactualizada o en conflicto |
| Operación | En cola, enviada, pendiente de respuesta, confirmada, rechazada, error o incierta |
| Persistencia | No solicitada, operación pendiente o resultado comprobado en el ámbito aplicable |

Por ejemplo, una vista puede mostrar «valor confirmado 50», «propuesta 60» y «envío pendiente». El valor 60 no sustituye al confirmado por el solo hecho de haber sido solicitado o aceptado en una cola.

## 5. Ciclo de edición propuesto

1. **Iniciar.** La vista identifica la instancia y obtiene su estado y revisión coherentes. Registra la base y el contexto. Una acción visual no toma la identidad del instrumento que tenga el foco en otro momento.
2. **Proponer.** El usuario modifica el control. La interfaz mantiene una entrada local atribuida a esa vista. Validar sintaxis, tipo, rango, opciones y restricciones que se conozcan.
3. **Comparar.** Al aplicar la propuesta al estado local, comparar la revisión de la instancia y de sus dependencias relevantes con la base. Un cambio ajeno en otro parámetro independiente no invalida automáticamente la propuesta.
4. **Integrar.** Si la base sigue siendo válida y no hay conflicto, registrar el cambio o solicitud en el estado de sesión. Esta actualización local debe ser indivisible respecto a otras ediciones que compitan por el mismo ámbito. Se publica a las vistas suscritas.
5. **Resolver la intención de acceso.** Si la acción incluye un envío, resolver binding, capacidades, ruta, conversión y destino. Las precondiciones se comprueban de nuevo antes de entregar mensajes en cola. Si falla una condición, se informa y se conserva la propuesta según corresponda.
6. **Observar el resultado.** Registrar entrega al backend, respuestas o relecturas atribuibles y errores. La aceptación del backend no confirma el estado del equipo.
7. **Cerrar o revisar.** Si hay discrepancia, error o resultado incierto, conservar propuesta, valores y evidencia para que la interfaz pueda explicarlos. Una persistencia o exportación es otra operación.

La interfaz puede usar «aplicar» para una intención local, una intención de envío o una combinación, siempre que identifique qué hace cada acción. La política exacta de envío durante arrastre se decidirá después. Esta secuencia no exige una lectura previa universal: solo son necesarias las precondiciones propias de la operación concreta.

## 6. Comparación de revisiones y ámbito de conflicto

La sesión debe garantizar que la comparación de base y la integración del cambio local sean una operación lógica indivisible. Si dos propuestas parten de la misma revisión de una instancia, no pueden aceptarse ambas como si cada una hubiera sido la única en cambiarla.

La revisión de una sesión sirve para ordenar eventos de esa fuente. Para detectar conflictos sin bloquear cambios independientes se necesita además poder determinar si cambió la instancia o alguna dependencia relevante. Esto puede expresarse mediante una revisión por instancia o conjunto, un registro de cambios con comparaciones equivalentes u otro mecanismo que cumpla el contrato. La elección técnica queda abierta.

Una diferencia entre revisiones globales no prueba por sí sola conflicto en cutoff. Si solo cambió una nota de otra parte sin relación, la edición de cutoff puede seguir siendo válida. Si cambió una dependencia cuyo valor afecta al significado o a la escritura, debe reevaluarse.

La comparación local se parece a una comprobación optimista de versión. **No es una operación atómica sobre el sintetizador**. Una relectura puede reducir la incertidumbre antes de una escritura y existe una ventana entre la lectura y la aplicación del cambio. Solo se afirma la garantía que proporcionen el protocolo y la evidencia real.

## 7. Cuándo aparece un conflicto

| Situación | Tratamiento propuesto |
|---|---|
| Otra vista aplica una propuesta distinta sobre la misma instancia desde la base anterior | Mantener ambas propuestas y mostrar el cambio de base |
| El equipo produce una observación atribuible mientras existe una edición local | Conservar observación y entrada. Evaluar si afectan a la misma instancia |
| La respuesta anterior llega tras cambio de selección | Asociar a su instancia si se puede demostrar, sin modificar la nueva |
| Dos parámetros diferentes son independientes | Permitir que cada edición avance con sus propias condiciones |
| Dos campos forman una unidad de actualización | Validar y resolver el conjunto, sin tratar cada parte como independiente |
| Una conversión o relación es solo hipótesis | No propagar cambios como si la equivalencia estuviera probada |
| Una respuesta MIDI podría pertenecer a dos operaciones | Resultado ambiguo o incierto, no un conflicto resuelto por el foco |
| Una vía o capacidad cambia antes de enviar | Reevaluar la operación y mostrar diagnóstico, conservando su destino original |
| Una operación de varios mensajes se interrumpe | Registrar alcance conocido y resultado incierto, sin afirmar atomicidad física |

Una respuesta que difiere del valor solicitado no siempre identifica la causa. Puede deberse, entre otras posibilidades, a una modificación externa, una conversión incompleta o una atribución incorrecta. El diagnóstico conserva hechos y evita adjudicar una causa sin evidencia.

## 8. Resolución propuesta

| Opción | Efecto | Condiciones |
|---|---|---|
| Conservar la propuesta | Mantener el borrador mientras se revisa el estado | No envía datos ni declara que la base siga vigente |
| Descartar la propuesta | Abandonar la entrada local de esa vista | No revierte mensajes ya enviados |
| Adoptar estado conocido | Actualizar la vista con el valor de sesión elegido | Mantener procedencia y distinguir observado de confirmado |
| Revisar y volver a proponer | Comparar base anterior, propuesta y estado actual; crear una propuesta con nueva base | Validar dominio, restricciones y contexto otra vez |
| Releer | Solicitar una nueva lectura si el perfil lo permite | La respuesta puede seguir siendo ambigua y no bloquea cambios externos futuros |
| Elegir vía o contexto | Resolver una ambigüedad de binding o destino | Solo entre opciones válidas para la intención |
| Conservar resultado incierto | Mostrar que no hay evidencia suficiente | No afirmar éxito ni fracaso físico |
| Combinar cambios independientes | Integrar propuestas que afectan a instancias sin dependencia | Comprobar restricciones y validación de cada operación |

Una resolución local no envía automáticamente una escritura adicional salvo que la acción elegida incluya explícitamente esa intención. Releer y proponer de nuevo no constituye un compare-and-swap en el dispositivo.

Cuando dos propuestas son iguales, el sistema puede mostrar esa coincidencia. No debe deducir automáticamente que dos acciones de envío explícitas son una sola. La sustitución de mensajes aún no enviados solo es posible bajo la política documentada de colas y operaciones reemplazables. No se combinan operaciones persistentes ni secuencias cuya semántica no lo permita.

## 9. D-110 · Dos vistas del cutoff

La sesión tiene un cutoff temporal confirmado de 50 para parte 2 y parcial 2. Las dos vistas abren esa misma instancia con la misma base local.

| Momento | Vista A | Vista B | Estado compartido |
|---|---|---|---|
| Inicio | Base 50 | Base 50 | Confirmado 50 |
| Edición | Propone 60 | Propone 70 | Sigue confirmado 50 |
| A integra su propuesta | Solicitud 60 | Conserva propuesta 70 | 60 solicitado, 50 confirmado |
| B intenta integrar sobre la base anterior | — | Detecta cambio relevante | B conserva 70 y ve la diferencia |
| Relectura atribuible | — | — | Si devuelve 60, se registra 60 leído en el temporal |

En el cuarto paso B puede descartar su propuesta o revisarla frente al nuevo estado y volver a proponer. Si A solo ha solicitado o enviado 60, la interfaz no debe describir 60 como confirmado hasta obtener evidencia suficiente.

Si B editara el cutoff del parcial 1 y A el del parcial 2, son instancias distintas. Podrían avanzar independientemente, sin perjuicio de las restricciones de ruta y colas. En Partial Reserve, por el contrario, el descriptor recoge una restricción de conjunto. No se fusionan propuestas parciales sin validar el grupo y la suma.

## 10. JV-2080 · Tono, canal y modo

Una vista muestra el cutoff base del tono con valor confirmado 50. Otra solicita +6 en Sound Controller 5 por un canal receptor. Son estados diferentes. La solicitud de CC 74 no entra en conflicto de versión como si reemplazara el cutoff base, y el dato 70 no confirma ni modifica la copia confirmada de 50.

Dos vistas que editan el cutoff del mismo tono y área sí compiten por la misma instancia. En Performance, las partes distintas tienen sus propios ámbitos temporales cuando así lo determina el descriptor. Performance parte 10 requiere Rhythm Setup y tecla.

Un cambio de modo o de área puede invalidar las precondiciones de una propuesta. Se conserva el borrador con su contexto original y se informa. La nueva selección no se utiliza como destino sustituto. Si ya se enviaron bytes, la operación conserva también su resultado conocido o incierto.

## 11. JD-08 · Backup y CC observado

Una vista muestra el cutoff de un tono en un backup SVD. Otra observa CC 3 en una parte. Con el descriptor actual no hay correspondencia validada entre ese CC y el valor nativo del tono. La observación no sobrescribe el archivo ni crea una resolución automática de conflicto entre ambos.

Si dos vistas inspeccionan el mismo documento y la misma instancia, comparten el estado de ese documento. La edición de campos SVD sigue deshabilitada según las capacidades actuales. Si en el futuro se valida una operación de edición local, deberá comprobar la revisión del documento y todas las representaciones dependientes.

Cuando los dos componentes del cutoff SVD discrepan, se conserva el conflicto y los bytes originales. Abrir otra vista no repara el archivo. CH.A y CH.B coincidentes mantienen la ambigüedad del CC observado.

## 12. Colas, mensajes y resultados inciertos

La resolución local precede a la planificación de transporte. La cola conserva sesión, destino y contexto de cada operación. La combinación de cambios aún no entregados se limita a mensajes declarados reemplazables y equivalentes en ámbito e intención, conforme al diseño de puertos y colas.

Un mensaje aceptado por el backend no se considera retirable. Si se desconecta la ruta o vence el plazo después de entregar bytes, el resultado puede ser incierto. La interfaz ofrece el estado conocido y no presenta «descartar borrador» como una reversión del instrumento.

Las respuestas tardías pueden ser indistinguibles de las de una solicitud nueva. Las revisiones y operaciones locales ayudan a proteger el estado de la aplicación, pero no identifican por sí solas el origen de bytes externos. La atribución conserva las limitaciones del perfil y de la topología.

## 13. Contenido de la interfaz de resolución

La presentación debe permitir identificar:

- El instrumento o documento y el área.
- La parte, tono, parcial, tecla o canal pertinentes.
- El valor base y su procedencia, si se conocen.
- La propuesta local, el estado conocido más reciente y su procedencia.
- Operaciones pendientes, confirmadas o de resultado incierto.
- La restricción o dependencia que provoca el conflicto.
- Las opciones disponibles y el efecto real de cada una.

El mensaje no depende solo de color. Una observación atribuible se distingue de una confirmación, y un cambio en el panel o en otra aplicación solo se muestra como tal cuando exista evidencia para identificar su origen.

## 14. Criterios de aceptación propuestos

| ID | Escenario | Resultado esperado |
|---|---|---|
| E01 | Dos vistas editan la misma instancia desde la misma base | La segunda integración detecta el cambio relevante y conserva su propuesta |
| E02 | Una vista cambia otro parcial independiente | No invalida automáticamente la edición original |
| E03 | Cambia una dependencia del conjunto | Se revalidan el conjunto y la propuesta |
| E04 | Se produce una actualización entre comparación e integración | No se aceptan dos propuestas competidoras como si fueran la única |
| E05 | El cambio local llega a otra vista | Actualiza su presentación sin generar otro envío |
| E06 | Una vista conserva texto incompleto durante una observación entrante | Se conserva la entrada y se indica el cambio concurrente |
| E07 | Valor base desconocido y operación que no exige lectura previa | La interfaz puede mantener la propuesta local sin inventar base |
| E08 | Operación que necesita preservar bits sin lectura fiable | No se construye un envío destructivo a partir de una base inventada |
| E09 | Propuesta D-110 60 sobre confirmado 50 | Hasta relectura o evidencia aplicable, 60 permanece solicitado y 50 confirmado |
| E10 | Dos propuestas idénticas | Se distingue coincidencia de valor de dos posibles intenciones de envío |
| E11 | JV-2080 base 50 y J2 +6 | Estados independientes, sin confirmar el CC por el envío |
| E12 | Cambio de modo antes de entregar bytes en cola | Reevaluar precondiciones sin redirigir a la nueva selección |
| E13 | Desconexión tras entrega parcial | Resultado incierto. Descartar la edición no revierte el dispositivo |
| E14 | Respuesta tardía indistinguible | No confirma automáticamente una operación posterior |
| E15 | JD-08 CC 3 y backup abierto | No se sincronizan automáticamente |
| E16 | JD-08, representaciones SVD discrepantes | Conservar conflicto y bytes, sin reparación implícita |
| E17 | Dos vistas cierran o cambian de selección durante una operación | La operación conserva contexto; no se actualizan componentes destruidos |
| E18 | Dos sesiones con rutas físicas indistinguibles | Se muestra ambigüedad física aunque sus revisiones locales sean independientes |
| E19 | Fallo al resolver una propuesta | Conservar base, propuesta, evidencia y diagnóstico disponibles |
| E20 | Cambio en instrumento entre relectura y escritura | No afirmar protección atómica contra ese cambio |

Los casos son especificaciones para el simulador y las pruebas futuras. Todavía no se han ejecutado.

## 15. Alcance sugerido para el primer prototipo

| Etapa | Alcance propuesto |
|---|---|
| Prototipo inicial | Una sesión simulada, dos vistas TVF, identidad de instancia, estado conocido y solicitado, revisión local, detección de cambio concurrente y resolución manual básica |
| Después | Integrar lectura y envío SysEx mediante el simulador y trazas, con resultados y respuestas tardías |
| Validación de equipo | Probar primero lectura acotada del D-110 o JV-2080 y añadir escritura temporal solo cuando se verifiquen sus condiciones |
| Más adelante | Edición y exportación SVD validadas, operaciones de varios campos, combinaciones seguras y políticas más avanzadas |

El orden es una propuesta para acotar la primera implementación. No requiere resolver ahora cada incógnita del proyecto. El simulador, los componentes visuales y el transporte son trabajo por implementar. Las pruebas físicas y la disponibilidad real de datos del JD-08 no están demostradas.

## 16. Decisiones abiertas

Mecanismo de revisión por instancia o conjunto, interfaz de comparación y resolución, persistencia de borradores, tratamiento de ediciones concurrentes en una misma vista, políticas por operación para relectura y mensajes reemplazables, comportamiento durante arrastre, integración de archivos, colas, versiones y evidencia física. El documento no cambia capacidades ni añade restricciones al descriptor por el mero hecho de existir.
