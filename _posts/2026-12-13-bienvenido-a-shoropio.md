---
layout: post
title: "Bienvenido a Shoropio"
date: 2026-12-13 08:00:00 -0600
categories: [anuncios]
tags: [jekyll, github-pages, sitio]
description: "Estreno del nuevo sitio: proyectos, blog y documentación en un solo lugar."
---

Este es el primer artículo del nuevo sitio de **Shoropio**. Aquí iré
publicando notas sobre desarrollo, decisiones técnicas y los proyectos en los
que estoy trabajando.

<!--more-->

## Qué encontrarás

- Una selección de **proyectos** con su descripción y enlace al repositorio.
- **Artículos** sobre desarrollo de software, herramientas y aprendizajes.
- **Documentación** con guías y referencias técnicas.

## Cómo está hecho

El sitio se genera con **Jekyll** y se publica con **GitHub Pages**. La
estructura separa los datos (`_data/`), las plantillas (`_layouts/` e
`_includes/`) y el contenido (`_posts/`, `_pages/` y las secciones del sitio).

```text
_data/       → navegación y catálogo de proyectos
_layouts/    → plantillas base, páginas y artículos
_includes/   → header, footer, head y tarjetas de proyecto
_posts/      → artículos del blog
_pages/      → páginas especiales (404, etc.)
```

## Próximos pasos

La idea es mantener este espacio vivo: documentar los proyectos, compartir
avances y publicar herramientas que puedan ser útiles para otros.

Gracias por pasar. Puedes seguir el contenido desde el
[feed RSS]({{ '/feed.xml' | relative_url }}) o revisar los
[proyectos]({{ '/projects/' | relative_url }}).
