# Referencia: registro de fuentes

## `sources/registry.toml`

Cada fuente es una tabla `[[source]]`.

| Campo | Obligatorio | Valores | Significado |
|---|---|---|---|
| `id` | sí | kebab-case único | clave estable (lock, referencias, FTS) |
| `title` | sí | texto | nombre legible |
| `kind` | sí | `official-doc`, `book`, `source`, `community`, `local` | naturaleza |
| `url` | sí | URL | origen canónico |
| `license` | sí | texto | licencia o “ver fuente” |
| `priority` | no | `P0`, `P1`, `P2` | importancia (default `P2`) |
| `update` | no | `daily`, `weekly`, `monthly`, `quarterly`, `yearly`, `manual` | cadencia esperada |
| `fetch` | no | `http`, `local`, `api`, `git`, `manual` | modo de adquisición |
| `ctan` | no | nombre de paquete | enlace a CTAN |
| `owner` | no | texto | autor/organización |
| `tags` | no | lista | búsqueda y agrupación |
| `packaging` | no | `full`, `pointer-only` | ¿se empaqueta el contenido? |
| `notes` | no | texto | aclaraciones |
| `local_glob` | no | globs separados por coma | para `fetch = "local"` |

## Reglas de validación

- `id` único y `[a-z0-9-]`.
- `kind`, `priority`, `update`, `fetch`, `packaging` en sus conjuntos.
- `license` y `url` no vacíos.
- `fetch` http/api/git exige URL `http(s)://`, `git://` o `file://`.
- `kind = "book"` ⇒ `packaging = "pointer-only"`.

## Marca de frescura

`source_state()` compara `fetched_at` del lock con `update`:

| Estado | Cuándo |
|---|---|
| `fresh` | edad ≤ intervalo |
| `stale` | edad > intervalo |
| `missing` | sin entrada en el lock |
| `pointer` | libro/pointer-only (no se descarga) |
| `local` | entrada de TeX Live instalado |
| `skipped` | descarga omitida |
| `manual` | `update = "manual"` |

## `sources/sources.lock.json`

```json
{
  "lockfile_version": 1,
  "generated_at": "2026-12-10T10:00:00Z",
  "sources": {
    "amsmath": {
      "url": "https://...",
      "path": "corpus/raw/amsmath/amsmath.pdf",
      "sha256": "…",
      "etag": "\"…\"",
      "last_modified": "Wed, 01 Jan 2026 00:00:00 GMT",
      "fetched_at": "2026-12-10T10:00:00Z",
      "checked_at": "2026-12-10T10:00:00Z",
      "status": "fetched"
    },
    "texlive-local": {
      "origin": "local",
      "root": "/usr/share/texlive/texmf-dist/doc",
      "files": 4200,
      "manifest_sha": "…",
      "limit": 400,
      "fetched_at": "2026-12-10T10:00:00Z",
      "status": "local"
    }
  }
}
```

- Se fija por hash/versión, no por fecha: reproducible.
- `sync` lo actualiza; se commitea.
- `--check` nunca lo escribe.
