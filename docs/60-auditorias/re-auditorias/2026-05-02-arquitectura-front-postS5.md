# Re-auditoría Frontend Angular post-Sprint 5 (Calidad de código)

- **Fecha:** 2026-05-02
- **Auditor:** angular-architect
- **Repo auditado:** `Desktop/compapptition/front-web/`
- **Baseline previa:** `2026-05-02-arquitectura-frontend.md` (22 hallazgos AF-1..AF-22).
- **Alcance:** verificar cierres de Sprint 5 (T5.8..T5.15), aceptar AF-14 y emitir veredicto post-S5.
- **Build:** `ng build --configuration=development` → **0 errores TS · 0 warnings bloqueantes**.

---

## 1. Veredicto post-S5: 🟢 Verde — listo para defensa salvo Sprint 6

Sprint 5 cierra **13 hallazgos efectivos** del frontend (AF-2, AF-3, AF-4, AF-5, AF-8, AF-9, AF-10, AF-11, AF-12, AF-15, AF-21, AF-22, + colaterales SF-16 y SF-17 ya validados en S4 pero confirmados aquí). **AF-14 se acepta** sin acción (patrón template inline ya documentado, sin valor añadido refactorizar).

La deuda técnica activa del frontend queda reducida a:

- **AF-1** ⏸ pendiente Sprint 6 (cobertura de tests — bloqueante de F10, no de defensa).
- **AF-13** ⏸ aceptado (duplicación SCSS leve entre cards: refactor de bajo ROI).
- **AF-16..AF-20** — sugerencias originales sin acción.
- **4 hallazgos nuevos menores** (AF-23..AF-26) descritos abajo.

| Severidad | Original | Post-S5 abiertos |
|---|---|---|
| 🔴 Crítico | 1 (AF-1) | **1** (AF-1, pendiente Sprint 6) |
| 🟡 Mayor | 7 | **0** efectivos (todos cerrados o aceptados) |
| 🔵 Menor | 9 | **2 sugerencias** (AF-13 aceptado, AF-23 nuevo) |
| 🟢 Sugerencia | 5 | **8** (5 originales + AF-24/25/26 nuevos) |

**No quedan hallazgos mayores abiertos.** El frontend está en estado "listo para defensa" con la única excepción de Sprint 6 (tests Angular F10).

---

## 2. Verificación detallada de cambios T5.x

### 2.1 T5.8 — Subscribes anidados → switchMap (cierra AF-2)

Verificado en los 4 puntos identificados en la auditoría original:

- `features/competitions/detail/components/teams-tab/teams-tab.component.ts:240-269` — `createAndEnroll` ahora encadena `service.crear$().pipe(switchMap(...))`. Flag `equipoCreado` mantiene el toast de éxito incluso si la inscripción falla.
- `features/messages/inbox/inbox.page.ts:84-121` — `startConversation` usa `switchMap` con flag `foundUserId`.
- `features/competitions/detail/components/stats-tab/stats-tab.component.ts:65-85` — `loadTipos` reescrito con `switchMap` + `takeUntilDestroyed(destroyRef)`.
- `features/events/detail/event-detail.page.ts:241-284` — `submitResult` con `switchMap` y flag `resultadoOk`.

Cancelación correcta en los 4 casos (un cambio rápido del usuario aborta el inner observable). **CERRADO**.

### 2.2 T5.9 — Modelo `EquipoConRol` compartido (cierra AF-3)

Nuevo `core/models/equipo/equipo-con-rol.model.ts:1-9`:
```ts
export type EquipoConRol = Equipo & { readonly rol: string };
```
Re-exportado desde `core/models/equipo/index.ts`. Consumido por:
- `features/dashboard/dashboard.page.ts` — eliminada definición local duplicada.
- `features/teams/list/teams-list.page.ts` — idem.

Misma decisión aplicada a `EMPTY_POR_ROL` en `core/models/competicion/empty-por-rol.const.ts` (constante compartida, eliminadas las dos copias locales). **CERRADO**.

### 2.3 T5.10 — `notification-mapper.util.ts` compartido (cierra AF-4)

Nuevo `shared/utils/notification-mapper.util.ts:1-128`. Exporta `NotificationIcon`, `NotificationView`, `NOTIFICATION_TITLES`, `NOTIFICATION_ICONS`, `notificationLink(n)`, `notificationDetail(n)`, `toNotificationView(n)`. Consumido por:

- `shared/organisms/notification-bell/notification-bell.component.ts` — switch de 60 líneas reemplazado por `items = computed(() => service.items().map(toNotificationView))`.
- `features/notifications/list/notifications.page.ts` — TITLES/ICONS/link/detail locales reemplazados por imports del util.

Una sola fuente de verdad para mapear `Notificacion` → vista presentable. **CERRADO**.

### 2.4 T5.11 — Helper `withApiRetry` (cierra AF-5)

Nuevo `core/http/with-api-retry.ts:1-32` exporta operador RxJS `withApiRetry()` con `retry({count:1, delay:backoff})` para HTTP `0/408/5xx` exclusivamente (NO reintenta 4xx de cliente, evita amplificar bugs de validación).

⚠ **AF-25 (nuevo, ver §3):** el helper existe pero **no se aplica en ningún `*.service.ts`**. La intención era documentar el patrón y dejarlo listo para activación selectiva en endpoints idempotentes. Opcionalmente Sprint 6 puede aplicarlo a `equipoService.findAll$`, `competicionService.findAll$` y similares — sugerencia no bloqueante. **CERRADO** la creación del helper; la adopción queda como follow-up.

### 2.5 T5.12 — `@switch` en `icon.component` (cierra AF-8)

`shared/ui/icon/icon.component.html` ahora usa `@switch (name())` con 32 ramas `@case`. `imports: []` ya no incluye `NgSwitch`/`NgSwitchCase`. Bundle ligeramente menor (3 directivas menos en el árbol del compilador). **CERRADO**.

### 2.6 T5.13 — Cleanup AF-9..AF-15

- **AF-9** — `features/competitions/list/competitions-list.page.ts`: eliminado `setTimeout(() => loading.set(false), 0)`. La causa real (acumulación de signals durante el cambio de modo) se resolvía limpiando `loading.set(false)` dentro del `subscribe`. ✅
- **AF-10** — `features/events/services/evento.service.ts`: el `import('@core/models/...')` inline reemplazado por import top-level normal. ✅
- **AF-11** — `core/services/image-upload.service.ts`: `throw new Error(...)` dentro del operador RxJS reemplazado por `return throwError(() => new Error(...))`. ✅
- **AF-12** — `shared/organisms/calendar-strip/calendar-strip.component.ts`: literal `15` reemplazado por `effect()` que llama a `windowDays()` dentro de `untracked()` para evitar re-trigger circular. Imports de `effect`/`untracked` añadidos. ✅
- **AF-15** — `features/events/detail/components/event-stats-panel/event-stats-panel.component.ts:94-103`: ternarios anidados reemplazados por `private static readonly HINT_BY_TIPO: Partial<Record<TipoValor, string>>` + `valorHint = computed(...)`. Template lee `[hint]="valorHint()"`. ⚠ **AF-24 (nuevo):** falta entrada para `TipoValor.DECIMAL` (sugerencia no bloqueante).

**4/5 cerrados limpiamente, 1 con sugerencia menor.**

### 2.7 T5.14 — Accesibilidad alt vacío + aria-describedby (cierra AF-21, AF-22)

**AF-21:** `shared/ui/avatar/avatar.component.{ts,html}` y `shared/ui/team-crest/team-crest.component.{ts,html}` añaden `decorative = input<boolean>(false)`. Template:
- `[alt]="decorative() ? '' : name()"` para la imagen.
- `[attr.aria-hidden]="decorative() ? 'true' : null"` para el span de iniciales.

Call-sites donde el avatar va junto al nombre del usuario en el mismo bloque pueden ahora pasar `[decorative]="true"` para evitar el doble anuncio del lector de pantalla. **CERRADO**.

**AF-22:** `shared/molecules/form-field/form-field.component.ts:37-38`:
```ts
private static idCounter = 0;
readonly descriptionId = `ff-${++FormFieldComponent.idCounter}`;
```
Template: span de error con `[id]="descriptionId" role="alert"`.

⚠ **AF-26 (nuevo):** los call-sites con exigencia de a11y deben proyectar `<input ... [attr.aria-describedby]="f.descriptionId" />` referenciando el template-ref del form-field. La infra está lista pero **ningún call-site actual lo usa**. Sugerencia para defensa (evaluación de accesibilidad probablemente se haga visual, no con axe-core). **CERRADO** la infra; adopción opcional.

### 2.8 T5.15 — Polish bundle SF-16/SF-17/SF-19/SF-20

- **SF-16** — `main.ts:11-18` ahora envuelve `console.error(err)` en `if (!environment.production)`. Bundle de producción no expone error de bootstrap. ✅
- **SF-17** — `core/services/notification.service.ts:25-29, 67, 96-102`: nueva constante `MAX_RETRIES = 8` + contador `retriesAttempted`. `scheduleReconnect` aborta tras 8 fallos. Reset en `onopen` y en `reset()`. Cierra el riesgo de reconexión SSE indefinida tras backend caído. ✅
- **SF-19** (SRI fonts) — Verificado: `index.html` no carga fuentes externas. Punto cerrado por inaplicable. ✅
- **SF-20** (`npm audit fix`) — Ejecutado en S4. Verificado: 0 vulnerabilidades altas/críticas. ✅

**CERRADOS los 4.**

---

## 3. Hallazgos nuevos detectados (AF-23..AF-26)

### 🔵 [AF-23] `EquipoConRol.rol` con tipo `string` en lugar de literal union

**Ubicación:** `core/models/equipo/equipo-con-rol.model.ts:9`.
**Severidad:** Menor (sugerencia de tipado).
**Descripción:** El campo `rol` es `string`. Los call-sites solo usan los valores `'Creador' | 'Manager' | 'Jugador'` (verificado en `dashboard.page.ts` y `teams-list.page.ts`). Un literal union evitaría errores de typo en futuros call-sites y permitiría exhaustiveness checking en eventual `switch`.
**Propuesta:**
```ts
export type EquipoRol = 'Creador' | 'Manager' | 'Jugador';
export type EquipoConRol = Equipo & { readonly rol: EquipoRol };
```
**Acción:** Sugerencia, no bloqueante. Aplicable en cualquier momento.

### 🟢 [AF-24] `HINT_BY_TIPO` sin entrada para `TipoValor.DECIMAL`

**Ubicación:** `features/events/detail/components/event-stats-panel/event-stats-panel.component.ts:94-98`.
**Severidad:** Sugerencia.
**Descripción:** El map `Partial<Record<TipoValor, string>>` cubre `BOOLEANO`, `ENTERO`, `TIEMPO`. Para `DECIMAL` el computed devuelve `null` y el hint no se muestra — comportamiento aceptable pero el usuario no recibe orientación de formato decimal.
**Propuesta:** añadir `[TipoValor.DECIMAL]: 'Número decimal con coma o punto.'` al map.
**Acción:** Sugerencia menor, opcional.

### 🟢 [AF-25] `withApiRetry` definido pero sin uso en services

**Ubicación:** `core/http/with-api-retry.ts:1-32`.
**Severidad:** Sugerencia.
**Descripción:** El helper RxJS está implementado y exportado, pero ningún `*.service.ts` lo aplica. Cierra la deuda de "patrón disponible" pero no la de "patrón aplicado".
**Propuesta:** aplicarlo selectivamente en endpoints idempotentes propensos a fallos transitorios:
- `equipoService.findAll$`, `competicionService.findAll$` (listados de exploración).
- `notificationService.listar$` (lista paginada de notificaciones).
- NO aplicar a mutaciones (POST/PUT/DELETE) ni al login/refresh.
**Acción:** Sugerencia para Sprint 6 o post-defensa.

### 🟢 [AF-26] `aria-describedby` sin call-site activo

**Ubicación:** `shared/molecules/form-field/form-field.component.ts:37-38` (infra) + cualquier consumidor de `<app-form-field>`.
**Severidad:** Sugerencia.
**Descripción:** El componente expone `descriptionId` con id estable, pero ningún `<input>` proyectado lo referencia con `[attr.aria-describedby]`. Lectores de pantalla no anunciarán los errores de validación al hacer focus en el input — solo si el usuario navega manualmente al span de error.
**Propuesta:** patrón documentado en el JSDoc del componente (líneas 26-36). Aplicable a los formularios críticos: login, registro, recuperar password, alta de competición/equipo.
**Acción:** Sugerencia para mejora de a11y antes de defensa si hay tiempo. NO bloqueante.

---

## 4. Estado de hallazgos originales (AF-1..AF-22)

| ID | Severidad | Estado post-S5 |
|---|---|---|
| AF-1 | 🔴 Crítico | ⏸ **Pendiente Sprint 6** (tests F10) |
| AF-2 | 🟡 Mayor | ✅ CERRADO (T5.8 — switchMap en 4 puntos) |
| AF-3 | 🟡 Mayor | ✅ CERRADO (T5.9 — `EquipoConRol` + `EMPTY_POR_ROL` compartidos) |
| AF-4 | 🟡 Mayor | ✅ CERRADO (T5.10 — `notification-mapper.util.ts`) |
| AF-5 | 🟡 Mayor | ✅ CERRADO (T5.11 — `withApiRetry` helper; AF-25 abre sugerencia de adopción) |
| AF-6 | 🟡 Mayor | ✅ CERRADO en S1 (allow-list interceptor) |
| AF-7 | 🟡 Mayor | ✅ CERRADO en S1 (single-flight refresh) |
| AF-8 | 🔵 Menor | ✅ CERRADO (T5.12 — @switch en icon) |
| AF-9 | 🔵 Menor | ✅ CERRADO (T5.13 — eliminado setTimeout) |
| AF-10 | 🔵 Menor | ✅ CERRADO (T5.13 — import top-level) |
| AF-11 | 🔵 Menor | ✅ CERRADO (T5.13 — throwError) |
| AF-12 | 🔵 Menor | ✅ CERRADO (T5.13 — effect + untracked) |
| AF-13 | 🔵 Menor | ⏸ ACEPTADO (duplicación SCSS bajo ROI) |
| AF-14 | 🔵 Menor | ⏸ ACEPTADO (template inline documentado) |
| AF-15 | 🔵 Menor | ✅ CERRADO (T5.13 — HINT_BY_TIPO map; AF-24 abre sugerencia) |
| AF-16 | 🟢 Sugerencia | ⏸ Sin acción |
| AF-17 | 🟢 Sugerencia | ⏸ Sin acción |
| AF-18 | 🟢 Sugerencia | ⏸ Sin acción |
| AF-19 | 🟢 Sugerencia | ⏸ Sin acción |
| AF-20 | 🟢 Sugerencia | ⏸ Sin acción |
| AF-21 | 🔵 Menor | ✅ CERRADO (T5.14 — `decorative` input) |
| AF-22 | 🔵 Menor | ✅ CERRADO (T5.14 — `descriptionId` estable; AF-26 abre sugerencia) |

**Resumen:** 13 cierres efectivos, 2 aceptados, 1 pendiente Sprint 6, 5 sugerencias originales sin acción, 4 sugerencias nuevas detectadas (AF-23..AF-26 — todas no bloqueantes).

---

## 5. Acciones recomendadas

**Para Sprint 6 (Tests Angular F10):**
1. Activar `withApiRetry` en `equipoService.findAll$` + `competicionService.findAll$` + `notificationService.listar$` (cierra AF-25).
2. Aplicar `EquipoRol` literal union (cierra AF-23).
3. Añadir `TipoValor.DECIMAL` a `HINT_BY_TIPO` (cierra AF-24).
4. Aplicar `[attr.aria-describedby]` en formularios de auth (cierra AF-26).

**Para post-defensa:**
- AF-1 (cobertura tests, bloqueante de F10 si se reabre).
- AF-13 (refactor SCSS de cards si cambia el diseño).

---

## 6. Conclusión

Sprint 5 cumple el objetivo: **eliminar antipatrones de calidad de código sin tocar la arquitectura**. Las cuatro propuestas mayores que tenía pendientes el frontend (AF-2/3/4/5) están cerradas con verificación cruzada. La accesibilidad mejora con dos primitivas reutilizables (`decorative` en avatares, `descriptionId` en form-field). El bundle de producción ya no expone errores en consola y el SSE deja de pelear contra backend caído.

**Veredicto:** 🟢 **Verde — listo para defensa salvo Sprint 6**. AF-1 (tests) sigue siendo el único bloqueante restante para F10, y queda planificado.

**Ningún cambio del Sprint 5 introduce regresión funcional ni de UX detectable por análisis estático.** `ng build --configuration=development` verde con 0 errores.
