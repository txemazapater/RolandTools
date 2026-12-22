# JDTools 0.20 y el editor Roland JD-08

**Revisión exhaustiva en lectura · 22 de diciembre de 2026 · Editores MIDI**

## 1. Decisión y cobertura

Adoptaría el formato de lectura de JDTools, las tablas como referencia de conversión y la CLI como herramienta de contraste. Mantendría una copia binaria del banco como fuente de verdad. Una conversión a JD-800 pierde funciones del JD-08 y la escritura de un SVD reconstruye registros completos. El primer producto útil es un lector de bancos que permita inspeccionar, comparar y archivar sonidos sin conectar el módulo.

[Repositorio de sagamusix](https://github.com/sagamusix/JDTools) · [revisión 1c5cb4edba43655849398944239794dcaf277de7](https://github.com/sagamusix/JDTools/commit/1c5cb4edba43655849398944239794dcaf277de7) · main, 3 de diciembre de 2026, Bump version to 0.20. Proyecto público activo en esa fecha. Johannes Schultz figura en los avisos de autor. [V] El conector confirmó propietario, rama y commit. [P] No confirmó de manera independiente la relación de fork. El [autor](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/readme.md) relata que partió de la recuperación de un banco de JD-990 para su JD-800.

**Evidencia.** [V] lectura directa. [E] cálculo propio ejecutado sobre texto o datos. [D] declaración del autor o de usuarios. [H] inferencia comprobable. [P] falta una prueba. Los símbolos y las líneas corresponden a la revisión anterior.

**Acceso.** La clonación directa y por el espejo falló al validar la cadena TLS. No se desactivó la verificación. La vista pública permitió identificar la raíz. Se recuperaron los archivos mediante el conector de GitHub fijando el SHA. La capitalización real de readme.md y license.md es minúscula. El inventario incluye las 22 rutas del objetivo CMake y el proyecto Visual Studio. No se obtuvo una enumeración recursiva independiente del árbol. No se observaron tests, CI ni ficheros de bloqueo en el inventario accesible. No se auditaron internamente miniz, cada coeficiente acústico ni todos los casos de equipos clásicos. No se compilaron ni ejecutaron fuentes ajenas. No se operó sobre un SVD real ni sobre el equipo.

### Inventario y matriz de cobertura

Flujo indica seguimiento de rutas y símbolos relevantes. Estructura indica revisión del papel, las declaraciones o los puntos de uso. Todas las rutas de la tabla son relativas a JDTools/.

| Archivo | Alcance | Responsabilidad |
|---|---|---|
| [Convert800to990.cpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/Convert800to990.cpp) | Estructura | Patch y setup clásicos a JD-990. Referencia de exportación. |
| [Convert800toVST.cpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/Convert800toVST.cpp) | Flujo | Conversión, escalas y precálculos. Núcleo de interés. |
| [Convert990to800.cpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/Convert990to800.cpp) | Flujo | Reducción a JD-800, matriz de modulación, estructuras y LFO. |
| [ConvertVSTto800.cpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/ConvertVSTto800.cpp) | Estructura | Reducción desde PatchVST, EQ y sincronía con pérdidas. |
| [InputFile.cpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/InputFile.cpp) | Flujo | Detección, lectura de pistas y mensajes de archivo. |
| [JDTools.cpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/JDTools.cpp) | Flujo | CLI, memoria, bancos, salida y errores. |
| [SVZ.cpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/SVZ.cpp) | Flujo | Contenedores, integridad, importación y exportación. |
| [InputFile.hpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/InputFile.hpp) | Estructura | Estado del flujo y tipo de entrada. |
| [JD-08.hpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/JD-08.hpp) | Flujo | Estructuras anidadas. Reconstrucción de offsets independiente. |
| [JD-800.hpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/JD-800.hpp) | Estructura | Tipos clásicos y setup. |
| [JD-990.hpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/JD-990.hpp) | Estructura | Tipos extendidos y setup. |
| [JDTools.hpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/JDTools.hpp) | Estructura | Contratos de conversión. |
| [PrecomputedTablesVST.hpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/PrecomputedTablesVST.hpp) | Flujo | 37 tablas estáticas de traducción y orden de efectos. |
| [PrintPatchData.cpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/PrintPatchData.cpp) | Flujo | Presentación por familia. No define una interfaz estable de datos. |
| [SVZ.hpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/SVZ.hpp) | Estructura | Contratos de lectura y escritura. |
| [Utils.hpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/Utils.hpp) | Flujo | Endian, acceso a archivos, tablas y reconstrucción. |
| [WaveformNames.hpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/WaveformNames.hpp) | Estructura | Nombres de ondas para presentación. |
| [miniz.c](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/miniz.c) | Estructura | Dependencia C incluida. Integración, sin auditoría interna. |
| [miniz.h](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/miniz.h) | Estructura | Cabecera de miniz. Versión y contrato. |
| [resource.h](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/resource.h) | Estructura | Identificadores de recursos. |
| [JDTools.manifest](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/JDTools.manifest) | Estructura | Página de códigos de Windows. |
| [JDTools.rc](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/JDTools.rc) | Estructura | Metadatos del ejecutable. |

La raíz contiene además [.gitignore](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/.gitignore), [CMakeLists.txt](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/CMakeLists.txt), [CMakeSettings.json](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/CMakeSettings.json), [JDTools.sln](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools.sln), [readme.md](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/readme.md) y [license.md](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/license.md). El proyecto [JDTools.vcxproj](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/JDTools.vcxproj) permite contrastar los archivos de compilación. No hay un proyecto de biblioteca independiente en estos manifiestos.

## 2. Dependencias y licencias

- [V] C++20, biblioteca estándar, compilador C para miniz y enlazador. El objetivo completo compila miniz.c directamente. SVZ.cpp usa su API para CRC32 y compresión. La cabecera se presenta como miniz.c 2.2.0 y contiene una macro MZ_VERSION distinta. La referencia reproducible es la copia integrada en este SHA. No se resolvió un paquete de sistema. Un lector exclusivo de SVD puede prescindir de miniz separando el código SVZ.
- [V] CMake 3.16 o superior por esa ruta. En Windows se añaden recursos y un manifiesto UTF-8. El proyecto Visual Studio indica v143 y stdcpp20. El README menciona VS 2019 y 2022. Para no depender de una redirección de toolset elegiría VS 2022. No hay SDK de Roland, DAW, servidor, base de datos ni API MIDI entre las dependencias del destino.
- [V] [BSD de tres cláusulas y aviso MIT de miniz](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/license.md). Si se incorpora o adapta código, conservar los avisos, condiciones y exenciones pertinentes en fuente y distribución binaria. No usar la autoría como aval. La licencia del código no documenta permisos sobre bancos comerciales. El mapa adjunto incluye identificación de campos derivada de la cabecera. Los avisos completos se conservan al final.
- [P] Versiones resueltas del compilador, SDK, CRT y binario distribuido sin comprobar. Una caída de GitHub impide adquirir o actualizar la versión, pero la herramienta local no necesita red para procesar bancos.

## 3. Arranque y configuración

[V] [main](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/JDTools.cpp#L190-L270) comprueba tamaños en compilación, interpreta argv, crea una memoria simulada de 24 MiB y vectores para patches y mensajes. La ejecución es secuencial. Los recursos de archivo se cierran al salir de su ámbito. No hay sesión residente, cola MIDI, sincronización entre procesos ni protección contra dos escritores sobre el mismo archivo.

| Entrada | Recorrido y resultado | Prueba pendiente |
|---|---|---|
| list / list-verbose | InputFile → ReadSVD → GetPatchIndex → PrintPatch. Nombres y parámetros en consola | Comparar A11, B42 y D88 con el lector |
| verify | NextSysExMessage → selección Roland DT1 → suma de 7 bits | Comparar un dump conocido y una copia con checksum incorrecto |
| merge | Patches temporales JD-800 o JD-990 → grupos de 64 → WriteSysEx | Comprobar orden y nombres de salida con 65 patches |
| convert syx | Desde PatchVST pasa por Patch800. Los clásicos se cruzan entre sí | Contabilizar pérdidas y comprobar el modelo de salida |
| convert bin / svz | WriteSVZforPlugin o WriteSVZforHardware | Volver a abrir y comparar recuento y destinos |
| convert svd | Leer respaldo destino → insertar → reconstruir SVD | Comparar registro por registro y bloques ajenos |

[V] Se elige el formato de entrada por firma. El destino lo decide el argumento de convert. Las posiciones admitidas son A–D o A11–D88, con minúsculas permitidas en la letra. Omitirla comienza en A11. No encontré configuración por registro, variables de entorno, IP o puertos para el flujo de ejecución. Las rutas dependen del directorio de trabajo si son relativas. Los nombres de salida pueden cambiar cuando hacen falta varios bancos o un setup separado.

## 4. Flujos de datos y arquitectura real

[V] [InputFile.cpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/InputFile.cpp#L8-L68) distingue MThd, SVZa con EXTa o MDLa, VEXP y SVD5. El camino de archivo SysEx bruto busca delimitadores. En SMF recorre pistas y omite eventos ajenos. El propio código avisa de que la continuación de SysEx no está implementada. [JDTools.cpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/JDTools.cpp#L278-L410) agrupa BIN, SVD, SVZ y SDZ bajo JD800VST. La etiqueta agrupada del listado no demuestra un error de detección.

[V] Solo se procesan dumps Roland 41, modelos 3D y 57, comando 12. [WriteSysEx](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/JDTools.cpp#L122-L163) genera DT1 con Device ID 10 hex, tres o cuatro bytes de dirección y fragmentos de hasta 256 bytes. Escribe a un flujo de archivo. No abre DIN o USB. No hay evidencia aquí de RQ1, DT1 ni NRPN del JD-08. Los identificadores internos 3 y 5 de ZenHeader tampoco son un identificador MIDI comprobado.

[V] [Conversión principal](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/JDTools.cpp#L545-L642). JD-990 pasa por JD-800 antes de entrar al modelo moderno. Las rutas modernas entre sí pueden copiar PatchVST directamente, aunque hay normalización del modelo y de MFX. Un MFX diferente de JD Multi puede quedar desactivado. Los registros clásicos sin definir pueden generar sonidos predeterminados. No usar un dump clásico disperso como operación de edición individual.

[V] [ConvertVSTto800](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/ConvertVSTto800.cpp#L103-L205) redondea EQ y aproxima LFO sincronizado a 120 BPM. También hay [pérdidas de panorama, nivel y delay](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/ConvertVSTto800.cpp#L304-L378). En dirección inversa se fijan valores de sincronía y unison, se intercambian ondas 88/89 y hay ajustes de tono específicos. [Convert990to800](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/Convert990to800.cpp#L262-L315) trata estructuras y polaridad de LFO. El formato JD-800 sirve como puente de importación, pero no conserva todas las propiedades del JD-08.

[V] [SVZ.cpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/SVZ.cpp#L189-L301) separa datos de plugin comprimidos y hardware con CRC por patch. El CRC del bloque comprimido incorrecto detiene esa ruta. El del patch individual produce advertencia. ReadSDZ prepara un flujo interno que delega en ReadSVZ. Estas comprobaciones no deben trasladarse automáticamente al SVD.

## 5. Persistencia y mapa de bytes

[V] [Cabeceras](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/SVZ.cpp#L145-L167) y [ReadSVD](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/SVZ.cpp#L302-L364). Los enteros multibyte de este contenedor se interpretan en little endian. El tamaño del directorio se cuenta tras los dos bytes iniciales. La firma empieza en el byte 2. Las entradas comienzan en 16 y miden 16 bytes. Cada una tiene tipo, etiqueta de cuatro caracteres, offset absoluto y longitud. El lector selecciona PATa con DD07. No se debe buscar la cadena en cualquier lugar del archivo.

| Campo desde PATa | Tamaño | Interpretación del lector |
|---|---:|---|
| +0 | 4 | Cantidad de registros N |
| +4 | 4 | 2048 |
| +8 | 4 | 16, propósito desconocido |
| +12 | 4 | 0, propósito desconocido |
| +16 | 2048 × N | Registros consecutivos |

Para un banco completo, índice = 64 × banco + 8 × (fila − 1) + columna − 1, con A = 0. B42 da 89 y D88 da 255. Base del registro = offset absoluto de PATa + 16 + 2048 × índice. El mapa CSV empieza en esa base. Los comentarios del autor que toman CommonPrecomputed como origen requieren añadir 32. Nunca usar estos offsets como direcciones SysEx.

| Bytes inclusivos del registro | Datos |
|---|---|
| 0–15 | Cabecera específica del registro SVD |
| 16–31 | Nombre, 16 bytes, conservar también espacios |
| 32–79 | CommonPrecomputed |
| 80–143 | Efectos A |
| 144–1647 | ToneVSTPrecomputed, incluidos campos desconocidos |
| 1648–1967 | Cuatro ToneVST de 80 bytes |
| 1968–1999 | Efectos B |
| 2000–2016 | Common |
| 2017–2030 | EQ |
| 2031 | Unison |
| 2032–2047 | Cola específica del registro SVD |

[E] Se interpretaron las declaraciones de [JD-08.hpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/JD-08.hpp#L28-L583) sin compilar código. Se expandieron estructuras y arrays compuestos por orden de declaración, con tipos de uno o dos bytes según [Utils.hpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/Utils.hpp). El resultado de 22.352 bytes para PatchVST concuerda con el static_assert. Se excluyeron ZenHeader y empty, sustituidos en el CSV por las dos regiones externas del SVD. Los 1.273 campos o grupos centrales suman 2.016 bytes. Los 1.275 intervalos contiguos cubren 2.048 bytes. Esta prueba de estructura no valida un banco físico.

### Dos representaciones de un mismo ajuste

[D] El [comentario del autor](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/JD-08.hpp#L12-L26) atribuye la copia visible a la interfaz y la precalculada al sonido. El vínculo interno exacto con ZEN-Core es una interpretación suya. [V] La conversión sí calcula ambas copias. [PrintTone](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/PrintPatchData.cpp#L674-L723) muestra el cutoff visible y no verifica la otra copia. Por ello un listado correcto no garantiza coherencia acústica.

| Parámetro | Visible A | Precalculado A | Transformación implementada |
|---|---:|---:|---|
| TVF Cutoff | 1692 | 256 | Cutoff, uint16le |
| TVF Resonance | 1693 | 262 | Resonance, uint16le |
| TVF Envelope Time 1 | 1706 | 814 | TVFEnvTime1, uint16le |
| TVA Level | 1713 | 216 | Copia de un byte |
| Patch Level, global | 2000 | 36 | Copia de un byte |
| Unison, global | 2031 | 1448 | Copia del estado inicializado |

[V/E] [FillPrecomputedToneVST](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/Convert800toVST.cpp#L222-L357) y [tablas](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/PrecomputedTablesVST.hpp#L10-L47). Cutoff[50] = 511 y Cutoff[51] = 521. El dato de pantalla pasaría de 32 a 33 hex y el precalculado de FF 01 a 09 02. Resonance[50] = 510. No usar un escalado lineal común. Los cuatro tiempos de TVF tienen tablas separadas. En cutoff, los offsets por tono son 1692 + 80 × t y 256 + 124 × t, t = 0…3. La envolvente usa otro paso. No extrapolar un único stride a todas las secciones.

[V] [FillPrecomputedLFO](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/Convert800toVST.cpp#L198-L220) usa valores predeterminados para la sincronía. [ConvertPatch800ToVST](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/Convert800toVST.cpp#L472-L505) inicializa zonas completas, aplica lógica específica para solo y portamento y replica EQ. Estas funciones sirven para convertir desde el modelo clásico. Recalcular un patch moderno completo mediante ese camino podría borrar extensiones. Extraer transformaciones por campo y conservar datos sin identificar.

### Lectura del CSV y cruce MIDI

[E] JD08_Mapa_SVD.csv usa UTF-8 con BOM, delimitador punto y coma, índice de tono 0–3 y offsets decimales y hexadecimales. Cada fila indica el origen de la declaración. Los arrays de bytes reservados son una fila por grupo. El tipo refleja el almacenamiento, no siempre la interpretación musical del signo. Los extremos del registro remiten al escritor de SVZ.cpp.

[H] Se asociaron por nombre y función 76 números distintos de los 85 CC de Part en JD-08_reference_eng01_W.pdf, pp. 59–60. Los nombres y los indicadores de transmisión y recepción proceden del manual. La columna CC_hipotesis_dec propone candidatos sin afirmar equivalencia numérica o bidireccional. Los CC 111 y 112 pueden operar sobre selecciones de varios tonos. Comprobar su codificación antes de interpretarlos como booleanos. CC 110 y Patch Level también requieren contraste. No se asignaron CC 1, 7, 11, 64, 66 ni 68–71 a un campo persistente. Los cuatro últimos son solo TX. Una celda vacía no significa que el parámetro sea inaccesible.

## 6. Integridad, errores y recuperación

[V] [MergePatchesIntoSVD](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/JDTools.cpp#L165-L173) preserva un prefijo y, si corresponde, un sufijo de patches lógicos. [WriteSVD](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/SVZ.cpp#L449-L522) recompone la tabla de directorio, escribe los datos válidos de otros bloques y reconstruye todos los registros PATa. Fija los bytes 4, 5, 6, 8 y 2044 y copia los 2.016 bytes centrales. No garantiza igualdad binaria de registros ajenos a la modificación. [D] El autor observó anomalías al omitir PRFa, SYSa o DIFa. No hay aquí una decodificación semántica completa de esos bloques.

| Situación | Evidencia y respuesta propuesta |
|---|---|
| Cabecera no reconocida | ReadSVD devuelve vacío. Conservar archivo y registrar motivo. No adivinar otra revisión. |
| Lectura incompleta | El bucle 355–363 no verifica cada lectura de 2048. Validar N, tamaño disponible y límites del bloque antes de reservar. Exigir lectura exacta. |
| Bloques truncados | WriteSVD puede avisar y omitirlos. El editor debe cancelar la exportación y conservar el original. |
| Falla de escritura | La CLI usa truncamiento en JDTools.cpp 545 y no verifica todas las escrituras. Generar copia temporal, releer, comparar y publicar una versión nueva. |
| Posición final insuficiente | La CLI puede dividir la salida y completar huecos. En el editor rechazar un intervalo que exceda la capacidad salvo operación multibanco explícita. |
| Integridad de SysEx | verify revisa dumps reconocidos. No valida SVD. Los códigos 1, 2 y 3 cubren uso, entrada o datos no válidos y checksum, respectivamente. Un cero no sustituye la relectura. |

[E] Se contrastaron las cuatro tablas de posición de efectos sobre las 24 secuencias. En el índice 8 aparece la combinación 3, 0, 21, 2. [SpectrumPos](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/PrecomputedTablesVST.hpp#L46) no cumple el rango 0–3 esperado por [el selector de cuatro bloques](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/Convert800toVST.cpp#L371-L392). No reutilizar esta tabla sin revisar dicha combinación y cotejar el orden con datos fiables. No se ejecutó esa conversión ni se presupone el resultado en el instrumento.

[D] La [incidencia 6](https://github.com/sagamusix/JDTools/issues/6) recoge fallos históricos de restauración y la importancia del nombre JD08Backup.svd. La [incidencia 7](https://github.com/sagamusix/JDTools/issues/7) recoge una prueba satisfactoria con 0.15 sobre una copia nueva. No demuestra el comportamiento de 0.20. La [incidencia 21](https://github.com/sagamusix/JDTools/issues/21) describe una variante distinta de SVD. Una extensión coincidente no prueba compatibilidad.

**Seguridad local.** No se identificaron credenciales, sockets, servicios, autenticación ni telemetría en el camino revisado. La protección depende de los permisos del sistema. Conservar los bancos privados fuera del repositorio y limitar el acceso a los listados. Tratar toda entrada externa como datos sin verificar. No escribir en el respaldo maestro. Registrar versión, huella, recuento, diferencias, avisos y salida de error. Si se cancela una exportación, aislar el temporal y volver a la última copia cotejada.

## 7. Compilación, ejecución y control de versiones

[P] Procedimiento reproducible para Windows con VS 2022 y herramientas de C++ o un compilador C++20 compatible mediante CMake. El ejemplo usa PowerShell, una copia de revisión ya situada en la raíz y un backup duplicado en pruebas. La compilación no fue ejecutada.

```powershell
git rev-parse HEAD
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
$jd = ".\build\Release\JDTools.exe"
Get-FileHash .\pruebas\JD08Backup.svd
& $jd list .\pruebas\JD08Backup.svd
& $jd list-verbose .\pruebas\JD08Backup.svd
Get-FileHash .\pruebas\JD08Backup.svd
```

[V] La solución incluye Win32 y x64 en Debug y Release. CMakeSettings añade configuraciones ARM64. Declarar una variante no acredita su ejecución. En Windows con Visual Studio, Release usa MultiThreaded en el vcxproj. Comprobar el runtime del binario CMake generado. En Linux, usar cmake -S . -B build -DCMAKE_BUILD_TYPE=Release y cmake --build build. El ejecutable de consola finaliza por operación. No requiere instalación como servicio. Versionar ejecutables en carpetas separadas, ejecutar el corpus antes de actualizar y volver al anterior si cambian resultados sin explicación. Nunca revertir un binario suponiendo que eso deshace escrituras previas.

## 8. Integración propuesta para Delphi 11.3 o Lazarus

[H] Implementar lectura nativa con TFileStream y funciones explícitas ReadUInt16LE y ReadUInt32LE. Comprobar longitudes en 64 bits. Evitar serializar records dependientes de alineación o convertir un nombre de longitud fija como cadena terminada en cero. Guardar un array bruto de 2.048 bytes por registro y exponer vistas tipadas. Preservar el archivo original completo.

| Componente propuesto | Contrato y frontera |
|---|---|
| JD08.SvdReader | Enumerar directorio y registros, comunicar errores de forma estructurada y conservar bytes |
| JD08.Patch | Resolver campo, tono, índice y valor sin depender de puertos ni widgets |
| JD08.Transforms | Aplicar solo conversiones validadas y producir lista de bytes afectados |
| JD08.Midi | Separar CH.A y CH.B de los tonos A–D. Registrar canal, valor CC, tono seleccionado y procedencia |
| JD08.Compare | Informar diferencias por bloque, patch, campo visible y precalculado |
| JD08.Export | Crear una copia, aplicar diferencias permitidas, releer y comparar |

La aplicación debe distinguir el valor guardado en un backup, el observado por MIDI y el solicitado por el usuario. Cambiar de programa no entrega por sí mismo el estado completo. La CLI existente sirve para comparar listados y conversiones históricas. CLI-Anything no aporta una ventaja clara ahora. Tampoco hacen falta MCP, Docker, VPS ni un servicio Windows. Si se incorporan muchas conversiones clásicas, evaluar una biblioteca C++ con ABI C, búferes y longitudes explícitas y sin exponer std::vector a Pascal. Para la primera prueba basta el lector nativo.

### Pruebas y criterios de aceptación

1. [E] Estructuras, tamaño, intervalos y correspondencias candidatas comprobados en esta revisión. Las cuatro rutas de cutoff y resonancia se calcularon por separado. Sin observación de hardware.
2. [P] Dos backups sin cambios. Comparar todo el archivo para aislar metadatos variables. Confirmar firma, directorio, tamaño de PATa, N real y las posiciones primera y última. Si no hay 256, informar la cifra real sin rellenar.
3. [P] Seleccionar únicamente Tone A en una posición de prueba. Guardar cutoff 50, respaldar, cambiar solo a 51, guardar y respaldar. Anotar los valores de panel y capturar CC 3 aparte. Verificar offsets 1692 y 256–257. Si difieren otros bytes, clasificarlos antes de editar. Repetir en B, C y D. No equiparar de entrada el dato CC a la escala de pantalla.
4. [P] Repetir con resonancia, tiempos TVF, nivel, unison y LFO Sync. Asegurar que un cambio de corte no altere campos extendidos. Confirmar selección de tonos y parte por separado.
5. [P] Exportación sin cambios idéntica en cada byte. Edición de un solo campo con cambios limitados al conjunto autorizado. Casos de entrada incompleta o bloque incompatible deben cancelar la salida. No restaurar al instrumento durante estas pruebas.
6. [P] Solo después de validar los archivos, valorar una restauración controlada con respaldo maestro y posición de ensayo, seguida de una nueva lectura y comparación auditiva. Ninguna restauración está incluida en esta revisión.

## ¿Qué podemos aprender de este proyecto, aunque finalmente decidamos no utilizarlo?

La representación musical, el almacenamiento y el transporte MIDI deben validarse por separado. Una interfaz puede mostrar el valor deseado aunque el sonido utilice otra copia. Un archivo puede abrir correctamente aunque se hayan regenerado bytes externos al patch objetivo. El mejor ensayo inicial es una modificación mínima con predicción de offsets, relectura y comparación. Es una práctica reutilizable en los editores D-110 y JV-2080, cada uno con sus propios protocolos.

## Recomendaciones por prioridad

Estimaciones orientativas para una persona familiarizada con Pascal y MIDI, con entorno disponible. No incluyen desarrollo de la interfaz completa.

| Prioridad | Acción, evidencia e impacto | Esfuerzo y requisito | Aceptación |
|---|---|---|---|
| P0 | Aislar el backup y bloquear escritura directa. El escritor reconstruye registros y trunca el destino. Evita pérdidas. | 2–4 h, copia propia | Original intacto tras éxito, cancelación y error |
| P0 | Revisar SpectrumPos antes de reutilizar la conversión de efectos. Evita trasladar una inconsistencia comprobada. | 2–4 h, orden de efectos contrastado | 24 permutaciones válidas y resultado musical comprobado |
| P1 | Crear lector y comparador SVD. ReadSVD y el CSV proporcionan el mapa inicial. Permite navegar el banco. | 1–2 días, respaldo real | Todas las posiciones reales coinciden con el listado y el guardado neutro es idéntico |
| P1 | Medir cutoff en cuatro tonos. Las dos copias tienen pasos diferentes. Conecta archivo y MIDI. | 2–4 h, JD-08 y monitor MIDI | Cuatro parejas de offsets verificadas y escala CC registrada o marcada desconocida |
| P2 | Extraer transformaciones validadas y exportar de forma selectiva. Evita perder extensiones por conversión clásica. | 3–6 días para el primer grupo, corpus diferencial | Cambios acotados, relectura correcta y cobertura de errores |
| P3 | Añadir intercambio JD-800 y JD-990 mediante CLI fijada. Aprovecha los conversores existentes. | 1–3 días, bancos autorizados | Avisos visibles y ninguna conversión con pérdidas sustituye el original |

## Avisos de terceros

Se incluyen los avisos de la revisión estudiada para acompañar el mapa derivado. El nombre del autor identifica la fuente y no implica respaldo al editor.

```text
JDTools is released under the 3-clause BSD license:

Copyright (c) 2022 - 2026, Johannes Schultz
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright
   notice, this list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright
   notice, this list of conditions and the following disclaimer in the
   documentation and/or other materials provided with the distribution.
3. Neither the name of the copyright holder nor the
   names of its contributors may be used to endorse or promote products
   derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.



JDTools makes use of miniz, which is released under the MIT license:

Copyright 2013-2014 RAD Game Tools and Valve Software
Copyright 2010-2014 Rich Geldreich and Tenacious Software LLC

All Rights Reserved.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

