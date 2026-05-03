# Handoffs como contratos cerrados

Los handoffs entre agentes en el ciclo de vida del código no son orales, no son implícitos, no son "lo que ha pasado en la conversación". Son **ficheros versionados con plantilla cerrada** que vinculan cada fase a la siguiente. Si algo falla, la trazabilidad está en disco.

## Los tres handoffs

```mermaid
flowchart LR
  ARC([ARCHITECT<br/>designer])
  DEV([IMPLEMENTER<br/>dev])
  REV([REVIEWER<br/>code-reviewer])
  U([USUARIO])

  ARC -- "HANDOFF #1<br/>spec.md (9 secciones)" --> DEV
  DEV -- "HANDOFF #2<br/>implementation.md (5 secciones)" --> REV
  REV -- "HANDOFF #3<br/>review.md (4 secciones, APTO)" --> U
  REV -. "HANDOFF #3<br/>review.md (REGRESAR)" .-> DEV
```

## Plantillas y secciones obligatorias

Las tres plantillas viven en [`.claude-system/templates/`](../../.claude-system/templates/).

### HANDOFF #1 — `spec.md` (architect → dev)

9 secciones:

1. Contexto y motivación.
2. Patrón arquitectónico aplicado.
3. Modelo de datos (si aplica).
4. Contrato HTTP (si aplica).
5. Validaciones (Bean Validation, negocio, RBAC fino).
6. **Criterios de aceptación** numerados, observables sin debugger.
7. Tests requeridos.
8. Riesgos y rollback.
9. Out of scope.

> **Sección 6 es la más crítica.** Cada criterio será marcado ✓/✗ por el implementer en HANDOFF #2.

### HANDOFF #2 — `implementation.md` (dev → reviewer)

5 secciones:

- **A.** Ficheros tocados (tabla path + verbo).
- **B.** Commit hash.
- **C.** Resultado de tests.
- **D.** Criterios de aceptación cubiertos (✓/✗ por cada criterio del spec, con cómo se verifica).
- **E.** Notas (desviaciones, deps añadidas, refactors colaterales, bloqueadores).

### HANDOFF #3 — `review.md` (reviewer → usuario)

4 secciones:

- **I.** Veredicto: `APTO` o `REGRESAR`.
- **II.** Hallazgos por severidad (🔴 / 🟡 / 🟢).
- **III.** Propuestas concretas (con diff si aplica).
- **IV.** Criterios pendientes (los marcados ✗ en HANDOFF #2).

## Trazabilidad por feature

Cada feature genera una **carpeta** `docs/specs/<feature-kebab-case>/`:

```
docs/specs/<feature>/
├── spec.md              ← HANDOFF #1
├── implementation.md    ← HANDOFF #2
└── review.md            ← HANDOFF #3
```

Si la feature se reabre o pasa por varias iteraciones, los ficheros se actualizan in-place (no se versionan con sufijos). El historial git preserva el rastro.

## Por qué plantillas y no prosa libre

Tres motivos:

1. **Trazabilidad.** Si algo falla en producción, los tres ficheros muestran qué se pensó, qué se hizo y qué se vio. La conversación de Claude se pierde con el cierre de sesión; los ficheros sobreviven.
2. **Sustituibilidad de agentes.** Si mañana cambias `spring-dev` por otro agente, el contrato sigue siendo el mismo: lee `spec.md`, produce `implementation.md`. Las plantillas sobreviven al agente concreto.
3. **Honestidad.** Un implementer no puede cerrar handoff sin marcar criterios ✓/✗ explícitos. Un reviewer no puede emitir veredicto sin enumerar hallazgos. La estructura previene la "ambigüedad cordial".

## Cuándo extender las plantillas

Sólo cuando una omisión recurrente cause problemas. Ejemplo: si tres reviews seguidas señalan "falta documentación de migración", entonces añade una sección "Migración de datos" a `spec.template.md`.

**Ampliar barato; reducir caro** (rompe contratos en specs ya escritos). Aplica el principio "menos es más".

## Cómo se relaciona con la memoria persistente

| Memoria | Frecuencia | Rol |
|---|---|---|
| `CONTEXTO.md` | Cada sesión | Foto del *ahora*. |
| `DECISIONES.md` | Cuando hay D## | Historia. |
| `session-log.md` | Por sesión | Trazabilidad temporal. |
| `docs/specs/<feature>/` | Por feature | Trazabilidad por entidad de trabajo. |

Las cuatro son complementarias. `docs/specs/` añade el eje **feature** que faltaba antes de D41.

## Ejemplo curado

[`docs/specs/example-tickets/`](../specs/example-tickets/) muestra el ciclo completo para la feature "Sistema de tickets de soporte" (D37): los tres ficheros con la profundidad que merece un ejemplo real.
