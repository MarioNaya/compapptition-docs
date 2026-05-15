# Auditoría A4 — Endpoints backend sin consumo en frontend

**Fecha:** 2026-05-02
**Bloque:** A4 del plan pre-deploy 0.0.1
**Modo:** Solo lectura — no se elimina nada en este informe.
**Repos auditados:**
- Backend: `<repo-codigo>/api/src/main/java/com/compapptition/api/controller/`
- Frontend: `<repo-codigo>/front-web/src/`

## Resumen ejecutivo

Tras enumerar los **111 endpoints REST** declarados en los 16 controllers del backend y cruzarlos con los consumos de URL en los services del frontend (`*.service.ts`):

- **89 endpoints** consumidos por el frontend ✓
- **22 endpoints** sin consumo detectado ⚠ — candidatos a auditar
- De esos 22, **8 son legítimos** (administrativos, internos, futuros) y **14 son candidatos reales a eliminación o documentación**.

El backend NO está sobre-dimensionado: la mayoría de los endpoints sin uso son variantes "simple" creadas en simetría con su versión "detalle" pero que el frontend nunca llegó a consumir.

## Metodología

1. `grep` de `@(Get|Post|Put|Delete|Patch)Mapping` y `@RequestMapping` en backend para enumerar paths.
2. `grep` de `http\.(get|post|put|patch|delete)` y de strings con `${...}/recurso` en frontend.
3. Cruce manual endpoint a endpoint, identificando consumos directos e indirectos.
4. Marca las "variantes de simetría" (un endpoint `/simple` cuya versión `/detalle` sí se usa).

## Endpoints sin consumo detectado en frontend

### Eliminables sin riesgo (variantes /simple sin uso, mientras /detalle sí se usa)

| # | Método | Path | Controller | Razón |
|---|---|---|---|---|
| 1 | GET | `/competiciones/{id}/equipos/simple` | CompeticionController:254 | Sólo se usa la variante `/equipos/detalle` (`equipo.service.ts:61`). |
| 2 | GET | `/equipos/{id}/jugadores-simple` | EquipoController:197 | Sólo se usa `/jugadores-detalle` (`equipo.service.ts:65`). |
| 3 | GET | `/competiciones/{competicionId}/eventos/jornada/{jornada}/simple` | EventoController:73 | Sólo se usa `/jornada/{jornada}/detalle` (`evento.service.ts:27`). |
| 4 | GET | `/competiciones/{competicionId}/eventos/calendariosimple` | EventoController:102 | Sólo se usa `/calendariodetalle` (`evento.service.ts:38`). |

### Eliminables o aplazables a v0.0.2 (funcionalidad no expuesta en UI)

| # | Método | Path | Controller | Razón |
|---|---|---|---|---|
| 5 | GET | `/clasificaciones/competiciondetalle/{competicionId}/temporada/{temporada}` | ClasificacionController:59 | El frontend no expone selector de temporada histórica. Sólo se usa la versión sin temporada. |
| 6 | GET | `/clasificaciones/competicionsimple/{competicionId}/temporada/{temporada}` | ClasificacionController:75 | Idem. |
| 7 | GET | `/clasificaciones/competiciondetalle/{competicionId}/equipo/{equipoId}` | ClasificacionController:93 | Posición de un equipo en clasificación: nunca se consulta así desde UI; se filtra del listado completo en cliente. |
| 8 | GET | `/clasificaciones/competicionsimple/{competicionId}/equipo/{equipoId}` | ClasificacionController:109 | Idem. |
| 9 | GET | `/competiciones/{id}/info` | CompeticionController:92 | Hay `/simple` y `/detalle`, este `/info` parece intermedio sin uso. Verificar si lo necesitan tests Postman antes de borrar. |
| 10 | POST | `/competiciones/{id}/temporada` | CompeticionController:236 | Crear nueva temporada. La UI no expone esta acción todavía. Mantener si el roadmap 0.0.2 lo prevé. |
| 11 | POST | `/equipos/{id}/managers` | EquipoController:320 | Añadir manager adicional al equipo. No hay UI para gestionar varios managers; el creador es manager por defecto. |
| 12 | GET | `/competiciones/{competicionId}/jugadores/buscar` | CompeticionController:334 | Búsqueda de jugadores DENTRO de una competición. La UI usa `/jugadores/buscar` global (`jugador.service.ts:22`). Endpoint duplicado contextual. |
| 13 | GET | `/competiciones/{id}/usuarios` | CompeticionController:352 | Listar usuarios con rol en una competición. No expuesto en UI. Útil si añades panel de gestión de roles. |
| 14 | DELETE | `/competiciones/{id}/usuarios/{usuarioId}` | CompeticionController:369 | Quitar rol de un usuario en competición. Sin UI. Pareja del 13. |

### Variantes POST/DELETE de estadísticas con sólo GET en uso

| # | Método | Path | Controller | Razón |
|---|---|---|---|---|
| 15 | POST | `/competiciones/{competicionId}/eventos/{id}/estadisticas` | EventoController:284 | Sólo se consume el GET (`evento.service.ts:99`). Las estadísticas se crean vía `POST /estadisticas` global (`estadistica.service.ts:57`). Posible duplicado por symmetry — verificar si difiere en validaciones. |
| 16 | DELETE | `/competiciones/{competicionId}/eventos/{id}/estadisticas/{estadisticaId}` | EventoController:301 | Sin uso desde frontend. La eliminación de una estadística individual no está expuesta. |
| 17 | GET | `/estadisticas/jugador/{eventoId}/jugador/{jugadorId}` | EstadisticaController:91 | Path raro (parece un copy-paste en el path). Sí aparece referenciado (`estadistica.service.ts:28`) pero con el mismo path raro — confirmar si la firma es intencional. |

### Endpoints públicos verificar consumo en landing/búsqueda pública

| # | Método | Path | Controller | Razón |
|---|---|---|---|---|
| 18 | GET | `/competiciones/publicas/simple` | CompeticionController:53 | Aparece consumido en `competicion.service.ts:48` cuando NO hay query param de búsqueda. ✓ Activo. |
| 19 | GET | `/competiciones/publicas/buscar` | CompeticionController:66 | Aparece consumido en `competicion.service.ts:47` cuando hay query. ✓ Activo. |

(Nota: 18 y 19 SÍ están en uso — se incluyen aquí para cerrar la trazabilidad.)

### Falsos positivos (sí están en uso, se documentan para cerrar la auditoría)

| # | Método | Path | Confirmación |
|---|---|---|---|
| 20 | DELETE | `/notificaciones/{id}` | `notification.service.ts:142` ✓ |
| 21 | DELETE | `/notificaciones/leidas` | `notification.service.ts:152` ✓ |
| 22 | POST | `/competiciones/{competicionId}/calendario/playoff` | `calendario.service.ts:23` ✓ |

## Recomendaciones

### Antes del deploy beta 0.0.1 (si hay tiempo)

Eliminar los 4 endpoints de la primera tabla (variantes /simple no consumidas), porque:
- Reducen superficie de ataque sin pérdida de funcionalidad.
- Simplifican la documentación del manual técnico (D3).
- Son seguros: la versión /detalle ya cubre el caso de uso.

```
DELETE: GET /competiciones/{id}/equipos/simple
DELETE: GET /equipos/{id}/jugadores-simple
DELETE: GET /competiciones/{competicionId}/eventos/jornada/{jornada}/simple
DELETE: GET /competiciones/{competicionId}/eventos/calendariosimple
```

Coste estimado: 30 min (eliminar método + actualizar tests JUnit + verificar Postman).

### Antes del deploy beta 0.0.1 — DECIDIR

Para los endpoints 5-8 (variantes con `/temporada/{temporada}` y `/equipo/{equipoId}` en `/clasificaciones`):

- **Opción A — Eliminar**: la UI no los usa y no hay roadmap inmediato. Coste cero, reduce superficie.
- **Opción B — Mantener documentando**: si el roadmap 0.0.2 va a añadir filtro por temporada o vista por equipo, conservarlos ahorra trabajo.

**Recomendación:** mantener 5 y 6 (consulta histórica por temporada es probable a corto plazo); eliminar 7 y 8 (filtro por equipo se puede hacer en cliente trivialmente sobre el array completo).

### Antes del deploy beta 0.0.1 — VERIFICAR

Para los endpoints 9-14:
- **9 (`/info`)**: leer la implementación. Si devuelve algo distinto que `/simple` o `/detalle` y los tests Postman lo cubren, dejarlo. Si es un duplicado, eliminar.
- **10-14**: documentar como **"endpoints administrativos sin UI en 0.0.1"** en el manual técnico (D3) y dejarlos. La UI los expondrá en 0.0.2 (panel admin de competición ampliado).

### Aplazar a 0.0.2

Los endpoints 15-17 requieren mirar la implementación de la pareja `EventoController#estadisticas` vs `EstadisticaController#crear` para decidir cuál es el canónico y cuál sobra. Es trabajo de refactor de modelo, no de pre-deploy.

## Endpoints OK (consumidos por frontend)

Por brevedad no se enumeran los 89 que sí están en uso. Se han verificado los siguientes patrones de consumo en `*.service.ts`:

- `auth.service.ts` → `/auth/registro`, `/auth/login`, `/auth/refresh`, `/auth/logout`, `/auth/recuperar-password`, `/auth/reset-password`, `/usuarios/me` ✓
- `usuario.service.ts` → `/usuarios/{id}`, `/usuarios/buscar`, PUT, cambiar-password, DELETE ✓
- `equipo.service.ts` → mayor parte del controller ✓
- `competicion.service.ts` → mayor parte del controller ✓ (excepto los listados arriba)
- `evento.service.ts` → mayor parte del controller ✓ (excepto los listados arriba)
- `estadistica.service.ts` → todas las consultas relevantes ✓
- `clasificacion.service.ts` → versión sin temporada/equipo ✓
- `notification.service.ts` → todas + SSE `/stream` ✓
- `mensajeria.service.ts` → conversaciones, mensajes, leer ✓
- `invitacion.service.ts` → CRUD completo ✓
- `solicitud-vinculacion.service.ts` → CRUD completo ✓
- `jugador.service.ts` → CRUD completo ✓
- `image-upload.service.ts` → `POST /imagenes/upload` ✓
- `tipo-estadistica.service.ts`, `deporte.service.ts`, `log.service.ts` → admin, todos consumidos ✓
- `calendario.service.ts` → ambos POST consumidos ✓

## Limitaciones de esta auditoría

1. Sólo cubre URLs consumidas vía `HttpClient` directo. Si algún endpoint se llama vía un wrapper o proxy, podría haberse perdido.
2. Los tests Postman (`/run-tests`, colección Newman 113) podrían cubrir endpoints que el frontend no usa pero que sí deben mantenerse para garantizar contrato. **Antes de eliminar nada, ejecutar `/run-tests` y comprobar qué endpoints se cubren ahí.**
3. El backend mobile Ionic (Fase 4 no iniciada) consumirá probablemente algunos de los endpoints "sin uso" actuales. Tener en cuenta antes de borrar.

## Decisión sugerida

Para el deploy 0.0.1:
- **Sí eliminar**: 1, 2, 3, 4, 7, 8 (6 endpoints). Bajo riesgo, alto valor (menos superficie + documentación más limpia).
- **Mantener documentado**: 5, 6, 9, 10, 11, 12, 13, 14 (8 endpoints) — futuras features 0.0.2.
- **Aplazar análisis**: 15, 16, 17 — requiere mirar el modelo de estadísticas, no es urgente.

Coste total de la limpieza recomendada: ~1 hora (incluyendo actualizar tests JUnit, verificar Newman, regenerar OpenAPI si aplica).
