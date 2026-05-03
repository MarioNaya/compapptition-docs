# Implementation Report — `<feature-name>`

> **Producido por:** `spring-dev` o `angular-dev` (IMPLEMENTER).
> **Consumido por:** `code-reviewer` (REVIEWER).
> **Path canónico:** `docs/specs/<feature-name>/implementation.md`.
> **Spec de referencia:** `spec.md` (fichero hermano en la misma carpeta de la feature).

---

## A. Ficheros tocados

Tabla con cada fichero modificado en esta implementación.

| Path | Verbo | Notas |
|---|---|---|
| `<repo-codigo>/api/src/main/java/.../Foo.java` | new | nuevo controller |
| `<repo-codigo>/api/src/main/java/.../Bar.java` | modified | añadido método X |
| `<repo-codigo>/front-web/src/app/.../baz.service.ts` | new | wrapper HTTP |
| `<repo-codigo>/front-web/src/app/.../qux.page.html` | modified | nueva sección |

Verbos: `new` / `modified` / `deleted`.

## B. Commit hash

SHA del commit (o lista si fueron varios). Si la feature aún no se ha commiteado, indica "WIP — no commiteado".

```
<sha-short> — <mensaje del commit>
```

## C. Resultado de tests

| Suite | Resultado |
|---|---|
| `mvn test` | <p.ej. 199/199 ✅> |
| `npm run test:ci` | <p.ej. 219/219 ✅> |
| `npm run e2e` | <p.ej. 14/14 ✅, 3 skipped> |

Si añadiste o ampliaste tests, lista los ficheros de test nuevos:

- `<path>` — qué cubre.

## D. Criterios de aceptación cubiertos

Tabla con cada criterio del `spec.md` (sección 6) y su estado.

| # | Criterio | ✓/✗ | Cómo se verifica | Nota |
|---|---|:-:|---|---|
| 1 | <texto del criterio del spec> | ✓ | test `FooTest#bar` | — |
| 2 | <texto> | ✓ | smoke manual | — |
| 3 | <texto> | ✗ | bloqueado por X | escalado a designer |

> Si algún criterio está sin cubrir (`✗`), el reviewer DEBE marcarlo en su review como pendiente. No se puede cerrar la feature con criterios sin marcar.

## E. Notas de implementación

- **Desviaciones del spec:** decisiones improvisadas que merezcan registro.
- **Dependencias añadidas:** nuevas libs en `pom.xml` o `package.json`.
- **Refactors colaterales:** si tocaste algo fuera del scope estricto, dilo.
- **Bloqueadores encontrados:** y cómo se sortearon (o si quedaron abiertos).
