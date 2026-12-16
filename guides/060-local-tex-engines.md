# Guía: compilar los snippets con un motor TeX local

CI compila los snippets con TeX Live, pero puedes reproducir la misma prueba en
tu máquina sin instalar nada globalmente: basta con anteponer el motor al `PATH`
de una sola sesión.

## Motores que entiende la suite

`tests/test_compile.py` usa el primer motor que encuentra en el `PATH`, en este
orden: `pdflatex`, `lualatex`, `xelatex`, `tectonic`. Para forzar uno concreto:

```bash
LATEX_ENGINE=tectonic pytest -m compile -v
```

Si el motor pedido no está en el `PATH`, los tests se saltan (no fallan).

## Tectonic (binario único, paquetes bajo demanda)

Tectonic no necesita TeX Live: descarga los paquetes que faltan la primera vez
y los cachea. Apunta la caché a un directorio temporal para no ensuciar tu
`$HOME`:

```bash
XDG_CACHE_HOME=/tmp/tectonic-cache \
  PATH=/ruta/a/tectonic:$PATH \
  LATEX_ENGINE=tectonic \
  pytest -m compile -v
```

## TinyTeX / TeX Live (pdflatex, lualatex, xelatex)

TinyTeX es una distribución mínima; para estos snippets necesita al menos
`amsmath`, `booktabs` y las clases base:

```bash
PATH=/ruta/a/TinyTeX/bin/x86_64-linux:$PATH \
  LATEX_ENGINE=pdflatex \
  pytest -m compile -v
```

Cambia `LATEX_ENGINE` a `lualatex` o `xelatex` para repetir la matriz con los
otros motores.

## Qué comprueba el test

- Cada `evals/snippets/*.tex` compila con el motor elegido.
- El PDF resultante existe (`<nombre>.pdf`).

Para conservar los PDF y los logs como evidencia, usa `--basetemp`:

```bash
pytest -m compile -v --basetemp=/tmp/compile-evidence
```

## Matriz probada

La matriz verificada (pdfTeX, LuaHBTeX y XeTeX de TeX Live 2026 en TinyTeX)
compila los seis snippets con cada motor: 18 PDFs. Tectonic 0.17.0 se suma a la
matriz cuando está instalado. Los comandos exactos y las salidas están en el
reporte de evidencia de QA-005.
