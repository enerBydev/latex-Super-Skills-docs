# Guía: benchmark de indexación local

Medición real de `sync --local` + `index` sobre la documentación instalada de
TeX Live, y calibración del tope `--limit`. Script reproducible:
[`scripts/benchmark_index.py`](../../../scripts/benchmark_index.py).

## Alcance

- **Medido:** TinyTeX instalado en esta máquina
  (`/tmp/opencode/tinytex/.TinyTeX/texmf-dist/doc`): 140 archivos, 7,8 MB,
  115 soportados por el glob del registry (`*.pdf,*.tex,*.md,*.txt`).
- **No medido:** TeX Live completo. Esta máquina solo tiene TinyTeX; ver
  [TinyTeX frente a TeX Live completo](#tinytex-frente-a-tex-live-completo).
- Entorno: Python 3.12.3, `pdftotext` 24.02.0 (poppler), Linux x86_64.
- Fecha: 2026-12-13. Una repetición por caso (`--repeat 1`); los tiempos son
  orientativos y varían unas decenas de por ciento entre corridas.

## Método

Cada caso crea un proyecto temporal aislado (copia de `kb.toml` y
`sources/registry.toml`), ejecuta `sync --local --limit N`, después
`index --force --limit N` y registra tiempo de reloj, tamaño del índice y del
corpus de texto, documentos, chunks y errores. Nunca toca el índice del
repositorio. El caso `all` fuerza un tope enorme y `default` no pasa `--limit`
(usa el tope por defecto del código).

```bash
TEXMFDOCDIR=/ruta/texmf-dist/doc python3 scripts/benchmark_index.py \
  --limits 10,50,100,200,400,all,default \
  --json-out /tmp/benchmark.json
```

## Resultados (TinyTeX completo disponible)

| --limit | archivos | docs | chunks | sync s | index s | total s | índice | corpus | errores |
|---|---|---|---|---|---|---|---|---|---|
| 10 | 10 | 10 | 139 | 0,65 | 1,01 | 1,66 | 360 KiB | 75 KiB | 0 |
| 50 | 50 | 50 | 190 | 0,72 | 2,14 | 2,86 | 456 KiB | 99 KiB | 0 |
| 100 | 100 | 100 | 256 | 0,30 | 5,09 | 5,39 | 636 KiB | 151 KiB | 0 |
| 200 | 115 | 115 | 4364 | 0,46 | 49,6 | 50,0 | 12,5 MiB | 3,5 MiB | 0 |
| 400 | 115 | 115 | 4364 | 0,36 | 55,2 | 55,5 | 12,5 MiB | 3,5 MiB | 0 |
| all | 115 | 115 | 4364 | 1,45 | 44,0 | 45,4 | 12,5 MiB | 3,5 MiB | 0 |
| default | 115 | 115 | 4364 | 0,49 | 43,2 | 43,7 | 12,5 MiB | 3,5 MiB | 0 |

Los casos 200, 400, `all` y `default` indexan exactamente el mismo conjunto
(115 archivos): las diferencias de tiempo son ruido, no trabajo distinto.

## Lectura de los datos

- **Los límites pequeños no son una muestra representativa.** Con `--limit 100`
  se indexan 100 de 115 archivos pero solo 256 de 4364 chunks (5,9 %). Los 15
  archivos restantes aportan el 94 % del texto porque el orden es lexicográfico
  y los manuales PDF grandes quedan al final. Un tope de 100 recorta justo los
  documentos más valiosos.
- **El coste lo dominan los PDF grandes.** Pasar de 100 a 115 archivos multiplica
  los chunks por 17 y el tiempo por ~9. La métrica `docs/s` no sirve para
  comparar casos con distinta composición.
- **El índice completo de TinyTeX ocupa ~12,5 MiB** (texto normalizado en
  `corpus/text`: ~3,5 MiB) y tarda menos de un minuto en esta máquina.
- **400 cubre TinyTeX con margen** (115 archivos): subir o bajar el tope no
  cambia nada mientras la instalación tenga ≤ 400 archivos soportados.

## Calibración del tope por defecto

Se mantiene `DEFAULT_LOCAL_LIMIT = 400` (`tools/kbstack/fetch.py`), ahora como
constante con nombre en vez de un número mágico:

- 400 cubre TinyTeX completo (115) con margen amplio y mantiene una indexación
  fría en ~1 min en esta máquina.
- Bajarlo a 100 o 200 no aporta: 200 ya cubre TinyTeX igual que 400, y 100
  perdería el 94 % del texto.
- Subirlo no está respaldado por datos de TeX Live completo y alarga el primer
  `index` de instalaciones grandes.

Semántica de `--limit`:

- `sync --limit N`: guarda `N` en el lock (`0` = sin tope).
- `index --limit N`: **anula** el límite guardado en el lock (`0` = sin tope).
- `index` sin `--limit`: usa el del lock si es > 0; si no, 400.

## TinyTeX frente a TeX Live completo

TinyTeX es una instalación mínima: solo un subconjunto de paquetes, 140 archivos
de documentación y 7,8 MB aquí. TeX Live completo incluye muchos más paquetes y
manuales de varios MB, así que:

- el número de archivos soportados y el tamaño del índice serán mucho mayores;
- el coste medio por archivo probablemente sea mayor, porque los PDF grandes
  dominan el tiempo de `pdftotext` y aquí solo hay una muestra pequeña de ellos;
- los tiempos de esta tabla son un **límite inferior**, no una predicción.

Para medir TeX Live completo, ejecuta el mismo script con su raíz
(`TEXMFDOCDIR` o `--docs-root`) en una máquina con esa instalación y adjunta el
JSON resultante. Mientras no exista esa medición, este reporte declara
explícitamente que el benchmark completo de TeX Live queda pendiente.