# Justificación del BASE_PROMPT del conversor de accesibilidad

## Descripción del sistema

La aplicación convierte documentos PDF de material docente universitario en HTML semántico accesible. La conversión la realiza Google Gemini (versiones 2.5 y 3.8). El `BASE_PROMPT` es el conjunto de instrucciones que se envía al modelo en cada conversión; a él se añaden, cuando procede, instrucciones específicas por asignatura.

Este documento explica cada decisión de diseño del prompt desde dos perspectivas:

1. **Guía de prompting de Google para la API de Gemini**: cómo está redactado el prompt.
2. **WCAG 2.1**: qué criterio de éxito motiva cada instrucción de accesibilidad.

Se toma como referencia WCAG 2.1 nivel AA porque es el nivel que exige la norma EN 301 549, aplicable a los sitios web y aplicaciones del sector público en España (Real Decreto 1112/2018).

**Importante:** un prompt no garantiza el cumplimiento de WCAG. Indica al modelo qué debe hacer; el resultado de cada conversión debe comprobarse con el auditor automático de la aplicación y, para los criterios que no se pueden automatizar, con revisión humana (ver «Limitaciones»).

---

## Parte 1 — Redacción del prompt según la guía de Google

Fuente: [Gemini API — Estrategias de diseño de instrucciones](https://ai.google.dev/gemini-api/docs/prompting-strategies?hl=es-419)

### Estructura general del prompt

El `BASE_PROMPT` sigue este orden:

1. Rol
2. Instrucción de tarea (un único objetivo)
3. Instrucción de completitud
4. Restricciones de fidelidad (`<reglas_fidelidad>`)
5. Instrucciones de formato por dominio, delimitadas con etiquetas XML

La guía de Google recomienda situar las restricciones de comportamiento esenciales, la definición del rol y los requisitos de formato de salida en la instrucción del sistema o al principio de la instrucción del usuario. Para entradas largas, recomienda además proporcionar primero el contexto y colocar las instrucciones o preguntas específicas al final.

### 1. Rol

```
Eres un experto en accesibilidad web (WCAG 2.1) especializado en la
conversión de material docente universitario a HTML semántico para
lectores de pantalla.
```

**Guía de Google:** la definición del rol forma parte de lo que la guía recomienda colocar al principio, junto con las restricciones esenciales.

**Justificación:** el rol fija tres cosas a la vez: el marco de referencia (WCAG 2.1), el tipo de material (docencia universitaria) y el destinatario (personas que usan lector de pantalla).

---

### 2. Instrucción de tarea

```
Convierte el PDF proporcionado en un único documento HTML completamente
accesible, semántico y fiel al contenido original. […] El resultado
debe ser totalmente usable por un estudiante ciego que use lector de
pantalla, con la misma calidad y profundidad que el documento original.
```

**Guía de Google:** «Indica tu objetivo de forma clara y concisa. Evita el lenguaje innecesario o demasiado persuasivo.»

**Justificación:** la instrucción define en una sola frase la acción (convertir), la entrada (PDF), la salida (HTML accesible, semántico y fiel) y el criterio de calidad (que un estudiante ciego pueda usarlo con la misma profundidad que el original).

---

### 3. Instrucción de completitud

```
Genera el documento HTML completo, sin omitir ninguna sección ni
truncar el contenido bajo ninguna circunstancia. Si el documento es
extenso, continúa hasta el final.
```

**Justificación:** en documentos largos, los modelos tienden a resumir o cortar secciones si no se les indica lo contrario. Esta instrucción lo prohíbe de forma explícita, también para PDFs de muchas páginas.

---

### 4. `<reglas_fidelidad>`

```xml
<reglas_fidelidad>
1. NO inventes, añadas ni interpoles información que no esté en el PDF.
2. Reproduce el texto fielmente; no parafrasees ni resumas.
3. Tu labor es ESTRUCTURAR y REPRESENTAR, no interpretar ni expandir.
…
</reglas_fidelidad>
```

**Guía de Google:** «Puedes indicarle al modelo qué hacer y qué no hacer.» Las restricciones esenciales se colocan al principio, como recomienda la guía.

**Justificación:** el riesgo principal de esta tarea no es un formato incorrecto, sino que el modelo altere el contenido docente: que invente definiciones, añada explicaciones o resuma fórmulas. Por eso estas reglas van antes de las instrucciones de formato y se formulan como límites concretos y comprobables. Las reglas reducen este riesgo, pero no lo eliminan: los modelos pueden seguir normalizando o completando contenido aunque se les indique lo contrario, por lo que la revisión del resultado sigue siendo necesaria.

---

### 5. Esqueleto HTML como plantilla de salida

```xml
<estructura>
Esqueleto obligatorio:
  <!DOCTYPE html>
  <html lang="es">
  <head>…</head>
  <body>
    <a href="#contenido-principal" class="skip-link">…</a>
    <main id="contenido-principal">
      <h1>[título]</h1>
      …
    </main>
  </body>
  </html>
```

**Guía de Google:** «Recomendamos que incluyas siempre ejemplos con pocos intentos en tus prompts.»

**Justificación:** el esqueleto no es un ejemplo *few-shot* en sentido estricto (no muestra un par entrada–salida), sino una plantilla que fija la estructura exigida del documento de salida. Cumple una función parecida: reduce la ambigüedad sobre el formato esperado.

---

### 6. Delimitadores XML por dominio

```xml
<navegacion> … </navegacion>
<tablas> … </tablas>
<imagenes> … </imagenes>
<listas> … </listas>
<estilos> … </estilos>
<examenes> … </examenes>
```

**Guía de Google:** «Las etiquetas de estilo XML (p.ej., `<context>`, `<task>`) o los encabezados de Markdown son eficaces.» La guía también recomienda desglosar las instrucciones complejas en componentes más simples.

**Justificación:** cada bloque agrupa las reglas de un tipo de contenido, lo que separa instrucciones que de otro modo se mezclarían y facilita mantener el prompt. En versiones anteriores se usaban delimitadores ASCII; se sustituyeron por etiquetas XML para seguir esta recomendación.

---

### 7. `PROHIBIDO` en mayúsculas

```
PROHIBIDO <img src="data:…"> o imágenes en base64.
PROHIBIDO el atributo style="" directamente en elementos HTML.
PROHIBIDO usar el color como único indicador de información.
```

**Guía de Google:** la guía no da una regla específica sobre el uso de mayúsculas. Para Gemini 3 recomienda evitar el lenguaje innecesario o demasiado persuasivo.

**Justificación:** las tres prohibiciones corresponden a errores frecuentes en la salida por defecto (imágenes en base64, estilos en línea y color sin texto equivalente), por lo que se marcan de forma visible. Con los modelos Gemini 3.x conviene comprobar si este énfasis sigue siendo necesario o si una formulación neutra produce el mismo resultado.

---

### 8. Definición explícita de términos

```
Usa <aside> SOLO para contenido genuinamente complementario
(notas al margen, referencias). Las instrucciones de actividad,
avisos y definiciones forman parte del flujo principal.
```

**Guía de Google:** «Explica de forma explícita los términos o parámetros ambiguos.»

**Justificación:** el prompt define cuándo usar `<aside>`, la diferencia entre `<ul>`, `<ol>` y `<dl>`, y qué se considera elemento decorativo (números de diapositiva, iconos). Así el modelo no interpreta libremente conceptos que tienen un uso preciso en HTML semántico.

---

## Parte 2 — Relación con WCAG 2.1

Fuente: [WCAG 2.1 — W3C Recommendation](https://www.w3.org/TR/WCAG21/)

Algunas instrucciones del prompt no corresponden a ningún criterio de WCAG, sino a requisitos propios del sistema o a buenas prácticas. Se indican como tales.

### `<reglas_fidelidad>`

| Instrucción del prompt | Relación | Nivel |
|---|---|---|
| No inventar, añadir ni interpolar información | Requisito propio del sistema (equivalencia con el original). WCAG no regula la fidelidad del contenido. | — |
| Reproducir el texto sin parafrasear ni resumir | Requisito propio del sistema | — |
| ESTRUCTURAR y REPRESENTAR, no interpretar | **1.3.1** Información y relaciones | A |
| Describir elementos no textuales solo a partir del PDF | **1.1.1** Contenido no textual (la alternativa debe cumplir un propósito equivalente) | A |
| `<p class="nota-accesibilidad">` para contenido ilegible | **1.1.1** Contenido no textual | A |

### `<estructura>`

| Instrucción del prompt | Relación | Nivel |
|---|---|---|
| `<!DOCTYPE html>` y marcado válido | Buena práctica (ver nota sobre 4.1.1) | — |
| `<html lang="es">` | **3.1.1** Idioma de la página | A |
| `<title>` descriptivo | **2.4.2** Titulado de páginas | A |
| Todos los estilos en `<style>` del `<head>` | Buena práctica: centraliza los estilos y facilita revisar contraste y tamaño | — |
| Enlace para saltar al contenido | **2.4.1** Evitar bloques | A |
| `<main id="contenido-principal">` | **1.3.1** Información y relaciones; **2.4.1** Evitar bloques | A |
| `<h1>` para el título principal y jerarquía h1→h2→h3 sin saltos | **1.3.1** Información y relaciones; **2.4.6** Encabezados y etiquetas | A / AA |
| `aria-labelledby` en cada `<section>` | **1.3.1** Información y relaciones (cada sección con nombre accesible se expone como región) | A |
| `<strong>`/`<em>` en lugar de `<b>`/`<i>` cuando el énfasis tiene significado; sin `<center>` ni `<font>` | **1.3.1** Información y relaciones; `<center>` y `<font>` están obsoletos en HTML | A |
| `aria-hidden="true"` en elementos decorativos | **1.1.1** Contenido no textual | A |
| Enlace de salto visible al recibir el foco (`:focus{top:0}`) | **2.4.7** Foco visible | AA |
| `lang="xx"` en fragmentos en otro idioma | **3.1.2** Idioma de las partes | AA |

> **Nota sobre 4.1.1 (Procesamiento):** en 2023 el W3C publicó una errata de WCAG 2.1 según la cual este criterio se considera siempre cumplido para contenido HTML y XML, y lo eliminó en WCAG 2.2. Por eso no se usa como justificación. El marcado válido se mantiene como buena práctica, porque reduce comportamientos imprevisibles de los lectores de pantalla.
>
> **Nota sobre `aria-labelledby`:** si cada `<section>` tiene nombre accesible, cada una aparece como región en la lista de regiones del lector de pantalla. En documentos con muchas secciones puede resultar excesivo; conviene comprobarlo con usuarios de lector de pantalla.

### `<navegacion>`

| Instrucción del prompt | Relación | Nivel |
|---|---|---|
| `aria-current="true"` en la entrada activa del índice | **4.1.2** Nombre, función, valor (estado del enlace) | A |
| `<aside>` solo para contenido complementario | **1.3.1** Información y relaciones | A |
| Texto de enlace descriptivo; sin «aquí», «ver» o «más» | **2.4.4** Propósito de los enlaces (en contexto) | A |

### `<tablas>`

| Instrucción del prompt | Relación | Nivel |
|---|---|---|
| `<caption>` descriptivo | **1.3.1** Información y relaciones | A |
| `<thead>` y `<tbody>` | **1.3.1** Información y relaciones | A |
| `<th scope="col">` / `<th scope="row">` | **1.3.1** Información y relaciones | A |

### `<imagenes>`

| Instrucción del prompt | Relación | Nivel |
|---|---|---|
| `<figure>` + `<figcaption>` | **1.1.1** Contenido no textual | A |
| No incrustar imágenes en base64 | **1.1.1** y **1.4.5** Imágenes de texto: obliga a representar el contenido como texto en lugar de copiar la imagen del PDF | A / AA |
| Diagramas representados como texto, listas o tablas | **1.1.1** Contenido no textual; **1.3.1** Información y relaciones | A |
| `<p class="nota-accesibilidad">` para contenido ilegible | **1.1.1** Contenido no textual | A |
| MathML o texto descriptivo para fórmulas | **1.1.1** Contenido no textual; **1.3.1** Información y relaciones (MathML expone la estructura de la fórmula) | A |

### `<listas>`

| Instrucción del prompt | Relación | Nivel |
|---|---|---|
| `<ul>`/`<ol>` para conjuntos de elementos equivalentes | **1.3.1** Información y relaciones | A |
| `<dl>` para pares término–definición | **1.3.1** Información y relaciones | A |
| Cuadrículas visuales convertidas en listas semánticas | **1.3.1** Información y relaciones; **1.3.2** Secuencia significativa | A |

### `<estilos>`

| Instrucción del prompt | Relación | Nivel |
|---|---|---|
| Sin atributo `style=""` en línea | Buena práctica: facilita controlar contraste y tamaño desde un solo lugar | — |
| No usar el color como único indicador; añadir texto explícito | **1.4.1** Uso del color | A |
| Contraste ≥ 4,5:1 (texto normal) / 3:1 (texto grande) | **1.4.3** Contraste (mínimo) | AA |
| Unidades relativas (`rem`/`em`) para el tamaño de letra | Facilita **1.4.4** Cambio de tamaño del texto: respeta el tamaño de letra configurado por el usuario. El uso de `px` no incumple 1.4.4 por sí mismo, porque el zoom del navegador también lo escala. | AA |

### `<examenes>`

| Instrucción del prompt | Relación | Nivel |
|---|---|---|
| `<ol type="A"><li>` para las opciones | **1.3.1** Información y relaciones | A |
| Texto explícito `<strong>(Correcta)</strong>` | **1.4.1** Uso del color; **1.3.1** Información y relaciones | A |
| Explicación en `<p>` dentro del mismo bloque | **1.3.1** Información y relaciones; **1.3.2** Secuencia significativa | A |

---

### Criterios no contemplados en el prompt

| Criterio | Motivo |
|---|---|
| **1.2.x** Medios tempodependientes | El HTML generado no contiene audio ni vídeo. |
| **1.4.2** Control del audio | No hay audio. |
| **1.4.10** Ajuste del contenido (*reflow*) | No se aborda en el prompt. El criterio exceptúa el contenido que necesita una disposición bidimensional, como las tablas de datos; el resto del documento debe comprobarse en la revisión. |
| **1.4.11** Contraste de componentes no textuales | El documento no contiene componentes de interfaz; las imágenes se sustituyen por texto. |
| **1.4.12** Espaciado del texto | No se aborda de forma explícita. Las unidades relativas y la ausencia de estilos en línea lo facilitan, pero debe comprobarse en la revisión. |
| **1.4.13** Contenido con *hover* o foco | No hay contenido emergente. |
| **2.1.x** Accesible por teclado | El documento solo contiene el enlace de salto y enlaces de texto, accesibles por teclado por defecto. |
| **2.2.x** Tiempo suficiente | No hay límites de tiempo ni contenido en movimiento. |
| **2.3.x** Convulsiones | No hay animaciones ni contenido intermitente. |
| **2.4.5** Múltiples vías | Se aplica a conjuntos de páginas; el conversor produce un documento único. |
| **2.5.x** Modalidades de entrada | No hay componentes interactivos más allá de los enlaces. |
| **3.2.x** Predecible | Se aplica sobre todo a la coherencia entre páginas y a componentes interactivos. |
| **3.3.x** Ayuda a la entrada de datos | No hay formularios. |
| **4.1.3** Mensajes de estado | El documento es estático. |
| Nivel **AAA** | Fuera del objetivo de la herramienta. Su aplicación sistemática requiere revisión experta de cada documento. |

---

## Resumen

| Nivel | Situación |
|---|---|
| **A** | El prompt incluye instrucciones para los criterios de nivel A aplicables a documentos HTML estáticos. |
| **AA** | El prompt incluye instrucciones para 1.4.3, 1.4.5, 2.4.6, 2.4.7 y 3.1.2, y facilita 1.4.4. Los criterios 1.4.10 y 1.4.12 deben comprobarse en la revisión. |
| **AAA** | Fuera del alcance. |

El objetivo es que los documentos generados cumplan el nivel AA en los criterios aplicables. El prompt contribuye a ese objetivo, pero el cumplimiento se verifica documento a documento.

---

## Limitaciones

- **Dependencia del modelo.** El comportamiento del prompt puede cambiar con cada versión de Gemini. Este documento corresponde a su uso con Gemini 2.5 y 3.8.
- **Fidelidad del contenido.** Las reglas de fidelidad reducen, pero no eliminan, el riesgo de que el modelo altere el contenido, en particular en fórmulas y diagramas. El resultado debe revisarlo una persona que conozca la materia.
- **Verificación.** El auditor automático de la aplicación solo comprueba los criterios que se pueden evaluar de forma automática. Los demás (calidad de las descripciones, orden de lectura, utilidad real con lector de pantalla) requieren revisión humana.

---

*Desarrollado en el proyecto «Agentes cognitivos para una educación accesible e inclusiva en el aula universitaria» (Universidad Carlos III de Madrid, expediente 2025D373), financiado por el Ministerio de Derechos Sociales, Consumo y Agenda 2030 (Dirección General de Agenda 2030).*
