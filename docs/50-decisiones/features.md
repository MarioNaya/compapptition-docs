# Decisiones de producto

Decisiones que afectan al **alcance funcional** de Compapptition: qué entra, qué se posterga, qué se hace de forma inesperada.

## D17 (2026-04-22) — Adopción del prototipo *Claude Design* + arquitectura desacoplada Angular

Se adopta como referente visual el prototipo HTML coherente generado con Claude Design (paleta naranja `#ff7a1a` base, fondo `#0a0808`, tipografía Barlow Condensed + Inter + JetBrains Mono).

**Stack frontend confirmado:** Angular 21.2, TypeScript 5.9, Tailwind 4.2 + DaisyUI, signals + RxJS para HTTP. **Sin NgRx**: signals son suficientes para la escala del proyecto.

**Arquitectura de servicios:** un *service* por *controller* del backend (patrón desacoplado), evita la duplicación que la auditoría D16 había detectado entre `core/services/` y `features/*/services/`.

**Plan F0–F10:** F0 base de tokens y utilidades, F1 *shared UI*, F2–F9 layout / auth / páginas principales, F10 tests + pulido. 23 días disponibles, ~15 efectivos, ~30% de margen.

**Alternativas descartadas:** seguir con CoreUI (D14/D15, descartadas por D16); usar NgRx (over-engineering); mantener dos repos sincronizados (D20 lo formaliza después).

## D18 (2026-04-23) — F9 ampliado

Extensión del Sprint F9 (originalmente "pulido") a un bloque completo de re-arquitectura UX y nuevas features:

1. **Landing pública** en `/` con hero + features + CTA.
2. **Shell reestructurado** con rutas `/`, `/auth/*`, `/app/*`. Navbar con *hamburger* responsive (≤768), botón **+** global (dropdown crear competición/equipo), bell, mail, avatar.
3. **Dashboard enriquecido** con *calendar-strip* horizontal, widgets (mis competiciones, mis equipos, invitaciones, stats personales, gestiones pendientes), onboarding para usuarios nuevos.
4. **Bracket playoff SVG** custom, tab "Cuadro" en competiciones con formato `PLAYOFF`/`GRUPOS_PLAYOFF`/`LIGA_PLAYOFF`.
5. **Mensajería 1-a-1** asíncrona: entidades `Conversacion` + `Mensaje`, cuatro endpoints, inbox + conversación frontend, *polling* 30 s. Sin adjuntos ni grupos.
6. **Notificaciones SSE**: entidad `Notificacion`, endpoint `/notificaciones/stream`, cinco *triggers* (invitación, equipo aceptado, resultado, mensaje, competición activada). Frontend: campana con *badge* + panel *dropdown* + *toast.info* al vuelo.
7. **Pulido global**: *responsive mobile-first*, cinco *empty-states* pendientes, catálogo de *toasts*, 40 endpoints pendientes de cablear, página 404, *refresh token UX*, accesibilidad WCAG AA, *performance budget* < 400 KB *entry bundle*.

**Alternativas descartadas:** MVP conservador sin notifs/mensajes (producto plano); polling en lugar de SSE (menos demo-able); mensajería con realtime/grupos (riesgo alto, ganancia baja); *sidebar* en lugar de topbar + **+** global (rompe el prototipo).

## D19 (2026-04-23) — Imágenes como URL en Cloudinary

Las imágenes del dominio (escudos de equipo, fotos de jugador, iconos de deporte, foto de usuario) pasan de `byte[]` BLOB en BD a **URL** (String, hasta 512 caracteres) hospedada en **Cloudinary** (tier gratuito + CDN + transformaciones por URL params).

**Renombres:**

- `Equipo.escudo: byte[]` → `Equipo.escudoUrl: String`.
- `Jugador.foto: byte[]` → `Jugador.fotoUrl: String`.
- `Deporte.icono` (BLOB) → `Deporte.iconoUrl: String`.
- DTOs (`EventoEquipoDTO.escudo` → `escudoUrl`, etc.) y *mappers* limpiados de `default String map(byte[])`.

**Razones:** payload (×1.33 con Base64 en JSON), *caché* CDN, transformaciones por URL (`w_64,h_64,c_fill`), *backups* livianos. Cloudinary ofrece tier gratuito con CDN global, alternativa a S3 + CloudFront sin la curva de aprendizaje.

## D21 (2026-04-27) — Módulo de incorporación de jugadores a equipos

Sustituye una búsqueda global anterior que exponía información sensible. Nuevo módulo:

- **Scope por equipo**: las acciones se acoplan al equipo concreto, autorización vía RBAC.
- **Dos vías**: crear "fantasma" (jugador sin usuario vinculado) + invitar email/username.
- **Solicitud de vinculación**: `SolicitudVinculacionJugador` con doble validación (`PENDIENTE_USUARIO` o `PENDIENTE_ADMIN` según quién inicie).
- **Bandeja**: ruta `/app/players/vinculaciones` con dos secciones + notificaciones SSE.

**Bugfixes incluidos:** clasificación (crear filas, normalizar temporada nula), doble inscripción (queries de conflicto), baja jugador (UI de confirmación).

## D22 (2026-05-01) — Equipos públicos / privados

Eliminada la distinción `GESTIONADO` / `ESTANDAR` (ambos comportamientos eran idénticos en la práctica). Sustituida por:

- **`PUBLICA`** — el equipo se busca en el formulario de inscripción (`GET /equipos?soloPublicos=true`).
- **`PRIVADA`** — solo se accede vía **código de invitación** único de 8 caracteres, alfabeto sin `0/O/1/I/L`.

`RbacService.puedeCrearJugadorEnEquipo` simplificado a `puedeGestionarPlantilla`. *Migration* aplicada (DROP `tipo`, limpieza de tres BLOBs huérfanos pre-D19).

## D23 (2026-05-01) — Endpoint dashboard `/mis-competiciones/por-rol`

Antes, el dashboard mostraba lista vacía a jugadores porque `findByUsuarioParticipante` (vía `UsuarioRolCompeticion`) no cubría el flujo `JUGADOR` (que va por `Competicion → Equipo → EquipoJugador → Jugador`).

**Solución:** nuevo endpoint que devuelve un DTO con cuatro listas separadas: `admin_competicion`, `manager_equipo`, `arbitro`, `jugador`. El query `JUGADOR` baja por la cadena correcta. Calendario y estadísticas usan la unión deduplicada para evitar duplicar eventos en usuarios con varios roles en la misma competición.

## D25 (2026-05-01) — Tour tutorial guiado nativo

Implementación de tour onboarding **sin librería externa** (no `intro.js`, no `shepherd.js`). En su lugar, `TourService` + `TourOverlayComponent` propios (*spotlight* + *tooltip* flotante).

**Razones:** scope reducido (cuatro pasos en 0.0.1), control total del *look*, sin dependencias, fácil de extender. Una librería externa traía demasiado *overhead* para el alcance previsto.

## D36 (2026-05-02) — Notificación de partido C híbrida (auto + manual)

Recordatorio de partido a los jugadores antes del *kick-off*. Implementación dual:

- **Automática:** *scheduler* cada hora; ventana `[now+23h, now+25h]`; idempotencia vía `Evento.notificadoPartido` flag.
- **Manual:** endpoint `POST /competiciones/{id}/eventos/{eventoId}/notificar-jugadores` con `@PreAuthorize isAdminCompeticion` y `forzar=true` para cambios de fecha/lugar.

Plantillas HTML alineadas con `_tokens.scss` (`#ff7a1a`). SPF/DKIM diferido a *deploy*.

## D37 (2026-05-02) — Tickets de soporte adelantados a 0.0.1

Originalmente, los tickets in-app eran F1 del Bloque F → 0.0.2 (con *mailto fallback* en 0.0.1). **Decisión:** implementar in-app desde el principio.

- **Backend:** `Ticket` + enum `EstadoTicket` (`ABIERTO`/`EN_PROCESO`/`RESUELTO`/`CERRADO`); DTOs simple/detalle, request de creación, request de cambio de estado; repository con filtros; service (crear + email admin, listar mis/todos, detalle, contar pendientes, actualizar estado + notif SSE, eliminar); controller con `@PreAuthorize ROLE_ADMIN_SISTEMA` en endpoints admin.
- **Frontend:** *service* + tres páginas (lista, nuevo, detalle) + dropdown navbar "Soporte".

**Beneficio:** cobertura de soporte y rastreo de issues desde día 1, escalabilidad a *triage* + asignación en 0.0.2. *Mailto fallback* sigue vivo para usuarios sin sesión.

## D38 (2026-05-02) — Split de emails legal vs operativa

Separación de cuentas de correo según responsabilidad:

- **`contacto@marionaya.com`** — LSSI/responsable RGPD, derecho ARCO, notificaciones legales.
- **`no-reply@compapptition.com`** — soporte funcional, dudas de uso, reporte de bugs.

Centralizado en `core/config/contact.ts` (constantes `LEGAL_CONTACT_EMAIL` / `OPERATIONAL_CONTACT_EMAIL`). Aplicado a *footer*, manual HTML, página de Términos. Cambiar el destino sólo requiere editar el fichero de configuración: ni BD ni lógica afectadas.

## D40 (2026-05-03) — Sprint 6 ampliado (cierre técnico de 0.0.1)

Se documenta como "decisión de producto" porque marca el alcance final de pruebas y manual técnico antes de release. Detalle en [`sprints.md`](sprints.md) y cifras en [`STATUS.md`](../../STATUS.md).

---

## Lo que **no** entra en 0.0.1

Decisiones implícitas de exclusión, agrupadas para referencia:

- App móvil nativa (Ionic 8) — diseñada, sin implementar.
- Pasarela de pago para inscripciones de equipos.
- Búsqueda histórica con filtro de temporada en clasificación (los endpoints existen, sin UI).
- Estadísticas avanzadas y exportación CSV/Excel.
- Integración con calendarios externos (Google Calendar, iCal).
- Federación con organizaciones deportivas reales.
- Multi-manager por equipo (endpoint reservado).
- Mensajería con grupos o adjuntos.
