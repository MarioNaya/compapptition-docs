# Auditoría Frontend Angular — 2026-05-02

## Veredicto

**🟢 Salud general: VERDE con matices.** El frontend está sustancialmente por encima de la media de TFGs: signals + zoneless + standalone componentes consistentes, OnPush en el 100% de componentes, `inject()` en lugar de constructor, **cero `: any` o `as any` en código de aplicación**, lazy loading en todos los features y shell con accesibilidad cuidada (aria-expanded/menu/menuitem). La deuda real se concentra en tres frentes: (1) **0 tests unitarios** (`*.spec.ts` ausentes, `skipTests:true` en angular.json) — bloqueante de F10, (2) **subscribes anidados en 3-4 puntos** que deberían ser `switchMap` y (3) **duplicación textual leve** entre dashboard / lista de competiciones / lista de equipos / notification-bell. No hay god components ni acoplamiento de capas; el reset arquitectónico de D16 + el plan F1 (D17) han funcionado.

## Resumen ejecutivo

- **Fecha:** 2026-05-02
- **Auditor:** angular-architect
- **Scope:** todo `Desktop/compapptition/front-web/src/app/` (158 archivos `.ts`, 74 `.html`, 0 specs). Comparativa con auditorías hermanas `2026-05-02-seguridad.md` (backend) y `2026-05-02-seguridad-front.md` (client-side).
- **Régimen de trabajo:** D20 — solo se toca el real.
- **No se modifica código.** Solo lectura + informe.

| Severidad | Cantidad |
|---|---|
| 🔴 Crítico | 1 |
| 🟡 Mayor | 7 |
| 🔵 Menor | 9 |
| 🟢 Sugerencia | 5 |
| **Total** | **22** |

**Top 3 hallazgos (por ROI):**
1. **AF-1** — 0 tests unitarios. Bloqueante de F10 y de defensa del TFG (la auditoría puede preguntar por cobertura).
2. **AF-7** — Refresh-token sin orquestación: el interceptor hace logout en cualquier 401 y la sesión expira sin aviso ni renovación silenciosa. Fricción UX significativa.
3. **AF-2** — Subscribes anidados en `teams-tab.createAndEnroll`, `inbox.startConversation`, `stats-tab.loadTipos`, `event-detail.submitResult`. Refactor a `switchMap` quita 4 callbacks y mejora cancelación.

---

## Hallazgos por categoría

### 1. Arquitectura

#### 🔴 [AF-1] Sin tests unitarios — `skipTests:true` global y `tsconfig.spec.json` sin .specs
**Ubicación:** `angular.json:13-37`, `tsconfig.spec.json`, búsqueda recursiva de `*.spec.ts` en `src/app/` → 0 ficheros.
**Categoría:** Arquitectura · Testing.
**Descripción:** El plan F10 declara tests como entrega final (D17). La auditoría confirma que el proyecto no tiene un solo test unitario. Además, `angular.json` tiene `skipTests:true` para component, service, guard, interceptor, pipe, directive y resolver — significa que la CLI **nunca** generará un spec. Esto se irrespeta cuando llegue F10: `ng test` no fallará, simplemente correrá 0 tests y dirá OK.
**Impacto:** Alto. El TFG se evalúa por completitud y rigor. No se podrá demostrar regression coverage en pipes, guards, interceptor de auth (con allow-list pendiente — ver `SF-N` de la auditoría hermana), ni en computed signals críticos como `dashboard.misEquipos` o `playoff-bracket.layout`.
**Propuesta:**
```json
// angular.json — quitar skipTests para los tipos críticos
"@schematics/angular:guard": { "skipTests": false },
"@schematics/angular:interceptor": { "skipTests": false },
"@schematics/angular:service": { "skipTests": false },
"@schematics/angular:pipe": { "skipTests": false }
```
Y crear al menos:
- `auth.guard.spec.ts`, `guest.guard.spec.ts`, `admin.guard.spec.ts` (3 escenarios cada uno: autenticado/no, admin/no, redirect).
- `error.interceptor.spec.ts` (401 → logout, 5xx → toast, error vacío → genérico).
- `auth.service.spec.ts` (parseRolesFromJwt con JWT con/sin claim, handleAuthResponse, isAdminCompeticion).
- `dashboard.page.spec.ts` (computed `isOnboarding`, `gestionesCount`, `compGroups`).

**Esfuerzo estimado:** L (1 jornada para alcanzar ~30% cobertura razonable; F10 lo prevé).
**Riesgo de regresión:** bajo — añadir tests no rompe runtime.

---

#### 🟡 [AF-2] Subscribes anidados — 4 ocurrencias deberían ser `switchMap`
**Ubicación:**
- `features/competitions/detail/components/teams-tab/teams-tab.component.ts:240-262` (`createAndEnroll`)
- `features/messages/inbox/inbox.page.ts:93-115` (`startConversation`)
- `features/competitions/detail/components/stats-tab/stats-tab.component.ts:68-82` (`loadTipos`)
- `features/events/detail/event-detail.page.ts:259-269` (`submitResult` → `findById$`)

**Categoría:** Antipatrones · Composición RxJS.
**Descripción:** Cuatro flujos hacen `service.A$().subscribe({ next: x => service.B$(x).subscribe({...}) })`. Esto:
- pierde la cancelación automática (si el componente se destruye entre A y B, B se sigue ejecutando),
- duplica el manejo de error,
- aumenta el "callback hell" innecesariamente (hay `switchMap` o `concatMap` disponibles).

**Impacto:** Medio. No hay memory leak grave porque las páginas son short-lived, pero hay **race conditions latentes**: si el usuario hace doble click en "Crear y enrolar equipo" puede crear 2 equipos y enrolar a uno solo — el segundo `subscribe` no se sincroniza con el primero.
**Propuesta:**
```ts
// teams-tab.createAndEnroll() — antes
this.service.create$({ nombre, publico: true }).subscribe({
  next: (equipo) => {
    this.service.inscribirEnCompeticion$(this.competicionId(), equipo.id, userId)
      .subscribe({ next: () => {...}, error: (err) => {...} });
  },
  error: (err) => {...},
});

// después
this.service.create$({ nombre, publico: true }).pipe(
  switchMap((equipo) =>
    this.service.inscribirEnCompeticion$(this.competicionId(), equipo.id, userId)
      .pipe(map(() => equipo)),
  ),
  takeUntilDestroyed(this.destroyRef),
).subscribe({
  next: (equipo) => {
    this.toast.success(`"${equipo.nombre}" creado e inscrito`);
    this.creating.set(false);
    this.showCreate.set(false);
    this.newTeamName.set('');
    this.load();
  },
  error: (err: ApiError) => {
    this.creating.set(false);
    this.toast.error(err.message ?? 'No se pudo crear o inscribir');
  },
});
```
Aplicar el mismo patrón a las otras tres ubicaciones.

**Esfuerzo estimado:** S (1-2 h).
**Riesgo de regresión:** medio — hay cambio semántico en el manejo de errores intermedios; tester o user-acceptance debe validar happy path + un error en cada paso.

---

#### 🟡 [AF-3] Duplicación de tipos y constantes entre páginas (`EquipoConRol`, `EMPTY_POR_ROL`, `TITLES`/`ICONS` de notificaciones)
**Ubicación:**
- `features/dashboard/dashboard.page.ts:30,41,154` ↔ `features/teams/list/teams-list.page.ts:19,58` (mismo `type EquipoConRol = Equipo & { rol: string }` + lógica `misEquipos` con merge prioritizado).
- `features/dashboard/dashboard.page.ts:41` ↔ `features/competitions/list/competitions-list.page.ts:36` (mismo `EMPTY_POR_ROL: MisCompeticionesPorRol`).
- `shared/organisms/notification-bell/notification-bell.component.ts:20-38` ↔ `features/notifications/list/notifications.page.ts:15-33` (mismos `TITLES` y `ICONS` por `TipoNotificacion`).

**Categoría:** Código limpio · DRY.
**Descripción:** La misma estructura de datos derivada se reescribe a mano en 2-3 sitios. Si mañana se añade un `RolCompeticion.CAPITAN`, hay que recordar tocar todos los lugares.
**Impacto:** Bajo a medio. No rompe nada, pero es deuda real en una codebase de 158 ficheros: cualquier cambio en el modelo de roles o tipos de notificación se olvida en uno de los puntos.
**Propuesta:** Mover a `core/models/equipo/equipo.helpers.ts` y `core/models/notificacion/notificacion.labels.ts`:
```ts
// core/models/equipo/equipo.helpers.ts
export type EquipoConRol = Equipo & { rol: 'Creador' | 'Manager' | 'Jugador' };

export function mergeMisEquipos(
  creados: readonly Equipo[],
  managers: readonly Equipo[],
  jugadores: readonly Equipo[],
): readonly EquipoConRol[] {
  const map = new Map<number, EquipoConRol>();
  for (const e of creados) map.set(e.id, { ...e, rol: 'Creador' });
  for (const e of managers) if (!map.has(e.id)) map.set(e.id, { ...e, rol: 'Manager' });
  for (const e of jugadores) if (!map.has(e.id)) map.set(e.id, { ...e, rol: 'Jugador' });
  return [...map.values()];
}

// core/models/notificacion/notificacion.labels.ts
export const NOTIF_TITLES: Record<TipoNotificacion, string> = { /* ... */ };
export const NOTIF_ICONS: Record<TipoNotificacion, IconName> = { /* ... */ };
```
**Esfuerzo estimado:** S (45 min).
**Riesgo de regresión:** bajo.

---

#### 🟡 [AF-4] Servicio `notification-bell` duplica el render-mapping con `notifications.page` (la "vista" de notificación)
**Ubicación:** `shared/organisms/notification-bell/notification-bell.component.ts:105-177` (función `toView`) y `features/notifications/list/notifications.page.ts:96-150` (`link()` + `detail()`).
**Categoría:** Arquitectura · Cohesión.
**Descripción:** Cada notificación tiene dos representaciones de UI (campana y página). Las funciones `link()` y `detail()` viven en página, mientras `toView()` vive en el componente bell, y producen casi la misma información a partir del `payload: Record<string, unknown>` del DTO. Si cambia un tipo de payload (p. ej. el backend pasa `equipoNombre` a `equipoLabel`) hay que tocar dos sitios.
**Impacto:** Medio. Es código que va a divergir.
**Propuesta:** Extraer a `core/services/notification.presenter.ts`:
```ts
@Injectable({ providedIn: 'root' })
export class NotificationPresenter {
  describe(n: Notificacion): { title: string; detail: string; icon: IconName; link: readonly unknown[] | null } {
    // un único switch sobre n.tipo
  }
}
```
Tanto la campana como la página pasan a ser dumb consumers.
**Esfuerzo estimado:** S-M.
**Riesgo de regresión:** bajo, hay que portar 7 casos del switch.

---

#### 🟡 [AF-5] HTTP layer sin retry, sin cancelación de listas obsoletas, sin paginación cliente unificada
**Ubicación:** `core/interceptors/error.interceptor.ts`, `core/http/pageable.ts`, todos los services.
**Categoría:** Arquitectura · HTTP layer.
**Descripción:** El `errorInterceptor` solo maneja 401 (logout) y normaliza el mensaje. No hay:
- **retry idempotente** para GET en caso de fallo de red (1 reintento + backoff bastaría),
- **cancelación de búsquedas obsoletas** (parcialmente cubierto por `debounceTime` + `switchMap` en `teams-tab` y `competitions-list`, pero ad-hoc),
- **modelo de paginación cliente unificado** (cada página reimplementa `prev/next/page/totalPages`: ver `notifications.page.ts:88-94`, `logs.page.ts:139-145`, `inbox` no pagina aún…).

**Impacto:** Medio. UX degradada en condiciones de red flaky; código repetitivo.
**Propuesta:** Añadir una pequeña base reutilizable:
```ts
// core/http/retry-network.ts
export const retryNetwork = () => retry({
  count: 1,
  delay: (err, i) => err.status === 0 ? timer(800 * (i + 1)) : throwError(() => err),
});

// usar en interceptor solo para método GET:
return next(req).pipe(
  req.method === 'GET' ? retryNetwork() : (s) => s,
  catchError(/*...*/),
);

// shared/state/paginated-list.ts — clase utilitaria con signals page/totalPages/loading + load(fn)
```
**Esfuerzo estimado:** M.
**Riesgo de regresión:** medio — el retry puede duplicar side effects en el backend si el handler escribe sin idempotencia. Limitarlo a GET evita ese riesgo.

---

#### 🟡 [AF-6] Auth interceptor sin allow-list — manda `Authorization` también a Cloudinary y similares
**Ubicación:** `core/interceptors/auth.interceptor.ts:5-19`. Cruza con **`SF-N`** (informe `2026-05-02-seguridad-front.md`).
**Categoría:** Arquitectura · Seguridad de capa HTTP.
**Descripción:** El interceptor adjunta el JWT a cualquier request HTTP del HttpClient. Hoy no hay request a un dominio externo desde HttpClient (las imágenes Cloudinary se cargan vía `<img src>`, no por HttpClient — D19), pero la regla "todo lo que pase por `HttpClient` lleva token" es frágil y **no escala** si mañana se añade una integración externa (FullCalendar API, mapas, OpenAI…).
**Impacto:** Bajo hoy, alto si se añade integración externa sin recordarlo.
**Propuesta:**
```ts
const API_HOSTS = new Set([new URL(environment.apiUrl).host]);

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  let host: string;
  try { host = new URL(req.url, window.location.origin).host; }
  catch { return next(req); }

  if (!API_HOSTS.has(host)) return next(req);

  const token = inject(AuthService).getToken();
  if (!token) return next(req);

  return next(req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }));
};
```
**Esfuerzo estimado:** S (15 min).
**Riesgo de regresión:** bajo si se mantiene el host del backend; cero impacto en comportamiento actual.

---

#### 🟡 [AF-7] Refresh token sin orquestación: 401 → logout directo
**Ubicación:** `core/interceptors/error.interceptor.ts:32-35`, `core/services/auth.service.ts:50-61`. Solo se llama `refreshToken()` manualmente desde 2 sitios (`features/invitations/inbox/invitations.page.ts:57`, `features/competitions/new/new-competition.page.ts:149`).
**Categoría:** Arquitectura · Auth UX.
**Descripción:** El `errorInterceptor` invoca `auth.logout()` y redirige a login en cualquier 401 que no venga de `/auth/`. Esto significa que un token expirado (caso normal) **siempre** echa al usuario, aunque tenga refresh-token válido. La llamada manual a `refreshToken()` en 2 vistas es un workaround puntual, no una solución.
**Impacto:** Alto en UX. Los usuarios verán "Tu sesión ha caducado" cada vez que el access-token expire (1h por defecto en JJWT), incluso navegando activamente.
**Propuesta:**
```ts
// error.interceptor.ts — orquestar refresh
return next(req).pipe(
  catchError((error: HttpErrorResponse) => {
    if (error.status === 401 && !req.url.includes('/auth/')) {
      // Si ya estamos refrescando, encolamos; si no, lanzamos refresh.
      return authService.refreshIfPossible$().pipe(
        switchMap(() => next(req.clone({
          setHeaders: { Authorization: `Bearer ${authService.getToken()}` }
        }))),
        catchError(() => {
          authService.logout();
          router.navigate(['/auth/login']);
          return throwError(() => /* normalizado */);
        }),
      );
    }
    /* ... resto igual ... */
  }),
);
```
Y en `AuthService` un `refreshIfPossible$()` con un `BehaviorSubject` que dedupe el refresh entre múltiples 401 simultáneos.
**Esfuerzo estimado:** M (2-3 h con tests del interceptor).
**Riesgo de regresión:** medio. El bug típico es loop infinito si el refresh devuelve 401 — la propuesta lo evita comprobando el endpoint origen.

---

### 2. Antipatrones / convenciones modernas

#### 🔵 [AF-8] `icon.component` sigue en `*ngSwitch/ngSwitchCase` — el único legacy de control flow
**Ubicación:** `shared/ui/icon/icon.component.html:10-134`, `icon.component.ts:2,41` (importa `NgSwitch`, `NgSwitchCase`).
**Categoría:** Convenciones modernas · Control flow.
**Descripción:** Es el único componente del proyecto que aún usa el control flow estructural antiguo. El resto de los 73 archivos usa `@if/@for/@switch` consistentemente. Este componente quedó así porque tiene 28 cases SVG y la migración no era trivial al inicio del F1.
**Impacto:** Bajo. Funciona idéntico, no degrada perf, pero rompe la regla "todo `@switch`" que se anuncia en CLAUDE.md.
**Propuesta:**
```html
<svg [attr.width]="size()" [attr.height]="size()" viewBox="0 0 24 24" fill="none"
     stroke="currentColor" [attr.stroke-width]="strokeWidth()"
     stroke-linecap="round" stroke-linejoin="round">
  @switch (name()) {
    @case ('bell') {
      <path d="M6 8a6 6 0 0 1 12 0c0 7 3 9 3 9H3s3-2 3-9" />
      <path d="M10.3 21a1.94 1.94 0 0 0 3.4 0" />
    }
    @case ('mail') { ... }
    ...
  }
</svg>
```
Y quitar `NgSwitch, NgSwitchCase` de imports. El template gana ~30 líneas pero es coherente con todo lo demás.
**Esfuerzo estimado:** S (20 min mecánicos).
**Riesgo de regresión:** bajo, hay que verificar visualmente que los 28 iconos se mantienen.

---

#### 🔵 [AF-9] `setTimeout(() => this.loading.set(false), 0)` simulando loading — code smell
**Ubicación:** `features/competitions/list/competitions-list.page.ts:118`. Hay un comentario que admite "lo simulamos".
**Categoría:** Antipatrones · Loading state.
**Descripción:** El `searchSubject` dispara `service.loadList(...)` (que mantiene su propio `loading` signal) pero el `setTimeout(0)` baja el flag local instantáneamente. El loading visible en pantalla es el del servicio, no el local — el `setTimeout` no aporta nada y ofusca.
**Impacto:** Bajo. Funciona porque el loading visible viene del servicio singleton.
**Propuesta:** Eliminar el setTimeout y derivar el loading local del signal del servicio:
```ts
readonly loading = computed(() => this.service.loading());
// y borrar this.loading.set(false) tras el load.
```
**Esfuerzo estimado:** S (5 min).
**Riesgo de regresión:** bajo.

---

#### 🔵 [AF-10] `calendar-strip` inicializa `windowStart` con literal `15` hardcoded en lugar de `windowDays()`
**Ubicación:** `shared/organisms/calendar-strip/calendar-strip.component.ts:46`.
**Categoría:** Antipatrones · Inicialización inconsistente.
**Descripción:**
```ts
readonly windowDays = input<number>(15);
readonly windowStart = signal<Date>(
  startOfDay(new Date(Date.now() - Math.floor(15 / 2) * DAY_MS)),  // ← literal 15
);
```
Si alguien pasa `windowDays=7` desde fuera, la inicialización del `windowStart` seguirá usando 15 → la primera vista queda descentrada hasta que el usuario interactúe.
**Impacto:** Bajo. Hoy nadie pasa otro valor, pero es un bug latente.
**Propuesta:** Mover el cálculo a un `effect` o a un `computed` derivado del input:
```ts
readonly windowStart = signal<Date>(startOfDay(new Date()));
constructor() {
  effect(() => {
    const half = Math.floor(this.windowDays() / 2);
    untracked(() => this.windowStart.set(
      startOfDay(new Date(Date.now() - half * DAY_MS))
    ));
  }, { allowSignalWrites: true });
}
```
**Esfuerzo estimado:** S.
**Riesgo de regresión:** bajo si se mantiene 15 como default.

---

#### 🔵 [AF-11] `evento.service.estadisticas$` usa `import('...')` dinámico inline en el tipo retorno
**Ubicación:** `features/events/services/evento.service.ts:93-100`.
**Categoría:** Código limpio · Imports.
**Descripción:**
```ts
estadisticas$(competicionId: number, eventoId: number)
  : Observable<import('@core/models/estadistica/estadistica.model').EstadisticaJugador[]> {
  return this.http.get<import('@core/models/estadistica/estadistica.model').EstadisticaJugador[]>(...);
}
```
Es un parche para evitar dependencia circular o un import olvidado. Funciona pero es difícil de leer.
**Impacto:** Bajo.
**Propuesta:** Importar arriba `import { EstadisticaJugador } from '@core/models/estadistica/estadistica.model';` y usarlo directamente.
**Esfuerzo estimado:** S (1 min).
**Riesgo de regresión:** ninguno.

---

#### 🔵 [AF-12] `image-upload.service.upload$` lanza `throw new Error` síncrono dentro de un método que devuelve `Observable`
**Ubicación:** `core/services/image-upload.service.ts:25-30`.
**Categoría:** Antipatrones · Composición Rx.
**Descripción:** El método valida el archivo síncronamente y `throw`ea si falla, pero su firma promete `Observable<UploadResponse>`. Quien lo llame **dentro de un pipe** (no es el caso hoy, pero es atrayente) verá una excepción no manejada. El componente `image-upload.component.ts:36-54` se protege con un `try/catch` envolviendo el subscribe — lo cual a su vez no captura excepciones que ocurran tras el subscribe.
**Impacto:** Bajo (hoy todos los call-sites están envueltos).
**Propuesta:** Usar `throwError`:
```ts
upload$(file: File, folder: UploadFolder = 'misc'): Observable<UploadResponse> {
  if (!ALLOWED_TYPES.has(file.type)) {
    return throwError(() => new Error('Formato no admitido. Usa JPG, PNG, WebP o GIF.'));
  }
  if (file.size > MAX_SIZE_BYTES) {
    return throwError(() => new Error(`El archivo supera el máximo de ${MAX_SIZE_BYTES / 1024 / 1024} MB.`));
  }
  /* ... resto ... */
}
```
Y en el componente quitar el `try/catch` (el error llega al `error:` del subscribe).
**Esfuerzo estimado:** S.
**Riesgo de regresión:** bajo.

---

#### 🔵 [AF-13] `_ui-gallery` accesible sin guard — ruta `/_ui` expuesta a no autenticados
**Ubicación:** `app.routes.ts:13-16`.
**Categoría:** Antipatrones · Routing.
**Descripción:** La galería de componentes está en producción accesible públicamente. No es PII ni ataque, pero filtra detalles de implementación a cualquiera con curiosidad.
**Impacto:** Bajo. Cruza con auditoría de seguridad-front (probablemente ya cubierto allí, no se duplica).
**Propuesta:**
- En `production`, omitir la ruta del bundle:
```ts
// app.routes.ts
...(environment.production ? [] : [{
  path: '_ui',
  loadComponent: () => import('@features/_ui-gallery/ui-gallery.page').then((m) => m.UiGalleryPage),
}]),
```
- Alternativa: moverla bajo `/app/admin/_ui` con `adminGuard`.
**Esfuerzo estimado:** S.
**Riesgo de regresión:** ninguno.

---

#### 🔵 [AF-14] `auth.service.logout()` dispara HTTP fire-and-forget sin `takeUntilDestroyed` — y el AuthService es singleton
**Ubicación:** `core/services/auth.service.ts:63-74`.
**Categoría:** Antipatrones · Subscriptions.
**Descripción:** `logout()` hace `this.http.post(...).pipe(finalize(...)).subscribe({ error: ... })`. El servicio es `providedIn: 'root'` (vive lo que viva la app), así que técnicamente no leakea, pero es un pattern frágil: si un día se vuelve a feature-scoped, el subscribe queda colgado.
**Impacto:** Muy bajo en práctica.
**Propuesta:** Aprovechar que la respuesta no se usa:
```ts
logout(): void {
  this.http.post(`${this.API_URL}/logout`, {}).subscribe({
    next: () => this.clearSession(),
    error: () => this.clearSession(),
  });
}
```
o usar `lastValueFrom` + `await` en una versión async.
**Esfuerzo estimado:** S.
**Riesgo de regresión:** ninguno.

---

#### 🔵 [AF-15] Lógica con ternarios anidados en templates (`event-stats-panel`)
**Ubicación:** `features/events/detail/components/event-stats-panel/event-stats-panel.component.html:42-50`.
```html
[hint]="
  selectedTipo()?.tipoValor === TipoValor.BOOLEANO
    ? 'Introduce 1 (sí) o 0 (no).'
    : selectedTipo()?.tipoValor === TipoValor.ENTERO
      ? 'Número entero ≥ 0.'
      : selectedTipo()?.tipoValor === TipoValor.TIEMPO
        ? 'Tiempo en segundos (decimal admitido).'
        : null
"
```
**Categoría:** Código limpio · Lógica en template.
**Descripción:** Se llama 4 veces a `selectedTipo()` (cada llamada re-evalúa el computed). No es caro porque es un computed con cache, pero el código es ilegible.
**Impacto:** Bajo.
**Propuesta:** Mover a un `computed` o un map:
```ts
private static readonly HINT_BY_TIPO: Partial<Record<TipoValor, string>> = {
  [TipoValor.BOOLEANO]: 'Introduce 1 (sí) o 0 (no).',
  [TipoValor.ENTERO]: 'Número entero ≥ 0.',
  [TipoValor.TIEMPO]: 'Tiempo en segundos (decimal admitido).',
};
readonly valorHint = computed(() =>
  EventStatsPanelComponent.HINT_BY_TIPO[this.selectedTipo()?.tipoValor ?? ''] ?? null
);
```
Template:
```html
[hint]="valorHint()"
```
**Esfuerzo estimado:** S.
**Riesgo de regresión:** ninguno.

---

#### 🟢 [AF-16] `effect()` en `team-detail.page` para añadir/quitar la columna "Acciones" — funciona pero es complejo
**Ubicación:** `features/teams/detail/team-detail.page.ts:72-108`.
**Categoría:** Sugerencia · Diseño de componente.
**Descripción:** Dos `effect`s mutan el `columns()` signal cuando un `viewChild` aparece. Es correcto en zoneless, pero el patrón mezcla rendering y data flow. El propio comentario lo justifica con detalle (los templates `#actionsCell` viven en un `@else if (equipo()…)`).
**Impacto:** Cero hoy.
**Propuesta:** A futuro, considerar dos signals separados (`baseColumns`, `actionsColumn`) y un computed que los combine. No urgente.
**Esfuerzo estimado:** S-M.
**Riesgo de regresión:** medio (lógica delicada).

---

### 3. Performance

#### 🔵 [AF-17] Polling 30 s en `inbox` y `conversation` sin pausar al perder visibilidad
**Ubicación:** `features/messages/inbox/inbox.page.ts:51-68`, `features/messages/conversation/conversation.page.ts:60-83`.
**Categoría:** Performance · Polling.
**Descripción:** El `interval(30_000)` sigue corriendo aunque el usuario tenga la pestaña en background. En zoneless da igual para CD, pero **gasta llamadas HTTP innecesarias**. Hoy con SSE para notificaciones, las conversaciones podrían usar el mismo SSE — pero el alcance F9 priorizó polling simple (D18).
**Impacto:** Bajo a medio. 1 request cada 30 s × N usuarios concurrentes con la pestaña abierta en segundo plano.
**Propuesta:**
```ts
import { fromEvent } from 'rxjs';

const visibility$ = fromEvent(document, 'visibilitychange').pipe(
  startWith(null),
  map(() => document.visibilityState === 'visible'),
);

interval(30_000).pipe(
  withLatestFrom(visibility$),
  filter(([_, visible]) => visible),
  switchMap(() => this.service.listar$()),
  takeUntilDestroyed(this.destroyRef),
).subscribe(...);
```
**Esfuerzo estimado:** S.
**Riesgo de regresión:** bajo.

---

#### 🔵 [AF-18] `dashboard.page` lanza 7 requests independientes en `loadAll` sin coalescer
**Ubicación:** `features/dashboard/dashboard.page.ts:252-335`.
**Categoría:** Performance · HTTP fan-out.
**Descripción:** Comentario admite "7 cargas independientes". Hay 4 services distintos, 8 endpoints (uno por equipo creador, manager, jugador, …). El backend ya tiene `mis-competiciones/por-rol` (D23) — sería deseable un endpoint análogo para `mis-equipos/por-rol` que devuelva las 3 listas en una sola llamada (consistente con D18).
**Impacto:** Medio. En 4G da 200-300 ms extra; en wifi imperceptible. El usuario ve un esqueleto progresivo, lo cual mitiga.
**Propuesta:** Backlog para backend (no es trabajo de esta auditoría modificar):
```
GET /equipos/mis-equipos/por-rol?usuarioId={id}
→ { creados: Equipo[], managers: Equipo[], jugadores: Equipo[] }
```
Y front pasa a 5 requests (–2). El cambio en frontend es trivial cuando el endpoint exista.
**Esfuerzo estimado:** S en frontend, M en backend (DTO + service + controller + tests).
**Riesgo de regresión:** bajo.

---

#### 🟢 [AF-19] Bundle production budget: 500 kB warning, 1 MB error
**Ubicación:** `angular.json:60-72`.
**Categoría:** Sugerencia · Performance.
**Descripción:** Los budgets actuales son razonables pero generosos. Con FullCalendar 6.1 + 5 plugins (`@fullcalendar/{daygrid,timegrid,list,interaction}`) cargados solo en `competitions/detail` lazy, el bundle inicial debería estar muy por debajo del aviso. No tengo cifras de build sin ejecutar `ng build` — recomendación: validar tras F10.
**Impacto:** No determinable sin medición.
**Propuesta:** Tras F10, ejecutar `ng build --stats-json` y revisar con `webpack-bundle-analyzer` (disponible vía `npx @angular/cli analyze`). Si el initial chunk supera 350 kB, considerar lazy del bracket SVG y `image-upload`.
**Esfuerzo estimado:** S (medición); M (correctivos si los hay).

---

### 4. Accesibilidad

#### 🟢 [AF-20] Buena cobertura general — `aria-expanded`, `aria-haspopup`, `role=menu/menuitem`, `aria-hidden` consistentes
**Ubicación:** `layout/navbar/navbar.html` (excelente), `shared/molecules/match-row` (`tabindex=0` + `keydown.enter` para zona clickable), confirm-dialog y toast tienen `role="alert"`.
**Categoría:** Sugerencia · Buen trabajo, mantener.
**Descripción:** No hay hallazgos críticos de a11y en el shell ni en navegación. El proyecto cumple WCAG AA básico declarado en D18.

**Acciones recomendadas para subir el listón:**
1. Auditar contraste de texto sobre `--compapptition-accent` (#ff7a1a) — es el caso más probable de fallo AA. Usar `axe-core` en CI.
2. Añadir `aria-live="polite"` al contenedor de `toast-host` para que lectores de pantalla anuncien el mensaje.
3. El `<section class="hero" (click)="openMatch(m)">` en `dashboard.page.html:59` usa `tabindex="0"` y `keydown.enter` — falta `role="button"` para que se anuncie como botón.

**Esfuerzo estimado:** S por punto.
**Riesgo de regresión:** ninguno.

---

#### 🔵 [AF-21] `<img alt>` en `team-crest`/`avatar` repite el nombre del equipo/usuario — texto redundante para lectores de pantalla cuando el alt está rodeado del mismo texto
**Ubicación:**
- `shared/ui/team-crest/team-crest.component.html:3` (`[alt]="name()"`)
- `shared/ui/avatar/avatar.component.html:3` (`[alt]="name()"`)

**Categoría:** Accesibilidad · Imágenes decorativas.
**Descripción:** Cuando el escudo o avatar aparece junto al nombre del equipo/usuario en el mismo contexto (caso típico en `team-pair`, `competition-card`, `match-row`), el lector de pantalla anuncia el nombre dos veces.
**Impacto:** Menor.
**Propuesta:** Aceptar input opcional `decorative=true` que ponga `alt=""` o `role="presentation"`:
```ts
readonly decorative = input<boolean>(false);
```
```html
<img [src]="imageUrl()" [alt]="decorative() ? '' : name()" />
```
Y los call-sites donde el nombre está al lado pasan `[decorative]="true"`.
**Esfuerzo estimado:** S.
**Riesgo de regresión:** bajo.

---

#### 🔵 [AF-22] `<select>` nativos en formularios — sin estilo accesible custom y sin `aria-describedby` para errores
**Ubicación:** `event-stats-panel.html:22-37`, `new-event.page.html` (similar), forms admin.
**Categoría:** Accesibilidad · Formularios.
**Descripción:** Los selects nativos respetan navegación por teclado por defecto, así que técnicamente cumplen. Pero `form-field` no enlaza el mensaje de error vía `aria-describedby`, así que un lector de pantalla no anuncia el error al hacer focus en el campo.
**Impacto:** Medio en a11y.
**Propuesta:** En `shared/molecules/form-field/form-field.component.ts` generar un id estable y enlazar:
```html
<ng-content [attr.aria-describedby]="errorId" />
@if (control()?.invalid && control()?.touched) {
  <span [id]="errorId" class="error-msg">{{ errorMessage() }}</span>
}
```
**Esfuerzo estimado:** M.
**Riesgo de regresión:** bajo.

---

## Plan de acción recomendado (orden ROI)

### Fase 1 — Quick wins (≤ 4 h totales, antes de F10)
1. **AF-11** — Quitar `import('...')` dinámico en `evento.service` (1 min).
2. **AF-9** — Eliminar `setTimeout(0)` simulado en `competitions-list` (5 min).
3. **AF-13** — `_ui-gallery` solo en development (5 min).
4. **AF-14** — Limpiar fire-and-forget en `auth.logout()` (5 min).
5. **AF-6** — Auth interceptor con allow-list de host (15 min).
6. **AF-10** — `calendar-strip.windowStart` derivado del input (15 min).
7. **AF-3** — Mover `EquipoConRol`/`EMPTY_POR_ROL`/`mergeMisEquipos` a `core/models/...` (45 min).
8. **AF-12** — Reemplazar `throw` por `throwError` en `image-upload.service` (5 min).
9. **AF-15** — Computed `valorHint` en `event-stats-panel` (10 min).
10. **AF-21** — Input `decorative` en avatar/team-crest (15 min).

### Fase 2 — Refactors estructurales (1-2 jornadas durante F10)
1. **AF-2** — Subscribes anidados → `switchMap` (4 puntos, 1-2 h con tests).
2. **AF-7** — Refresh-token orquestado en interceptor (medio día con `auth.service` test). **Alto impacto UX.**
3. **AF-8** — Migrar `icon.component` a `@switch` (20 min mecánico).
4. **AF-4** — `NotificationPresenter` único entre bell y page (2 h).
5. **AF-17** — Pausar polling al perder visibilidad (15 min × 2 archivos).
6. **AF-22** — `aria-describedby` en form-field (1-2 h).

### Fase 3 — Bloqueante de cierre TFG (F10)
1. **AF-1** — **Tests unitarios.** Mínimo aceptable: guards (3), interceptors (2), `auth.service` (1), `dashboard.page.computed` (1), `playoff-bracket.layout` (1). 8 specs cubren lo crítico (~½ jornada con `@angular/build:karma` o `vitest` + `ng-mocks`).
2. **AF-19** — Medir bundle real con `ng build --stats-json` y publicar la cifra en el whitepaper.

### Sugerencias backlog (sin urgencia)
1. **AF-5** — Retry idempotente + paginación cliente unificada (cuando se sienta dolor real).
2. **AF-16** — Refactorizar el doble `effect` de team-detail (a posteriori, si se complica).
3. **AF-18** — Endpoint `mis-equipos/por-rol` en backend (cuando dashboard pase a producción real).
4. **AF-20** — `axe-core` en CI para mantener WCAG AA.

---

## Apéndices

### A. Inventario de servicios (16 + 4 globales)

**Core (5):**
- `core/services/auth.service.ts` (192 líneas) — singleton, JWT decode, RBAC helpers.
- `core/services/notification.service.ts` (147) — SSE + paginación + dedup local.
- `core/services/image-upload.service.ts` (37) — Cloudinary delegado.
- `core/services/tour.service.ts` (70) — orquestador signals.
- `core/services/tour.registry.ts` (121) — registry de pasos por ruta.

**Shared (2):**
- `shared/services/toast.service.ts` (42).
- `shared/services/confirm-dialog.service.ts` (33).

**Por dominio (15):**
- competitions: `competicion.service` (137), `clasificacion.service`.
- teams: `equipo.service` (170).
- events: `evento.service` (102), `estadistica.service`, `calendario.service`.
- messages: `mensajeria.service` (62).
- invitations: `invitacion.service` (70).
- players: `jugador.service`, `solicitud-vinculacion.service`.
- profile: `usuario.service`.
- admin: `deporte.service`, `tipo-estadistica.service`, `log.service`.

**Patrón:** todos los services están en `features/<dominio>/services/` (D04). 14/16 son ApiService puro; `competicion.service` y `notification.service` mezclan API + State (signals + computed). Esto cumple D03 (state service solo cuando hay estado compartido).

**Observaciones:**
- 100 % usan `inject()` (cero `constructor`).
- Sin duplicación de servicios entre core/ y features/ (lección aprendida de D16 aplicada).
- Ningún service excede 200 líneas.

### B. Mapa de rutas (lazy-loading completo)

```
/                       → LandingPage (loadComponent)
/_ui                    → UiGalleryPage  ⚠ sin guard (ver AF-13)
/auth (guestGuard)      → AuthLayout
  /auth/login
  /auth/register
  /auth/forgot-password
  /auth/reset-password
/app  (authGuard)       → MainLayout
  /app/dashboard
  /app/competitions     → COMPETITION_ROUTES (list, new, :id, :id/edit)
    /app/competitions/:competicionId/events/* → EVENT_ROUTES
  /app/teams            → TEAM_ROUTES
  /app/players          → PLAYER_ROUTES (list, detail, vinculaciones)
  /app/invitations      → INVITATION_ROUTES
  /app/matches          → MATCHES_ROUTES
  /app/notifications    → NOTIFICATIONS_ROUTES
  /app/messages         → MESSAGES_ROUTES
  /app/profile          → PROFILE_ROUTES
  /app/admin (adminGuard) → ADMIN_ROUTES (admin-layout + 5 children)
/dashboard|/competitions|/invitations|/profile|/admin → redirect /app/*
**                      → NotFoundPage
```

**Bien:**
- Todas las features con `loadComponent`/`loadChildren`.
- Guards aplicados a la entrada (`authGuard` en `/app`, `adminGuard` en `/app/admin` redundante con el del padre — defensa en profundidad).
- Legacy redirects con `pathMatch: 'prefix'` (correcto para rutas con sub-paths).

**Observación:** `_ui-gallery` no debería estar en producción (AF-13).

### C. Inventario de componentes shared (28)

**Atomos UI (`shared/ui/`, 9):** avatar, button, icon, position-pill, spinner, status-dot, tabs, tag, team-crest.
**Moléculas (`shared/molecules/`, 10):** confirm-dialog, empty-state, form-field, match-row, notch-card, page-header, search-bar, status-tag, team-pair, toast-host.
**Organismos (`shared/organisms/`, 5):** calendar-strip, image-upload, notification-bell, playoff-bracket, tour-overlay.
**Components legacy (`shared/components/`, 4):** competition-card, data-table, invitation-card, team-card.
**Directivas (1):** click-outside.directive.

**Observación:** la división `shared/components/` vs `shared/molecules/` no está clara — son los mismos atómicos en términos del DDD. Recomendable consolidar en `shared/molecules/` o renombrar a `shared/cards/` por dominio.

### D. Dead code / TODOs

- **0 TODOs / FIXMEs / HACK / XXX** en todo el código (`grep` exhaustivo).
- **1 console.\*** legítimo en `error.interceptor.ts:38` (`console.error('[HTTP]', ...)`).
- **NotFoundPage** en `_errors/` solo está referenciada por el wildcard de `app.routes.ts` — vivo, no dead.
- **`ui-gallery.page`** vivo, accesible vía `/_ui` (ver AF-13).

### E. Métricas

| Métrica | Valor |
|---|---|
| Archivos `.ts` | 158 |
| Archivos `.html` | 74 |
| Specs `.spec.ts` | **0** |
| Líneas en mayor `.ts` | 427 (`team-detail.page.ts`) — borderline pero justificado |
| Líneas en mayor `.html` | 277 (`team-detail.page.html`) |
| Componentes con OnPush | **73 / 73 (100 %)** |
| `ChangeDetectionStrategy.OnPush` declarado en | 73 archivos |
| Componentes con `*ngIf/*ngFor/*ngSwitch` legacy | **1** (`icon.component.html`, ver AF-8) |
| Ocurrencias `@Input(`/`@Output(`/`EventEmitter` | **0** (todo migrado a `input()`/`output()`) |
| Ocurrencias `: any` o `as any` en código de app | **0** |
| Ocurrencias `constructor(private` | **0** (todo `inject()`) |
| Ocurrencias `subscribe(` | 124 (de las cuales ~4 anidadas, ver AF-2) |
| Ocurrencias `takeUntilDestroyed` | 36 |
| Ocurrencias `console.*` | 1 (justificado) |
| Ocurrencias `setTimeout` | 5 (3 justificados, 1 problema AF-9, 1 menor en directiva) |
| Ocurrencias `@for` | 53, todas con `track` |

---

**Cierre:** el frontend está en estado defendible para TFG. Aplicando la **Fase 1** (quick wins, ~4 h) y la **Fase 3** (tests AF-1, ~½ jornada) la entrega F10 queda sólida. La Fase 2 (refresh-token, switchMap, presenter) eleva el listón pero no es blocker para el deadline 15-May.
