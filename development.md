# Desarrollo y verificación

## Requisitos

- Python ≥ 3.11 (CI prueba 3.11 y 3.12).
- git.
- Opcional: TeX Live + poppler para indexar documentación local y compilar.
- Opcional: `shellcheck`, `actionlint`.

## Puesta en marcha

```bash
git clone --recurse-submodules git@github.com:enerBydev/latex-Super-Skills.git
cd latex-Super-Skills
python3 -m pytest
```

El submódulo interno es opcional: `git submodule update --init docs/public`
basta para el manifiesto público.

## Comandos

```bash
make test        # pytest
make validate    # registry + frontmatter
make pipeline    # los cinco pilares
make audit       # manifiesto, presupuestos, procedencia, licencias, enlaces
make status      # frescura de fuentes
make metrics     # reports/metrics.json
make install     # adaptadores en los agentes detectados
```

CLI directa: `python3 tools/kb.py --help`.

## Flujo de ramas

Sigue [branching.md](./branching.md): el trabajo rutinario va a `develop`,
`staging` es QA y `main` es producción. Los PRs llevan título Conventional
Commits y pasan por **PR Policy**.

## Convenciones

- Español para la documentación; inglés para nombres de código y campos de
  máquina.
- TOML para datos de máquina; YAML solo en frontmatter de skills.
- Un tema tiene un dueño: consulta la tabla del router `SKILL.md`.
- Todo bug fix lleva test que lo reproduce.
- No afirmes una capacidad sin test ejecutable o etiqueta experimental.
- No commitees artefactos generados (`corpus/`, `index/`, `reports/`, `.kb/`)
  ni credenciales.

## Verificación antes de un PR

```bash
python3 -m pytest
python3 tools/kb.py validate
python3 tools/kb.py audit
shellcheck scripts/*.sh
actionlint    # si cambiaste workflows
```

CI ejecuta además TeX Live para compilar los snippets: la regla es
«compila o no existe».
