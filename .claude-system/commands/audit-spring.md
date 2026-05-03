Lanza una auditoría de arquitectura, antipatrones y código limpio del backend Spring Boot del proyecto real (`<repo-codigo>/api`).

## Qué hace

Invoca el agente `spring-auditor` para que:
1. Lea `docs/contexto/CONTEXTO.md` y `DECISIONES.md` (últimas 8 D) para conocer el estado y las decisiones que afectan al diseño actual.
2. Inventarie capas (entity / repository / service / controller / dto / mapper).
3. Aplique heurísticas: capas, JPA (N+1, fetch, transactional), Spring idiomático, RBAC, validación, MapStruct, tests.
4. Verifique cada hallazgo y proponga código de refactor concreto.
5. Emita un informe en `docs/auditorias/YYYY-MM-DD-backend-arquitectura.md` con severidades, ubicaciones, esfuerzo, riesgo de regresión, tests afectados y plan de acción por ROI.

## Uso

```
/audit-spring                                     # Auditoría completa
/audit-spring service                             # Solo capa service
/audit-spring controller/EquipoController         # Una clase concreta
/audit-spring repository                          # Solo repos
```

## Argumentos opcionales

`$ARGUMENTS` — scope a auditar. Si está vacío, audita todo el backend.

## Output esperado

- Fichero `docs/auditorias/YYYY-MM-DD-backend-arquitectura.md`.
- Resumen final con hallazgos por severidad, los 3 más impactantes y estado de la suite de tests JUnit (la cifra exacta vive en `STATUS.md`).

## Cuándo usar

- Cierre de sprint, antes de un release con usuarios reales.
- Tras una sesión densa de bugfix para asegurar que no se introdujeron antipatrones.
- Como input para una sesión de refactor planificada.

## Distinción importante

- **`/audit-spring`** invoca a `spring-auditor`: audita lo YA implementado.
- **`/design-feature spring`** invoca a `spring-architect`: diseña lo que se va a implementar (produce `spec.md`).

## Instrucción para el agente

Usa el agente `spring-auditor` con el siguiente prompt:

> Audita el backend en `<repo-codigo>/api` siguiendo el proceso de tu definición. Scope: $ARGUMENTS (si está vacío, todo). Lee primero `docs/contexto/CONTEXTO.md` y las últimas 8 decisiones de `DECISIONES.md` para no marcar como bugs las decisiones conscientes. Aplica todas las fases (reconocimiento, análisis dirigido, verificación, informe). Entrega el informe en `docs/auditorias/YYYY-MM-DD-backend-arquitectura.md` con la fecha real de hoy. Al terminar, devuelve el path del informe, resumen por severidad y los 3 hallazgos con mejor ROI.
