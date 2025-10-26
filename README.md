# El Eco del Ahorro - Blog Estático

## Descripción

Este es un blog estático, limpio, responsivo y optimizado para SEO, construido con HTML y CSS puros. El blog funciona como un centro de contenido para el sitio principal, [cataloguethisweek.com](https://cataloguethisweek.com/), proporcionando análisis inspiradores, estrategias de compra inteligente y guías detalladas sobre folletos de supermercados de todo el mundo.

El proyecto está diseñado para ser ligero, rápido y fácil de mantener, sin depender de JavaScript o frameworks externos. El tema actual es **"Nature Inspired"** (Inspirado en la Naturaleza) con un tono de voz **"Inspirational / Motivational"** (Inspirador / Motivacional), y el contenido está escrito en **español**.

## Características

-   **Totalmente Responsivo:** Diseño "mobile-first" que se ve increíble en todos los dispositivos.
-   **Tema Inspirado en la Naturaleza:** Un diseño orgánico y calmante con una paleta de colores terrosos, la tipografía 'Montserrat' y elementos de diseño suaves para crear una experiencia de usuario positiva y serena.
-   **Optimizado para SEO:** Utiliza etiquetas HTML semánticas (`<article>`, `<nav>`, `<aside>`), una estructura de encabezados adecuada y metaetiquetas únicas para cada página para asegurar una alta visibilidad en los motores de búsqueda.
-   **HTML y CSS Puros:** Sin JavaScript, lo que garantiza tiempos de carga rápidos y simplicidad de mantenimiento.
-   **UI Consistente:** Un encabezado, diseño y pie de página unificados en todas las páginas para una experiencia de usuario profesional y cohesiva.

## Estructura de Archivos

-   `index.html`: La página principal del blog.
-   `styles.css`: Un único archivo CSS que contiene todos los estilos para todo el sitio.
-   `offers.html`: Una subpágina que ofrece una visión general de las categorías de ofertas disponibles en el sitio principal.
-   `about.html`: Una subpágina que detalla la misión de El Eco del Ahorro.
-   `contact.html`: Una subpágina con información de contacto.
-   `*.html` (ej., `es-mercadona-folleto.html`): Páginas de artículos individuales. Cada página es un archivo HTML autocontenido.

## Cómo Añadir un Nuevo Artículo

1.  **Crear Nuevo Archivo HTML:** Duplica un archivo de artículo existente (ej., `us-aldi-ad.html`) para usarlo como plantilla. Nómbralo descriptivamente usando el formato `pais-marca-tema.html`.
2.  **Actualizar Metadatos:** En la sección `<head>`, cambia el `<title>`, `<meta name="description">` y `<meta name="keywords">` en español para reflejar el contenido del nuevo artículo.
3.  **Actualizar Encabezado del Artículo:** Cambia el título `<h1>` y el párrafo `.article-meta` (fecha de publicación, categoría).
4.  **Escribir el Contenido:** Reemplaza el contenido dentro del `div` `.article-content` con tu nuevo artículo en español. Usa etiquetas `<h2>`, `<h3>`, `<p>`, `<ul>` y `<ol>` para una estructura adecuada.
5.  **Actualizar Llamada a la Acción (CTA):** Cambia el enlace y el texto en la sección `.cta-section` para que apunte a la página relevante en cataloguethisweek.com.
6.  **Actualizar Barras Laterales:** Para mejorar el enlazado interno, abre otras páginas de artículos y añade un enlace a tu nuevo artículo en el widget "Otras Guías" dentro de la barra lateral `<aside>`.
7.  **Enlazar desde la Página Principal:** Abre `index.html` y añade un nuevo bloque `<article class="article-card">` en la sección `.articles-grid`, enlazando a tu nuevo archivo HTML. Recuerda actualizar el título (en español) y el extracto.
