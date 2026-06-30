# 🛠️ Stack Tecnológico y Reglas de Desarrollo

> [!NOTE]
> IA: Analiza los archivos de este proyecto y rellena los siguientes apartados manteniendo un estilo directo y limpio.

## 📦 Stack Tecnológico
- **Frontend / Framework:** Vanilla HTML/JS con carga de módulos ES (ESM) dinámicos vía CDN. Se usa React únicamente incrustado para renderizar shaders WebGL puntuales.
- **Estilos / CSS:** CSS Vanilla embebido (usando variables nativas CSS / Custom Properties en `:root` para tokens de diseño). No se usan frameworks como Tailwind ni preprocesadores.
- **Librerías de Animación:** Animaciones CSS nativas (`@keyframes`, transiciones), sliders con Embla Carousel (`embla-carousel`), y shaders WebGL dinámicos (`@paper-design/shaders-react`).
- **Gestión de Estado / Otras herramientas:** JavaScript puro (Manipulación del DOM clásica), `IntersectionObserver` para cargas diferidas y detección en scroll.

## 🎨 Preferencias de Diseño y Branding
- **Paleta de Colores:** 
  - Corporativos/Acentos: Azul Corporativo (`#0084FF`), Azul Transición (`#3AAEEB`), Cian (`#7ED0E0`), Cian Brillante (`#7CE3F2`), Azul Profundo (`#0656D2`).
  - Neutros: Grafito (`#1A1A1A`), Blanco (`#FFFFFF`), Negro (`#000000`), Gris Medio (`#6B7280`), Gris Suave (`#F8F9FA`), Borde (`#EAEAEA`).
- **Tipografía:** 
  - Titulares y Displays: **Fraunces** (Serif elegante).
  - Cuerpo y textos generales: **Poppins** (Sans-serif limpio).
- **Estilo Visual:** Diseños limpios, estructurados y con fondos predominantemente claros/blancos a menos que se indique lo contrario.

## 📜 Reglas de Código (Guía de Estilo)
- **Estructura:** Código modular, componentes limpios y funciones pequeñas y descriptivas.
- **Formato:** JavaScript Vanilla moderno (ES6+ async/await, modules). Alta densidad de comentarios descriptivos para separar lógicamente secciones y comportamientos (ej. variables CSS agrupadas, lógicas de carruseles separadas).
- **Restricciones:** No añadir librerías nuevas sin preguntar primero.
