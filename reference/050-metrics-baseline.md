# Referencia: baseline de recuperación

Primera medición real de `latexkb eval` sobre el corpus local indexado. Fija
un punto de partida reproducible para comparar cambios futuros: no es un
objetivo de calidad, es una fotografía del estado actual.

## Entorno de la medición

- fecha: 2026-12-13
- corpus: documentación local de TeX Live (`texlive-local`) sobre TinyTeX,
  con `TEXMFDOCDIR=/tmp/opencode/tinytex/.TinyTeX/texmf-dist/doc`
- golden: `evals/golden.toml` (12 casos), `k = 5`
- índice: 115 documentos y 4364 chunks, todos `kind = local`
  (documentación de KOMA-Script)

## Resultado

| Métrica | Valor |
|---|---|
| casos | 12 |
| evaluables | 1 |
| no evaluables | 11 |
| recall@5 | 1.0 |
| MRR | 1.0 |
| hits | 1 |
| misses | ninguno |

**Aviso de alcance:** `recall@5 = 1.0` y `MRR = 1.0` promedian un único
caso evaluable, `thesis` (rank 1). No son evidencia de buena recuperación
general: la cobertura real del golden es 1/12 y un solo caso no permite
extrapolar nada sobre los otros once.

## Qué caso se evalúa y por qué

Solo `thesis` es evaluable. Su pregunta (*thesis book class frontmatter
chapter bibliography*) acepta `koma-script` entre las fuentes esperadas, y el
único corpus indexado es precisamente la documentación de KOMA-Script; por eso
el patrón local `texlive-local/*koma-script*` existe en el índice y el caso se
puede puntuar (recuperó `scrguide-en.pdf` en rank 1).

El caso `texlive` **no** es evaluable con este corpus: su `expected` ya no
incluye el comodín `texlive-local/*`, que casaba con cualquier documento local
y hacía que el caso siempre "acertara" sin medir nada. Quedó como
`texlive-guide` + `texlive-local/*texlive*`, y en TinyTeX no hay
documentación de TeX Live instalada.

## Detalle por caso

| Caso | Evaluable | Rank | Recall | MRR |
|---|---|---|---|---|
| `tables-tabularray` | no | — | — | — |
| `math-align` | no | — | — | — |
| `bib-biber` | no | — | — | — |
| `tikz-flowchart` | no | — | — | — |
| `fonts-fontspec` | no | — | — | — |
| `compile-error` | no | — | — | — |
| `beamer` | no | — | — | — |
| `thesis` | sí | 1 | 1.0 | 1.0 |
| `accessibility` | no | — | — | — |
| `units` | no | — | — | — |
| `expl3` | no | — | — | — |
| `texlive` | no | — | — | — |

## Por qué 11 casos no son evaluables

Un caso es evaluable solo si alguno de sus `expected` existe en el índice
(ver `tools/kbstack/evals.py`). El corpus local disponible es únicamente
KOMA-Script, así que los casos que esperan `tabularray`, `ams-tex`,
`biblatex`, `pgf-tikz`, `fontspec`, `tex-se`, `beamer`, `hyperref`,
`siunitx`, `latex3`, `latex-project-docs` o `texlive-guide` no se puntúan.
No es un fallo de recuperación: es corpus ausente. Se excluyen del recall para
no mezclar ambas cosas; por eso el resumen debe leerse junto a
`evaluable`/`not_evaluable`.

## Cambios al golden respecto de la medición anterior

- `thesis`: se añadió `texlive-local/*koma-script*`. El caso ya aceptaba
  `koma-script` como fuente; como la copia local se indexa con el prefijo
  `texlive-local/`, sin ese patrón la misma documentación quedaba invisible
  para la métrica. Es una corrección del identificador esperado, no un
  ablandamiento del criterio.
- `texlive`: se eliminó el comodín `texlive-local/*` (casaba con todo el
  corpus local) y se conservó `texlive-local/*texlive*` junto a
  `texlive-guide`.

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

- n = 1: un único caso evaluable solo sirve para detectar regresiones en ese
  caso; no estima la calidad media de la recuperación.
- El lock local guarda rutas absolutas y un `manifest_sha` que incluye
  `mtime`: el número de archivos es reproducible, el hash no entre copias.
- `eval` pide `k` chunks y después deduplica documentos, así que un
  documento con muchos chunks puede desplazar a otro del top-`k`. Con este
  corpus no cambia el resultado, pero conviene tenerlo presente al ampliarlo.
- Los números no deben compararse con otras máquinas si cambia el corpus
  local: mismo TeX Live + mismo golden para una comparación válida.
