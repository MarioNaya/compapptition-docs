# Cierres de Sprint

El proyecto se organizó en sprints temáticos (no de calendario). Cada sprint cierra con una decisión `D##` que documenta qué se hizo, qué se cerró del *backlog* de auditoría y qué se difirió.

## Sprint 0 — RBAC bloqueantes (D29, 2026-05-02)

**Objetivo:** asegurar que el identificador del usuario operador no entra por *query params* sino siempre desde el JWT autenticado.

**Acciones cerradas:**

- Eliminados `?usuarioId=`, `?solicitanteId=`, `?id=` en endpoints de auto-consulta y mutación (Equipo, Competición, Invitación).
- `@PreAuthorize` con `RbacService.*` en `UsuarioController`, `EquipoController.{actualizar,eliminar,asignarManager}`, `JugadorController.actualizar`, `CalendarioController`, `InvitacionController.competicion`.
- Revocación de *refresh tokens* al cambiar password.
- Enmascarado de `codigoInvitacion` en `/equipos/{id}/detalle` salvo creador/manager/admin.
- Ocultación de `esAdminSistema` salvo a `/usuarios/me`, propio usuario o admin.
- Nuevo endpoint `GET /usuarios/me`.

**Hallazgos cerrados:** S-1, S-3, S-4, S-5, S-6, S-7, S-12, S-13, S-15, S-16, S-29, A-2, A-6, A-15.

## Sprint 1 — Auth hardening atómico (D30, 2026-05-02)

**Objetivo:** mover el modelo de auth a un patrón *cookie HttpOnly* + *single-flight refresh*, eliminando *localStorage* del *refresh token*.

**Acciones cerradas:**

- *Refresh cookie* `HttpOnly + Secure + SameSite=Strict + Path=/auth`.
- Login revoca familia de *refresh tokens*.
- CORS configurable por perfil (lectura desde `app.cors.allowed-origins`).
- Frontend *cookie-only*: sin localStorage de refresh ni de user.
- *Single-flight refresh interceptor* con cola.
- *Allow-list* por `apiUrl` en *auth interceptor*.
- Hotfixes post-audit: cookie path a `/auth`, redacción de `refreshToken` del JSON body, validación `exp` en bootstrap, *guard* reentrante en `clearSession`.

**Hallazgos cerrados:** S-17, S-20, S-22 (parcial), S-26, SF-2, SF-4, SF-6, SF-10, AF-6, AF-7.

## Sprint 2 — Producción + secrets (D32, 2026-05-02)

**Objetivo:** dejar el perfil `prod` listo para despliegue.

**Acciones cerradas:**

- Nuevo `application-prod.properties`: `ddl-auto=validate`, *fail-fast* CORS, *logging* WARN, `format_sql=false`.
- *Devtools* excluidos del JAR ejecutable de prod (verificado por `jar tf`).
- Crash dumps JVM borrados del repo y añadidos a `.gitignore`.
- Hotfix S-34: `CorsConfig.@PostConstruct validateProductionOrigins` aborta el contexto si CORS prod incluye `localhost`.
- D31 cubrió la rotación de secrets (diferida al despliegue beta).

**Hallazgos cerrados:** S-9, S-10, S-21, S-30, S-22 (completo), S-34.

**Diferido:** Flyway (T2.5) — el script consolidado *ad hoc* es suficiente para 0.0.1.

## Sprint 3 — Performance / N+1 (D33, 2026-05-02)

**Objetivo:** atacar las consultas N+1 detectadas y tres *quick wins* de rendimiento.

**Acciones cerradas:**

- *Query EXISTS* en `SolicitudVinculacionJugadorRepository.findPendientesAdminParaUsuario` sustituye `findAll().stream().filter()`.
- `JOIN FETCH a deporte` en cinco queries de `CompeticionRepository`.
- Bandeja de mensajería en **tres queries fijas** (subquery `MAX(id)` + `GROUP BY count`); antes 1+2N.
- `@Formula numEquiposActivos` en `Competicion`.
- `existsByEquipoIdAndActivoTrue`/`existsByJugadorIdAndActivoTrue` sustituyen `getCompeticiones().isEmpty()`.
- `@Transactional(readOnly=true)` en `obtenerInscritosSimple/Detalle`.
- Eliminado `Evento.fechaEvento` redundante (script consolidado refleja el cambio).
- *Dead code* eliminado: `obtenerTodos*` (Equipo, Jugador, Usuario) sin consumers.

**Hallazgos cerrados:** A-3, A-7, A-8, A-9, A-10, A-11, A-12, A-14, A-21 + cierre parcial A-19 y A-15.

**Diferido:** A-4 (*cascade reduction* / soft-delete generalizado) post-defensa, por scope (cambio amplio + nuevo modelo `activo` + filtro a nivel servicio) y porque nadie hace `repo.deleteById` directo sobre raíces protegidas.

## Sprint 4 — Defense in depth (D34, 2026-05-02)

**Objetivo:** capas externas para reducir superficie de ataque.

**Acciones cerradas:**

- **Backend:** `RateLimitFilter` con Bucket4j (5–20 req/min según endpoint), *account lockout* (5 fallos en 15 min → 15 min bloqueo), *password complexity* (8+ caracteres + mayúscula + dígito), mensajes genéricos en `/auth/login`, *magic-bytes* + max 5 MB en uploads, headers Spring Security (HSTS 1y +subdomains, X-Frame-Options=DENY, X-Content-Type-Options=nosniff, Referrer-Policy, CSP base).
- **Frontend:** *meta CSP*, *meta referrer*, reset de servicios SSE al *clearSession*, sanitización de URL en *error interceptor*, limpieza de `?token=` tras leerlo, sync logout/login multi-tab, panel `_ui-gallery` solo en `!production`, *honeypot* en registro.

**Hotfix post-audit:** SF-24 (CSP `connect-src 'self'` rompía XHR del SPA al API en prod) → añadido `https://api.compapptition.com` y `http://localhost:8080` al `connect-src`.

**Aceptados/diferidos:** S-36 (X-Forwarded-For confiado — mitigado por reverse proxy), S-37 (`registro` revela existencia de username/email — diferido junto con S-27).

**Hallazgos cerrados:** S-8, S-11, S-14, S-23, S-25, S-31, S-32, S-33 + 8 frontend (T4.9..T4.17).

## Sprint 5 — Calidad de código (D35, 2026-05-02)

**Objetivo:** cierre de antipatrones detectados en auditorías de arquitectura, sin tocar god-services.

**Acciones cerradas:**

- **Backend:** `PlayoffBloqueoChecker` extraído (cierra A-5 duplicación). `GlobalExceptionHandler` con tres *handlers* nuevos: `MethodArgumentTypeMismatchException` (400), `HttpMessageNotReadableException` (400 JSON inválido), `DataIntegrityViolationException` (409 con `log.warn`). `orElseGet` en `EventoService`. Constructor `(String, Throwable)` en cuatro excepciones de dominio. *Cleanup* de typos y métodos sin uso.
- **Frontend:** `switchMap` en cuatro puntos de carga encadenada. Modelos compartidos (`EquipoConRol`, `EMPTY_POR_ROL`) movidos a `core/models/`. *Util* `notification-mapper.util.ts` (consumido por `notification-bell` y `notifications.page`). Helper `with-api-retry.ts`. `@switch` (control flow nuevo) en `icon.component.html` (32 ramas). *Cleanup* AF-9..AF-15: `setTimeout(0)`, `import` top-level, `throwError`, `effect`/`untracked` en `calendar-strip`. *A11y*: `decorative` input en `<app-avatar>` y `<app-team-crest>`. *Polish*: `console.error` guard en `main.ts`, `MAX_RETRIES = 8` en SSE.

**Diferidos:** T5.1 (refactor `EventoService` god-service, 913 LOC → `EventoQueryService` + `EventoCommandService` + `EventoMapperHelper`) y T5.2 (equivalente para `ClasificacionService`, 715 LOC) **post-defensa**. Razón: scope grande + riesgo de regresión > valor incremental para entrega TFG. Los antipatrones específicos ya quedaron cerrados aisladamente sin necesidad del refactor estructural.

## Sprint 6 — Tests + manual técnico (D40, 2026-05-03)

**Objetivo:** cobertura unitaria sólida, suite E2E real, manual técnico defendible.

**Acciones cerradas:**

- **Tier 1 unit (Karma + Jasmine):** `NotificationService` SSE+retry+dedupe, `MensajeriaService` (`unreadTotal` *computed*), `InvitacionService`, `ToastService` (cola+autodismiss `fakeAsync`), `ConfirmDialogService`, `TourService`, `ClickOutsideDirective`, `notification-mapper.util`, `dedupeEquipos` y `tieneEquiposVisibles` *utils* extraídos para test aislado, `playoff-bracket.layout` *computed*.
- **Tier 2 unit (HTTP-thin services):** specs cubriendo URL+verbo+path/query params en *competicion*, *equipo*, *evento*, *estadistica*, *calendario*, *clasificacion*, *jugador*, *solicitud-vinculacion*, *deporte*, *tipo-estadistica*, *log*, *image-upload*, *ticket*, *usuario*.
- **Tier 3 unit (componentes con lógica):** *cookie-banner*, *status-tag*, *search-bar*, *toast-host*, *confirm-dialog*, *form-field*, *page-header*, *empty-state*, *notch-card*, *team-pair*, *match-row*, *notification-bell*, *image-upload*.
- **Coverage threshold bloqueante** en `karma.conf.js` (`statements:80, branches:60, functions:78, lines:80`) con margen ~5pp sobre la cobertura real.
- **Stack E2E (Playwright + Mailpit + MySQL test):** `docker-compose.test.yml`, perfil `test` con `application-test.properties`, `TestOnlyController` con `@Profile("test") + check app.test-mode.enabled` doble defensa, `playwright.config.ts` con `webServer = ng serve` y `locale es-ES`, fixtures con clientes Mailpit y API.
- **Suite E2E:** 14 tests en 10 archivos, *happy paths* con resultado de negocio observable y sin mocks de aplicación. Incluye flujos extra pedidos: invitación a competición con tres roles distintos y vinculación user→jugador. Tres tests *skipped* pendientes de helpers de seed para 0.0.2.
- **Manual técnico:** sección consolidada apoyada en **Javadoc** (`maven-javadoc-plugin 3.10.1`) y **Compodoc** (`@compodoc/compodoc` en devDeps), versión publicada en este repo en [`docs/20-manual-tecnico/`](../20-manual-tecnico/).

Cifras finales en [`STATUS.md`](../../STATUS.md).
