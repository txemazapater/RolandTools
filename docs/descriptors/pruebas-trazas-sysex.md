# Validación SysEx · Plan de pruebas y trazas

[Entorno de pruebas MIDI](entorno-laboratorio-midi.md) · [Secuencias y recuperación](transacciones-sysex-d110-jv2080.md) · [Puertos, colas e identidad](puertos-colas-identidad-midi.md) · [Trazas sintéticas](trazas-sysex-d110-jv2080.md)

Este plan define pruebas futuras para el D-110 y el JV-2080. No constituye una implementación, una captura real ni una certificación. Las expectativas dependen de los perfiles, capacidades y dudas ya documentados. No se modifican descriptores ni se habilitan operaciones mediante este documento.

## 1. Qué se valida y dónde

| Nivel | Medio | Qué demuestra | Qué no demuestra |
|---|---|---|---|
| Diseño | Revisión de vectores y expectativas | Coherencia con fuentes y aritmética | Ejecución o comportamiento físico |
| Protocolo simulado | Emisor, receptor y reloj controlables | Codificación, validación, estado y recuperación ante estímulos construidos | Tiempos ni comportamiento de un equipo real |
| Backend y puertos virtuales | Pareja de puertos y registro externo cuando estén disponibles | Integración de API, colas y eventos observables | Entrega por cable ni respuesta de hardware |
| Instrumento físico, lectura | Ruta MIDI verificada y operación documentada | Comportamiento observado en esa configuración | Generalización a todas las unidades o firmware |
| Instrumento físico, escritura de prueba | Solo cuando la operación y el destino estén validados y exista plan de restauración | Cambio observado y relectura en ese ámbito | Persistencia o ausencia de efectos laterales no observados |
| Persistencia | Operación de guardado y comprobación propias | Lo que la prueba específica verifique | Que una escritura temporal sea persistente |

Los niveles son independientes. Una prueba simulada puede pasar aunque aún no exista un backend o una unidad física. Una lectura física parcial no valida la escritura. La comparación de un envío con lo que aceptó el backend no verifica el cable salvo que el sistema disponga de medición apropiada.

## 2. Convenciones de las trazas

Las trazas completas están en [trazas-sysex-d110-jv2080.md](trazas-sysex-d110-jv2080.md). Cada ejemplo declara si es un estímulo del simulador o una salida esperada del sistema bajo prueba. Los bytes se expresan en hexadecimal. DEV 10 hex es un valor de ensayo y no identifica una unidad real por sí mismo.

Los tiempos simbólicos T0, T1 y TX representan orden causal. Los hitos de timeout y desconexión son eventos inyectados. No se deduce una duración física de esas etiquetas ni se inventa el plazo del fabricante. Para pruebas de planificación debe usarse un reloj monotónico controlable y declarar el intervalo configurado.

Las direcciones, tamaños y datos se interpretan con las reglas de cada perfil. En las trazas de fragmentación se comprueba la cobertura en el ensamblador con rangos sintéticos. La aceptación de fragmentos concretos, orden o longitud por un instrumento físico requiere validación independiente.

## 3. Datos de una captura

Un registro de prueba conserva un identificador de ejecución y de caso, fecha UTC, versión del plan, resultado y evidencia. Cada evento incluye cuando esté disponible:

| Campo | Función |
|---|---|
| Secuencia y tiempo monotónico | Orden y diferencias dentro de la ejecución. Identificar unidad y resolución del reloj |
| Fecha UTC | Relacionar registros externos. No sustituye al reloj monotónico |
| Dirección y capa | Entrada o salida, estímulo, solicitud, aceptación de backend, bytes observados o evento de aplicación |
| Ruta | Puerto de entrada o salida, id del backend y generación de apertura |
| Sesión y operación | Identificadores locales y revisión de contexto. No aparecen en los mensajes del cable |
| Mensaje | Bytes completos o fragmentos, longitud, integridad, dirección y checksum cuando proceda |
| Atribución | Candidatos, criterio utilizado, resultado y razón de ambigüedad |
| Estado | Valores anterior confirmado, observado y solicitado, cobertura de lectura y estado de operación |
| Entorno | Descriptor y perfil con revisión o hash, plataforma, backend, topología y configuración pertinente |
| Fuentes temporales | Punto y método de medida, por ejemplo aceptación de API, monitor externo o captura física |

Las trazas deben conservar el orden real observado y distinguir marcas generadas por el simulador, el backend y un observador físico. Para comparar tiempos de fuentes diferentes se documenta la sincronización. Una captura sin bytes crudos o sin reloj adecuado puede servir como evidencia parcial. El mecanismo de extracción y almacenamiento definitivo queda pendiente.

Los nombres de puertos, rutas y sesiones de prueba pueden ser alias locales. Antes de compartir una captura se revisa si contiene nombres personales, datos de sonido u otra información que el usuario prefiera mantener privada. No se incluyen backups ni capturas reales en el repositorio sin decisión expresa.

## 4. Pruebas de estructura y checksum

1. Confirmar delimitadores, fabricante, modelo, DEV, comando y anchura de dirección para cada perfil.
2. Comprobar que los campos de dirección, tamaño, datos y checksum son bytes de siete bits cuando así corresponda.
3. En RQ1 y RQD, validar checksum sobre dirección y tamaño. En DT1 y DAT, sobre dirección y datos. ACK, EOD, ERR y RJC del handshake se tratan conforme a su estructura propia.
4. Probar suma múltiplo de 128, checksum cero, valores límite, acarreo de dirección base 128 y campos de tamaño con anchura incorrecta.
5. Corromper un byte o checksum y comprobar que la trama no actualiza un valor confirmado.
6. Inyectar fin ausente, trama incompleta, comandos inesperados y eventos de tiempo real intercalados, según lo que el backend exponga. Verificar límites de ensamblado y plazo definidos por la aplicación.

El analizador debe informar qué recibió realmente. Si el backend ya entrega mensajes reconstruidos y oculta bytes de tiempo real, esa prueba solo verifica el contrato del backend, no su manejo físico interno.

## 5. Matriz de lectura RQ1 y DT1

| ID | Escenario | Resultado esperado | Nivel inicial |
|---|---|---|---|
| R01 | RQ1 D-110 de un byte y DT1 válido | Lectura atribuida al contexto y byte recibido | Simulado |
| R02 | RQ1 JV-2080 de un byte y DT1 válido | Lectura atribuida con cabecera de cuatro bytes de dirección | Simulado |
| R03 | Varios DT1 que cubren el rango | Cobertura completa por direcciones y publicación cuando la atribución sea suficiente | Simulado |
| R04 | Falta un bloque o hay huecos | Lectura parcial, timeout según reloj controlado | Simulado |
| R05 | Duplicado idéntico | No suma cobertura dos veces | Simulado |
| R06 | Solapamiento con contenido distinto | Conflicto, conservar ambos y no confirmar lectura completa | Simulado |
| R07 | Dirección fuera de rango o DEV diferente | No atribuir ni sumar cobertura | Simulado |
| R08 | Respuesta válida sin solicitud | Observación o registro bruto según reglas. No crear confirmación de una petición inexistente | Simulado |
| R09 | Respuesta parcialmente coincidente y origen ambiguo | Mantener candidatos y dato bruto. Sin atribución arbitraria | Simulado |
| R10 | Foco cambia mientras se espera | La operación conserva sesión y contexto originales | Simulado |
| R11 | Parte, tono, patch o documento cambia mientras se espera | No aplicar el resultado a la nueva instancia. Conservar atribución anterior si puede demostrarse | Simulado |
| R12 | Solicitud documentada en una sola unidad física | Registrar respuesta o silencio con contexto y configuración | Hardware, lectura |
| R13 | JV-2080 en modo o ajuste que impide recepción SysEx | Si se conoce la condición falsa, la aplicación impide la acción. En prueba manual controlada, registrar comportamiento sin concluir que el silencio identifique la causa | Simulado y hardware cuando proceda |

R01–R11 verifican el diseño y la implementación futura con entradas controladas. Una respuesta compatible no se considera inequívoca simplemente por aparecer mientras existe una petición activa. Las pruebas deben representar la política de atribución y su evidencia.

## 6. Escritura DT1 y confirmación

| ID | Escenario | Resultado esperado | Nivel inicial |
|---|---|---|---|
| W01 | DT1 temporal entregado, sin lectura de retorno | Enviada sin confirmación disponible o pendiente de verificación, según política |
| W02 | DT1 seguido de RQ1 y respuesta atribuible con valor esperado | Confirmar valor leído en el área consultada, sin afirmar persistencia |
| W03 | Relectura válida con otro valor | Mostrar divergencia y conservar solicitud y valor leído |
| W04 | Backend falla antes de aceptar bytes | Error antes de enviar si el backend lo garantiza |
| W05 | Pérdida o error tras entrega parcial o de alcance desconocido | Resultado incierto. Conservar qué aceptó el backend y no afirmar qué recibió el instrumento |
| W06 | JV-2080, más de 128 bytes de datos en un DT1 planificado | Rechazar el plan o fragmentar antes del envío según perfil y áreas |
| W07 | Cambio de contexto durante escritura | El resultado conserva su instancia original |
| W08 | Acción persistente o de varios bloques interrumpida | No reintentar automáticamente ni declarar reversión |
| W09 | Partial Reserve D-110 | Validar grupo de nueve y suma antes del envío |
| W10 | Escritura y relectura sobre posición temporal autorizada | Comparar antes y después, con recuperación de estado planificada |

W01–W09 comienzan con simulación. W10 solo se plantea cuando el perfil, el área y los efectos estén verificados, con respaldo adecuado y una secuencia de restauración ensayada. No se ejecuta una grabación persistente ni Write Request como parte de una prueba de lectura.

## 7. Handshake D-110

Las pruebas de handshake son independientes del perfil RQ1/DT1. La lectura RQD iniciada por el editor y la recepción de un envío WSD iniciado por el D-110 tienen secuencias propias. La escritura handshake iniciada por el editor hacia el D-110 permanece sin habilitar hasta corroborar ese sentido. Las respuestas de control no llevan dirección ni id local y requieren atribución por ruta, identidad y fase.

| ID | Estímulo o condición | Resultado esperado |
|---|---|---|
| H01 | RQD, DAT válido, EOD | ACK por DAT y ACK final según secuencia |
| H02 | RQD seguido de RJC atribuible | Rechazada. No inventar la causa |
| H03 | DAT con checksum incorrecto | No aplicar bloque. Gestionar ERR o RJC solo si el mensaje es atribuible y la política está validada |
| H04 | ERR en fase de transmisión | La política puede repetir el mensaje anterior o finalizar con RJC según procedimiento y límites definidos. No repetir toda una escritura incierta |
| H05 | Repetición idéntica de bloque tras ERR | No duplicar cobertura ni cambios de estado |
| H06 | DAT o ACK inesperado para la fase | Registrar y no avanzar una transacción arbitraria |
| H07 | EOD con hueco de cobertura | No declarar lectura completa. Registrar cierre y datos parciales según evidencia |
| H08 | Pérdida o aceptación incierta del ACK final | Registrar cierre incierto; no afirmar entrega física |
| H09 | Desconexión tras uno o más bloques | Conservar estado parcial y fase. No inventar reversión |
| H10 | WSD entrante documentado y aceptable | Validar anuncio y aceptar o rechazar según alcance y política |
| H11 | ACK o RJC idéntico en ruta fusionada | Conservar ambigüedad si no se puede atribuir a una sola unidad |
| H12 | Límite de reintentos o plazo no definido | Caso sin habilitar. No inventar un valor de fabricante |

Los casos de bloque inválido y errores deben distinguir la **regla documentada del protocolo** de la política concreta de reintento de la aplicación. Esta última se fijará y verificará antes de automatizarse. Un ACK tampoco demuestra una grabación persistente.

## 8. Respuestas tardías y colisiones

| ID | Orden de eventos | Resultado esperado |
|---|---|---|
| L01 | RQ1 A → timeout → DT1 válido de A, sin nueva petición | Conservar como tardío o no atribuible, según evidencia; no actualizar otra instancia |
| L02 | RQ1 A → timeout → RQ1 B idéntica → DT1 compatible con ambas | Si no hay evidencia adicional, no confirmar B |
| L03 | RQ1 A → cambio de parte → DT1 de dirección anterior atribuible | Actualizar historial o instancia anterior, no la parte nueva |
| L04 | RQ1 A y B con direcciones distintas → respuesta de A | Atribuir solo si ruta, identidad, dirección, alcance y demás evidencia bastan |
| L05 | RQ1 A y B indistinguibles en la misma ruta | La política de exclusión evita solapamiento si es viable; si no puede hacerlo, conservar incertidumbre |
| L06 | Solicitud → cerrar y reabrir puerto → DT1 compatible | La generación local no demuestra que la respuesta sea nueva |
| L07 | Dos unidades con mismo modelo e ID en una entrada fusionada → DT1 | No confirmar una unidad individual |
| L08 | D-110 y JV-2080 comparten puerto → respuesta con modelo 16 o 6A | Filtrar candidatos por modelo y resto de campos, sin suponer identidad física única |
| L09 | Cambio de foco tras iniciar lectura | El foco no selecciona el receptor de la respuesta |
| L10 | Espera o drenaje configurado → llegada de respuesta compatible | La espera reduce riesgo, no prueba que una respuesta sea nueva |

El simulador debe poder programar los eventos en distinto orden y mantener fijos los metadatos visibles. En particular, L02 debe impedir que una marca de tiempo local o un id de operación interno se usen como si viajaran en el mensaje.

## 9. Pruebas del backend y temporización

Para JV-2080 se propone observar mensajes DT1 de hasta 128 bytes de datos y el intervalo documentado de al menos 20 ms entre envíos consecutivos. Para transferencia unidireccional del D-110 se aplica el intervalo de 20 ms indicado en la guía. Las pruebas deben identificar exactamente qué se mide y de dónde procede cada reloj.

- **Reloj simulado** verifica que el planificador no libera el siguiente elemento antes de la condición de tiempo que tenga declarada.
- **Marcas de aceptación de API** verifican el orden y las llamadas observables, pero no demuestran el intervalo físico.
- **Monitor en otro puerto o instrumento de captura** puede observar el flujo recibido, con las limitaciones y resolución de ese monitor.
- **Analizador físico adecuado** puede medir intervalos en el enlace si se dispone de él. El procedimiento debe indicar qué límites se miden y cómo se sincronizan fuentes.

El backend, el sistema operativo o una interfaz MIDI pueden añadir buffers. Si solo existe aceptación en búfer, el informe indica que la separación física no se ha medido. No se fija un margen universal ni se afirma precisión de milisegundos sin medirla. Los tiempos de espera y repetición locales se documentan como configuración de ensayo.

Se comprueban apertura y cierre de puertos, identidad de entrada/salida, entrega de mensajes largos o fragmentados, eventos intercalados, pérdida de conexión, callbacks tras cerrar vistas y tratamiento de errores. Si una capacidad no está expuesta por el backend, se registra como no observable.

## 10. Protocolo para pruebas físicas posteriores

### Preparación

- Identificar unidad, versión de firmware si se puede consultar, modo, configuración SysEx, Device ID o Unit # y rutas de entrada y salida.
- Registrar topología real y posibles conexiones THRU o fusiones. Resolver si otras unidades podrían responder o recibir mensajes.
- Guardar copia del estado y verificar que existe un método de restauración aplicable antes de cualquier ensayo de escritura.
- Evitar datos personales o de terceros en los registros. Anotar reloj, backend, versión de la aplicación y descriptores.
- Comenzar por una lectura documentada y acotada. Confirmar que el contexto es apropiado y que una respuesta puede atribuirse.

### Lectura

Una lectura de un byte del cutoff temporal puede contrastarse con el valor que muestra el instrumento cuando el contexto y la selección física correspondan. Una diferencia abre una investigación; no autoriza a cambiar el descriptor sin evidencia. Si no responde, registrar configuración y captura disponible. El silencio no identifica por sí solo si falla cableado, modo, selección o recepción SysEx.

### Escritura

Solo cuando se habilite una operación concreta con evidencia suficiente, elegir un área temporal o de prueba, anotar el valor anterior, enviar un cambio controlado y releerlo cuando sea posible. Registrar resultado, restaurar el valor anterior y releer. Si la operación falla o queda incierta, detener el ensayo de escritura y evaluar el estado antes de continuar. Guardado permanente y Write Request requieren su propio plan y quedan fuera de esta prueba inicial.

### Handshake

Comenzar con secuencias simuladas. El ensayo físico RQD o recepción WSD requiere condiciones documentadas, rutas de ida y vuelta y capacidad de registrar cada mensaje. El sentido de escritura handshake desde el editor al D-110 sigue pendiente de corroboración y queda excluido de las pruebas físicas hasta resolverlo.

## 11. Informe de resultados

| Campo | Contenido |
|---|---|
| Caso y versión | Identificador de prueba, plan y vectores |
| Resultado | Passed, failed, blocked, inconclusive o not-run |
| Nivel | Simulado, backend, hardware de lectura o hardware de escritura |
| Entorno | Equipo, firmware, ruta, backend, descriptor y configuración |
| Evidencia | Traza, marcas de tiempo, captura cruda o motivo por el que falta |
| Esperado y observado | Diferencias, fase y condiciones de atribución |
| Incertidumbre | Limitaciones de ruta, temporización, buffer, correlación o escaneo |
| Efecto y recuperación | Qué pudo cambiar, valor restaurado y evidencia de verificación |

Passed significa que se cumplen las expectativas del caso dentro del entorno y las capacidades observadas. Blocked indica una precondición ausente. Inconclusive identifica evidencia insuficiente. No se utiliza passed para una prueba no realizada ni para inferir compatibilidad general de un instrumento.

## 12. Criterios de salida de la fase futura

Antes de habilitar una ruta de producción se revisarán las pruebas pertinentes, los límites del backend y la evidencia del dispositivo. La cobertura se evalúa por perfil, dirección, intención y operación, con dudas abiertas visibles. Un resultado fallido o no observable no se convierte en éxito por tener otras pruebas correctas.

Los ejemplos de este plan son propuestas para revisión. No existe aquí un arnés de pruebas, no se ha transmitido ningún mensaje y quedan pendientes las mediciones y decisiones de backend, temporización, atribución y handshake.
