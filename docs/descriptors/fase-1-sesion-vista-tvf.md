# Fase 1: sesión simulada y una vista TVF del D-110

## Objetivo y límites

Definir una primera entrega ejecutable que permita abrir una vista TVF editable en Lazarus, consultar el descriptor del D-110, cargar datos de demostración locales y editar cutoff y resonancia en dos instancias de partial dentro de una misma sesión.

Este documento es una propuesta de implementación y pruebas. Su publicación no implementa el prototipo. Se mantiene la fase 0 de preparación y comprobación del proyecto descrita en [el plan general](primer-prototipo-tvf-simulado.md).

La sesión es simulada en el sentido de que sus datos viven en memoria. En esta fase no simula tramas MIDI, no abre puertos y no representa el estado de un D-110 físico. La lectura y escritura simuladas a nivel de protocolo corresponden a una fase posterior. Un valor localmente aplicado no significa que el instrumento lo haya recibido ni confirmado.

## Escenario de referencia

- Una sesión de D-110 y una vista TVF.
- Contexto inicial de demostración: parte 2 y partial seleccionable 1 o 2. La parte queda fija durante esta fase.
- Parámetros del descriptor `models/roland/d-110/model.descriptor.json`:
  - `tone.partial.tvf.cutoff`: entero de 0 a 100, paso 1.
  - `tone.partial.tvf.resonance`: entero de 0 a 30, paso 1.
- Valores sintéticos para una acción explícita «Cargar datos de demostración»:

| Instancia | Cutoff | Resonancia | Procedencia |
|---|---:|---:|---|
| Parte 2, partial 1 | 40 | 10 | Datos locales de demostración |
| Parte 2, partial 2 | 50 | 20 | Datos locales de demostración |

Los números son ejemplos de prueba, no valores de fábrica ni lecturas del equipo. Antes de cargarlos, los valores son desconocidos. Al cargar de nuevo los datos, se debe advertir y pedir confirmación si se reemplazarían ediciones sin aplicar; si no existen, la carga es directa.

## Componentes previstos

Los nombres y archivos son provisionales y se decidirán al iniciar la implementación. Las responsabilidades son el contrato, no una obligación de crear una unidad Pascal por cada fila.

| Pieza | Responsabilidad en fase 1 | Límite |
|---|---|---|
| Contenedor principal | Abrir y cerrar una vista, mostrar que trabaja con sesión simulada y conservar su referencia. | No gestiona puertos ni manda mensajes. |
| Vista TVF D-110 | Formulario LCL independiente y editable en el diseñador: selector de partial, cutoff, resonancia, estado y acciones. | No guarda una segunda copia autoritativa del estado ni conoce bytes MIDI. |
| Cargador y validación del descriptor | Localizar el archivo, comprobar formato y obtener los dos parámetros y sus dominios. Resolver rutas configurables sin rutas absolutas de desarrollo. | Lee el subconjunto necesario; no promete compatibilidad con cualquier versión o descriptor. |
| Adaptador de presentación y vínculos | Relacionar los controles del formulario con los identificadores semánticos y el contexto activo; utilizar los rangos del descriptor. | Soporta solo el subconjunto necesario de la presentación 0.1 existente. No implementa un intérprete genérico de condiciones. |
| Sesión en memoria | Mantener por instancia valores aplicados locales, procedencia, versión local y borradores. Validar operaciones y emitir cambios. | No es un dispositivo ni confirma estados físicos. |
| Datos de demostración | Proporcionar el conjunto explícito de valores sintéticos anterior mediante una acción del usuario. | No se presenta como lectura MIDI ni inventa mensajes de protocolo. |
| Suscripciones | Propagar cambios de la sesión a la vista y liberar las suscripciones al cerrar. | Una sola vista; concurrencia entre vistas y resolución de conflictos se desarrollan después. |
| Diagnóstico visible | Mostrar errores de descriptor o vínculo, valores desconocidos y procedencia local. | Sin sistema completo de trazas MIDI. |

### Formulario y controles

La vista se plantea como un **formulario independiente**, acorde con el diseño del contenedor. Su integración concreta con el formulario principal debe comprobarse en la fase 0 con la versión y plataforma de Lazarus utilizadas. Conservar su archivo de diseño LCL editable. No se presupone que una técnica de incrustación funcione igual en todas las plataformas.

Para comenzar bastan controles LCL estándar: un selector de partial, controles numéricos para cutoff y resonancia, indicaciones de valor y estado, y acciones de cargar, aplicar y descartar. La disposición vive en el diseñador. Una tabla de vínculos de la vista, mantenida en un único lugar, relaciona cada control con su identificador de presentación y de parámetro; se valida al crear la vista. Esto permite posponer componentes propios y paquetes instalables del IDE.

Se parte de `models/roland/d-110/tvf.presentation.json` como presentación 0.1 de referencia y se concreta un adaptador limitado a estos dos controles. Antes de implementarlo se verificará qué campos de esa presentación y del descriptor son necesarios y cómo expresar el contexto. Una versión, referencia o característica necesaria que el adaptador no entienda debe producir un diagnóstico explícito, sin sustituir el parámetro por otro ni usar rangos alternativos ocultos. No se afirma compatibilidad automática con una futura presentación 0.2.

## Estado y comportamiento

La clave lógica de una instancia incluye sesión, parámetro, parte y partial. Cambiar de partial cambia la instancia mostrada, no el identificador semántico del parámetro. La sesión conserva por instancia:

- Valor local aplicado y su procedencia; inicialmente desconocidos.
- Borrador, cuando exista, y estado de validación.
- Versión o revisión local para notificar cambios de manera ordenada.

El control numérico no debe representar un valor desconocido como si fuese cero. Puede mostrar una indicación separada de «desconocido» y permanecer deshabilitado hasta que se carguen datos; con los datos cargados puede editarse dentro de los límites del descriptor.

| Acción | Resultado esperado |
|---|---|
| Abrir | Sesión vacía; parámetros desconocidos y procedencia indicada. No se abre ningún puerto. |
| Cargar datos de demostración | Se cargan las cuatro cifras de la tabla y se indica su origen local. Se protegen borradores pendientes antes de sustituirlos. |
| Editar | Se crea o cambia un borrador de la instancia activa. Se valida contra el dominio del descriptor. |
| Cambiar partial | Se muestra el estado de la instancia elegida. Los borradores de cada partial se conservan; cambiar de selección no aplica cambios. |
| Aplicar localmente | Los borradores válidos del partial activo pasan a valores aplicados locales. Se incrementa la revisión y se actualiza la vista. No hay envío ni confirmación del dispositivo. |
| Descartar | Se eliminan los borradores del partial activo y se vuelven a mostrar sus valores aplicados locales. |
| Cerrar vista | Se cancelan las suscripciones. Si hay borradores pendientes, se pregunta antes de descartarlos. |

El botón «Aplicar localmente» se habilita solo cuando existe al menos un borrador válido y ninguno de los borradores del partial activo es inválido. La aplicación de los dos parámetros del partial se entiende como una sola operación local. «Descartar» afecta a todos los borradores del partial activo. La recarga afecta a toda la sesión y por ello protege los borradores de ambos partials.

La vista escucha los cambios de sesión. Una actualización programática de controles no debe generar una nueva edición; al cambiar de partial se desvincula el contexto anterior antes de mostrar el nuevo. La interfaz mantiene separados el valor aplicado local, el borrador y la procedencia. No se introduce aún una política de conflicto entre varias vistas.

## Tareas ordenadas

| ID | Tarea | Resultado y dependencia |
|---|---|---|
| F1-00 | Comprobar la fase 0: apertura del proyecto y formulario en Lazarus, compilación y plataforma. Revisar la ruta absoluta SDL2 presente en la configuración. | Registrar versión, resultado y cualquier bloqueo real; no asumir que la ruta cause fallo. Precede a la implementación LCL. |
| F1-01 | Examinar descriptor y presentación existentes y documentar el subconjunto consumido, versiones, identificadores y contexto. | Contrato del adaptador, con errores esperados; sin modificar los descriptores para encajar silenciosamente. |
| F1-02 | Diseñar la sesión en memoria y su clave de instancia, estado desconocido, borradores, revisión y operaciones. | Contrato independiente de LCL y MIDI; usa F1-01. |
| F1-03 | Incorporar carga explícita de los datos sintéticos y validación contra el descriptor. | Sesión verificable con dos partials, sin puertos; usa F1-02. |
| F1-04 | Preparar el formulario TVF y sus controles estándar, editable en Lazarus. | Vista con selección, indicadores y acciones; requiere F1-00. |
| F1-05 | Resolver vínculos y conectar vista a sesión, incluyendo suscripción, cambio de partial y limpieza. | Recorrido completo y ausencia de bucles; requiere F1-01 a F1-04. |
| F1-06 | Ejecutar y registrar las comprobaciones siguientes, incluida la apertura de los formularios en el IDE. | Evidencia y lista de incidencias; requiere F1-05. |

La fase 0 y el examen de datos pueden avanzar en paralelo. Se comprobará la versión instalada de Lazarus y la configuración efectiva antes de proponer cambios al proyecto existente. La limpieza de archivos generados, ya aplazada, no se añade como requisito de esta fase.

## Pruebas y criterios de aceptación

1. **Proyecto:** abrir el proyecto y la vista en el diseñador, compilar y arrancar en el entorno registrado. Anotar cualquier dependencia o configuración que requiera ajuste.
2. **Arranque:** una sesión y una vista muestran valores desconocidos. El prototipo no requiere hardware ni abre puertos.
3. **Datos de ejemplo:** la carga muestra los valores de la tabla con origen de demostración; en ningún punto afirma que procedan del instrumento.
4. **Rangos:** aceptar los extremos cutoff 0 y 100, resonancia 0 y 30; impedir que se apliquen valores fuera del dominio o entradas no válidas.
5. **Instancias:** editar partial 1, cambiar a partial 2 y volver. El borrador de partial 1 se conserva, y partial 2 mantiene sus propios valores y borradores.
6. **Aplicar y descartar:** aplicar cambia solo el estado local del partial activo; descartar restaura sus valores locales. Un borrador inválido bloquea la aplicación del partial completo.
7. **Recarga y cierre:** ante borradores en cualquier partial, pedir confirmación antes de reemplazarlos al recargar o descartarlos al cerrar.
8. **Notificaciones:** una edición produce una transición de sesión y una actualización coherente, sin bucle de eventos; al cerrar se liberan las suscripciones.
9. **Errores de datos:** descriptor ausente, versión no compatible, parámetro inexistente, dominio incorrecto o vínculo sin resolver producen un diagnóstico visible y evitan habilitar el control afectado. No se usan identificadores ni rangos de respaldo silenciosos.
10. **Sin transporte:** comprobar mediante la arquitectura y pruebas disponibles que las acciones de esta fase no llaman a un backend MIDI ni generan mensajes SysEx.

Registrar entorno, pasos, resultados e incidencias. Las pruebas son criterios para la implementación futura, no resultados ya obtenidos.

## Se deja para las siguientes fases

Una segunda vista y sincronización entre vistas; ediciones concurrentes y resolución de conflictos; simulador de transacciones y trazas MIDI; puertos, dispositivo real y confirmación de lectura o escritura; otros modelos y la superficie TVF completa. La extensión del adaptador de presentación y los componentes visuales propios se abordarán cuando el prototipo aporte evidencia sobre lo necesario.
