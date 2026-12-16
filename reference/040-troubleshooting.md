# Referencia: troubleshooting

## `No se encontró kb.toml`

Ejecuta dentro del repo (`cd latex-Super-Skills`) o define:

```bash
export LATEXKB_ROOT=/ruta/al/repo
```

## `no hay índice`

```bash
python3 tools/kb.py sync --local   # o --source ID
python3 tools/kb.py index
```

Sin TeX Live ni red puedes correr tests y `validate`, pero no buscar.

## `FTS5 no disponible`

SQLite debe compilarse con FTS5 (lo habitual en Linux/macOS). Comprueba:

```bash
python3 -c "import sqlite3; sqlite3.connect(':memory:').execute('CREATE VIRTUAL TABLE t USING fts5(x)')"
```

Si falla, usa otra distribución de Python/SQLite.

## PDFs no indexables

- Instala `poppler-utils` (`pdftotext`).
- PDF escaneado sin capa de texto: necesita OCR (fuera del MVP).
- `File ... not found`: el lock apunta a una ruta inexistente; vuelve a `sync`.

## `sync` con errores de red

- Comprueba conectividad y mirror de CTAN.
- Usa `sync --check` para no escribir.
- Reintenta por fuente: `sync --source <id>`.
- Las fuentes `pointer-only` se omiten por diseño.

## Biber / bibliografía en la skill

La KB documenta, no compila tu documento. Para biber:

```bash
latexmk -pdf doc.tex
# o: pdflatex doc; biber doc; pdflatex doc; pdflatex doc
```

## Los tests de compilación se omiten

`SKIPPED [6] ... sin motor TeX instalado`. Instala TeX Live o deja que CI los
ejecute. No es un fallo silencioso: aparece en el resumen.

## `pytest` falla por un warning

La configuración convierte warnings en errores (`filterwarnings = error`).
Cierra conexiones/archivos y corrige el warning; es intencionado.

## `audit` falla por el manifiesto

Tras añadir un archivo:

```text
archivo no declarado en el manifiesto: ruta/nuevo.md
```

Actualiza `docs/public/FILE-MANIFEST.md` con la ruta y commitea el submódulo.

## Autenticación del submódulo interno

```bash
ssh -T git@github.com
git submodule update --init --recursive
# alternativa HTTPS con token:
git config submodule.docs/internal.url https://<TOKEN>@github.com/enerBydev/latex-Super-Skills-docs-internal.git
```

## `install.sh: target desconocido`

```bash
bash scripts/install.sh --list
```

Usa uno de: `claude opencode codex gemini cursor copilot all`.

## MCP no responde

- El transporte stdio usa **una línea JSON por mensaje**.
- No escribas logs en stdout (rompen el protocolo); usa stderr.
- Define `LATEXKB_ROOT` si el servidor no corre dentro del repo.
- Prueba:

```bash
printf '%s\n' '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18"}}' \
  | python3 tools/mcp_server.py
```

## Rutas con espacios o acentos

Usa comillas y prefiere rutas ASCII para figuras, `.tex` y nombres de paquetes.
