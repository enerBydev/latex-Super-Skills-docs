# Arquitectura: grafo de skills

## Nodos

```text
latex-super-skills (router)
├── latex-core      estructura, clases, paquetes, hojas de estilo
├── latex-math      matemáticas, amsmath, unicode-math, siunitx
├── latex-tables    tabular, booktabs, tabularray, longtable
├── latex-bib       biblatex, biber, BibTeX, .bib
├── latex-graphics  TikZ, pgfplots, PSTricks, Asymptote
├── latex-debug     logs, errores, MWE, over/underfull
├── latex-beamer    presentaciones, frames, overlays, temas
├── latex-thesis    tesis, preliminares, capítulos, defensa
└── latex-paper     artículos, envío, revisión, camera-ready
```

## Aristas

- `requires`: conocimiento previo (siempre el router).
- `related`: dominio vecino al que derivar sin duplicar.

`MANIFEST.toml` declara el grafo y `latexkb audit` verifica que:
- cada `path` existe;
- cada `requires`/`related` apunta a un nodo declarado;
- los presupuestos de contexto se respetan.

## Reglas de propiedad

- Un tema tiene un dueño: p. ej. “tablas con unidades” vive en `latex-tables`
  y `latex-math` solo enlaza.
- Las referencias no se copian entre skills: se enlazan por ID.
- Máximo dos skills cargadas por tarea; el router decide.

## Presupuestos

| Elemento | Límite (tokens ≈ chars/4) |
|---|---|
| SKILL.md | 1500 |
| referencia | 6000 |
| pack completo | 40000 |

`latexkb audit` falla si se exceden; así el contexto no crece sin control.
