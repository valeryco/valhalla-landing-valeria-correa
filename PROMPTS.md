# Registro de uso de IA — Valhalla Landing (`PROMPTS.md`)

## Declaración general
Durante el desarrollo de la landing page de **Valhalla** utilicé asistencia de IA de forma puntual como apoyo técnico y de mentoría paso a paso, manteniendo la toma de decisiones, revisión del código y comprensión de cada línea bajo mi responsabilidad.

---

## Prompt 1: Estructura HTML5 semántica sin JavaScript
* **Objetivo:** Definir la estructura semántica de `index.html` con todas las secciones oficiales de Valhalla, navegación por anclas y componentes interactivos nativos sin JavaScript.
* **Prompt exacto:** "Construye la estructura HTML5 semántica de `index.html` para la landing page de Valhalla usando las secciones oficiales, enlaces internos a anclas y `<details>`/`<summary>` sin JavaScript."
* **Técnica aplicada:** Tarea específica con restricciones claras (HTML5 semántico, sin JS, textos oficiales).
* **Resumen de lo que respondió la IA:** Entregó el esqueleto completo con `<header>`, `<main>`, `<section>`, `<article>`/`<ul>` y `<details>` para preguntas frecuentes y menú móvil.
* **Qué conservé o cambié y por qué:** Conservé la semántica y los textos oficiales, y revisé que cada `id` fuera único y que los enlaces apuntaran a las anclas correctas del mismo `index.html`.

---

## Prompt 2: Estilos CSS vanilla mobile-first con tokens obligatorios
* **Objetivo:** Crear `css/styles.css` con las variables CSS del sistema de diseño, enfoque mobile-first (`320 px` a `1440 px+`), Flexbox y Grid.
* **Prompt exacto:** "Crea `css/styles.css` con las variables de color, tipografía Inter, radios de borde y layouts en Flexbox y Grid con enfoque mobile-first y clases en inglés."
* **Técnica aplicada:** Contexto del sistema de diseño + restricciones de CSS vanilla y nombres en inglés.
* **Resumen de lo que respondió la IA:** Generó `:root` con los tokens, reglas base, componentes de botones/tarjetas/formularios y media queries para tablet y escritorio.
* **Qué conservé o cambié y por qué:** Conservé los tokens y la estructura en capas; ajusté detalles como el botón "Volver arriba" enlazándolo a `#top` en el `<body>` y refiné el diseño en cápsula del formulario.

---

## Prompt 3: Uso de íconos SVG desde `assets/icons/`
* **Objetivo:** Integrar los íconos SVG de servicios en `assets/icons/` y enlazarlos limpiamente en `index.html`.
* **Prompt exacto:** "Tengo el código de un ícono SVG; ¿cómo lo guardo en `assets/icons/` y cómo lo enlazo en `index.html`?"
* **Técnica aplicada:** Pregunta práctica con contexto de carpeta y archivo.
* **Resumen de lo que respondió la IA:** Explicó cómo guardar el `.svg` en `assets/icons/`, enlazarlo con `<img>` (`alt=""` decorativo) y cuidar el color del trazo.
* **Qué conservé o cambié y por qué:** Guardé los archivos en `assets/icons/` y los referencié en `index.html` verificando nombres y rutas relativas.

---

## Prompt 4: Sección `#pricing` con Tailwind CSS v3 (Plus A)
* **Objetivo:** Implementar la sección de precios con Tailwind CSS v3.4.17 sin afectar el CSS vanilla del resto de la página.
* **Prompt exacto:** "Configura Tailwind CSS v3.4.17 con `preflight` desactivado y extiende los colores, fuente y radios para construir la sección `#pricing` con los planes Básico, Pro y Empresa."
* **Técnica aplicada:** Restricciones técnicas estrictas (versión fija, `preflight: false`, alcance limitado a `#pricing`).
* **Resumen de lo que respondió la IA:** Propuso el script de CDN `3.4.17`, el bloque `tailwind.config` con `corePlugins: { preflight: false }` y las tarjetas de precios responsivas.
* **Qué conservé o cambié y por qué:** Conservé la configuración acotada para que el núcleo siga gobernado por `css/styles.css` y verifiqué los tres planes y el enlace a `#faq`.

---

## Reflexión final: errores o imprecisiones de la IA y cómo los detecté
* **Detalle al enlazar `css/styles.css`:** En una edición rápida del `<head>` faltó cerrar con `>` la etiqueta `<link rel="stylesheet" href="css/styles.css">`; lo detecté al revisar el marcado y al inspeccionar cómo cargaban los estilos.
* **ID duplicado en `#faq`:** Se repitió `id="faq-title"` en dos elementos; lo detecté revisando la validez semántica y unicidad de los identificadores en el HTML.
* **Envío de formulario con `method="post"` en sitio estático:** Usar `POST` hacia un ancla sin backend puede generar error en entornos estáticos; lo detecté al probar el envío del correo y cambiarlo a `method="get"` con validación HTML5 nativa.