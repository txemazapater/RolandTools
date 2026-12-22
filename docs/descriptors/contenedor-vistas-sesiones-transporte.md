# Contenedor, vistas, sesiones y transporte · Borrador

[Suscripciones y sincronización](suscripciones-sincronizacion-sesiones.md) · [Puertos, colas e identidad MIDI](puertos-colas-identidad-midi.md) · [Presentación LCL y estados](lcl-presentacion-estados-bindings.md) · [Condiciones y compatibilidad](condiciones-compatibilidad.md) · [Presentaciones TVF](presentation-tvf.md)

Esta propuesta desarrolla el contenedor de representaciones de instrumento. El formulario principal actual de apps está vacío. El documento no define clases Pascal ni modifica la aplicación. La elección entre TForm, TFrame u otra composición de LCL queda abierta hasta probar alojamiento, foco, ciclo de vida y edición en el diseñador.

## 1. Relaciones

```mermaid
flowchart TD
    C["Contenedor principal"] --> V["Vistas de instrumento"]
    C --> M["Gestor de sesiones"]
    V --> S["Sesión del instrumento"]
    M --> S
    S --> R["Resolución y operaciones"]
    R --> T["Transporte MIDI o archivo"]
    T --> S
```

El diagrama describe responsabilidades lógicas. La implementación puede distribuirlas en unidades o componentes sin exigir una clase por caja.

| Pieza | Responsabilidad | Identidad y límites |
|---|---|---|
| Contenedor | Albergar vistas, presentar instrumento activo, abrir y cerrar sesiones, dirigir órdenes generales | No decide direcciones MIDI ni convierte valores |
| Vista | Presentar parámetros, selectores y estado. Recibir acciones del usuario | Asociada explícitamente a una sesión, sin acceder directamente a puertos |
| Gestor de sesiones | Crear, localizar y coordinar sesiones y sus rutas | Controla ciclo de vida y colisiones, sin convertir un descriptor en datos del equipo |
| Sesión | Vincular instrumento o documento, configuración local, selecciones, estado y operaciones | Puede existir sin vista y estar compartida por varias vistas |
| Resolución y operaciones | Determinar bindings, condiciones, capacidades, destinos y resultados por intención | Usa descriptores y contexto, no la identidad visual o el foco actual |
| Transporte | Acceder a puertos, encaminar mensajes y gestionar recursos compartidos | Trata los mensajes y sus rutas. Una entrega no demuestra efecto en el equipo |
| Archivo | Abrir, inspeccionar y exportar documentos | Trabaja fuera de línea. La restauración al instrumento es otra operación |

La presentación define la organización de una vista. El descriptor define entidades, parámetros, perfiles y capacidades. Las sesiones y sus configuraciones locales suministran las instancias y rutas reales. Un documento SVD y un dispositivo conectado pueden relacionarse mediante una acción explícita, pero conservan identidades y estados separados.

## 2. Identidad de sesión y vistas

Una sesión identifica una instancia de trabajo, no solo el modelo. Sus datos incluyen id de sesión, referencia y revisión del descriptor, origen de trabajo, dispositivos o documentos asociados cuando proceda, rutas configuradas, contexto, selecciones, valores y operaciones.

Dos D-110 conectados son dos sesiones aunque compartan descriptor. Una sesión puede tener varias vistas, por ejemplo un editor de parcial y una comparación de parciales. Cada vista tiene identidad y estado visual propios, y se suscribe al estado compartido de la sesión cuando presenta la misma instancia. Si dos vistas permiten seleccionar partes distintas, sus selecciones pertenecen a cada vista o contexto de edición, mientras los valores pertenecen a la instancia seleccionada de la sesión.

El diseñador deberá decidir por caso si una selección es compartida o local. El foco, la página abierta, el zoom y el desplazamiento son estado de vista. Ninguna selección cambia el destino de una operación ya iniciada. Las vistas de una sesión solo se sincronizan en los elementos que representen la misma instancia y ámbito.

El origen de un valor incluye sesión o documento, área, contexto, selecciones pertinentes, procedencia e instante. El estado mantiene separados último valor confirmado, observaciones y solicitud. Un valor desconocido no se sustituye por cero ni por el valor inicial de un control.

## 3. Foco y destino

El contenedor mantiene una noción de vista activa, visible para el usuario. Una orden general dirigida al instrumento activo resuelve la sesión de esa vista en el momento de la invocación. En ese instante la operación captura su sesión, contexto, destino y versión de selección.

Una acción sobre un control de una vista se dirige a la sesión asociada a esa vista. El transporte recibe un destino ya resuelto y no consulta el foco. La recepción sigue funcionando para sesiones abiertas aunque su vista no esté activa. Cambiar el foco no cancela ni redirige una operación en curso.

Si una orden del contenedor necesita una vista activa y no hay una, no se inventa destino. Si hay varias vistas de la misma sesión, la orden usa el contexto de la vista activa cuando lo requiera. Los diálogos, menús y ventanas auxiliares no deberían hacer perder el instrumento activo accidentalmente. La definición de activación y la devolución del foco se comprobarán con el widgetset elegido.

## 4. De la acción al resultado

1. El usuario actúa sobre una vista o lanza una orden contextual desde el contenedor. La vista o el contenedor identifican la sesión y la intención.
2. La sesión congela el contexto pertinente para esa operación, con revisión de descriptor, área, modo, selecciones y versión de contexto. Comprueba que las rutas necesarias estén disponibles.
3. La resolución filtra bindings por parámetro, intención, efecto, área, selectores, condiciones, capacidades y conversión. Si no existe un candidato válido o hay ambigüedad relevante, informa y no envía.
4. Se validan dominio, restricciones, datos reservados y precondiciones. La operación queda registrada con un id local, estado inicial y destinatario resuelto.
5. El transporte envía los mensajes requeridos por el perfil o el servicio de archivo realiza la operación correspondiente. Envío, ejecución, persistencia y confirmación son hechos separados.
6. Las observaciones o respuestas se atribuyen usando la información realmente presente. Si es posible validarlas y asociarlas a una operación, se actualiza el estado de la instancia correspondiente. El resultado pasa a las vistas suscritas desde el hilo principal.
7. Si la selección cambió, el resultado no modifica la nueva instancia. Una respuesta atribuible al contexto anterior se conserva allí. Si la atribución es imposible, se marca como ambigua o queda en el registro bruto. Una relectura posterior puede ser necesaria.

El id local de operación ayuda a organizar el estado interno. No se inserta en mensajes MIDI salvo que un protocolo lo contemple y nunca constituye por sí mismo una correlación de respuestas del equipo.

## 5. Rutas y puertos MIDI compartidos

Una ruta de sesión declara la configuración local pertinente, como puerto de salida, puerto de entrada, interfaz y canal o identificador SysEx en sus ámbitos respectivos. Los puertos de entrada y salida se configuran por separado. Su disponibilidad y conectividad física no se dan por supuestas por compartir nombre.

El gestor de transporte puede compartir el recurso físico entre sesiones cuando el sistema y el backend lo permitan. El uso compartido del recurso no implica que los mensajes tengan destino inequívoco. Se necesitan reglas de atribución que consideren puerto de entrada, tipo de mensaje, canal o ID del protocolo, contexto y operaciones pendientes.

- Un CC identifica canal y controlador, pero no identifica por sí mismo un dispositivo ni una capa del JD-08. Dos destinatarios conectados al mismo flujo y canal pueden recibirlo.
- SysEx puede incluir fabricante, modelo y número de dispositivo, según perfil. Dos unidades con identidad y ruta indistinguibles no se pueden diferenciar de forma fiable solo por ese mensaje.
- Cuando falta información, se registra el mensaje bruto y se muestra la ambigüedad. No se atribuye al instrumento activo por tener foco.
- Una petición y una respuesta solo se correlacionan con los campos y garantías reales del protocolo. Si dos operaciones indistinguibles pueden solaparse en una ruta, se serializan cuando sea viable o quedan como no atribuibles. Tras timeout, cancelación o cambio de contexto, una respuesta tardía puede ser indistinguible de una nueva. El sistema no la confirma sin evidencia suficiente.
- La escritura y lectura SysEx pueden necesitar una cola por recurso y reglas de exclusión por ruta o dispositivo. El ámbito exacto se determina con el perfil, las garantías del backend y las pruebas. No se promete independencia entre operaciones que el protocolo no permite distinguir.
- Las restricciones de tamaño, checksum y temporización pertenecen al perfil de cada instrumento. Compartir puerto exige respetar también las condiciones de las operaciones que usan esa ruta. Las decisiones sobre fragmentación, prioridad, envío continuo y reintentos se definirán y probarán con cada perfil.

La identidad de un dispositivo en la aplicación no demuestra que la configuración MIDI permita distinguirlo físicamente. Una operación con destino ambiguo debe comunicarlo y no presentarse como confirmada para una unidad concreta. Si una acción pudiera alcanzar más de un equipo por la topología configurada, debe advertirse y requerir un destino o configuración inequívocos antes de atribuirle un efecto individual.

## 6. Tres ejemplos

### D-110

Una vista TVF está asociada a la sesión del D-110 A. En Tone Temporary por unidad, parte 2 y parcial 2, el cutoff se resuelve por D1. Una lectura solicita la dirección 04 02 55 hex bajo las condiciones del perfil. Si el usuario cambia a otra vista mientras llega un DT1, la atribución se decide por ruta, identidad, dirección, contexto de operación y validación del mensaje, no por foco.

Si se conectan dos D-110 por la misma ruta y usan el mismo identificador relevante, el sistema debe tratarlos como indistinguibles hasta disponer de una ruta o configuración que los diferencie.

### JV-2080

La vista Patch y otra vista de Performance pueden apuntar a la misma sesión, con contextos de edición separados. El cutoff base usa el binding temporal que corresponda a cada contexto. El CC 74 representa un ajuste de interpretación por canal. Su solicitud no reemplaza el cutoff base ni aporta confirmación por el solo hecho de enviarlo.

Performance parte 10 requiere Rhythm Setup y selección de tecla. La vista Patch no reutiliza la dirección de un tono melódico en ese contexto.

### JD-08

La sesión de trabajo puede mantener una conexión MIDI de parte y uno o más documentos de backup con sus identidades propias. La vista de archivo selecciona un documento, patch y tono. El monitor MIDI selecciona o presenta parte, canal y datos brutos. Una copia SVD indica el estado de ese archivo, no el estado actual conectado.

El CC 3 documentado puede observarse o enviarse como dato bruto en una herramienta de diagnóstico que indique su alcance. Su escala y relación con un tono SVD permanecen pendientes. Si CH.A y CH.B comparten canal, la observación puede ser ambigua. El descriptor actual no habilita una edición calibrada de ese parámetro ni una consulta SysEx de patch.

## 7. Varias vistas y cambios simultáneos

Dos vistas de la misma instancia reflejan los cambios de estado compartido, pero no deben generar dos solicitudes por una sola acción. Una actualización visual originada por el modelo o por la recepción no se interpreta como una nueva acción de usuario.

Si dos acciones editan el mismo parámetro antes de confirmar la primera, deben conservarse sus identidades y orden. La política concreta de cola, sustitución o combinación requiere diseño y pruebas por transporte. No se declara confirmado un valor solo porque fue el último solicitado. Las acciones de grabación persistente y exportación no se agrupan ni reintentan automáticamente sin una política específica.

Cambiar de patch, parte, archivo o conexión incrementa la versión del contexto afectado. Una operación conserva el contexto con que se creó. La sesión invalida las atribuciones que ya no pueden demostrarse para el nuevo contexto y mantiene, cuando proceda, el historial y los datos de documentos abiertos.

## 8. Ciclo de vida y errores

| Evento | Comportamiento propuesto |
|---|---|
| Abrir vista | Asociarla a una sesión existente o crear una mediante el gestor. Comprobar compatibilidad de presentación y descriptor |
| Cerrar vista | Liberar controles y suscripciones de esa vista. No cerrar una sesión usada por otras vistas |
| Cerrar última vista | La política de mantener o cerrar la sesión queda por decidir. Informar de operaciones en curso o cambios locales antes de perderlos |
| Cerrar sesión | Impedir nuevas acciones, resolver o invalidar operaciones en curso, liberar suscripciones y rutas cuando ya no se compartan |
| Desconectar puerto | Marcar la ruta no disponible y las operaciones afectadas como fallidas o de resultado incierto según la fase. No afirmar que el equipo no recibió el mensaje |
| Reabrir puerto | Restaurar la disponibilidad de la ruta. El estado activo del instrumento se considera desconocido hasta nueva evidencia |
| Timeout o respuesta inválida | Conservar el último valor confirmado y la solicitud, registrar el motivo y no presentar la operación como confirmada |
| Cerrar archivo con cambios | Respetar la decisión del usuario sobre guardar o descartar. La exportación y la restauración al equipo son operaciones distintas |
| Llegada tardía | Entregar solo a la sesión y versión atribuibles. Evitar tocar una vista destruida o una selección nueva |

La recepción o procesamiento puede ocurrir fuera del hilo principal. La aplicación entrega los cambios visuales en el hilo de LCL, comprueba la vigencia de la suscripción y no mantiene referencias activas a vistas destruidas. El mecanismo específico de colas, cancelación y liberación se decidirá con el backend.

La cancelación local evita nuevas acciones locales cuando sea posible. No garantiza retirar bytes ya enviados ni revertir cambios en el dispositivo. Para operaciones de resultado incierto se comunica ese estado y se comprueba por la vía documentada si existe.

## 9. Acciones del contenedor y operaciones sobre varios dispositivos

Una acción contextual del contenedor requiere una sesión activa definida. Los selectores globales, diagnósticos y configuración de conexiones pueden residir en el contenedor sin pertenecer a un instrumento concreto.

Las acciones dirigidas a varios dispositivos se reservan para diseño posterior. Deberán declarar intención, lista de destinatarios, compatibilidad por sesión, alcance real de la ruta, ejecución y resultado por destinatario. Cuando una ruta o mensaje pueda afectar a más de un dispositivo, el resultado no se atribuirá a cada uno sin evidencia. Tampoco se presupone que una misma operación musical exista en todos los modelos. Este borrador no define un botón de envío general ni un protocolo común adicional.

## 10. Casos de aceptación propuestos

| Caso | Situación | Resultado esperado |
|---|---|---|
| A01 | Vista D-110 y vista JV-2080 abiertas. Editar en D-110 | La intención se dirige a la sesión D-110 asociada a esa vista |
| A02 | El contenedor solicita leer la vista activa | La sesión y el contexto se fijan al invocar la orden |
| A03 | Cambiar foco a JV-2080 durante una lectura D-110 | Una respuesta atribuible continúa en la sesión e instancia D-110 |
| A04 | Cambiar de parcial antes de una respuesta D-110 | No se actualiza el parcial nuevo con el valor anterior |
| A05 | Timeout y nueva solicitud indistinguible en la misma ruta | La respuesta tardía no confirma automáticamente la nueva solicitud |
| A06 | Dos vistas muestran el mismo parámetro de la misma instancia | Un cambio actualiza ambas sin duplicar envíos |
| A07 | Dos vistas de la misma sesión seleccionan tonos distintos | Cada acción utiliza la instancia de su vista |
| A08 | Cerrar una vista mientras otra usa la sesión | La sesión y la otra vista continúan |
| A09 | Cerrar sesión con una entrega en cola | No se actualizan componentes destruidos. Se conservan los resultados que puedan atribuirse |
| A10 | Dos unidades con mismo modelo, ruta e identificador | Se declara ambigüedad. No se presenta confirmación individual |
| A11 | Dos sesiones escuchan CC del mismo puerto y canal | Se conserva el dato bruto y el conjunto de posibles destinos. El foco no selecciona uno |
| A12 | JV-2080 CC 74 dato 70 con base 50 | Se registra la solicitud +6 separada del valor base 50. Sin confirmación inventada |
| A13 | JD-08 backup cargado y CC 3 observado | Se muestran procedencias distintas. El backup no se actualiza por inferencia |
| A14 | Puerto desconectado después de transmitir | Estado de resultado incierto si no hay confirmación. Sin reintento implícito |
| A15 | Acción general sin vista activa | No se asigna un destino arbitrario |
| A16 | Guardar archivo y restaurar al equipo | Operaciones separadas con sus propios resultados |

Los casos son especificaciones para una implementación futura. No se han ejecutado contra una aplicación ni contra hardware.

## 11. Decisiones abiertas

Tipo de alojamiento visual, política de sesión tras cerrar la última vista, granularidad de colas y exclusiones, backend MIDI y plataformas, representación de destinos ambiguos, control de cambios concurrentes, política de envío continuo y acciones multidispositivo. También quedan pendientes las verificaciones físicas de los perfiles y las correspondencias del JD-08.
