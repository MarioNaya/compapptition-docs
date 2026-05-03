Verifica el estado actual del proyecto y reporta el progreso respecto al planning vigente.

## Flujo

1. **Leer la memoria persistente** del orquestador:
   - `docs/contexto/CONTEXTO.md` — estado actual de la sesión.
   - `docs/contexto/DECISIONES.md` — historial de decisiones (D##).
   - `CLAUDE.md` raíz (o `AGENTS.md`) — entorno y reglas del repo.

2. **Auditar el código** del repo backend (`<repo>/api/src/main/java/<base-package>/`):
   - Listar ficheros en `entity/`, `repository/`, `dto/`, `mapper/`, `service/`, `controller/`.
   - Contar ficheros por capa.
   - Buscar componentes específicos que el planning marque como pendientes (ej.: `LogService`, `LogController`, `PasswordResetToken`, `Ticket`...).
   - Verificar que existen tests en `src/test/`.

3. **Reportar** con este formato:

```
## Estado del Proyecto — [fecha actual]

### Inventario por capa
| Capa | Ficheros encontrados | Estado |
|---|---|---|
| Entidades | X | ✅/⚠️/❌ |
| ...

### Fase actual: [Fase N — Nombre]
#### ✅ Completado
- ...
#### ⚠️ Parcialmente implementado
- ...
#### ❌ Pendiente
- ...

### Próximo paso recomendado
[Lo más urgente según el planning vigente]
```

4. **Comparar** con el estado documentado en `CONTEXTO.md` / `CLAUDE.md` y avisar de discrepancias (entidades nuevas no listadas, decisiones aplicadas pero no registradas, cifras desfasadas...).

## Importante

- Este comando es de **auditoría**: solo lee y reporta.
- Si encuentras algo que la memoria persistente no refleja (nuevo o corregido), menciona la discrepancia explícitamente para que el operador decida si actualiza `CONTEXTO.md` / añade una decisión `D##`.
