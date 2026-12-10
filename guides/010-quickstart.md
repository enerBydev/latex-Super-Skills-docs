# Guía: quickstart

## Requisitos

- Python ≥ 3.11 (probado con 3.12).
- git.
- Opcional: TeX Live + poppler para indexar documentación local y compilar.

## Clonar

```bash
git clone --recurse-submodules git@github.com:enerBydev/latex-Super-Skills.git
cd latex-Super-Skills
```

## Primera ejecución

```bash
python3 tools/kb.py doctor      # entorno y salud
python3 tools/kb.py status     # frescura de fuentes
python3 tools/kb.py validate   # registry + frontmatter
```

`doctor` debe mostrar `OK` o `WARN` justificados (sin motor TeX, sin índice…).
Nunca un `FAIL` en una instalación limpia.

## Indexar conocimiento local (si tienes TeX Live)

```bash
python3 tools/kb.py sync --local
python3 tools/kb.py index
python3 tools/kb.py search "tabularray longtable" --json
python3 tools/kb.py get latex2e-usrguide --section "class options"
python3 tools/kb.py cite latex2e-usrguide
```

Sin TeX Live, `sync --local` responde `unavailable` sin fallar; puedes indexar
fuentes remotas con `sync --source <id>` si tienes red.

## Medir

```bash
python3 tools/kb.py eval                 # recall@k / MRR (si hay índice)
python3 tools/kb.py metrics              # reports/metrics.json
python3 tools/kb.py trace --last 10      # qué se ejecutó
```

## Probar

```bash
python3 -m pytest          # suite completa
python3 -m pytest -m compile   # snippets LaTeX (si hay motor)
make pipeline             # los cinco pilares
```

## Instalar en tu agente

```bash
bash scripts/install.sh --target claude --dest "$HOME"
bash scripts/install.sh --list
```

Ver `guides/020-install-agents.md`.
