# Plantilla de ejecución y trazas MIDI

[Diseño del entorno](entorno-laboratorio-midi.md) · [Plan de pruebas](pruebas-trazas-sysex.md) · [Vectores sintéticos](trazas-sysex-d110-jv2080.md)

Plantilla para una ejecución futura. Los campos sin datos se dejan como «pendiente» o «desconocido», según corresponda. Ninguna fila de esta plantilla representa una prueba realizada.

## 1. Ficha de ejecución

| Campo | Valor de la ejecución |
|---|---|
| Id de ejecución | Pendiente |
| Fecha y hora UTC | Pendiente |
| Responsable | Pendiente |
| Nivel | Aislado, puertos virtuales, hardware lectura o hardware escritura |
| Casos y revisión del plan | Pendiente |
| Resultado global | Not-run hasta ejecutar |
| Sistema operativo y versión | Pendiente |
| Aplicación o SUT, versión y revisión | Pendiente |
| Simulador y perfil de comportamiento, versión | Pendiente o no aplica |
| Backend MIDI, versión y capacidades | Pendiente o no aplica |
| Descriptor y perfil, revisión y hash | Pendiente |
| Presentación, revisión | Solo si participa una vista |
| Dispositivo y firmware | Pendiente o no aplica |
| Registro e informe | Ruta local o ubicación elegida por el usuario |
| Límites de evidencia | Pendiente |

Una fecha, puerto o firmware no documentados no se inventan. Se diferencia la identidad elegida para un equipo de la evidencia de que ese equipo ha respondido.

## 2. Mapa de conexiones

| Elemento | Extremo de salida | Extremo de entrada | Observación |
|---|---|---|---|
| SUT → simulador o instrumento | Pendiente | Pendiente | Id de backend, nombre visible y dirección |
| Simulador o instrumento → SUT | Pendiente | Pendiente | Id de backend, nombre visible y dirección |
| Punto de captura | Pendiente | Pendiente | Qué puede observar y cómo se conecta |
| Otras rutas, THRU o fusiones | Pendiente | Pendiente | Si se desconocen, indicarlo |

Para pruebas virtuales, registrar cómo se ha comprobado que la ruta no alcanza una salida física y que no existe un lazo de reenvío. Para hardware, identificar los receptores potenciales de la salida y el origen de la evidencia. La ausencia de una conexión debe comprobarse cuando sea una precondición del caso.

## 3. Configuración de la sesión

| Campo | Valor |
|---|---|
| Id local de sesión | Pendiente |
| Modelo y revisión | Pendiente |
| Tipo de ruta | Simulada, virtual o física |
| Puerto de salida | Pendiente |
| Puerto de entrada | Pendiente o no disponible |
| Generación de apertura | Pendiente |
| DEV, Unit # o canal | Pendiente, con significado y formato propios del modelo |
| Área, modo y selectores | Pendiente |
| Condiciones del instrumento | Pendiente |
| Otras unidades que comparten ruta | Pendiente |
| Restricciones o dudas conocidas | Pendiente |

Para el D-110 se distingue el acceso por canal básico y por Unit #. Para el JV-2080 se documentan Device ID, Rx.Sys.Excl y modo cuando sean relevantes. Una configuración de interfaz no demuestra por sí misma la identidad de la unidad conectada.

## 4. Cronología

| Secuencia | Tiempo | Fuente y reloj | Evento | Ruta / sesión / operación | Datos o resultado | Evidencia |
|---:|---|---|---|---|---|---|
| Pendiente | Pendiente | SUT, backend, simulador u observador | Pendiente | Pendiente | Pendiente | Referencia local |

Registrar por separado mensaje preparado, llamada o aceptación del backend, salida observada, entrada observada y decisión del SUT cuando cada evento sea visible. Las marcas de relojes diferentes no deben compararse sin indicar sincronización y precisión.

El evento debe conservar los bytes exactos cuando el punto de captura los ofrezca. Una interpretación de checksum o una atribución son campos adicionales. Si un backend reconstruye mensajes o elimina información, describirlo.

## 5. Hoja de resultado por caso

| Campo | Valor |
|---|---|
| Caso | Pendiente |
| Precondiciones y datos iniciales | Pendiente |
| Vector o estímulo | Pendiente |
| Secuencia esperada | Pendiente |
| Secuencia observada | Pendiente |
| Estado esperado y observado | Pendiente |
| Atribución y posibles candidatos | Pendiente |
| Mensajes adicionales o ausentes | Pendiente |
| Resultado | Passed, failed, blocked, inconclusive o not-run |
| Evidencia local y limitaciones | Pendiente |
| Efecto sobre el dispositivo y restauración | No aplica o pendiente |
| Observaciones | Pendiente |

## 6. Ejemplo planificado · T01 D-110 en memoria

Este ejemplo describe una ejecución **todavía no realizada**. Las tramas proceden de los vectores sintéticos T01.

| Campo | Datos previstos |
|---|---|
| Nivel | Aislado |
| Participantes | SUT y simulador D-110 |
| DEV del vector | 10 hex, solo para el ensayo |
| Contexto | Tone Temporary por unidad, parte 2 y parcial 2 |
| Solicitud prevista | D-RQ |
| Estímulo previsto | D-DT50 |
| Esperado | Una lectura atribuida con dato 50 solo si el contexto simulado ofrece evidencia suficiente |
| Resultado actual | Not-run |

La dirección y el checksum de los vectores están en [T01](trazas-sysex-d110-jv2080.md). La prueba no verifica la unidad física ni el puerto.

## 7. Ejemplo planificado · T16, respuesta tardía

| Orden | Evento previsto |
|---:|---|
| 1 | El SUT envía J-RQ para la operación local A |
| 2 | El reloj de prueba alcanza el timeout configurado para A |
| 3 | El SUT intenta iniciar la operación local B con la misma ruta, DEV, dirección y tamaño |
| 4 | El simulador inyecta J-DT50 sin información adicional en la trama |
| 5 | El comparador comprueba que B no queda confirmada automáticamente. Una política puede mantener B en espera |

El guion puede saber por qué inyectó el estímulo. Ese conocimiento no está disponible para el SUT como parte de MIDI. Resultado actual: **not-run**.

## 8. Ejemplo planificado · T11, handshake D-110

| Orden | Origen | Trama prevista |
|---:|---|---|
| 1 | SUT | D-RQD |
| 2 | Simulador | D-DAT50 |
| 3 | SUT | D-ACK |
| 4 | Simulador | D-EOD |
| 5 | SUT | D-ACK final |

La captura debe distinguir el ACK preparado, la aceptación del backend simulado y cualquier observación en otro punto. Un ACK aceptado por una API no demuestra su entrega por cable. Resultado actual: **not-run**.

## 9. Cierre del informe

- Resumen de casos por resultado y nivel.
- Diferencias entre lo esperado y lo observado.
- Incidencias de topología, reloj, backend, integridad o atribución.
- Cambios que pudiera haber sufrido un dispositivo y prueba de recuperación, si aplica.
- Datos que deben revisarse antes de compartir el informe.

La plantilla no fija herramientas, instala componentes ni realiza acciones sobre dispositivos.
