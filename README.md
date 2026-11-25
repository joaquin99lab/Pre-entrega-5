# Loop & Lina Crochet

Sitio web de Loop & Lina, un emprendimiento de tejidos de crochet hechos a mano. Presenta la marca, sus productos y sus canales de contacto.

## Páginas

- Inicio: presentación y galería de creaciones.
- Sobre mí: historia del emprendimiento.
- Productos: catálogo de tejidos.
- Preguntas frecuentes: información sobre productos y pedidos.
- Contacto: canales para realizar consultas.

## Tecnologías

- HTML5, SCSS y CSS compilado.
- Bootstrap 5.3.8 por CDN.
- CSS Grid y Flexbox para el diseño adaptable.
- Sass para variables, mixins y parciales reutilizables.

## Estilos SCSS

Los estilos fuente están en `sass/`, organizados por responsabilidad. El archivo `sass/main.scss` importa los parciales y Sass genera `styles/styles.css`, que es el archivo vinculado desde las cinco páginas HTML.

```text
sass/
├── main.scss
├── utilities/
│   ├── _variables.scss
│   └── _mixins.scss
├── base/
│   ├── _tipografia.scss
│   └── _base.scss
├── layout/
│   ├── _header.scss
│   ├── _nav.scss
│   ├── _content.scss
│   └── _footer.scss
└── components/
    ├── _buttons.scss
    ├── _cards.scss
    └── _gallery.scss
```

Para compilar los cambios de SCSS, instalá las dependencias con `npm install` y ejecutá `npm run sass:build`. Durante la edición podés usar `npm run sass:watch` para recompilar automáticamente.

## Estructura

```text
sito-crochet/
├── index.html
├── pages/
│   ├── contacto.html
│   ├── preguntas-frecuentes.html
│   ├── productos.html
│   └── sobre-mi.html
├── styles/
│   ├── styles.css
│   └── styles.css.map
├── sass/
│   ├── main.scss
│   ├── utilities/
│   ├── base/
│   ├── layout/
│   └── components/
├── assets/
│   ├── icons/
│   └── images/
├── package.json
└── README.md
```

## Sitio publicado

https://joaquin99lab.github.io/Pre-entrega-5/

El enlace estará disponible después de activar GitHub Pages desde la rama principal y la carpeta raíz del repositorio.
