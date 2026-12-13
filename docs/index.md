---
layout: page
title: "Documentación"
description: "Guías, referencias y notas técnicas del sitio y sus proyectos."
permalink: /docs/
---

Esta sección reúne la documentación técnica: cómo está construido el sitio,
cómo publicar cambios y cómo agregar contenido nuevo.

## Cómo está construido el sitio

El sitio usa **Jekyll** y se publica automáticamente con **GitHub Pages** cada
vez que se hace push a la rama `main`.

| Elemento | Ubicación |
| --- | --- |
| Configuración global | `_config.yml` |
| Navegación | `_data/navigation.yml` |
| Proyectos | `_data/projects.yml` |
| Layouts | `_layouts/` |
| Includes | `_includes/` |
| Páginas especiales | `_pages/` |
| Artículos | `_posts/` |
| Estilos y scripts | `assets/css/`, `assets/js/` |

## Publicar cambios

```bash
git add .
git commit -m "Describe el cambio"
git push origin main
```

GitHub Pages recompila el sitio automáticamente en uno o dos minutos.

## Añadir un proyecto

Agrega una entrada en `_data/projects.yml`:

```yaml
- name: "Nombre del proyecto"
  description: "Descripción breve del proyecto."
  url: "https://github.com/shoropio/mi-proyecto"
  tags: ["Tecnología", "Plataforma"]
  status: "activo"
  featured: true
```

Los proyectos con `featured: true` aparecen en la página de inicio.

## Escribir un artículo

Crea un archivo en `_posts/` con el formato `AAAA-MM-DD-titulo.md`:

```markdown
---
layout: post
title: "Título del artículo"
date: 2026-12-13 10:00:00 -0600
categories: [notas]
tags: [jekyll, github-pages]
description: "Resumen que aparece en el listado del blog."
---

Contenido del artículo.
```

## Sitemap y feed

- El sitemap se genera desde `sitemap.xml`.
- El feed RSS se publica en `/feed.xml` mediante `jekyll-feed`.
- `robots.txt` apunta al sitemap para los buscadores.
