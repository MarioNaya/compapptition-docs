# Design Spec — `tickets-soporte`

> **Producido por:** `spring-architect` (DESIGNER) + `angular-architect` (full-stack).
> **Consumido por:** `spring-dev` y `angular-dev`.
> **Path canónico:** `docs/specs/tickets-soporte/spec.md`.
> **Ejemplo curado** reconstruido a partir de D37 (2026-05-02).

---

## 1. Contexto y motivación

Compapptition no tiene sistema in-app de soporte. Si un usuario encuentra un bug o duda, el único canal era un `mailto:` en el footer. El plan original era F1 del Bloque F → 0.0.2.

**Decisión D37:** adelantar el sistema in-app a 0.0.1. Permite cobertura desde día 1, trazabilidad de issues, y escalabilidad a triage / asignación en 0.0.2. El `mailto:` se mantiene como fallback sólo para usuarios sin sesión.

## 2. Patrón arquitectónico aplicado

**Backend** (capas estándar del proyecto):

- Entity `Ticket` + enum `EstadoTicket` (`ABIERTO`/`EN_PROCESO`/`RESUELTO`/`CERRADO`).
- DTOs `TicketSimpleDTO` (listados) + `TicketDetalleDTO` (vista individual).
- Requests `CrearTicketRequest`, `ActualizarEstadoTicketRequest`.
- Repository con filtros por estado, autor (mis tickets) y admin (todos).
- Service `TicketService` con: `crear` (+ notif email admin), `listarMis`, `listarTodos` (admin), `detalle`, `contarPendientes`, `actualizarEstado` (+ notif SSE al reportador), `eliminar`.
- Controller `TicketController` con `@PreAuthorize` mapeado a `ROLE_ADMIN_SISTEMA` en endpoints administrativos.
- Migration SQL para tabla `ticket`.

**Frontend** (3 páginas + service HTTP-thin + dropdown navbar):

- Service `TicketService` con métodos para cada endpoint.
- Página `TicketsListPage` (banda "Activos" + "Inactivos").
- Página `TicketNuevoPage` (form simple → POST).
- Página `TicketDetallePage` con control de acceso + botón "Cambiar estado" sólo para admin.
- Dropdown "Soporte" en navbar → `/app/tickets/nuevo`.

**Decisiones no triviales:**

- **Notificación email al admin** al crear ticket (alcance D38 splits emails: usa `app.support.admin-email`, default `no-reply@compapptition.com`).
- **Notificación SSE al reportador** al cambiar estado (no email, evita spam).
- El usuario reportador siempre es `Usuario` con sesión; sin tickets anónimos en 0.0.1.

## 3. Modelo de datos

### Entidad nueva: `Ticket`

| Campo | Tipo | Restricciones |
|---|---|---|
| `id` | `Long` | PK, auto-increment |
| `asunto` | `String(120)` | NOT NULL |
| `descripcion` | `String(2000)` | NOT NULL |
| `estado` | `EstadoTicket` | NOT NULL, default `ABIERTO` |
| `autor` | `Usuario` | FK NOT NULL |
| `creadoEn` | `Instant` | NOT NULL |
| `actualizadoEn` | `Instant` | NULL inicialmente |

### Enum `EstadoTicket`

`ABIERTO`, `EN_PROCESO`, `RESUELTO`, `CERRADO`.

Transiciones permitidas (validación en service):

```
ABIERTO → EN_PROCESO | CERRADO
EN_PROCESO → RESUELTO | CERRADO
RESUELTO → CERRADO | EN_PROCESO   (reapertura por admin)
CERRADO → (estado terminal)
```

### Migración SQL

`migration-006-ticket.sql` — `CREATE TABLE ticket (...)`. Dejar al implementer redactar el script crudo en el repo de código.

## 4. Contrato HTTP

| Método | Path | Body | Response | RBAC |
|---|---|---|---|---|
| POST | `/api/tickets` | `CrearTicketRequest` | 201 + `TicketDetalleDTO` | autenticado |
| GET | `/api/tickets/mis` | — | 200 + `List<TicketSimpleDTO>` | autenticado |
| GET | `/api/tickets` | — | 200 + `List<TicketSimpleDTO>` | `ROLE_ADMIN_SISTEMA` |
| GET | `/api/tickets/{id}` | — | 200 + `TicketDetalleDTO` | autor o admin |
| GET | `/api/tickets/pendientes/count` | — | 200 + `{count: number}` | `ROLE_ADMIN_SISTEMA` |
| PATCH | `/api/tickets/{id}/estado` | `ActualizarEstadoTicketRequest` | 200 + `TicketDetalleDTO` | `ROLE_ADMIN_SISTEMA` |
| DELETE | `/api/tickets/{id}` | — | 204 | autor o admin |

## 5. Validaciones

**Bean Validation:**

- `CrearTicketRequest`: `asunto` `@NotBlank @Size(min=5, max=120)`; `descripcion` `@NotBlank @Size(min=10, max=2000)`.
- `ActualizarEstadoTicketRequest`: `estado` `@NotNull` (enum).

**Reglas de negocio (en `TicketService`):**

- Sólo el autor o un `esAdminSistema=true` pueden ver el detalle.
- Sólo `esAdminSistema=true` puede cambiar estado.
- Validar transición de estado contra el grafo permitido (rechazar transiciones inválidas con `ConflictoEstadoException`).

**RBAC:** `@PreAuthorize` en endpoints admin con `hasRole('ADMIN_SISTEMA')` o equivalente.

## 6. Criterios de aceptación

1. Usuario autenticado puede crear un ticket vía `POST /api/tickets` con body válido y recibe 201 con `TicketDetalleDTO` de id no nulo y estado `ABIERTO`.
2. Al crear el ticket, se envía un email al `app.support.admin-email` con el asunto y un enlace al ticket.
3. Usuario autenticado puede listar **sus propios** tickets vía `GET /api/tickets/mis` y la respuesta no incluye tickets de otros usuarios.
4. Un admin (`esAdminSistema=true`) puede listar todos los tickets vía `GET /api/tickets`, ordenados por fecha de creación descendente.
5. Un usuario no admin que llame `GET /api/tickets` recibe 403.
6. Un admin puede cambiar el estado de un ticket vía `PATCH /api/tickets/{id}/estado` con body `{estado: "EN_PROCESO"}` y la respuesta refleja el nuevo estado y `actualizadoEn` no nulo.
7. Una transición de estado inválida (`CERRADO → ABIERTO`) responde 409 con código `CONFLICTO_ESTADO`.
8. Al cambiar el estado, el reportador recibe una notificación SSE (`ticket.actualizado`) sin esperar refresh manual.
9. Frontend: un usuario logueado ve el dropdown "Soporte" en el navbar con enlace a `/app/tickets/nuevo`.
10. Frontend: la página `/app/tickets/nuevo` valida campos en cliente antes de enviar; tras éxito navega a la lista mostrando un toast.
11. Frontend: la página `/app/tickets` muestra dos bandas (Activos: `ABIERTO`/`EN_PROCESO`; Inactivos: `RESUELTO`/`CERRADO`).
12. Frontend: la página `/app/tickets/{id}` esconde el botón "Cambiar estado" si el usuario no es admin del sistema.
13. Frontend: el dropdown "Soporte" muestra un badge con el `count` de pendientes para administradores; oculto para usuarios normales.

## 7. Tests requeridos

**Backend (JUnit + MockMvc):**

- `TicketServiceTest` — al menos un caso por método público + un caso de error por método.
- `TicketControllerTest` (`@WebMvcTest`) — uno por endpoint, cubriendo 201/200/403/409.
- `TicketRepositoryTest` (`@DataJpaTest`) — query de filtros (`mis`, `todos`, `pendientesCount`).

**Frontend:**

- `TicketService` (Tier 2): un test por método HTTP cubriendo URL+verbo+body.
- `TicketsListPage` (Tier 3): tests de filtrado por banda Activos/Inactivos y empty state.
- `TicketDetallePage` (Tier 3): test que verifique que el botón "Cambiar estado" sólo aparece para admin.

## 8. Riesgos y rollback

**Riesgos:**

- **Spam de tickets** — mitigado parcialmente por validación `min=5/min=10` y rate limit existente del proyecto.
- **Email del admin se cae** — el ticket se crea igual; sólo se pierde la notificación. Aceptable.
- **SSE no llega al reportador** — la notificación se persiste en `Notificacion`, próxima carga la verá.

**Rollback:**

- Es feature aditiva; revertir = drop tabla `ticket` + revert commit.
- Migration 006 se ejecutará en deploy beta; no impacta a 0.0.0.

## 9. Out of scope

- **Triage / asignación** a un admin concreto → 0.0.2.
- **Categorías** del ticket (bug / duda / mejora) → 0.0.2.
- **Adjuntos** (capturas) → 0.0.2.
- **Comentarios / hilo** dentro del ticket → 0.0.2.
- **Tickets anónimos** (sin sesión) → no planificado, el `mailto:` cubre ese caso.

---

## Notas para el implementer

**Ficheros canónicos a leer antes de empezar:**

- `<repo-codigo>/api/src/main/java/com/compapptition/api/service/InvitacionService.java` — patrón de service con notificación SSE.
- `<repo-codigo>/api/src/main/java/com/compapptition/api/service/EmailService.java` — patrón de envío email para extender con `enviarNotificacionAdminTicket`.
- `<repo-codigo>/api/src/main/java/com/compapptition/api/exception/GlobalExceptionHandler.java` — para asegurar que `ConflictoEstadoException` se traduce a 409.
- `<repo-codigo>/front-web/src/app/features/invitaciones/...` — patrón de feature análoga (página lista + página detalle + service HTTP-thin + integración con notification badge en navbar).

**Refactors implícitos:**

- Añadir `app.support.admin-email` a `application.properties` y `application-prod.properties`.
- Añadir entrada al menú navbar (modificar `navbar.component.ts/html`).

**Tests:** Tier 2 los escribe `angular-dev` directamente; Tier 3 (lista + detalle) puede invocar a `angular-tester` por las múltiples ramas de visibilidad.
