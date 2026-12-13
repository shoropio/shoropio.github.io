# shoropio.github.io

Sitio personal de **Shoropio**, publicado con GitHub Pages en
<https://shoropio.github.io/>.

## Estructura

```text
.
├── _config.yml
├── _data/
│   ├── navigation.yml
│   └── projects.yml
├── _includes/
│   ├── head.html
│   ├── header.html
│   ├── footer.html
│   └── project-card.html
├── _layouts/
│   ├── default.html
│   ├── home.html
│   ├── page.html
│   └── post.html
├── _pages/
│   └── 404.md
├── _posts/
│   └── 2026-12-13-bienvenido-a-shoropio.md
├── assets/
│   ├── css/style.scss
│   ├── js/main.js
│   ├── images/og-image.png
│   └── icons/favicon.png
├── blog/index.html
├── projects/index.html
├── docs/index.md
├── index.md
├── about.md
├── robots.txt
└── sitemap.xml
```

## Desarrollo local

```bash
gem install bundler jekyll
jekyll serve
```

El sitio queda disponible en <http://localhost:4000>.

## Publicar

GitHub Pages compila automáticamente la rama `main`:

```bash
git add .
git commit -m "Actualiza el sitio"
git push origin main
```
