# 6. Inventario de endpoints REST

> Cifras totales en [`STATUS.md`](../../STATUS.md). Aquí está el inventario funcional por controlador, marcando estado.

## Estado de cada endpoint

| Estado | Significado |
|---|---|
| **Vigente** | Consumido por el frontend o por alguna integración legítima. Forma parte del contrato público. |
| **Reservado-0.0.2** | Implementado y testeado, sin UI todavía. Se conserva para usar en la siguiente release. Documentado pero no anunciado. |
| **Retirado** | Existió en versiones de pre-release y se eliminó antes de 0.0.1 por no aportar valor o duplicar otra ruta. Ver final del documento. |

## Por controlador

### `AuthController` — `/auth/**`

| Método | Path | Estado |
|---|---|---|
| POST | `/auth/registro` | Vigente |
| POST | `/auth/login` | Vigente |
| POST | `/auth/refresh` | Vigente |
| DELETE | `/auth/refresh` | Vigente (logout) |
| POST | `/auth/recuperar-password` | Vigente |
| POST | `/auth/reset-password` | Vigente |

### `UsuarioController` — `/usuarios/**`

| Método | Path | Estado |
|---|---|---|
| GET | `/usuarios/me` | Vigente |
| GET | `/usuarios/{id}` | Vigente |
| GET | `/usuarios/buscar` | Vigente |
| PUT | `/usuarios/{id}` | Vigente |
| PATCH | `/usuarios/{id}/password` | Vigente |
| DELETE | `/usuarios/{id}` | Vigente |

### `CompeticionController` — `/competiciones/**`

| Método | Path | Estado |
|---|---|---|
| GET | `/competiciones/publicas/simple` | Vigente |
| GET | `/competiciones/publicas/buscar` | Vigente |
| GET | `/competiciones/{id}` | Vigente (detalle) |
| GET | `/competiciones/{id}/simple` | Vigente |
| POST | `/competiciones` | Vigente |
| PUT | `/competiciones/{id}` | Vigente |
| DELETE | `/competiciones/{id}` | Vigente |
| GET | `/competiciones/{id}/equipos/detalle` | Vigente |
| GET | `/competiciones/{id}/jugadores` | Vigente |
| GET | `/competiciones/{id}/jugadores/buscar` | Reservado-0.0.2 (búsqueda dentro de competición) |
| GET | `/competiciones/{id}/usuarios` | Reservado-0.0.2 (gestión de roles ampliada) |
| DELETE | `/competiciones/{id}/usuarios/{usuarioId}` | Reservado-0.0.2 (gestión de roles ampliada) |
| POST | `/competiciones/{id}/temporada` | Reservado-0.0.2 (temporadas) |

### `EquipoController` — `/equipos/**`

| Método | Path | Estado |
|---|---|---|
| GET | `/equipos/{id}` | Vigente |
| POST | `/equipos` | Vigente |
| PUT | `/equipos/{id}` | Vigente |
| DELETE | `/equipos/{id}` | Vigente |
| GET | `/equipos/{id}/jugadores-detalle` | Vigente |
| POST | `/equipos/{id}/managers` | Reservado-0.0.2 (multi-manager) |

### `JugadorController` — `/jugadores/**`

| Método | Path | Estado |
|---|---|---|
| GET | `/jugadores/{id}` | Vigente |
| POST | `/jugadores` | Vigente |
| PUT | `/jugadores/{id}` | Vigente |
| DELETE | `/jugadores/{id}` | Vigente |
| GET | `/jugadores/buscar` | Vigente |

### `EventoController` — `/competiciones/{id}/eventos/**` y `/eventos/**`

| Método | Path | Estado |
|---|---|---|
| GET | `/competiciones/{id}/eventos/jornada/{jornada}/detalle` | Vigente |
| GET | `/competiciones/{id}/eventos/calendariodetalle` | Vigente |
| GET | `/competiciones/{id}/eventos/{eventoId}` | Vigente |
| POST | `/competiciones/{id}/eventos` | Vigente |
| PUT | `/competiciones/{id}/eventos/{eventoId}` | Vigente |
| DELETE | `/competiciones/{id}/eventos/{eventoId}` | Vigente |
| PATCH | `/competiciones/{id}/eventos/{eventoId}/resultado` | Vigente |
| GET | `/competiciones/{id}/eventos/{eventoId}/estadisticas` | Vigente |

### `EstadisticaController` — `/estadisticas/**`

| Método | Path | Estado |
|---|---|---|
| POST | `/estadisticas` | Vigente |
| PUT | `/estadisticas/{id}` | Vigente |
| DELETE | `/estadisticas/{id}` | Vigente |
| GET | `/estadisticas/jugador/{eventoId}/jugador/{jugadorId}` | Vigente *(a renombrar en 0.0.2)* |

### `ClasificacionController` — `/clasificaciones/**`

| Método | Path | Estado |
|---|---|---|
| GET | `/clasificaciones/competiciondetalle/{id}` | Vigente |
| GET | `/clasificaciones/competicionsimple/{id}` | Vigente |
| GET | `/clasificaciones/competiciondetalle/{id}/temporada/{temporada}` | Reservado-0.0.2 (histórico) |
| GET | `/clasificaciones/competicionsimple/{id}/temporada/{temporada}` | Reservado-0.0.2 (histórico) |

### `CalendarioController` — `/competiciones/{id}/calendario/**`

| Método | Path | Estado |
|---|---|---|
| POST | `/competiciones/{id}/calendario/generar` | Vigente |
| POST | `/competiciones/{id}/calendario/playoff` | Vigente |

### `InvitacionController` — `/invitaciones/**`

| Método | Path | Estado |
|---|---|---|
| GET | `/invitaciones` | Vigente |
| POST | `/invitaciones` | Vigente |
| POST | `/invitaciones/{id}/aceptar` | Vigente |
| POST | `/invitaciones/{id}/rechazar` | Vigente |
| DELETE | `/invitaciones/{id}` | Vigente |

### `SolicitudVinculacionController` — `/solicitudes-vinculacion/**`

| Método | Path | Estado |
|---|---|---|
| GET | `/solicitudes-vinculacion` | Vigente |
| POST | `/solicitudes-vinculacion` | Vigente |
| POST | `/solicitudes-vinculacion/{id}/aprobar` | Vigente |
| POST | `/solicitudes-vinculacion/{id}/rechazar` | Vigente |

### `NotificacionController` — `/notificaciones/**`

| Método | Path | Estado |
|---|---|---|
| GET | `/notificaciones` | Vigente |
| GET | `/notificaciones/stream` | Vigente (SSE) |
| PATCH | `/notificaciones/{id}/leer` | Vigente |
| DELETE | `/notificaciones/{id}` | Vigente |
| DELETE | `/notificaciones/leidas` | Vigente |

### `ConversacionController` y `MensajeController` — `/conversaciones/**`

| Método | Path | Estado |
|---|---|---|
| GET | `/conversaciones` | Vigente |
| GET | `/conversaciones/{id}/mensajes` | Vigente |
| POST | `/conversaciones/{usuarioId}/mensajes` | Vigente |
| PATCH | `/conversaciones/{id}/leer` | Vigente |

### `TicketController` — `/tickets/**`

| Método | Path | Estado |
|---|---|---|
| POST | `/tickets` | Vigente |
| GET | `/tickets/mis` | Vigente |
| GET | `/tickets` (admin) | Vigente |
| GET | `/tickets/{id}` | Vigente |
| GET | `/tickets/pendientes/count` | Vigente |
| PATCH | `/tickets/{id}/estado` | Vigente |
| DELETE | `/tickets/{id}` | Vigente |

### `ImagenController` — `/imagenes/**`

| Método | Path | Estado |
|---|---|---|
| POST | `/imagenes/upload` | Vigente |

### Catálogos administrativos

`DeporteController` (`/deportes/**`), `TipoEstadisticaController` (`/tipos-estadistica/**`), `LogController` (`/logs/**`) — todos sus métodos vigentes y consumidos sólo por usuarios con `esAdminSistema=true`.

## Endpoints retirados antes de 0.0.1

Identificados en la auditoría A4 (ver [`docs/60-auditorias/`](../60-auditorias/)) como variantes sin uso. Se eliminaron en P0.4 del plan pre-deploy:

| # | Endpoint | Razón |
|---|---|---|
| 1 | `GET /competiciones/{id}/equipos/simple` | Variante `/detalle` cubre el caso. |
| 2 | `GET /equipos/{id}/jugadores-simple` | Variante `/detalle` cubre el caso. |
| 3 | `GET /competiciones/{id}/eventos/jornada/{jornada}/simple` | Variante `/detalle` cubre el caso. |
| 4 | `GET /competiciones/{id}/eventos/calendariosimple` | Variante `/detalle` cubre el caso. |
| 5 | `GET /clasificaciones/competiciondetalle/{id}/equipo/{equipoId}` | Filtrable en cliente desde el listado. |
| 6 | `GET /clasificaciones/competicionsimple/{id}/equipo/{equipoId}` | Filtrable en cliente desde el listado. |

## Diferenciar `/simple` de `/detalle`

Por convención:

- **`/simple`** — devuelve `XxxSimpleDTO` con campos mínimos (id, nombre, escudo). Para listados.
- **`/detalle`** — devuelve `XxxDetalleDTO` con relaciones expandidas (equipos completos, jugadores, fechas). Para vistas individuales.

Cuando ambos existen y devuelven lo mismo, sólo se conserva el `/detalle` (por eso 4 de los retirados son variantes `/simple`).
