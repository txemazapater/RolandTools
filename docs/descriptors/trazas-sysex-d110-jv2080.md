# Trazas sintéticas SysEx · D-110 y JV-2080

[Plan de validación](pruebas-trazas-sysex.md) · [Diseño de transacciones](transacciones-sysex-d110-jv2080.md)

**Todas las tramas de este documento son vectores sintéticos para una prueba futura. No proceden de una captura ni deben interpretarse como resultados de hardware.** DEV 10 hex es ilustrativo. Las direcciones de cutoff proceden de los ejemplos documentados. No se presupone que una configuración real coincida con ellas.

## Convenciones

- SUT designa el sistema bajo prueba. Simulador designa el doble de protocolo que aporta entradas controladas.
- TX esperado es un mensaje que debería generar el SUT. RX inyectado es un estímulo que el simulador entrega al SUT. Un evento interno o de reloj no es un mensaje MIDI.
- T0, T1 y TX definen orden de eventos, sin duración en milisegundos. timeout se activa con un plazo local definido en la prueba.
- Las representaciones muestran mensajes completos en hexadecimal, con espacios. Una traza lógica puede tener varias entradas. Los metadatos de sesión, operación, ruta y contexto no viajan dentro de los mensajes.
- Validar también las transiciones de estado y el resultado observable. La igualdad de bytes de salida no basta.
- Las trazas de fragmentos comprueban el ensamblador con rangos sintéticos. La segmentación concreta aceptada o transmitida físicamente queda pendiente de prueba.

## 1. Vectores de referencia

| Id | Mensaje | Uso |
|---|---|---|
| D-RQ | F0 41 10 16 11 04 02 55 00 00 01 24 F7 | RQ1 de un byte, cutoff del parcial 2, parte 2, por unidad |
| D-DT50 | F0 41 10 16 12 04 02 55 32 73 F7 | DT1 sintético con valor decimal 50 |
| D-DT51 | F0 41 10 16 12 04 02 55 33 72 F7 | DT1 sintético con valor decimal 51 |
| J-RQ | F0 41 10 6A 11 03 00 12 51 00 00 00 01 19 F7 | RQ1 de un byte, cutoff del tono 2 en Patch |
| J-DT50 | F0 41 10 6A 12 03 00 12 51 32 68 F7 | DT1 sintético con valor decimal 50 |
| J-DT51 | F0 41 10 6A 12 03 00 12 51 33 67 F7 | DT1 sintético con valor decimal 51 |
| D-RQD | F0 41 10 16 41 04 02 55 00 00 01 24 F7 | RQD sintético del mismo rango |
| D-DAT50 | F0 41 10 16 42 04 02 55 32 73 F7 | DAT sintético con valor decimal 50 |
| D-ACK | F0 41 10 16 43 F7 | ACK de la secuencia handshake |
| D-EOD | F0 41 10 16 45 F7 | Fin de datos handshake |
| D-ERR | F0 41 10 16 4E F7 | Comunicación de error handshake |
| D-RJC | F0 41 10 16 4F F7 | Rechazo handshake |

El checksum de D-RQ es 24 porque 04+02+55+00+00+01+24 equivale a 128 decimal. En D-DT50 la suma 04+02+55+32+73 equivale a 256 decimal. En J-RQ, 03+00+12+51+00+00+00+01+19 equivale a 128. En J-DT50, 03+00+12+51+32+68 equivale a 256. Las sumas se interpretan sobre el valor numérico de cada byte hexadecimal.

Las tramas DAT y DT1 anteriores muestran la misma dirección y datos con comandos diferentes. No se deben intercambiar sus respuestas ni sus máquinas de estados.

## 2. Lectura válida de un byte

### T01 · D-110

| Tiempo | Evento | Dato |
|---|---|---|
| T0 | SUT crea operación A | Sesión D, área temporal por unidad, parte 2, parcial 2 |
| T1 | TX esperado | D-RQ |
| T2 | Backend simulado acepta TX | Operación en espera; aceptación no confirma recepción |
| T3 | RX inyectado | D-DT50 en la entrada y ruta del ensayo |
| T4 | Resultado esperado | Cobertura completa, valor 50 observado y lectura atribuida si las condiciones de identidad y correlación son suficientes |

### T02 · JV-2080

Mismo escenario con J-RQ y J-DT50, sesión J, modo Patch y tono 2. La dirección esperada es 03 00 12 51. El resultado representa el valor del área consultada, no una confirmación de persistencia.

## 3. Checksum, cabecera y trama incompleta

### T03 · Checksum inválido del D-110

Tras D-RQ, el simulador entrega:

```text
F0 41 10 16 12 04 02 55 32 72 F7
```

La suma incluyendo 72 hex no es múltiplo de 128. Resultado esperado. Registrar el error y no actualizar valor confirmado ni cobertura válida. Esta trama no debe activar por sí sola ERR del handshake, ya que el caso usa RQ1/DT1.

### T04 · Modelo o DEV diferente

Tras J-RQ, inyectar D-DT50 en la misma entrada. La trama es válida para otro modelo, pero no corresponde a J-RQ. Resultado esperado. No completar la lectura del JV-2080. Conservarla como observación o diagnóstico según enrutamiento y evidencia.

Repetir con DEV 11 en lugar de 10 en J-DT50. El checksum no cambia porque DEV está fuera de su cálculo. El resultado también queda fuera de la petición con DEV 10.

### T05 · Trama parcial y tiempo real

Inyectar una trama sin F7 y avanzar el reloj hasta el plazo local de ensamblado. Resultado esperado. Registrar trama incompleta y no aplicar datos.

Como caso separado, un flujo de bytes puede intercalar F8 entre bytes del SysEx. Si el backend entrega bytes en bruto, el analizador debe procesar F8 como evento de tiempo real sin sumarlo al checksum ni romper la trama. Si el backend entrega mensajes ya reconstruidos, registrar qué parte de este comportamiento es observable.

## 4. Fragmentación y cobertura

### T06 · Dos fragmentos D-110, ensamblador simulado

El rango se limita a dos bytes a partir de 04 02 1B. En el descriptor corresponden a cutoff y resonancia del parcial 1 de la parte 2. Los valores elegidos son 50 y 20, dentro de los dominios actuales.

| Orden | Dirección | Dato |
|---|---|---|
| TX esperado | RQ1 de dos bytes | F0 41 10 16 11 04 02 1B 00 00 02 5D F7 |
| RX inyectado | Primer byte | F0 41 10 16 12 04 02 1B 32 2D F7 |
| RX inyectado | Segundo byte | F0 41 10 16 12 04 02 1C 14 4A F7 |

Resultado esperado. Cobertura completa para el rango sintético, con los datos 32 y 14 hex, si ambos mensajes son atribuibles. Se admite el orden inverso para probar el ensamblador, sin afirmar que el instrumento real emita sus fragmentos en ese orden.

- Omitir el segundo fragmento deja la lectura parcial.
- Repetir el primero no aumenta la cobertura.
- Inyectar otro primer byte con dato 33 y checksum 2C genera un conflicto de solapamiento. No se publica una lectura completa sin resolverlo.
- Inyectar un fragmento fuera del rango no añade cobertura.

### T07 · Acarreo base 128

Usar en el ensamblador un rango sintético que comienza en 00 00 7F y continúa en 00 01 00 para un perfil de tres bytes. La prueba comprueba solo la aritmética. No afirma que esas direcciones formen un área válida del D-110 ni solicita que se transmitan al hardware.

## 5. Escritura y relectura

### T08 · JV-2080, envío sin confirmación

| Tiempo | Evento | Dato |
|---|---|---|
| T0 | SUT registra solicitud de valor | 50, modo Patch y tono 2 |
| T1 | TX esperado | J-DT50 |
| T2 | Backend acepta | Enviada sin confirmación disponible o pendiente de relectura según política |

Resultado esperado. El valor solicitado se conserva separado del último confirmado. Aceptación del backend no prueba recepción ni persistencia.

### T09 · Relectura coincide o difiere

Después de T08, ejecutar una lectura separada J-RQ. Inyectar J-DT50 con evidencia suficiente para atribuirla a esa lectura. Resultado esperado. Valor 50 confirmado como leído en el área temporal de ese contexto.

Repetir inyectando J-DT51. Resultado esperado. Mostrar 51 como valor leído, conservar la solicitud 50 y señalar diferencia. Ninguna variante demuestra grabación persistente.

### T10 · Fallo tras entrega

Durante una escritura de varios bloques simulados, el backend informa que aceptó el primero y pierde la ruta antes de confirmar la entrega del segundo. Resultado esperado. Registrar lo conocido y clasificar el efecto en el instrumento como incierto. No repetir automáticamente la operación completa.

## 6. Handshake D-110

### T11 · Lectura RQD sin errores

| Tiempo | Dirección | Evento o trama |
|---|---|---|
| T0 | SUT → simulador | D-RQD |
| T1 | Simulador → SUT | D-DAT50 |
| T2 | SUT → simulador, esperado | D-ACK |
| T3 | Simulador → SUT | D-EOD |
| T4 | SUT → simulador, esperado | D-ACK |

Se espera un bloque válido, cobertura completa y cierre local de la secuencia hasta el nivel de entrega que informe el backend. No se afirma recepción física del último ACK ni persistencia.

### T12 · RQD rechazado

Después de D-RQD se inyecta D-RJC. Si ruta, DEV y fase lo atribuyen inequívocamente, la operación termina rechazada. La trama no contiene un código de causa. No se inventa el motivo.

### T13 · DAT inválido y respuesta de error

Después de D-RQD se inyecta:

```text
F0 41 10 16 42 04 02 55 32 72 F7
```

La trama tiene comando DAT y checksum inválido. El bloque no se aplica ni recibe ACK de éxito. La prueba de ERR o RJC solo se activa cuando se haya definido y verificado la política para esa fase y la atribución sea suficiente. El plan no presupone un número de repeticiones.

### T14 · ACK final no entregado

Ejecutar T11 hasta D-EOD y simular que falla la entrega local de D-ACK final. Resultado esperado. Cobertura de datos conservada y cierre incierto. No se afirma que el transmisor haya terminado la comunicación.

## 7. Respuestas tardías y foco

### T15 · Timeout y respuesta sin petición nueva

| Tiempo | Evento |
|---|---|
| T0 | Se envía D-RQ para la operación A |
| T1 | Vence el timeout local de A |
| T2 | Llega D-DT50 |

Resultado esperado. A no se presenta como completada dentro del plazo. Conservar la trama como tardía o sin atribución suficiente según el contexto. Una vista nueva no recibe automáticamente el valor.

### T16 · Timeout y petición idéntica posterior

| Tiempo | Evento |
|---|---|
| T0 | Se envía J-RQ para A |
| T1 | Timeout local de A |
| T2 | Se inicia B con la misma ruta, DEV, dirección y tamaño |
| T3 | Llega J-DT50 |

El mensaje no contiene un id que distinga A de B. Resultado esperado. No confirmar automáticamente B. Una espera de drenaje puede reducir la probabilidad de confusión, sin demostrar la procedencia. No usar el id local ni el foco como dato que viaja por MIDI.

### T17 · Respuesta después de cambiar de parcial

Se envía D-RQ para parte 2, parcial 2. Antes de recibir D-DT50 la vista selecciona otro parcial. Si la respuesta se puede atribuir a la operación original, registrar el valor para esa instancia y mantener intacta la nueva. Si la atribución no es fiable, conservar la incertidumbre.

### T18 · Dos unidades indistinguibles

Configurar dos sesiones simuladas del JV-2080 con la misma entrada fusionada, modelo e ID. Inyectar J-DT50. Resultado esperado. Mantener ambas como candidatas cuando la topología no permita separarlas. No usar el nombre de la sesión activa para elegir una.

## 8. Resultado de cada ejecución

Para cada traza se registra el caso, versión, perfil, entorno, metadatos observables, eventos reales, estados esperados y observados, resultado y evidencia. Los casos con política o soporte pendientes se marcan blocked o inconclusive cuando falte la precondición. Los vectores por sí solos son material de diseño, sin una ejecución asociada.
