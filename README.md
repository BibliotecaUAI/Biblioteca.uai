# Boceto Página Biblioteca UAI

Boceto navegable del nuevo sitio de Bibliotecas UAI, alineado con uai.cl y con el sello propio de la Biblioteca (vidrio líquido con lente).

## Qué hay en esta carpeta

| Archivo | Qué es |
|---|---|
| `index.html` | **El boceto actual.** Portada en 2 versiones (botón «Versión 1 / Versión 2» en la franja negra superior) y las páginas Servicios, Recursos, Investigación y Mi cuenta. |
| `boceto-anterior.html` | Versión anterior del boceto, por si se quiere comparar. |
| `prototipo.html` | Prototipo con las 79 páginas del sitio actual. Los enlaces del boceto a páginas internas abren aquí. |
| `fuentes/` | Letra Geomanist (la de bibliotecas.uai.cl). |
| `.nojekyll` | Indica a GitHub Pages que publique los archivos tal cual. |

- **Versión 1 «Institucional»:** lo más cercano a uai.cl (tarjetas rectas, celeste UAI #009FE3).
- **Versión 2 «Institucional + sello Biblioteca»:** la misma estructura con tarjetas de vidrio redondeadas y cursiva Cormorant.

Las imágenes, el logo UAI y el sello CNA se cargan desde bibliotecas.uai.cl y uai.cl, y la letra Cormorant Garamond desde Google Fonts: el boceto necesita internet para verse completo. El efecto de lente funciona en Edge y Chrome; en Safari, Firefox y iPhone se ve como vidrio difuminado.

## Publicar en GitHub Pages

1. En el repositorio, haz clic en **«uploading an existing file»** (o **Add file → Upload files**).
2. Arrastra **todo el contenido** de esta carpeta: `index.html`, `boceto-anterior.html`, `prototipo.html`, `README.md`, `.nojekyll` y la carpeta `fuentes`.
3. Aprieta **Commit changes**.
4. Ve a **Settings → Pages**, elige **Deploy from a branch**, rama **main** y carpeta **/ (root)**, y aprieta **Save**.
5. En uno o dos minutos aparece arriba **«Your site is live at…»** con la dirección.

Si no aparece la opción Pages, el repositorio debe ser **público** (Settings → General → Change visibility).

## Antes de publicar, revisar

- **Enlaces de Mi cuenta** (Entrar, Mis préstamos, Mis solicitudes, Multas y bloqueos): armados con la dirección habitual del catálogo Primo; falta probarlos con sesión iniciada.
- **Licencia de Geomanist**: al publicar, los archivos de `fuentes/` quedan descargables; confirmar que la licencia de la UAI lo permite.
- **Biblioteca invita**: muestra las actividades publicadas en el sitio (la más reciente es de noviembre de 2026); no hay próximos eventos cargados.
- **Fotos de quienes recomiendan**: solo está la de Mayra Carrasco (foto de ejemplo del sitio); el resto aparece con iniciales.
- **Textos de navegación redactados para el boceto** (no vienen del sitio): por ejemplo «¿Qué necesitas hacer hoy?», las etapas de la «Ruta del investigador» y la agrupación de servicios por necesidad.
