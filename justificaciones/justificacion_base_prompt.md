# Justificación del prompt base

El prompt base (`BASE_PROMPT`, en `asignaturas.py`) es el conjunto de instrucciones que se envía al modelo en cada conversión de un PDF docente a HTML accesible. Este documento explica por qué está escrito así, desde dos puntos de vista:

1. **Redacción:** qué técnicas de *prompting* sigue.
2. **Accesibilidad:** con qué criterios de WCAG 2.1 se relaciona cada regla.

El prompt orienta al modelo, pero no garantiza que el resultado cumpla WCAG. Cada documento necesita una comprobación posterior.

## Parte 1. Cómo está redactado

La referencia es la guía [Prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies) de la API de Gemini, de Google, consultada en diciembre de 2026. Las recomendaciones se resumen con nuestras palabras. Cuando una decisión no procede de la guía, se indica como **decisión del proyecto**.

### 1. Rol

```text
Eres un experto en accesibilidad web (WCAG 2.1) especializado en la
conversión de material docente universitario a HTML semántico para
lectores de pantalla.
```

**Qué recomienda la guía:** definir el rol al principio del prompt o en las instrucciones del sistema.

**Cómo se aplica:** el rol fija el dominio (WCAG 2.1), el material de partida (docencia universitaria) y el destino (lectores de pantalla).

### 2. Objetivo

```text
Convierte el PDF proporcionado en un único documento HTML completamente
accesible, semántico y fiel al contenido original.
```

**Qué recomienda la guía:** expresar el objetivo con claridad y sin palabras innecesarias.

**Cómo se aplica:** se indica la entrada (un PDF), la salida (un único HTML) y el criterio de calidad. A continuación se concreta quién lo va a usar: un estudiante ciego con lector de pantalla.

### 3. Documento completo

```text
Genera el documento HTML completo, sin omitir ninguna sección ni
truncar el contenido bajo ninguna circunstancia.
```

**Decisión del proyecto:** los modelos pueden acortar documentos largos o resumir secciones densas. Esta instrucción intenta evitarlo, pero conviene comprobar que no falta contenido.

### 4. Reglas de fidelidad

```text
1. NO inventes, añadas ni interpoles información que no esté
   explícitamente en el PDF.
2. Reproduce el texto fielmente; no parafrasees ni resumas.
```

**Qué recomienda la guía:** decir qué debe hacer el modelo y qué no, y poner las restricciones esenciales al principio del prompt o en las instrucciones del sistema.

**Cómo se aplica:** estas reglas van antes que las de formato, porque un dato inventado en un material de estudio es más grave que un error de marcado.

**Decisión del proyecto:** varias reglas están en negativo porque describen errores concretos que se quieren evitar.

### 5. Esqueleto HTML

**Qué recomienda la guía:** incluir ejemplos e indicar el formato de salida.

**Cómo se aplica:** el prompt contiene el esqueleto del documento esperado. No es un ejemplo completo de entrada y salida, pero muestra la estructura que se debe respetar.

### 6. Bloques separados por etiquetas

```text
<reglas_fidelidad>  <estructura>  <secuencia>  <navegacion>
<tablas>  <imagenes>  <listas>  <estilos>  <examenes>
```

**Qué recomienda la guía:** separar las partes del prompt con delimitadores claros. Considera válidas tanto las etiquetas de tipo XML como los títulos de Markdown.

**Decisión del proyecto:** se eligieron etiquetas para distinguirlas de los títulos de Markdown que usan los prompts de asignatura, que se añaden a continuación.

La guía también sugiere dividir las tareas complejas en varios prompts. Aquí se usa uno solo, dividido en bloques, para que el documento se genere en una única llamada.

### 7. Mayúsculas

**Decisión del proyecto:** «PROHIBIDO», «NUNCA» y «TODOS» destacan las reglas que no admiten excepciones. También facilitan su localización a quien mantiene el prompt. No se ha medido si influyen en el modelo.

### 8. Términos definidos

**Qué recomienda la guía:** explicar los términos que puedan resultar ambiguos.

**Cómo se aplica:** el prompt aclara, por ejemplo, cuándo usar `<aside>`, qué se considera decorativo y cuándo corresponde una lista de definiciones.

### 9. Orden del envío

**Qué recomienda la guía:** con contextos largos, enviar primero el contexto y después las instrucciones.

**Cómo se aplica:** la aplicación envía primero el PDF y después el prompt.

## Parte 2. Relación con WCAG 2.1

La referencia es [WCAG 2.1](https://www.w3.org/TR/WCAG21/), recomendación del W3C. En las tablas, la columna «Motivo» distingue dos casos:

- **Un criterio WCAG**, con su número y nivel, cuando la regla ayuda a cumplirlo.
- **Buena práctica** o **decisión del proyecto**, cuando WCAG no lo exige.

### Fidelidad

WCAG no regula si un texto se puede resumir o ampliar. Estas reglas responden a una necesidad docente: el estudiante debe recibir el mismo contenido que el resto de la clase.

| Regla | Motivo |
|---|---|
| No inventar ni añadir información | Decisión del proyecto: fidelidad docente |
| No parafrasear ni resumir | Decisión del proyecto: fidelidad docente |
| Estructurar y representar, sin interpretar | Decisión del proyecto: fidelidad docente |
| Describir los elementos visuales solo con lo que aparece en el PDF | 1.1.1 Contenido no textual (A), y fidelidad docente |
| Avisar cuando algo no se puede leer | Decisión del proyecto: el estudiante debe saber que falta información |

### Estructura

| Regla | Motivo |
|---|---|
| `<html lang="es">` | 3.1.1 Idioma de la página (A) |
| `<title>` con el título del documento | 2.4.2 Titulado de páginas (A) |
| Enlace para saltar al contenido | 2.4.1 Evitar bloques (A) |
| El enlace de salto se muestra al recibir el foco | 2.4.7 Foco visible (AA) |
| Todo el contenido dentro de `<main>` | 1.3.1 Información y relaciones (A) |
| Títulos marcados como encabezados | 1.3.1 Información y relaciones (A) |
| Títulos que describen su sección | 2.4.6 Encabezados y etiquetas (AA) |
| No saltar niveles de encabezado | Buena práctica: facilita la navegación por títulos |
| `id` único en cada `<h2>` y `<h3>` | Decisión del proyecto: permite crear el índice con enlaces |
| `aria-labelledby` en cada `<section>` | Buena práctica: da nombre a la sección |
| HTML válido, sin atributos duplicados | Buena práctica. Evita errores que pueden afectar a 4.1.2 Nombre, función, valor (A) |
| No usar `<b>`, `<i>`, `<center>` ni `<font>` | Buena práctica. Se relaciona con 1.3.1 (A) cuando el formato transmite información |
| `aria-hidden="true"` en elementos decorativos | 1.1.1 Contenido no textual (A) |
| `lang` en los fragmentos en otro idioma | 3.1.2 Idioma de las partes (AA) |

El criterio 3.1.2 exceptúa los términos técnicos. El prompt va más allá y pide marcarlos, para que la síntesis de voz los pronuncie mejor.

### Orden de lectura

| Regla | Motivo |
|---|---|
| Convertir las columnas en un único flujo | 1.3.2 Secuencia significativa (A) |
| No reproducir las columnas con CSS | Buena práctica: hace coincidir el orden visual con el de lectura |
| Insertar las notas al margen donde aparecen | 1.3.2 Secuencia significativa (A) |

### Navegación

| Regla | Motivo |
|---|---|
| No generar un índice propio | Decisión del proyecto: la aplicación lo crea después a partir de los títulos, para que los enlaces coincidan |
| `aria-current` en la entrada destacada de un índice | 1.3.1 Información y relaciones (A) |
| `<aside>` solo para contenido complementario | 1.3.1 Información y relaciones (A) |
| Enlaces con texto descriptivo | 2.4.4 Propósito de los enlaces, en contexto (A) |

El criterio 2.4.4 admite que el contexto complete el significado del enlace. El prompt es más estricto, porque con lector de pantalla es habitual recorrer la lista de enlaces sin el texto que los rodea.

### Tablas

| Regla | Motivo |
|---|---|
| `<caption>` descriptivo | 1.3.1 Información y relaciones (A) |
| `<th>` con `scope` en filas y columnas, también en las cabeceras vacías | 1.3.1 Información y relaciones (A) |
| `<thead>` y `<tbody>` | Buena práctica |

### Imágenes y fórmulas

| Regla | Motivo |
|---|---|
| Describir cada elemento visual con `<figure>` y `<figcaption>` | 1.1.1 Contenido no textual (A) |
| Convertir los diagramas en texto, listas, tablas o código | 1.1.1 (A) y 1.3.1 (A) |
| `alt` descriptivo, o vacío si la imagen es decorativa | 1.1.1 Contenido no textual (A) |
| No incluir imágenes en base64 | Decisión del proyecto: el modelo genera texto y no puede reproducir con fiabilidad la imagen original |
| Fórmulas en MathML o descritas con texto | 1.1.1 (A) y 1.3.1 (A) |

El formato base64 no es inaccesible en sí mismo: un lector de pantalla lee el `alt` de esas imágenes como el de cualquier otra. Lo que WCAG pide evitar son las imágenes de texto, en el criterio 1.4.5 (AA). El prompt lo aborda al convertir en texto el contenido de las imágenes.

### Listas

| Regla | Motivo |
|---|---|
| `<ul>` u `<ol>` para elementos del mismo tipo | 1.3.1 Información y relaciones (A) |
| `<dl>` para términos y definiciones | 1.3.1 Información y relaciones (A) |
| Convertir en listas las cuadrículas de elementos equivalentes | 1.3.1 (A) y 1.3.2 (A) |

### Estilos y recursos

| Regla | Motivo |
|---|---|
| No usar el atributo `style` | Decisión del proyecto: es HTML válido, pero concentrar los estilos facilita revisarlos y cambiarlos |
| Clases definidas para los diseños frecuentes | Decisión del proyecto: da al modelo una alternativa a `style` |
| No usar `<script>` ni recursos externos | Decisión del proyecto: el documento funciona sin conexión y no depende de otros servicios |
| No transmitir información solo con el color | 1.4.1 Uso del color (A) |
| Contraste de 4,5:1, o de 3:1 en texto grande | 1.4.3 Contraste mínimo (AA) |
| Tamaño de letra en `rem` o `em` | Buena práctica. Ayuda con 1.4.4 Cambio de tamaño del texto (AA) y respeta el tamaño configurado en el navegador |
| Sin anchos fijos en píxeles | 1.4.10 Reajuste del contenido (AA) |

### Exámenes

| Regla | Motivo |
|---|---|
| Opciones en una lista ordenada | 1.3.1 Información y relaciones (A) |
| Escribir «(Correcta)» en la respuesta correcta | 1.4.1 Uso del color (A) |
| Explicación a continuación de las opciones | 1.3.2 Secuencia significativa (A) |

## Criterios que el prompt no aborda

### Conviene revisarlos en cada documento

- **1.3.3 Características sensoriales (A).** El prompt pide reproducir el texto tal cual, así que puede conservar frases como «el cuadro de la derecha» o «lo marcado en rojo». Hay que completarlas para que se entiendan sin ver el original.
- **1.4.12 Espaciado del texto (AA).** Usar `rem` o `em` no basta. Hay que comprobar que el texto no se corta ni se solapa al aumentar el espaciado.
- **1.4.11 Contraste no textual (AA).** Se aplica si el documento final conserva gráficos o añade controles.
- **2.1.1 Teclado (A) y 2.4.3 Orden del foco (A).** El documento solo debería contener enlaces normales, que ya funcionan con teclado. Hay que revisarlos si se añaden otros elementos.

### No se aplican a un documento estático como el previsto

| Criterios | Por qué |
|---|---|
| 1.2, medios temporales, y 1.4.2, control del audio | No hay audio ni vídeo |
| 1.3.5, propósito de la entrada, y 3.3, ayuda en la entrada de datos | No hay formularios |
| 1.4.13, contenido al pasar el puntero o recibir el foco | No hay contenido emergente |
| 2.2, tiempo suficiente, y 2.3, convulsiones | No hay límites de tiempo, movimiento ni destellos |
| 2.4.5, múltiples vías, y 3.2.3 y 3.2.4, coherencia entre páginas | Es un único documento, no un conjunto de páginas |
| 2.5, modalidades de entrada | No hay gestos ni controles propios |
| 4.1.3, mensajes de estado | No hay mensajes que cambien |

Si después se añaden vídeos, formularios u otros elementos interactivos, estos criterios pasan a ser aplicables.

### Otros casos

- **4.1.1 Procesamiento (A).** Figura en WCAG 2.1, pero el W3C lo considera obsoleto y lo eliminó en WCAG 2.2. Por eso no se usa para justificar ninguna regla.
- **Nivel AAA.** Queda fuera del objetivo del prompt.

## Resumen

| Nivel | Criterios que el prompt aborda |
|---|---|
| A | 1.1.1, 1.3.1, 1.3.2, 1.4.1, 2.4.1, 2.4.2, 2.4.4, 3.1.1 y, en parte, 4.1.2 |
| AA | 1.4.3, 1.4.4, 1.4.5, 1.4.10, 2.4.6, 2.4.7 y 3.1.2 |

«Aborda» significa que hay al menos una instrucción relacionada con el criterio, no que el documento generado lo cumpla.
