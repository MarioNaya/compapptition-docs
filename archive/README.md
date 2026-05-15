# `archive/` — Material histórico no canónico

Este directorio guarda artefactos del proyecto Compapptition que **dejaron de ser canónicos** en algún momento durante el desarrollo y se conservan para preservar trazabilidad.

> **No leas estos ficheros como guía actual.** Para la versión vigente, ve a [`docs/`](../docs/) o a [`.claude-system/`](../.claude-system/).

## Qué hay aquí

| Subcarpeta | Contenido | Por qué se archivó |
|---|---|---|
| [`agents-deprecated/`](agents-deprecated/) | 2 agentes retirados (`guide-reader`, `real-checker`) | D20 (24 abr 2026) eliminó el modelo guía+real; estos agentes operaban sobre ese modelo. |
| [`commands-deprecated/`](commands-deprecated/) | 2 comandos retirados | Igual que arriba: `/adapt-to-real` y `/gen-crud` ya no aplican. |
| [`rules-deprecated/`](rules-deprecated/) | 2 reglas retiradas | `backend-patterns.md` y `frontend-patterns.md` se descontinuaron al consolidar el patrón en el manual técnico. |
| [`manuales-legacy/`](manuales-legacy/) | 4 manuales antiguos | Documentación anterior al *reset* del frontend (D16) o a la consolidación del manual técnico actual. |
| [`golden-rule-evolucion.md`](golden-rule-evolucion.md) | Las 3 versiones del *golden-rule* | Evolución de la regla operativa principal del sistema agéntico (D01 → D19 → D20). |

## Cómo leerlo

Cada subcarpeta lleva su propio `README.md` que explica:

- Qué hay en ella.
- Por qué se archivó cada elemento.
- A qué entrada `D##` se asocia el cambio.
- Qué reemplaza lo retirado en la versión vigente.

## Por qué no se borra

Tres razones por las que conservar lo retirado:

1. **Trazabilidad académica.** Un TFG se evalúa también por **el camino**, no sólo por el destino. Las decisiones que cambiaron, las versiones que no funcionaron, los agentes que se diseñaron para un modelo que se abandonó: todo eso es metodología.
2. **Aprendizaje reutilizable.** Que un patrón fuera útil en un momento y dejara de serlo en otro contiene información. Quien retome el sistema agéntico en otro proyecto puede ahorrarse el ciclo de "probar y aprender" leyendo aquí.
3. **Honestidad.** Borrar lo que no funcionó es la versión limpia, pero falsa, de un proyecto. Conservarlo es la versión real.

## Lo que **no** se conserva

Cosas que sí se borraron durante el saneamiento:

- Credenciales sin redactar (sustituidas por marcadores `<…_REDACTED>` siguiendo D31).
- Paths personales (`C:\Users\…`) en agentes y comandos publicados.
- Migrations SQL transicionales que se consolidaron en `schema-prod.sql`.
- *Crash dumps* de la JVM y *settings.local.json* de Claude.

Esos eran ruido o riesgo, no historia útil.
