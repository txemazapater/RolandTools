# Formatos de traza y escenarios del simulador MIDI · Propuesta 0.1

[Entorno de pruebas](entorno-laboratorio-midi.md) · [Plan de validación](pruebas-trazas-sysex.md) · [Trazas sintéticas](trazas-sysex-d110-jv2080.md) · [Ejemplos declarativos](../../tests/design/simulator/scenarios.example.json)

Esta propuesta define documentos de datos para una implementación futura. Los ejemplos son sintéticos y no ejecutables hoy. No sustituyen a los descriptores de los instrumentos, ni modifican la aplicación, ni afirman que un modelo simulado reproduzca el hardware.

## 1. Documentos y separación

| Documento | Unidad | Finalidad |
|---|---|---|
| Manifiesto de ejecución | Un JSON por ejecución | Versiones, configuración, relojes, rutas, fuentes y resultados |
| Flujo de eventos | JSON Lines, un objeto JSON por línea | Registro ordenado de eventos de cada productor |
| Catálogo de escenarios | Un JSON | Datos iniciales, vectores, pasos y expectativas de pruebas sintéticas |
| Informe | Documento asociado | Resumen legible y referencias a la evidencia |

El contenido de los cuatro es independiente del mecanismo elegido para almacenarlo. Los archivos de ejemplo del repositorio son datos sintéticos. Los manifiestos, trazas de ejecución, volcados y backups de usuarios permanecen locales o en una ubicación elegida por ellos.

Los datos internos que explican por qué el simulador genera una respuesta son privados del orquestador. El SUT ve únicamente la entrada del transporte y metadatos que el backend realmente ofrece. El comparador puede conocer el guion completo para juzgar el resultado. Una anotación de origen del guion nunca se inyecta como un campo del mensaje MIDI.

## 2. Convenciones comunes

- Codificación UTF-8. Identificadores textuales estables y únicos en su ámbito.
- Versiones de formato con major y minor enteros. Una versión desconocida o una característica requerida no admitida se comunica como incompatible. No se evalúa el caso como aprobado.
- Los nombres y valores enumerados distinguen mayúsculas y minúsculas. Los campos obligatorios y los significados de null se indican en este documento.
- Las cantidades de reloj de los ejemplos son enteros en milisegundos. Una captura real puede declarar otra unidad y resolución. Las marcas son números enteros sin redondeo implícito.
- Un byte se representa con dos dígitos hexadecimales en mayúsculas. En hex-spaced, los bytes se separan por un espacio y conservan el orden observado. Una cadena vacía indica cero bytes, no un dato desconocido.
- Un campo ausente indica que no se ha proporcionado. null se usa cuando se conoce el campo pero su valor no puede determinarse. OFF, cero, vacío y desconocido no son equivalentes.
- Un id de sesión, operación, puerto, escenario o vista es local al ámbito declarado. No se asume que esté en la trama MIDI.
- Los datos físicos sin sanitizar pueden contener información del usuario. Los ejemplos compartidos deben ser sintéticos o revisados antes de publicarse.

La gramática es una especificación de diseño. Todavía no hay esquema ejecutable ni lector implementado.

## 3. Manifiesto de ejecución

El manifiesto identifica la ejecución y las referencias a sus flujos. No necesita incluir los bytes de todos los eventos. Sus campos propuestos son:

| Campo | Obligatorio | Significado |
|---|---|---|
| format y version | Sí | Identidad rolandtools.trace-manifest y versión de formato |
| runId | Sí | Id único de ejecución |
| status | Sí | planned, running, completed, aborted o incomplete |
| evidenceKind | Sí | synthetic, virtual-port o physical |
| startedUtc y endedUtc | Solo cuando se conocen | Instantes UTC expresados en ISO 8601. Una ejecución planificada puede omitirlos |
| scenario | Para ensayos de escenario | Archivo o id, revisión y hash cuando estén disponibles |
| environment | Sí | Nivel, sistema, backend, dispositivo o simulador según corresponda |
| sources | Sí | Productores independientes de eventos y su tipo |
| clocks | Sí | Identificador, unidad, resolución y punto de medida de cada reloj |
| routes | Sí | Alias e identidades de entrada y salida conocidas, sin presuponer topología |
| streams | Sí | Ubicación local o relativa de cada JSONL y productor |
| result | Al cerrar o abortar | Estado passed, failed, blocked, inconclusive o not-run, con limitaciones |
| privacy | Sí | Clasificación y política de revisión antes de compartir |

El campo status de ejecución no es el resultado del caso. Una ejecución completed puede contener casos failed o inconclusive. Si una ejecución se interrumpe antes de producir cierre fiable, se registra incomplete o aborted con lo que se conozca. Un fallo del entorno no debe ocultarse tras una ausencia silenciosa de archivo.

No se deduce un emparejamiento de puertos por sus nombres. Un alias privado puede reemplazar un nombre de puerto real en una copia compartida, conservando una tabla local de correspondencias si el usuario la necesita. Si hay anonimización debe registrarse y el archivo compartido no puede declararse una captura cruda idéntica al original.

## 4. Evento de traza JSONL

Cada línea es un evento JSON autocontenido. Los campos propuestos:

| Campo | Obligatorio | Significado |
|---|---|---|
| eventVersion | Sí | Versión mayor y menor del evento |
| runId | Sí | Referencia al manifiesto |
| streamId y sourceSeq | Sí | Productor y contador entero estrictamente creciente dentro de ese flujo |
| eventId | Sí | Identificador único en la ejecución |
| kind | Sí | Tipo reconocido de evento |
| clockId y tick | Sí para eventos cronometrados | Reloj declarado y marca monotónica en su unidad |
| timeUtc | Opcional | Fecha de pared con su incertidumbre cuando se conozca |
| point | Sí | Punto de observación, por ejemplo sut-prepared, backend-accepted o simulator-input |
| direction | Según evento | tx, rx o internal desde el punto de vista del SUT |
| routeId y routeGeneration | Según evento | Ruta y generación local. Pueden omitirse en eventos sin ruta |
| sessionId y operationId | Solo si se conocen localmente | Correlación interna. Nunca se tratan como bytes recibidos |
| contextVersion | Solo si procede | Versión local del contexto congelado |
| midi | Para eventos MIDI observados | Encoding, bytes exactos y condición de integridad |
| classification | Opcional | Resultado del análisis, candidatos, atributos y causa documentada |
| state | Para eventos de estado | Estado anterior, nuevo y valor cuando proceda |
| evidence | Opcional | Referencia a origen, perfil o incertidumbre |
| causedBy | Opcional | Lista de eventId conocidos como causas, no inferida solo por cercanía temporal |

Los productores pueden registrar el mismo mensaje en puntos diferentes. Cada observación conserva su propio id. Una asociación causal debe expresar de dónde se conoce. Si no puede establecerse, causedBy se omite. Los registros no deben duplicarse como si fueran dos mensajes físicos por compartir bytes.

### Tipos de evento iniciales

| kind | Datos adicionales esperados |
|---|---|
| run-start, run-end | Estado de ejecución y resultado disponible |
| intent | Intención, sesión, instancia y contexto |
| midi-prepared | Bytes que el SUT planea entregar |
| backend-accepted, backend-error | Alcance que el backend reporta y garantía conocida |
| midi-observed | Bytes o mensaje recibido en un punto de observación |
| parse-result | Resultado y razón, checksum calculado solo como análisis |
| attribution | Candidatos y conclusión, incluida ambigüedad |
| state-change | Cambio de estado de transacción o valor con contexto |
| clock-advance | Reloj virtual y avance solicitado, solo en simulación |
| timeout | Operación, política de plazo local y marca del vencimiento |
| context-change | Ámbito, versión anterior y nueva |
| disconnect, reconnect | Ruta y generación local |
| assertion | Id de expectativa, resultado y evidencia |
| diagnostic | Código, gravedad y descripción |

El catálogo puede ampliarse por versión. Un consumidor no puede ignorar un tipo o campo requerido que afecte al sentido de una prueba oculte una ambigüedad. Los mensajes de tiempo real se registran como eventos o bytes según lo que entregue el punto de observación. Un flujo que solo recibe SysEx reconstruido no se presenta como captura completa de cable.

### Orden y relojes

sourceSeq establece orden dentro de cada streamId. Un tick monotónico se compara solo con otros del mismo clockId. Dos relojes distintos requieren un método de sincronización, referencia y error conocido para comparar tiempos. timeUtc puede ayudar a correlacionar fuentes, pero no sustituye al reloj monotónico.

En un reloj virtual los eventos simultáneos se ordenan con sourceSeq y relaciones causales explícitas. El manifiesto declara la política de resolución de empates del orquestador. No se inventa un orden causal entre fuentes solo porque las marcas coincidan. El alcance temporal de la ejecución y cualquier pérdida de eventos se indican en el informe.

### Resultado de validación y atribución

La integridad se registra separada de la atribución. Una trama puede tener checksum válido y seguir siendo ambigua. El campo classification puede contener checksum valid, invalid o unknown; candidates como lista de ids locales; attribution unique, ambiguous, none o unknown; y un motivo verificable. Una lectura solo se marca confirmada para una instancia si la operación, el perfil y las evidencias lo permiten.

## 5. Contrato del catálogo de escenarios

El ejemplo [scenarios.example.json](../../tests/design/simulator/scenarios.example.json) usa estos campos:

| Campo | Significado |
|---|---|
| format, version y status | Identidad rolandtools.simulator-scenarios, versión y estado design-only |
| timeUnit | Unidad del reloj virtual del catálogo |
| conventions | Reglas de causalidad, privacidad del guion, reloj, cierre y límites |
| fixtures | Vectores identificados con encoding, bytes, origen y estado de integridad |
| scenarios | Casos con identidad, referencias, modelo, perfil, precondiciones y pasos |

Una fixture solo es un vector. validity syntactically-constructed indica cómo se preparó; no certifica que un instrumento físico la emita o acepte. checksum-intentionally-invalid identifica una corrupción deliberada. Otros campos semánticos o físicos se validan según el caso y el perfil.

Cada scenario define id único, references a los casos del plan, model, profile, mode, preconditions y steps. El modo scripted entrega estímulos explícitos; el futuro modo de comportamiento basado en reglas requerirá una versión propia y evidencia de cada regla. El archivo actual solo ejemplifica scripted.

## 6. Pasos y programación

Cada paso tiene id único dentro de su escenario. after apunta a un paso anterior de ese mismo escenario. El primer paso no requiere after. Las referencias inexistentes, ciclos, ids duplicados o dependencias hacia pasos posteriores son errores de validación.

| kind | Campos del ejemplo | Efecto del orquestador |
|---|---|---|
| sut_intent | session, intent, parameter, binding, operationAlias | Solicita una intención al SUT mediante su interfaz de prueba |
| expect_tx | after, fixture, point, match, withinMs | Espera una salida observada en ese punto y compara los bytes |
| inject_rx | after, fixture, point | Entrega los bytes al punto indicado |
| advance_clock | after, milliseconds | Avanza el reloj virtual relativo al instante actual |
| assert | after, assertion y argumentos de expectativa | Comprueba estado y eventos observables en el punto de control |

Las referencias parameter abreviadas de los ejemplos son alias de intención del guion, no ids canónicos. El adaptador de prueba debe resolver cutoff al parámetro exacto correspondiente al binding y registrar esa resolución antes de comenzar. El catálogo no cambia el descriptor ni el binding de producción.

Cada paso ocurre cuando se ha completado su after y se han procesado los eventos debidos en el instante actual hasta la condición de reposo definida en conventions. Si no se alcanza reposo dentro del presupuesto del ejecutor, el resultado es inconclusive, no passed. Una espera expect_tx observa el punto declarado durante withinMs virtuales desde su predecesor; el ejecutor puede avanzar el reloj hasta el primer evento debido o el límite, registrando ese avance. El tiempo de espera del ejemplo es una elección de prueba y no una especificación de Roland.

advance_clock avanza desde el instante virtual actual una vez completado su predecesor y procesado el trabajo debido. En los casos proporcionados, timeoutMs es 1000 y la aceptación del backend simulado es inmediata en el instante de la intención. Esos valores son datos de ensayo. No se aplican a hardware.

Después de la última aserción se avanza observationHorizonMs, procesando eventos debidos. Las ausencias comprobadas solo cubren hasta ese límite. La ejecución se cierra explícitamente y no afirma que no pueda llegar ningún evento después. Las trazas tardías posteriores se pueden conservar en otro caso diseñado para ello.

### Información privada de origen

En un inject_rx, privateOrigin y visibility orchestrator-only son metadatos para el informe del simulador y el comparador. No se envían al SUT, no se adjuntan al mensaje MIDI y no se usan para demostrar que el SUT conocía el origen. Si se publican junto a los eventos observables, deben quedar identificados como información privada del guion.

## 7. Aserciones propuestas

Las aserciones se evalúan respecto al estado observable del SUT y al historial hasta el punto de control, tras procesar los eventos debidos.

| assertion | Requisito |
|---|---|
| read-confirmed | La lectura de la operación indicada se completa y el valor aparece en su contexto original con evidencia suficiente |
| checksum-rejected | El estímulo se reconoce inválido y no sustituye el valor previamente confirmado |
| read-incomplete | La lectura no está completa al vencer el plazo. priorConfirmed se conserva. noImplicitRetry exige ausencia de reintento hasta el horizonte de observación |
| handshake-local-complete | Secuencia y cobertura completas en el nivel observable. No afirma entrega física del ACK |
| operation-rejected | La operación se registra como rechazada; cause unknown no inventa causa del dispositivo |
| timeout | Se alcanza el timeout local de la operación indicada |
| not-confirmed | La operación no queda confirmada en el punto de control ni hasta el horizonte del caso |
| operation-held | La operación indicada permanece en espera antes de la inyección tardía; no implica que deba mantenerse indefinidamente |

Estas aserciones no autorizan un estado de producción. Si el SUT no expone un estado o evidencia necesaria, el caso es inconclusive o blocked según la causa, no passed. Un fallo de fixture o de topología se informa por separado del fallo del SUT.

## 8. Ejemplos suministrados

| Escenario | Modelo | Propósito |
|---|---|---|
| D-01-read-valid | D-110 | Lectura RQ1/DT1 de un byte con contexto sintético |
| J-01-read-valid | JV-2080 | Lectura RQ1/DT1 de un byte |
| D-02-bad-checksum | D-110 | Rechazo de trama corrupta y timeout sin sustitución del último confirmado |
| D-03-rqd-success | D-110 | Secuencia RQD, DAT, ACK, EOD y ACK final |
| D-04-rqd-reject | D-110 | RQD seguido de RJC sin inventar causa |
| J-02-ambiguous-late | JV-2080 | Rama en que B se transmite tras timeout y llega una respuesta indistinguible |
| J-03-held-after-timeout | JV-2080 | Rama alternativa que mantiene B en espera y recibe una trama tardía |
| J-04-wrong-device | JV-2080 | Una trama válida con DEV distinto no confirma la lectura |

D-03 y D-04 usan un binding sintético test-only derivado de D1 para describir la variante RQD. No modifican D1 ni habilitan handshake en producción. La existencia de la secuencia en el manual no sustituye la validación del perfil y de su implementación. La escritura handshake iniciada por el editor hacia el D-110 sigue pendiente.

Los errores de trama incompleta, mensajes intercalados, fragmentación, respuestas fuera de rango, desconexión, ACK duplicado, pérdida de ACK final y colisiones entre unidades permanecen especificados en el plan y las trazas. Todavía no todos tienen una entrada serializada en este primer catálogo.

## 9. Ejemplo de traza y manifiesto

[Manifiesto ilustrativo](../../tests/design/simulator/trace.example.manifest.json) · [Eventos JSONL ilustrativos](../../tests/design/simulator/trace.example.jsonl).

Los archivos muestran una ejecución ficticia de D-01. Sus marcas virtuales, puertos y resultados no proceden de una prueba. El flujo muestra intención, preparación, aceptación simulada, observación en la entrada del simulador, respuesta inyectada, atribución y cambio de estado. El ejemplo no prueba por sí mismo la corrección del SUT.

Un manifiesto puede apuntar a varios flujos, uno por productor, para no mezclar relojes u ocultar el origen. El ejemplo agrupa eventos en un único flujo de orquestación virtual y declara explícitamente el punto de observación de cada evento. Un registro real debe recoger sus propios productores y relojes.

## 10. Criterios de validación del formato

1. Rechazar JSON inválido, versiones major no admitidas, campos obligatorios ausentes y tipos incorrectos.
2. Exigir ids únicos en los ámbitos indicados. Resolver fixtures, operaciones, perfiles y dependencias de pasos antes de ejecutar.
3. Rechazar hex mal formado, bytes fuera de rango y una fixture con comprobación aplicable y declarada válida cuyo checksum falle. Aceptar un checksum deliberadamente incorrecto solo si está marcado y el caso de error lo espera.
4. Verificar los relojes, unidades, sourceSeq y referencias de flujo. No inferir causalidad entre relojes.
5. Validar escenarios contra el perfil y las capacidades del entorno. Un override de prueba debe identificarse y nunca mutar el descriptor de producción.
6. Bloquear la inyección si la ruta simulada o virtual no puede identificarse y aislarse según el plan. Nunca cambiar a puerto físico como fallback.
7. No entregar privateOrigin al SUT. Comprobar que una trama tardía compatible no confirma B mediante el id local.
8. Una aserción de ausencia declara punto de observación y horizonte finito. No presenta una ausencia posterior como hecho.
9. Si la ejecución se interrumpe, preservar los eventos capturados y el resultado incomplete o aborted cuando pueda registrarse. No fabricar un run-end.
10. Mantener la evidencia cruda o señalar su ausencia y transformaciones. Una copia sanitizada declara cambios y conserva su procedencia sin publicar datos privados.
11. La revisión de formato, escenarios y fixtures se registra con hash o revisión de Git en el manifiesto cuando se ejecute. Cambios en un vector no reescriben los resultados históricos.

## 11. Pendientes

Formalizar el esquema y compatibilidad de versiones, decidir si los datos de fixtures se almacenan en un archivo compartido, diseñar una gramática para un modelo de comportamiento, seleccionar backend y herramienta virtual, definir contratos de API del SUT y de capture, políticas de cierre y límites de memoria. El catálogo cubre ocho escenarios iniciales y no sustituye la matriz completa del plan. No hay resultados de ejecución ni validación física.
