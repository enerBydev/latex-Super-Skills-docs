# Política de ramas (GitFlow)

`main` es producción, `develop` es la integración y `staging` es la puerta de QA.
El trabajo rutinario nunca se escribe directamente en `main`.

## Topología

```text
feature/*, fix/*, docs/*, ci/*, ...  → develop
develop → release/X.Y.Z → staging/X.Y.Z (QA temporal)
release/X.Y.Z → main
main → hotfix/* → main
main (tras un release) → sync/main-to-develop-* → develop
```

`staging` es temporal: puede reiniciarse entre releases y nunca contiene trabajo
único. No crea tags ni publica artefactos.

## Reglas origen → destino

| PR base | Origen aceptado |
|---|---|
| `develop` | `feature/*`, `fix/*`, `docs/*`, `style/*`, `refactor/*`, `perf/*`, `test/*`, `build/*`, `ci/*`, `chore/*`, `experiment/*`, Dependabot y `sync/main-to-develop-*` |
| `staging` | `release/X.Y.Z`, `staging/X.Y.Z`, `hotfix/*` o `develop` |
| `release/X.Y.Z` | ramas de estabilización: `fix/*`, `docs/*`, `test/*`, `ci/*`… |
| `main` | `release/X.Y.Z`, `hotfix/*`, Release Please o Dependabot de seguridad |

Se rechazan, por ejemplo, `feature/* → main`, `develop → main` y
`release/* → develop`. La regla vive en `tools/kbstack/policy.py` y se prueba
en `tests/test_policy.py`; el workflow **PR Policy** la aplica.

## Desarrollo rutinario

```bash
git switch develop
git pull --ff-only origin develop
git switch -c feature/mi-cambio
# ... trabajo ...
git push -u origin feature/mi-cambio
gh pr create --base develop --title "feat: mi cambio"
```

- Título del PR: **Conventional Commits** (`feat:`, `fix(scope):`,
  `docs:`, `ci:`, `test:`…).
- PRs rutinarios: squash merge. Borra la rama origen.
- No reescribas ramas protegidas compartidas.

## Candidato a release

1. `release/X.Y.Z` desde `develop` (la versión final la decide el flujo de release).
2. Arreglos de estabilización entran por PRs pequeños a la release.
3. QA opcional: `staging/X.Y.Z` desde la release; CI corre, sin permisos de publicación. Se borra al terminar.
4. `release/X.Y.Z → main` con **merge commit**.
5. Tras el release, **Sync Main to Develop** abre el back-merge.

## Hotfix

```bash
git switch -c hotfix/descripcion origin/main
# arreglo + test
gh pr create --base main --title "fix: descripcion"
```

Merge commit a `main`, release de parche y back-merge a `develop`.

## Protecciones

`main` y `develop` exigen PR, checks en verde y conversaciones resueltas; sin
force-push ni borrado. `staging` puede reiniciarse por un administrador entre
ciclos de QA. Los detalles y los comandos exactos están en el repo interno
(`runbooks/040-branch-protection.md`).

## Estrategias de merge

| PR | Estrategia |
|---|---|
| Rutinario → `develop` | Squash |
| `release/* → main`, `hotfix/* → main`, back-merge | Merge commit |

Rebase merge deshabilitado en ramas protegidas.
