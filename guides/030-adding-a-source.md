# Guía: añadir una fuente

## 1. Decide tipo y licencia

| `kind` | Uso | `packaging` |
|---|---|---|
| `official-doc` | manuales oficiales, guías | `full` |
| `book` | libros (aunque sean libres) | `pointer-only` |
| `source` | código, repos, archivos | `full` |
| `community` | foros, wikis, Q&A | `full` o pointer según licencia |
| `local` | TeX Live instalado | `full` |

Regla dura: un `book` **debe** ser `pointer-only`. El texto con copyright no se
empaqueta; solo metadatos y enlace.

## 2. Añade la entrada

En `sources/registry.toml`:

```toml
[[source]]
id = "mi-fuente"
title = "Mi fuente"
kind = "official-doc"
url = "https://ejemplo.org/manual.pdf"
license = "LPPL-1.3c"
priority = "P1"
update = "monthly"
fetch = "http"
ctan = "mi-paquete"          # opcional
owner = "Proyecto"
tags = ["tema", "manual"]
```

Campos obligatorios: `id`, `title`, `kind`, `url`, `license`.
`id` es kebab-case, único y estable (es la clave del lockfile).

## 3. Valida

```bash
python3 tools/kb.py validate
```

## 4. Adquiere e indexa

```bash
python3 tools/kb.py sync --source mi-fuente
python3 tools/kb.py index --source mi-fuente
python3 tools/kb.py search "tema" --json
python3 tools/kb.py cite mi-fuente
```

`sync` escribe la entrada en `sources/sources.lock.json`: versión, hash, fecha,
ETag. Commitea el lockfile junto con el registry.

## 5. Cítala desde una referencia

En `references/NN-tema.md`:

```yaml
sources: [mi-fuente]
```

`latexkb audit` falla si el ID no existe o falta licencia/fecha.

## 6. Si añades un ejemplo compilable

Añade el `.tex` en `evals/snippets/`. `pytest -m compile` y CI lo compilan.

## Errores comunes

- `id duplicado`: elige otro.
- `los libros deben ser packaging='pointer-only'`.
- `url no soportada por fetch=...`: usa `manual` para libros o corrige el esquema.
- `fuente no registrada` en audit: el ID de la referencia no coincide.
