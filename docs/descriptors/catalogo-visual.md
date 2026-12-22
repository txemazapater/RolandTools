# Catálogo visual inicial · Superficies de control

[Componentes vinculables Lazarus](componentes-vinculables-lazarus.md) · [Condiciones y compatibilidad](condiciones-compatibilidad.md) · [Diseño LCL y estados](lcl-presentacion-estados-bindings.md) · [Páginas TVF](presentation-tvf.md)

Este catálogo es una propuesta de diseño. Separa la función musical del control, su interacción y su apariencia. Los nombres de componentes y variantes no son un compromiso de implementación ni afirman que el hardware original tenga esa apariencia.

## 1. Capas de una superficie

| Capa | Responsabilidad | Ejemplo |
|---|---|---|
| Parámetro | Valor, dominio y dueño | Cutoff de un parcial |
| Presentación | Organización y preferencias de control | Cutoff en el grupo TVF |
| Elemento visual | Interacción y lectura accesible | Deslizador con entrada numérica |
| Apariencia | Tipografía, color, orientación, tamaños y estados | Tema sobrio de escritorio |
| Sesión | Selección, procedencia, valor y operación | Parte 2, parcial 2, lectura pendiente |

La apariencia nunca cambia escala, dominio, identidad, binding ni permisos. Las dimensiones exactas y estilos por modelo se podrán versionar de forma independiente de la semántica. Los temas no activan funciones ni pueden ocultar un error o una condición de acceso.

## 2. Tipos funcionales

| Tipo propuesto | Uso | Interacción | Requisitos |
|---|---|---|---|
| slider | Valor numérico ordenado | Arrastrar y teclado, con entrada numérica complementaria | Extremos, paso y transformación conocidos |
| knob | Valor numérico ordenado con representación circular | Arrastre y teclado, con entrada numérica complementaria | Las mismas reglas que slider. Componente personalizado futuro |
| numeric | Número entero o decimal exacto | Edición y ajuste incremental | Validación de dominio y precisión declarada |
| select | Enumeración o lista de opciones | Lista cerrada | Guardar id estable, conservar etiqueta traducible |
| switch | Dos estados conocidos | Alternar | Booleano. Estado desconocido no equivale a false |
| text | Nombre o texto | Entrada validada | Longitud, repertorio y codificación documentados |
| note | Nota o intervalo de teclado | Selección textual o lista | Escala, rango y representación documentados |
| byte-view | Dato sin interpretación | Lectura, copia o inspección | Mostrar ámbito y codificación, preservar dato original |
| event-monitor | Flujo de eventos | Selección y consulta | Canal, fecha, valor bruto y posible ambigüedad |
| envelope | Vista y edición de múltiples parámetros de envolvente | Puntos y edición numérica asociada | Relación entre fases, escalas y restricciones verificadas |
| keyboard | Visualización o selección de notas | Pulsación y teclado físico | Diferenciar selección de nota y envío Note On |
| meter | Nivel u otra magnitud observada | Lectura | Fuente y frecuencia de actualización verificadas |
| matrix | Relaciones entre fuentes y destinos | Tabla o celdas | Vínculos válidos y restricciones documentadas |

Los seis primeros son candidatos para una primera versión. note y byte-view son necesarios cuando sus dominios estén documentados. envelope, keyboard, meter y matrix quedan como propuestas posteriores. La página TVF actual solo declara slider, select, auto y raw-midi. En esta propuesta raw-midi se representa mediante event-monitor o byte-view, según se quiera mostrar historial o último evento. La equivalencia se registra en la versión futura, sin alterar los archivos 0.1 actuales.

Una envolvente gráfica no presupone correspondencia entre tiempos visibles y duración real. En D-110 se han documentado cinco tiempos TVF, mientras que los ejemplos del JV-2080 y JD-08 muestran cuatro. Se usarán controles individuales hasta conocer la geometría y conversión necesarias para cada instrumento. Una curva decorativa no expresa valores que no pueden calcularse.

## 3. Apariencia

| Atributo | Ejemplos de opciones | Límite |
|---|---|---|
| Orientación | Horizontal, vertical | No modifica el sentido semántico |
| Forma | Barra, deslizador, mando circular | Una forma es un skin sobre una interacción compatible |
| Escala visual | Marcas, números, etiquetas de opciones | Dibujar solo valores respaldados por el dominio |
| Tamaño | Compacto, normal, táctil | Respetar legibilidad y área de interacción |
| Texto | Etiqueta, valor, unidad y ayuda | Unidad y opciones proceden del descriptor |
| Agrupación | Sección, pestaña, panel desplazable | Evitar depender de una coordenada fija |
| Estado | Texto y señal visual para disponible, pendiente, conflicto y error | No depender solo de color |
| Tema | Claro, oscuro, contraste alto o tema de modelo | Separar tokens visuales de los datos del instrumento |

La posición mínima o máxima de un control puede presentarse de izquierda a derecha o de abajo arriba. Una presentación invertida requiere indicarlo sin cambiar el valor semántico. Nunca se ajusta automáticamente 0–100 a 0–127, ni se presenta un índice como Hz por semejanza. Un skin no debe borrar información de incertidumbre o procedencia.

## 4. Estado e interacción

Cada control puede recibir, de forma simultánea, disponibilidad del valor, procedencia, estado de operación, evidencia y permiso. Ejemplos:

- Desconocido muestra «sin leer» y no utiliza el valor inicial del componente como un dato real.
- Importado muestra el origen del backup. Una instantánea no confirma el estado actual.
- Solicitado conserva también el último valor confirmado si existe.
- Observado en MIDI conserva el dato y canal. Puede mostrarse sin atribuirlo a un parámetro de tono.
- Conflicto presenta ambos valores cuando sea posible y mantiene la operación afectada bloqueada.
- Deshabilitado muestra el motivo mediante texto accesible. Un tooltip es complementario.

La interfaz permite navegación por teclado, etiquetas accesibles, selección visible, escalado y contraste. El catálogo debe contemplar ratón, teclado y pantallas táctiles sin asignar a una interacción capacidades que el binding no posee. Las pruebas concretas dependerán del widgetset y del entorno de destino.

La entrada gráfica y la numérica de un mismo parámetro comparten una instancia de estado y generan una única intención por cambio. Una lectura entrante actualiza la presentación sin provocar un envío de retorno. El envío durante arrastre es una política de sesión y transporte que queda por definir. Debe respetar los límites del perfil y mantener separadas las operaciones de grabación persistente.

## 5. Adaptación inicial a Lazarus LCL

| Tipo de catálogo | Candidato LCL | Observaciones |
|---|---|---|
| slider | TTrackBar y TSpinEdit | Contenedor común con etiqueta y estado. El valor desconocido necesita representación independiente |
| numeric entero | TSpinEdit | No inferir paso. No truncar un valor de entrada inválido |
| decimal | TEdit validado y posible TFloatSpinEdit | El almacenamiento lógico puede necesitar decimal exacto |
| select | TComboBox | Mantener asociación explícita entre opción e id |
| switch | TCheckBox | Presentar claramente desconocido o no disponible |
| text | TEdit | Validar longitud y repertorio antes de operar |
| byte-view y event-monitor | Componentes de texto o lista de solo lectura | Formato de byte y canal configurable |
| knob y envelope | Componente específico futuro | Probar accesibilidad y widgetsets antes de incorporarlo |

Los componentes aquí mencionados son opciones de diseño. El formulario principal y las futuras piezas comunes pueden permanecer editables en el IDE. Los elementos dependientes de descriptores pueden componerse dinámicamente en una fase posterior. La apariencia no se vincula a una versión concreta de LCL dentro de la ficha musical.

## 6. Ejemplo de definición visual futura

La presentación podría referirse a una variante visual y dejar la semántica en el descriptor. Este fragmento es ilustrativo y no cambia la gramática de los archivos actuales.

```json
{
  "parameter": "tone.partial.tvf.cutoff",
  "label": "Cutoff",
  "control": "slider",
  "appearance": {
    "orientation": "horizontal",
    "showValue": true,
    "showState": true,
    "size": "normal"
  }
}
```

La compatibilidad de un tipo de control y sus propiedades visuales debe declararse como funcionalidad requerida u opcional según el contrato de presentación. Un consumidor que desconoce un skin opcional puede usar una representación accesible equivalente si el contrato permite hacerlo y comunica la sustitución. Si desconoce la interacción necesaria, debe bloquear la edición afectada.

## 7. Aplicación a las páginas TVF

| Modelo | Controles propuestos | Consideración de estado |
|---|---|---|
| D-110 | Sliders numéricos para cutoff y resonancia, selectores de parcial y grupo de envolvente | Key Follow y Bias Point conservan las dudas del descriptor |
| JV-2080 | Lista de tipo de filtro, sliders y control separado CC 74 | El desplazamiento por canal no se funde con el valor base por tono |
| JD-08 | Vista de valores de panel/SVD y monitor MIDI bruto por parte | Capacidad y correspondencia verificadas por binding, no por apariencia |

Para el JD-08, la ficha actual tiene una vista de instantánea y un monitor de parte. Una maqueta de panel puede servir de navegación o inspección, pero no debe sugerir sincronización con el dispositivo o edición SVD mientras esas operaciones no estén validadas.

## 8. Pendientes del catálogo

Confirmar las propiedades y tipos visuales que necesita la primera pantalla, elegir aspecto general junto al usuario, definir qué vistas son editables por el diseñador, acordar los controles compuestos reutilizables y comprobar interacción y accesibilidad en los sistemas objetivo. No se elige todavía una identidad gráfica definitiva ni se añaden imágenes, componentes ni código a la aplicación.
