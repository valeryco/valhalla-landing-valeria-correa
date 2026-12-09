# Valhalla — Landing Page de Auditoría y Calidad de Software

Landing page oficial de **Valhalla**, desarrollada con **HTML5 semántico**, **CSS vanilla mobile-first** y cero JavaScript propio, publicada en GitHub Pages.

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

## Capturas de pantalla y validación

### 1. Vista móvil (`375 px`)
![Vista móvil 375px](assets/img/screenshot-mobile-375.png)

### 2. Vista escritorio (`1440 px`)
![Vista escritorio 1440px](assets/img/screenshot-desktop-1440.png)

### 3. Validación W3C Markup Validator
![Validación W3C sin errores](assets/img/screenshot-w3c.png)

---

## Decisiones técnicas

1. **HTML5 semántico y componentes interactivos sin JavaScript:**
   * Estructuré el documento utilizando etiquetas semánticas según su función real (`<header>`, `<nav>`, `<main>`, `<section>`, `<aside>`, `<blockquote>`, `<figure>` y `<footer>`), evitando contenedores genéricos innecesarios.
   * Tanto el **menú móvil** como el acordeón de **preguntas frecuentes (`#faq`)** se construyeron de forma nativa con `<details>` y `<summary>`, añadiendo un indicador visual `+` en CSS puro (`::after` y `[open]`) que rota al desplegarse, garantizando accesibilidad por teclado (`Enter` y `Espacio`) sin una sola línea de JavaScript.
   * Los controles de **testimonios (`#testimonials`)** se implementaron como enlaces internos (`#testimonial-1`, `#testimonial-2`, `#testimonial-3`) dentro de un `<nav aria-label="Seleccionar testimonio">`, resaltando la tarjeta seleccionada mediante la pseudo-clase CSS `:target` y `scroll-margin-top`.

2. **Sistema de diseño con variables CSS, Flexbox y CSS Grid (Mobile-First):**
   * Definí todos los tokens de diseño en `:root` (`--color-bg`, `--color-surface`, `--color-footer`, `--color-accent`, `--color-text`, `--color-muted`, `--color-on-accent`, `--color-error`, tipografía `Inter` y radios `999px` y `24px`) para asegurar consistencia en toda la interfaz.
   * Empleé **Flexbox** para alineaciones unidimensionales (barra de navegación, cabeceras, formularios y pie de página) y **CSS Grid** para las distribuciones bidimensionales (`#about`, `#services`, `#faq`, `#testimonials`), partiendo de una columna en móvil y escalando hacia rejillas de dos y tres columnas en tablet y escritorio, con un `.container` alineado a `1152px` (`max-w-6xl`).

3. **Formularios estáticos con validación HTML5 nativa:**
   * Como la aplicación es 100 % frontend estático sin backend, configuré los formularios de suscripción con `type="email"`, `required` y `method="get"`, evitando errores `405 Method Not Allowed` al enviar en entornos estáticos y aplicando retroalimentación visual de error (`--color-error: #FF6B6B`) con pseudo-clases CSS (`:invalid:not(:placeholder-shown)`).

---

## Plus realizados

* **Plus A — Sección Precios (`#pricing`) con Tailwind CSS v3.4.17 (CDN):**
  * Elegí **Tailwind CSS v3** cargándolo desde su CDN oficial (`https://cdn.tailwindcss.com/3.4.17`) con `corePlugins: { preflight: false }` dentro de `tailwind.config`.
  * **Por qué lo elegí:** me permitió construir las tres tarjetas de planes (**Básico** 40 USD, **Pro** 70 USD destacado y **Empresa** 110 USD) usando utilidades responsivas (`sm:`, `md:`, `lg:`) y estados (`hover:`, `focus-visible:`) con los mismos colores y tipografía extendidos en `theme.extend`, sin sobrescribir ni alterar los estilos vanilla del núcleo del sitio.
* **Plus B — Documentación de prompting (`PROMPTS.md`):**
  * Documenté los prompts utilizados durante el proyecto, las técnicas aplicadas, los ajustes realizados sobre cada respuesta y una reflexión sobre errores detectados y corregidos.

---

## Declaración de uso de IA

* **¿Se utilizó IA?** Sí, como apoyo técnico y de mentoría paso a paso durante el desarrollo.
* **En qué se utilizó:** revisión de HTML5 semántico, organización de CSS vanilla mobile-first, ajustes de interacción sin JavaScript (`:target`, `<details>`, `<nav>`), configuración acotada de Tailwind CSS v3 sin `preflight` para `#pricing` y apoyo en la documentación.
* **Dónde está documentado:** el registro completo de prompts, respuestas, cambios realizados y reflexión se encuentra en [`PROMPTS.md`](./PROMPTS.md).

---

## Retos encontrados y cómo los resolví

1. **Integrar Tailwind CSS v3 sin romper el CSS vanilla del resto del sitio:**
   * *Solución:* desactivé `preflight` en `tailwind.config`, extendí los tokens de Valhalla en `theme.extend` y limité las clases de Tailwind exclusivamente a `<section id="pricing">`, igualando además el ancho máximo (`1152px`) y los paddings laterales del `.container` para mantener alineación vertical perfecta entre secciones.
2. **Validación W3C en los controles de testimonios:**
   * *Solución:* el validador W3C reportó que `aria-label` no es válido sobre un `<div>` genérico (`testimonial-indicators`); lo resolví reemplazando ese `<div>` por `<nav aria-label="Seleccionar testimonio">`, mejorando la semántica y dejando el HTML limpio.
3. **Interactividad visual sin JavaScript en testimonios, FAQ, formularios y ancla superior:**
   * *Solución:* implementé `:target` con `scroll-margin-top` para resaltar el testimonio activo, `::after` con rotación en `[open]` para el ícono `+` de las preguntas frecuentes, `method="get"` en los formularios para evitar fallos `POST` en GitHub Pages, e `id="top"` en `<body>` para el enlace **Volver arriba ↑**.