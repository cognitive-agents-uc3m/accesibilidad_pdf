<div align="center">

<p align="center">
  <img src="docs/img/financiacion.jpg"
       alt="Logotipos del Gobierno de España, del Ministerio de Derechos Sociales, Consumo y Agenda 2030, de la Dirección General de Agenda 2030 y de la Agenda 2030"
       width="760">
</p>

Esta publicación ha sido realizada con el apoyo financiero del Ministerio de Derechos Sociales, Consumo y
Agenda 2030. El contenido de dicha publicación es responsabilidad exclusiva de la entidad
subvencionada y no refleja necesariamente la opinión del Ministerio de Derechos Sociales, Consumo y
Agenda 2030

<img src="static/Logo_UC3M.png" alt="Logotipo de la Universidad Carlos III de Madrid" width="160">

# Accesibilidad PDF

### Las transparencias de clase, también para quien no las ve

Convierte el material docente en PDF en **HTML accesible**, pensado para leerse con un lector de pantalla
de principio a fin: títulos que se pueden recorrer, tablas con cabeceras y gráficas convertidas en datos.

[![Aplicación en Cloud Run](https://img.shields.io/badge/app-en_producción-003B77?style=for-the-badge&logo=googlecloud&logoColor=white)](https://accesibilidad-pdf-66041181251.europe-southwest1.run.app)
&nbsp;
![Objetivo WCAG 2.2](https://img.shields.io/badge/WCAG-2.2-15803D?style=for-the-badge)
&nbsp;
![29 asignaturas](https://img.shields.io/badge/asignaturas-29-C8002D?style=for-the-badge)

![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Gemini en Vertex AI](https://img.shields.io/badge/Gemini-Vertex_AI-8E75B2?logo=googlegemini&logoColor=white)
![Auditoría con axe-core](https://img.shields.io/badge/auditoría-axe--core-663399)

</div>

---

## Antes y después

Un PDF de transparencias suele llegar a un lector de pantalla como texto suelto, sin estructura. Esta es la misma
diapositiva (*Arquitectura de Computadores, tema de memoria caché*) leída de las dos formas:

| | Lo que oye el estudiante con el **PDF original** | Lo que oye con el **HTML generado** |
|---|---|---|
| Título | «Arquitectura de computadores UC3M Reducción de la tasa de fallos…» (cabecera y título mezclados) | «Encabezado nivel 2: Reducción de la tasa de fallos: aumento del tamaño de bloque» |
| Gráfica de barras | «Imagen» o nada | Una **tabla de datos** con tamaño de bloque y tasa de fallos para cada caché, más una frase con la tendencia |
| Fórmula | «m L L1 t a L1» | MathML con subíndices y la fórmula leída en lenguaje natural |
| Formato de dirección | Números sueltos: «51 13 8 7 6» | Tabla *campo / bits / uso* que suma los 64 bits de la dirección virtual |

---

## Cómo funciona

```mermaid
flowchart LR
    A["📄 PDF de la asignatura"] --> B["Prompt base<br/>(reglas WCAG)"]
    S["Instrucciones de la asignatura<br/>(.gemini/skills)"] --> B
    C["Instrucciones propias<br/>del profesor"] --> B
    B --> G["Gemini<br/>(Vertex AI)"]
    G --> H["HTML accesible<br/>+ índice navegable"]
    H --> V["Revisar y editar"]
    V --> W["Auditoría WCAG<br/>(axe-core)"]
    V --> D["Descargar · Copiar"]
    H --> R[("Historial<br/>Cloud Storage")]
```

1. **Eliges la asignatura y subes el PDF.** Cada asignatura tiene sus propias reglas: no se convierte igual una
   transparencia de Cálculo que una de Interfaces de Usuario.
2. **Ajustas las instrucciones.** Puedes activar o desactivar cada regla de la asignatura, añadir indicaciones
   propias y comprobar antes de convertir que no se contradicen entre sí.
3. **Gemini genera el HTML.** La app limpia el resultado y le añade un índice navegable.
4. **Lo revisas.** Puedes ver la vista previa y el código, corregirlo y pasar la auditoría automática.
5. **Queda guardado** en el historial de *Contenido Accesible*, organizado por asignatura.

---

## Qué puedes hacer

| | Funcionalidad | En pocas palabras |
|---|---|---|
| 🔄 | **Conversión** | PDF a HTML semántico: jerarquía de títulos, listas, tablas, figuras y fórmulas en MathML. |
| 🎛️ | **Instrucciones por asignatura** | Reglas específicas de cada materia que se pueden activar o desactivar, más instrucciones personalizadas que se recuerdan entre sesiones. |
| 🧩 | **Verificación de compatibilidad** | Detecta si dos instrucciones activas se contradicen antes de lanzar la conversión. |
| ✏️ | **Edición del resultado** | Botón *Editar* o doble clic sobre la vista previa. Se puede escribir sobre el documento o cambiar el código, y al guardar se actualiza también el historial. |
| ✅ | **Auditoría WCAG** | Análisis automático con axe-core, con las violaciones clasificadas por gravedad y un enlace a cada criterio. |
| 🗂️ | **Contenido Accesible** | Historial de todas las conversiones por asignatura: ver, descargar o eliminar. |
| 🤖 | **Elección de modelo** | `gemini-2.5-flash` (recomendado) o `gemini-3.8-flash` (más reciente). |

---

## Asignaturas

Grado en Ingeniería Informática, UC3M. Cada asignatura es un fichero `SKILL.md` con sus reglas de conversión
(ver [cómo añadir una](#añadir-una-asignatura)).

<details>
<summary><strong>1.º curso</strong> (11 asignaturas)</summary>

| Código | Asignatura | Cuatrimestre |
|---|---|---|
| AL | Álgebra Lineal | 1.º |
| CAL | Cálculo | 1.º |
| FIS | Física | 1.º |
| PROG | Programación | 1.º |
| TBUI | Técnicas de Búsqueda y Uso de la Información | 1.º |
| TEOE | Técnicas de Expresión Oral y Escrita | 1.º |
| EST | Estadística | 2.º |
| LOG | Lógica | 2.º |
| MD | Matemática Discreta | 2.º |
| PFI | Principios Físicos de la Ingeniería Informática | 2.º |
| TC | Tecnología de Computadores | 2.º |

</details>

<details>
<summary><strong>2.º curso</strong> (9 asignaturas)</summary>

| Código | Asignatura | Cuatrimestre |
|---|---|---|
| CALDIF | Cálculo Diferencial Aplicado | 1.º |
| EC | Estructura de Computadores | 1.º |
| EDA | Estructura de Datos y Algoritmos | 1.º |
| FGE | Fundamentos de Gestión Empresarial | 1.º |
| IS | Ingeniería del Software | 1.º |
| TALF | Teoría de Autómatas y Lenguajes Formales | 1.º |
| IA | Inteligencia Artificial | 2.º |
| PDS | Principios de Desarrollo de Software | 2.º |
| SSOO | Sistemas Operativos | 2.º |

</details>

<details>
<summary><strong>3.º curso</strong> (8 asignaturas)</summary>

| Código | Asignatura | Cuatrimestre |
|---|---|---|
| AC | Arquitectura de Computadores | 1.º |
| CSI | Criptografía y Seguridad Informática | 1.º |
| HYO | Heurística y Optimización | 1.º |
| IU | Interfaces de Usuario | 1.º |
| RDO | Redes de Computadores | 1.º |
| AA | Aprendizaje Automático | 2.º |
| DSO | Diseño de Sistemas Operativos | 2.º |
| FFBBDD | Ficheros y Bases de Datos | 2.º |

</details>

<details>
<summary><strong>4.º curso</strong> (1 asignatura)</summary>

| Código | Asignatura | Cuatrimestre |
|---|---|---|
| DPDS | Dirección de Proyectos de Desarrollo de Software | 1.º |

</details>

---

## Acceso

La aplicación requiere iniciar sesión con la **cuenta institucional UC3M**, y el acceso está restringido al personal
autorizado.

---

## Para desarrolladores

### Estructura

```
accesibilidad_pdf/
├── main.py                 # FastAPI: rutas, OAuth, llamadas a Gemini, auditoría, historial
├── asignaturas.py          # BASE_PROMPT común y construcción del prompt final
├── skills_loader.py        # Carga .gemini/skills/*/SKILL.md al arrancar
├── .gemini/skills/         # Una carpeta por asignatura con su SKILL.md
├── templates/              # index.html y login.html (Jinja2)
├── static/                 # app.js (frontend sin frameworks) y styles.css
├── justificaciones/        # Justificación del prompt y criterios WCAG
├── Dockerfile              # Imagen con Chromium para la auditoría con Playwright
└── cloudbuild.yaml         # Build y despliegue en Cloud Run
```

### Ejecutar en local

```bash
cp .env.example .env        # y rellenar las credenciales
pip install -r requirements.txt
playwright install chromium
python main.py              # http://127.0.0.1:8000
```

Para iniciar sesión en local, `http://127.0.0.1:8000/auth/callback` tiene que estar entre los URI de redirección
autorizados del cliente OAuth.

### Añadir una asignatura

Crea `.gemini/skills/<nombre>/SKILL.md`. La app lo detecta sola al arrancar, sin tocar código:

```markdown
---
name: arquitectura-computadores
description: Convierte PDFs de Arquitectura de Computadores (AC) a HTML accesible…
codigo: AC
nombre: Arquitectura de Computadores
curso: 3
cuatrimestre: 1
---

## INSTRUCCIONES ESPECÍFICAS: ARQUITECTURA DE COMPUTADORES

### Gráficas de rendimiento — CRÍTICO
- …
```

Cada sección `###` aparece en la app como una instrucción que se puede activar o desactivar. Antes de desplegar,
conviene probarla con un PDF real de la asignatura.

### Desplegar

```bash
gcloud builds submit --config cloudbuild.yaml .
```

Construye la imagen, la sube a Artifact Registry y despliega el servicio `accesibilidad-pdf` en Cloud Run
(`europe-southwest1`). Las credenciales se leen de Secret Manager.

---

## Créditos

Basado en las técnicas de accesibilidad de **Lourdes Moreno** y **Patricia Faro** (UC3M, 2017–2021).

## Financiación

<p align="center">
  <img src="docs/img/financiacion.jpg"
       alt="Logotipos del Gobierno de España, del Ministerio de Derechos Sociales, Consumo y Agenda 2030, de la Dirección General de Agenda 2030 y de la Agenda 2030"
       width="760">
</p>

Esta publicación ha sido realizada con el apoyo financiero del Ministerio de Derechos Sociales, Consumo y Agenda 2030. El contenido de dicha publicación es responsabilidad exclusiva de la entidad subvencionada y no refleja necesariamente la opinión del Ministerio de Derechos Sociales, Consumo y Agenda 2030.

Proyecto «Agentes cognitivos para una educación accesible e inclusiva en el aula universitaria» (Universidad Carlos III de Madrid, expediente 2025D373).

## Licencia

Copyright 2026 Universidad Carlos III de Madrid.

Este software se distribuye bajo la [Licencia Pública de la Unión Europea, versión 1.2 (EUPL-1.2)](LICENSE). Consulta también el fichero [NOTICE](NOTICE).
