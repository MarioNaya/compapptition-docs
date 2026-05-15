# 40 — Sistema agéntico

Compapptition se construyó con **Claude Code** y un equipo de **subagentes especializados** definidos como artefactos versionados en el directorio `.claude/`. Esta sección explica qué hay en ese sistema, cómo funciona, cómo se hacen los handoffs entre agentes y cómo replicarlo en otro proyecto.

| Fichero | Sobre qué |
|---|---|
| [`arquitectura.md`](arquitectura.md) | Visión global: orquestador + 13 agentes + 10 comandos + reglas + memoria + 4 pilares. |
| [`catalogo-agentes.md`](catalogo-agentes.md) | Los 13 agentes vigentes en 0.0.1, agrupados por fase del ciclo. |
| [`catalogo-comandos.md`](catalogo-comandos.md) | Los 10 comandos / *skills* vigentes (ciclo del código, auditoría, memoria). |
| [`catalogo-rules.md`](catalogo-rules.md) | Las 3 reglas globales: *golden-rule*, *domain-knowledge*, *uiux-criteria*. |
| [`handoffs.md`](handoffs.md) | Los tres handoffs cerrados (spec → implementation → review) y la trazabilidad por feature en `docs/specs/<feature>/`. |
| [`memoria-persistente.md`](memoria-persistente.md) | Cómo se persiste contexto entre sesiones: `CONTEXTO.md`, `DECISIONES.md`, `session-log.md`, y ahora también `docs/specs/<feature>/`. |
| [`gobernanza-decisiones.md`](gobernanza-decisiones.md) | El proceso D## y ejemplos reales (D14 → revertida por D15; D41 corrige D20 parcial). |
| [`construir-tu-sistema.md`](construir-tu-sistema.md) | Cómo arrancar tu propio sistema agéntico desde la plantilla [`/.claude-system/`](../../.claude-system/). |

> **Plantilla reutilizable:** los agentes, comandos, reglas y plantillas vigentes se exportan saneados en [`.claude-system/`](../../.claude-system/) bajo licencia MIT. Sirve como punto de partida para otros proyectos. **Punto de entrada:** [`AGENTS.md`](../../AGENTS.md) raíz.

## En una frase

Un orquestador (la conversación principal con Claude) delega trabajo en agentes con permisos acotados, apoyándose en **comandos granulares** para el ciclo de código (`/design-feature → /implement-feature → /review-feature`), **plantillas de handoff cerrado** que vinculan cada fase a la siguiente, y una **memoria persistente** que sobrevive al cierre de sesión y permite trazabilidad por feature.

## Los cuatro pilares de harness engineering

| Pilar | Pieza |
|---|---|
| **Contexto** | `AGENTS.md` + `CLAUDE.md` + reglas globales + plantillas. |
| **Memoria** | `CONTEXTO.md` + `DECISIONES.md` + `session-log.md` + `docs/specs/<feature>/`. |
| **Herramientas** | Tools en cada agent + comandos granulares + plantillas como contratos. |
| **Validación** | Criterios numerados en `spec.md` + tests + reviewer + auditores + `STATUS.md`. |

Detalle en [`arquitectura.md`](arquitectura.md).

## Por qué es entregable propio

Tres motivos concretos por los que el sistema agéntico merece estar en este repo, y no relegado a una nota al pie:

1. **Es la metodología real** con la que se construyó la app. La memoria académica del TFG la describe con datos sacados de `session-log.md` y `docs/specs/`. Sin acceso al sistema, no se puede auditar la metodología.
2. **Es reutilizable**. La plantilla en `.claude-system/` puede arrancar otro proyecto en minutos. `AGENTS.md.example` y las plantillas de handoff son genéricas.
3. **Es una contribución de portfolio**. Construir un sistema multi-agente coherente, mantenido durante meses con gobernanza propia, contratos cerrados y trazabilidad lineal por feature, es una habilidad concreta y demostrable. Este repo es la prueba.
