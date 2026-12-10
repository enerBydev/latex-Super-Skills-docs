# Arquitectura: los cinco pilares

La verificación no es retórica: cada pilar es un comando ejecutable con un
artefacto verificable.

| Pilar | Pregunta | Comando | Artefacto |
|---|---|---|---|
| **Monitorear** | ¿Qué fuentes cambian o faltan? | `latexkb status` | tabla/JSON de frescura |
| **Medir** | ¿Cuánto conocimiento y qué calidad? | `latexkb metrics`, `latexkb eval` | `reports/metrics.json`, recall@k, MRR |
| **Trazar** | ¿Qué hizo cada ejecución? | `latexkb trace` | `.kb/events.jsonl` con run_id |
| **Observar** | ¿Está sano el sistema? | `latexkb doctor`, `latexkb audit` | health score, hallazgos |
| **Testear** | ¿Funciona de verdad? | `pytest`, `pytest -m compile` | reporte de tests |

## Cómo se combinan

`make pipeline` ejecuta en orden:

```text
validate → index → eval → audit → doctor → metrics → pytest → shellcheck
```

Si un paso falla, el pipeline se detiene: no se “promedia” la calidad.

## CI

- `.github/workflows/ci.yml`: push/PR → tests, pipeline, shellcheck y compilación
  de snippets con TeX Live.
- `.github/workflows/refresh.yml`: semanal → comprueba deriva, sube reportes y
  abre un issue si hay fuentes desactualizadas.

## Trazabilidad

Cada comando del CLI escribe un evento:

```json
{"ts":"2026-12-10T10:00:00Z","run_id":"20261210T100000Z-a1b2c3",
 "command":"search","status":"ok","duration_ms":12.4,"args":{"query":"tikz"}}
```

Con eso se responde: ¿qué se ejecutó, cuándo, con qué args, cuánto tardó y si
falló?
