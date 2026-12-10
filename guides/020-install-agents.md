# Guía: instalar en agentes

`scripts/install.sh` instala la skill de forma idempotente. Nunca duplica: si
ya existe el enlace correcto, no hace nada; si hay un conflicto, hace backup
con fecha.

## Uso

```bash
bash scripts/install.sh --list
bash scripts/install.sh --target claude
bash scripts/install.sh --target all --dest "$HOME"
bash scripts/install.sh --target codex --dest /tmp/agents
```

## Destinos por defecto

| Target | Qué instala | Ruta relativa a `--dest` |
|---|---|---|
| `claude` | enlace a la skill completa | `.claude/skills/latex-super-skills` |
| `opencode` | enlace a la skill completa | `.config/opencode/skills/latex-super-skills` |
| `codex` | adaptador `AGENTS.md` | `.codex/AGENTS.md` |
| `gemini` | adaptador `GEMINI.md` | `.gemini/GEMINI.md` |
| `cursor` | regla `.mdc` | `.cursor/rules/latex-super-skills.mdc` |
| `copilot` | instrucciones | `.github/copilot-instructions.md` |

Las rutas de cada agente cambian con las versiones: `--dest` permite fijarlas.
El contenido es portable; solo cambia el punto de entrada.

## MCP (Desktop/Cloud o cualquier cliente compatible)

Añade el servidor a la configuración de tu cliente:

```json
{
  "mcpServers": {
    "latex-kb": {
      "command": "python3",
      "args": ["/ruta/absoluta/latex-Super-Skills/tools/mcp_server.py"],
      "env": { "LATEXKB_ROOT": "/ruta/absoluta/latex-Super-Skills" }
    }
  }
}
```

Herramientas expuestas: `kb_search`, `kb_get`, `kb_status`, `kb_cite`.

## Verificar

```bash
ls -l "$HOME/.claude/skills/latex-super-skills"
python3 tools/mcp_server.py <<<'{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18"}}'
```

La segunda línea debe devolver un JSON-RPC con `serverInfo.name = "latex-kb"`.
