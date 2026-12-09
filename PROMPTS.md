# Registro de uso de IA — Valhalla Landing (`PROMPTS.md`)

## Declaración general
Durante el desarrollo de la landing page de **Valhalla** utilicé asistencia de IA de forma puntual como mentoría técnica paso a paso, revisando, probando y ajustando cada fragmento de código antes de integrarlo al repositorio.

---

## Prompt 1: Estructura HTML5 semántica sin JavaScript
* **Objetivo:** Construir el esqueleto semántico de `index.html` con todas las secciones oficiales de Valhalla, navegación por anclas y componentes interactivos nativos sin JavaScript.
* **Prompt exacto:** "Construye la estructura HTML5 semántica de `index.html` para la landing page de Valhalla usando las secciones oficiales, enlaces internos a anclas y `<details>`/`<summary>` sin JavaScript."
* **Técnica aplicada:** Definición clara de tarea con restricciones técnicas estrictas (HTML5 semántico, cero JS, textos oficiales).
* **Resumen de lo que respondió la IA:** Generó la estructura con `<header>`, `<nav>`, `<main>`, `<section>`, `<aside>`, `<blockquote>`, `<figure>` y `<details>` para el menú móvil y preguntas frecuentes.
* **Qué conservé o cambié y por qué:** Conservé la semántica general y los textos; corregí un `id` duplicado en `#faq` (`faq-newsletter-title`), añadí `id="top"` en `<body>` para el botón **Volver arriba ↑** y cambié el contenedor de indicadores de testimonios de `<div>` a `<nav>` tras verificarlo en el validador W3C.

---

## Prompt 2: Estilos CSS vanilla mobile-first y estados interactivos sin JS
* **Objetivo:** Implementar `css/styles.css` con las variables obligatorias, diseño mobile-first en Flexbox y Grid, resaltado `:target` en testimonios e indicador `+` en preguntas frecuentes.
* **Prompt exacto:** "Quiero que los botones 1, 2 y 3 de testimonios resalten cada tarjeta en orden al hacer clic y que las preguntas frecuentes tengan un círculo con signo más a la derecha sin usar JavaScript."
* **Técnica aplicada:** Contexto visual mediante captura de referencia + restricción de CSS puro sin scripts.
* **Resumen de lo que respondió la IA:** Propuso `.testimonial-card:target` con borde `--color-accent` y `scroll-margin-top`, además de `.faq-question::after` con `content: "+"` y rotación de `45deg` en `.faq-item[open]`.
* **Qué conservé o cambié y por qué:** Conservé ambas soluciones en CSS puro y ajusté los paddings laterales de `.container` (`1rem`, `1.5rem`, `2rem` con `max-width: 1152px`) para que todas las secciones alinearan exactamente al mismo ancho que la sección de precios.

---

## Prompt 3: Enlace de íconos SVG desde `assets/icons/`
* **Objetivo:** Guardar los íconos SVG de la sección *Cómo funciona* como archivos independientes en `assets/icons/` y referenciarlos correctamente en `index.html`.
* **Prompt exacto:** "Tengo el código del SVG y lo guardé desde Visual Studio Code en `assets/icons/`; ¿cómo cambio entonces el `index.html`?"
* **Técnica aplicada:** Pregunta contextualizada sobre estructura de carpetas y buenas prácticas de accesibilidad.
* **Resumen de lo que respondió la IA:** Indicó reemplazar el `<svg>` en línea por `<img src="assets/icons/..." alt="" width="24" height="24">` dentro del `<span class="service-icon" aria-hidden="true">` y revisar el atributo `stroke` dentro del archivo `.svg`.
* **Qué conservé o cambié y por qué:** Apliqué la referencia con `<img>` y `alt=""` decorativo para mantener el HTML limpio y aprovechar la carpeta `assets/icons/`.

---

## Prompt 4: Sección `#pricing` con Tailwind CSS v3.4.17 (Plus A)
* **Objetivo:** Implementar la sección de precios utilizando Tailwind CSS v3 por CDN sin alterar los estilos vanilla del resto de la página.
* **Prompt exacto:** "Implementemos el Plus A en `#pricing` con Tailwind CSS v3.4.17 desactivando `preflight` y usando los colores, fuente y radios de Valhalla."
* **Técnica aplicada:** Restricciones técnicas explícitas (versión fija `3.4.17`, `corePlugins: { preflight: false }`, alcance exclusivo en `#pricing`).
* **Resumen de lo que respondió la IA:** Entregó la configuración de `tailwind.config` en el `<head>` y el marcado de las tarjetas **Básico**, **Pro** y **Empresa** con clases utilitarias responsivas y estados `hover:` y `focus-visible:`.
* **Qué conservé o cambié y por qué:** Conservé la configuración acotada y el diseño de las tres tarjetas, ajustando el contenedor interno a `max-w-[1152px]` para igualar el ancho del resto de secciones.

---

## Reflexión final: errores o imprecisiones detectados y cómo los corregí
1. **Error de validación W3C con `aria-label` en `<div>`:** Inicialmente el contenedor `.testimonial-indicators` era un `<div>` con `aria-label`. Al pasar `index.html` por el **Nu Html Checker (W3C)** apareció un error indicando que `aria-label` no debe usarse en un `<div>` sin rol semántico. Lo detecté gracias al validador y lo corregí cambiándolo por `<nav aria-label="Seleccionar testimonio">`.
2. **Error al enviar formularios con `method="post"` sin backend:** En una versión previa los formularios tenían `method="post"`, lo cual falla en servidores estáticos al no existir backend. Lo detecté al probar el envío en el navegador y lo resolví cambiando a `method="get"` con validación nativa `type="email" required`.
3. **Diferencia de ancho lateral entre `#pricing` y las secciones previas:** Al comparar visualmente Testimonios y Precios en escritorio noté que `.container` tenía `1200px` y `1.25rem` de padding mientras Tailwind usaba `1152px` (`max-w-6xl`) y `2rem` (`lg:px-8`). Lo corregí igualando `--container-max: 1152px` y los paddings responsivos de `.container`.