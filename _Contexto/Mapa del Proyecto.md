# 🗺️ Mapa del Proyecto

## 🎯 Objetivo del Proyecto
Landing page corporativa e interactiva para **FERGO Capital**, diseñada para presentar sus servicios de dirección ejecutiva y gestión estratégica de recursos humanos con una experiencia visual premium, fluida y con elementos interactivos como fondos WebGL.

## 📂 Arquitectura de Carpetas Principal
Al tratarse de un proyecto Vanilla HTML contenido principalmente en un único archivo, la estructura es directa y minimalista:

- `/` (Raíz del proyecto):
  - `index.html`: Archivo central que contiene el marcado (HTML), el diseño visual (CSS en línea) y toda la lógica interactiva (JavaScript Vanilla y módulos cargados dinámicamente).
  - `FERGO_LOGO.png`: Logotipo corporativo, utilizado en el navbar y como favicon de la web.
- `/_Contexto/`: Directorio dedicado a la documentación interna del proyecto (archivos de stack, reglas y este mapa).

## 🔗 Dependencias Clave del Proyecto
Dado que la web no cuenta con un sistema de dependencias basado en Node.js (`package.json`), las herramientas clave se importan dinámicamente desde CDN (ESM):

- **`embla-carousel` / `embla-carousel-autoplay`**: Proporciona la lógica para el carrusel de tarjetas de la sección "¿Por qué FERGO?", ofreciendo soporte táctil, arrastre y reproducción automática.
- **`@paper-design/shaders-react`**: Se encarga de renderizar la malla animada interactiva (Mesh Gradient) basada en WebGL, visible en el fondo de la sección inicial (Hero).
- **`react` y `react-dom`**: Importados exclusivamente de forma aislada para poder ejecutar los componentes visuales interactivos de `@paper-design`, sin afectar al resto de la lógica Vanilla del proyecto.
