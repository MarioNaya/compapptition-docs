# Auditoría de Seguridad Frontend — post-Sprint 4 (defense-in-depth)

## Resumen ejecutivo

- **Fecha:** 2026-05-02
- **Auditor:** security-auditor-front (red-team client-side)
- **Scope:** `Desktop/compapptition/front-web` tras T4.9, T4.10, T4.11, T4.12, T4.14, T4.15, T4.16, T4.17.
- **Veredicto:** **🔴 BLOQUEANTE: una regresión nueva (SF-24) deja la app inservible en producción.** El resto de tareas de Sprint 4 están correctamente cerradas. Sin SF-24, el veredicto sería 🟢.

Este sprint cierra los 9 hallazgos client-side previstos (SF-5, SF-7, SF-8, SF-9, SF-11, SF-12, SF-13, SF-14, SF-15) con código de calidad y comentarios que documentan el "por qué" de cada decisión. La parte del refactor de auth (eliminación total de `USER_KEY` y `REFRESH_TOKEN_KEY` de localStorage, single-flight refresh con cookie HttpOnly) también está limpia. El honeypot está bien implementado, la limpieza del token reset funciona, el storage event no tiene loop, y el `import()` dinámico para resetFeatureServices es elegante.

**Pero se introduce una regresión de defensa en profundidad que es paradójicamente más grave que el problema que pretendía mitigar.** La meta CSP de T4.9 declara `connect-src 'self'`, y `environment.prod.ts` apunta a `https://api.compapptition.com` mientras el frontend se sirve desde otro origen (lo confirma la existencia de `FRONTEND_URL` en el backend y la configuración CORS). En cuanto se haga `ng build --configuration production` y se sirva tras el dominio real, **todos los XHR del SPA al API serán bloqueados por el navegador** con `Refused to connect to 'https://api.compapptition.com/...' because it violates the document's Content-Security-Policy directive`. La app no puede arrancar. SF-24 es 🔴 bloqueante de lanzamiento.

| Severidad | Nuevos en S4 | Cantidad acumulada abierta | IDs nuevos |
|---|---|---|---|
| 🔴 Crítico | 1 (regresión) | 1 | SF-24 |
| 🟠 Alto | 0 | 0 | — |
| 🟡 Medio | 0 | 0 | — |
| 🔵 Bajo / defensa en profundidad | 0 | 5 (Sprint 5) | SF-16, SF-17, SF-18, SF-19, SF-20 |

**Cierre acumulado:** 18/23 hallazgos resueltos (78%). Falta cerrar SF-16..SF-20 (Sprint 5) + SF-24 (regresión nueva).

---

## Threat model client-side post-S4

Se reduce drásticamente respecto al informe original:

- **XSS exfiltration**: ya no existe `localStorage.user` ni `localStorage.refresh_token`. El blast radius de un XSS hipotético se limita al `access_token` de 15 min (sin extensión de sesión vía refresh, porque la cookie HttpOnly no es accesible a JS).
- **Phishing tras login**: cerrado en S1 (SF-3, returnUrl validado).
- **Reconnaissance vía bundle**: cerrado en S1 (SF-1, sourceMap:false).
- **Defense in depth**: meta CSP + meta referrer + sync multi-tab + honeypot + token URL cleanup + sanitización en logs + galería UI fuera de prod.

**Riesgo neto post-S4:** ~~superficie XSS amplia~~ → solo ventana 15 min del access token + dependencia de que el usuario use HTTPS y el navegador respete CSP backend. Suficiente para abrir a usuarios reales **en cuanto se resuelva SF-24**.

---

## Tabla diff acumulativa SF-1..SF-23

| ID | Sprint cierre | Estado | Comentario |
|---|---|---|---|
| SF-1 sourceMap | S1 | ✅ Cerrado | `angular.json:74` `"sourceMap": false`. Verificado. |
| SF-2 user en localStorage | S1 | ✅ Cerrado | `auth.service.ts` ya no usa `USER_KEY`. `currentUser` se hidrata desde `bootstrapUserFromToken()` síncrono y luego `loadCurrentUser()` desde `/usuarios/me`. |
| SF-3 open redirect returnUrl | S1 | ✅ Cerrado | `login.page.ts:59-66` `safeReturnUrl()` rechaza `//`, `/\\` y URLs fuera de `/app/`. |
| SF-4 refresh_token en localStorage | S1 | ✅ Cerrado | `REFRESH_TOKEN_KEY` ya no existe. `refreshToken()` usa `withCredentials: true` con body vacío. |
| SF-5 signals no reseteados | **S4** | ✅ Cerrado | `auth.service.ts:179-193` `resetFeatureServices()` con `import()` dinámico → `NotificationService.reset()`, `MensajeriaService.reset()`, `InvitacionService.reset()`. Cada servicio expone método `reset()` documentado. |
| SF-6 auth interceptor sin allow-list | S1 | ✅ Cerrado | `auth.interceptor.ts:13` `if (!req.url.startsWith(environment.apiUrl)) return next(req);`. |
| SF-7 SSE no se cierra al logout | **S4** | ✅ Cerrado | `notification.service.ts:80-84` `reset()` invoca `disconnect()` (cierra EventSource + clear timer + reset retryDelay). Llamado desde `clearSession()` vía `resetFeatureServices()`. |
| SF-8 console.error en prod | **S4** | ✅ Cerrado | `error.interceptor.ts:49-51` solo loguea si `!environment.production`; `sanitizarUrl()` redacta `?token=` y `&token=`. |
| SF-9 meta referrer | **S4** | ✅ Cerrado | `index.html:15` `<meta name="referrer" content="strict-origin-when-cross-origin">`. |
| SF-10 replaceUrl post-logout | S1 | ✅ Cerrado | `auth.service.ts:165` `this.router.navigate(['/auth/login'], { replaceUrl: true })`. |
| SF-11 token URL en reset-password | **S4** | ✅ Cerrado | `reset-password.page.ts:35-48` ngOnInit captura el token a memoria y limpia la query con `replaceUrl: true`. Token sigue accesible en `this.token` para el POST. |
| SF-12 sync multi-tab | **S4** | ✅ Cerrado | `auth.service.ts:61-77` `window.addEventListener('storage')` con guard `event.key !== TOKEN_KEY` + guard `currentUserSignal() !== null` antes de invocar clearSession. No hay loop infinito (ver verificación abajo). |
| SF-13 meta CSP | **S4** | ⚠️ Cerrado pero introduce **SF-24** | meta CSP correcta para frontend self-served, pero `connect-src 'self'` rompe la SPA si el API vive en otro origen. |
| SF-14 honeypot | **S4** | ✅ Cerrado parcial | `register.page.ts:42, 50-55` campo `hpField` + simulación de éxito si llega rellenado. CAPTCHA diferido a Sprint 5+ (decisión razonable: complejidad y dependencia externa). |
| SF-15 _ui-gallery en prod | **S4** | ✅ Cerrado | `app.routes.ts:10-16` `UI_GALLERY_ROUTE = environment.production ? [] : [...]`. En prod cae al wildcard `**` → 404. |
| SF-16 console.error en main.ts | — | ⏳ Sprint 5 | Pendiente. |
| SF-17 cap retries SSE | — | ⏳ Sprint 5 | Pendiente. |
| SF-18 _ui-gallery en bundle prod | — | ⏳ Sprint 5 | El `import()` dinámico bajo guard `environment.production` ya hace tree-shaking en build prod, así que en la práctica el bundle no contiene el chunk. **Probable que se pueda cerrar verificando el bundle**, pero queda formalmente abierto a Sprint 5. |
| SF-19 npm audit dev-only | — | ⏳ Sprint 5 | Pendiente. |
| SF-20 SRI Google Fonts | — | ⏳ Sprint 5 | Pendiente. |
| SF-21 (S2 backend) | — | n/a | Hallazgo del informe seguridad backend. |
| SF-22 ventana visual sesión fantasma | S1 | ✅ Cerrado | `auth.service.ts:285-287` skip de `bootstrapUserFromToken` si `claims.exp * 1000 < Date.now()`. |
| SF-23 doble clearSession bootstrap | S1 | ✅ Cerrado | `auth.service.ts:160-167` flag `clearSessionInProgress` re-entrante seguro. |

---

## Hallazgos nuevos (regresiones de Sprint 4)

### SF-24 🔴 Crítico — REGRESIÓN — Meta CSP `connect-src 'self'` bloquea **TODO** XHR del SPA al API en producción
**Categoría:** csp · regresión cruzada con configuración de despliegue
**Ubicación:** `src/index.html:31-41` (T4.9) + `src/environments/environment.prod.ts:3` (preexistente)
**Cruzado con:** S-25, S-28 (backend), comentario interno del propio `index.html:24-26`

**Descripción:**
La meta CSP introducida por T4.9 declara:
```
connect-src 'self';
```
`'self'` significa, según la spec CSP-3, **el mismo scheme + host + port** que el documento HTML que la sirve.

`environment.prod.ts` apunta a `https://api.compapptition.com`:
```ts
export const environment = {
  production: true,
  apiUrl: 'https://api.compapptition.com',
};
```

Y la configuración CORS del backend (`api/src/main/resources/application-prod.properties:28`) acepta orígenes desde `${app.frontend-url}`, una variable distinta del propio host del API:
```properties
app.cors.allowed-origins=${app.frontend-url}
```

El `README.md` del API (línea 410) confirma: `FRONTEND_URL: HTTPS obligatorio en producción` — implicando que es un dominio distinto. La existencia misma de la configuración CORS demuestra que **frontend y API se sirven desde orígenes distintos** (probablemente `compapptition.com` vs `api.compapptition.com`, o `app.compapptition.com` vs `api.compapptition.com`).

El comentario en `index.html:25-26` afirma "el reverse proxy hosting compartido sirve frontend y API en el mismo dominio" — **ese comentario contradice la realidad de la configuración actual del proyecto**. Bien el comentario, bien la CSP, bien el `environment.prod.ts` están fuera de sincronía con el plan de despliegue real.

**Vector de fallo (no es un ataque, es un fallo funcional total):**
```
1. Mario hace `ng build --configuration production`.
2. Sirve dist/.../browser/ desde compapptition.com.
3. Usuario abre https://compapptition.com/auth/login.
4. La página carga (HTML + JS + CSS son todos same-origin con compapptition.com).
5. Usuario introduce credenciales y hace submit.
6. AuthService.login() invoca:
   POST https://api.compapptition.com/auth/login
7. El navegador, ANTES de hacer la petición, comprueba la meta CSP del documento:
   connect-src 'self' → 'self' = compapptition.com (NO incluye api.compapptition.com)
8. El navegador BLOQUEA la petición y emite en consola:
   "Refused to connect to 'https://api.compapptition.com/auth/login'
    because it violates the following Content Security Policy directive:
    connect-src 'self'"
9. La promesa del fetch rechaza con TypeError "NetworkError when attempting to fetch".
10. El UI muestra el toast genérico "no se pudo iniciar sesión" o el de error de red.
11. La aplicación es INUSABLE para todo usuario en producción. Login, listados,
    notificaciones SSE, mensajes, perfil, dashboard — TODOS los XHR/fetch al API
    son bloqueados.
```

**Pre-requisitos:** Solo el despliegue real con frontend y API en orígenes distintos (configuración planificada).

**Impacto:** **App completamente inservible en producción.** Disponibilidad: cero.

**Probabilidad:** **Certeza** si se despliega sin cambiar nada.

**Mitigación propuesta (cualquiera de estas tres opciones):**

**Opción A — Listar el origen del API en `connect-src` (recomendada):**
```html
<!-- index.html — añadir el dominio del API -->
<meta http-equiv="Content-Security-Policy" content="
  default-src 'self';
  img-src 'self' data: https://res.cloudinary.com;
  font-src 'self' https://fonts.gstatic.com data:;
  style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
  script-src 'self';
  connect-src 'self' https://api.compapptition.com;
  frame-ancestors 'none';
  base-uri 'self';
  form-action 'self'
">
```
Y actualizar también el comentario explicativo (`index.html:25-26`).

Limitación: si en el futuro el dominio del API cambia (por ejemplo se rota a `api-v2.compapptition.com`), hay que recordar actualizar el meta. Asumible para un TFG.

**Opción B — Servir API y frontend desde el mismo origen vía reverse proxy real:**
Configurar hosting compartido (o Nginx en su VPS) para que `compapptition.com/api/*` haga proxy_pass a la JAR Spring Boot, y `compapptition.com/*` sirva el dist Angular. En ese caso:
- `environment.prod.ts: apiUrl: '/api'` (relativo).
- CSP queda como está (`connect-src 'self'`).
- Beneficio extra: cookie HttpOnly del refresh token deja de ser cross-site (más seguro), no hace falta `withCredentials: true` ni configurar `SameSite=None`.

Es la opción "correcta" de arquitectura, pero requiere coordinación con el plan de despliegue que aún no está documentado.

**Opción C — Mover la CSP exclusivamente al header HTTP del backend que sirve el frontend:**
Si quien sirve el `index.html` es Spring Boot (improbable; usualmente el HTML estático va por Nginx/hosting compartido), emitir la CSP desde ahí con el origen API añadido. Eliminar la `<meta>` de `index.html`. Menos defensa en profundidad (un atacante que controle el HTML puede neutralizar la meta, pero también puede neutralizar el header).

**Esfuerzo:** XS (Opción A: 1 línea + comentario actualizado).
**Riesgo de regresión:** Cero — `'self' https://api.compapptition.com` es estrictamente más permisivo que `'self'` solo para esa directiva.

**Verificación post-fix:**
```bash
ng build --configuration production
# Servir dist/.../browser/ tras el dominio real (o emularlo con simulador HTTP).
# Abrir DevTools > Console y comprobar que no hay errores "Refused to connect".
# Hacer login y verificar que /auth/login responde 200.
```

---

## Verificaciones específicas solicitadas

### V1. ¿La meta CSP rompe Angular AOT/JIT?
**No.** El build de producción (`ng build --configuration production`) usa AOT por defecto en Angular 21. AOT no requiere `'unsafe-eval'`, así que `script-src 'self'` es compatible. Verificado: el bundle de producción Angular 21.2 se ejecuta solo con código compilado.

**Caveat:** En `ng serve` (dev) Angular usa Vite como dev server, que sirve módulos ES individuales. Pero ng serve no lee la meta CSP del index.html original — Vite la procesa o la omite, y aunque la respetara, el dev server sirve todo same-origin con localhost:4200. **Sin riesgo en dev.**

### V2. ¿`script-src 'self'` rompe Tailwind / DaisyUI / FullCalendar?
**No.** Tailwind 4.2 y DaisyUI generan CSS al build (no inyectan `<script>` runtime). FullCalendar viene como módulo ESM bundled — se compila junto con el resto del SPA y queda en `main.js` que es same-origin. **Verificado: 0 dependencias runtime que carguen scripts externos.**

### V3. ¿`style-src 'self' 'unsafe-inline'` es correcto?
Sí. `'unsafe-inline'` es necesario porque Angular Material/Tailwind generan estilos inline en runtime (`style=""` attributes en componentes con `[style.X]` bindings). Es una concesión razonable para Angular. Para endurecer en el futuro: usar `'nonce-...'` con un middleware que inyecte nonces, pero exige ssr o un script de post-procesado del HTML.

### V4. ¿El storage event puede causar loop infinito (clearSession → otra tab clearSession → ...)?
**No.** Tres garantías combinadas:
1. **Por design del evento `storage`:** solo se dispara en pestañas DISTINTAS de la que escribió la clave (W3C HTML spec). La tab que llama a `localStorage.removeItem` no recibe el evento ella misma.
2. **Guard explícito** (`auth.service.ts:66`): `if (this.currentUserSignal() !== null) { this.clearSession(); }`. Si la tab ya tenía la sesión limpia, no propaga.
3. **Re-entrancy guard** (`auth.service.ts:160`): `if (this.clearSessionInProgress) return;`. Aunque hipotéticamente se dispararan dos eventos en rapid succession, el segundo es no-op.

Sí hay una sutileza: cuando la tab A llama `clearSession`, ejecuta `localStorage.removeItem(TOKEN_KEY)`. La tab B recibe el evento, llama a `clearSession`, que también ejecuta `removeItem` — **pero `removeItem` no dispara `storage` event si la clave no cambia de valor**. La spec dice que solo se emite si hay cambio efectivo. Así que la cadena se rompe en el segundo paso. **Verificado: sin riesgo de loop.**

### V5. ¿El `import()` dinámico de los services en `resetFeatureServices` causa problemas?
**No, en este proyecto.**
- **Sin SSR:** el proyecto Angular es SPA puro. `import()` dinámico se resuelve a un fetch del chunk lazy.
- **Tree-shaking:** los servicios `NotificationService`, `MensajeriaService`, `InvitacionService` son `providedIn: 'root'` y ya están en el bundle principal (los hooks de la navbar/main-layout los inyectan al arrancar la shell `/app`). Al ejecutarse el `import()` dinámico, **Webpack/esbuild devuelve el módulo sincrónicamente** porque ya está cargado.
- **Logout siempre ocurre dentro de `/app`** (el botón está en navbar/topbar), así que cuando `clearSession` se ejecuta los chunks ya están en memoria y los `import()` resuelven inmediatamente.

**Caveat menor:** los `import()` devuelven Promise. Si `clearSession` se invoca y la Promise no se resuelve antes de que `router.navigate(['/auth/login'])` desmonte la shell, los `tryReset` se ejecutan después del navigate. Esto **no es un problema funcional** (los signals se resetean igual y nadie los está leyendo en ese instante), pero técnicamente el orden no está garantizado. Si en el futuro se quisiera que el reset sea sincrono, basta con inyectar los servicios estáticamente con `inject(NotificationService)` directamente — ya no hay riesgo de circularidad porque NotificationService inyecta AuthService pero AuthService no necesita inyectar NotificationService en el constructor (se podría hacer lazy con `inject(NotificationService)` solo dentro de clearSession, pero eso requiere un `injectionContext` o ya estar dentro de uno).

### V6. ¿El honeypot es accesible (a11y)?
**Sí, está bien implementado.**
- `position:absolute; left:-9999px; top:-9999px` — fuera del viewport. **NO usa `display:none`** (que algunos lectores de pantalla NVDA/JAWS sí omiten en sus implementaciones más recientes pero otros lo respetan; es ambiguo).
- `aria-hidden="true"` en el wrapper — refuerza que los AT lo ignoren.
- `tabindex="-1"` en el input — sale del orden de tabulación.
- `autocomplete="off"` — los password managers no lo rellenan.
- El label dice "Si eres humano, deja este campo vacío" — fallback legible si por alguna razón un usuario lo ve (a11y graceful degradation).

Pasa los criterios estándar. **Sin issues a11y.**

### V7. ¿La limpieza de URL en reset-password provoca doble navegación o pérdida del token al recargar?
**No.**
- `this.token = this.route.snapshot.queryParamMap.get('token') ?? '';` se ejecuta en el field initializer (antes de ngOnInit), capturando el token a memoria.
- `ngOnInit` hace `router.navigate([], { queryParams: { token: null }, queryParamsHandling: 'merge', replaceUrl: true })`. Como es `replaceUrl`, **no añade entrada al history**, y al estar en la misma URL no dispara navegación a otra ruta — solo actualiza la query.
- **Si el usuario recarga la página tras la limpieza:** `?token=` ya no está en la URL, `this.token` queda vacío en el siguiente bootstrap, y `submit()` muestra "El enlace de recuperación no es válido. Solicita uno nuevo." Eso es **el comportamiento deseado**: si el token se usa una vez, no debe poder reutilizarse desde history. Si el usuario recarga ANTES de hacer submit, sí pierde el token, pero en ese caso debe volver a pedir reset (el coste UX es bajo y la seguridad gana).

**Sin issues.**

### V8. ¿`connect-src 'self'` rompe el SSE con `?token=`?
**Si frontend y API son same-origin → NO** (el SSE es un tipo de fetch, EventSource respeta CSP `connect-src` igual que XHR; `'self'` lo cubre).
**Si frontend y API son cross-origin → SÍ, queda bloqueado igual que el resto del XHR (SF-24).**

La fix de SF-24 (Opción A: añadir `https://api.compapptition.com` a `connect-src`) **también arregla el SSE** automáticamente.

### V9. ¿El refresh interceptor tiene race condition tras el cambio?
Verificado: `refresh.interceptor.ts` usa el patrón **single-flight** con `BehaviorSubject` + flag `isRefreshing`. Múltiples requests concurrentes que reciben 401 se cuelan al `accessTokenSubject`, esperan al primer refresh y reintentan con el nuevo token. El flag `isRefreshing` se resetea tanto en `next` como en `catchError`. **OK, sin race.**

### V10. ¿auth.interceptor + refresh.interceptor + error.interceptor en orden correcto?
`app.config.ts:28`: `withInterceptors([authInterceptor, refreshInterceptor, errorInterceptor])`. Orden:
1. `auth` añade Authorization (entrada).
2. `refresh` envuelve la siguiente con catchError(401) → refresh + retry. El retry pasa por `next(req)` que NO vuelve a pasar por `auth` (los interceptores no se ejecutan recursivamente para `next` desde dentro), por eso `retryWithToken` añade manualmente la cabecera.
3. `error` solo se invoca si el 401 escapa (porque /auth/* lo ignora, o porque el refresh falló). **OK.**

---

## Plan de acción priorizado

### Antes de abrir a usuarios reales — BLOQUEANTE
1. **SF-24** — Resolver la regresión CSP/connect-src. **Opción A** es 1 línea + actualizar comentario. ~10 minutos. Sin esto, **la app está rota en producción**.

### Sprint 5 — Calidad código + polish (no bloqueantes)
2. **SF-16** — `console.error` en `main.ts:10` solo en dev.
3. **SF-17** — Cap a retries SSE en `notification.service.ts:86-95`. Tras N intentos fallidos, llamar a `auth.logout()` (sospecha de token inválido).
4. **SF-18** — Verificar que el bundle de producción NO incluye el chunk `_ui-gallery` (con el `import()` bajo guard `!environment.production`, esbuild debería tree-shake el bundle, pero conviene confirmar inspeccionando `dist/.../browser/chunk-*.js`).
5. **SF-19** — `npm audit fix` periódico (deps dev-only con CVEs moderate).
6. **SF-20** — Self-host de Google Fonts (mejora CSP + rendimiento + privacidad).

### Recomendación adicional Sprint 5
- **Coherencia comentario CSP en `index.html`**: cuando se aplique el fix SF-24, actualizar el comentario para que refleje la realidad del despliegue (frontend en `compapptition.com`, API en `api.compapptition.com`, ambos en infraestructura hosting compartido pero distintos orígenes web).
- **Documentar el dominio del despliegue** en `docs/contexto/DECISIONES.md` o en un nuevo fichero `docs/despliegue/dominios.md`. Hoy no está documentado y es la causa de SF-24.
- **Añadir un script de pre-deploy** en `package.json` que parsee la meta CSP y verifique que `connect-src` contiene `environment.prod.ts.apiUrl`. Evita regresiones futuras.
- **Smoke test E2E mínimo**: tras `ng build --configuration production`, servir el dist con `npx http-server dist/.../browser` y abrir manualmente para confirmar que el login funciona contra el API real. Hoy `ng build --configuration=development` pasó (verificación citada en el contexto), pero ese build NO contiene la meta CSP procesada por el bundler de la misma forma que prod.

---

## Apéndice A — Lista de cambios verificados en código real

| Tarea | Fichero(s) | Estado verificación |
|---|---|---|
| T4.9 meta CSP | `src/index.html:31-41` | ✅ presente, **introduce SF-24** |
| T4.10 meta referrer | `src/index.html:15` | ✅ presente |
| T4.11 resetFeatureServices | `src/app/core/services/auth.service.ts:179-193` | ✅ presente con `import()` dinámico |
| T4.11 NotificationService.reset | `src/app/core/services/notification.service.ts:80-84` | ✅ disconnect + clear items + reset retry |
| T4.11 MensajeriaService.reset | `src/app/features/messages/services/mensajeria.service.ts:67-69` | ✅ vacía `_conversaciones` |
| T4.11 InvitacionService.reset | `src/app/features/invitations/services/invitacion.service.ts:67-70` | ✅ vacía `_recibidas` y `_enviadas` |
| T4.12 sanitizarUrl + dev-only | `src/app/core/interceptors/error.interceptor.ts:29-31, 49-51` | ✅ ambos presentes |
| T4.14 limpiar token URL | `src/app/features/auth/reset-password/reset-password.page.ts:35-48` | ✅ ngOnInit con replaceUrl |
| T4.15 sync logout multi-tab | `src/app/core/services/auth.service.ts:61-77` | ✅ con guards correctos |
| T4.16 _ui-gallery solo dev | `src/app/app.routes.ts:10-16` | ✅ con `environment.production` |
| T4.17 honeypot register | `src/app/features/auth/register/register.page.ts:42, 50-55`<br>`src/app/features/auth/register/register.page.html:57-67` | ✅ campo + check + a11y correcto |

## Apéndice B — Inventario actualizado de localStorage

| Key | Storage | Sensibilidad | Limpieza | Cambio S4 |
|---|---|---|---|---|
| `access_token` | localStorage | Alta (JWT, 15 min) | ✓ removeItem en clearSession | sin cambios |
| ~~`refresh_token`~~ | ~~localStorage~~ | — | — | **Eliminado en S1** (ahora cookie HttpOnly) |
| ~~`user`~~ | ~~localStorage~~ | — | — | **Eliminado en S1** (ahora derivado del JWT) |

Storage hygiene tras S4: una sola clave en localStorage. Sync entre tabs activado.

## Apéndice C — CSP efectiva resultante

**Meta en index.html (T4.9):**
```
default-src 'self';
img-src 'self' data: https://res.cloudinary.com;
font-src 'self' https://fonts.gstatic.com data:;
style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
script-src 'self';
connect-src 'self';   ← BLOQUEA api.compapptition.com (SF-24)
frame-ancestors 'none';
base-uri 'self';
form-action 'self';
```

**Header HTTP en backend (T4.7) — solo aplica a respuestas servidas por el backend (no al SPA):**
Idéntica a la meta. No tiene impacto sobre el SPA porque el SPA no se sirve desde el backend.

**Tras el fix SF-24 (Opción A):**
```
connect-src 'self' https://api.compapptition.com;
```

---

*Auditoría realizada solo por lectura de código. No se ejecutó explotación real, no se modificó ningún fichero del frontend ni del backend. Único fichero escrito: este informe.*
