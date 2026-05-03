---
version: 1.0.0
description: Audita el proyecto real (Desktop/compapptition/api) y reporta el progreso respecto al planning del TFG, con inventario por capa y estado de cada fase. Modo auditoría — no modifica ficheros.
command: /check-status
arguments: ninguno
---

# check-status

Verifica el estado actual del proyecto real y compara con el planning.

## Uso

```
/check-status
```

## Output

- Inventario por capa (entidades, repos, DTOs, mappers, services, controllers)
- Estado de cada fase: ✅ completado / ⚠️ parcial / ❌ pendiente
- Próximo paso recomendado
- Discrepancias con el estado documentado en CLAUDE.md

## Implementación

Ver `.claude/commands/check-status.md`
