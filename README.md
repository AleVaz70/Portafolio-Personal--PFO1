# Portafolio Personal — PFO1

Este proyecto es la **Práctica Formativa Obligatoria 1 (PFO1)** de la materia de Desarrollo Web. 
Consiste en una landing page de portafolio personal desarrollada con HTML5 y CSS3, 
que incluye secciones de presentación, proyectos, habilidades, películas favoritas y contacto.

🌐 **URL publicada:** https://portafolio-personal-pfo-1.vercel.app/

---

## Checklist - Práctica Formativa Obligatoria 1

### Estructura del Proyecto:
- [x] Archivo `index.html` ubicado en la raíz.
- [x] Carpeta `css` que contenga el archivo `styles.css`.
- [x] Carpeta `img` para recursos gráficos.
- [x] Archivo `README.md` creado, con descripción del TP y checklist.

### Repositorio y Publicación:
- [x] Repositorio en GitHub creado.
- [x] Proyecto subido al repositorio.
- [x] Proyecto publicado utilizando Vercel.
- [x] La URL de publicación se indica en este README.

### Uso de Google Fonts:
- [x] Enlace a Google Fonts incluido en la sección `head` del HTML.
- [x] La tipografía importada se aplica en el sitio.
- [x] **¿Por qué elegiste esa fuente?**  
  Elegí **Roboto** porque es una fuente sans-serif moderna, muy legible en pantallas de distintos tamaños y ampliamente usada en interfaces profesionales. Transmite claridad y seriedad, lo que encaja con el perfil de una QA Tester. 

### HTML:
- [x] El documento inicia con la declaración DOCTYPE y usa `lang="es"`.
- [x] Se han incluido las metaetiquetas obligatorias: charset y viewport.
- [x] Se ha definido un título descriptivo: "Mi Portafolio Personal".
- [x] Se han vinculado correctamente el archivo CSS y el enlace a Google Fonts.
- [x] Barra de navegación (`nav`) presente con 5 enlaces.
- [x] Se han insertado al menos 4 comentarios explicativos con ideas de mejora futura en el HTML.

#### Secciones obligatorias en `main`:
- [x] Presentación Personal (id `sobre-mi`)
- [x] Tarjetas/Columnas (id `tarjetas`)
- [x] Listado de Habilidades (id `habilidades`)
- [x] Películas Favoritas (id `peliculas`)
- [x] Formulario de Contacto (id `contacto`)

### CSS:
- [x] Existe el archivo `styles.css` con estilos personalizados.
- [x] Se utilizan selectores basados en clases e identificadores.
- [x] La tipografía de Google Fonts se aplica en todos los elementos.

#### Layout y Organización:
- [x] Se organizó el layout con Flexbox en la sección de tarjetas, habilidades y contacto.
- [x] **¿Qué ventajas encontraste al usar Flexbox o Grid?**  
  Flexbox me permitió organizar las tarjetas y categorías de habilidades de forma dinámica, adaptándose automáticamente al ancho disponible con `flex-wrap`. Esto simplificó mucho el diseño responsivo sin necesidad de calcular manualmente los anchos de cada columna.

#### Estilización de Componentes:
- [x] Se personalizaron estilos de botones, enlaces y formularios.
- [x] Se ajustaron dimensiones de imágenes y contenedores con unidades relativas (`rem`, `%`, `max-width`).
- [x] Se implementaron animaciones y transiciones.
- [x] **¿Qué animación o transición implementaste?**  
  Implementé efectos `hover` con `transform: translateY(-5px)` en las tarjetas de proyectos y películas, y `transform: scale(1.05)` en la foto de perfil y los items de habilidades. También agregué `transition` en botones del formulario y links de redes sociales con cambio de color de fondo. Las elegí porque dan feedback visual inmediato al usuario, haciendo la página más interactiva sin ser invasiva.

### Consideraciones Adicionales:
- [x] El diseño es responsivo y se visualiza correctamente en distintos dispositivos.
- [x] Se aplicaron buenas prácticas de accesibilidad (atributo `alt` en todas las imágenes).
- [x] Se añadieron comentarios en el HTML describiendo la función de cada sección y decisiones de diseño.
