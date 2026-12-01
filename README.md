# Boceto Página Biblioteca UAI

Boceto navegable del nuevo sitio de Bibliotecas UAI, con la línea visual del Fondo Rosa Markmann en colores UAI.

## Qué hay en esta carpeta

| Archivo | Qué es |
|---|---|
| `index.html` | El boceto: portada, Servicios, Recursos, Investigación y Mi cuenta (todo en un archivo). |
| `prototipo.html` | Prototipo con las 79 páginas del sitio actual. Los enlaces del boceto a páginas internas abren aquí. |
| `fuentes/` | Letra Geomanist (la de bibliotecas.uai.cl). |
| `.nojekyll` | Indica a GitHub Pages que publique los archivos tal cual. |

Las imágenes se cargan desde bibliotecas.uai.cl y la letra Cormorant Garamond desde Google Fonts, así que el boceto necesita internet para verse completo.

## Publicar en GitHub Pages

1. En GitHub, crea un repositorio nuevo (por ejemplo `boceto-biblioteca-uai`).
2. Sube **todo el contenido** de esta carpeta: `index.html`, `prototipo.html`, la carpeta `fuentes` y el archivo `.nojekyll`.
   - Desde la web: botón **Add file → Upload files** y arrastra los archivos y la carpeta.
3. Ve a **Settings → Pages**.
4. En **Source** elige **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`. Guarda.
5. En uno o dos minutos GitHub muestra la dirección, por ejemplo `https://bibliotecauai.github.io/boceto-biblioteca-uai/`.

## Antes de publicar, revisar

- **Enlaces de Mi cuenta** (Entrar, Mis préstamos, Mis solicitudes, Multas y bloqueos): se armaron con la dirección habitual del catálogo Primo de la UAI y falta probarlos con sesión iniciada.
- **Licencia de Geomanist**: es una letra con licencia. Al publicar, los archivos de `fuentes/` quedan descargables; confirmar que la licencia de la UAI lo permite (el sitio del Fondo Rosa Markmann ya la usa igual).
- **Textos de navegación redactados para el boceto** (no vienen del sitio): títulos como «¿Qué necesitas hacer hoy?», «Índice de servicios», «La base de datos de la Biblioteca», las etapas de la «Ruta del investigador» y la agrupación de servicios por necesidad.
