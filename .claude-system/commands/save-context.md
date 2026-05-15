Actualiza el contexto entre sesiones del proyecto Compapptition.

## Qué hace

Ejecuta el agente `context-manager` para:
1. Actualizar `docs/contexto/CONTEXTO.md` con el estado actual del proyecto (≤80 líneas)
2. Si hay decisiones nuevas tomadas en esta sesión, registrarlas en `docs/contexto/DECISIONES.md`
3. Cerrar la entrada abierta en `docs/logs/session-log.md` (Cierre, Duración, Tareas, Contexto actualizado)

## Cuándo usar

Al final de una sesión productiva donde se ha:
- Implementado código nuevo
- Tomado decisiones de arquitectura o diseño
- Completado una feature o milestone

## Argumentos opcionales

`$ARGUMENTS` puede ser:
- **Lista de decisiones:** `/save-context D10: usar lazy loading para rutas de features`
- **`--sync`** — actualiza la fecha de sincronización guía-real en CONTEXTO.md tras portar código al real y verificarlo
- **`--sync D10: decisión`** — combina ambos: registra decisiones + actualiza fecha de sincronización

Si no se pasan argumentos, el agente solo actualiza CONTEXTO.md con el estado actual.

## Instrucción para el agente

Usa el agente context-manager para:
1. Actualizar `docs/contexto/CONTEXTO.md` con el estado actual del proyecto (fecha de hoy, fase actual, trabajo reciente, próximos pasos).
2. Si $ARGUMENTS contiene decisiones nuevas, registrarlas en `docs/contexto/DECISIONES.md` con el siguiente ID disponible.
3. Cerrar la entrada abierta en `docs/logs/session-log.md` según el proceso definido en el agente.

Reportar al terminar: qué secciones de CONTEXTO.md se actualizaron, si se añadieron decisiones, y el número de sesión cerrada en el log.
