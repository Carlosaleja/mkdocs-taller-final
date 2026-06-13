# Referencia técnica

Esta página resume la configuración utilizada en el archivo `mkdocs.yml`.

## Configuración principal

| Elemento | Función |
|---|---|
| `site_name` | Define el nombre del sitio |
| `theme` | Configura el tema visual |
| `nav` | Define el menú de navegación |
| `plugins` | Agrega funcionalidades adicionales |
| `markdown_extensions` | Activa funciones avanzadas de Markdown |

## Plugins utilizados

- `search`: permite buscar contenido dentro del sitio.
- `git-revision-date-localized`: muestra la fecha de última modificación.
- `minify`: optimiza el HTML generado.

## Extensiones utilizadas

- `admonition`
- `pymdownx.details`
- `pymdownx.superfences`
- `pymdownx.tabbed`
- `pymdownx.highlight`
- `toc`

## Comando para construir el sitio

```bash
mkdocs build