---
name: arquitectura-computadores
description: Convierte PDFs de Arquitectura de Computadores (AC) a HTML accesible WCAG 2.2. Úsala para material de AC con jerarquía de memoria y cachés, gráficas de rendimiento, formatos de dirección por campos de bits, TLB, segmentación, paralelismo o coherencia de cachés.
codigo: AC
nombre: Arquitectura de Computadores
curso: 3
cuatrimestre: 1
---

## INSTRUCCIONES ESPECÍFICAS: ARQUITECTURA DE COMPUTADORES

### Gráficas de rendimiento y tasas de fallo — CRÍTICO
Las gráficas de barras (tasa de fallos frente a tamaño de bloque, tamaño de caché, asociatividad, speedup, etc.) se convierten SIEMPRE en una `<table>` de datos, además del `<figcaption>`:
- Barras agrupadas: una fila por valor del eje X (p. ej. tamaño de bloque 16, 32, 64…) y una columna por serie de la leyenda (p. ej. caché 4K, 16K, 64K, 256K). `<caption>` con el título y las unidades de ambos ejes.
- Barras apiladas: una columna por componente de la pila (p. ej. forzoso, capacidad, conflicto 1 vía, 2 vías…) y una columna final "Total".
- Los valores se leen de la gráfica con la precisión que permita la escala y se marcan como aproximados en el `<caption>` ("valores aproximados leídos de la gráfica").
- El `<figcaption>` resume la TENDENCIA y su interpretación, no repite la tabla: "La tasa de fallos baja al aumentar el tamaño de caché; con caché de 4K el mínimo está en bloques de 64 bytes y a partir de ahí vuelve a subir."

### Formatos de dirección y campos de bits — CRÍTICO
Toda dirección dividida en campos (etiqueta, índice, desplazamiento, número de página virtual, desplazamiento de página…) se representa OBLIGATORIAMENTE como `<table>`, también cuando aparece dentro de un diagrama de flujo más grande. Nunca solo en prosa.
- Columnas: Campo | Bits | Uso. Filas en orden del bit más significativo al menos significativo. Última fila: "Total" con el ancho de la dirección.
- Una tabla por cada forma de dividir una dirección (p. ej. dirección virtual vista por la TLB, dirección virtual vista por L1, dirección física vista por L2), cada una con su `<caption>`. Estas tablas van ANTES de la descripción de los pasos del flujo.
- Comprobación obligatoria: la suma de los campos debe ser igual al ancho total de la dirección. Si al transcribir no cuadra, revisar la lectura del diagrama; no inventar combinaciones de campos.
- Relaciones que se mantienen siempre y sirven para comprobar: dirección virtual = número de página virtual + desplazamiento de página; dirección física = número de marco físico (lo que devuelve la TLB) + desplazamiento de página; el desplazamiento de página es idéntico en la dirección virtual y en la física.

### Diagramas de flujo de traducción y acceso (TLB, L1, L2)
Se describen como una secuencia ordenada de pasos con `<ol>`, respetando la numeración del original (Paso 1, Paso 2A, Paso 2B, Paso 3):
- En cada paso: qué entra (campo y bits), qué estructura se consulta (TLB, caché L1, caché L2), qué se compara (etiqueta con etiqueta, indicando bits) y adónde va el resultado (a la CPU, al siguiente nivel).
- Indicar explícitamente qué pasos ocurren EN PARALELO (p. ej. indexar L1 con el desplazamiento de página mientras la TLB traduce).
- Las estructuras de tabla (TLB, caché) se describen con sus campos y anchos: "Tabla TLB: etiqueta (43 bits) y datos (28 bits)".

### Jerarquía de memoria y diagramas de bloques
- Las jerarquías se describen de arriba abajo en `<ol>`: Procesador → Registros → L1 → L2 → L3 → Memoria principal, indicando para cada nivel su papel y la tendencia (más rápido / más capacidad).
- Las flechas laterales de tendencia ("Rápido ↔ Lento", "Capacidad baja ↔ alta") se expresan en texto, no se omiten.
- Los diagramas de bloques simples (procesador, caché, búfer de escritura, siguiente nivel) se describen como conexiones: "El procesador escribe a la vez en la caché y en el búfer; ambos envían al siguiente nivel."
- Las ilustraciones decorativas (iconos de velocímetro, cuadrículas que representan bloques) se resumen en una frase, sin describir cada adorno.

### Fórmulas de rendimiento
- Notación con subíndices en MathML: m<sub>L</sub>(L1), m<sub>G</sub>(L2), t<sub>a</sub>, t<sub>f</sub>. No escribir "mL(L1)" ni "mG(L2)" como texto plano pegado.
- Tras cada fórmula, una línea en texto que la lea en lenguaje natural: "El tiempo medio de acceso es el tiempo de acierto de L1 más la tasa de fallos local de L1 por el tiempo de fallo de L1."
- Fórmulas recursivas o con niveles anidados: mostrar la expansión paso a paso si el original la muestra.
- Fórmulas habituales de la asignatura (tiempo medio de acceso, CPI, speedup, ley de Amdahl): mantener los símbolos del original y definir cada símbolo la primera vez que aparece.

### Segmentación, planificación dinámica y paralelismo
- Diagramas de segmentación (etapas IF/ID/EX/MEM/WB por ciclo): tabla con filas = instrucción, columnas = ciclo, celda = etapa o "burbuja"/"parada". Indicar en el `<caption>` dónde hay riesgos y de qué tipo (datos, control, estructural).
- Tablas de Tomasulo / scoreboard / ROB: reproducir como `<table>` con las mismas columnas del original; si hay varias instantáneas por ciclo, una tabla por ciclo con `<caption>` "Estado en el ciclo N".
- Diagramas de estados de protocolos de coherencia (MSI, MESI, MOESI): tabla de transiciones con columnas Estado actual | Evento (lectura/escritura local o del bus) | Acción en el bus | Estado siguiente.

### Código
- Código C/C++, OpenMP, intrínsecas SIMD o ensamblador en `<pre><code class="language-…" aria-label="Código: [descripción]">`.
- Si el código ilustra un efecto sobre la caché (recorrido por filas frente a columnas, blocking, fusión de bucles), añadir tras el bloque una explicación del patrón de acceso a memoria y por qué produce más o menos fallos.

### Terminología
- Términos en inglés habituales en la asignatura (write-through, write-back, cold start misses, cache miss, hit time, TLB, prefetching, speedup) con `<span lang="en">`; en su primera aparición, acompañados de su traducción si el original la da.
- Siglas (TLB, CPI, ROB, SIMD) con `<abbr title="…">` SOLO en su primera aparición del documento; en las siguientes, texto plano. Los niveles de caché (L1, L2, L3) se explican una vez en texto ("L1, caché de primer nivel") y después no llevan `<abbr>`.
