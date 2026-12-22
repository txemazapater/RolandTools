# Transacciones SysEx, respuestas y recuperación · D-110 y JV-2080

[Plan de pruebas y trazas](pruebas-trazas-sysex.md) · [Puertos e identidad MIDI](puertos-colas-identidad-midi.md) · [Contenedor y sesiones](contenedor-vistas-sesiones-transporte.md) · [Cutoff en los tres Roland](cutoff.md) · [D-110](../../models/roland/d-110/README.md) · [JV-2080](../../models/roland/jv-2080/README.md)

Propuesta de diseño para los perfiles MIDI existentes. Distingue la transferencia de mensajes, una transacción de aplicación, el valor atribuido y la persistencia. Los ejemplos son datos de diseño, no envíos realizados. Se mantienen pendientes la validación física, el backend y las decisiones indicadas al final.

Las fuentes principales son D-110_OM.pdf, páginas PDF 110–113 y 116–118, y JV-2080_OM.pdf, pp. 187–194. La paginación del D-110 se refiere a la posición del PDF. En el JV-2080 se usan los números impresos. Las fichas contienen las referencias de cada parámetro.

## 1. Procedimientos disponibles

| Aspecto | D-110 | JV-2080 |
|---|---|---|
| Protocolo unidireccional | RQ1 11 y DT1 12 | RQ1 11 y DT1 12 |
| Fabricante y modelo | 41 y 16 hex | 41 y 6A hex |
| Dirección y tamaño | Tres bytes de siete bits por campo | Cuatro bytes de siete bits por campo |
| Lectura | RQ1 solicita datos, DT1 transporta la respuesta | Igual, condicionado por Rx.Sys.Excl y modo |
| Escritura DT1 | Transferencia unidireccional. El envío no es confirmación | Transferencia unidireccional. El envío no es confirmación |
| Handshake | WSD, RQD, DAT, ACK, EOD, ERR, RJC | No se declara este protocolo en el perfil normal |
| Tamaño y ritmo | Para transferencias unidireccionales se aplica el intervalo de al menos 20 ms según guía Roland | DT1 de hasta 128 bytes de datos, con al menos 20 ms entre envíos consecutivos según p. 187 |
| Restricciones | Canal básico o Unit # según área y configuración | Rx.Sys.Excl habilitado y recepción RQ1/DT1 excluida en modo GM |
| Persistencia | Requiere operación separada, como Write Request cuando se haya validado | Las áreas y operaciones deben evaluarse según su descriptor |

La guía Roland del D-110 limita la longitud de DT1 y DAT para compatibilidad, pero el alcance exacto de «256 bytes» y su aplicación práctica a cada campo o trama deben confirmarse antes de fijar un máximo de carga útil. No se aplica el límite de 128 bytes de datos del JV-2080 al D-110 por analogía.

El JV-2080 también documenta GS Scale Tune con modelo 42 y requisitos propios. Se trata como perfil separado. Este documento no habilita otros mensajes GS ni asume que tengan el formato del perfil 6A.

## 2. Componentes de una transacción de aplicación

Una operación identifica sesión, perfil y revisión, ruta y generación, identidad de destino, intención, área, dirección, alcance, contexto congelado, mensajes y restricciones. También registra estado, respuesta esperada, plazo local, fragmentos recibidos, evidencia y error.

El identificador de operación es local. Los mensajes de estos perfiles no contienen ese identificador. Un timeout de aplicación indica que ha terminado una espera local; no es una respuesta negativa del instrumento.

La aplicación distingue:

- **Aceptación por el backend**, que puede significar entrega a un búfer.
- **Transmisión**, que solo se conoce hasta el nivel de observabilidad del backend.
- **Aceptación por el instrumento**, si el protocolo proporciona una respuesta atribuible.
- **Valor leído o releído**, en un ámbito y momento determinados.
- **Persistencia**, que requiere la operación y la comprobación propias de ese ámbito.

Un DT1 enviado no devuelve por sí mismo un ACK de estos procedimientos unidireccionales. No se interpreta el silencio como éxito ni como rechazo.

## 3. Estructura de mensajes RQ1 y DT1

Los bytes siguientes se muestran en hexadecimal. DEV es el identificador de dispositivo que corresponde a la ruta y al área. El perfil resuelve su codificación sin derivarla del canal seleccionado de una vista.

| Modelo | RQ1 | DT1 |
|---|---|---|
| D-110 | F0 41 DEV 16 11 dirección[3] tamaño[3] checksum F7 | F0 41 DEV 16 12 dirección[3] datos checksum F7 |
| JV-2080 | F0 41 DEV 6A 11 dirección[4] tamaño[4] checksum F7 | F0 41 DEV 6A 12 dirección[4] datos checksum F7 |

Los bytes de dirección y datos usan siete bits. Dirección y tamaño se interpretan como dígitos en base 128, con el byte más significativo primero. Un campo de dos nibbles del JV-2080 se interpreta según su codificación específica, sin confundirla con la dirección en base 128.

El checksum se calcula sobre la dirección y el tamaño para RQ1, o la dirección y los datos para DT1. Se elige el byte de checksum para que la suma total de esos bytes y el checksum sea múltiplo de 128. No se incluyen F0, fabricante, DEV, modelo, comando ni F7.

### Ejemplos de lectura de un byte

Estos ejemplos fijan DEV en 10 hex únicamente como dato ilustrativo. La configuración de la unidad o del Device ID debe corresponder al equipo real.

| Equipo y contexto | Dirección | Tamaño | RQ1 completo |
|---|---|---|---|
| D-110, Tone Temporary por unidad, parte 2 y parcial 2, cutoff | 04 02 55 | 00 00 01 | F0 41 10 16 11 04 02 55 00 00 01 24 F7 |
| JV-2080, Patch temporal, tono 2, cutoff | 03 00 12 51 | 00 00 00 01 | F0 41 10 6A 11 03 00 12 51 00 00 00 01 19 F7 |

Para el D-110, 04+02+55+01 suma 92 decimal y el checksum es 24 hex. Para el JV-2080, 03+12+51+01 suma 103 decimal y el checksum es 19 hex. Una solicitud válida no garantiza respuesta si el dispositivo, la ruta, el modo o las condiciones no coinciden.

## 4. Lectura RQ1 y ensamblado DT1

1. Resolver sesión, área, dirección inicial y tamaño, condiciones de lectura y ruta con retorno disponible. Registrar el rango esperado y la generación de contexto.
2. Verificar que la operación puede ejecutarse sin otra petición indistinguible activa en el mismo dominio de colisión conocido. Serializar cuando sea posible.
3. Encolar RQ1. Una vez entregado al backend, esperar dentro del plazo configurado.
4. Capturar los mensajes entrantes y validar trama, fabricante, modelo, DEV, comando, dirección, cantidad de datos y checksum antes de interpretarlos.
5. Atribuir cada DT1 usando ruta, identidad y datos realmente presentes. Un DT1 válido no lleva el id local de la petición y puede ser espontáneo o tardío.
6. Si el perfil admite una respuesta fragmentada, ensamblar por dirección con aritmética base 128. Comprobar rango, huecos, solapamientos y duplicados. Conservar datos brutos y procedencia por fragmento.
7. Marcar lectura completa solo cuando estén cubiertos los datos esperados y su atribución sea suficiente. Publicar el resultado para la instancia y el contexto capturados al iniciar.

El campo tamaño de la solicitud describe el alcance de direcciones solicitado. La guía Roland indica que no debe interpretarse como el número de bytes que necesariamente contendrá un único DT1. El modo de segmentación, las regiones válidas y las restricciones por modelo deben provenir del perfil y de las tablas de áreas.

Un fragmento duplicado idéntico puede registrarse como duplicado; no se vuelve a contar como cobertura adicional. Un solapamiento con datos diferentes produce conflicto. Un fragmento fuera de rango o cuyo origen no se puede atribuir no completa la petición. Si un perfil documenta excepciones o zonas no transferibles, el plan de lectura debe conocerlas antes de solicitar el rango. No rellenar huecos con ceros ni mostrar una lectura parcial como completa.

Una respuesta no válida no actualiza un valor confirmado. Puede registrarse en diagnóstico según las opciones locales. Si solo llega parte de la respuesta, conservar el resultado parcial como parcial y esperar o terminar según el plazo configurado, sin inventar el resto.

## 5. Escritura DT1 y verificación

1. La sesión solicita una modificación de un parámetro o conjunto en un ámbito explícito. Resolver el binding de escritura y comprobar contexto, capacidades, dominio y restricciones.
2. Construir los datos según codificación, límites de área y perfil. Preservar bits o datos ajenos cuando la operación lo requiera y exista una lectura fiable de referencia. No rellenar campos reservados por defecto.
3. Si el perfil permite fragmentación, planificarla respetando límites, direcciones y fronteras válidas. Mantener el orden y calcular el checksum de cada mensaje.
4. Entregar la secuencia mediante la cola y registrar el alcance efectivamente aceptado por el backend. Mantener el valor como solicitado o enviado sin confirmación.
5. Cuando la lectura del mismo ámbito sea posible y esté documentada, ofrecer o realizar la relectura según la política de la operación. Validar y atribuir la respuesta con las mismas reglas de RQ1.
6. Una relectura válida y atribuible que coincida con el valor solicitado confirma el valor leído en ese ámbito. Si difiere, mostrar diferencia y conservar ambos valores. El resultado no demuestra por sí solo la persistencia tras apagar.

Si falla el envío a mitad de una operación de varios mensajes, pueden haberse aplicado algunos bloques. Registrar cuáles se entregaron y cuáles no, sin inferir su recepción física. No repetir automáticamente una escritura o una operación persistente de resultado incierto. Una lectura posterior puede ayudar a evaluar el estado cuando el perfil lo permita.

En el D-110, Partial Reserve tiene restricciones de conjunto y suma. No se envían elementos individuales cuando el mapa exige el grupo. La orden Write Request es una operación aparte y conserva sus dudas documentales. No se aplica una regla genérica de lectura y escritura a Display, comandos o áreas con permisos especiales.

## 6. Handshake del D-110

La guía general Roland y la sección específica del D-110 describen los siguientes comandos. Los mensajes WSD y RQD contienen dirección, tamaño y checksum. DAT contiene dirección, datos y checksum. ACK, EOD, ERR y RJC no llevan esos campos en la estructura mostrada.

| Comando | Hex | Función documentada |
|---|---:|---|
| WSD | 40 | El transmisor anuncia que desea enviar datos y declara dirección y tamaño |
| RQD | 41 | El receptor solicita datos al transmisor |
| DAT | 42 | Transporta un bloque con dirección y datos |
| ACK | 43 | Confirma el paso aplicable de la secuencia |
| EOD | 45 | Indica fin de datos. Se espera ACK final |
| ERR | 4E | Señala error de comunicación. La guía contempla repetir el mensaje anterior o finalizar con RJC |
| RJC | 4F | Rechaza o termina la comunicación |

La guía general describe el intercambio en ambos sentidos. La sección específica del D-110 muestra el equipo como transmisor en una transferencia iniciada por WSD y una lectura iniciada externamente mediante RQD. Antes de habilitar una escritura con handshake desde el editor al D-110 se cotejará expresamente el soporte de ese sentido y sus condiciones en el equipo. La existencia de WSD en la guía general no basta para atribuir al modelo una capacidad no corroborada.

### 6.1 Lectura iniciada por el editor

El editor es receptor de los datos. El flujo específico mostrado para obtener parámetros del D-110 es:

1. Editor envía RQD con dirección y tamaño válidos.
2. El D-110 puede responder con DAT o RJC. El manual describe RJC, entre otros casos, cuando la petición llega mientras está produciendo sonido.
3. Para cada DAT válido y atribuible, el editor envía ACK. Ante error de comunicación se sigue la secuencia ERR o RJC documentada, sin confirmar un bloque inválido.
4. El transmisor envía EOD al terminar los datos.
5. El editor envía ACK final. La transacción solo se considera finalizada cuando el cierre se ha realizado según la secuencia y la cobertura esperada es válida.

Si el editor recibe EOD pero no puede entregar ACK al backend, conserva el resultado y marca cierre incierto. La aceptación del ACK por el backend no demuestra que haya llegado físicamente. El criterio de confirmación y sus límites deben reflejar esa diferencia.

### 6.2 Envío iniciado por el D-110

La sección específica muestra WSD desde el D-110. Si el editor puede aceptar el alcance anunciado, devuelve ACK y recibe DAT sucesivos. Confirma los bloques válidos con ACK. Tras EOD devuelve ACK final. RJC cancela según las condiciones del protocolo. El editor debe conservar la ruta y la transacción para no confundir ACK o DAT con otro intercambio.

No se confirma una operación de almacenamiento persistente solo por haber recibido correctamente los bloques. La aplicación conserva el origen, el área y los datos realmente recibidos.

### 6.3 Recuperación ERR y RJC

- ERR señala un error de comunicación en el procedimiento con handshake. La guía describe que el transmisor puede volver a enviar el mensaje anterior o finalizar con RJC. La repetición debe quedar asociada al bloque y fase correctos.
- RJC termina el intercambio. Se registra la fase y los bloques cuyo estado pueda justificarse. Si hubo escritura o entrega parcial, se mantiene resultado incierto para los efectos no confirmados.
- ACK confirma el paso previsto por el protocolo cuando se puede atribuir. Por sí mismo no demuestra grabación persistente.
- EOD anuncia el fin de datos. El cierre incluye ACK final según la secuencia.
- Timeout, pérdida de conexión o cancelación local no son equivalentes a ERR o RJC recibidos. No se inventa una respuesta del equipo.
- Los límites de repeticiones, plazos, comportamiento ante ACK o EOD duplicados, recuperación tras pérdida de ACK y cancelación a mitad de transferencia requieren una política comprobada. No se envían mensajes de control fuera del estado y contexto esperados.

La guía general contempla que el receptor rechace una repetición y termine. La decisión concreta y los límites de repetición deberán quedar definidos por la operación y verificados con el dispositivo. No se autoriza un bucle de reintentos ilimitado ni una repetición automática de una transacción completa de escritura de resultado incierto.

## 7. Estados por procedimiento

### RQ1/DT1

| Estado | Evento | Transición o resultado |
|---|---|---|
| Preparada | Validación satisfactoria | En cola |
| En cola | Ruta disponible y exclusión concedida | Enviando RQ1 |
| Enviando RQ1 | Backend acepta | Esperando DT1 |
| Esperando DT1 | Fragmento válido y atribuible | Acumular cobertura |
| Esperando DT1 | Cobertura completa y sin conflicto | Lectura completada y atribuida |
| Esperando DT1 | Timeout, desconexión o cancelación tras entrega | Lectura incompleta o resultado incierto |
| Esperando DT1 | Trama inválida, ajena o ambigua | Diagnóstico, sin confirmar ni completar por esa trama |

### Handshake D-110, editor como receptor mediante RQD

| Estado | Evento | Transición o resultado |
|---|---|---|
| Preparada | Validación y exclusión concedida | Enviar RQD |
| Esperando DAT | DAT válido y atribuible | Registrar bloque, enviar ACK y continuar |
| Esperando DAT | DAT inválido atribuible | Gestionar ERR o RJC según procedimiento y política verificada |
| Esperando DAT | EOD atribuible | Enviar ACK final y comprobar cobertura |
| Esperando DAT | RJC atribuible | Terminar como rechazado |
| Cierre | ACK final entregado al backend y cobertura válida | Cierre local completado, con límites de entrega indicados |
| Cualquier estado tras envío | Timeout, desconexión o cancelación | Resultado o cierre incierto según fase. No inventar ACK |

En una transferencia iniciada por WSD, la secuencia comienza con WSD, validación del anuncio y ACK o RJC. El receptor procesa luego DAT y EOD. La tabla describe eventos esperados, no autoriza a interpretar un ACK o RJC como perteneciente a una transacción si la ruta no permite atribuirlo.

## 8. Errores y recuperación

| Situación | Respuesta de la aplicación |
|---|---|
| Mensaje con checksum incorrecto | No aplicar datos. Diagnosticar y gestionar ERR solo si corresponde al estado handshake y es atribuible |
| Modelo, DEV, comando o ruta inesperados | No atribuir a la operación. Conservar en monitor según configuración |
| Dirección o tamaño fuera de la solicitud | No sumar cobertura ni actualizar la instancia solicitada. Conservar evidencia disponible |
| Bloques solapados con valores diferentes | Conflicto. Conservar ambos y no publicar una lectura completa |
| Bloque incompleto o F7 ausente | No tratar como trama válida. Aplicar límite de ensamblado y plazo de diagnóstico definidos por backend |
| RJC atribuible en handshake | Finalizar como rechazado. Mostrar causa solo si está documentada o contenida en evidencia |
| ERR atribuible | Seguir la política de handshake verificada para la fase y mensaje anterior |
| Timeout después de RQ1 | Lectura incompleta. No declarar que el dispositivo rechazó la petición |
| Timeout o desconexión después de DT1 | Resultado incierto. No asumir que no se aplicó |
| Desconexión tras algunos bloques | Conservar el alcance entregado y recibido. No afirmar estado de los demás bloques |
| Cambio de foco | La operación continúa con la sesión original |
| Cambio de patch o selección | La respuesta solo se aplica a la instancia de origen si puede atribuirse de forma fiable |
| Respuesta tardía tras timeout y nueva petición idéntica | No usarla como confirmación automática de la nueva petición |
| Reapertura de puerto | Una nueva generación local evita entregas internas obsoletas, pero no identifica por sí sola bytes tardíos externos |

El analizador MIDI y el backend deben manejar correctamente los mensajes de tiempo real que puedan intercalarse en el flujo, sin incluirlos como datos de checksum ni corromper la trama SysEx. Las capacidades concretas de reensamblado, límites, entrega parcial y temporización se comprobarán con el backend elegido.

## 9. Atribución y exclusión

La operación debe reservar el dominio de colisión necesario antes de emitir una petición que espere una respuesta indistinguible. La exclusión puede abarcar más de un puerto si la topología conocida une sus recorridos. Dos equipos con el mismo modelo e ID y respuestas fusionadas pueden producir una respuesta aparentemente válida que sigue siendo ambigua.

Una entrada DT1 puede ser respuesta a RQ1 o transmisión espontánea. La coincidencia de modelo, DEV, dirección y longitud es necesaria cuando se esperan esos campos, pero no siempre suficiente para distinguir el origen o la petición. El id local no aparece en el cable. La serialización reduce solapamientos durante la espera, pero no identifica de forma infalible respuestas posteriores a un timeout.

Una ventana configurable de drenaje puede reducir la confusión y debe describirse como heurística. No equivale a una garantía de que se han agotado las respuestas. Si el perfil o el backend no proporcionan evidencia suficiente, conservar resultado incierto o dato observado sin confirmar la nueva operación.

## 10. Criterios de aceptación propuestos

| Caso | Entrada | Resultado esperado |
|---|---|---|
| S01 | RQ1 D-110 del ejemplo | Tres bytes de dirección y tamaño, checksum 24 |
| S02 | RQ1 JV-2080 del ejemplo | Cuatro bytes de dirección y tamaño, checksum 19 |
| S03 | DT1 válido, modelo o DEV incorrecto | No se atribuye a la petición |
| S04 | Datos con checksum incorrecto | No actualizan valor confirmado |
| S05 | Respuesta fragmentada completa | Ensamblar por dirección base 128 y verificar cobertura |
| S06 | Falta un fragmento | Lectura parcial, no completada |
| S07 | Duplicado idéntico | No incrementar dos veces la cobertura |
| S08 | Solapamiento con bytes distintos | Conflicto, conservar evidencia |
| S09 | DT1 supera 128 bytes de datos en envío JV-2080 | Rechazar el plan o fragmentar según perfil antes de enviar |
| S10 | Backend solo informa aceptación de búfer | No afirmar recepción ni intervalo físico medido |
| S11 | Escritura DT1 entregada sin respuesta | Mantener enviada sin confirmación, no confirmada |
| S12 | Relectura válida en el mismo ámbito y mismo valor | Confirmar valor leído en ese ámbito, sin afirmar persistencia |
| S13 | Timeout tras DT1 | Resultado incierto, sin repetición automática |
| S14 | RQD D-110, DAT válido, EOD | ACK por bloque y ACK final según secuencia |
| S15 | RQD D-110 seguido de RJC atribuible | Transacción rechazada sin inventar causa |
| S16 | ERR durante DAT en handshake | Gestionar el bloque y fase según política verificada; sin bucle ilimitado |
| S17 | ACK duplicado o inesperado | No avanzar sin correspondencia de fase y atribución |
| S18 | Dos unidades con modelo e ID idénticos y entrada fusionada | Conservar ambigüedad, sin confirmación individual |
| S19 | Respuesta tras cambiar de vista o parcial | No aplicar a la nueva instancia sin atribución fiable |
| S20 | Respuesta tardía tras timeout y nueva RQ1 idéntica | No confirmar automáticamente la nueva solicitud |
| S21 | Mensaje de tiempo real intercalado durante SysEx | Mantener la trama y el checksum correctos según capacidades del backend |
| S22 | JV-2080 en modo GM o Rx.Sys.Excl deshabilitado | La operación no se habilita si la condición se conoce como falsa. Si se desconoce, no se presupone |
| S23 | Partial Reserve D-110 | Respetar grupo y restricción de suma, sin escrituras individuales incompatibles |
| S24 | Pérdida de ACK final del handshake | Cierre incierto. No atribuir persistencia ni éxito completo |

Son casos de diseño. Todavía no se han ejecutado contra los dispositivos ni contra un backend MIDI.

## 11. Dudas y decisiones pendientes

Sentido de escritura handshake desde el editor hacia el D-110 y condiciones específicas, interpretación exacta del límite de 256 bytes en la guía D-110, segmentos válidos y comportamiento de solicitudes amplias por área, tiempos reales y garantías del backend, límites de repetición, ACK duplicados, cancelación y recuperación de handshake, confirmación de persistencia, rutas físicas e identificación de unidades. Los conflictos ya registrados de tamaño Performance Part y checksum GS del JV-2080 siguen abiertos y no deben resolverse por extrapolación.

No se modifica el descriptor ni se habilita ninguna operación nueva mediante este documento. La implementación, las pruebas con trazas y la validación física se realizarán en otra fase.
