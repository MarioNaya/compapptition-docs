---
version: 1.0.0
description: Implementa una feature consumiendo un spec.md producido por architect. Invoca al implementer (spring-dev o angular-dev). Produce implementation.md con tests verdes y criterios marcados. Solo se ejecuta sobre spec aprobado.
command: /implement-feature
---

# implement-feature

Segundo handoff del ciclo. El implementer consume el spec y produce código + tests + reporte de implementación.

## Uso

```
/implement-feature docs/specs/competiciones-favoritas/spec.md
```

## Output

- Código modificado en `<repo-codigo>/api/` o `<repo-codigo>/front-web/`.
- `docs/specs/<feature>/implementation.md` siguiendo plantilla.
- Resultado de tests + criterios cubiertos (✓/✗).

## Reglas

- El implementer no modifica el spec.
- El implementer no commitea sin instrucción explícita.
- Si encuentra ambigüedad, lo reporta en sección E del implementation.md.

## Implementación

Ver `.claude/commands/implement-feature.md`. Agentes: `spring-dev` (escribe JUnit en una pasada) o `angular-dev` (delega tests a `angular-tester` cuando aplica).
