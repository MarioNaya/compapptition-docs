# Implementation Report — `tickets-soporte`

> **Producido por:** `spring-dev` (backend) + `angular-dev` (frontend).
> **Consumido por:** `code-reviewer`.
> **Path canónico:** `docs/specs/tickets-soporte/implementation.md`.
> **Spec de referencia:** [`spec.md`](spec.md).
> **Ejemplo curado** reconstruido a partir de D37.

---

## A. Ficheros tocados

### Backend

| Path | Verbo | Notas |
|---|---|---|
| `<repo-codigo>/api/src/main/java/com/compapptition/api/entity/Ticket.java` | new | entity |
| `<repo-codigo>/api/src/main/java/com/compapptition/api/entity/EstadoTicket.java` | new | enum |
| `<repo-codigo>/api/src/main/java/com/compapptition/api/dto/TicketSimpleDTO.java` | new | listados |
| `<repo-codigo>/api/src/main/java/com/compapptition/api/dto/TicketDetalleDTO.java` | new | vista individual |
| `<repo-codigo>/api/src/main/java/com/compapptition/api/request/ticket/CrearTicketRequest.java` | new | input |
| `<repo-codigo>/api/src/main/java/com/compapptition/api/request/ticket/ActualizarEstadoTicketRequest.java` | new | input |
| `<repo-codigo>/api/src/main/java/com/compapptition/api/repository/TicketRepository.java` | new | queries por filtro |
| `<repo-codigo>/api/src/main/java/com/compapptition/api/mapper/TicketMapper.java` | new | MapStruct |
| `<repo-codigo>/api/src/main/java/com/compapptition/api/service/TicketService.java` | new | lógica de negocio |
| `<repo-codigo>/api/src/main/java/com/compapptition/api/controller/TicketController.java` | new | endpoints REST |
| `<repo-codigo>/api/src/main/java/com/compapptition/api/service/EmailService.java` | modified | + `enviarNotificacionAdminTicket` |
| `<repo-codigo>/api/src/main/resources/application.properties` | modified | + `app.support.admin-email` |
| `<repo-codigo>/api/src/main/resources/application-prod.properties` | modified | idem |
| `<repo-codigo>/api/migrations/006-ticket.sql` | new | migration |
| `<repo-codigo>/api/src/test/java/com/compapptition/api/mapper/TicketMapperTest.java` | new | 5 tests |
| `<repo-codigo>/api/src/test/java/com/compapptition/api/service/TicketServiceTest.java` | new | 15 tests |

### Frontend

| Path | Verbo | Notas |
|---|---|---|
| `<repo-codigo>/front-web/src/app/core/models/ticket/...` | new | interfaces TS |
| `<repo-codigo>/front-web/src/app/features/tickets/services/ticket.service.ts` | new | HTTP-thin |
| `<repo-codigo>/front-web/src/app/features/tickets/pages/tickets-list/...` | new | Tier 3 |
| `<repo-codigo>/front-web/src/app/features/tickets/pages/ticket-nuevo/...` | new | Tier 3 |
| `<repo-codigo>/front-web/src/app/features/tickets/pages/ticket-detalle/...` | new | Tier 3 |
| `<repo-codigo>/front-web/src/app/features/tickets/routes.ts` | new | rutas lazy |
| `<repo-codigo>/front-web/src/app/layout/navbar/navbar.component.{ts,html}` | modified | dropdown "Soporte" |
| `<repo-codigo>/front-web/src/app/features/tickets/services/ticket.service.spec.ts` | new | Tier 2 |
| (Tier 3 specs generados por `angular-tester`) | new | lista + detalle |

## B. Commit hash

```
12964a39 — feat: sistema de tickets de soporte adelantado a 0.0.1 (D37)
```

## C. Resultado de tests

| Suite | Resultado |
|---|---|
| `mvn test` | 199/199 ✅ (179 pre-D37 + 20 nuevos D37) |
| `npm run test:ci` | 199/199 ✅ |

Tests añadidos:

- `TicketMapperTest` — 5 tests (mapping ↔ DTO, null guards).
- `TicketServiceTest` — 15 tests (crear, listarMis, listarTodos, detalle con acceso, transiciones válidas, transiciones inválidas, eliminar, contarPendientes).
- `TicketRepositoryTest` con `@DataJpaTest` — query de filtros y count.
- `ticket.service.spec.ts` — un test por método HTTP cubriendo URL+verbo+body.

## D. Criterios de aceptación cubiertos

| # | Criterio | ✓/✗ | Cómo se verifica | Nota |
|---|---|:-:|---|---|
| 1 | POST /api/tickets crea ticket con id y estado ABIERTO | ✓ | `TicketServiceTest#crear_ok` + `TicketControllerTest#crear_201` | — |
| 2 | Email al admin al crear | ✓ | spy de `EmailService` en service test | depende de `app.support.admin-email` |
| 3 | GET /mis filtra por usuario | ✓ | `TicketRepositoryTest#findByAutor` + service test | — |
| 4 | GET /tickets admin ordena DESC | ✓ | `TicketRepositoryTest#findAllOrderByCreadoEnDesc` | — |
| 5 | GET /tickets sin admin → 403 | ✓ | `TicketControllerTest#listarTodos_sinAdmin_403` | RBAC con `@PreAuthorize` |
| 6 | PATCH /estado por admin actualiza | ✓ | `TicketServiceTest#actualizarEstado_ok` + controller test | `actualizadoEn` no nulo |
| 7 | Transición inválida → 409 | ✓ | `TicketServiceTest#actualizarEstado_transicionInvalida` | `ConflictoEstadoException` |
| 8 | SSE al reportador en cambio estado | ✓ | spy de `NotificacionService` en service test | — |
| 9 | Frontend: dropdown "Soporte" en navbar | ✓ | smoke manual + `navbar.component.spec.ts` | — |
| 10 | Frontend: nuevo ticket valida + navega | ✓ | Tier 3 spec generado por `angular-tester` | — |
| 11 | Frontend: lista con bandas | ✓ | Tier 3 spec con escenarios de cada estado | — |
| 12 | Frontend: botón "Cambiar estado" sólo admin | ✓ | Tier 3 spec con dos roles | — |
| 13 | Frontend: badge en dropdown sólo admin | ✓ | smoke manual; depende de `pendientes/count` | — |

Todos los criterios cubiertos ✓.

## E. Notas

- **Desviaciones del spec:** ninguna estructural. La transición `RESUELTO → EN_PROCESO` (reapertura) se aceptó tal como dice el spec; valoramos un audit log más rico (quién reabrió, cuándo) — fuera de scope, anotado para 0.0.2.
- **Dependencias añadidas:** ninguna nueva en `pom.xml` ni `package.json`.
- **Refactors colaterales:**
  - `EmailService` extendido con un método nuevo y plantilla HTML mínima reutilizando el template engine existente.
  - `navbar.component` ganó un computed signal para el badge `pendientesCount` que sólo se evalúa si `esAdminSistema`.
- **Bloqueadores:** ninguno.
- **Recordatorio para deploy beta:** aplicar `migration-006-ticket.sql` antes del primer arranque del JAR prod (perfil `prod` con `ddl-auto=validate`).
