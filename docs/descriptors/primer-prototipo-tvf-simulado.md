# Primer prototipo funcional · Sesión simulada y dos vistas TVF

[Ediciones concurrentes y conflictos](ediciones-concurrentes-conflictos.md) · [Suscripciones y sincronización](suscripciones-sincronizacion-sesiones.md) · [Vínculos en ejecución](resolucion-vinculos-ejecucion.md) · [Entorno de pruebas](entorno-laboratorio-midi.md) · [Presentación TVF del D-110](../../models/roland/d-110/tvf.presentation.json)

Este documento fija una propuesta de alcance para empezar a construir y verificar. El prototipo aún no existe. No modifica la aplicación, los descriptores ni las presentaciones. Las capacidades no mencionadas permanecen disponibles para fases posteriores del proyecto.

## 1. Objetivo del primer recorrido

Abrir RolandTools, crear una sesión **D-110 simulada en memoria**, abrir dos vistas TVF de esa sesión, leer y editar cutoff o resonancia de un parcial y observar la sincronización y la resolución de una edición concurrente.

El simulador mantiene datos propios separados del estado de la sesión. Las operaciones de lectura y escritura recorren una interfaz de transporte simulada. El prototipo muestra qué valor se ha solicitado y qué valor se ha leído. No necesita un instrumento ni puertos MIDI del sistema.

### Resultado visible

| Elemento | Comportamiento mínimo |
|---|---|
| Contenedor principal | Muestra una sesión simulada y aloja o permite abrir las dos vistas |
| Vista A y vista B | Muestran parte, parcial, cutoff, resonancia, estado y procedencia |
| Selección | Cada vista puede elegir su parcial, independientemente de la otra |
| Lectura | Una acción explícita solicita el valor al simulador y presenta la respuesta |
| Edición | Cada vista puede mantener una propuesta local y solicitar su aplicación |
| Estado | Distingue desconocido, confirmado por lectura simulada, propuesta y solicitud pendiente o no confirmada |
| Conflicto | Si una propuesta se basa en un estado local sustituido, se conservan ambos datos y se ofrece resolución básica |
| Registro | Muestra eventos de operación y mensajes sintéticos suficientes para entender el recorrido |

La superficie es un **subconjunto inicial de TVF**, no una implementación de sus 18 controles. Al principio se utilizan únicamente cutoff y resonancia, cuyos dominios están documentados en el descriptor. La interfaz debe identificar que el equipo y los valores son simulados.

## 2. Modelo y datos escogidos

Se elige el D-110 porque su cutoff ya tiene un parámetro, un binding y vectores para Tone Temporary por unidad. Es una elección de alcance para el prototipo, sin excluir JV-2080 o JD-08 de la arquitectura.

| Concepto | Valor del prototipo |
|---|---|
| Descriptor | roland.d-110, revisión compatible del archivo model.descriptor.json |
| Área | tone-temporary, acceso por unidad |
| Unidad sintética | Unit # 17, DEV 10 hex en los vectores |
| Parte | Parte 2, índice interno 1 |
| Parciales seleccionables | 1 y 2, índices internos 0 y 1 |
| Cutoff | tone.partial.tvf.cutoff, entero 0–100 |
| Resonancia | tone.partial.tvf.resonance, entero 0–30 |
| Protocolo | RQ1 y DT1 simulados. Handshake fuera del primer recorrido |

La interfaz muestra los nombres de parte y parcial usados por el músico. Las claves internas utilizan los índices del descriptor. El cambio de parcial de una vista no cambia automáticamente el de la otra.

El simulador comienza con estos bytes de ejemplo, no con valores de un equipo real:

| Parte / parcial | Cutoff | Resonancia |
|---|---:|---:|
| Parte 2 / parcial 1 | 40 | 10 |
| Parte 2 / parcial 2 | 50 | 20 |

Al iniciar la sesión, la vista muestra el valor como desconocido hasta solicitar una lectura simulada o recibir evidencia equivalente según el caso. Los datos iniciales del simulador no se inyectan directamente como si la sesión ya los hubiera leído.

## 3. Vistas y vínculo con el descriptor

Las vistas A y B usan la misma sesión. Cada una tiene su selección y estado visual propios. Pueden mostrar el mismo parcial o parciales diferentes.

Una vista TVF mínima contiene selector de parcial, cutoff y resonancia. Cada valor numérico puede representarse con un deslizador y una entrada numérica, o con una composición LCL equivalente y accesible. Los cambios de uno y otro reflejan una misma instancia. Se requiere una acción clara para leer, aplicar una propuesta y resolver un conflicto.

Los ids de parámetros y sus dominios se resuelven desde el descriptor. La presentación TVF existente sirve de referencia para identidad y agrupación. La presentación 0.1-draft y la propuesta de compatibilidad 0.2 no deben tratarse como compatibles automáticamente. Para este prototipo se propone un adaptador explícito y acotado a las referencias utilizadas, con diagnóstico de versión y sin interpretar requiredWhen textual como código. El mecanismo definitivo de presentación queda para una fase posterior.

El formulario principal y las futuras vistas comunes deben poder abrirse y editarse en Lazarus. La elección concreta entre formularios y frames se comprobará al implementar. Un paquete de componentes personalizado no es precondición del prototipo si los controles LCL estándar y un adaptador interno cubren el recorrido.

## 4. Estado y concurrencia mínimos

Cada instancia de parámetro conserva su identidad de sesión, área, parte, parcial y parámetro. La sesión mantiene el último valor confirmado por lectura simulada, el valor solicitado y el estado de la operación. Cada vista puede mantener una propuesta local basada en una revisión concreta de la instancia.

- Dos controles que muestran la misma instancia reciben el mismo estado de sesión. Una actualización visual no genera otro envío.
- Una propuesta local incompleta o inválida no cambia el valor confirmado ni genera mensajes.
- Al aplicar una propuesta se comprueba que la base local de esa instancia no haya cambiado. Si otra vista la cambió, se presenta el conflicto y se conserva la propuesta.
- La resolución básica ofrece descartar la propuesta o revisarla frente al nuevo estado y volver a aplicarla. Debe quedar claro si la nueva acción incluye un envío simulado.
- La comparación e integración de propuestas competidoras deben ser lógicamente indivisibles dentro de la sesión. No es una operación atómica sobre un instrumento físico.
- Los cambios de un parcial no invalidan automáticamente el otro. Se revalidan las dependencias que realmente afecten al parámetro.
- Una operación ya iniciada conserva su parte y parcial. Cambiar de vista, foco o selección no redirige su respuesta.

La instantánea inicial y la suscripción posterior deben tener una barrera coherente. No se debe perder ni aplicar dos veces un cambio que ocurra durante la apertura. Una interrupción de entrega debe comunicarse y dar lugar a una resincronización, no a una falsa continuidad. El mecanismo concreto queda a elección de la implementación siempre que satisfaga estos casos.

## 5. Recorrido de lectura y cambio

Ejemplo con ambas vistas inicialmente en parte 2 y parcial 2:

1. La sesión arranca sin valores confirmados. Ambas vistas muestran cutoff y resonancia como desconocidos.
2. El usuario solicita leer cutoff. Se resuelve el parámetro y el binding D1 en ese contexto.
3. El transporte simulado recibe RQ1 para la dirección 04 02 55 hex y devuelve el DT1 sintético con 50.
4. Si el mensaje es válido y atribuible en el ensayo, la sesión registra 50 como confirmado **por el simulador** y ambas vistas lo presentan.
5. La vista A propone 60 y aplica. La sesión registra la propuesta y la operación, y el transporte simulado procesa el cambio.
6. La aceptación de DT1 por el transporte no confirma por sí sola el valor. Una relectura simulada válida que devuelva 60 permite presentarlo como leído de la memoria simulada.
7. Si la vista B había empezado una propuesta 70 sobre la base anterior, conserva esa propuesta y muestra el conflicto para resolverlo.

El intercambio simulado usa los vectores existentes siempre que corresponda. Para valores o direcciones adicionales se documentan sus tramas y checksums antes de utilizarlos en pruebas. La simulación no demuestra comportamiento físico, temporización real ni persistencia en el D-110.

## 6. Simulador mínimo

El primer simulador cubre únicamente los cuatro campos de los dos parciales anteriores. Mantiene una memoria sintética en la que lectura y escritura están separadas del estado de la sesión. Debe poder actuar de forma determinista con datos de ensayo conocidos.

| Función | Alcance inicial |
|---|---|
| Lectura | Aceptar las solicitudes previstas de un byte y devolver el dato sintético correspondiente |
| Escritura | Aplicar un DT1 sintético de un byte a la memoria de prueba cuando el caso lo indique |
| Validación | Modelo, unidad, comando, dirección, longitud y checksum para el subconjunto cubierto |
| Error | Devolver o inyectar una trama con checksum incorrecto para verificar el rechazo |
| Registro | Conservar solicitudes, respuestas y estado para el diagnóstico local |

El SUT y el simulador se comunican por una ruta aislada en memoria. Si el simulador no está disponible, se informa del error. Nunca se cambia automáticamente a un puerto MIDI físico.

El simulador no se considera un D-110 completo. No se implementan handshake, dumps, búsqueda de dispositivos ni bloques de otros modelos en el primer recorrido. El comportamiento de errores y bytes sintéticos no demuestra que el equipo físico responda de la misma manera.

## 7. Fases

### Fase 0 · Preparar el proyecto y comprobar el punto de partida

- Abrir y compilar la plantilla existente en el entorno de Lazarus/FPC que se acuerde para el desarrollo.
- Confirmar que el formulario principal sigue siendo editable en el diseñador.
- Revisar dependencias y rutas locales. El proyecto actual contiene una ruta absoluta a SDL2 en la configuración; habrá que comprobar si afecta a la compilación en ese entorno antes de decidir un cambio.
- Registrar versión, plataforma, resultado y cualquier ajuste necesario.

**Salida esperada.** Una línea base reproducible y editable. La plantilla no se ha compilado ni validado como parte de este documento.

### Fase 1 · Una sesión y una vista con estado local

- Crear la sesión D-110 simulada y una vista TVF mínima con selector de parcial.
- Resolver cutoff y resonancia del descriptor mediante el adaptador acotado.
- Mostrar estado desconocido, datos de prueba claramente identificados como sintéticos y propuestas locales.
- Mantener separados la selección, la definición y el valor.

**Criterio.** La vista abre, es editable en Lazarus y no atribuye un valor inicial de un control al dispositivo. Todavía no se requiere un puerto MIDI.

### Fase 2 · Segunda vista y suscripciones

- Abrir dos vistas asociadas a la misma sesión.
- Sincronizar la misma instancia con instantánea y suscripción coherentes.
- Permitir selecciones de parcial independientes.
- Separar actualizaciones de modelo y gestos de usuario. Cerrar una vista sin destruir la sesión utilizada por la otra.

**Criterio.** Los cambios de estado compartido llegan una sola vez a las dos vistas pertinentes. Las instancias distintas y los componentes cerrados no reciben actualizaciones incorrectas.

### Fase 3 · Ediciones concurrentes

- Guardar propuesta local y revisión de base por vista.
- Integrar de forma indivisible las propuestas competidoras de la misma instancia.
- Mostrar conflicto con base, propuesta y estado conocido, y ofrecer descarte o revisión de la propuesta.
- Permitir que instancias independientes avancen según sus capacidades.

**Criterio.** El ejemplo 50 → propuestas 60 y 70 conserva ambas perspectivas y no presenta como confirmado un valor solo por solicitarlo.

### Fase 4 · Transporte y simulador en memoria

- Incorporar el subconjunto RQ1/DT1 de un byte para cutoff y resonancia en los dos parciales.
- Mantener memoria del simulador independiente de la sesión.
- Validar dirección, contexto, longitud y checksum. Registrar tramas y estado.
- Cubrir una respuesta válida, checksum incorrecto y una respuesta entregada tras un cambio de selección.

**Criterio.** Se completa el recorrido de lectura, propuesta, envío simulado y relectura. Una trama corrupta no actualiza un valor confirmado y una respuesta anterior no modifica la nueva instancia.

### Fase 5 · Consolidar y decidir la siguiente ampliación

- Ejecutar la matriz mínima y registrar entorno, resultados y limitaciones.
- Revisar formulario en el IDE, rutas del proyecto y reproducibilidad.
- Documentar qué se ha implementado, qué queda simulado y qué requisitos requieren una decisión.

**Criterio.** El equipo puede repetir la demostración y las pruebas pertinentes en el entorno acordado. La comunicación con hardware y otros instrumentos queda para una decisión posterior.

Las fases describen resultados funcionales. No obligan a implementar una clase o unidad por cada sección y pueden ajustarse si el desarrollo revela una dependencia técnica real.

## 8. Matriz mínima de aceptación

| ID | Prueba | Resultado esperado |
|---|---|---|
| M01 | Abrir proyecto y formulario | La plantilla y las vistas se pueden abrir en el IDE objetivo; se registra la versión |
| M02 | Arrancar sesión simulada | Ambas vistas identifican la simulación y comienzan sin valores confirmados |
| M03 | Dos vistas, mismo parcial, leer cutoff | Ambas presentan 50 con procedencia de lectura simulada |
| M04 | Cambiar solo B al parcial 1 y leer | B presenta 40. A conserva su selección y estado |
| M05 | Vista con deslizador y campo numérico | Una acción produce una sola intención y ambos reflejan el estado |
| M06 | Dos propuestas desde base 50, A 60 y B 70 | Al aplicar A y después B se detecta el cambio de base y se conserva la propuesta B |
| M07 | B revisa y vuelve a proponer | Se usa el contexto y la base actualizados; un nuevo envío solo ocurre si la acción lo incluye |
| M08 | Vista A cambia de parcial con lectura anterior en curso | La respuesta anterior no actualiza la nueva instancia |
| M09 | Abrir vista durante una actualización | No se pierde ni duplica el cambio entre instantánea y suscripción |
| M10 | Trama simulada con checksum incorrecto | No actualiza un valor confirmado y aparece el diagnóstico |
| M11 | DT1 simulado sin relectura | Valor solicitado o enviado; no se presenta como confirmado |
| M12 | Relectura simulada de un valor aplicado | Se confirma el valor leído de la memoria simulada en esa instancia |
| M13 | Cerrar una vista con eventos pendientes | La otra vista y la sesión continúan; no se actualiza el componente cerrado |
| M14 | Descriptor o parámetro incompatible | Diagnóstico visible; sin fallback a un dispositivo o valor arbitrario |
| M15 | Simulador no disponible | Error visible; no se abre un puerto MIDI físico como alternativa |

Los criterios M03 y M04 presuponen que la respuesta del simulador se atribuye correctamente al contexto de la operación. El mecanismo de prueba y sus resultados aún no existen. Los eventos de UI y las colas deben probarse en el entorno realmente elegido.

## 9. Fuera del primer prototipo

- Comunicación con puertos o instrumentos reales.
- Soporte completo de todos los parámetros TVF y demás páginas.
- Simulación de JV-2080, JD-08, archivos SVD y restauración.
- Handshake D-110, volcados completos, memoria persistente y operaciones multidispositivo.
- Diseñador propio de superficies, skins avanzados y catálogo completo de componentes.
- Motor genérico completo de condiciones y migración automática de las presentaciones 0.1.
- Política definitiva de envío continuo, recuperación tras respuestas tardías y concurrencia entre aplicaciones.

Estos temas siguen en la arquitectura. Su exclusión delimita qué debe demostrar esta primera entrega.

## 10. Criterio de terminado

El primer prototipo se considera listo para revisión cuando:

1. La aplicación se compila y abre en el entorno acordado, y las vistas siguen editables en Lazarus.
2. La sesión simulada y las dos vistas ejecutan el recorrido definido con cutoff y resonancia.
3. La matriz M01–M15 tiene resultados registrados y los fallos o bloqueos se explican.
4. La interfaz identifica claramente la simulación, los valores desconocidos, solicitados y confirmados por lectura simulada.
5. El repositorio incluye instrucciones reproducibles del entorno y las limitaciones reales de la entrega.
6. No se representa como validado en hardware ningún comportamiento que solo se haya probado en memoria.

Un resultado blocked o inconclusive no se transforma en passed. Si una limitación impide satisfacer el recorrido, se registra y se resuelve o se replantea expresamente el alcance.

## 11. Decisiones para la implementación

Versión y plataforma iniciales de Lazarus/FPC, forma concreta de alojar vistas, diseño de la interfaz de conflicto, mecanismo de barrera de suscripción y herramienta de ejecución de pruebas. Esas decisiones deberán reflejar el proyecto real y las pruebas, sin convertir este borrador en una implementación prescriptiva de clases.
