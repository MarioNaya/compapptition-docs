# Comandos retirados

Dos comandos que dejaron de tener sentido tras **D20 (24 abril 2026)**.

| Comando | Por qué se retiró | Reemplazo |
|---|---|---|
| `/adapt-to-real` | Portaba código del repo guía al real. Sin modelo dual, sin operación. | No hay reemplazo: se trabaja directamente en el repo real. |
| `/gen-crud` | Generaba *boilerplate* CRUD basándose en el patrón de la guía. | Generación asistida ad-hoc por el orquestador o por un agente de código del *stack* concreto (`spring-architect` puede sugerir esqueleto a la hora de revisar). |

## Notas

- `/gen-crud` no era estrictamente parte del modelo dual, pero se descontinuó porque aceleraba menos de lo prometido y producía CRUDs genéricos que casi siempre necesitaban *tweaks* manuales. Mejor generarlos desde plantillas de IDE o pedírselo al orquestador con un prompt directo.
- El patrón de jugar con un comando, observarlo en uso real durante 2–3 sesiones, y retirarlo si no aporta, está descrito en [`docs/40-sistema-agentico/catalogo-comandos.md`](../../docs/40-sistema-agentico/catalogo-comandos.md) ("Convenciones al añadir un nuevo comando").
