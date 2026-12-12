# Fuentes de Panel

Sitios de manga y cómics para [Panel](https://github.com/LoyOnDust/panel). Panel no trae ninguno adentro: se instalan desde acá con un clic (*Ajustes › Fuentes › Sugeridas*) o pegando el link de un repositorio: en la PC en *Ajustes (F3) › Fuentes › Repositorios*, en el teléfono en *Ajustes › Otro repositorio*.

| Fuente | Idioma | Tipo |
|---|---|---|
| MangaDex | español (latino y de España), inglés, portugués… | API oficial |
| WeebCentral | inglés | página web |

Cualquiera puede armar su propio repositorio de fuentes y compartirlo: no hace falta pedir permiso ni saber programar, alcanza con entender un poco de HTML. Abajo está todo explicado.

---

## 1. Qué es una fuente

Una fuente es **un archivo `.json`**, una receta que le dice a Panel:

1. dónde está el **catálogo** del sitio y cómo buscar,
2. dónde está la **lista de capítulos** de una serie,
3. dónde están las **imágenes** de un capítulo,
4. (opcional) de dónde sacar la **ficha**: sinopsis, géneros, estado.

No hay código: Panel lee la página del sitio y saca los datos con las reglas que le pongas.

> Panel usa su propio formato. Las extensiones de Mihon/Tachiyomi, Aidoku o Paperback **no sirven** acá: son programas, no recetas.

## 2. Armar tu propio repositorio (paso a paso)

### a. La carpeta

Creá una carpeta con esto adentro:

```
mis-fuentes/
├── index.json        ← la lista de fuentes del repositorio
├── misitio.json      ← una fuente
└── otrositio.json    ← otra fuente (todas las que quieras)
```

`index.json` tiene esta forma:

```json
{
  "name": "Fuentes de Fulano",
  "sources": [
    { "id": "misitio", "name": "Mi Sitio", "lang": "es", "version": 1, "file": "misitio.json", "nsfw": false }
  ]
}
```

- `id`: corto, sin espacios (letras, números, `-` o `_`). Tiene que ser **igual** al `id` de adentro del archivo de la fuente.
- `lang`: `es`, `en`, `pt`… o `multi` si tiene varios idiomas.
- `version`: empezá en 1. Cada vez que cambies la fuente, subila (en el archivo **y** en `index.json`): a quien la tenga instalada, Panel le muestra **ACTUALIZAR**.
- `nsfw`: `true` si el sitio es solo para mayores (Panel la muestra marcada con **+18**).

### b. Probarla sin subir nada

En Panel para PC, *Ajustes (F3) › Fuentes › Repositorios*, pegá la **ruta de la carpeta** (por ejemplo `C:\Users\vos\mis-fuentes`) y agregala. Te muestra las fuentes que hay: instalá la tuya, andá a **Explorar** y fijate si aparecen las portadas, si abre la ficha y si lee un capítulo.

Si algo falla, cambiá el `.json`, subí la `version` y tocá **ACTUALIZAR**.

### c. Compartirla

1. Subí la carpeta a GitHub como un repositorio **público** (con GitHub Desktop: *File › Add local repository*, después **Publish repository** y destildá "Keep this code private").
2. Pasale a la gente el link: `https://github.com/tu-usuario/mis-fuentes`.
3. Lo pegan en *Repositorios* (PC) u *Otro repositorio* (teléfono) y listo.

Si las fuentes están en una subcarpeta del repositorio, también se puede pegar el link de esa carpeta (`https://github.com/usuario/repo/tree/main/carpeta`). Sirve cualquier dirección web donde esté el `index.json`.

### d. O sumala a este repositorio

Si querés que tu fuente aparezca para todos acá, mandá un **pull request** con el `.json` nuevo y su línea en `index.json`. Antes probala bien (paso b).

---

## 3. Escribir una fuente

La forma más fácil es **copiar una que ya ande** y cambiarle las direcciones y las reglas:

- ¿El sitio es una página web común? Copiá **`weebcentral.json`**.
- ¿El sitio tiene una API que devuelve JSON? Copiá **`mangadex.json`**.

### Ejemplo mínimo (página web)

Un sitio imaginario donde el catálogo está en `https://misitio.com/lista?q=texto&p=2`:

```json
{
  "id": "misitio",
  "name": "Mi Sitio",
  "lang": "es",
  "version": 1,
  "format": "html",
  "base": "https://misitio.com",
  "delay_ms": 1000,
  "series_path": "/manga/",

  "browse": {
    "url": "{base}/lista?q={query}&p={page}",
    "page_size": 24,
    "item": "div.tarjeta",
    "title": "h3",
    "link": "a@href",
    "cover": "img@data-src | img@src"
  },

  "chapters": {
    "url": "{series}",
    "item": "ul.capitulos > li",
    "name": "a",
    "link": "a@href",
    "date": "span.fecha",
    "newest_first": true
  },

  "pages": {
    "url": "{chapter}",
    "images": ["div.lector img"],
    "attrs": ["data-src", "src"]
  },

  "details": {
    "title": "h1",
    "synopsis": "div.sinopsis",
    "genres": "a.genero",
    "status": "span.estado"
  }
}
```

Para encontrar los selectores: abrí el sitio en Chrome, clic derecho sobre una portada › **Inspeccionar**, y mirá qué etiqueta y qué clase la envuelve.

### Las reglas

**En páginas web (`"format": "html"`)** las reglas son selectores CSS:

| Regla | Qué toma |
|---|---|
| `"h1"` | el texto del primer `h1` |
| `"img@src"` | el atributo `src` de la primera `img` |
| `"@href"` | un atributo del propio elemento (dentro de `item`) |
| `"last:div"` | el **último** `div` que encuentre |
| `"img@data-src \| img@src"` | prueba la primera; si no da nada, la segunda |

**En APIs (`"format": "json"`)** las reglas son rutas dentro de la respuesta:

| Regla | Qué toma |
|---|---|
| `"data"` | el campo `data` |
| `"attributes.title.en"` | campo dentro de campo |
| `"title.*"` | el primer valor que haya en `title` |
| `"tags[*]"` | todos los elementos de la lista |
| `"relationships[type=cover_art]"` | el elemento de la lista que cumpla eso |
| `"https://sitio/manga/{id}"` | plantilla: lo de entre llaves es una ruta |
| `{$.baseUrl}` / `{.}` | desde la raíz de la respuesta / el valor mismo |

### Variables de las direcciones

| Dónde | Variables |
|---|---|
| todas | `{base}` y las de `options` |
| `browse.url` | `{query}` (lo buscado), `{query_part}`, `{sort}`, `{sort_raw}`, `{order}`, `{offset}` (0, 32, 64…), `{page}` (1, 2, 3…), `{filters}` |
| `chapters.url` | `{series}` (dirección de la serie), `{series_id}` (lo que sigue a `id_after`), `{offset}` |
| `pages.url` | `{chapter}` (dirección del capítulo), `{chapter_id}` |

### Todas las partes

| Parte | Para qué |
|---|---|
| `base`, `hosts` | dirección del sitio y otros dominios suyos (imágenes, API) |
| `delay_ms`, `headers` | pausa entre pedidos y encabezados como `Referer` (sé amable con el sitio: 1000 ms o más) |
| `series_path` | parte de la dirección que tienen las series (ej. `/manga/`) |
| `browse` | catálogo y búsqueda: `url`, `page_size`, `item`, `title`, `link`, `cover`; extras: `cover_replace`, `query_strip`, `order_values`, `query_param`, `vars` |
| `chapters` | capítulos: `url`, `item`, `name`, `link`, `date`, `newest_first`; en API también `page_size`, `total`, `skip_if`, `dedupe`, `sort_by_number` |
| `pages` | imágenes: `url`, y `images` + `attrs` (HTML) o `item` + `image` (API) |
| `details` | ficha: `title`, `synopsis`, `genres`, `status`, `year`, `kind` y `anilist` (el número de AniList, para anotar solo) |
| `filters` | `sorts` (órdenes: `["Nombre", "valor"]`), `search_sort`, `types`, `status`, `tags` (fijos en `options` o pedidos al sitio con `options_from`) |
| `options` | lo que elige quien la usa, como el idioma; cada elección define variables para las direcciones (mirá `mangadex.json`) |
| `rows` | filas extra de Explorar, con nombre y orden |

## 4. Problemas comunes

| Pasa esto | Probá |
|---|---|
| Explorar sale vacío | el `item` no coincide: revisalo con *Inspeccionar*. Algunos sitios arman la página con JavaScript: buscá en *Inspeccionar › Red* el pedido que trae los datos y usá esa dirección |
| Las portadas no cargan | el sitio pide `Referer`: agregalo en `headers`. O la imagen está en `data-src` en vez de `src` |
| Los capítulos salen al revés | cambiá `newest_first` |
| El sitio corta después de un rato | subí `delay_ms` |
| Error al instalar | el `.json` tiene un error de formato (una coma de más, una comilla). Pegalo en [jsonlint.com](https://jsonlint.com) |

## 5. Ser buena gente

- No hagas fuentes de sitios que pidan no ser leídos por programas.
- Dejá un `delay_ms` razonable: Panel lee como una persona, no como un robot que descarga todo.
- Si podés, apoyá a los autores y a las editoriales oficiales.
