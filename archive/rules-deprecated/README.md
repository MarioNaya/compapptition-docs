# Reglas retiradas

Dos reglas que se descontinuaron porque su contenido se consolidó en otro sitio.

| Regla | Por qué se retiró | Dónde vive ahora |
|---|---|---|
| `backend-patterns.md` | Patrones genéricos de Spring Boot (controladores delgados, servicios transaccionales, mapper en frontera). | Manual técnico [`docs/20-manual-tecnico/01-arquitectura.md`](../../docs/20-manual-tecnico/01-arquitectura.md). |
| `frontend-patterns.md` | Patrones genéricos de Angular (signals para estado, servicios singleton, lazy loading). | Manual técnico [`docs/20-manual-tecnico/02-stack.md`](../../docs/20-manual-tecnico/02-stack.md) y [`docs/20-manual-tecnico/01-arquitectura.md`](../../docs/20-manual-tecnico/01-arquitectura.md). |

## Por qué fuera del *rules*

Las reglas globales se cargan en cada sesión: cualquier ruido afecta a todas las interacciones. Los **patrones genéricos** del framework no son ruido para Claude (los conoce de sobra), pero **sí son útiles** como referencia humana: para que el lector del repo entienda cómo está organizado el código.

Ese cambio de audiencia (Claude vs humano) hizo que tuvieran más sentido como sección del manual técnico que como regla cargada en sesión. La regla `domain-knowledge.md` se quedó **únicamente con lo específico del dominio Compapptition**, que es lo que Claude no podría saber por defecto.
