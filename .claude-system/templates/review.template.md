# Review Report — `<feature-name>`

> **Producido por:** `code-reviewer` (REVIEWER).
> **Consumido por:** usuario (o vuelta al IMPLEMENTER si veredicto = REGRESAR).
> **Path canónico:** `docs/specs/<feature-name>/review.md`.
> **Documentos de referencia:** `spec.md` y `implementation.md` (ficheros hermanos en la misma carpeta de la feature).

---

## I. Veredicto

`APTO` | `REGRESAR`

- **APTO:** la implementación cubre todos los criterios de aceptación, sin hallazgos 🔴, y sin hallazgos 🟡 que comprometan la entrega. Puede cerrarse la feature.
- **REGRESAR:** hay al menos un hallazgo 🔴 o un criterio sin cubrir; el implementer debe iterar.

## II. Hallazgos por severidad

### 🔴 Críticos (bloquean el cierre)

Tabla:

| ID | path:línea | Descripción | Impacto |
|---|---|---|---|
| C-1 | `<path>:42` | <descripción> | <impacto> |

(Si no hay críticos, escribir "Sin hallazgos 🔴".)

### 🟡 Recomendados (no bloquean pero hay que abrir issue)

| ID | path:línea | Descripción | Por qué importa |
|---|---|---|---|
| W-1 | `<path>:107` | <descripción> | <razón> |

### 🟢 Sugerencias (mejoras opcionales)

| ID | path:línea | Descripción |
|---|---|---|
| S-1 | `<path>` | <texto breve> |

## III. Propuestas concretas

Para cada hallazgo de severidad 🔴 o 🟡, una propuesta accionable:

### C-1 (`<path>:42`) — propuesta

```diff
- código antes
+ código después
```

o instrucción concreta sin diff si la propuesta es no-trivial.

## IV. Criterios pendientes

Si el implementer marcó algún criterio como ✗ en el `implementation.md`, listarlos aquí y confirmar:

| # | Criterio del spec | Pendiente porque… | Acción |
|---|---|---|---|
| 3 | <texto> | bloqueado por X | escalar a designer / aceptar diferimiento / nuevo spec |

(Si todos están cubiertos, escribir "Todos los criterios marcados como cubiertos en `implementation.md`.")

## Resumen ejecutivo (3 líneas máximo)

Una valoración global del estado de la feature: lo que está bien, lo que requiere trabajo, recomendación de siguiente paso.
