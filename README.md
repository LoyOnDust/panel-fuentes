# Fuentes de Panel

Sitios de manga para [Panel](../). Panel no trae ninguno adentro: se instalan desde acá con un clic
(F3 › Fuentes › Sugeridas) o pegando el link de este repositorio en F3 › Fuentes.

| Fuente | Idioma | Tipo |
|---|---|---|
| MangaDex | español (latino y de España), inglés, portugués… | API oficial |
| WeebCentral | inglés | página web |

## Cómo está armado

- `index.json` lista las fuentes: `id`, `name`, `lang`, `version` y `file`.
- Cada fuente es un `.json` con la dirección del sitio y las reglas para leerlo.
- Si cambiás una fuente, subí su `version` (en el archivo y en `index.json`): Panel muestra **ACTUALIZAR**.

## Escribir una fuente

Hay dos clases, según `format`:

**`"html"`** (lo normal, páginas web). Las reglas son selectores CSS:
- `"h1"` toma el texto; `"img@src"` un atributo; `"last:div"` el último que encuentre.
- Varias opciones se separan con `" | "`: gana la primera que dé algo.

**`"json"`** (sitios con API). Las reglas son rutas o plantillas:
- `"data"`, `"attributes.title.en"`, `"title.*"` (el primer valor), `"tags[*]"` (todos), `"relationships[type=cover_art]"` (el que cumpla).
- Plantillas con rutas entre llaves: `"https://sitio/title/{id}"`. `{$.x}` lee desde la raíz de la respuesta y `{.}` es el valor mismo.

Partes de una fuente (mirá `weebcentral.json` y `mangadex.json` como ejemplo):

| Parte | Para qué |
|---|---|
| `base`, `hosts` | dirección del sitio y otros dominios suyos (imágenes, API) |
| `delay_ms`, `headers` | pausa entre pedidos y encabezados (sé amable con el sitio) |
| `browse` | catálogo y búsqueda: `url` (variables `{query}` `{query_part}` `{sort}` `{sort_raw}` `{order}` `{offset}` `{page}` `{filters}`), `item`, `title`, `link`, `cover` |
| `chapters` | lista de capítulos: `url` (`{series}` `{series_id}` `{offset}`), `item`, `name`, `link`, `date`; en API también `page_size`, `total`, `skip_if`, `dedupe`, `sort_by_number` |
| `pages` | imágenes de un capítulo: `url` (`{chapter}` `{chapter_id}`), `images` (HTML) o `item` + `image` (API) |
| `details` | ficha: sinopsis, géneros, estado, año y el número de AniList |
| `filters` | órdenes, tipos, estados y géneros (fijos en `options` o pedidos al sitio con `options_from`) |
| `options` | lo que elige quien la usa, como el idioma; cada elección define variables para las direcciones |
| `rows` | filas extra de Explorar |

Panel trae pruebas que leen estos archivos con respuestas de ejemplo (`cargo test sources`).
