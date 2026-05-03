Implementa una feature consumiendo un `spec.md` ya producido por un architect. Invoca al implementer correspondiente, que produce un `implementation.md`.

## Uso

```
/implement-feature docs/specs/competiciones-favoritas/spec.md
/implement-feature docs/specs/notificaciones-config/spec.md
```

## Argumentos

`$ARGUMENTS` — path al `spec.md`. El comando lo lee para determinar:

- **Stack**: si la sección 2 del spec menciona "controller / service / repository" → `spring`; si menciona "page / component / signal" → `angular`. Si lo señala explícitamente, mejor.
- **Carpeta destino**: la misma carpeta del spec; el `implementation.md` se crea ahí.

## Output

- Código modificado en `<repo-codigo>/api/` o `<repo-codigo>/front-web/` según stack.
- Fichero `docs/specs/<feature>/implementation.md` siguiendo plantilla cerrada.
- Resumen al usuario: ficheros tocados, resultado de tests, criterios cubiertos (✓/✗).

## Flujo (HANDOFF #2 — `dev → reviewer`)

1. Leer el `spec.md`.
2. Determinar el stack y por tanto el agente:
   - Backend → `spring-dev` (escribe JUnit como parte del oficio).
   - Frontend → `angular-dev` (delega a `angular-tester` cuando el spec lo requiere).
3. El implementer:
   - Lee `docs/contexto/CONTEXTO.md` + ficheros canónicos del spec.
   - Implementa siguiendo el orden recomendado de su prompt.
   - Ejecuta tests.
   - Copia `implementation.template.md` a `docs/specs/<feature>/implementation.md` y rellena (A..E).
4. Devuelve al usuario: path del implementation report + resultado de tests + criterios cubiertos.

## ⚠️ Reglas

- El implementer **no modifica el spec**.
- El implementer **no commitea sin instrucción explícita** del usuario.
- Si encuentra ambigüedad en el spec, lo señala en sección E y devuelve sin completar criterios pendientes.

## Cuándo usar

- Tras `/design-feature` y revisión humana del spec.
- Para reanudar una feature ya iniciada (el implementer relee `implementation.md` y continúa donde se dejó).

## Distinción importante

- **`/implement-feature`** ejecuta sobre un spec aprobado.
- Si llega aquí sin spec, el implementer se detiene y reporta al usuario.

## Instrucción para el agente

Pasa al implementer este prompt:

> Implementa la feature descrita en `<path-al-spec>`. Lee primero el spec íntegro y `docs/contexto/CONTEXTO.md`. Sigue tu proceso de fases. Ejecuta los tests al final y, si algún test previo falla por causas ajenas, repórtalo sin tocarlo. Produce `docs/specs/<feature>/implementation.md` siguiendo `.claude-system/templates/implementation.template.md`. Devuelve: path del implementation report, resultado de tests, criterios cubiertos (✓/✗) y siguiente paso recomendado.
