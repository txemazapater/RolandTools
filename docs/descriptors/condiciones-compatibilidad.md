# Condiciones y compatibilidad · Propuesta 0.2

[Presentaciones TVF](presentation-tvf.md) · [LCL, estado y bindings](lcl-presentacion-estados-bindings.md) · [Formato del descriptor](format.md) · [Catálogo visual](catalogo-visual.md)

Esta propuesta describe datos JSON. Los nombres, versiones y reglas se someten a revisión antes de implementarse. Las presentaciones TVF publicadas siguen siendo borradores 0.1 y no se convierten automáticamente mediante este documento.

## 1. Qué preguntas responden las condiciones

Una condición expresa una afirmación sobre un contexto conocido. La evaluación devuelve true, false o unknown. No produce efectos y no envía mensajes. La misma expresión puede utilizarse para mostrar un grupo, exigir un selector, indicar una restricción o evaluar una capacidad, con una política de unknown propia de cada uso.

El motor futuro resolverá referencias y tipos antes de evaluar. Una referencia inexistente, un operador desconocido, un tipo incompatible, una versión no admitida o JSON inválido son errores de validación. Un selector definido en el contrato pero sin valor actual produce unknown. Un fallo de validación no se transforma en false, true ni unknown.

## 2. Sobre qué se puede preguntar

| Espacio | Referencia | Valor | Procedencia |
|---|---|---|---|
| selector | id de selector declarado en la presentación | id de opción o índice tipado | Sesión |
| context | id de contexto declarado en el descriptor | true, false o unknown | Estado comprobado de sesión |
| capability | binding concreto y nombre de capacidad | yes, no, conditional o unknown | Descriptor y evaluación de sus condiciones |
| state | propiedad de estado registrada en el contrato | valor tipado o unknown | Sesión |

En esta propuesta, las referencias selector usan id de selector declarado. context usa id de contexto del descriptor y devuelve booleano trivaluado. capability lleva binding y id, donde id es uno de readable, writable, requestable, observable, panelTransmitted, persistent, realtimeSafe o invokable. Su resultado es una cadena yes, no, conditional o unknown; conditional se resuelve mediante sus condiciones antes de autorizar una acción. state admite id intent, con identificador de intención declarado, y operationPending, booleano. Las demás propiedades requieren una revisión del contrato. Una referencia de capability debe indicar un binding concreto y no puede depender de la elección que ella misma pretende resolver.

Los espacios y propiedades permitidos se enumeran en el contrato de versión. Las rutas arbitrarias del sistema, acceso a archivos, nombres de clase, variables de entorno, ejecución de expresiones y llamadas dinámicas quedan fuera de la gramática. Las condiciones nunca contienen datos privados de una conexión local.

Los índices internos de entidades son enteros desde cero. Las opciones de área o modo son cadenas identificadoras. Las etiquetas localizadas nunca se usan para comparar. El canal visible MIDI 1–16 es distinto de un índice de entidad 0–15. El espacio de nombres y el tipo de cada selector deben quedar declarados. Los literales son cadenas, enteros, booleanos o listas homogéneas de estos tipos. No se convierte una cadena numérica en entero de forma implícita.

### Referencia y literal

Una referencia nombra un espacio y un identificador. Un literal incluye tipo y valor. Los ejemplos representan datos de diseño.

```json
{"ref": {"space": "selector", "id": "part"}}
```

```json
{"literal": {"type": "integer", "value": 9}}
```

Una selección sin establecer se considera ausente y exists devuelve false. Un origen aún no consultado o que no puede determinar su estado es desconocido y exists devuelve unknown. La evaluación conserva esa distinción por separado del valor.

Se reserva null para ausencia en el formato de datos, no representa OFF, cero ni un valor de selector. Las selecciones OFF o REL se expresan mediante identificadores explícitos si el dominio las contempla.

## 3. Gramática abstracta

Una condición tiene exactamente un operador. Una referencia o literal es un operando, no una condición independiente. Los nombres siguientes se proponen como identificadores estables.

| Operador | Argumentos | Resultado |
|---|---|---|
| eq | Dos operandos del mismo tipo | true si son iguales |
| ne | Dos operandos del mismo tipo | Negación de eq |
| in | Un operando y una lista homogénea no vacía | true si el valor pertenece a la lista |
| exists | Una referencia declarada | true si existe un valor conocido, false si está ausente, unknown si la fuente de ese valor aún no se ha podido evaluar |
| not | Una condición | Negación trivaluada |
| all | Una o más condiciones | Conjunción trivaluada |
| any | Una o más condiciones | Disyunción trivaluada |

Los operandos ausentes o desconocidos hacen que eq, ne e in devuelvan unknown. exists se utiliza para detectar la ausencia de una selección, no para comprobar si su dominio admite un valor. Las colecciones all y any vacías se consideran errores de validación. No hay cortocircuito con efectos, ya que las expresiones son puras. Puede evaluarse todo el árbol para informar de las causas.

| Expresión | Resultado |
|---|---|
| not unknown | unknown |
| all con al menos un false | false |
| all con todos true | true |
| all con unknown y sin false | unknown |
| any con al menos un true | true |
| any con todos false | false |
| any con unknown y sin true | unknown |

En 0.2 no se proponen comparaciones de magnitud ni cálculo aritmético. Las restricciones numéricas y dominios siguen en el descriptor, no se reescriben como lógica visual. Un valor fuera de dominio es inválido, no pasa a ser unknown.

Para verificar un binding concreto J2 y su propiedad writable, la referencia sería:

```json
{"ref": {"space": "capability", "binding": "J2", "id": "writable"}}
```

Comparar el valor bruto con yes no resuelve automáticamente conditional. La evaluación de capacidades con condiciones se realiza por una fase separada y su resultado es válido solo para el contexto y la intención concretos. Los ciclos entre condiciones de selección, capacidad y estado se rechazan con diagnóstico. El mismo campo no puede participar recursivamente en su propia decisión.

## 4. Condición y efecto

La condición se incluye en una regla con un uso concreto. La ausencia de una regla significa que esa restricción visual no se ha declarado. No concede capacidad MIDI ni habilita una acción.

| Campo | Resultado true | Resultado false | Resultado unknown |
|---|---|---|---|
| visibleWhen | Mostrar | Ocultar | Mostrar marcador informativo «selección o estado pendiente» sin activar acciones dependientes |
| requiredWhen | Exigir selector | Selector no exigido por esta regla | Indicar requisito sin resolver y bloquear la acción dependiente |
| enabledWhen | Permitir pasar a comprobaciones de capacidad | Deshabilitar con motivo | Deshabilitar con motivo pendiente |
| applicableWhen | Considerar candidato | Excluir candidato | No seleccionar automáticamente y explicar incertidumbre |
| validation assertion | Aceptar esta condición | Informar del incumplimiento | Resultado sin determinar y bloquear acción dependiente |

Si un contenedor está oculto por false, sus controles no reciben acciones visuales. Sus datos de sesión no se eliminan por ello. Las actualizaciones del modelo no deben activar envíos. Una preferencia visual no puede anular una capacidad, conflicto o conversión desconocida.

Una capacidad conditional no equivale a yes. El descriptor debe asociar sus condiciones declaradas o dejar el resultado sin resolver. Si no existen condiciones interpretables, el candidato queda en unknown. Una excepción indicada solo como texto se presenta como información y no se convierte en permiso.

## 5. Forma JSON propuesta

```json
{
  "visibleWhen": {
    "op": "eq",
    "args": [
      {"ref": {"space": "selector", "id": "workMode"}},
      {"literal": {"type": "string", "value": "svd-snapshot"}}
    ]
  }
}
```

Para in, el segundo argumento es un literal de lista con tipo de elemento y valores. Para not, all y any, args contiene condiciones. Para exists, args contiene una sola referencia.

```json
{
  "op": "in",
  "args": [
    {"ref": {"space": "selector", "id": "source"}},
    {"literal": {
      "type": "list",
      "itemType": "string",
      "value": ["tone-temporary", "tone-basic"]
    }}
  ]
}
```

El contrato define qué operandos, tipos y propiedades de state o capability son válidos. La gramática no autoriza a inventar una referencia de parámetro ni una condición del instrumento.

## 6. Ejemplos con las TVF actuales

Los siguientes fragmentos ilustran una futura revisión. Los archivos 0.1 existentes usan requiredWhen como texto y algunos objetos visibleWhen. No se interpretan automáticamente como la gramática propuesta.

### D-110 · Parte y canal

Para hacer obligatoria part cuando source es tone-temporary:

```json
{
  "id": "part",
  "entity": "part",
  "requiredWhen": {
    "op": "eq",
    "args": [
      {"ref": {"space": "selector", "id": "source"}},
      {"literal": {"type": "string", "value": "tone-temporary"}}
    ]
  }
}
```

Si source es tone-temporary, el selector part es obligatorio. Si source es tone-basic, no lo es por esta regla. Si source todavía no se conoce, requiredWhen es unknown y se bloquea la acción dependiente. La condición correspondiente a receiver-channel compara source con tone-basic. Para tone-memory se requiere tone-slot. El selector partial siempre es obligatorio para esta vista.

### JV-2080 · Performance y parte 10

Cuando source es performance-patch-temporary, part es obligatorio. La vista Patch no admite el índice interno 9. Ambas reglas son independientes y se evalúan antes de resolver el binding. La segunda solo puede aceptarse si la primera aporta la selección.

```json
{
  "op": "all",
  "args": [
    {
      "op": "eq",
      "args": [
        {"ref": {"space": "selector", "id": "source"}},
        {"literal": {"type": "string", "value": "performance-patch-temporary"}}
      ]
    },
    {
      "op": "ne",
      "args": [
        {"ref": {"space": "selector", "id": "part"}},
        {"literal": {"type": "integer", "value": 9}}
      ]
    }
  ]
}
```

Esta expresión describe la aplicabilidad de la ruta melódica en Performance. Con source distinto, el resultado es false. En Performance sin part, es unknown. Con part igual a 9, es false. El rechazo ofrece la futura vista Rhythm Setup, que necesita una tecla. No se aplica esta expresión al modo Patch independiente.

El CC 74 requiere receiver-channel para la intención performance-control. Ese nombre identifica una intención de sesión que deberá declararse formalmente. El canal receptor no se deriva del tono seleccionado. El binding J2 mantiene su efecto independiente del cutoff base.

### JD-08 · Dos vistas

Para presentar los grupos de parámetros de archivo, visibleWhen compara workMode con svd-snapshot. El grupo de monitor MIDI compara workMode con midi-part-monitor. Si workMode falta, los grupos muestran un marcador de selección pendiente. Los controles que requieren patch, tone o part no se activan hasta resolver sus selectores y la capacidad del binding.

```json
{
  "id": "midi-monitor",
  "visibleWhen": {
    "op": "eq",
    "args": [
      {"ref": {"space": "selector", "id": "workMode"}},
      {"literal": {"type": "string", "value": "midi-part-monitor"}}
    ]
  }
}
```

Cuando CH.A y CH.B coinciden, la condición sobre el modo no decide el destino. La resolución de canal devuelve un conjunto ambiguo y el monitor lo muestra. La evaluación no convierte CC 3 en posición de cutoff ni valida la equivalencia SVD.

## 7. Versiones independientes

Se distinguen la versión del contrato de descriptor, la versión y revisión de una ficha de modelo, la versión del contrato de presentación, la revisión de la presentación y la versión de cada perfil de protocolo. Las versiones del contrato se proponen como major.minor enteros. Una revisión de datos identifica una publicación y no expresa por sí sola compatibilidad.

| Cambio | Propuesta |
|---|---|
| Cambio incompatible de significado o estructura | Incrementar major |
| Adición compatible de un campo opcional, capacidad o elemento | Incrementar minor |
| Corrección de contenido o evidencia sin alterar el contrato | Incrementar revisión de la ficha |
| Cambio semántico de una identidad | Crear identidad nueva y registrar migración |

La versión minor es compatible hacia atrás solo si el productor no usa características que el consumidor no entiende y que sean necesarias para la operación. La versión por sí sola no demuestra compatibilidad de datos, capacidades o perfiles. Una implementación debe declarar su compatibilidad real y las funcionalidades que entiende.

### Cabecera futura propuesta

```json
{
  "presentationContract": {"major": 0, "minor": 2},
  "presentationRevision": "0.2.0-draft",
  "target": {
    "manufacturerId": "roland",
    "modelId": "d-110",
    "descriptorContract": {
      "major": 0,
      "minMinor": 1,
      "maxMinor": 1
    },
    "descriptorRevision": {
      "minInclusive": "0.2.0",
      "maxExclusive": "0.3.0"
    }
  },
  "requiredFeatures": [
    "conditions.tristate.1",
    "parameter.identity.1",
    "binding.capabilities.1"
  ]
}
```

La cabecera es ilustrativa. El intervalo de revisión se usa únicamente si se define un orden de versiones para revisiones del modelo. En este diseño la revisión tiene tres componentes numéricos major.minor.patch, con orden numérico lexicográfico. No se admiten sufijos ni se compara texto libre para establecer ese intervalo. Si no se conoce la revisión normalizada o su intervalo, la compatibilidad basada en ella queda indeterminada. El campo presentationRevision puede incluir draft porque identifica la ficha y no participa en el intervalo. Un productor puede fijar una revisión exacta si necesita reproducibilidad.

El descriptor actual usa formatVersion 0.1 e identity.revision 0.2. Las presentaciones actuales usan formatVersion 0.1-draft y no declaran rango ni funcionalidades. Son convenciones distintas. No se interpretan como la cabecera propuesta sin una migración documentada y aprobada. Conservar los archivos originales, registrar el mapeo de cada campo y validar las referencias antes de publicar una revisión migrada. La migración no modifica datos del dispositivo.

## 8. Comprobación de compatibilidad

La carga evalúa, en orden:

1. JSON válido, reconocimiento de contrato y versión, tipos y campos obligatorios.
2. Identidad de fabricante y modelo. Una serie coincidente no sustituye al modelo.
3. Compatibilidad declarada de major, intervalo minor y funcionalidades requeridas del consumidor.
4. Si existe restricción de revisión, normalización e inclusión en el intervalo. Un dato desconocido no satisface la restricción.
5. Referencias de parámetros, bindings, entidades, áreas, contextos, perfiles y selectores. Cada referencia debe resolver de forma única y el perfil ser compatible con la operación.
6. Validez estática de las condiciones, ámbitos, operadores, tipos y literales. Comprobar ciclos en dependencias declaradas antes de activarlas.
7. Validación dinámica de valores, selectores, condiciones, capacidades, evidencias y contexto al solicitar cada acción.

No existe compatibilidad automática por compartir major si la semántica todavía es experimental. En 0.x, cada contrato declara explícitamente su política y funciones compatibles.

## 9. Resultados y tratamiento de extensiones

| Resultado | Significado | Efecto |
|---|---|---|
| Compatible | Contratos, referencias y funciones comprobados | Mostrar la página y evaluar las acciones de forma individual |
| Compatible parcialmente | Extensiones opcionales desconocidas sin efecto sobre semántica ni seguridad | Ignorarlas solo si el contrato las declara explícitamente opcionales y mostrar diagnóstico |
| Indeterminado | Falta una revisión, condición o dato necesario | Mantener bloqueadas las acciones afectadas e informar |
| Incompatible | Identidad, major, función requerida o referencia fundamental incompatible | No construir la página a partir de esa pareja |

Una extensión solo puede ignorarse si su productor la declara opcional y el consumidor sabe que no altera condiciones, dominios, referencias, efectos, restricciones ni capacidades usados. Un campo o función desconocido en cualquiera de esos ámbitos impide la acción afectada. Un operador de condición desconocido no se ignora. Una incompatibilidad fundamental bloquea la carga de la página. El usuario puede inspeccionar los archivos como texto, sin tratarlos como una ficha compatible.

## 10. Casos de aceptación

| Caso | Entrada | Resultado |
|---|---|---|
| C01 | source tone-temporary | D-110 requiere part y partial |
| C02 | source tone-basic | D-110 requiere receiver-channel y partial |
| C03 | source desconocido | requiredWhen da unknown y se bloquea la acción dependiente |
| C04 | Performance, part 1 | La condición melódica del JV-2080 es true |
| C05 | Performance, part 9 | Es false y se propone Rhythm Setup |
| C06 | Performance, part ausente | Es unknown |
| C07 | JD-08 workMode midi-part-monitor | Se muestra el monitor. Los grupos SVD se ocultan |
| C08 | JD-08 workMode ausente | Marcador de selección pendiente. Sin acciones dependientes |
| C09 | all(false, unknown) / any(true, unknown) | false / true |
| C10 | eq con integer 9 y string «9» | Error de tipos en validación |
| C11 | Operador desconocido, selector inexistente o all vacío | Error de validación, sin evaluar como false |
| C12 | Identidad distinta o major no admitida | Pareja incompatible |
| C13 | Función requerida desconocida | Pareja incompatible |
| C14 | Revisión requerida ausente o sin normalizar | Indeterminado. Sin acción dependiente |
| C15 | Extensión opcional inocua desconocida | Compatible parcialmente y con diagnóstico |
| C16 | Extensión desconocida que altera capacidad | Acción afectada bloqueada |
| C17 | Presentación 0.1-draft anterior | Exige adaptador o migración explícitos. Sin suposiciones automáticas |
| C18 | Canal JD-08 compartido por ambas partes | Observación ambigua, sin asignar automáticamente un tono |

Estos son requisitos propuestos, no pruebas ejecutadas. No se ha modificado la aplicación ni se afirma compatibilidad con un lector existente.
