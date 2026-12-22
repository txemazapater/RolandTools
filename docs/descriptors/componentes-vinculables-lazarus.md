# Componentes vinculables y superficies Lazarus · Borrador

[Resolución de vínculos en ejecución](resolucion-vinculos-ejecucion.md) · [Catálogo visual](catalogo-visual.md) · [Presentaciones TVF](presentation-tvf.md) · [LCL, estado y bindings](lcl-presentacion-estados-bindings.md) · [Condiciones y compatibilidad](condiciones-compatibilidad.md) · [Contenedor y sesiones](contenedor-vistas-sesiones-transporte.md)

Esta propuesta define cómo podrían diseñarse superficies editables en Lazarus y vincular sus elementos a los descriptores. Las propiedades y componentes mencionados son nombres conceptuales. No existen todavía como componentes del proyecto. El archivo apps/frmmain.lfm actual se conserva intacto.

## 1. Objetivo

Una superficie de instrumento debe permitir colocar y ajustar controles en el diseñador, guardar su composición y sus referencias, y conectar esos controles a una sesión concreta al abrirse. Cada control debe poder presentar valor, estado, procedencia e incertidumbre sin incorporar direcciones MIDI ni decisiones de transporte.

| Responsabilidad | Fuente |
|---|---|
| Entidades, parámetros, dominios, bindings, capacidades y evidencia | Descriptor del modelo |
| Posición, tamaño, jerarquía, orden de tabulación, apariencia y vínculo visual de una superficie diseñada en Lazarus | Su archivo LFM |
| Condiciones compartidas o complejas de esa superficie | Archivo de reglas asociado, si se necesita |
| Dispositivo, puertos, canal, área, selección y valores | Sesión local en tiempo de ejecución |
| Mensajes y operaciones | Perfiles de protocolo y servicio de transporte |

La correspondencia se expresa con identidades. El nombre visible del control o su etiqueta no determina la semántica. Ninguna dirección, puerto o valor actual debe codificarse en el formulario.

## 2. Componentes propuestos

Una superficie puede contener elementos decorativos y controles vinculables. Un control vinculable combina una representación LCL con un adaptador que conecta al modelo de sesión. El adaptador puede ser parte de un control compuesto o una pieza separada. Esa decisión de implementación queda abierta.

| Componente conceptual | Uso | Elementos candidatos |
|---|---|---|
| Control numérico vinculable | Valor entero ordenado | Deslizador, entrada numérica, etiqueta y estado |
| Selector vinculable | Enumeración | Lista cerrada y estado |
| Interruptor vinculable | Booleano | Casilla o interruptor y estado |
| Texto vinculable | Nombre o cadena | Entrada y validación |
| Vista de dato bruto | Inspección o monitor | Texto o lista de solo lectura y procedencia |
| Superficie o contexto visual | Identidad, modelo objetivo y selectores comunes | Contenedor o pieza no visual asociada |
| Grupo decorativo | Organización y etiquetas | Panel, título o separador, sin parámetro |

Los componentes candidatos y sus límites se desarrollan en el catálogo visual. El dominio lógico y las opciones proceden del descriptor, aunque un componente tenga mínimos y máximos internos. Si no puede representarlos exactamente, debe explicar la limitación o elegir una representación compatible. No se convierte una escala desconocida en una escala continua.

Un mismo parámetro puede tener varios controles en una superficie. Cada control tiene identidad visual propia, pero ambos observan la misma instancia de sesión. Un componente compuesto puede contener deslizador y entrada numérica con un único vínculo. Una futura envolvente gráfica puede necesitar varios vínculos con roles identificados, por ejemplo tiempo 1, nivel 1 y sustain. Sus roles no se infieren del orden de componentes.

## 3. Propiedades persistentes de vínculo

Se proponen las siguientes propiedades visibles en el inspector del IDE. Los nombres finales, tipos concretos y forma de edición se comprobarán antes de crear componentes. La tabla describe significado y persistencia, no declaraciones Pascal.

| Propiedad conceptual | Ejemplo | Función |
|---|---|---|
| SurfaceId | d110.tvf | Identidad estable de la superficie |
| ElementId | tvf.cutoff.slider | Identidad estable del elemento visual |
| TargetModelId | roland.d-110 | Modelo esperado por la superficie |
| ParameterId | tone.partial.tvf.cutoff | Referencia a un parámetro del modelo |
| Intent | edit-temporary | Intención solicitada por el elemento |
| BindingPreference | D1, si procede | Vía preferida, sujeta a validación de intención y contexto |
| SelectorScope | view-selection | Origen de la selección de parte, parcial o tono |
| VisibleRuleId | tvf-visible, si existe | Referencia a una condición externa versionada |
| EnabledRuleId | tvf-edit-enabled, si existe | Condición visual adicional, nunca una autorización MIDI |
| PresentationKind | slider, select o raw-midi | Función visual elegida |
| PresentationVariant | vertical, horizontal o variante futura | Preferencia de aspecto |
| LabelKey | tvf.cutoff | Clave de traducción o etiqueta local de respaldo |

Las propiedades de geometría, anclaje, tamaño y jerarquía corresponden al propio elemento LCL. ElementId es independiente del Name del componente, que sigue siendo un identificador de diseño de Lazarus. Renombrar Name no debe cambiar la identidad del vínculo. ElementId debe ser único dentro de la superficie y estable a través de cambios de etiqueta o posición.

TargetModelId puede declararse una vez en la superficie. Los elementos individuales heredan ese destino si no existe una necesidad demostrada de una referencia externa. La semántica de herencia y las excepciones se formalizarán antes de implementarlas. Ninguna herencia debe seleccionar implícitamente otra sesión conectada.

BindingPreference es opcional. Si se omite, la sesión resuelve candidatos por intención, área, contexto y capacidades. Si se especifica, la preferencia solo puede elegir entre candidatos válidos. Si el binding no existe o no cumple las condiciones, se muestra diagnóstico y no se sustituye por otro silenciosamente.

Las propiedades anteriores describen una propuesta de datos persistentes de diseño. Un componente real tendría que exponer y serializar sus propiedades mediante los mecanismos compatibles con la versión de Lazarus/FPC elegida. Las propiedades publicadas y el sistema de streaming son mecanismos documentados por el proyecto Lazarus/FPC. Los detalles de tipos, valores por defecto y editores se verificarán con la versión objetivo. Véanse [Streaming components](https://wiki.freepascal.org/Streaming_components) y [How To Write Lazarus Component](https://wiki.freepascal.org/How_To_Write_Lazarus_Component).

### Identidades, no números de instancia

ParameterId identifica una definición. Parte, tono, parcial, tecla y canal identifican una instancia y proceden del contexto de la vista o sesión. Una superficie puede incluir un selector fijo como decisión de diseño cuando sea explícito, pero no se identificará una unidad física mediante un número incrustado en el LFM.

Los índices internos y las etiquetas de panel mantienen las convenciones del descriptor. El control visual nunca convierte por su cuenta una posición 0–100 a 0–127, ni inventa una frecuencia en Hz.

## 4. Dónde se guarda cada cosa

### Superficie diseñada en Lazarus

**Propuesta principal.** El LFM es la fuente de verdad de la composición visual y de las propiedades simples del vínculo de esa superficie. El diseñador almacena la jerarquía y las propiedades persistentes de sus componentes. Las propiedades de diseño incluyen identidades, intención y referencias. El descriptor externo sigue siendo la única fuente de dominio, capacidades y protocolo.

Para reglas complejas puede existir un archivo asociado de condiciones. Su identidad, versión y contenido son la fuente de verdad de esas reglas. El LFM guarda solo la referencia a la regla. Una condición no debe estar duplicada en ambos lugares. Si se usan reglas externas, su resolución y compatibilidad son obligatorias para la acción dependiente.

Un archivo de reglas puede compartirse entre superficies si su ámbito, revisión y referencias están definidos. Las reglas desconocidas o incompatibles no habilitan acciones. Las preferencias de aspecto sin efecto semántico pueden tener sustitutos según el contrato de presentación.

| Dato | Fuente de verdad propuesta | Copias permitidas |
|---|---|---|
| Posición, tamaño, orientación y composición | LFM de esa superficie | Vista previa o exportación identificadas como derivadas |
| ElementId, ParameterId e intención del elemento | LFM de esa superficie | Índice o informe generado, sin edición independiente |
| Condición externa referenciada | Archivo de reglas versionado | Caché invalidable |
| Dominio y opciones | Descriptor | Caché o valor mostrado, con revisión de origen |
| Contexto de sesión y estado observado | Sesión | Traza local según política de captura |
| Puertos y conexiones reales | Configuración local | Nunca como valor compartido incrustado en el LFM |

El LFM puede contener una etiqueta de diseño como respaldo visual. Una traducción o etiqueta del descriptor puede sustituirla al ejecutar según la política acordada, sin alterar la identidad del elemento.

### Superficie declarativa generada

Los archivos tvf.presentation.json existentes son borradores que describen grupos, controles y referencias. Una superficie generada desde esos archivos tiene su propio contrato de presentación. En este enfoque la composición y los vínculos residen en esa presentación. No se crean archivos LFM y JSON editables que reclamen ambos autoridad sobre la misma propiedad.

Un eventual importador o exportador debe declarar origen, destino, versión, transformación y pérdidas. El archivo derivado no se modifica independientemente hasta que se decida una nueva fuente de verdad. Una conversión puede no preservar una composición LFM arbitraria, un control personalizado o una regla compleja. No se promete redondeo sin pérdida.

La coexistencia de una superficie LFM y otra JSON para el mismo modelo es posible como dos superficies distintas. No se sincronizan automáticamente. Cada una debe declarar su identidad y revisión, y referenciar el mismo descriptor compatible.

## 5. Diseño en el IDE

Para que un componente personalizado esté disponible en la paleta e inspector podría distribuirse un paquete de diseño para Lazarus. La parte de ejecución y la integración del IDE pueden separarse para no depender de servicios de diseño en la aplicación final. El registro, instalación y compatibilidad con la versión concreta del IDE se comprobarán cuando se implemente. La documentación de Lazarus describe los paquetes y editores de propiedades como mecanismos de extensión del IDE. Véase [Extending the IDE](https://wiki.freepascal.org/Extending_the_IDE).

En ausencia del paquete o de la clase que el LFM referencia, el diseñador puede no cargar o editar esa superficie correctamente. No se debe prometer una degradación transparente. Una alternativa de desarrollo es diseñar con controles LCL estándar y asociarles vínculos mediante adaptadores u otra representación verificable. Ambas alternativas deben probarse antes de elegir una.

Experiencia propuesta:

1. Abrir la superficie en el diseñador Lazarus.
2. Situar elementos y ajustar geometría, anclajes y apariencia.
3. Elegir la identidad del modelo para la superficie y asignar a cada control un ElementId y ParameterId.
4. Si existe un editor de propiedades, ofrecer selección desde un descriptor local compatible. El editor muestra tipo, dominio conocido y evidencia, sin abrir puertos.
5. Declarar intención y, cuando sea necesario, una preferencia de binding y referencia de regla.
6. Ejecutar una comprobación de diseño que señale identidades duplicadas, referencias rotas, incompatibilidades y parámetros pendientes.
7. Guardar la superficie. La validación no la transforma ni resuelve las dudas del manual.

La previsualización del IDE puede usar datos de ejemplo sintéticos identificados como tales. Abrir el proyecto, cargar un formulario o modificar una propiedad de diseño no debe iniciar una sesión MIDI, abrir puertos, enviar mensajes ni interpretar valores de ejemplo como datos reales. Si no se encuentra el descriptor, el formulario puede conservar el vínculo como texto para repararlo, pero no se afirma que sea válido.

## 6. Vinculación al abrir una vista

1. El contenedor crea la vista y le entrega explícitamente la referencia a una sesión o documento de trabajo. Una vista no busca por su cuenta «el primer dispositivo» del modelo.
2. El cargador valida identidad, versión de superficie, descriptor objetivo y referencias. Aplica la política de compatibilidad propuesta para la presentación y las reglas externas.
3. Se resuelven ElementId y ParameterId y se comprueba que la representación visual admite el tipo, dominio conocido y estado del parámetro. Se identifican las selecciones requeridas.
4. El adaptador se suscribe a la instancia de sesión que corresponde al contexto de esa vista. Sin selección completa, presenta el estado pendiente y no atribuye un valor a otra instancia.
5. Las opciones, rango y presentación de valores se obtienen del descriptor compatible. Se muestran evidencia, origen y estado por separado.
6. Una acción del usuario produce una intención. La sesión resuelve el binding y comprueba sus capacidades, conversiones, condiciones y destino. El control no envía bytes.
7. Los eventos recibidos se aplican al modelo de sesión y se reflejan en las vistas suscritas desde el hilo de LCL. Actualizar un control desde el modelo no genera una segunda intención de usuario.
8. Al cambiar de selección, se cambian las suscripciones de la vista a la nueva instancia. Las operaciones iniciadas conservan su propio contexto. Al cerrar la vista, se desconectan suscripciones y callbacks antes de liberar componentes.

Si falla una referencia o hay incompatibilidad, el elemento muestra el motivo cuando sea posible. Una preferencia visual o un valor de diseño no convierte un parámetro pendiente en editable. Una respuesta tardía solo actualiza la instancia que pueda atribuirse de forma fiable.

## 7. TVF del D-110

Una superficie LFM diseñada para TVF podría contener estos elementos:

| ElementId | Apariencia propuesta | Referencia | Contexto |
|---|---|---|---|
| tvf.cutoff.slider | Deslizador y campo numérico | tone.partial.tvf.cutoff | Parte y parcial |
| tvf.resonance.slider | Deslizador y campo numérico | tone.partial.tvf.resonance | Parte y parcial |
| tvf.keyfollow | Selector o información pendiente | tone.partial.tvf.keyfollow | Parte y parcial |
| tvf.env.time1 | Control numérico | tone.partial.tvf.env.time.1 | Parte y parcial |

La misma superficie puede ser reutilizada para los cuatro parciales. La vista suministra la selección, y una operación lanzada sobre cutoff conserva la parte y el parcial de ese instante. La preferencia D1 sería apropiada únicamente en la vista o contexto de Tone Temporary por unidad. Si la superficie debe permitir también canal básico o Tone Memory, debe dejarse la resolución por contexto o usar elementos o reglas diferentes. No debe fijarse D1 globalmente.

Cutoff usa dominio 0–100 y Resonance 0–30 según el descriptor actual. Una vista no los almacena como límites propios del diseño. En Tone Memory, la capacidad actual de escritura del binding permanece deshabilitada. Key Follow conserva la incertidumbre documentada.

## 8. TVF del JV-2080

| ElementId | Apariencia propuesta | Referencia | Observación |
|---|---|---|---|
| filter.type | Lista | patch.tone.filter.type | Opciones y validación en descriptor |
| filter.cutoff.slider | Deslizador y número | patch.tone.filter.cutoff | Resolver J1.patch o J1.performance según ámbito |
| filter.resonance.slider | Deslizador | patch.tone.resonance | Estado y selección del tono |
| performance.cutoff.offset | Control independiente | part.soundController5 | Intención de interpretación por canal, binding J2 |

La preferencia de J1.patch no puede persistirse como única vía si la misma superficie se usa en Performance. La sesión resuelve el área correspondiente. El control CC 74 necesita canal receptor y conserva su propio estado. No actualiza el parámetro base. La parte 10 en Performance exige otra ruta de Rhythm Setup y selección de tecla.

## 9. TVF del JD-08

| ElementId | Apariencia propuesta | Referencia | Estado de acceso |
|---|---|---|---|
| tvf.cutoff.file | Deslizador representativo | patch.tone.tvf.cutoffFreq | B1, instantánea SVD. Edición pendiente |
| tvf.resonance.file | Control representativo | patch.tone.tvf.resonance | Evaluar capacidad y conversión SVD existentes |
| monitor.cutoff.cc | Dato bruto de solo lectura | part.tvf.cutoff | B2, observación CC 3 cuando sea atribuible |
| monitor.resonance.cc | Dato bruto de solo lectura | part.cc.tvf.resonanse | CC 9, relación con campo de tono pendiente |

La superficie no asocia automáticamente el control del archivo con el CC de la parte. Sus fuentes y estados se muestran por separado. El diseñador puede colocar ambos en una misma ventana o en grupos diferentes, siempre que el origen y la incertidumbre sean visibles. Un backup no demuestra el estado actual del instrumento. Si CH.A y CH.B comparten canal, la observación mantiene la ambigüedad.

## 10. Versiones y validación

La superficie debe declarar una identidad y revisión, contrato de vínculo, modelo objetivo y compatibilidad del descriptor. Si se usa un archivo de reglas, debe declarar también su identidad y versión. Los intervalos de versión y funcionalidades requeridas seguirán la propuesta de condiciones y compatibilidad, una vez acordada y formalizada.

| Comprobación | Resultado ante error |
|---|---|
| Modelo o versión incompatible | La superficie no se conecta a esa sesión |
| ElementId ausente o duplicado | Diagnóstico de diseño. No se resuelve por orden |
| ParameterId inexistente o ambiguo | Elemento sin vínculo y con explicación |
| Tipo visual incompatible con dominio | Sustituir solo si existe alternativa autorizada y segura. En otro caso, deshabilitar edición |
| BindingPreference inválida en el contexto | Bloquear esa intención y explicar. No elegir otra vía silenciosamente |
| Selector sin valor o condición desconocida | Estado pendiente. No seleccionar instancia por defecto |
| Regla externa ausente o incompatible | Bloquear acción dependiente |
| Transformación o capacidad desconocida | Mostrar dato o información disponible sin habilitar la operación dependiente |
| Descriptor cambió de identidad semántica | Exigir migración explícita de referencias y conservar diagnóstico |

El resultado de compatibilidad debe estar disponible en el IDE y en ejecución, con contexto suficiente para localizar el control. La validación de diseño no prueba que el hardware esté conectado ni que la topología MIDI sea inequívoca.

## 11. Ejemplos de pruebas futuras

1. Guardar, cerrar y reabrir una superficie en Lazarus con el paquete presente. Verificar posición, aspecto, ElementId y ParameterId.
2. Renombrar el Name de un componente sin cambiar su ElementId y comprobar que el vínculo sigue apuntando al parámetro.
3. Duplicar un elemento y verificar que el duplicado recibe una identidad visual nueva o presenta error hasta resolverlo.
4. Abrir una superficie sin su paquete de diseño y documentar el comportamiento real del IDE. No sobrescribir una superficie que no se haya cargado íntegramente.
5. Cambiar la selección de parcial con una lectura en curso. El resultado previo no actualiza la instancia nueva.
6. Enlazar deslizador y número a una instancia. Un gesto produce una sola intención y una actualización entrante no causa envío de retorno.
7. Abrir dos vistas de la misma sesión en tonos distintos. Cada elemento resuelve la selección de su vista.
8. Para JV-2080, usar el mismo elemento de cutoff en Patch y Performance y mantener separado J2.
9. Para JD-08, mostrar instantánea SVD y CC observado sin sincronizarlos por hipótesis.
10. Cargar una regla ausente o un descriptor incompatible. La operación dependiente queda inactiva con diagnóstico.
11. Abrir el formulario en el IDE con vista previa sintética sin abrir puertos MIDI.
12. Cerrar la vista con eventos en curso sin actualizar componentes destruidos.

Estos casos no se han ejecutado. Deben probarse en el IDE y widgetsets realmente soportados, además del simulador y los dispositivos cuando correspondan.

## 12. Decisiones abiertas

Tipo de alojamiento TForm o TFrame, componente compuesto o adaptador independiente, empaquetado e instalación en IDE, propiedades publicadas concretas, resolución y descubrimiento de descriptores en diseño, formato definitivo de reglas, traducciones, compatibilidad de temas, comportamiento al faltar un paquete, composición multivínculo y políticas de edición en caliente. La propuesta LFM como fuente de verdad para una superficie diseñada en Lazarus es una decisión provisional para revisar, no una migración de las presentaciones JSON existentes.
