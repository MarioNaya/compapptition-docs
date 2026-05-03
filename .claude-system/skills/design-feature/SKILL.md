---
version: 1.0.0
description: Diseña una feature antes de implementarla. Invoca al architect designer (spring-architect o angular-architect) que produce un spec.md siguiendo plantilla cerrada. Salida en docs/specs/<feature>/spec.md. Solo-escritura del spec.
command: /design-feature
---

# design-feature

Primer handoff del ciclo de vida del código. El architect designer produce el contrato cerrado que consumirá el implementer.

## Uso

```
/design-feature spring  "Endpoint para listar competiciones favoritas del usuario"
/design-feature angular "Página de configuración de notificaciones"
```

## Output

- Fichero `docs/specs/<feature-kebab-case>/spec.md` siguiendo `.claude-system/templates/spec.template.md`.
- 9 secciones obligatorias (contexto, patrón, modelo, contrato HTTP, validaciones, criterios, tests, riesgos, out of scope).

## Cuándo usar

- Al iniciar una feature nueva no trivial.
- Cuando hay ambigüedad técnica que conviene resolver antes de tocar código.

## Cuándo **no** usar

- Bug fix puntual.
- Renombrado.
- Feature que ya tiene spec aprobado.

## Implementación

Ver `.claude/commands/design-feature.md`. Agentes: `spring-architect` o `angular-architect`. NO confundir con `spring-auditor` / `angular-auditor` (que auditan código YA implementado).
