---
version: 1.0.0
description: Revisa la implementación de una feature contra su spec. Invoca al code-reviewer que produce review.md con veredicto APTO|REGRESAR. Verifica criterios cubiertos y hallazgos por severidad.
command: /review-feature
---

# review-feature

Tercer handoff del ciclo. El reviewer comprueba que la implementación cubre el spec y emite veredicto.

## Uso

```
/review-feature docs/specs/competiciones-favoritas/
/review-feature docs/specs/competiciones-favoritas/spec.md
```

## Output

- Fichero `docs/specs/<feature>/review.md` siguiendo plantilla.
- Veredicto: APTO o REGRESAR.

## Veredictos

- **APTO** — todos los criterios ✓, sin hallazgos 🔴. Puede cerrarse la feature.
- **REGRESAR** — al menos un 🔴 o un criterio sin cubrir. Iterar.

## Distinción importante

- `/review-feature` → revisión puntual de una feature con su spec.
- `/audit-spring` o `/audit-angular` → revisión sistémica del repo o área grande.

Ambos coexisten.

## Implementación

Ver `.claude/commands/review-feature.md`. Agente: `code-reviewer`.
