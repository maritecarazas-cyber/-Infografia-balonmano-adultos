# 🤾‍♂️ Infografía Interactiva: Dinámica y Táctica del Balonmano para Adultos

Una aplicación web educativa de un solo archivo (Single-File PWA) diseñada para explicar de forma inmersiva y táctica los fundamentos del balonmano a un público adulto (30 a 50 años). 

Este proyecto combina un diseño moderno basado en *Bento UI*, estética *Dark Mode* premium, animaciones CSS avanzadas y principios pedagógicos de asimilación rápida.

---

## 🌟 Características Principales

* **Single-File PWA:** Todo el código (HTML, CSS, JavaScript, Service Worker simulado y Web Manifest) convive dentro de un único archivo `.html`, facilitando su distribución y ejecución.
* **Diseño Bento UI / Glassmorphism:** Interfaz modular sofisticada con paneles translúcidos que ofrecen profundidad visual y jerarquía clara.
* **Cancha Táctica Visual:** Una representación diagramada con CSS de la pista de 40x20m, incluyendo tokens de jugadores en posiciones tácticas reales (Defensa 6-0 vs Ataque Posicional).
* **Interacciones Avanzadas (Hover Effects):**
  * *Text Underline Hover:* Subrayados degradados dinámicos en conceptos clave.
  * *Profile Cards:* Tarjetas de posiciones de jugadores con animación de doble capa vertical.
  * *Creative Menu Hover:* Líneas expansivas en el menú de navegación superior.
  * *Hard Hover Effects:* Revelación de contenido con expansión de área y redimensionamiento de tipografía en la sección de técnicas de lanzamiento.
* **Autoevaluación Interactiva:** Un módulo de quiz programado en JavaScript vanilla para validar el aprendizaje del usuario.
* **Accesibilidad (a11y):** Botón para alternar a "Alto Contraste", navegación funcional por teclado (tabindex) y enlace de "salto al contenido principal".

---

## 🛠️ Tecnologías Utilizadas

* **HTML5:** Estructura semántica.
* **CSS3:** Variables nativas, flexbox/grid, transiciones y pseudo-elementos avanzados para animaciones (sin dependencias de librerías de animación externas).
* **JavaScript (Vanilla):** Lógica del quiz, alternador de temas y registro del Service Worker.
* **Bootstrap 5 (CDN):** Sistema de grillas responsivo y utilidades estructurales base.

---

## 🚀 Instrucciones de Uso

Al ser un proyecto *Zero-Build* empaquetado en un solo archivo, la ejecución es inmediata:

1. **Uso local:** Descarga el código y guárdalo como `index.html`. Ábrelo directamente en tu navegador web moderno favorito (Chrome, Firefox, Edge, Safari).
2. **Uso como PWA (Instalable):** Para probar las capacidades de Progressive Web App (instalación en escritorio/móvil), debes alojar el archivo en un servidor que provea `HTTPS` (por ejemplo: GitHub Pages, Vercel, Netlify, o un servidor local como `Live Server` en VS Code).

---

## 📚 Fuentes y Referencias

El contenido táctico e histórico de esta aplicación ha sido estructurado tomando como referencia:
* **Stanford University Open Virtual Assistant Lab (Storm):** Reporte de investigación sobre la historia del balonmano, sus orígenes en Grecia, la evolución de 11 a 7 jugadores y logros en clubes europeos. [Enlace al reporte original](https://storm.genie.stanford.edu/conversation/137587).
* Reglamento básico y morfología del balonmano estandarizado (IHF).

---

## 👩‍💻 Autoría

Diseñado y desarrollado por **María Teresa Carazas Olórtegui** (2026).