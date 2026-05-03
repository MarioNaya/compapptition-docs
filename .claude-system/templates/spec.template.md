# Design Spec — `<feature-name>`

> **Producido por:** `spring-architect` o `angular-architect` (DESIGNER).
> **Consumido por:** `spring-dev` o `angular-dev` (IMPLEMENTER).
> **Path canónico:** `docs/specs/<feature-name>/spec.md`.

---

## 1. Contexto y motivación

¿Por qué se necesita esta feature? ¿Qué problema concreto resuelve? ¿Qué decisión `D##` la motiva si la hay?

Una a tres frases. Sin filler.

## 2. Patrón arquitectónico aplicado

¿Qué patrones del proyecto se aplican? ¿Hay alguna decisión de diseño no obvia?

- **Capas afectadas (backend):** controller / service / repository / mapper / DTO.
- **Capas afectadas (frontend):** page / component / service / signal / route.
- **Decisiones no triviales:** justificación breve. Si rompes un patrón establecido, dilo.

## 3. Modelo de datos (si aplica)

Sólo si la feature toca persistencia.

- **Entidades nuevas o modificadas:** lista con campos clave.
- **Relaciones:** cardinalidades, FK, claves únicas, índices.
- **Migración SQL:** describe la migración aproximada (no incluyas SQL crudo aquí — vivirá en el repo de código).

## 4. Contrato HTTP (si aplica)

Sólo si la feature toca la API.

- **Endpoints nuevos:** verbo + path + DTO de entrada/salida + status codes esperados + RBAC requerido.
- **Endpoints modificados:** qué cambia y por qué.

## 5. Validaciones

Tres niveles distintos:

- **Bean Validation** (en DTO): `@NotNull`, `@Size`, `@Email`, `@Pattern`.
- **Reglas de negocio** (en Service): existencia, unicidad contextual, transiciones de estado.
- **Autorización fina** (en `RbacService` u homólogo): permisos por recurso concreto.

## 6. Criterios de aceptación

> Lista numerada, observables sin debugger. Cada uno será marcado ✓ o ✗ por el implementer en el handoff #2.

1. <criterio>
2. <criterio>
3. <criterio>

## 7. Tests requeridos

- **Unit:** qué métodos cubrir, casos positivos y de error.
- **Integration / slice:** qué flujo cruza varias capas.
- **E2E (si aplica):** qué historia de usuario.

## 8. Riesgos y rollback

- **Riesgos identificados:** lista breve.
- **Plan de rollback:** ¿cómo se deshace si rompe en producción?
- **Dependencias externas:** servicios de terceros, migraciones, scheduling.

## 9. Out of scope

Qué NO entra en esta feature, aunque parezca relacionado. Evita el *scope creep* en la implementación.

---

## Notas para el implementer

- **Ficheros canónicos a leer antes de empezar:** lista de `path:line` que muestran patrones similares ya en el código.
- **Refactors implícitos** que la feature obliga, fuera de la propia feature.
- **Plazo orientativo del designer:** opcional, en sesiones agénticas.
