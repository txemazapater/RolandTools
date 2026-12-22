# Contrato de sesión simulada y estado de parámetros: fase 1

Este diseño concreta [la fase 1](fase-1-sesion-vista-tvf.md). No constituye implementación ni comprobación de funcionamiento. La sesión reside en memoria y no representa una lectura, escritura o confirmación de un instrumento real.

## Identidad y dominio

La sesión tiene una identidad propia, una referencia al descriptor validado y una revisión global inicialmente 0. Cada instancia se identifica por sesión, identificador semántico, parte y partial. En esta fase solo se admite parte 2 y partial 1 o 2. La selección de partial pertenece a la vista; no modifica la identidad ni los valores de la sesión.

| Parámetro | ID | Dominio |
|---|---|---|
| Cutoff | `tone.partial.tvf.cutoff` | entero 0–100, paso 1 |
| Resonancia | `tone.partial.tvf.resonance` | entero 0–30, paso 1 |

Los dominios se obtienen del descriptor validado. Si falta o no es compatible, se informa del error y no se habilita el parámetro afectado. Las direcciones MIDI y bindings de transporte no intervienen en esta fase.

## Estado de cada instancia

| Campo conceptual | Significado |
|---|---|
| Valor aplicado local | Ausente si desconocido; en otro caso un entero del dominio. Cero es un valor, nunca un indicador de ausencia. |
| Procedencia | Desconocida, datos de demostración o edición local. No implica recepción ni confirmación física. |
| Borrador | Ausente, o entrada pendiente con su validación. Puede conservar una entrada no convertible sin convertirla en valor aplicado. |
| Validación | Para un borrador: válido o inválido, con motivo legible. Sin borrador no hay validación pendiente. |
| Revisión de instancia | Revisión global de la última operación que cambió esa instancia; inicialmente 0. |

Un borrador válido igual al valor aplicado se elimina, dejando la instancia limpia. La introducción de una entrada inválida conserva el valor aplicado anterior y bloquea la aplicación del partial completo. La vista puede conservar temporalmente la representación textual durante la edición, pero la sesión debe recibirla junto con el resultado de conversión para que el borrador inválido quede asociado a la instancia y sobreviva al cambio de partial.

Estados derivados: **desconocido** si no hay valor aplicado; **limpio** si hay valor aplicado sin borrador; **pendiente válido** o **pendiente inválido** si existe borrador. En fase 1 la edición solo está habilitada tras cargar datos; no se crean borradores sobre valores desconocidos.

## Operaciones propuestas

Son contratos conceptuales, no firmas de código. Cada resultado identifica éxito, operación sin cambios o error con motivo; un error no altera la sesión.

| Operación | Entrada | Resultado y reglas |
|---|---|---|
| Crear | Descriptor validado e identidad de sesión | Cuatro instancias desconocidas; revisión 0. No abre puertos. |
| Consultar | Clave de instancia o partial | Instantánea inmutable con valores, borradores, validación, procedencia y revisión. Una clave fuera del alcance devuelve error. |
| Cargar demostración | Autorización explícita de sustitución si hay borradores | Carga atómica de las cuatro instancias, elimina borradores y establece procedencia demostración. Si hay borradores y no existe autorización, devuelve confirmación necesaria sin cambios. |
| Editar | Clave y entrada del usuario | Comprueba contexto, convierte y valida; guarda o elimina el borrador según corresponda. Nunca modifica el valor aplicado. |
| Aplicar partial | Parte 2 y partial 1 o 2 | Exige al menos un borrador y que todos los borradores del partial sean válidos. Aplica todos juntos, elimina sus borradores y marca edición local en los valores modificados. Los demás valores y el otro partial no cambian. |
| Descartar partial | Parte 2 y partial 1 o 2 | Elimina todos sus borradores y conserva valores y procedencia aplicados; si no había borradores, no hace cambios. |
| Suscribir / cancelar | Observador y ámbito | Entrega cambios de sesión; cancelar impide nuevas entregas al observador. La vista se desuscribe al cerrar. |
| Cerrar sesión | Autorización explícita si hay borradores | Sin autorización, informa de confirmación necesaria y conserva el estado. Con autorización, descarta pendientes y libera recursos. Cerrar solo la vista no implica necesariamente destruir la sesión. |

La confirmación la solicita la interfaz; la sesión nunca presenta diálogos. En esta fase, si cerrar la única vista supone destruir la sesión, se comprueban borradores de ambos partials. Si la sesión se conserva, los borradores también se conservan.

Datos de demostración: partial 1 cutoff 40 y resonancia 10; partial 2 cutoff 50 y resonancia 20. Son ejemplos sintéticos. Cargar de nuevo reemplaza también valores aplicados locales: la confirmación protege los borradores pendientes conforme al alcance acordado.

## Revisiones y notificaciones

Una operación que cambia el estado incrementa una vez la revisión global, incluso si afecta a varias instancias. Todas las instancias cambiadas reciben esa revisión. Una operación rechazada o sin cambios no incrementa revisión ni emite evento. Repetir la carga cuenta como cambio solo si modifica valor, procedencia o borradores.

Tras completar cada operación atómica, se emite una notificación con tipo de operación, revisión y claves afectadas. La vista consulta una instantánea coherente después de recibirla; nunca observa mitad de una aplicación o carga. La entrega se realiza en el hilo adecuado para actualizar LCL; la estrategia concreta se decidirá al implementar. Las actualizaciones programáticas de controles no generan nuevas ediciones.

En esta fase no hay simultaneidad entre vistas, confirmaciones remotas ni garantías de orden entre hilos más allá de procesar las operaciones de sesión de forma serializada. Una revisión local no es una versión del instrumento ni confirma una escritura.

## Ejemplo de recorrido

1. Abrir: cutoff y resonancia de ambos partials desconocidos, revisión 0.
2. Cargar demostración: partial 1 muestra 40 y 10; partial 2 muestra 50 y 20. Las cuatro instancias son locales y de demostración.
3. Editar cutoff de partial 1 a 60: aplicado 40, borrador válido 60. Resonancia sigue en 10.
4. Cambiar a partial 2: aparecen 50 y 20. Volver a partial 1 recupera el borrador 60.
5. Aplicar partial 1: cutoff aplicado local 60, procedencia edición local y sin borrador. La resonancia sigue 10 con procedencia demostración.
6. Si se introduce resonancia 31, el borrador es inválido y aplicar partial 1 queda bloqueado; descartar elimina los borradores del partial y mantiene los valores aplicados.

## Pruebas de aceptación futuras

- Desconocido es distinto de cero; las cuatro claves son independientes y las claves fuera del alcance fallan.
- Los extremos del dominio son válidos; texto no numérico y valores fuera de rango crean borradores inválidos sin cambiar el valor aplicado.
- Editar con el valor aplicado limpia el borrador; operaciones sin cambios no generan revisión ni notificación.
- Aplicar con un borrador inválido no cambia ninguno de los parámetros; aplicar dos válidos los actualiza en una sola revisión.
- El cambio de partial conserva borradores y no aplica cambios. Descartar solo afecta al partial indicado.
- Recargar con borradores sin autorización no cambia nada; con autorización reemplaza las cuatro instancias atómicamente.
- Las notificaciones corresponden a cambios completos y no causan bucles; tras cancelar suscripción no se reciben eventos.
- Ninguna operación abre puertos ni produce mensajes MIDI. No se etiquetan datos locales como confirmados por hardware.

Se posponen persistencia, lectura y escritura SysEx, respuestas tardías, conflictos entre vistas y reconciliación con el instrumento real.
