# Referencia: baseline de recuperación

Medición real de `latexkb eval` sobre el corpus local indexado. Fija un punto
de partida reproducible para comparar cambios futuros: no es un objetivo de
calidad, es una fotografía del estado actual.

## Entorno de la medición

- fecha: 2026-12-13
- corpus: documentación local de TeX Live (`texlive-local`) sobre TinyTeX,
  con `TEXMFDOCDIR=/tmp/opencode/tinytex/.TinyTeX/texmf-dist/doc`
- golden: `evals/golden.toml` (29 casos), `k = 5`
- índice: 115 documentos y 4364 chunks, todos `kind = local`
  (documentación de KOMA-Script)
- `latexkb`: 0.1.0 · Python 3.12.3 · SQLite 3.45.1 (FTS5)

## Resultado

| Métrica | Valor |
|---|---|
| casos | 29 |
| evaluables | 2 |
| no evaluables | 27 |
| recall@5 | 1.0 |
| MRR | 1.0 |
| hits | 2 |
| misses | ninguno |

**Aviso de alcance:** `recall@5 = 1.0` y `MRR = 1.0` promedian solo dos casos
evaluables, `tesis-koma` y `koma-typearea`, ambos en rank 1. No son evidencia
de buena recuperación general: la cobertura es 2/29 y el corpus es monocultura
de KOMA-Script, así que cualquier consulta que mencione KOMA recupera
`scrguide`. Sirve para detectar regresiones en esos casos, no para estimar la
calidad media.

## Por qué solo 2 casos son evaluables

Un caso es evaluable solo si alguno de sus `expected` existe en el índice
(ver `tools/kbstack/evals.py`). El corpus local disponible es únicamente
KOMA-Script, así que los casos que esperan `tabularray`, `ams-tex`,
`biblatex`, `pgf-tikz`, `fontspec`, `tex-se`, `beamer`, `hyperref`,
`siunitx`, `latex3`, `latex-project-docs` o `texlive-guide` no se puntúan.
No es un fallo de recuperación: es corpus ausente. Se excluyen del recall para
no mezclar ambas cosas; por eso el resumen debe leerse junto a
`evaluable`/`not_evaluable`.

## Criterios de casos corregidos

- `texlive`: se eliminó el comodín `texlive-local/*`, que casaba con todo el
  corpus local y hacía que el caso siempre "acertara" sin medir nada. Queda
  `texlive-guide` + `texlive-local/*texlive*`. En TinyTeX no está instalada la
  guía de TeX Live, así que hoy no es evaluable.
- `tesis-koma`: acepta `texlive-local/latex/koma-script/*`, porque la copia
  local se indexa con el prefijo `texlive-local/`. Es corregir el
  identificador esperado, no ablandar el criterio.
- Los 29 casos cubren las 14+ referencias y al menos 5 errores de compilación
  (`kind = "compile-error"`), con alternativas verificadas contra el registry.

## Receta para regenerarlo

Desde la raíz del repositorio:

```bash
export TEXMFDOCDIR=/tmp/opencode/tinytex/.TinyTeX/texmf-dist/doc
# alternativa con TeX Live instalado:
# export TEXMFDOCDIR=$(kpsewhich -var-value TEXMFDOCDIR)

python3 tools/kb.py sync --local --check  # verifica el lock sin reescribirlo
python3 tools/kb.py index --force         # corpus/text + index/kb.sqlite
python3 tools/kb.py eval --json           # reports/eval.json (recall@k, MRR)
python3 tools/kb.py metrics --json        # reports/metrics.json
python3 tools/kb.py status --json
```

`sync --local` (sin `--check`) solo adquiere `texlive-local`; el resto de
fuentes queda `missing` hasta que se descarguen. Repetir `sync` + `index` es
incremental: los documentos sin cambios de `sha256` se saltan.

## Limitaciones conocidas

- n = 2: dos casos evaluables solo sirven para detectar regresiones en esos
  casos; no estiman la calidad media.
- Monocultura de corpus: toda la documentación local es KOMA-Script; los hits
  están garantizados por esa composición.
- El lock local guarda rutas absolutas y un `manifest_sha` que incluye
  `mtime`: el número de archivos es reproducible, el hash no entre copias.
- `eval` pide `k` chunks y después deduplica documentos, así que un documento
  con muchos chunks puede desplazar a otro del top-`k`.
- Los números no deben compararse con otras máquinas si cambia el corpus:
  mismo TeX Live + mismo golden para una comparación válida.
