<!-- ============================================================================
     README NUEVO → Stritu/kda/README.md
     Demo pública: https://stritu.github.io/kda/
     ============================================================================ -->

# K/DA — FIRESTARTER: el regreso

[![Demo](https://img.shields.io/badge/Demo-GitHub%20Pages-222222?style=for-the-badge&logo=github&logoColor=white)](https://stritu.github.io/kda/)

Landing page **responsive** sobre el regreso de K/DA: el EP *FIRESTARTER* (cuatro
canciones), las voces detrás de Ahri, Akali, Evelynn y Kai'Sa, y la apertura de
Worlds 2026.

> 🌐 **[Ver la web publicada](https://stritu.github.io/kda/)**

<!-- Captura: sustituye por tu PNG real
![Captura de la landing page](assets/preview.png)
-->

## Qué incluye

- **Hero** con animación ambiental (disco y anillos) y llamadas a la acción.
- **Navegación fija** con anclas a las seis secciones: FIRESTARTER, Detrás, Voces, Integrantes, Setlist e Historia.
- **Marquesina** continua, duplicando el contenido para que el bucle no tenga salto.
- **Setlist desplegable**: cada canción abre su nota y solo puede haber un panel abierto a la vez.
- **Accesibilidad**: enlace *Saltar al contenido*, `aria-expanded`/`aria-controls`, foco visible y pausa de animaciones fuera de pantalla con `IntersectionObserver`.
- **SEO y redes**: metadatos Open Graph / Twitter Card y `theme-color`.
- **Fuentes autocontenidas** (Unbounded, Syne e Instrument Sans, licencia OFL) sin dependencias de Google Fonts.

## Tecnologías

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

CSS con custom properties y `clamp()` para la tipografía fluida; JavaScript vanilla
sin frameworks ni build.

## Ejecutar en local

No requiere instalación. Clona el repo y abre `index.html` en el navegador, o sirve
la carpeta:

```sh
python -m http.server 8000
# visita http://localhost:8000
```

## Estructura

| Archivo | Contenido |
| --- | --- |
| `index.html` | Estructura semántica, metadatos y contenido |
| `styles.css` | Tokens de diseño, layout responsive y animaciones |
| `app.js` | Marquesina, acordeón del setlist y pausa de animaciones |
| `assets/` | Imágenes y fuentes |

## Publicación

El proyecto está desplegado con **GitHub Pages**. Los cambios en `master` se
publican automáticamente en `https://stritu.github.io/kda/`.

---

**Temas sugeridos para el repo** (`About` → engranaje): `html`, `css`, `javascript`, `web-design`, `responsive`, `landing-page`, `accessibility`.
