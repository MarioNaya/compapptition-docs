# Review Report — `tickets-soporte`

> **Producido por:** `code-reviewer`.
> **Consumido por:** usuario.
> **Path canónico:** `docs/specs/tickets-soporte/review.md`.
> **Documentos de referencia:** [`spec.md`](spec.md), [`implementation.md`](implementation.md).
> **Ejemplo curado** reconstruido a partir de D37.

---

## I. Veredicto

**APTO**

Todos los criterios de aceptación marcados ✓. Sin hallazgos 🔴. Tres hallazgos 🟡 documentados como deuda técnica para 0.0.2 y dos 🟢 sugerencias de mejora.

## II. Hallazgos por severidad

### 🔴 Críticos (bloquean el cierre)

Sin hallazgos 🔴.

### 🟡 Recomendados (no bloquean pero hay que abrir issue)

| ID | path:línea | Descripción | Por qué importa |
|---|---|---|---|
| W-1 | `TicketService.java:~80` | La transición `RESUELTO → EN_PROCESO` (reapertura) se loguea solo a nivel INFO sin auditoría rica. | Para 0.0.2 con triage/asignación se querrá saber quién reabrió y por qué. |
| W-2 | `EmailService.java:~150` | El email al admin no incluye el `id` del ticket en el subject, sólo el asunto del usuario. | Dificulta filtrado en el inbox del admin a futuro. |
| W-3 | `tickets-list.page.html` | Las dos bandas (Activos/Inactivos) no tienen contador propio en la cabecera. | Mejora menor de UX; signals computed lo permiten sin coste. |

### 🟢 Sugerencias (mejoras opcionales)

| ID | path:línea | Descripción |
|---|---|---|
| S-1 | `TicketRepository.java` | Considerar índice compuesto `(autor_id, creado_en DESC)` para acelerar `/mis` cuando un usuario tenga > 50 tickets. |
| S-2 | `ticket.service.ts` | El método `crear` podría devolver el `Ticket` completo en `Observable<Ticket>` (ya lo hace) y se aprovecha bien con `toSignal` en la página de lista. Documentar el patrón en el manual técnico. |

## III. Propuestas concretas

### W-1 (`TicketService.java:~80`) — Auditoría de reapertura

Añadir log estructurado con `userId` del admin y motivo (cuando exista en 0.0.2):

```java
log.info("ticket.reabierto id={} adminId={} motivo={}",
    ticket.getId(), admin.getId(), motivo);
```

Aceptable diferir hasta 0.0.2 cuando se introduzca el campo `motivo`.

### W-2 (`EmailService.java:~150`) — Subject con id

```java
String subject = String.format("[Ticket #%d] %s", ticket.getId(), ticket.getAsunto());
```

Cambio de una línea, mejora trazabilidad.

### W-3 (`tickets-list.page.html`) — Contadores en cabecera

```typescript
activosCount = computed(() => this.tickets().filter(t => ['ABIERTO','EN_PROCESO'].includes(t.estado)).length);
inactivosCount = computed(() => this.tickets().filter(t => ['RESUELTO','CERRADO'].includes(t.estado)).length);
```

```html
<h2>Activos ({{ activosCount() }})</h2>
<h2>Inactivos ({{ inactivosCount() }})</h2>
```

## IV. Criterios pendientes

Todos los 13 criterios marcados como cubiertos en `implementation.md`. Verificación manual cruzada:

- Criterio 5 (403 sin admin) verificado abriendo Postman con un usuario no admin → 403 confirmado.
- Criterio 8 (SSE) verificado dejando una pestaña abierta en `/app/tickets/{id}` y disparando un cambio de estado desde otra sesión admin → notificación visible sin refresh.
- Criterio 12 (botón sólo admin) verificado con un usuario JUGADOR navegando al detalle → botón ausente.

Ninguno requiere iteración.

## Resumen ejecutivo

Implementación sólida, aditiva, con tests verdes y RBAC correctamente aplicado en backend y reflejado en frontend. Los tres 🟡 son mejoras incrementales que pueden ir a backlog 0.0.2; ningún bloqueante. Recomendación: **APTO** para cerrar la feature y proceder con el commit en `<repo-codigo>/api` y `<repo-codigo>/front-web`.
