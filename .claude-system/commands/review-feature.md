Revisa la implementación de una feature. Invoca al `code-reviewer` que lee spec + implementation y produce un `review.md` con veredicto APTO|REGRESAR.

## Uso

```
/review-feature docs/specs/competiciones-favoritas/
/review-feature docs/specs/competiciones-favoritas/spec.md
```

## Argumentos

`$ARGUMENTS` — path a la carpeta de la feature **o** al `spec.md` (se acepta cualquiera de los dos).

## Output

- Fichero `docs/specs/<feature>/review.md` siguiendo plantilla cerrada.
- Resumen al usuario: veredicto (APTO|REGRESAR), conteo de hallazgos por severidad, criterios pendientes.

## Flujo (HANDOFF #3 — `reviewer → usuario` o `reviewer → implementer`)

1. Leer `spec.md` (criterios de aceptación, sección 6).
2. Leer `implementation.md` (ficheros tocados sección A, criterios marcados sección D).
3. Leer cada fichero tocado y aplicar revisión:
   - Bugs potenciales.
   - Antipatrones del lenguaje/framework.
   - Violaciones de convenciones del proyecto.
   - Ausencia de validación o autorización.
   - Tests insuficientes para los criterios.
4. Verificar que cada criterio del `spec.md` está cubierto en `implementation.md` y respaldado por código real.
5. Producir `review.md` siguiendo plantilla con: veredicto, hallazgos por severidad, propuestas concretas, criterios pendientes.

## Veredictos posibles

- **APTO** — todos los criterios ✓, sin hallazgos 🔴, hallazgos 🟡 documentados pero no bloqueantes. Puede cerrarse la feature.
- **REGRESAR** — al menos un hallazgo 🔴 o un criterio sin cubrir. Vuelve al implementer; tras corregir, el implementer actualiza `implementation.md` y se vuelve a invocar `/review-feature`.

## Cuándo usar

- Tras `/implement-feature`.
- Antes de hacer commit de la feature.
- Antes de cerrar el sprint si la feature pertenece a él.

## Distinción importante

- **`/review-feature`** revisa una feature concreta con su spec → revisión puntual.
- **`/audit-spring`** o **`/audit-angular`** auditan el repo entero o un área amplia → revisión sistémica de cierre de sprint.

Ambos pueden coexistir: `/review-feature` en cada cambio, `/audit-*` periódicamente.

## Instrucción para el agente

Pasa a `code-reviewer` este prompt:

> Revisa la feature ubicada en `<path>`. Lee `spec.md` (criterios sección 6) y `implementation.md` (ficheros tocados sección A, criterios marcados sección D). Lee cada fichero del proyecto que aparece en sección A. Aplica tu proceso de revisión. Verifica que cada criterio está cubierto y respaldado por código real. Produce `docs/specs/<feature>/review.md` siguiendo `.claude-system/templates/review.template.md`. Veredicto: APTO si todos los criterios ✓ y sin hallazgos 🔴; REGRESAR en caso contrario. Devuelve: path del review, veredicto, conteo de hallazgos por severidad, criterios pendientes.
