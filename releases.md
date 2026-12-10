# Proceso de release

`VERSION` y `[pack].version` de `MANIFEST.toml` son la única fuente de la
versión. No se publica nada desde un push normal a `main`.

## Flujo

1. El trabajo se integra en `develop` con PRs y CI verde.
2. Se estabiliza en `release/X.Y.Z`.
3. QA opcional en `staging/X.Y.Z` (temporal, sin permisos de publicación).
4. `release/X.Y.Z → main` con merge commit.
5. Un mantenedor lanza **Release** (`workflow_dispatch`) sobre `main`:
   - valida que `VERSION` y `MANIFEST.toml` coinciden;
   - comprueba que el tag `vX.Y.Z` no existe;
   - ejecuta tests + pipeline;
   - crea tag anotado y GitHub Release con las notas del `CHANGELOG.md`.
6. **Sync Main to Develop** propone el back-merge `main → develop`.

## Ejecutar un release

```bash
# ensayo: valida sin crear tag ni release
gh workflow run release.yml --ref main -f dry_run=true

# real
gh workflow run release.yml --ref main -f dry_run=false -f version=0.2.0
gh run watch
```

Antes: actualiza `VERSION`, `MANIFEST.toml` y `CHANGELOG.md` en `develop` y
promociona hasta `main`.

## Versionado

SemVer: `MAJOR.MINOR.PATCH`.
- `fix:` → patch
- `feat:` → minor
- `BREAKING CHANGE` o `!` → major (mientras < 1.0, el equipo puede decidir minor)

## Rollback

| Punto de fallo | Acción |
|---|---|
| Tag creado, release falló | corrige la causa y relanza sobre el mismo tag; no muevas el tag |
| Versión publicada incorrecta | no reutilices la versión; prepara un patch correctivo |
| Back-merge con conflicto | resuélvelo en `sync/main-to-develop-*`; nunca force-push |

## Staging

`staging` es solo QA: puede reiniciarse entre releases. No se etiqueta ni publica
desde ella, y no debe contener trabajo que no esté en la release.
