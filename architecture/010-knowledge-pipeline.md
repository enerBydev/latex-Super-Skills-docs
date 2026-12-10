# Arquitectura: pipeline de conocimiento

## Flujo

```text
registry.toml ──► sync ──► corpus/raw ──► normalize ──► corpus/text
                                                          │
sources.lock.json ◄── hashes/versiones                     ▼
                                                    index/kb.sqlite
                                                          │
                                    search / get / cite / eval
                                                          │
                                                    SKILL.md + references
```

## Piezas

| Pieza | Archivo | Responsabilidad |
|---|---|---|
| Catálogo | `sources/registry.toml` | qué fuentes, tipo, URL, licencia, prioridad, frecuencia |
| Fijado | `sources/sources.lock.json` | versión, hash, fecha, ETag; reproducibilidad |
| Adquisición | `tools/kbstack/fetch.py` | HTTP condicional, `file://`, TeX Live local |
| Normalización | `tools/kbstack/normalize.py` | PDF/HTML/texto → texto; chunking con sección y página |
| Almacén | `tools/kbstack/store.py` | SQLite + FTS5 |
| Índice | `tools/kbstack/index.py` | corpus → documentos y chunks (incremental por hash) |
| Recuperación | `tools/kbstack/search.py` | consultas saneadas, bm25, snippets |
| Medición | `tools/kbstack/metrics.py`, `evals.py` | métricas y recall@k/MRR |
| Observación | `tools/kbstack/audit.py`, `doctor.py` | presupuestos, procedencia, salud |
| Traza | `tools/kbstack/trace.py` | run_id y eventos JSONL |

## Local-first

`sync --local` resuelve `TEXMFDOCDIR` (env o `kpsewhich`), registra un manifiesto
de archivos y los indexa. No se copian los PDFs: el lock guarda raíz, número de
archivos y hash del manifiesto; el texto extraído sí se cachea.

## Licencias

- LPPL, GPL, CC: se conserva el aviso y la licencia por fuente.
- Libros con copyright: `packaging = "pointer-only"`; solo metadatos y enlace.
- `latexkb audit` falla si un libro no es pointer-only o falta licencia.

## Frescura

Cada fuente declara `update` (daily…manual). `latexkb status` compara
`fetched_at` con ese intervalo y marca `stale`, `missing`, `fresh`, `pointer`,
`local` o `skipped`. El workflow semanal comprueba deriva y abre un issue.
