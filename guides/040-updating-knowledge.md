# Guía: actualizar el conocimiento

## Estado y deriva

```bash
python3 tools/kb.py status
python3 tools/kb.py status --strict   # falla si hay stale/missing
python3 tools/kb.py sync --check      # comprueba cambios sin escribir
```

`status` clasifica cada fuente: `fresh`, `stale`, `missing`, `pointer`,
`local`, `skipped`, `manual`.

## Actualización normal

```bash
python3 tools/kb.py sync --source <id>   # descarga lo cambiado (ETag/hash)
python3 tools/kb.py index                # incremental por hash
python3 tools/kb.py eval                # mide recuperación
python3 tools/kb.py audit               # valida todo
git add sources/sources.lock.json
git commit -m "knowledge: refresh <id>"
```

`sync` sin `--source` recorre todo el registry; `--local` solo TeX Live.

## Automatización

`.github/workflows/refresh.yml` corre semanalmente:

1. `sync --check` (sin escribir).
2. `status`, `metrics` a `reports/`.
3. Sube artefactos.
4. Abre un issue si hay deriva.

El humano (o un agente) revisa, ejecuta `sync`/`index` y abre el PR.

## Feedback de agentes

Cuando un agente no encuentra algo:

```bash
python3 tools/kb.py report "no encontré X" --kind gap
```

Se escribe en `inbox/`. El triage lo convierte en:
- nueva fuente (`registry.toml`),
- nueva referencia (`references/`),
- issue,
- o descarte documentado.

## Documentación híbrida

```bash
cd docs/public && git pull && cd ../..
git add docs/public
git commit -m "docs: bump public documentation"
```

Igual para `docs/internal` (privado, SSH).

## Versionado

- `VERSION` y `MANIFEST.toml` comparten versión.
- `CHANGELOG.md` registra cambios de conocimiento y de código.
- Las referencias llevan `last_verified`: si cambias contenido, actualízala.
