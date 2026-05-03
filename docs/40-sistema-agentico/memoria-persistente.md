# Memoria persistente

> *Persistente* significa: sobrevive al cierre de sesión. La conversación de Claude se cierra, el siguiente día se abre otra, y la memoria larga del proyecto se reconstruye **leyendo ficheros versionados** en lugar de explicársela a Claude desde cero.

## Los tres ficheros

### 1. `CONTEXTO.md` — el resumen vivo (≤80 líneas)

Es lo **primero que Claude lee** al abrir cada sesión. Su contenido cambia de un día para otro y refleja:

- **Última actualización** (fecha).
- **Fase actual** del proyecto.
- **Trabajo en curso** (qué se está haciendo ahora).
- **Pendiente inmediato** para Mario y/o Claude.
- **Contexto técnico relevante** (cifras, decisiones clave).
- **Decisiones recientes** (últimas 5 D##).
- **Punteros clave** a otros documentos.

Restricción **deliberada**: ≤ 80 líneas. Si crece más, deja de ser útil — Claude se pierde en él. La disciplina del límite obliga a sintetizar.

Versión didáctica con placeholders: [`.claude-system/CONTEXTO.example.md`](../../.claude-system/CONTEXTO.example.md).

### 2. `DECISIONES.md` — historial inmutable

Cada decisión estratégica que cambia el rumbo del proyecto recibe un código `D##` y queda registrada con:

- **Fecha** y **resumen en una línea**.
- **Motivación** (por qué se decide ahora).
- **Alternativas consideradas** y por qué se descartaron.
- **Consecuencias** prácticas (qué cambia, qué se rompe).
- **Reversiones**, si la hay (D14 fue revertida por D15).

`DECISIONES.md` es **append-only**: las entradas no se reescriben. Si una decisión queda obsoleta, otra D## la sustituye y la deja marcada como tal. Esto preserva la trazabilidad: meses después se puede leer la historia completa.

Detalle del proceso en [`gobernanza-decisiones.md`](gobernanza-decisiones.md).

Versión publicable, compactada en cuatro ficheros temáticos: [`docs/50-decisiones/`](../50-decisiones/).

### 3. `session-log.md` — log granular de cada sesión

Cada sesión productiva con Claude abre y cierra una entrada en este log:

```
## 2026-05-03 — S027 — Sprint 6 ampliado

- Inicio: 09:42
- Cierre: 18:30
- Foco: tests unit Tier 1+2+3, suite E2E Playwright + Mailpit, manual técnico.
- Resultado: 219/219 tests verdes, 14 E2E, threshold bloqueante.
- Decisión generada: D40.
```

El log es la **fuente de verdad para métricas del TFG**: número de sesiones, duración media, decisiones por mes, frecuencia de cada tipo de tarea. La memoria académica del TFG cita datos sacados de aquí.

`session-log.md` se actualiza en dos momentos:

- **Al inicio**: añadir entrada de apertura con la hora y campos vacíos.
- **Al cierre**: completar foco, resultado, decisiones (lo hace `/save-context`).

Versión didáctica: [`.claude-system/session-log.example.md`](../../.claude-system/session-log.example.md).

Extracto curado de cinco a ocho sesiones representativas y saneadas: [`docs/10-memoria/anexos/extractos-session-log.md`](../10-memoria/anexos/extractos-session-log.md).

## Cómo se relaciona con la sesión viva

```
            ┌────────────────────┐
            │   Sesión viva      │
            │ (Claude + usuario) │
            └─────────┬──────────┘
   inicio:           │  cierre: /save-context
   leer ↓             ↑  escribir
            ┌────────────────────┐
            │  CONTEXTO.md       │ ← resumen actual
            │  DECISIONES.md     │ ← append D## si toca
            │  session-log.md    │ ← cerrar entrada
            └────────────────────┘
```

Patrón en cada sesión:

1. **Apertura**: Claude lee `CONTEXTO.md` + cabecera de `DECISIONES.md` + entrada abierta en `session-log.md`. Si no hay entrada abierta, abre una.
2. **Trabajo**: cada cambio de orientación significativo se anota mentalmente como candidato a D##; el orquestador propone formalizarlo cuando alcanza umbral.
3. **Cierre**: `/save-context` re-genera `CONTEXTO.md` (no hace diff incremental — escribe el fichero entero), añade D## si procede, cierra `session-log.md`.

## Por qué tres ficheros y no uno

Cada fichero tiene una **frecuencia de cambio distinta**:

| Fichero | Frecuencia | Rol |
|---|---|---|
| `CONTEXTO.md` | Cada sesión | Foto del *ahora*. |
| `DECISIONES.md` | Cuando hay cambio de rumbo (semanas) | Historia. |
| `session-log.md` | Al abrir y al cerrar | Trazabilidad. |

Mezclarlos en un solo fichero los rompería. `CONTEXTO.md` envejecería con datos volátiles; `DECISIONES.md` se ensuciaría con tareas; el log dejaría de ser auditable. La separación es lo que hace que cada uno funcione.

## Por qué `CONTEXTO.md` y no un vector store

Se podría argumentar que un *vector store* (Qdrant, Pinecone, embeddings) sería mejor: búsqueda semántica, escalado infinito.

La razón por la que **no** se usa:

1. **Trazabilidad humana**: `CONTEXTO.md` se lee con un editor de texto. Cualquier humano (revisor, tribunal del TFG, futuro mantenedor) puede auditarlo. Un vector store es una caja negra desde el punto de vista del lector.
2. **Versionado en git**: cada estado de `CONTEXTO.md` queda en el historial. Se puede ver qué pensaba el sistema en cada momento. Eso no se obtiene con embeddings.
3. **Tamaño manejable**: el proyecto cabe en 80 líneas de resumen. Un vector store es excesivo.
4. **Reutilización fuera del agente**: Mario lee `CONTEXTO.md` al abrir su editor para recordar dónde se quedó. Es **memoria humana también**, no solo del agente.

Cuando el proyecto crezca a un punto en el que 80 líneas no basten — probablemente nunca para un TFG — se evaluaría una alternativa. Mientras tanto, el patrón funciona y es enseñable.

## Reglas duras

- **Nunca borrar** `DECISIONES.md`. Reescribir una entrada antigua se prohíbe; añadir una nueva que la deje obsoleta es la forma legítima.
- **Nunca dejar `CONTEXTO.md` con > 80 líneas**. Si llega ahí, sintetizar. Lo no fundamental se mueve al manual técnico o se borra.
- **Nunca cerrar una sesión sin `/save-context`** si se hicieron cambios. Saltarse el cierre crea entradas huérfanas en el log y rupturas de continuidad.
