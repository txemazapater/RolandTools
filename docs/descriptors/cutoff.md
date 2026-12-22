# Cutoff en los tres Roland · Fichas de decisión

[Parámetros y enlaces](parameters.md) · [Casos generales](comparison.md) · [Descriptores JSON de ejemplo](examples.md)

**Pregunta de diseño.** Al mover un control llamado Cutoff, ¿qué estado cambia, en qué elemento y cómo podremos saberlo? Los tres modelos comparten el concepto `filter.cutoff`. Las fichas siguientes describen el destino y el efecto antes de elegir un mensaje.

## 1. Catálogo de parámetros y accesos

| Modelo | Definición nativa | Propietario y función | Dominio | Enlace |
|---|---|---|---|---|
| D-110 | tone.partial.tvf.cutoff | Parcial, valor base | Entero 0–100 | D1, SysEx temporal por unidad |
| JV-2080 | patch.tone.filter.cutoff | Tono, valor base | Entero 0–127 | J1, SysEx temporal |
| JV-2080 | part.soundController5 | Canal receptor en su contexto de parte, ajuste de interpretación | Entero −64…+63 | J2, CC 74 |
| JD-08 | patch.tone.tvf.cutoffFreq | Tono, valor de panel | Entero 0–100 | B1, representación de archivo derivada |
| JD-08 | part.tvf.cutoff | Control de parte, efecto sobre tonos por contrastar | Dato MIDI bruto 0–127, dominio efectivo pendiente | B2, CC 3 |

Todos los dominios enteros de esta tabla tienen paso uno dentro de sus intervalos declarados. En B2, el paso describe el dato transportado. La ficha de control permite registrar el evento. Su relación con B1 queda como candidata. Una posición numérica igual en dos equipos no implica igual frecuencia acústica.

## 2. D-110 · Un valor por parcial

[Referencia D-110](../../models/roland/d-110/README.md) · D-110_OM.pdf, PDF 116–118, Parameter Address Map y § 5-1-2.

**Parámetro.** TVF Cutoff Freq pertenece al parcial del Tone. Elegir la parte melódica y después el parcial. No buscar el dato en Timbre Temporary. La disponibilidad acústica del filtro según la estructura del tono se debe contrastar por separado.

| Propiedad de D1 | Decisión |
|---|---|
| Intención y contexto | Leer o sustituir el corte en Tone Temporary por Unit #. Parte 1–8 y parcial 1–4 |
| Perfil | Roland 41, modelo 16 hex. RQ1 para solicitar y DT1 para transportar datos. Direcciones y tamaños de tres bytes |
| Base de la parte | 04 00 00 más 246 bytes por índice de parte desde cero |
| Base del parcial | 00 0E, 00 48, 01 02 o 01 3C hex, según el parcial |
| Campo | Desplazamiento 00 17 hex. Un byte de siete bits útiles. Mapeo identidad, 0–100 en ambos sentidos |
| Condiciones | Unidad correcta y SysEx habilitado. El acceso por canal básico corresponde a otra localización |
| Confirmación | Releer la misma dirección y comprobar valor, dispositivo, modelo, longitud y checksum. El envío DT1 por sí solo no confirma la lectura |
| Persistencia | Temporal. Write Request es otra acción |

**Ejemplo D1.** Parte 2, parcial 2. Sumar en base 128 la base 04 01 76, el parcial 00 00 48 y el campo 00 00 17. El resultado es 04 02 55. El valor 50 decimal ocupa el byte 32 hex. Un dato 65 hex equivale a 101 y está fuera del dominio aunque cabe en siete bits.

## 3. JV-2080 · Dos estados relacionados

[Referencia JV-2080](../../models/roland/jv-2080/README.md) · JV-2080_OM.pdf, pp. 185, 187–190 y 195.

| Propiedad | J1 · Cutoff Frequency | J2 · Sound Controller 5 |
|---|---|---|
| Intención | Editar valor base del tono | Fijar modificación relativa del corte |
| Alcance | Un tono de un Patch temporal | Canal y partes receptoras que acepten el control |
| Selector | Modo, parte si procede, tono 1–4 | Canal y filtros de recepción. El CC no contiene un número de tono |
| Localización | Modelo 6A hex. Bases de tono 10 00, 12 00, 14 00, 16 00. Sumar 00 51 | CC 74 decimal, 4A hex |
| Dominio físico | Un byte 0–127 | Un byte 0–127 |
| Interpretación | Identidad, valor base 0–127 | Restar 64 al dato. Para enviar un desplazamiento, sumar 64 |
| Condiciones | Rx.Sys.Excl y modo distinto de GM | Recepción de CC habilitada según modo y parte |
| Lectura | RQ1 de un byte y respuesta DT1 | No hay petición del desplazamiento mediante CC 74 |
| Efecto sobre el otro estado | No deducir el desplazamiento de la lectura del tono | No reemplazar el valor almacenado del tono |
| Persistencia | Área temporal | Control de interpretación. Sin grabación implícita |

**Ejemplo J1.** Modo Patch, tono 2. La dirección del corte es 03 00 12 51. En Performance, parte 2 y tono 2, pasa a 02 01 12 51. La parte 10 del mapa de Performance exige Rhythm Setup y una tecla. No reutilizar la ruta de tono en ese contexto.

**Ejemplo J2.** Con base 50, el dato CC 74 igual a 70 fija un desplazamiento de +6. El dato 70 repetido sigue representando +6. Un 64 posterior centra el ajuste. El editor conserva 50 en el campo base. El valor acústico resultante no se calcula sumando sin más los dos números. El equipo puede aplicar otros controles y límites. El editor puede mostrar dos controles diferenciados, uno de corte por tono y otro de desplazamiento por canal.

## 4. JD-08 · Del panel al archivo y al CC

[Referencia JD-08](../../models/roland/jd-08/README.md) · JD-08_reference_eng01_W.pdf, pp. 3, 10, 32, 50 y 59–62. El manual de panel especifica CUTOFF FREQ de 0 a 100 y permite seleccionar capas. El MIDI Chart especifica CC 3 para TVF CUTOFF. El detalle de la curva y del destino del CC requiere medición.

### B1 · Un parámetro, dos componentes de archivo

[Mapa SVD](../../models/roland/jd-08/JD08_Mapa_SVD.csv) · [Conversor de JDTools 0.20](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/Convert800toVST.cpp#L247-L259) · [Tabla Cutoff](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/PrecomputedTablesVST.hpp#L13).

| Tono | Valor visible, un byte | Valor precalculado, dos bytes little endian |
|---|---:|---:|
| A | 1692 | 256–257 |
| B | 1772 | 380–381 |
| C | 1852 | 504–505 |
| D | 1932 | 628–629 |

Todos los desplazamientos son decimales desde el principio de un registro SVD de 2.048 bytes. El primer componente avanza 80 bytes por tono y el segundo 124. La tabla del conversor relaciona 101 índices con valores entre 0 y 1023. Eso no demuestra que el usuario disponga de 1.024 posiciones distintas.

El valor visible conserva el índice nativo. El precalculado se considera una representación dependiente sin mando propio. En lectura, mostrar el índice y verificar su concordancia con la tabla. Si no concuerdan, informar del conflicto y conservar los bytes originales. Antes de validar la transformación en el equipo, solo se permite inspeccionar y comparar. La futura exportación que edite este parámetro tendrá que preservar el resto del registro y verificar ambos componentes al releer.

**Predicción B1.** Tono A, posición 50 a 51. El índice pasaría de 32 a 33 hex en el offset 1692. En 256–257 se espera pasar de FF 01 a 09 02 hex, correspondientes a 511 y 521. Es un resultado del conversor pendiente de cotejo en hardware.

### B2 · Qué significa recibir CC 3

La parte se determina por CH.A y CH.B. Si ambos canales coinciden, el canal por sí solo puede ser ambiguo. El CC no identifica explícitamente el tono. Elegir parte A no implica editar Tone A. El estado ACTIVE y las capas que reciben el cambio deben comprobarse en cada sentido. La emisión del panel depende del ajuste CC.

- Un CC 3 con dato 64 confirma que se observó ese dato en un canal y un instante. No confirma el índice 64 del tono ni su conversión a 50.
- Registrar datos sin procesar es compatible con mantener deshabilitada la edición numérica calibrada. Los sentidos panel → MIDI y MIDI → equipo pueden diferir.
- La recepción y transmisión documentadas no habilitan una consulta de patch. No se declaran RQ1 ni DT1 del JD-08.
- El respaldo representa el estado guardado. Su fecha y posición no prueban qué está sonando ahora.

## 5. Matriz de capacidades

La tabla evalúa la vía indicada desde el editor. Los estados de interpretación se mantienen separados de los ajustes temporales y del contenido de un documento.

| Capacidad | D1 | J1 | J2 | B1 | B2 |
|---|---|---|---|---|---|
| Leer el valor correspondiente | Sí, DT1 válido | Sí, DT1 válido | Sin lectura de retorno documentada | Instantánea, derivada | Dato bruto si se recibe |
| Solicitar estado actual | Condicional | Condicional | No por este CC | No aplica al archivo | No documentado |
| Enviar o modificar | Temporal, condicional | Temporal, condicional | Desplazamiento, condicional | Edición pendiente | RX de CC admitido, escala pendiente |
| Observar desde panel | No inferir del soporte DT1 | No inferir del soporte DT1 | TX de CC no admitido | No aplica | Condicional |
| Persistencia en equipo | Requiere otra operación | Requiere otra operación | Sin garantía | Requiere restauración aparte | Sin garantía |
| Uso en tiempo real garantizado | Pendiente | Pendiente | Pendiente | Fuera de línea | Pendiente |

## 6. Casos de aceptación y medición

| Caso | Entrada o situación | Resultado que se exige al editor |
|---|---|---|
| P01 | D1, valores 0, 100 y 101 | Aceptar los dos extremos. Rechazar 101 sin recortarlo |
| P02 | D1, parte 2, parciales 1 y 2 | Direcciones 04 02 1B y 04 02 55. No duplicar definiciones por parcial |
| P03 | J1, valores 0, 100, 127 y 128 | Aceptar los tres primeros y rechazar 128 |
| P04 | J2, datos 0, 64 y 127 | Desplazamientos −64, 0 y +63. No alterar la copia de J1 |
| P05 | J2, dato 70 enviado dos veces | Mantener +6 como último ajuste solicitado. No acumular +12 |
| P06 | J1, cambio a Performance parte 10 | Exigir ruta de percusión y tecla |
| P07 | B1, discrepancia entre índice y tabla | Conservar ambos, señalar conflicto y bloquear la edición derivada |
| P08 | B2, CC 3 con dato superior a 100 | Conservar dato de siete bits. No afirmar que esa sea la posición del mando |
| P09 | B2, canal de ambas partes coincidente | Mostrar destino ambiguo sin inventar parte ni tono |
| P10 | Mismo concepto en D1 y J1 | Rechazar conversión automática a porcentaje o hercios sin curva definida |
| P11 | Respuesta de lectura tras cambiar de patch | No actualizar la nueva instancia con una respuesta identificada como anterior. Si es indistinguible, invalidar y solicitar de nuevo |
| P12 | Escribir un temporal sin confirmación posterior | Conservar último valor confirmado y marcar la solicitud pendiente |

**Ensayo pendiente del JD-08.** Obtener dos backups consecutivos sin cambios como referencia. En una posición de prueba, separar los canales, activar una sola capa y anotar firmware, parte, tono y configuración CC. Recorrer en el panel 0, 1, 25, 50, 51, 75, 99 y 100, capturando CC 3 en ambos sentidos del recorrido. Examinar por separado el retorno al equipo con valores capturados y el resultado guardado para 50 y 51. Repetir con otra capa y con varias activas. Una muestra parcial solo valida los puntos ensayados. Documentar la curva completa antes de habilitar una sincronización automática.
