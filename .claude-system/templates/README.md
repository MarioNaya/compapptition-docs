# `.claude-system/templates/` — Plantillas de handoff

Tres plantillas que sirven de **contrato cerrado** entre fases del ciclo de vida del código:

| Plantilla | Producida por | Consumida por |
|---|---|---|
| [`spec.template.md`](spec.template.md) | `spring-architect` / `angular-architect` (DESIGNERS) | `spring-dev` / `angular-dev` (IMPLEMENTERS) |
| [`implementation.template.md`](implementation.template.md) | `spring-dev` / `angular-dev` | `code-reviewer` (REVIEWER) |
| [`review.template.md`](review.template.md) | `code-reviewer` | usuario, o vuelta al implementer si REGRESAR |

## Por qué plantillas y no prosa libre

Tres motivos:

1. **Trazabilidad.** Cada handoff produce un fichero versionado en `docs/specs/<feature>/`. Si algo falla en producción, el rastro está en disco: spec original, qué se implementó, qué dijo el reviewer.
2. **Contratos cerrados.** El designer no puede entregar un spec sin criterios de aceptación (sección 6 obligatoria); el implementer no puede cerrar sin marcar criterios cubiertos (sección D); el reviewer no puede emitir veredicto sin enumerar hallazgos por severidad. Cada agente sabe qué espera el siguiente.
3. **Sustituibilidad de agentes.** Si mañana cambias `spring-dev` por otro agente, el contrato sigue siendo el mismo: lee un `spec.md`, produce un `implementation.md`. Las plantillas sobreviven al agente.

## Cómo usar las plantillas

No las modifiques en disco para cada feature. **Cópialas** dentro de `docs/specs/<feature>/` con el nombre real (`spec.md`, `implementation.md`, `review.md`) y rellena.

Los comandos `/design-feature`, `/implement-feature`, `/review-feature` automatizan esa copia.

## Cuándo añadir una nueva sección a una plantilla

Sólo cuando una omisión recurrente cause problemas. Ejemplo: si tres reviews seguidas señalan "falta documentación de migración", entonces añade una sección "Migración de datos" a `spec.template.md`.

Ampliar plantillas barato; reducir plantillas caro (rompe contratos en specs ya escritos). Aplica el principio "menos es más".
