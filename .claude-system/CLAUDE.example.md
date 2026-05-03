# <Nombre del proyecto> — CLAUDE.md (plantilla)

> Este es un fichero raíz que Claude lee al inicio de cada sesión. Manténlo **breve** (< 80 líneas) y **actualizado**. Lo crítico va aquí; el detalle va al manual técnico.

## Overview

**Nombre:** <Nombre del proyecto>
**Tipo:** <una frase: app web, CLI, lib, …>
**Stack:** <lenguajes y frameworks principales — una línea>

**Deadline:** <si aplica>
**Fase actual:** <fase + qué se está haciendo ahora>

## Repositorios y dónde se escribe

| | Ruta | Código | Docs |
|---|---|:-:|:-:|
| **Repo de código** | `<ruta>` | ✓ | — |
| **Repo de docs / contexto** | `<ruta>` | — | ✓ |

(Si trabajas en un único repo, simplifica a una sola fila.)

## Estado actual

Resumen ≤ 4 líneas de qué está terminado y qué está en curso. Para detalle, leer `docs/contexto/CONTEXTO.md`.

## Convenciones del proyecto

- <una a tres líneas con convenciones críticas: naming, layout de carpetas, etc.>

## Agentes disponibles

Ver `.claude/agents/`. Los más usados: <agentes>.

## Comandos disponibles

Ver `.claude/commands/`. Los más usados: `/check-status`, `/save-context`.

## Memoria persistente

- `docs/contexto/CONTEXTO.md` — estado vivo (≤ 80 líneas).
- `docs/contexto/DECISIONES.md` — historial D## (append-only).
- `docs/logs/session-log.md` — log granular por sesión.

## Reglas globales

- `.claude/rules/golden-rule.md` — dónde se escribe código.
- `.claude/rules/domain-knowledge.md` — vocabulario del dominio.
- `.claude/rules/uiux-criteria.md` — criterios de UX/UI (si tienes UI).

## Ritual al inicio de sesión

1. Leer `CONTEXTO.md`.
2. Si no hay entrada abierta hoy en `session-log.md`, abrir una con la hora.
3. Confirmar con el usuario qué hacer.

## Ritual al cierre de sesión

`/save-context [D##: descripción]` — actualiza `CONTEXTO.md`, registra D## si procede, cierra entrada del log.
