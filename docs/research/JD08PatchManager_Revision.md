# JD08PatchManager y la copia selectiva de sonidos del JD-08

**Revisión exhaustiva · Editores MIDI · 22 de diciembre de 2026**

## Resumen ejecutivo

**Decisión propuesta.** Para trasladar un sonido entre respaldos compatibles, copiar su registro de 2.048 bytes sin interpretarlo. Para modificar un parámetro, usar otra operación que conozca sus representaciones y dependencias. El primer caso conserva automáticamente las dos copias de los parámetros. El segundo exige comprobar que ambas sean coherentes.

[V] JD08PatchManager trabaja sobre dos imágenes de archivo en memoria. Modifica un registro del destino y luego escribe la imagen completa al guardar. Mantiene el directorio, el espacio entre bloques y los datos ajenos a la operación mientras las posiciones sean válidas y la longitud no cambie. No hay acceso directo al sintetizador. No hay relectura posterior ni comparación automática del archivo escrito.

[E] Un modelo independiente verificó cuatro traslados en datos sintéticos. El cruce de esquemas cubrió los 2.016 bytes centrales. Hay 112 diferencias de signo y 49 de identificación del campo. Los dos mapas comparten origen. La coincidencia estructural no es una segunda validación del hardware.

## Identificación y alcance

- [Repositorio](https://github.com/NilsKr/JD08PatchManager) de NilsKr. Nils Kronert figura como autor. Rama main, [commit 50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636](https://github.com/NilsKr/JD08PatchManager/commit/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636), 3 de enero de 2024. Público, sin archivar según los metadatos consultados. Historial recuperado de 23 commits, octubre de 2023 a enero de 2024. La relación de fork no quedó verificada. La procedencia de la definición desde JDTools consta expresamente en el archivo.
- [V] La constante VERSION vale 1.1. El [historial de cambios](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/changelog.txt) identifica esa versión como aún no publicada. La captura principal muestra 1.0.4. No asumir que el ejecutable descargable tenga las prestaciones de main. No se pudo cotejar la página de releases ni se ejecutó el binario.
- [V] Evidencia directa en código o artefactos. [D] Declaración del autor o de usuarios. [E] Cálculo o prueba propia. [H] Hipótesis o diseño. [P] Pendiente. Las líneas enlazadas pertenecen al mismo commit.
- El inventario se obtuvo de la raíz pública y los diez archivos se leyeron mediante el conector de GitHub fijado al SHA. No se modificó el proyecto ni se instalaron dependencias. No se ejecutó el programa de terceros. Los ensayos propios usan memoria local, sin datos de usuario ni instrumentos conectados.

### Inventario y matriz de cobertura

| Archivo | Alcance revisado | Comprobación o limitación |
|---|---|---|
| [patchmanager.py](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/patchmanager.py) | App, PatchFile, ButtonBar, eventos y disco | Lectura estática completa del flujo principal, modelo independiente de desplazamientos |
| [patchdiffviewer.py](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/patchdiffviewer.py) | Parser, árbol de campos y filtros | Recorrido estático. Pendiente comportamiento visual con Tk |
| [preferences.py](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/preferences.py) | Lectura y guardado de propiedades | Trazado de rutas, valores por defecto y persistencia |
| [JD-08.patchdef](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/JD-08.patchdef) | Definición textual derivada de JDTools | Expansión independiente y cotejo con JD08_Mapa_SVD.csv |
| [README.md](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/README.md) | Uso, limitaciones, instalación y atribución | Contrastado con rutas reales |
| [changelog.txt](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/changelog.txt) | Evolución 1.0–1.1 | Distingue versión en código de publicación |
| [LICENSE](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/LICENSE) | GPL v3 | El encabezado del programa permite v3 o posterior |
| [.gitignore](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/.gitignore) | Exclusiones de desarrollo | Sin papel en ejecución |
| [screenshot.png](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/screenshot.png) | Dos listas con copia A1:8 → C1:1 | Inspección visual. Selección posterior C1:2 |
| [screenshot2.png](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/screenshot2.png) | Visor de diferencias | Inspección visual. Presenta nombres, efectos y campos por tono |

No se observaron pruebas automatizadas, módulos MIDI, manifiestos de empaquetado, archivos de bloqueo, submódulos ni flujos CI en ese inventario. No se revisaron las dependencias de sistema internamente.

## 1. Dependencias y reutilización

[V] [Importaciones](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/patchmanager.py#L21-L35). Python 3 con sintaxis de f-strings, os, sys, struct y tkinter con ttk, messagebox, filedialog y simpledialog. El visor usa tkinter.font. Los módulos propios son Preferences y PatchDiffViewer. El archivo de definición se lee como texto al abrir la comparación. JDTools no se carga como ejecutable ni como biblioteca.

| Dependencia | Procedencia y función | Si falta |
|---|---|---|
| Python 3 y biblioteca estándar | Intérprete local. Distribución Python bajo sus avisos PSF. Versión mínima exacta no fijada | No arranca desde fuente |
| tkinter → _tkinter → Tcl/Tk y entorno gráfico | Integración gráfica del sistema, con avisos propios de Tcl/Tk. Linux puede requerir el paquete de Tk por separado | Falla importación o creación de Tk. No hay modo sin interfaz |
| JD-08.patchdef | Recurso local derivado de JD-08.hpp | El gestor puede copiar. El visor no dispone del esquema y registra errores |
| patchmanager.cfg | Preferencias opcionales en directorio de trabajo | Valores iniciales si falta. Guardado requiere acceso de escritura |
| SVD | Archivo local del usuario | Sin archivos se abre la interfaz. La lógica de selección depende de los dos paneles |

[P] No hay versiones fijadas del entorno instalado ni inventario de componentes del binario Windows. El equipo físico solo interviene al obtener y restaurar backups fuera del programa. La aplicación no requiere red durante el trabajo normal.

[V] El código declara GPL-3.0-or-later. [La definición](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/JD-08.patchdef#L1-L9) acredita a JDTools bajo BSD de tres cláusulas. Para nuestro editor propongo programar el mecanismo en Pascal a partir de las invariantes del formato y mantener la trazabilidad de la fuente de las estructuras. Antes de distribuir código adaptado, revisar los avisos de cada componente y las condiciones de la distribución elegida.

## 2. Entrada, eventos y ciclo de vida

[V] La [última línea](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/patchmanager.py#L571-L572) crea App directamente. Importar patchmanager como módulo también inicia la GUI. [App](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/patchmanager.py#L97-L145) carga preferencias, toma hasta dos argumentos posicionales, crea paneles conectados mediante otherFile y entra en mainloop. La precarga tiene lugar al final de create_widgets. Los argumentos solo abren archivos. No hay una orden de consola para efectuar una copia.

| Acción | Ruta | Efecto |
|---|---|---|
| Abrir | onBrowse → canClose → tryFile → loadFile → populateList | Carga imagen, duplica original y enumera 256 posiciones |
| Seleccionar | ButtonRelease o flechas → onPatchClick | Actualiza cursel si ambos paneles tienen archivo |
| Copiar | ButtonBar, doble clic o espacio → copyPatchFrom → getPatch → updatePatch → setPatch | Cambia el registro en RAM y avanza el destino |
| F2 | onRename → setPatchName → updatePatch | Sustituye el campo de nombre y avanza |
| d | onKeyUp → openDiffWindow → setPatches → dumpStruct → populate | Compara los registros seleccionados en un Treeview |
| Revertir | onRevert / onRevertAll → getOriginalPatch | Recupera un registro o la referencia completa del panel |
| Guardar | onSave → open en wb → write → close | Reescribe la imagen del panel |
| Cerrar | WM_DELETE_WINDOW → canClose en cada panel → destroy | Puede preguntar por cambios pendientes |

[V] [Selección y teclas](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/patchmanager.py#L282-L320). Con un único archivo, la lista puede mostrar una selección visual sin actualizar cursel. F2 presupone un índice. Probar también el caso de selección vacía. [Incidencia 2](https://github.com/NilsKr/JD08PatchManager/issues/2) documenta un problema histórico de navegación. La [incidencia 3](https://github.com/NilsKr/JD08PatchManager/issues/3) trata los atajos. La pantalla de diferencias reutiliza una ventana global y recibe una nueva instantánea al pulsar d. No sincroniza el árbol automáticamente con cualquier edición posterior.

## 3. Flujo binario de una copia

### Apertura y búsqueda del bloque

[V] [loadFile](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/patchmanager.py#L467-L486) comprueba existencia y tamaño mínimo 0x001E8800, equivalente a 2.000.896 bytes. Carga todos los bytes y exige 4E 00 53 56 44 35 al comienzo. Los dos primeros bytes describen una longitud de 78 en little endian. La firma SVD5 ocupa los siguientes cuatro. Esta condición limita los archivos aceptados a una disposición concreta.

[V] [getPatchSectionOffset](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/patchmanager.py#L372-L384) recorre las posiciones 0, 16, 32, 48 y 64. La primera es la cabecera. Las otras cuatro pueden contener entradas de directorio. Compara los primeros cuatro bytes con PATa y toma los bytes 8–11 de esa entrada como entero nativo con signo. Si no encuentra PATa, escribe un aviso y usa 0x168260. Ese número es una vía de reserva de esta aplicación, nunca una dirección universal.

[V] No comprueba DD07, longitud declarada de PATa, número de registros, tamaño de registro, límites ni solapamientos. Las constantes JD_SIG y JX_SIG están declaradas pero no se usan para autorizar la copia. getSynthName lee una posición fija y su llamada está comentada. La [incidencia 1](https://github.com/NilsKr/JD08PatchManager/issues/1) documenta el cambio de tamaño nativo de long a int en Debian. Para nuestro lector es preferible UInt32 little endian explícito.

### De la posición musical al intervalo

Índice = 64 × banco + 8 × (fila − 1) + columna − 1. A vale 0 y D vale 3. El gestor muestra B4:2 donde JDTools utiliza B42. Ambos designan el índice 89.

Inicio del registro = posición absoluta de PATa + 16 + 2048 × índice.

Los primeros 16 bytes después del comienzo de PATa pertenecen a la cabecera de la sección. Los siguientes 16 son el prefijo del primer registro. El nombre de cada patch ocupa 16 bytes en el desplazamiento 16 del registro. Son tres referencias distintas.

[V] [getPatch, setPatch y copyPatchFrom](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/patchmanager.py#L383-L425) calculan cada lado con su propio archivo. El origen se obtiene de data, por lo que incluye cambios aún no guardados. Se extrae una porción de hasta 2.048 bytes. El destino copia la longitud recibida byte a byte. En archivos válidos se reemplaza exactamente un registro. La lista muestra el nombre anterior si difiere el contenido y después de D8:8 vuelve a A1:1. Un patch modificado puede conservar el mismo nombre que el original.

| Región relativa | Bytes | Tratamiento al copiar |
|---|---:|---|
| 0–15 | 16 | Se traslada el prefijo del origen |
| 16–31 | 16 | Se traslada el nombre |
| 32–2031 | 2000 | Se trasladan controles, efectos, valores precalculados y datos sin identificar |
| 2032–2047 | 16 | Se traslada también la cola |
| Fuera del registro | Resto del archivo | Se conserva el contenido del destino en una copia correctamente acotada |

[H] Un registro completo evita recalcular parámetros. La independencia de los 32 bytes exteriores respecto de la posición, firmware o dispositivo requiere prueba. Una referencia externa a la posición podría seguir apuntando al mismo número y sonar de otra forma. Preservar los bytes de un patrón no garantiza que conserve el sonido tras sustituir el patch.

## 4. Arquitectura y configuración

[V] El proceso es local, con un único bucle Tk. Cada PatchFile reúne acceso a disco, estado, interfaz, números de banco y manipulación binaria. En el caso de dos archivos de tamaño mínimo se mantienen cuatro imágenes de 2.000.896 bytes, algo más de 7,6 MiB, antes de contar widgets y temporales. Las dos referencias otherFile son recíprocas. prefs, buttonBar, ctrlPressed y diffWindow son globales. La carga, el guardado y la regeneración de listas bloquean el bucle mientras se ejecutan. No se ve coordinación con otro proceso que edite el mismo archivo.

[V] [Preferences](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/preferences.py#L3-L61) lee texto clave=valor relativo al directorio actual. Si encuentra varias entradas usa la primera coincidencia. Trata # como comienzo de comentario. Las rutas que contienen # o = pueden perder parte del valor. La apertura por argumentos evita el diálogo. defaultdir vale inicialmente el directorio actual. DiffsOnly, ShowUnknown y ShowPrecomputed arrancan en 0. [Los filtros](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/patchdiffviewer.py#L65-L83) escriben la configuración. Cambiar solo el directorio llama a setValue, sin guardado inmediato visible. No hay uso observado de registro de Windows, puertos, credenciales o endpoints.

## 5. Comparador y contraste independiente

[V] [readStructs y readStruct](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/patchdiffviewer.py#L210-L277) interpretan una notación simplificada similar a C++. [dumpStruct](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/patchdiffviewer.py#L302-L364) recorre estructuras y arrays con índice acumulado. Entiende uint8_t, char y uint16le escalar. Los arrays de uint16le están expresamente pendientes. Los bloques precalculados ocultos se recorren igualmente para mantener la posición. ShowUnknown se basa en el texto del nombre. Los campos con otras etiquetas inciertas pueden aparecer como si fueran conocidos.

[E] Se interpretó JD-08.patchdef con un lector propio de declaraciones, sin importar módulos del repositorio. Se expandieron arrays de estructuras por índice. Se dejaron agrupados los arrays de bytes. Se comparó cada intervalo con el CSV previo JD08_Mapa_SVD.csv derivado de JDTools 0.20. La referencia de contraste es [JD-08.hpp](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/JD-08.hpp).

| Resultado entre los offsets 16 y 2031 | Entradas |
|---|---:|
| Mismo desplazamiento, ancho, nombre y tipo | 1.112 |
| Misma posición y nombre, cambia signo | 112 |
| Misma posición y tipo, cambia denominación | 49 |
| Distinto offset o tamaño | 0 |
| Total de campos o grupos centrales | 1.273 |

La definición del visor ocupa 2.032 bytes, con cinco campos al principio que interpreta como ZenHeader. [El propio esquema](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/JD-08.patchdef#L530-L541) comenta que esa cabecera no está presente en patches de hardware. No asignaría semántica de plugin al prefijo SVD. La cola de 16 bytes queda fuera del visor. Dos registros que solo difieran allí pueden verse idénticos. La copia sí incluye esa cola.

**Signo.** Los 112 cambios son uint8_t en el visor frente a int8_t en JDTools, 28 por tono. En pitchFine del primer tono, offset 1673, FF representa 255 como byte sin signo y −1 como entero de ocho bits con signo. La representación musical de pantalla aún puede requerir otra transformación. El visor compara bien la desigualdad de bytes, pero los valores presentados pueden resultar engañosos.

**Semántica.** En el offset 80, unknown48_5D corresponde a mfxType. Los otros 48 campos son cuatro bloques de 12 bytes desde 324, 448, 572 y 696. El esquema los llama cs5 y el propio [comentario de la línea 126](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/JD-08.patchdef#L126) cuestiona esa identificación. JDTools 0.20 los marca desconocidos. No habilitar una quinta fuente de modulación basándose en esa etiqueta.

El CSV adjunto contiene las 161 discrepancias, con rutas y números de línea. Su origen compartido impide interpretar las coincidencias como confirmación independiente del instrumento.

## 6. Persistencia, recuperación y seguridad defensiva

[V] [onSave y onRevertAll](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/patchmanager.py#L239-L281). Salvar en la misma ruta sustituye orig por una copia de data antes de revertir la vista. Guardar en otra ruta cambia el nombre del archivo asociado al panel, conserva orig anterior y llama igualmente a onRevertAll. Por tanto, tras Guardar como, el archivo nuevo puede contener B mientras la pantalla recupera A. Si luego se edita C y se guarda en la nueva ruta, pueden perderse los cambios de B. Esta conclusión se obtiene del flujo estático, sin prueba interactiva.

| Riesgo observado | Efecto posible | Decisión propuesta |
|---|---|---|
| PATa ausente o modelo no validado | Copia sobre ubicación equivocada o entre JD y JX | Rechazar estructura ambigua. Comprobar ambos archivos por separado |
| Porción de origen corta | setPatch usa su longitud y puede dejar una mezcla | Exigir exactamente 2.048 antes de cambiar memoria |
| [Nombre por caracteres](https://github.com/NilsKr/JD08PatchManager/blob/50a72cc8e0bef7a8ec2ae7d51f8b8a1331cde636/patchmanager.py#L443-L457) | UTF-8 variable redimensiona el bytearray | Validar longitud en bytes y no truncar secuencias. Conservar nombres originales sin normalizar |
| Guardado wb y diálogo asksaveasfile | Truncamiento previo a completar el guardado | Pedir ruta, crear temporal aparte y releer antes de publicar |
| Misma ruta en ambos paneles | La última instantánea puede sobrescribir cambios previos | Detectar identidad física y cambios externos |
| canClose devuelve verdadero tras llamar a onSave | Una cancelación interna puede no detener el cierre | Exigir resultado explícito guardado, cancelado o error |
| Sin historial multinivel | Revertir solo recupera la referencia del panel | Mantener comandos reversibles y versiones originales |
| Preferencias y diagnóstico en consola | Pueden quedar rutas locales expuestas | Registro mínimo y configuración por usuario |

No se observaron autenticación, servicio de red, cifrado, acceso directo a MIDI o privilegios especiales. La frontera de confianza está en los archivos y el directorio desde donde se resuelve el esquema. La aplicación debe funcionar como usuario normal y conservar los respaldos maestros fuera del destino de escritura. Sin datos válidos se debe poder inspeccionar un error sin habilitar la exportación.

## 7. JDTools frente a JD08PatchManager

| Operación | PatchManager 1.1 | JDTools 0.20 |
|---|---|---|
| Ubicar PATa | Cinco posiciones, búsqueda por tipo, reserva fija | Directorio según tamaño y comprobación DD07 al leer |
| Cantidad de sonidos | 256 fijos | Recuento leído de la cabecera y lógica de bancos en la CLI |
| Registro | Copia íntegra de 2.048 bytes | Se copian 2.016 bytes centrales y se reconstruyen extremos |
| Directorio | Se conserva la imagen destino | Se recalculan posiciones y tamaños al escribir |
| Otros bloques | Quedan en la imagen original del destino | Se copian bloques admitidos por el escritor |
| Transformación de sonidos | No convierte formatos | Convierte entre familias y puede normalizar parámetros |
| Comparación | Árbol visual incompleto | Listado de datos interpretados |
| Validación de igualdad tras guardar | No localizada | No localizada en WriteSVD |

[V] Se volvió a comprobar [WriteSVD](https://github.com/sagamusix/JDTools/blob/1c5cb4edba43655849398944239794dcaf277de7/JDTools/SVZ.cpp#L449-L522). Fija bytes 4, 5, 6, 8 y 2044 del registro reconstruido y copia el intervalo 16–2031. Una copia íntegra es preferible para el primer ensayo entre respaldos de la misma unidad. La validez cruzada entre dispositivos sigue pendiente.

## 8. Construcción, arranque y ensayos

[D] Python 3 y Tk. El autor indica desarrollo bajo Windows y pruebas en Mint 21.1. [La incidencia 5](https://github.com/NilsKr/JD08PatchManager/issues/5) contiene una propuesta comunitaria para macOS. El ensayo informado en Debian cubre apertura, sin acreditar exportación ni restauración. El README advierte sobre JD/JX y la exactitud del visor.

[P] Procedimiento futuro desde una copia revisada, usando dos duplicados desechables fuera del repositorio y ejecutando desde la raíz para resolver el esquema.

```powershell
git rev-parse HEAD
py -3 -m tkinter
py -3 patchmanager.py ..\lab\Origen.svd ..\lab\Destino.svd
```

En Linux, sustituir py -3 por python3. El arranque abre la ventana. Seleccionar destino, seleccionar origen y copiar. Antes de guardar, comprobar que el archivo en disco conserva su huella. Guardar en un duplicado, cerrar y reabrir el resultado desde disco. Para la prueba de Guardar como, comparar también el panel inmediatamente después de guardar. La reversión consiste en retirar el archivo de ensayo, volver al respaldo intacto y usar la revisión fijada. No hay un despliegue de servidor que mantener.

### Ensayo local independiente

[E] Python 3.12.16 en Linux x86_64. Se construyeron dos buffers sintéticos de 2.000.896 bytes con PATa en posiciones distintas, 0x140000 y 0x168260. Cada registro tenía un patrón distinto. Se extrajo el intervalo de origen, se sustituyó el del destino y se comprobó prefijo, contenido, sufijo y reversión. No son backups restaurables. No se ejecutó la GUI ni el cargador original.

| Origen → destino | Índice destino | Rango inclusivo de destino en este ensayo | Resultado |
|---|---:|---|---|
| A18 → C11 | 128 | 0x1A8270–0x1A8A6F | Correcto |
| A11 → B42 | 89 | 0x194A70–0x19526F | Correcto |
| D88 → A11 | 0 | 0x168270–0x168A6F | Correcto |
| A11 → D88 | 255 | 0x1E7A70–0x1E826F | Correcto |

En estas cuatro muestras cambiaron 2.048 bytes deliberadamente distintos. Con bancos reales pueden cambiar de cero a 2.048. El criterio correcto es igualdad exacta del registro final con el origen y ausencia de cambios exteriores. Un segundo ensayo rellenó nombres hasta 16 caracteres antes de codificar. Piano ocupó 16 bytes. Mañana y Música ocuparon 17. El reemplazo directo aumentó la longitud del buffer en un byte en cada caso.

**Reproducción del modelo de prueba**. Este fragmento propio solo usa memoria, sin leer ni escribir archivos.

```python
from struct import pack_into,unpack_from
def banco(pos,sal):
 b=bytearray([sal])*0x1e8800
 b[:80]=bytes(80)
 pack_into('<H4s',b,0,78,b'SVD5')
 pack_into('<4s4sII',b,48,b'PATa',b'DD07',pos,16+256*2048)
 pack_into('<4I',b,pos,256,2048,16,0)
 for i in range(256):
  a=pos+16+i*2048
  b[a:a+2048]=bytes([(sal+i)%256])*2048
 return b
def start(b,i):
 return unpack_from('<I',b,56)[0]+16+2048*i
s=banco(0x140000,17)
d=banco(0x168260,200)
for i,j in [(7,128),(0,89),(255,0),(0,255)]:
 a,b=start(s,i),start(d,j)
 old=bytes(d)
 d[b:b+2048]=s[a:a+2048]
 assert old[:b]==d[:b] and old[b+2048:]==d[b+2048:] and s[a:a+2048]==d[b:b+2048]
 print(i,j,hex(b),hex(b+2047),sum(x!=y for x,y in zip(old,d)))
 d[b:b+2048]=old[b:b+2048]
 assert d==old
for nom in ('Piano','Mañana','Música'):
 z=d[:];a=start(z,7)+16;z[a:a+16]=nom.ljust(16).encode('utf-8')
 print(nom,len(z)-len(d))
print('OK')
```

## 9. Diseño para nuestro editor

[H] Implementaría un núcleo independiente en Delphi o FPC. La GUI opera con índices y un historial de acciones. Evitaría acoplar la manipulación de archivos a los eventos de dos listas.

1. **SvdReader** lee estructura y tamaños en little endian, valida límites, modelo, bloque único y cantidad real. Un esquema desconocido abre en inspección, sin escritura.
2. **PatchStore** conserva una imagen base y una de trabajo. CopySlot opera sobre 2.048 bytes completos. RenameSlot acepta exactamente 16 bytes después del relleno, inicialmente ASCII imprimible como política conservadora pendiente de prueba. EditParameter queda separado.
3. **PatchDiff** compara primero los 2.048 bytes, luego añade nombres y tipos. Mostrar diferencias físicas sin etiqueta, offsets absolutos y relativos y los dos valores en bruto. Los filtros nunca deciden si se acepta el guardado.
4. **ExportVerified** crea un archivo nuevo temporal en el mismo volumen, comprueba escritura y cierre, relee y compara con el plan. Solo entonces publica una versión nueva y cambia la referencia del panel. Si hay error o cancelación, el panel y el respaldo permanecen intactos.

El comparador puede servir a varias familias de Roland si cada familia mantiene su propio descriptor. La CLI de JDTools aporta contraste para nombres y parámetros. Automatizar ventanas con CLI-Anything añade una capa innecesaria cuando podemos implementar la operación sobre bytes. Tampoco se justifica un servicio, contenedor, MCP o dependencia de red para esta fase.

## ¿Qué podemos aprender de este proyecto, aunque finalmente decidamos no utilizarlo?

Separar la unidad de transferencia de la unidad de interpretación. Para copiar basta conocer con certeza la frontera de un registro compatible. Para editar hay que conocer las relaciones internas. Para verificar hay que comparar todo el archivo, incluidos los bytes que aún no sabemos interpretar. Un tercer aprendizaje es que la referencia para deshacer debe corresponder al último archivo verificado, no a una ruta que acaba de cambiar.

## Recomendaciones por prioridad

Las estimaciones son de implementación local para una persona familiarizada con Pascal, sin incluir diseño gráfico ni tiempos de restauración.

| Prioridad | Acción, origen e impacto | Esfuerzo y requisito | Criterio de aceptación |
|---|---|---|---|
| P0 | Eliminar el fallback y comprobar JD frente a JX. getPatchSectionOffset y loadFile admiten ambigüedad | 3–5 h, muestras propias o sintéticas | PATa ausente, repetido, incompatible o incompleto no permite escritura |
| P0 | Guardado en versión nueva con relectura. onSave puede separar pantalla y disco | 4–6 h, almacenamiento local | Cancelación, error y Guardar como mantienen referencias coherentes y original intacto |
| P1 | CopySlot y reversión completas. getPatch y setPatch explican la operación mínima | 3–5 h, lector validado | Los cuatro ensayos pasan sobre duplicados. Cero cambios exteriores |
| P1 | Renombrado de longitud fija. El ensayo UTF-8 evidencia el desplazamiento | 1–2 h, política provisional de caracteres | El tamaño no cambia y las diferencias se limitan a 16–31 |
| P2 | Comparador binario y semántico con campos inciertos visibles. Hay 161 diferencias entre mapas | 1–2 días, CSV y dos muestras | Detecta también cambios en la cola y presenta bruto y signo |
| P3 | Evaluar traslado entre unidades y edición de parámetros con sus copias precalculadas | 1–3 días por primera familia de parámetros, backups controlados | Se documentan offsets, diferencias y resultado tras relectura. Sin restauración automática |

