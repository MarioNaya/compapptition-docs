---
version: 1.0.0
description: Auditoria senior de Spring Boot y Java sobre el backend del proyecto real. Cubre arquitectura, JPA, antipatrones y codigo limpio. Genera informe en docs/auditorias. Solo-lectura.
command: /audit-spring
---

# audit-spring

Audita el backend Spring Boot del proyecto real con un agente senior especializado en arquitectura y código limpio.

## Uso

```
/audit-spring                                  # Auditoría completa de api
/audit-spring service                          # Solo capa service
/audit-spring controller/EquipoController      # Una clase concreta
/audit-spring repository                       # Solo repos
```

## Output

- Informe estructurado en `docs/auditorias/YYYY-MM-DD-backend-arquitectura.md` con:
  - Resumen ejecutivo + tabla de hallazgos.
  - Hallazgos por categoría: arquitectura/capas, JPA/persistencia, RBAC/validación, MapStruct/DTOs, código limpio, tests.
  - Cada hallazgo: ID, ubicación, descripción, impacto, propuesta con código, esfuerzo, riesgo, tests afectados.
  - Plan de acción ordenado por ROI.
  - Apéndices: clases analizadas + estado de tests.
- Resumen final al usuario con conteo + 3 hallazgos con mejor ROI.

## Cobertura

- **Arquitectura:** capas (controller → service → repository), separación de responsabilidades, exposición de DTOs vs entidades.
- **JPA:** N+1, fetch types, `JOIN FETCH`, transactional, índices.
- **Spring idiomático:** constructor injection con Lombok, `@Transactional(readOnly)`, `@Validated`/`@Valid`, `@PreAuthorize`, `@ControllerAdvice`.
- **MapStruct:** uso correcto de mappers.
- **Tests:** cobertura, mocks, aserciones.
- **Código limpio:** servicios "Dios", métodos largos, magic numbers, naming.

## Cuándo usar

- Antes de un release con usuarios reales.
- Tras una sesión densa de bugfix para confirmar que no se introdujeron antipatrones.
- Como input para un sprint de refactor.

## Implementación

Ver `.claude/commands/audit-spring.md`. El agente usado es `spring-auditor`.

## Distinción importante

- **`/audit-spring`** invoca a `spring-auditor`: audita lo YA implementado.
- **`/design-feature spring`** invoca a `spring-architect`: diseña lo que se va a implementar (produce `spec.md`).
