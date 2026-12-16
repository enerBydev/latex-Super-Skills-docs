# Referencia: estructura de archivos

## Repositorio principal

```text
latex-Super-Skills/
├── SKILL.md                  router
├── MANIFEST.toml             grafo de skills
├── AGENTS.md                 instrucciones para agentes que desarrollan
├── README.md
├── VERSION · CHANGELOG.md · LICENSE
├── CONTRIBUTING.md · SECURITY.md
├── kb.toml                   configuración de la KB
├── Makefile · pytest.ini
├── adapters/
│   ├── AGENTS.md · CLAUDE.md · GEMINI.md
│   ├── opencode/AGENTS.md
│   ├── cursor/latex-super-skills.mdc
│   └── copilot/copilot-instructions.md
├── evals/
│   ├── golden.toml
│   └── snippets/*.tex
├── inbox/                    feedback de agentes (ignorado salvo .gitkeep)
├── references/               18 referencias + INDEX.md
├── scripts/
│   ├── install.sh
│   └── pipeline.sh
├── skills/
│   ├── latex-core/SKILL.md
│   ├── latex-math/SKILL.md
│   ├── latex-tables/SKILL.md
│   ├── latex-bib/SKILL.md
│   ├── latex-graphics/SKILL.md
│   ├── latex-debug/SKILL.md
│   ├── latex-beamer/SKILL.md
│   ├── latex-thesis/SKILL.md
│   └── latex-paper/SKILL.md
├── sources/
│   ├── registry.toml
│   └── sources.lock.json
├── tests/                    27 módulos de prueba
├── tools/
│   ├── kb.py                 entrypoint
│   ├── mcp_server.py         MCP stdio
│   └── kbstack/              paquete (módulos de la canalización)
├── docs/
│   ├── README.md
│   ├── public/               submódulo → latex-Super-Skills-docs
│   └── internal/             submódulo → latex-Super-Skills-docs-internal
│                             (PLAN.md, BACKLOG.md, ADRs, runbooks…)
└── .github/
    ├── dependabot.yml
    ├── pull_request_template.md
    ├── ISSUE_TEMPLATE/{bug_report,ci_cd_failure,feature_request,config}.yml
    └── workflows/
        ├── ci.yml
        ├── pr-policy.yml
        ├── codeql.yml
        ├── release.yml
        ├── sync-main-to-develop.yml
        └── refresh.yml
```

## Generado y nunca versionado

```text
corpus/raw/      descargas originales
corpus/text/     texto normalizado
index/kb.sqlite  índice FTS5 reconstruible
reports/         metrics.json, eval.json
.kb/events.jsonl trazas de ejecución
```

`make clean` los elimina junto con caches.

## Submódulos

- `docs/public` → https://github.com/enerBydev/latex-Super-Skills-docs (público)
- `docs/internal` → repo privado por SSH

Se actualizan fijando un commit nuevo:

```bash
cd docs/public && git pull && cd ../..
git add docs/public && git commit -m "docs: bump"
```
