# Entorno de pruebas MIDI, simulador y captura · Diseño

[Formato de trazas y escenarios](formato-trazas-escenarios-midi.md) · [Primer prototipo TVF simulado](primer-prototipo-tvf-simulado.md) · [Plan de validación](pruebas-trazas-sysex.md) · [Vectores y trazas sintéticas](trazas-sysex-d110-jv2080.md) · [Transacciones SysEx](transacciones-sysex-d110-jv2080.md) · [Plantilla de ejecución y trazas](plantilla-laboratorio-midi.md)

Este documento describe cómo preparar un laboratorio futuro para el D-110 y el JV-2080. No selecciona ni instala un backend o controlador MIDI. No presupone la existencia de simulador, puertos virtuales, arnés, capturas ni equipos conectados. Los dos perfiles y sus dudas permanecen en los descriptores y documentos existentes.

## 1. Objetivo y límites

Queremos observar qué hace el futuro sistema ante tramas válidas, fragmentos, errores, desconexiones y respuestas tardías, y comparar esa observación con el plan de pruebas. Cada configuración responde a una pregunta distinta.

| Entorno | Ruta de prueba | Verifica | No demuestra |
|---|---|---|---|
| Aislado | Sistema bajo prueba y simulador unidos en memoria | Reglas de transacción, decisiones y eventos con reloj controlado | Backend, sistema operativo ni hardware |
| Puertos virtuales | Sistema y simulador conectados por rutas virtuales del backend | Integración con API, enrutamiento y eventos observables | Temporización de cable ni comportamiento del instrumento |
| Hardware de lectura | Sistema conectado a una unidad identificada | Respuesta y tiempos observados en esa configuración | Escritura, persistencia o equivalencia con otras unidades |
| Hardware de escritura | Área y operación verificadas, copia y restauración preparadas | Efecto observado y relectura para la prueba concreta | Comportamiento general o persistencia no comprobada |

SUT significa sistema bajo prueba. En las fases iniciales puede ser un componente de protocolo independiente de la aplicación gráfica. La interfaz LCL, cuando exista, se prueba aparte y después integrada. El simulador es un doble de pruebas. Su conformidad con un guion no confirma que la unidad física responda igual.

## 2. Componentes lógicos

| Componente | Responsabilidad |
|---|---|
| Orquestador de ensayo | Seleccionar caso, configuración, cronología y criterios. Iniciar y detener la ejecución |
| SUT | Consumir descriptores, gestionar una transacción y exponer sus eventos y estados |
| Reloj y planificador de prueba | Controlar el orden de eventos y los plazos del ensayo aislado |
| Simulador | Recibir la salida del SUT e inyectar los estímulos previstos, sin inventar confirmaciones |
| Adaptador de transporte | Entregar mensajes al medio elegido y reportar lo que el backend realmente permite observar |
| Registro del SUT | Reflejar solicitudes, decisiones, estados, errores y atribución interna |
| Observador de tráfico | Capturar bytes o mensajes desde el punto de observación disponible |
| Comparador | Contrastar eventos, estado y metadatos con el caso y producir resultado |
| Informe de ejecución | Conservar el entorno, el resultado y las limitaciones de la evidencia |

Son responsabilidades de diseño. Pueden agruparse o separarse en la futura implementación. El observador debe indicar si obtiene datos antes de la API, al recibir el otro extremo virtual, desde un monitor externo o desde un analizador físico. No se califica como captura del cable un registro del SUT.

## 3. Topologías

### 3.1 Entorno aislado

```mermaid
flowchart LR
    O["Orquestador y reloj"] --> S["Sistema bajo prueba"]
    S --> M["Simulador"]
    M --> S
    S --> R["Registro"]
    M --> R
    R --> C["Comparador"]
```

El reloj virtual permite avanzar hasta un timeout y decidir exactamente cuándo llega una trama. Se controlan orden, fragmentos y errores. El sistema bajo prueba y el simulador pueden registrar el mismo evento desde perspectivas diferentes. El comparador conserva ambas perspectivas.

La ruta de pruebas en memoria debe ser un medio seleccionado explícitamente. No puede abrir ni usar puertos físicos como alternativa automática si falta el simulador. Los datos del instrumento simulado se definen en la configuración del caso. La ejecución aislada es determinista cuando el caso fija reloj, orden y respuestas.

### 3.2 Puertos virtuales

```mermaid
flowchart LR
    S["Sistema bajo prueba"] --> A["Ruta virtual A"]
    A --> M["Simulador"]
    M --> B["Ruta virtual B"]
    B --> S
```

A representa la ruta de salida del SUT a la entrada del simulador. B representa la salida del simulador hacia la entrada del SUT. La herramienta o backend concretos pueden usar otra nomenclatura, crear extremos adicionales o no permitir varias aperturas. El mapa de conexiones debe describir los extremos reales de entrada y salida de cada lado.

El registro identifica puertos por los ids que proporcione el backend y conserva también sus nombres visibles. No se emparejan automáticamente por similitud de nombre. Se documenta si se comparte una apertura o si hace falta una función de monitorización del backend. El observador es pasivo respecto a la ruta de prueba y no reenvía mensajes. Si no puede observar sin alterar o competir por el puerto, se declara la limitación y se usa otro punto de captura.

Antes de cada ejecución, verificar de forma explícita que A y B no desembocan en un puerto físico y que no existe un lazo de realimentación. El aislamiento se establece según las capacidades reales del backend; el nombre «virtual» no es prueba por sí solo. Si la topología no se puede comprobar, la prueba de inyección queda bloqueada.

### 3.3 Instrumento físico

En una prueba de lectura se conecta la salida del sistema a MIDI IN del instrumento y MIDI OUT del instrumento a la entrada del sistema, directamente o mediante la interfaz que se vaya a documentar. Para recibir una respuesta hacen falta ambas direcciones. Deben registrarse interfaz, puertos, cables, THRU, fusiones y otros receptores posibles.

Un monitor interpuesto solo se utiliza si su forma de conexión y comportamiento se conocen. Un dispositivo conectado a la salida compartida puede recibir una petición o escritura aunque no sea la unidad seleccionada. No se presupone que una vista o un puerto lógico aíslen el tráfico físico.

## 4. Fases de preparación

1. **Inventario local.** Registrar sistema operativo y versión, versión de Lazarus/FPC cuando sea relevante, interfaz física y backend disponibles. Identificar qué puertos aparecen como entrada y salida, sin suponer que un mismo nombre los empareja.
2. **Selección del medio.** Elegir aislado, virtual o físico para la ejecución. Identificar al SUT y al simulador o equipo. La decisión del backend y herramienta de puertos virtuales sigue pendiente.
3. **Configuración de ruta.** Definir extremos de cada dirección, id de sesión, perfiles y revisiones, datos de dispositivo, canales aplicables y dominio de colisión conocido. Documentar lo que todavía se desconoce.
4. **Comprobación de aislamiento.** Para simulación verificar que la ruta termina en el simulador y no en un puerto físico, con atención a conexiones persistentes y THRU. Para hardware, identificar todos los receptores posibles.
5. **Capacidades de captura.** Determinar qué punto puede observar mensajes, bytes o solo aceptación de API. Confirmar si el backend conserva SysEx completo, fragmentos y eventos intercalados.
6. **Prueba de sanidad de ruta.** Con el simulador, enviar estímulos de prueba acordes a ese medio y comprobar que la salida llega al destinatario previsto y el retorno a la entrada correcta. El monitor no retransmite. Registrar lo observado.
7. **Fijar escenario y reloj.** Elegir caso, perfil, vectores, estados iniciales, plazos locales y punto de observación. En aislado fijar los eventos de forma reproducible. En puertos o hardware registrar reloj y su resolución real.
8. **Ejecutar y comparar.** Conservar entrada, salida, decisiones de atribución, estados y errores. Comparar por contenido y causalidad, con tolerancias solo cuando el caso las declare.
9. **Cerrar y archivar.** Cerrar recursos de ensayo, conservar resultados y resumir limitaciones. El contenido privado permanece local salvo decisión del usuario.

Cada fase puede marcarse como blocked si falta una capacidad. Una precondición ausente no se registra como fallo del dispositivo.

## 5. Contrato del simulador

El simulador tiene dos funciones diferenciadas, seleccionadas por caso.

- **Guion de estímulos.** Entrega exactamente las tramas o eventos previstos en el orden o momento controlados. Permite generar mensajes incompatibles con un dispositivo real para probar errores. Debe marcarse expresamente como inyección sintética.
- **Modelo de comportamiento.** Responde a ciertas entradas según un perfil de simulación versionado. Su comportamiento se limita a las reglas y datos declarados. Las partes no respaldadas por el manual se identifican como supuestos del doble.

El simulador no se presenta como emulación completa de un Roland. Sus capacidades, fragmentación, límites y temporización son parámetros del ensayo, no afirmaciones sobre la unidad física. Un caso puede exigir que no se envíe ninguna respuesta, que se responda una vez o que llegue una trama tardía compatible con dos solicitudes. No genera ACK ni confirmaciones no previstas.

### Entradas configurables

| Grupo | Datos de configuración |
|---|---|
| Perfil | D-110 unidireccional, D-110 handshake soportado por el caso o JV-2080 unidireccional |
| Identidad sintética | Fabricante, modelo y DEV del vector. Unidad de ensayo diferenciada de una unidad física |
| Memoria sintética | Pares de direcciones y bytes iniciales que el caso necesita. Ausencia explícita para direcciones no definidas |
| Guion temporal | Orden, tiempos relativos o hitos del reloj, timeout local y relación causal entre eventos |
| Respuestas | Bytes y fragmentos exactos o regla explícita. Duplicados y orden fijados por caso |
| Fallos | Checksum, cabecera, comando, tamaño, dirección, truncamiento, silencio, rechazo y desconexión |
| Ambigüedad | Una o varias unidades simuladas, entradas fusionadas, posibles fuentes y cambios de contexto |
| Resultado esperado | Eventos y estados observables, cobertura, atribución, diagnóstico y efectos prohibidos |

Los datos de prueba definen un rango accesible solo cuando se quiera simularlo. La aritmética base 128 puede probarse sobre un rango artificial sin afirmar que el área exista en el dispositivo.

### Salidas observables

El simulador registra lo recibido y lo inyectado. El SUT expone, al menos, mensaje solicitado, aceptación o fallo reportado por el medio, candidatos de atribución, estado de transacción, cobertura de lectura, estado del valor y diagnósticos. El comparador puede comprobar que no se emitieron mensajes adicionales o que una lectura entrante no generó un envío de vuelta.

El historial conserva el último valor confirmado, lo observado y lo solicitado como dimensiones independientes. El id local de una operación permite encontrar su registro, pero no se introduce en la trama ni decide por sí solo la atribución.

## 6. Perfiles de ensayo por modelo

| Perfil de ensayo | Fuente y alcance | Primera prueba propuesta |
|---|---|---|
| D-110 RQ1/DT1 | Modelo 16 hex, dirección y tamaño de tres bytes. Condiciones de canal básico o Unit # según área | T01, una lectura de cutoff con respuesta sintética D-DT50 |
| D-110 handshake | Comandos WSD, RQD, DAT, ACK, EOD, ERR y RJC en las secuencias documentadas | T11, editor como receptor mediante RQD, DAT, ACK y cierre EOD/ACK |
| JV-2080 RQ1/DT1 | Modelo 6A hex, dirección y tamaño de cuatro bytes. Condiciones de Rx.Sys.Excl y modo | T02, una lectura de cutoff con respuesta sintética J-DT50 |

El modo de prueba puede inyectar respuestas imposibles para comprobar el SUT, pero debe distinguirlas del comportamiento documentado. La escritura handshake desde el editor al D-110, el alcance exacto del límite de 256 bytes de la guía y las áreas dudosas siguen pendientes. GS Scale Tune del JV-2080 tiene un perfil distinto y no forma parte del primer conjunto de hardware.

El límite JV-2080 de hasta 128 bytes de datos en cada DT1 y la temporización documentada se aplican al planificador de ese perfil. El intervalo unidireccional del D-110 se trata según su guía. Una cola de backend que acepta datos en búfer no demuestra por sí sola el intervalo físico.

## 7. Casos mínimos del simulador

Los identificadores corresponden a los documentos de prueba existentes.

| Grupo | Casos mínimos | Qué debe poder provocar el entorno |
|---|---|---|
| Sanidad | T01, T02 | Recepción y respuesta sintéticas con contexto conocido |
| Integridad | T03, T04, T05 | Checksum incorrecto, modelo o DEV diferente, falta de F7 y tiempo real intercalado cuando el medio lo exponga |
| Cobertura | T06, T07 | Fragmentos, huecos, duplicado, conflicto y acarreo base 128 |
| Escritura | T08, T09, T10 | Envío sin confirmación, relectura que coincide o difiere y pérdida tras entrega parcial |
| Handshake D-110 | T11–T14 | DAT, ACK, EOD, RJC, trama inválida y fallo de ACK final |
| Tiempo y atribución | T15–T18, L01–L10 | Timeout, respuesta tardía, cambio de foco o selección y unidades indistinguibles |
| Recursos | A08, A09, A14 | Cierre de vista, entrega tardía y desconexión de ruta |

La prueba T16 se representa con dos solicitudes idénticas A y B y una respuesta compatible con ambas. El orquestador conoce qué estímulo decidió inyectar, pero el SUT solo recibe los campos disponibles en MIDI. El comparador verifica que el SUT no use la información privada del guion ni el id local de operación como si hubieran viajado en el mensaje. Si la política mantiene B en espera tras el timeout, esa alternativa también satisface la prueba siempre que no confirme B con la trama tardía.

Los casos H03 y H04 del plan requieren que se acuerde y verifique una política de fase y reintentos. Hasta entonces el entorno puede probar la detección y la ausencia de ACK de éxito; la respuesta automática de recuperación queda blocked si no existe política válida.

## 8. Relojes, colas y concurrencia

En memoria, el reloj controlado distingue cuándo una operación entra en cola, cuándo se entrega al transporte simulado, cuándo se acepta y cuándo llega un estímulo. El simulador puede inyectar timeout antes o después de una respuesta sin depender de esperas reales.

En un backend real se usan marcas monotónicas donde estén disponibles. Se documentan resolución, origen y punto de medida. La aceptación de una llamada, la recepción en el otro extremo virtual y la señal en el cable son eventos diferentes. No se comparan marcas de fuentes sin sincronización o incertidumbre conocida.

Las pruebas de cola cubren orden de llegada, integridad de mensajes completos, exclusiones de transacción, conservación del contexto, cierre y resultados inciertos tras entrega parcial. La combinación de cambios de slider solo puede probarse cuando exista una política explícita y los mensajes sean reemplazables, pendientes de entrega y equivalentes en destino e intención. Nunca se presupone que un mensaje aceptado por el backend pueda retirarse.

Para respuestas tardías, una ventana de drenaje puede ser un dato configurable de ensayo. No demuestra que una respuesta compatible sea nueva. Después de cerrar y reabrir un puerto, una generación local ayuda a descartar callbacks internos obsoletos, pero no identifica por sí sola bytes externos tardíos.

## 9. Captura y comparación

Se proponen tres flujos de evidencia con identidades distintas.

| Flujo | Ejemplos | Alcance |
|---|---|---|
| Eventos del SUT | Operación creada, binding elegido, mensaje preparado, estado y atribución | Decisiones internas, si se registran |
| Tráfico observado | Mensajes en el extremo virtual, monitor externo o analizador físico | Lo que el punto de observación efectivamente ve |
| Eventos del entorno | Inyección del simulador, timeout, desconexión, cambio de foco | Causalidad y configuración de la prueba |

El informe enlaza los flujos mediante ids locales y secuencia, sin suponer que esos ids aparecen en la trama MIDI. Cada evento registra origen, secuencia, reloj, dirección, ruta y datos disponibles. La comparación debe evaluar tanto lo que ocurre como lo que no debe ocurrir. Por ejemplo, ausencia de un segundo envío, ausencia de valor confirmado y conservación de un conflicto.

Las capturas completas son preferibles cuando estén disponibles. Si el backend elimina delimitadores, reconstruye SysEx, no expone mensajes de tiempo real o limita la longitud, se registran esas transformaciones. Una captura parcial no se trata como prueba de bytes crudos de cable.

Se recomienda registrar los bytes exactos y el checksum calculado en el informe. El cálculo almacenado es una interpretación local. Los bytes originales se preservan sin reparación. No publicar volcados completos, nombres privados de puertos o backups sin una revisión del usuario.

## 10. Criterios de disponibilidad y aceptación

| Situación | Resultado |
|---|---|
| Caso ejecutado y todas las observaciones exigidas coinciden | Passed para ese nivel y configuración |
| Un evento o estado contradice la expectativa | Failed |
| Falta backend, simulador, ruta, política o condición necesaria | Blocked |
| Se ejecuta pero faltan datos para decidir | Inconclusive |
| No se ha ejecutado | Not-run |

Antes de avanzar desde aislado a puertos virtuales deben existir resultados de los casos seleccionados y un mapa de ruta comprobable. Antes de pasar a un instrumento se requiere identificar equipo, configuración y topología. Una prueba de lectura no autoriza ni valida una escritura. Las pruebas físicas de escritura se planifican después, con área y operación verificadas, copia y restauración apropiadas, y un método de relectura cuando exista.

## 11. Datos y conservación

Los descriptores, los planes y los vectores sintéticos pueden estar en el repositorio. La configuración de puertos personales, capturas físicas, volcados y backups pertenecen al entorno local o a una ubicación que el usuario elija. Se asocian a un id de ejecución y hashes o revisiones de los documentos de prueba cuando sea posible.

Una copia de prueba del estado y su procedimiento de restauración deben verificarse antes de un ensayo físico que pueda modificar el instrumento. El plan de retención, limpieza y eventual publicación de capturas se decidirá cuando existan datos reales. No se incorporan archivos privados al repositorio por defecto.

## 12. Decisiones abiertas

Backend MIDI y sistema operativo objetivo de la primera prueba, mecanismo disponible de puertos virtuales, formato final de traza, precisión y sincronización de relojes, límites de buffer y mensajes, política de reconexión, configuración del simulador y presentación del informe. También siguen pendientes las comprobaciones físicas de perfiles, handshake y atribución. No se ha creado ni ejecutado el laboratorio.
