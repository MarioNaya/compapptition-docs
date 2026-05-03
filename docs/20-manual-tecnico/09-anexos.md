# 9. Anexos

## A. Diagrama ER

Diagrama Entidad-Relación completo en [`docs/70-diagramas/er-diagram.md`](../70-diagramas/er-diagram.md). Versión textual con cardinalidades, FK y claves únicas. Se mantiene como Markdown para que cualquier diff sea legible.

## B. Flujos lógicos

Documentados como secuencias en [`docs/70-diagramas/flujos-logica.md`](../70-diagramas/flujos-logica.md):

- **Registro + verificación + login.**
- **Recuperar password** (token email + reset).
- **Crear competición → invitar admins → invitar equipos.**
- **Vincular jugador real a usuario** (solicitud + aprobación del manager).
- **Cargar resultado de partido** (PATCH + recálculo de clasificación + notificación).
- **Mensajería 1-a-1** (creación implícita de conversación al primer mensaje).
- **Ciclo de un ticket de soporte** (alta → asignación → cambios de estado → cierre).
- **Reconexión de SSE** tras pérdida de red.

## C. Tokens de diseño

Catálogo de variables de diseño aplicado en Tailwind 4 + tokens propios: [`docs/70-diagramas/tokens-referencia.md`](../70-diagramas/tokens-referencia.md). Incluye paleta principal (naranja vivo `#ff7a1a` corporativo), gradientes, fondos radiales, espaciado, *type scale*, sombras, breakpoints.

## D. Códigos de error específicos del dominio

Excepciones traducidas a HTTP en `GlobalExceptionHandler` (`@RestControllerAdvice`):

| Excepción | Status | Body |
|---|---|---|
| `RecursoNoEncontradoException` | 404 | `{ codigo, mensaje, recurso }` |
| `OperacionNoPermitidaException` | 403 | `{ codigo, mensaje }` |
| `ConflictoEstadoException` | 409 | `{ codigo, mensaje, estadoActual, transicionPretendida }` |
| `ValidacionException` (negocio) | 422 | `{ codigo, errores: [{campo, mensaje}] }` |
| `MethodArgumentNotValidException` | 400 | `{ codigo: "VALIDACION", errores: […] }` |
| `BadCredentialsException` | 401 | `{ codigo: "CREDENCIALES" }` |
| `LockedException` | 423 | `{ codigo: "BLOQUEADO" }` + `Retry-After` |
| `RateLimitExceededException` | 429 | `{ codigo: "RATE_LIMIT" }` + `Retry-After` |

## E. Eventos SSE

| Evento | Cuándo se emite | Payload |
|---|---|---|
| `notificacion.nueva` | Cualquier notificación dirigida al usuario | `NotificacionDTO` |
| `notificacion.leida` | El usuario marca como leída desde otra sesión | `{ id }` |
| `mensaje.nuevo` | Nuevo mensaje en una conversación con el usuario | `MensajeSimpleDTO` |
| `partido.proximo` | Scheduler horario detecta partido en < 24h | `EventoSimpleDTO` |
| `ticket.actualizado` | Cambio de estado en ticket del usuario | `TicketDTO` |

## F. Convenciones de naming

| Patrón | Cuándo |
|---|---|
| `XxxDetalleDTO` | Vista individual con relaciones expandidas. |
| `XxxSimpleDTO` | Listados, sin relaciones expandidas. |
| `XxxCrearDTO` | Cuerpo de POST de creación. |
| `XxxActualizarDTO` | Cuerpo de PUT/PATCH de actualización. |
| `XxxFiltroDTO` | Parámetros de búsqueda en GET con muchos filtros. |
| `XxxRepository` | Spring Data JPA repository. |
| `XxxService` (interfaz) + `XxxServiceImpl` | Cuando hay implementaciones alternativas; en otro caso, sólo `XxxService` clase. |
| `XxxMapper` | MapStruct. |
| `XxxFilter`, `XxxInterceptor` | Filtros y handlers de Spring. |

## G. Locale, formato y zona horaria

- Backend: UTC en BD y serialización (`Instant`, `OffsetDateTime`).
- Frontend: `LOCALE_ID = 'es'`, fechas presentadas en `Europe/Madrid` con `date-fns`.
- Fechas en JSON: ISO 8601 con offset (`2026-05-15T10:30:00Z`).

## H. Glosario rápido

- **Bandeja** — vista del usuario con sus notificaciones e invitaciones pendientes.
- **Competición** — agrupación de equipos en formato liga, copa o mixto.
- **Manager** — usuario que gestiona un equipo (crea jugadores, acepta invitaciones).
- **Vinculación** — emparejamiento entre `Usuario` registrado y `Jugador` físico ya existente.
- **Refresh single-flight** — patrón cliente para evitar tormentas de `/auth/refresh` cuando varias peticiones expiran a la vez.
- **Magic bytes** — primeros bytes de un fichero que identifican su tipo real, independientemente de la extensión declarada.

## I. Lista de auditorías

Versión saneada en [`docs/60-auditorias/`](../60-auditorias/). Cuatro originales (arquitectura back/front, seguridad back/front) y seis re-auditorías post-sprint.
