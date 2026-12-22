# Resolución de vínculos visuales en ejecución · Propuesta TVF

[Ediciones concurrentes y conflictos](ediciones-concurrentes-conflictos.md) · [Suscripciones y sincronización](suscripciones-sincronizacion-sesiones.md) · [Componentes vinculables](componentes-vinculables-lazarus.md) · [LCL, estado y bindings](lcl-presentacion-estados-bindings.md) · [Condiciones y compatibilidad](condiciones-compatibilidad.md) · [Contenedor y sesiones](contenedor-vistas-sesiones-transporte.md) · [Páginas TVF](presentation-tvf.md)

Esta propuesta describe el comportamiento de una futura aplicación LCL. Los nombres de piezas, estados y mensajes de la siguiente explicación son conceptos de diseño, no clases ni métodos existentes. Las presentaciones JSON 0.1 publicadas no implementan todavía el contrato de condiciones 0.2. No se modifican la aplicación, los descriptores ni las presentaciones.

## 1. Dos relaciones diferentes

| Relación | Identifica | Responsable |
|---|---|---|
| Vínculo visual | Elemento de superficie, parámetro y contexto que muestra | Vista y adaptador visual |
| Binding de acceso | Mecanismo concreto para una operación sobre ese parámetro | Resolución de la sesión |

Un control no necesita una dirección MIDI para estar visualmente vinculado. Puede mostrar información sobre un parámetro aunque no haya una vía de escritura válida. La lectura, la observación, la edición local, el envío y la persistencia son intenciones diferentes. Una vía apta para una de ellas no se declara apta para las demás.

El descriptor es fuente de identidades, dominio, áreas, perfiles, capacidades y evidencia. La presentación o LFM es fuente de composición visual y referencias del elemento. La sesión mantiene configuración y estado. El transporte ejecuta operaciones resueltas. Ninguna capa visual inventa una capacidad o valor para completar un control.

## 2. Participantes

| Participante | Responsabilidad |
|---|---|
| Contenedor | Abre la vista con una sesión explícita y dirige sus órdenes contextuales a la vista activa |
| Vista | Mantiene sus selectores y el contexto de edición que le corresponde |
| Elemento vinculable | Expone identidad visual, referencia, preferencia visual y acciones del usuario |
| Adaptador visual | Conecta un elemento con una instancia de parámetro y traduce eventos sin usar puertos |
| Catálogo y validación | Localiza descriptor, presentación o superficie, reglas y revisiones compatibles |
| Sesión | Resuelve instancias, mantiene estado y registra operaciones |
| Resolutor de bindings | Evalúa candidatos para una intención y devuelve resultado con motivos |
| Transporte o archivo | Lleva a cabo operaciones válidas según el perfil y comunica evidencias |

Una o varias vistas pueden usar la misma sesión. Cada vista puede seleccionar una instancia diferente. Dos controles de una vista, o de distintas vistas, que representen la misma instancia comparten el estado de sesión. El contexto y el foco de una vista no redirigen operaciones de otra.

## 3. Identidades en ejecución

Para evitar asociaciones accidentales se diferencian estos identificadores:

| Identidad | Ejemplo | Vida |
|---|---|---|
| Definición | roland.d-110 + tone.partial.tvf.cutoff + revisión | Descriptor |
| Superficie y elemento | d110.tvf + tvf.cutoff.slider | Definición visual |
| Vista | Una apertura concreta de la superficie | Apertura de vista |
| Sesión o documento | D-110 A o backup JD-08 abierto | Sesión o documento |
| Instancia | Sesión, área, contexto y selecciones que requiere la entidad | Mientras ese ámbito sea identificable |
| Suscripción | Vista, elemento, instancia y generación de vista | Hasta desvinculación o cambio de selección |
| Operación | Id local y contexto congelado | Petición individual |

La identidad de instancia incorpora solo los selectores y ámbitos que pertenecen a la propiedad. El cutoff por tono del JV-2080 incluye el tono y, en Performance, la parte. Sound Controller 5 pertenece al canal receptor. Una selección visual de tono no crea una identidad de canal.

Una instancia de archivo debe conservar identidad del documento y su revisión. Dos documentos con el mismo nombre pueden ser distintos. Los ids locales de vista y operación no viajan en MIDI y no identifican por sí solos la procedencia de una respuesta.

## 4. Apertura y validación

1. El contenedor abre una superficie LFM o declarativa con una sesión explícita. La selección de la vista activa no determina la sesión de una vista ya abierta.
2. El catálogo carga la fuente de verdad de esa superficie y el descriptor del modelo. En LFM, la geometría y los vínculos persistidos pertenecen a esa superficie. Una presentación JSON independiente tiene su propia composición y no se sincroniza automáticamente con ella.
3. Se comprueban identidad de fabricante y modelo, contratos y revisiones, funcionalidades necesarias y reglas externas cuando existan. Las convenciones 0.1 actuales necesitan un adaptador o migración explícitos antes de tratarse como el contrato 0.2 propuesto.
4. Se validan ElementId, ParameterId, intención, propiedad visual y posible BindingPreference. Una referencia fundamental inválida impide vincular el elemento afectado. Una incompatibilidad de la superficie completa impide conectarla a la sesión.
5. Se obtienen del descriptor el tipo lógico, dominio, evidencia, propietario y selectores. Se comprueba que la representación visual pueda expresar los valores y estados relevantes.
6. La vista resuelve las selecciones disponibles, crea el vínculo con la instancia y muestra el estado inicial. Si faltan selectores o condiciones, conserva el elemento sin atribuir y explica qué falta.
7. Abrir la superficie, cambiar el foco o cargar datos de diseño no envía MIDI ni modifica el instrumento.

Una comprobación de compatibilidad visual no exige que exista una vía MIDI de escritura. Mostrar información, consultar una instantánea y enviar cambios se evalúan por separado. Un parámetro puede estar vinculado y ser de solo lectura o tener su valor desconocido.

## 5. Contrato del vínculo visual

| Entrada | Procedencia |
|---|---|
| SurfaceId y ElementId | Superficie |
| Modelo y revisión de contrato aceptados | Superficie y descriptor |
| ParameterId y propietario | Referencia visual resuelta en el descriptor |
| Fuente de selectores | Vista, sesión o documento, declarada de forma explícita |
| Intenciones del elemento | Superficie y capacidades del adaptador |
| BindingPreference, si existe | Superficie |
| Estado y procedencia | Sesión para la instancia resuelta |
| Reglas visuales adicionales | Superficie o archivo de reglas versionado |
| Capacidades y evidencia por operación | Descriptor y contexto de ejecución |

El vínculo visual informa por separado si la referencia es válida, si hay una instancia seleccionada, qué se puede mostrar y qué intenciones están disponibles. Si una regla de visibilidad es unknown, se sigue la política de condiciones propuesta. Una regla visual favorable no anula una capacidad desconocida o deshabilitada.

La preferencia de binding se valida para la intención solicitada, contexto, área y selectores. Si la preferencia explícita no es válida, se informa en lugar de sustituirla silenciosamente. Si se omite la preferencia, el resolutor considera los candidatos. Ante varias vías con efectos distintos se requiere una intención explícita. Ante candidatos equivalentes sin prioridad definida se pide o conserva una elección explícita según el diseño de la vista.

## 6. Resolución por intención

| Intención | Qué debe resolverse | Resultado cuando faltan pruebas |
|---|---|---|
| Mostrar metadatos | Identidad, tipo, dominio conocido y evidencia | Se muestra información disponible con sus dudas |
| Mostrar valor de sesión | Instancia, procedencia y estado | Sin valor conocido se indica «sin leer» |
| Solicitar lectura | Binding requestable, condiciones, ruta y alcance | La lectura dependiente queda bloqueada con motivo |
| Observar dato bruto | Fuente y ruta de entrada, condición de observación | Puede mostrarse sin atribuirlo a un parámetro musical |
| Editar localmente | Dominio y soporte de edición local explícita | Si no se conoce el dominio necesario, no se interpreta el dato |
| Enviar valor | Binding writable, conversión, condiciones, destino y restricciones | No se envía por esa vía mientras falte una condición o conversión |
| Guardar o restaurar | Operación, ámbito y capacidad específicos | No se deduce de la edición ni de un envío temporal |

La edición de una copia local puede ser útil aunque el dispositivo esté desconectado, si el producto ofrece esa intención y el dominio y operaciones de archivo están suficientemente definidos. Es un estado local con su propia procedencia. No demuestra una escritura al instrumento ni habilita la edición de un campo SVD que el descriptor actual mantiene deshabilitada.

La resolución devuelve un resultado legible: único candidato válido, falta una selección, condición desconocida, capacidad no admitida, conversión pendiente, preferencia incompatible, varias vías, ruta ambigua, error de versión u otro motivo específico. No se selecciona una vía por orden del archivo.

## 7. Apertura y cambios sin perder estado

La sesión conserva el último valor confirmado, lo observado y lo solicitado, cada uno con procedencia, ámbito y contexto. La vista puede mostrar simultáneamente, por ejemplo, un valor anterior y una solicitud pendiente. Un control que aún no tiene valor no convierte la posición inicial de su componente LCL en un dato leído.

Al suscribirse, la vista necesita una instantánea coherente y las actualizaciones posteriores de la misma instancia. La propuesta funcional exige que ningún cambio quede perdido o aplicado dos veces entre la lectura inicial y el establecimiento de la suscripción. Un mecanismo basado en revisión de estado o una suscripción con entrega inicial podría satisfacerlo. La elección técnica y sus pruebas quedan abiertas.

Cuando la selección cambia:

1. La vista crea una nueva generación de contexto y deja de presentar la instancia anterior como activa.
2. Desvincula suscripciones de la instancia anterior y obtiene la nueva instantánea y actualizaciones de forma coherente.
3. Mantiene por separado el estado de la operación que pudiera seguir en curso. Cambiar selección o foco no cancela ni redirige esa operación.
4. Un resultado atribuible a la instancia anterior actualiza esa instancia o su historial, sin alterar la nueva selección.
5. Si la respuesta es indistinguible de otra petición, se conserva como ambigua o incierta conforme al protocolo. El contador local de generación evita aplicar callbacks obsoletos, pero no identifica por sí mismo el origen de bytes MIDI externos.

Una vista que se destruye deja de recibir entregas visuales. La sesión puede seguir abierta para otras vistas u operaciones. La recepción, transporte o análisis pueden trabajar fuera del hilo principal, pero la actualización de componentes LCL se entrega en el hilo adecuado y comprueba la vigencia de la suscripción.

## 8. Lectura, edición y visualización

### Lectura

Una acción de lectura congela sesión, área, selectores, binding y versión de contexto. La sesión solicita la operación al transporte si sus condiciones se cumplen. La aceptación del backend es un evento de entrega, no una confirmación del valor.

La respuesta debe validarse y atribuirse por sus campos y ruta reales. Si llega una lectura válida y suficiente, la sesión actualiza el valor confirmado en la instancia consultada. Si la selección de una vista ha cambiado, la vista actual no adopta el valor anterior. Si llega parcialmente o con checksum incorrecto, se conserva el diagnóstico y no se publica como lectura completa.

### Cambio de control

Un gesto de usuario o una entrada numérica produce una intención sobre la instancia resuelta. La sesión valida tipo, dominio, valores especiales y restricciones antes de producir una solicitud. Un campo de texto incompleto durante la edición puede quedar como entrada local pendiente, sin transformarse en cero ni enviarse.

El control numérico y el deslizador de un componente compuesto representan un mismo vínculo visual. Una sola acción produce una sola intención. Las actualizaciones del modelo, del otro componente o de una recepción no se interpretan como gestos de usuario ni generan una retransmisión automática.

Si la interfaz permite editar una copia local antes de enviar, debe distinguir el valor local del confirmado y del enviado. Una intención de envío separada vuelve a comprobar capacidades, ruta y restricciones vigentes. La política de envío al arrastrar, al soltar o mediante aplicación explícita queda por elegir. Ninguna opción debe suponer que un valor solicitado ha sido aceptado por el instrumento.

### Reloj y envío

Una operación guarda el contexto con el que se creó. Antes de entregar mensajes en cola se vuelven a comprobar las precondiciones que puedan haber cambiado, como disponibilidad de ruta y compatibilidad de destino. Si el contexto congelado ya no es válido para la operación, esta se cancela antes de enviar o se deja pendiente con diagnóstico según la política de la operación. No se sustituye por la selección nueva.

Una vez entregados bytes al backend, cancelación local no garantiza que puedan retirarse. Tras desconexión o timeout, se conserva el resultado incierto cuando corresponda. Persistir en memoria del sintetizador o restaurar un backup es otra operación y nunca se deduce de mover un control.

## 9. D-110 · Cutoff y parcial

**Selección ilustrativa.** Sesión D, área Tone Temporary por unidad, parte 2 y parcial 2. Elemento visual tvf.cutoff.slider. ParameterId tone.partial.tvf.cutoff.

| Paso | Resolución |
|---|---|
| Referencia visual | La definición existe y su dominio documentado es entero 0–100 |
| Instancia | Sesión D, tone-temporary, parte índice 1 y parcial índice 1 |
| Binding para lectura | D1, si el contexto unit-tone, Unit #, ruta y demás condiciones se conocen y permiten la operación |
| Dirección | 04 02 55 hex para esa instancia |
| Estado inicial | Desconocido hasta evidencia atribuible |
| Relectura válida | Valor confirmado en esa instancia temporal |
| Cambio de parcial | Nueva instancia y suscripción. Una respuesta anterior no actualiza la nueva |

Para acceso tone-basic se necesitan receiver-channel y partial, y corresponde el binding de esa área. Para tone-memory se necesita tone-slot y partial; el descriptor actual declara escritura no habilitada para esa vía. Por eso una superficie que abarque las tres áreas no debe fijar D1 como preferencia universal.

El control de Key Follow puede enlazar a tone.partial.tvf.keyfollow para presentar metadatos y diagnóstico. Su escala de etiquetas y transformación siguen pendientes y la escritura de los bindings actuales está deshabilitada. No se construye una lista de valores físicos a partir de una suposición.

## 10. JV-2080 · Tono y control por canal

El elemento filter.cutoff.slider referencia patch.tone.filter.cutoff. En modo Patch, tono 2, el candidato temporal es J1.patch y la dirección es 03 00 12 51. En Performance, parte 2 y tono 2, el candidato es J1.performance y la dirección es 02 01 12 51. Ambas resoluciones están sujetas a sus condiciones reales.

La parte 10 de Performance no se resuelve como Patch melódico en la presentación actual. Se muestra que requiere Rhythm Setup y selección de tecla.

El elemento performance.cutoff.offset referencia part.soundController5, con J2 para la intención de interpretación y receiver-channel como selector. Su instancia no comparte identidad con patch.tone.filter.cutoff.

| Situación | Presentación esperada |
|---|---|
| Cutoff base confirmado en 50 | El control de tono muestra 50 y su procedencia |
| Solicitud de desplazamiento +6 por J2 | El control de canal muestra +6 como solicitado si se emite el dato 70 |
| Segunda solicitud idéntica | Sigue siendo +6 solicitado, no se acumula +12 |
| Falta canal receptor | El ajuste por CC no puede dirigirse y se indica el selector pendiente |
| Cambio de foco a otra vista | No cambia la sesión ni el destino de una operación ya creada |

J2 no ofrece consulta del estado mediante ese CC. El envío del dato 70 no confirma recepción ni modifica la copia confirmada del cutoff base. No se calcula una frecuencia acústica sumando los dos números.

## 11. JD-08 · Instantánea y observación

La vista SVD selecciona un documento, patch y tono. tvf.cutoff.file referencia patch.tone.tvf.cutoffFreq. B1 representa una instantánea y tiene lectura condicional y escritura no habilitada en el descriptor actual. Si se cumplen las condiciones de lectura del archivo, se presenta el índice y su procedencia. Si los componentes no concuerdan, se muestran los datos disponibles y el conflicto, sin reparación implícita.

El monitor MIDI presenta part.tvf.cutoff por B2 como dato bruto CC 3 cuando se observa y puede atribuirse al canal. La escala y la relación con patch.tone.tvf.cutoffFreq siguen pendientes. Si CH.A y CH.B comparten canal se muestra el conjunto de posibles partes. CC 9 se trata de la misma forma respecto a su relación candidata con resonancia.

La existencia de un control visual de cutoff no habilita la escritura SVD, no establece una lectura de estado del instrumento y no transforma un CC 3 de valor 64 en índice 64 del tono. Si el contexto o la correspondencia no se conocen, la interfaz conserva dato bruto, procedencia y motivo.

## 12. Adaptación visual, estados y accesibilidad

| Situación | Comportamiento |
|---|---|
| Referencia válida y valor desconocido | Mostrar el control y una indicación «sin leer», sin presentar un valor inicial como dato |
| Parámetro conocido y acceso pendiente | Mostrar el nombre, evidencia y motivo. Deshabilitar solo la acción que dependa del dato no resuelto |
| Binding de lectura válido y escritura no admitida | Mostrar lectura o instantánea, con edición o envío por esa vía deshabilitados |
| Solicitud de cambio | Conservar el valor solicitado y su estado por separado del confirmado |
| Conflicto o dato fuera de dominio | Conservar dato bruto y presentar diagnóstico. No recortar ni reparar |
| Modelo o descriptor incompatible | No conectar la superficie a esa sesión. Mostrar error localizable |
| Dos controles muestran la misma instancia | Sincronizar ambos por el estado de sesión sin duplicar operaciones |
| Dos vistas muestran instancias diferentes | Cada vista conserva su selección y estado visual |

La representación concreta debe permitir teclado, etiquetas accesibles y contraste. El motivo de indisponibilidad no se comunica solo por color o por un tooltip. Un control que no pueda representar un valor especial o un dominio discontinuo debe usar una alternativa compatible o bloquear solo la edición que no pueda expresar.

## 13. Casos de aceptación propuestos

| ID | Situación | Resultado esperado |
|---|---|---|
| V01 | Se abre la superficie sin sesión | No se elige un dispositivo arbitrario. Se informa de la sesión pendiente |
| V02 | Modelo o revisión incompatible | No se conecta la superficie y se identifica la incompatibilidad |
| V03 | ElementId duplicado o ParameterId inexistente | Diagnóstico con superficie y elemento, sin vincular erróneamente |
| V04 | D-110, parte 2 y parcial 2 en tone-temporary | D1 resuelve 04 02 55 bajo sus condiciones |
| V05 | D-110, cambio a tone-basic | La resolución usa el binding y selector de esa área, no D1 por inercia |
| V06 | Preferencia D1 fijada, contexto tone-basic | Se informa de preferencia incompatible y no se sustituye silenciosamente |
| V07 | D-110, Tone Memory | Lectura sujeta al descriptor; escritura no habilitada en esa vía |
| V08 | JV-2080, tono 2 en Patch y Performance parte 2 | Seleccionar J1.patch y J1.performance respectivamente |
| V09 | JV-2080, Performance parte 10 | La vista Patch no resuelve esa ruta. Ofrece contexto de Rhythm pendiente |
| V10 | Base 50 y solicitud J2 +6 | Mantener base 50 y +6 solicitado por canal, sin confirmación inventada |
| V11 | JD-08, B1 con archivo válido | Presentar origen de instantánea cuando se cumplen las condiciones; sin habilitar escritura SVD |
| V12 | JD-08, CC 3 con valor 64 | Mostrar dato bruto y canal, sin asignar posición de tono |
| V13 | JD-08, CH.A y CH.B iguales | Mantener ambigüedad de parte |
| V14 | Dos componentes para la misma instancia | Una acción genera una intención y ambos reflejan el estado |
| V15 | Una lectura llega durante un cambio de parcial | No se aplica a la nueva instancia. Conservar atribución fiable o incertidumbre |
| V16 | Cambio durante el establecimiento de suscripción | La instantánea y las actualizaciones posteriores no pierden ni duplican el cambio |
| V17 | Desconexión tras envío | No afirmar que el instrumento no recibió el dato ni reintentar sin política |
| V18 | Cierre de vista con callback pendiente | No se actualizan componentes destruidos. Otras vistas de la sesión continúan |
| V19 | Falta una regla externa o su resultado es unknown | La acción dependiente permanece pendiente con diagnóstico |
| V20 | Superficie abierta en el IDE | Vista previa sintética identificada. Sin abrir puertos ni enviar mensajes |
| V21 | Descriptor modificado o binding dejado sin capacidad antes del envío | Volver a evaluar la operación y comunicar el motivo sin cambiar su destinatario |
| V22 | Dos bindings aptos para acciones de efectos diferentes | No elegir por orden ni fusionar estados. Solicitar intención explícita |

Estos casos son especificaciones para pruebas futuras. No se han ejecutado en Lazarus, un backend MIDI, el simulador ni los instrumentos.

## 14. Decisiones pendientes

Formato formal y aplicación de versiones entre superficies LFM y descriptores, elección de componente compuesto o adaptador separado, garantía técnica de instantánea y suscripción, actualización de capacidades en tiempo real, política de envíos continuos, edición local, resolución de condiciones y reglas, empaquetado LCL, canales de diagnóstico y comportamiento al faltar paquetes del IDE. El diseño no convierte los archivos TVF actuales ni habilita nuevas capacidades de hardware.
