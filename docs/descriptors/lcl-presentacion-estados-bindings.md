# Presentación LCL, estado y resolución de bindings · Borrador

[Componentes vinculables Lazarus](componentes-vinculables-lazarus.md) · [Contenedor, vistas y sesiones](contenedor-vistas-sesiones-transporte.md) · [Condiciones y compatibilidad](condiciones-compatibilidad.md) · [Catálogo visual](catalogo-visual.md) · [Presentaciones TVF](presentation-tvf.md) · [Parámetros y bindings](parameters.md) · [Formato general](format.md)

## 1. Alcance y estructura

Propuesta de diseño para la plantilla existente en apps/frmmain.lfm y apps/frmmain.pas. Actualmente el formulario principal está vacío. El diseño no presupone componentes implementados, nombres definitivos de clases ni una gramática ejecutable para requiredWhen o visibleWhen.

El formulario y sus futuros marcos comunes se mantienen editables en el diseñador Lazarus. Su contenido variable puede construirse a partir de la presentación y del descriptor al cargar una página. La ventana alberga selección de dispositivo, conexión, origen de trabajo, navegación y un área desplazable para la página. La ficha visual organiza grupos y controles. El descriptor aporta semántica y capacidades. La sesión mantiene valores y operaciones.

| Responsabilidad | Información que posee |
|---|---|
| Presentación | Página, orden, grupos, etiquetas, selectores y preferencia de control |
| Descriptor | Parámetros, dominios, entidades, áreas, perfiles, bindings, capacidades y evidencia |
| Sesión de edición | Instancia seleccionada, rutas reales, versiones de selección, valores y solicitudes |
| Resolución | Candidatos válidos para una intención, contexto y ámbito |
| Adaptador LCL | Componentes visibles, interacción y suscripción al estado |
| Transporte o archivo | Operaciones de lectura y escritura según perfil, sin depender de un componente visual |

La configuración local de puertos, dispositivo, canal y archivos permanece fuera de la definición compartida del modelo. Instancias repetidas no duplican el descriptor.

## 2. Traducción a LCL propuesta

La tabla identifica componentes estándar candidatos. Se revisarán en la versión y los sistemas de destino elegidos, incluidos su comportamiento y accesibilidad. Una preferencia no obliga a convertir un dominio incompatible.

| Preferencia o dato | Composición candidata | Regla |
|---|---|---|
| Página | TPageControl / TTabSheet, o un panel de navegación y un TScrollBox | La página TVF puede desplazarse. No exige pestañas para todos los grupos |
| Grupo | TGroupBox o TPanel con título y controles | Orden de groups y controls. Anclajes y tamaño adaptable |
| slider entero | TTrackBar y TSpinEdit, con TLabel | Ambos reflejan una misma instancia. Aplicar solo con límites y paso representables |
| select o enumeración | TComboBox con selección entre opciones y sin entrada libre | Guardar id estable por opción. La posición visual o la etiqueta nunca son el valor del protocolo |
| Booleano | TCheckBox | Presentar estado desconocido de forma explícita, sin convertirlo en OFF |
| Texto | TEdit | Validar longitud y repertorio documentados. No truncar datos silenciosamente |
| Decimal exacto | TEdit validado y, si conviene, TFloatSpinEdit | Conservar el valor exacto según escala declarada. No asumir precisión o paso del componente |
| Valor sin conversión | TLabel o TEdit de solo lectura y detalle de bytes | Datos brutos y razón de la limitación |
| raw-midi | Etiquetas o lista de observaciones de solo lectura | Canal, CC, dato, instante y atribución. No actualizar automáticamente un valor de tono |
| auto | Resolver por tipo y dominio | Si el tipo, opciones o escala no están claros, presentar información y mantener edición deshabilitada |
| Estado | TLabel junto al control y un panel de detalle | Texto accesible más indicación visual. Hint complementario, no único lugar con la explicación |

Referencias LCL consultadas para las opciones candidatas [TTrackBar](https://lazarus-ccr.sourceforge.io/docs/lcl/comctrls/ttrackbar.html), [TSpinEdit](https://lazarus-ccr.sourceforge.io/docs/lcl/spin/tspinedit.html), [TComboBox](https://lazarus-ccr.sourceforge.io/docs/lcl/stdctrls/tcombobox.html) y [unidad Spin](https://lazarus-ccr.sourceforge.io/docs/lcl/spin/index.html).

La representación numérica sin valor conocido necesita un estado propio. Un TSpinEdit o TTrackBar no debe mostrar su valor inicial como si se hubiera leído. Una etiqueta de estado, un campo vacío o un contenedor que oculte el valor hasta conocerlo son alternativas de diseño. Tampoco se utiliza un único color para estados. Deben existir nombres accesibles, navegación por teclado y textos descriptivos. Se comprobarán con el widgetset efectivo.

Si un rango entero tiene huecos, valores especiales o una escala no lineal, el adaptador debe trabajar con las opciones declaradas o usar otro control. Un slider basado en índices de opciones solo se plantea si la tabla completa y la correspondencia son conocidas. Los valores especiales, como REL, OFF o tie, conservan su identidad y no se confunden con ausencia de valor. Un valor fuera de dominio se conserva en bruto y se muestra como inválido.

## 3. Construcción y ciclo de vida

1. Abrir la presentación y el descriptor de la misma identidad y revisión compatible. Validar formato, referencias de parámetros, bindings, selectores y entidades. Mostrar los errores y no cargar controles dependientes de una referencia inválida.
2. Cargar etiquetas traducidas y resolver grupos y selectores. requiredWhen y visibleWhen se interpretan únicamente cuando exista una gramática acordada. Hasta entonces son decisiones de diseño que deben materializarse explícitamente.
3. Construir los componentes con propiedad y pertenencia claras. La ventana o un contenedor propietario libera los componentes de la página. Suscripciones y eventos se desconectan antes de destruir o reemplazar la vista.
4. Vincular cada control a una clave de instancia y a una intención. Los dos componentes de un slider y entrada numérica comparten un adaptador y un estado. Los controles no contienen direcciones MIDI ni toman decisiones de persistencia.
5. Presentar valor, procedencia, estado de operación, restricciones y razón de indisponibilidad. La selección o carga de página no envía datos.
6. Al salir, cambiar de dispositivo, cerrar un archivo o destruir la vista, cancelar o invalidar suscripciones y entregas pendientes para esa vista. El estado de la sesión puede seguir existiendo si pertenece a una instancia aún abierta.

LCL debe actualizarse desde el hilo principal. La recepción MIDI o los procesos de archivo pueden entregar resultados mediante una cola hacia ese hilo. Por ejemplo, la documentación FPC identifica TThread.Queue como un mecanismo para ejecutar un método en el hilo principal. Antes de aplicar un resultado se verifica que la vista y la instancia sigan vigentes. La elección definitiva de mecanismo y los detalles de cancelación se comprobarán con la versión objetivo. Véase [TThread.Queue](https://www.freepascal.org/docs-html/rtl/classes/tthread.queue.html).

Las actualizaciones del modelo a controles se distinguen de los cambios iniciados por el usuario para evitar bucles de eventos. Una actualización de control por recepción no se retransmite por defecto. El comportamiento de seguimiento o de envío continuo debe configurarse como una intención explícita. Si se permite arrastre continuo, el transporte respeta los límites y temporización de su perfil. Las políticas de agrupación o cancelación de mensajes se diseñarán y comprobarán antes de activarse.

## 4. Identidad de instancia y estado

La identidad se compone, según corresponda, de dispositivo o documento, revisión, área, modo, selección de parte y tono o parcial, canal y parámetro. La clave usa los índices del descriptor y mantiene las etiquetas visibles por separado. El mismo patch en dos partes o en un archivo abierto dos veces puede dar lugar a instancias distintas.

Las etiquetas de estado de la presentación no se modelan como un único enum excluyente. Hay dimensiones independientes.

| Dimensión | Ejemplos |
|---|---|
| Disponibilidad del valor | Desconocido, conocido, inválido o conflicto |
| Procedencia | Archivo, respuesta solicitada, mensaje observado, entrada local o desconocida |
| Valor | Último confirmado, última observación atribuible y último solicitado, cada uno con su ámbito |
| Operación | Inactiva, pendiente, enviada, rechazada, error, timeout o resultado incierto |
| Evidencia | Documentada, derivada, dudosa o desconocida, y verificación física por separado |
| Edición | Habilitada o deshabilitada con motivo y acción afectada |

Una instantánea importada puede estar íntegra como archivo y tener procedencia de backup. No confirma el estado actual del instrumento. Un cambio solicitado puede coexistir con un valor anterior confirmado. Observado significa que se ha recibido un dato atribuible, no necesariamente que se pueda convertir a un parámetro nativo ni que se haya guardado. Un timeout conserva el valor previamente confirmado y la solicitud sin confirmar.

Confirmed requiere evidencia apropiada para esa operación. En una lectura SysEx se valida el mensaje recibido, incluidos dispositivo, modelo, dirección, longitud y checksum. El envío del mensaje no confirma el cambio. La relectura puede confirmar el valor en el ámbito consultado. Una coincidencia de respuesta con una operación anterior no debe actualizar silenciosamente otra selección.

Al cambiar modo, parte, tono, patch, área, dispositivo o archivo, se crea una nueva versión de contexto. Una respuesta atribuible al contexto anterior queda en su historial. Si el protocolo no permite distinguir una respuesta anterior de otra actual, se marca como ambigua o se invalida y se vuelve a consultar cuando sea seguro. La cancelación de una petición local no demuestra que el dispositivo haya dejado de procesarla.

## 5. Resolución de binding

Cada acción expresa una intención concreta. Ejemplos son observar CC en bruto, solicitar lectura, sustituir un valor temporal, ajustar una interpretación, inspeccionar un backup o guardar un archivo. La presentación puede proponer bindingPreference cuando el efecto importa. No define prioridad general ni autoriza la operación.

1. Resolver el parámetro y la instancia completa. Si falta un selector, mostrar cuál y mantener deshabilitada la acción que lo necesita.
2. Reunir los bindings que apuntan al parámetro. Filtrar por intención, efecto, revisión de perfil, área y contexto de la instancia.
3. Comprobar selectores, condiciones, capacidades, direccionamiento y transformaciones en el sentido de la operación. La sesión debe aportar los valores de canal y dispositivo. Unknown, conflicto o información insuficiente bloquean la acción que depende de ellos. Una vista de diagnóstico puede conservar datos brutos sin atribuirles un valor nativo.
4. Si hay una preferencia, aplicarla solo entre candidatos válidos. Si existe una única vía válida, seleccionarla. Si existen varias vías equivalentes pero sin prioridad definida, solicitar una elección de vía o contexto. Si tienen efectos distintos, exigir intención explícita. No elegir por orden de archivo.
5. Validar el valor frente al dominio, las restricciones y la conversión antes de iniciar la operación. No recortar, interpolar, seleccionar una opción por defecto ni reparar un conflicto automáticamente.
6. Registrar la operación y la instancia de origen. Actualizar estado al recibir resultado, respuesta o error. La persistencia requiere una acción propia y las capacidades correspondientes.

La capacidad readable, requestable, writable, observable, panelTransmitted, persistent o realtimeSafe se comprueba por separado. RX documentado no equivale a lectura bajo demanda, persistencia o confirmación. Una capacidad conditional requiere resolver sus condiciones. Los modelos y fuentes actuales no habilitan todas las operaciones que podría admitir el hardware tras futuras verificaciones.

## 6. Ejemplos de decisión para las páginas TVF

| Caso | Resolución prevista | Resultado visible |
|---|---|---|
| D-110, Tone Temporary por unidad, parte 2 y parcial 2 | Cutoff usa D1; dirección 04 02 55 hex | Valor desconocido hasta respuesta o dato atribuible. Lectura y escritura sujetas a condiciones |
| D-110, Tone Memory | Binding de área de memoria según intención | La lectura puede ser condicional. La ficha actual deshabilita escritura persistente |
| JV-2080, Patch, tono 2 | Cutoff usa J1.patch; 03 00 12 51 | Valor base por tono |
| JV-2080, Performance, parte 2, tono 2 | Cutoff usa J1.performance; 02 01 12 51 | Valor base en esa parte y tono |
| JV-2080, Performance, parte 10 | No se resuelve por la vista Patch | Explicar que requiere Rhythm Setup y tecla. Vista Rhythm pendiente |
| JV-2080, CC 74 dato 70 | J2 fija un desplazamiento solicitado +6 | Mantener el valor base separado. Sin consulta ni confirmación mediante este CC |
| JD-08, B1 en SVD | Inspeccionar componentes y su coherencia según capacidad | Mostrar origen de backup. Escritura y conversión dependiente pendientes de validación |
| JD-08, CC 3 dato 64 | B2, observación en bruto | Mostrar canal y dato. No inferir posición de tono. Si CH.A y CH.B coinciden, mostrar ambigüedad |
| JD-08, discrepancia SVD | Preservar campos originales | Mostrar conflicto. Bloquear la edición que dependa de la coherencia |

Las vías CC 3 y SVD no se sincronizan automáticamente mientras su relación, escala y alcance sigan como hipótesis. Si un campo SVD diferente de B1 tiene lectura o mapeo deshabilitados, la página puede mostrarlo como pendiente y ofrecer inspección bruta cuando proceda.

## 7. Casos de aceptación antes de implementar

- Cargar las tres presentaciones actuales y resolver todas sus referencias existentes sin asignar valores ficticios a controles desconocidos.
- Modificar el cutoff mediante slider y entrada numérica sin duplicar la intención. Una actualización programática o una lectura entrante no producen un envío de vuelta.
- Cambiar de parte o archivo con una lectura en curso. Una respuesta tardía atribuible se conserva con la instancia anterior. Una respuesta indistinguible queda sin atribución fiable.
- Conservar simultáneamente valor anterior confirmado, solicitud pendiente, origen de archivo y error o timeout cuando proceda.
- Si faltan condiciones, existen dos efectos posibles, el dominio tiene huecos o la conversión es desconocida, mostrar el motivo y no emitir datos.
- Mantener independiente CC 74 del valor SysEx del JV-2080 y conservar los datos crudos de CC 3 y CC 9 del JD-08.
- Cerrar o reconstruir una página con entregas en curso sin actualizar componentes destruidos. Probar teclado, tamaños, accesibilidad y widgetsets realmente soportados.
- Comprobar límites de paquetes y temporización por perfil antes de habilitar un modo de envío continuo. El contrato de cancelación y confirmación de cada operación debe quedar definido.

## 8. Decisiones pendientes

Formato formal de condiciones, compatibilidad de versiones de presentación y descriptor, componentes reutilizables concretos, indicadores accesibles, edición local sin conexión, política de envíos continuos y mecanismo de concurrencia. También falta definir las pantallas de Rhythm Setup y gestión de archivos, y validar los descriptores con los equipos. Este documento no modifica ni implementa la aplicación.
