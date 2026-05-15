# 50 — Decisiones

Las decisiones que dieron forma a Compapptition. Cuatro vistas:

| Fichero | Foco | Cuándo leerlo |
|---|---|---|
| [`decisiones.md`](decisiones.md) | Lectura rápida: una línea por D## con decisión + motivo. | Para tener un mapa global del proyecto. |
| [`sprints.md`](sprints.md) | Cierres de Sprint 0..6: qué se cerró, qué se difirió. | Para entender el ritmo y la agenda. |
| [`features.md`](features.md) | Decisiones de producto: qué entra en 0.0.1, qué se posterga. | Para entender el alcance funcional. |
| [`procesos.md`](procesos.md) | Decisiones meta: sistema agéntico, gobernanza, secrets, infraestructura. | Para entender cómo se trabajó. |

## Convenciones de las entradas

- Cada decisión tiene un código `D##` correlativo y monotónico.
- Las entradas no se reescriben: si una decisión pierde validez, otra D## la sustituye con anotación cruzada.
- Caso ilustrativo: **D14 (NGX-Admin) → revertida por D15 (CoreUI) → ambas obsoletas tras D16 (reset)**. Las tres entradas siguen vivas para preservar la trazabilidad.

## Por qué se publica esto

Una empresa rara vez documenta las decisiones que **no funcionaron**. Para un TFG, esa trazabilidad es parte del entregable: muestra criterio, capacidad de corrección y honestidad metodológica.

> El `DECISIONES.md` original del proyecto guía contiene además tareas T## de implementación que no aportan valor a un lector externo. Aquí está la **vista curada** apta para audiencia general.
