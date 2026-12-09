# Vortiq Systems — Landing Page

## Datos del estudiante

- **Nombre completo:** Luisa Estrada
- **Clan:** Ritchie
- **Cohorte:** 8+

## Proyecto

Landing page corporativa de una sola página para **Vortiq Systems**, desarrollada con HTML5 y CSS vanilla. El sitio presenta información de empresa, servicios, preguntas frecuentes y testimonios.

## Enlaces

- [Repositorio en GitHub](https://github.com/LuisaEstradaY/valhalla-landing-luisa-estrada)
- [Sitio publicado en GitHub Pages](https://luisaestraday.github.io/valhalla-landing-luisa-estrada/)


## Decisiones técnicas

1. **Etiquetas semánticas:** se utilizaron `header`, `main`, `section`, `article`, `details`, `summary`, `blockquote`, `figure` y `footer` porque representan mejor el contenido que contenedores genéricos. Esto mejora la jerarquía documental, la navegación por lectores de pantalla y la comprensión del HTML.
2. **Grid y Flexbox:** `Grid` organiza las columnas principales de Nosotros, Servicios y Preguntas, mientras `Flexbox` se usa en componentes y alineaciones lineales como el menú, formularios, tarjetas de servicios, testimonios y pie de página. Esta combinación permite adaptar cada estructura según su necesidad.
3. **Menú móvil sin JavaScript:** el menú usa un `input` de tipo `checkbox` junto con su `label`. Al cambiar el estado del checkbox, CSS muestra o oculta la lista de navegación mediante el selector `:checked`, manteniendo la página sin JavaScript.

## Responsive

La implementación usa enfoque mobile-first desde 320 px. El breakpoint corporativo se aplica a partir de **913 px**, reorganizando navegación, formularios, secciones principales y testimonios para escritorio.

## Sistema de diseño

El CSS usa variables para fondos, superficies, acento naranja `#FF7A1A`, texto, mensajes secundarios y estados de error. Se usan radios de 999 px para controles y de 24 px para tarjetas e imágenes.

## Plus realizados

No se realizó una sección con framework Plus A. No se añadió Tailwind ni Bootstrap al core del sitio.

## Uso de IA

Sí. Se utilizó IA como asistente puntual para la documentación del proyecto. Las modificaciones finales se revisaron directamente en el código.

## Retos encontrados

- Adaptar las clases ya presentes en el HTML a una hoja CSS vanilla y mantener una apariencia consistente sin depender del CDN para toda la maquetación.
- Mantener navegación, formularios y tarjetas funcionales en pantallas pequeñas sin JavaScript.
- Resolver el carrusel con desplazamiento horizontal en móvil y una cuadrícula de tres columnas a partir de 913 px.

## Cumplimiento ISO-7Q

El sitio cumple la norma ISO-7Q al presentar una solución web semántica, accesible, responsive, mantenible y publicada mediante buenas prácticas de desarrollo y documentación.
