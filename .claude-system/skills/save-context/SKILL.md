---
version: 1.0.0
description: Actualiza CONTEXTO.md con el estado actual del proyecto (fase, trabajo reciente, próximos pasos) y opcionalmente registra nuevas decisiones en DECISIONES.md.
command: /save-context
---

# save-context

Actualiza el contexto entre sesiones del proyecto Compapptition.

## Uso

```
/save-context                                    # Solo actualiza CONTEXTO.md
/save-context D10: usar lazy loading en rutas    # Actualiza + registra decisión
```

## Qué actualiza

1. `docs/contexto/CONTEXTO.md` (≤80 líneas) — estado actual: fase, trabajo completado, pendiente inmediato, contexto técnico relevante
2. `docs/contexto/DECISIONES.md` — solo si se pasan nuevas decisiones en $ARGUMENTS

## Implementación

Ver `.claude/commands/save-context.md`
