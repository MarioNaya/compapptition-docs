# 70 — Diagramas y referencia visual

Tres documentos:

| Fichero | Sobre qué |
|---|---|
| [`er-diagram.md`](er-diagram.md) | Diagrama Entidad-Relación textual con cardinalidades, FK y claves únicas. |
| [`flujos-logica.md`](flujos-logica.md) | Secuencias de los flujos lógicos principales (registro, recuperar password, crear competición, vincular jugador, cargar resultado, mensajería, ticket de soporte, reconexión SSE). |
| [`tokens-referencia.md`](tokens-referencia.md) | Catálogo de variables de diseño aplicado en Tailwind 4 + tokens propios (paleta, gradientes, espaciado, *type scale*, sombras, breakpoints). |

## Por qué texto y no imagen

Tres motivos por los que estos diagramas viven en Markdown:

1. **Diff legible.** Cualquier cambio se ve en `git diff` sin necesidad de comparar imágenes.
2. **Mantenible.** Un diagrama generado desde el código (Mermaid, PlantUML) se actualiza a la vez que el modelo cambia. Una imagen requiere re-exportar manualmente.
3. **Accesible.** Lectores con limitaciones visuales pueden navegarlos con su lector de pantalla.

Si en una release futura el ER pasa a ser demasiado grande para Markdown, se considerará un diagrama Mermaid embebido o una página HTML estática auto-generada desde el modelo JPA.
