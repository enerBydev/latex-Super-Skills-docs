# Arquitectura: visión general

## Objetivo

Una Super Skill de LaTeX universal, viva y auto-actualizable para agentes
agénticos (CLI, Desktop, Cloud), con conocimiento local-first y un pipeline de
verificación ejecutable.

## Principios

1. **Una fuente de verdad**: el conocimiento vive una vez; las skills lo
   referencian por ID estable.
2. **Degradación elegante**: nivel 0 (solo lectura de archivos), nivel 1
   (shell + CLI `latexkb`), nivel 2 (MCP).
3. **Procedencia obligatoria**: cada referencia declara fuentes, licencia y
   fecha de verificación.
4. **Local-first**: la documentación instalada de TeX Live manda porque
   coincide con el compilador; la red es opcional y se fija en un lockfile.
5. **Contexto como presupuesto**: router ≤ 1500 tokens, referencia ≤ 6000,
   pack ≤ 40000.

## Capas

```text
Agentes: SKILL.md router → skills/* → references/*
Interfaces: latexkb CLI · mcp_server.py (MCP stdio)
Recuperación: FTS5 search · get · cite · eval
Conocimiento: registry.toml → sync → corpus/ → index/kb.sqlite
Fuentes: TeX Live local · CTAN · LaTeX Project · motores · libros · comunidad
```

## Hub-and-spoke

- `SKILL.md` es el router y decide qué cargar.
- `skills/<dominio>/SKILL.md` cubre un dominio y remite a referencias.
- `references/NN-*.md` contiene el conocimiento destilado.
- `MANIFEST.toml` declara el grafo (`requires`, `related`) y `latexkb audit`
  detecta dependencias o enlaces rotos.

## Portable por diseño

El contenido es Markdown plano; el motor es Python stdlib. Cada agente recibe
un adaptador (`adapters/`) o un enlace a la misma skill. No hay dependencia de
un proveedor, memoria propietaria ni formato cerrado.
