# Valhalla — Landing Page de Auditoría y Calidad de Software

Landing page oficial de **Valhalla**, diseñada y desarrollada bajo un enfoque **Mobile-First**, con **HTML5 semántico**, **CSS3 modular sin frameworks en el núcleo**, **cero JavaScript propio** e integración controlada de **Tailwind CSS v3.4.17** exclusivamente para la sección de precios (`#pricing`).

---

## Datos de la entrega

| Campo | Detalle |
| :--- | :--- |
| **Proyecto** | Valhalla Landing Page |
| **Autora** | Valeria Correa Salazar |
| **Clan** | Nakamoto |
| **Cohorte** | Cohorte 8 (DL_MEDC8+) |
| **Repositorio público** | [github.com/valeryco/valhalla-landing-valeria-correa](https://github.com/valeryco/valhalla-landing-valeria-correa) |
| **Sitio publicado (GitHub Pages)** | [valeryco.github.io/valhalla-landing-valeria-correa](https://valeryco.github.io/valhalla-landing-valeria-correa/) |

---

## Estructura del proyecto

```text
valhalla-landing-valeria-correa/
├── assets/
│   ├── icons/
│   │   ├── analytics.svg
│   │   ├── guidance.svg
│   │   └── publishing.svg
│   └── img/
│       ├── about-developer.jpg
│       ├── avatar-amelia.jpg
│       ├── avatar-jacobo.jpg
│       ├── avatar-mariana.jpg
│       ├── screenshot-desktop-1440.png
│       ├── screenshot-mobile-375.png
│       └── screenshot-w3c.png
├── css/
│   └── styles.css
├── index.html
├── PROMPTS.md
└── README.md

```

---

## Capturas de pantalla y validación

### 1. Vista móvil (`375 px`)
![Vista móvil 375px](assets/img/screenshot-mobile-375.png)

### 2. Vista escritorio (`1440 px`)
![Vista escritorio 1440px](assets/img/screenshot-desktop-1440.png)

### 3. Validación W3C Markup Validator
![Validación W3C sin errores](assets/img/screenshot-w3c.png)
---

## Decisiones técnicas y arquitectura

1. **HTML5 semántico y accesible:**
* Se estructuró cada bloque según su propósito real en el documento (`<header>`, `<nav>`, `<main>`, `<section>`, `<aside>`, `<figure>`, `<blockquote>` y `<footer>`), evitando el uso de contenedores genéricos innecesarios.
* Se definió una jerarquía única de encabezados (`<h1>` exclusivo en el Hero y `<h2>` / `<h3>` por sección), acompañada de atributos `aria-label`, `aria-labelledby`, `aria-hidden="true"` para elementos decorativos y etiquetas `<label class="visually-hidden">` asociadas a cada campo mediante `for` e `id`.
* Se incorporó `<body id="top">` para permitir el retorno inmediato al inicio desde el pie de página (`<a href="#top">`) sin depender de scripts.


2. **Interactividad nativa con cero JavaScript:**
* **Menú móvil (`<details class="mobile-menu">` + `<summary class="mobile-menu-toggle">`):** resuelve la apertura y cierre del menú en pantallas pequeñas de forma nativa, soportando clic, toque y navegación por teclado (`Enter` y `Espacio`) con cero JavaScript.
* **Acordeón de preguntas frecuentes (`#faq`):** utiliza `<details class="faq-item">` y `<summary class="faq-question">`, complementado en CSS con el pseudo-elemento `::after` (`+`) y el selector `[open]` para rotar el indicador visual al desplegar cada respuesta.
* **Selector de testimonios (`#testimonials`):** implementa navegación por anclas internas (`#testimonial-1`, `#testimonial-2`, `#testimonial-3`) dentro de `<nav class="testimonial-indicators" aria-label="Seleccionar testimonio">` y resalta la tarjeta activa mediante la pseudo-clase CSS `:target` junto con `scroll-margin-top`.


3. **Sistema de diseño CSS3 (Mobile-First, Flexbox y CSS Grid):**
* Todos los tokens visuales se centralizaron en `:root` (`--color-bg`, `--color-surface`, `--color-footer`, `--color-accent`, `--color-text`, `--color-muted`, `--color-on-accent`, `--color-error`, radios `--radius-pill` y `--radius-card`, y tipografía `Inter` cargada con `preconnect` y `display=swap`).
* Se aplicó **Flexbox** para alineaciones unidimensionales (encabezado, barra de navegación, formularios y footer) y **CSS Grid** para composiciones bidimensionales (`#about`, `#services`, `#faq`, `#testimonials`), escalando desde 1 columna en móvil (`375 px`) hasta rejillas de 2 y 3 columnas en escritorio (`1440 px`).


4. **Formularios estáticos compatibles con GitHub Pages:**
* Al tratarse de un sitio 100 % estático sin servidor backend, los formularios de suscripción (`#home` y `#faq`) emplean `method="get"`, `type="email"` y `required`, evitando errores `405 Method Not Allowed` al enviar y ofreciendo validación nativa HTML5 junto con estados visuales en CSS.



---

## Plus realizados

* **Plus A — Sección Precios (`#pricing`) con Tailwind CSS v3.4.17 (CDN):**
* Se integró **Tailwind CSS v3.4.17** desde su CDN oficial (`https://cdn.tailwindcss.com/3.4.17`) configurando `corePlugins: { preflight: false }` dentro de `tailwind.config`.
* **Justificación:** desactivar `preflight` impide que el reset global de Tailwind altere los estilos base del resto del sitio, mientras que `theme.extend` reutiliza exactamente la paleta (`bg`, `surface`, `footer`, `accent`, `text`, `muted`, `onAccent`, `error`), la tipografía `Inter` y los radios (`pill`, `card`) de Valhalla para construir las tres tarjetas (**Básico** 40 USD, **Pro** 70 USD destacado y **Empresa** 110 USD) con utilidades responsivas (`sm:`, `md:`, `lg:`) y estados interactivos (`hover:`, `focus-visible:`).


* **Plus B — Registro detallado de prompting (`PROMPTS.md`):**
* Se documentaron los prompts empleados, las técnicas de redacción aplicadas, los ajustes realizados sobre cada salida y una reflexión crítica sobre errores detectados y resueltos.



---

## Declaración de uso de IA

* **¿Se utilizó IA?** Sí, como herramienta de mentoría técnica paso a paso, consulta de estándares web y apoyo en documentación.
* **División entre apoyo de IA y autoría propia:** La IA actuó como copiloto técnico para explorar alternativas de HTML5 semántico, patrones en CSS puro sin JavaScript y configuración acotada de Tailwind CSS v3.4.17. Todas las decisiones de arquitectura, la integración manual del código, la gestión de ramas en Git Flow, las pruebas responsivas (`375 px` y `1440 px`), la validación W3C y las correcciones finales fueron ejecutadas y verificadas directamente por mí.

### Trazabilidad del uso de IA por etapa

| Etapa del desarrollo | Apoyo recibido de la IA | Intervención, validación y criterio propio |
| --- | --- | --- |
| **1. Arquitectura HTML5 semántica** | Propuesta de estructura base con etiquetas semánticas (`<header>`, `<nav>`, `<main>`, `<section>`, `<aside>`, `<figure>`, `<blockquote>`, `<footer>`) y componentes `<details>`/`<summary>` sin JS. | Audité los identificadores del documento, corregí un `id` duplicado en `#faq`, incorporé `id="top"` en `<body>` para el regreso superior y reemplacé `<div class="testimonial-indicators">` por `<nav>` tras validar en W3C. |
| **2. Estilos CSS3 mobile-first e interactividad sin JS** | Consulta de técnicas en CSS puro para resaltar testimonios con `:target` y animar el indicador `+` en `<details>` con `::after` y `[open]`. | Ajusté los tokens de diseño en `:root`, unifiqué el ancho máximo del contenedor (`.page-container`) y calibré los paddings responsivos para alinear visualmente todas las secciones con `#pricing`. |
| **3. Integración de íconos SVG externos** | Guía sobre referenciar archivos independientes desde `assets/icons/` mediante `<img>` sin duplicar texto en lectores de pantalla. | Guardé `publishing.svg`, `analytics.svg` y `guidance.svg` en `assets/icons/` y los vinculé con `alt=""` dentro de contenedores con `aria-hidden="true"`. |
| **4. Sección `#pricing` con Tailwind CSS v3.4.17 (Plus A)** | Configuración de `tailwind.config` con `preflight: false` y extensión de paleta, tipografía `Inter` y radios del sistema de diseño. | Comprobé que no existieran colisiones con `css/styles.css`, ajusté el contenedor (`max-w-[1216px]`) y validé contraste, foco visible (`focus-visible:`) y adaptación en móvil, tablet y escritorio. |
| **5. Flujo Git, validación W3C y documentación** | Acompañamiento en comandos de Git Flow (`feature/*` -> `develop` -> `main`), mensajes de commit convencionales y estructura de `README.md` y `PROMPTS.md`. | Ejecuté el análisis en **Nu Html Checker (W3C)** hasta lograr cero errores, generé las capturas de evidencia y verifiqué el despliegue en GitHub Pages. |

### Principios de supervisión y control técnico

* **Respeto estricto a cero JavaScript:** Se descartaron soluciones basadas en `<script>` (como cerrar automáticamente `<details class="mobile-menu">` al pulsar un enlace), priorizando el comportamiento nativo accesible del navegador y el cumplimiento total de los requisitos del proyecto.
* **Cero código sin verificar:** Ningún fragmento sugerido se integró sin inspección previa en Visual Studio Code, pruebas de visualización en DevTools (`375 px` y `1440 px`) y validación formal en W3C.
* **Detalle completo de prompts:** El registro de prompts exactos, respuestas, cambios efectuados y lecciones aprendidas se encuentra en [`PROMPTS.md`](https://www.google.com/search?q=./PROMPTS.md).

---

## Retos técnicos encontrados y soluciones aplicadas

1. **Aislamiento de Tailwind CSS v3.4.17 respecto al CSS vanilla del proyecto:**
* *Problema:* Al cargar Tailwind CSS desde CDN, su hoja base (`preflight`) puede reiniciar márgenes, encabezados y listas de las secciones escritas en CSS propio.
* *Solución:* Se desactivó `preflight` (`corePlugins: { preflight: false }`), se extendieron los tokens de Valhalla en `theme.extend` y se restringieron las clases utilitarias únicamente a `<section id="pricing">`, igualando además el ancho máximo (`1216px`) y los márgenes laterales respecto a `.page-container`.


2. **Error de validación W3C por uso de `aria-label` en un `<div>`:**
* *Problema:* El validador oficial **Nu Html Checker** reportó error en `<div class="testimonial-indicators" aria-label="Seleccionar testimonio">` porque `<div>` carece de rol semántico para recibir `aria-label`.
* *Solución:* Se sustituyó el `<div>` por `<nav class="testimonial-indicators" aria-label="Seleccionar testimonio">`, resolviendo el error de validación y mejorando la navegación semántica.


3. **Interactividad completa y envío de formularios sin JavaScript ni backend:**
* *Problema:* En un entorno estático como GitHub Pages, `method="post"` produce error al enviar formularios, y la ausencia de JS exige resolver estados visuales con CSS/HTML nativo.
* *Solución:* Se configuraron los formularios con `method="get"`, `type="email"` y `required`; se usó `:target` con `scroll-margin-top` para destacar testimonios; y se aplicó `::after` + `[open]` en `<details>` para el acordeón de preguntas frecuentes.
