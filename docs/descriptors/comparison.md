# Un concepto, tres instrumentos

[Formato 0.1](format.md) · [Parámetros y tipos](parameters.md) · [Cutoff en detalle](cutoff.md) · [D-110](../../models/roland/d-110/README.md) · [JV-2080](../../models/roland/jv-2080/README.md) · [JD-08](../../models/roland/jd-08/README.md)

## Decisión de catálogo

La ruta fabricante/modelo identifica la definición sin ambigüedad. La serie clasifica. El perfil reutiliza una regla contrastada. Esto permite añadir otro Roland que comparta CC, SysEx o estructura de archivo sin exigir que herede de un instrumento anterior. Se pospone la generalización a otros fabricantes hasta disponer de casos reales.

| Dimensión | D-110 | JV-2080 | JD-08 |
|---|---|---|---|
| Destino de filter.cutoff | Parcial del Tone de una parte | Tono de un Patch según modo | CC por parte y campos por tono en el respaldo |
| Campo nativo | TVF Cutoff Freq | Cutoff Frequency | TVF CUTOFF |
| Acceso absoluto | SysEx, 0–100 | SysEx, 0–127 | Archivo, escala derivada pendiente de prueba |
| Otro acceso | Sin CC de corte en la tabla | CC 74 relativo | CC 3, escala efectiva pendiente |
| Consulta en vivo | RQ1 condicionado | RQ1 condicionado | Sin petición documentada |
| Cómo se conserva el cambio | Write Request separado | Diferenciar área temporal y de usuario | Guardado del instrumento y exportación SVD separados |

## Casos de aceptación del descriptor

Las tramas se expresan en hexadecimal. Son cálculos para comprobar la futura implementación. No se han enviado a equipos. Las peticiones RQ1 usan Device ID 10 hex y checksum calculado sobre dirección y tamaño. El valor de checksum completa la suma hasta un múltiplo de 128.

| Caso | Entrada | Resultado esperado |
|---|---|---|
| D1 | D-110, parte 2, parcial 2, corte | 04 01 76 + 00 00 48 + 00 00 17 = 04 02 55 en base 128 |
| D2 | D1, pedir un byte | F0 41 10 16 11 04 02 55 00 00 01 24 F7 |
| D3 | Una reserva de parciales aislada o suma superior a 32 | Bloquear la operación. Exigir el conjunto de nueve valores válido |
| D4 | Tone 2 en memoria y en área temporal | Bases distintas, 08 02 00 y 04 01 76 |
| J1 | JV-2080, modo Patch, tono 2, corte | 03 00 12 51. RQ1 de un byte, F0 41 10 6A 11 03 00 12 51 00 00 00 01 19 F7 |
| J2 | Modo Performance, parte 10 | Usar Rhythm Setup. Rechazar el selector de tono de Patch |
| J3 | CC 74 con dato 64 | Modificación relativa cero. No sustituir el byte absoluto de corte |
| J4 | Campo # con valor AB hex | Dos nibbles 0A 0B. La codificación del valor es independiente de la dirección |
| B1 | JD-08, Program Change por sistema y por parte | Patrón en el primer caso, patch en el segundo |
| B2 | Envío CC 68 o solicitud RQ1 de patch | Ambos fuera de las capacidades documentadas |
| B3 | Recibir CC 3 y luego cambiar de patch | Conservar el evento histórico. Invalidar la atribución al patch nuevo |
| B4 | Archivo JD-08, B42 | Índice 89. Registro en PATa + 16 + 89 × 2048 |
| B5 | Copiar un registro y exportar | Al releer, registro idéntico al origen y resto idéntico al destino inicial |
| B6 | Tone A, cutoff 50 → 51 | Hipótesis de ensayo. En offset 1692, 32 → 33 hex. En 256–257, FF 01 → 09 02. Registrar también CC 3 sin suponer igualdad |
| X1 | Mismo concepto en modelos distintos | Permitir buscar y comparar. Prohibir una copia implícita de valores sin conversión documentada |

## Orden de comprobación

Primero comprobar direcciones, selectores y límites con las referencias. Después contrastar lecturas temporales de los equipos clásicos y dos backups sin cambios del JD-08. A continuación variar un solo parámetro por ensayo. Registrar modelo, firmware, canal, modo, selección, bytes, resultado y fuente. Las copias sintéticas demuestran el algoritmo de intervalos. La compatibilidad con el instrumento requiere evidencia independiente.
