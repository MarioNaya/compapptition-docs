# Auditoría de Seguridad — 2026-05-02 (post Sprint 1: Auth hardening atómico)

## Resumen ejecutivo

- **Fecha:** 2026-05-02 (re-auditoría tras cierre de S024 / Sprint 1)
- **Auditor:** security-auditor (red-team)
- **Scope:** Backend `Desktop/compapptition/api` (auth + cookie + CORS) tras T1.1-T1.5 + verificación curl en `localhost:8080`
- **Veredicto post-Sprint 0 (referencia):** 🟠
- **Veredicto post-Sprint 1:** 🟠 **Sprint 1 cerrado limpiamente: los 4 IDs prometidos (S-17, S-20, S-22 estructural, S-26) están MITIGADOS o CERRADOS. 1 hallazgo nuevo menor (🔵 S-33) por incoherencia path cookie ↔ logout. Veredicto sigue 🟠 porque siguen pendientes los altos asignados a Sprints 2-4 (secrets, prod config, rate-limit, SSE token).**

Sprint 1 (Auth hardening atómico) ha hecho exactamente lo que prometió:

- **T1.2 (S-17 refresh en localStorage):** `RefreshTokenRequest.java` borrada del repo (`grep` confirma 0 matches). `/auth/refresh` solo lee `@CookieValue("refresh_token")`. Frontend (`auth.service.ts:75`) llama `refreshToken()` con `withCredentials: true` y body vacío, sin tocar localStorage. **CERRADO**.
- **T1.3 (S-20 cookie sin SameSite):** `AuthController.addRefreshTokenCookie:163-171` migrado a `ResponseCookie` con `httpOnly(true)`, `secure(true)`, `sameSite("Strict")`, `path("/auth/refresh")`. Verificación curl confirma `Set-Cookie: refresh_token=...; Path=/auth/refresh; Max-Age=604800; Secure; HttpOnly; SameSite=Strict`. **CERRADO**.
- **T1.4 (S-26 login no rota refresh tokens):** `AuthService.login:122` invoca `refreshTokenRepository.revocarTodosPorUsuario(usuario)` ANTES de `buildAuthResponse`. Verificación funcional curl: tras un segundo login, el refresh token del primero responde 401 "Refresh token revocado". **CERRADO**.
- **T1.5 (S-22 CORS hardcoded):** `CorsConfig` y `SecurityConfig` leen `app.cors.allowed-origins` (CSV) con default `http://localhost:4200`. Filtra origins desconocidos (curl con `Origin: http://malicious.example.com` devuelve `403 Invalid CORS request`) y soporta wildcard de puerto `host:*`. **MITIGADO PARCIAL** — la estructura ya es prod-ready, pero falta crear `application-prod.properties` (T2.1) que sobreescriba con solo el dominio de producción.

| Severidad | Pre-S1 | Cerrados S1 | Nuevos S1 | Restantes post-S1 |
|---|---|---|---|---|
| 🔴 Crítico | 1 (S-2) + 1 (S-7 hotfix) | 0¹ | 0 | 1-2² |
| 🟠 Alto | 5 (S-7, S-8, S-9, S-10, S-11, S-14) | 0 | 0 | 5 |
| 🟡 Medio | 8 (S-17, S-18, S-19, S-20, S-21, S-22, S-23, S-24) | **3** (S-17, S-20, S-22 parcial) | 0 | 5-6³ |
| 🔵 Defensa | 5 (S-25, S-26, S-27, S-28, S-30) | **1** (S-26) | **1** (S-33) | 5 |
| **Total** | **18-19** | **4** | **1** | **15-16** |

¹ Asumo que el hotfix S-7 (LogController) ya quedó cerrado en el pre-Sprint 1 (no era parte de Sprint 1; estaba marcado como "hotfix S0" en el informe anterior). Si NO se aplicó, sigue 🔴 ABIERTO. Verificar con `rg "obtenerPorEntidad" controller/LogController.java -A2`.

² S-2 (`.env` con secrets) sigue abierto: el `.env` contiene la DB password hosting compartido y el `JWT_SECRET` HS512. Plan Sprint 2.

³ S-22 cuenta como mitigado parcial (estructura sí, application-prod.properties no existe todavía).

---

## Tabla diff cumulativa (estado original → post-S0 → post-S1)

Solo se listan los IDs con cambio o relevantes para el sprint. Resto se considera estable contra el informe pre-S1.

| ID | Severidad | Pre-S0 | Post-S0 | **Post-S1** | Cita / nota |
|---|---|---|---|---|---|
| S-1 | 🔴 | ABIERTO | CERRADO | CERRADO | sin cambios — ya cerrado en S0 |
| S-2 | 🔴 | ABIERTO | ABIERTO | **ABIERTO** | `.env` con `JWT_SECRET` y `DB_PASS` siguen en disco. Sprint 2. |
| S-3 | 🔴 | ABIERTO | CERRADO | CERRADO | sin cambios |
| S-4 | 🔴 | ABIERTO | CERRADO | CERRADO | sin cambios |
| S-5 | 🔴 | ABIERTO | CERRADO | CERRADO | sin cambios |
| S-6 | 🔴 | ABIERTO | MITIGADO PARCIAL | MITIGADO PARCIAL | sin cambios |
| S-7 | 🔴/🟠 | ABIERTO | ABIERTO (hotfix) | **VERIFICAR** | NO tocado por Sprint 1 (pertenecía a hotfix S0). Si no se aplicó: 🔴. |
| S-8 | 🟠 | ABIERTO | ABIERTO | **ABIERTO** | `JwtAuthenticatorFilter:124-132` mantiene fallback `?token=` en SSE. Sprint posterior. |
| S-9 | 🟠 | ABIERTO | ABIERTO | **ABIERTO** | `application.properties:23-24` sigue con `ddl-auto=update` + `show-sql=true`. Sprint 2. |
| S-10 | 🟠 | ABIERTO | ABIERTO | **ABIERTO** | DevTools en runtime. Sprint 2. |
| S-11 | 🟠 | ABIERTO | ABIERTO | **ABIERTO** | Sin Bucket4j / RateLimitFilter. Sprint 4. |
| S-12 | 🟠 | ABIERTO | CERRADO | CERRADO | sin cambios |
| S-13 | 🟠 | ABIERTO | CERRADO | CERRADO | sin cambios |
| S-14 | 🟠 | ABIERTO | ABIERTO | **ABIERTO** | ImagenController sin scope/cuota. Sprint 4. |
| S-15 | 🟠 | ABIERTO | CERRADO | CERRADO | sin cambios |
| S-16 | 🟠 | ABIERTO | CERRADO | CERRADO | sin cambios |
| **S-17** | 🟡 | ABIERTO | ABIERTO | **CERRADO** ✅ | `RefreshTokenRequest.java` eliminada (verificado `grep` 0 matches). `/auth/refresh` solo `@CookieValue`. Frontend `auth.service.ts:75-82` llama con `withCredentials: true` y body `{}`. **0 ocurrencias** de `setItem.*refresh` o `'refresh_token'` en `front-web/src` (verificado). |
| S-18 | 🟡 | ABIERTO | ABIERTO | ABIERTO | Sprint 4. |
| S-19 | 🟡 | ABIERTO | ABIERTO | ABIERTO | Sprint 4. |
| **S-20** | 🟡 | ABIERTO | ABIERTO | **CERRADO** ✅ | `AuthController.addRefreshTokenCookie:163-171` con `ResponseCookie.from(...).httpOnly(true).secure(true).sameSite("Strict").path("/auth/refresh")`. Curl confirma headers exactos. Cookie de logout también idéntica (l. 174-183). |
| S-21 | 🟡 | ABIERTO | ABIERTO | ABIERTO | `hs_err_pid*.log` en disco. Sprint 2. |
| **S-22** | 🟡 | ABIERTO | ABIERTO | **MITIGADO PARCIAL** 🟡→🔵 | Estructura cerrada: `CorsConfig` y `SecurityConfig` leen `app.cors.allowed-origins` (CSV) vía `@Value` con default `http://localhost:4200`. `application.properties:51` define `app.cors.allowed-origins=http://localhost:*,${app.frontend-url}`. Curl rechaza orígenes ajenos. **Pendiente Sprint 2:** crear `application-prod.properties` con `app.cors.allowed-origins=https://compapptition.com` (sin localhost). Hasta que exista, en prod activarías el perfil prod y tendrías una propiedad nula → CORS abierto a nada. Es decir: **ya no hay regresión bloqueante**, pero el sprint no ha completado el ítem porque eso vive en Sprint 2. |
| S-23 | 🟡 | ABIERTO | ABIERTO | ABIERTO | Sprint 4. |
| S-24 | 🟡 | ABIERTO | ABIERTO | ABIERTO | Sprint 4. |
| S-25 | 🔵 | ABIERTO | ABIERTO | ABIERTO | Sprint 4. |
| **S-26** | 🔵 | ABIERTO | ABIERTO | **CERRADO** ✅ | `AuthService.login:122` invoca `revocarTodosPorUsuario(usuario)` ANTES de `buildAuthResponse(usuario, rolesCompeticion)`. Orden correcto (revoca ANTES de crear el nuevo). Verificación funcional curl: 2 logins consecutivos → primer refresh devuelve 401 "Refresh token revocado". |
| S-27 | 🔵 | ABIERTO | ABIERTO | ABIERTO | Sprint 4. |
| S-28 | 🔵 | ABIERTO | ABIERTO | ABIERTO | Sprint 4. |
| S-29 | 🔵 | ABIERTO | CERRADO | CERRADO | sin cambios |
| S-30 | 🔵 | ABIERTO | ABIERTO | ABIERTO | Sprint 2. |
| S-31 | 🟠 | nuevo S0 | ABIERTO (hotfix) | **VERIFICAR** | NO tocado por Sprint 1. Si no se aplicó hotfix: 🟠 ABIERTO. |
| S-32 | 🔵 | nuevo S0 | ABIERTO | **ABIERTO** | sin cambios. |
| **S-33** | 🔵 | — | — | **NUEVO** ⚠️ | Path cookie `/auth/refresh` impide enviar cookie a `POST /auth/logout` desde el navegador → revocación server-side se salta en logout normal. Ver detalle abajo. |

**Cumulativo desde el informe original (S0+S1):**
- **Cerrados:** 11 (S0) + 4 (S1) = **15** de 30 originales (más S-29).
- **Abiertos:** 13 originales (S-2, S-7, S-8, S-9, S-10, S-11, S-14, S-18, S-19, S-21, S-23, S-24, S-25, S-27, S-28, S-30) + 1 nuevo S0 (S-31) + 1 nuevo S0 (S-32) + 1 nuevo S1 (S-33) = **17 abiertos**.
- **Mitigados parciales:** S-6, S-22.

---

## Hallazgos NUEVOS post-Sprint 1

### S-33 🔵 Defensa en profundidad — Cookie `Path=/auth/refresh` impide enviar `refresh_token` a `POST /auth/logout`

**Categoría:** OWASP A02 / A07 — gestión de sesión (revocación incompleta)
**Ubicación:** `controller/AuthController.java:108-119` (logout endpoint en `/auth/logout`) y `addRefreshTokenCookie:168` (cookie con `Path=/auth/refresh`)

**Descripción:**
Sprint 1 endurece la cookie `refresh_token` con `Path=/auth/refresh` para que NO se filtre al resto de la API. Excelente decisión. Sin embargo, el endpoint `POST /auth/logout` está en una ruta distinta (`/auth/logout`), y la regla de path del navegador es prefix match: la cookie con `Path=/auth/refresh` solo se envía a URLs cuyo path empiece por exactamente `/auth/refresh`. **El navegador no enviará la cookie a `/auth/logout`**.

Consecuencia: cuando el frontend llama a `auth.logout()` (`auth.service.ts:84-95`), el `@CookieValue(name="refresh_token", required=false)` en `AuthController.logout` recibe `null`, el bloque `if (cookieRefreshToken != null)` se salta y `authService.logout(...)` (que marca `revocado=true` en BD) **nunca se ejecuta**. El `Set-Cookie` que limpia la cookie sí llega y el frontend olvida la sesión, pero **el refresh token sigue vivo en BD durante 7 días**.

**Impacto real:** bajo. El sprint cubre el peor escenario (`AuthService.login` revoca al re-loggear, y el access token solo dura 15 min). Pero:
- Un atacante que haya conseguido el refresh token (p.ej. lo capturó de la respuesta JSON antes de Sprint 1, o tiene acceso al log del backend) lo conserva válido hasta 7 días tras un logout aparentemente exitoso.
- Si el usuario hace logout pero NO vuelve a iniciar sesión, el atacante puede usar ese refresh durante toda la vida del token.
- Rompe la mental model "logout = revoca server-side" que el código de `AuthService.logout` da a entender.

**Vector de ataque (oportunidad, no exploit puro):**
```
1. Usuario en cibercafé hace login (cookie refresh emitida).
2. Atacante con acceso al disco del cliente o a la BD lee el refresh_token (UUID).
3. Usuario hace "Logout". El navegador limpia el Set-Cookie (cookie eliminada),
   pero NO envía la cookie original al backend (Path mismatch).
4. authService.logout NO se ejecuta. RefreshToken.revocado sigue false en BD.
5. Atacante usa el UUID:
     curl -X POST http://api/auth/refresh -H "Cookie: refresh_token=<uuid>"
   → 200 OK con nuevo accessToken válido + nueva cookie.
```

**Mitigación propuestas (elegir UNA):**

**Opción A — Path `/auth` (recomendada, mínimo invasiva):**
Cambia `REFRESH_COOKIE_PATH` de `/auth/refresh` a `/auth`. El navegador envía la cookie a `/auth/refresh` y `/auth/logout` (los dos endpoints que la consumen). No la envía al resto de la API (que está fuera de `/auth/`). Coste: una palabra.

```java
// AuthController.java
private static final String REFRESH_COOKIE_PATH = "/auth";   // antes: "/auth/refresh"
```

Pros: corrige el bug sin tocar nada más; sigue siendo restrictivo respecto a `/competiciones`, `/usuarios`, etc. Contras: la cookie también se envía a `/auth/login`, `/auth/registro`, `/auth/recuperar-password`, `/auth/reset-password` — todos endpoints donde NO se usa, pero tampoco se hace nada con ella. Bajo riesgo: ninguno de esos endpoints tiene `@CookieValue("refresh_token")`.

**Opción B — Mover logout a `/auth/refresh/logout`:**
```java
@PostMapping("/refresh/logout")     // antes: "/logout"
public ResponseEntity<...> logout(...) { ... }
```
y actualizar `auth.service.ts:88` a `${this.API_URL}/refresh/logout`. Mantiene la cookie estrictamente confinada a `/auth/refresh*`. Coste: 2 líneas + revisar Postman/Newman.

**Opción C — Revocar refresh por contenido (UUID en body) en logout:**
Reabre el agujero que Sprint 1 cerró. **NO recomendada**.

**Esfuerzo:** XS (5 min, opción A). Necesita re-test funcional: hacer login → logout → comprobar que el refresh token queda `revocado=true` en BD.

**Tests afectados:** ninguno (no hay test E2E de logout que verifique BD). Recomendado añadir uno.

---

## Verificación funcional con curl (localhost:8080)

Ejecutadas durante esta auditoría, todas confirmadas OK:

```bash
# 1. /auth/refresh sin cookie → 401
curl -i -X POST http://localhost:8080/auth/refresh
# HTTP/1.1 401, body: "Refresh token no proporcionado"   ✅

# 2. /auth/refresh con cookie inválida → 401
curl -i -X POST http://localhost:8080/auth/refresh -H "Cookie: refresh_token=invalid-uuid-here"
# HTTP/1.1 401, body: "Refresh token inválido"   ✅

# 3. /auth/registro emite cookie endurecida
curl -i -X POST http://localhost:8080/auth/registro -H "Content-Type: application/json" -d '{...}'
# Set-Cookie: refresh_token=<uuid>; Path=/auth/refresh; Max-Age=604800;
#             Expires=...; Secure; HttpOnly; SameSite=Strict   ✅

# 4. /auth/refresh con cookie válida → rota refresh y emite nueva cookie
curl -i -X POST http://localhost:8080/auth/refresh -H "Cookie: refresh_token=<valid>"
# 200 OK + nuevo Set-Cookie con UUID nuevo + accessToken nuevo  ✅

# 5. login revoca refresh tokens previos (T1.4)
# Login 1 → refresh A. Login 2 → refresh B. Refresh con A:
curl -i -X POST http://localhost:8080/auth/refresh -H "Cookie: refresh_token=<A>"
# 401 "Refresh token revocado"   ✅

# 6. CORS — origen ajeno bloqueado
curl -i -X GET http://localhost:8080/auth/login -H "Origin: http://malicious.example.com"
# 403 "Invalid CORS request"   ✅

# 7. CORS — wildcard de puerto en localhost funciona (dev)
curl -i -X OPTIONS http://localhost:8080/auth/login \
     -H "Origin: http://localhost:65535" -H "Access-Control-Request-Method: POST"
# 200 + Access-Control-Allow-Origin: http://localhost:65535   ✅

# 8. logout sin cookie → 200 + cookie clearing (idempotente, OK)
curl -i -X POST http://localhost:8080/auth/logout
# 200 + Set-Cookie: refresh_token=; Max-Age=0   ⚠️ ver S-33
```

---

## Verificación estática del código

```bash
# RefreshTokenRequest erradicada del repo (T1.2):
rg "RefreshTokenRequest" <repo-codigo>/api/src
# 0 matches   ✅

# Frontend no persiste refresh en localStorage (T1.2 cliente):
rg "setItem.*refresh|'refresh_token'|REFRESH_TOKEN_KEY" \
   <repo-codigo>/front-web/src
# 0 matches   ✅

# revocarTodosPorUsuario invocado en login (T1.4):
rg "revocarTodosPorUsuario" <repo-codigo>/api/src/main/java
# AuthService.java:122 (login)        ✅
# AuthService.java:265 (resetPassword)  ya estaba
# UsuarioService.java:137,152 (cambiarPassword, desactivar)  ya estaba

# CSV de origins propagado a ambas clases (T1.5):
rg "app.cors.allowed-origins" <repo-codigo>/api
# CorsConfig.java:29       @Value default "http://localhost:4200"   ✅
# SecurityConfig.java:67   @Value default "http://localhost:4200"   ✅
# application.properties:51 valor "http://localhost:*,${app.frontend-url}" ✅
```

---

## Lo que está sólido en Sprint 1

1. **Cookie endurecida estilo "spec book".** `ResponseCookie.from(...)` con los 4 atributos correctos (`HttpOnly`, `Secure`, `SameSite=Strict`, `Path` restringido). Mejor implementación que `Cookie` de javax/servlet legacy. La constante `REFRESH_COOKIE_PATH` centraliza el valor — un único punto a modificar para arreglar S-33.

2. **Refresh token contract limpio en server.** `@CookieValue(required=false)` + check explícito de `null`/blank → 401 con mensaje claro. Imposible para un cliente "olvidarse" de la cookie y mandar refresh por body.

3. **Login revoca antes de crear (T1.4).** Orden correcto. Verificado experimentalmente. Sin race condition: el `revocarTodosPorUsuario` afecta a tokens preexistentes; el nuevo se crea después.

4. **CORS configurable y restrictivo.** `CorsConfig` (filtro de máxima prioridad) y `SecurityConfig` (Spring Security CorsConfigurationSource) leen LA MISMA propiedad. No hay desincronización. El soporte `host:*` para wildcard de puerto evita usar `allowedOriginPatterns` (que es más permisivo que `allowedOrigins` y aceptaría `*.example.com` por accidente).

5. **Frontend alineado.** `auth.service.ts:54,63,77,88` envían los 4 endpoints (`login`, `registro`, `refresh`, `logout`) con `withCredentials: true`. Body de `/refresh` es `{}`. No queda código que lea `response.refreshToken` para guardarlo (verificado).

6. **JavaDoc actualizado.** Las constantes y métodos privados de `AuthController` documentan POR QUÉ las decisiones (`Path=/auth/refresh` "no se filtra al resto de la API"; comentarios sobre cierre de S-17, S-20, S-26).

## Lo que conviene revisar antes de cerrar el sprint

1. **Hotfix S-33 (5 min).** Cambiar `REFRESH_COOKIE_PATH` a `/auth`. Ver opción A arriba. Sin esto, `logout` no revoca server-side y el token vive 7 días. Justificación adicional: el JavaDoc de `addRefreshTokenCookie` afirma "no se filtra al resto de la API" — `/auth` sigue cumpliéndolo (todo lo demás está bajo `/competiciones`, `/usuarios`, etc.).

2. **Verificar que el `AuthResponse.refreshToken` que sigue serializándose en el JSON no se loguea por error.** Aunque el frontend ya no lo guarda, está en la red y en cualquier middleware que loguee bodies (Postman, proxy de debug). No es crítico, pero como cleanup posterior se podría:
   - Eliminar el campo `refreshToken` del DTO (la cookie ya lo lleva).
   - O al menos marcarlo `@JsonInclude(NON_NULL)` y solo poblarlo si la petición no es desde un navegador (caso clientes nativos futuros).
   No es Sprint 1 strictly speaking — anótalo para Sprint posterior si quieres.

3. **Hotfixes pendientes del informe S0 que NO eran Sprint 1:**
   - **S-7** (LogController.obtenerPorEntidad sin `hasRole('ADMIN_SISTEMA')`).
   - **S-31** (CompeticionService.obtenerInscritosDetalle leakea `codigoInvitacion`).
   El informe post-S0 los marcaba como hotfixes obligatorios antes de cerrar Sprint 0. **No se han verificado en esta re-auditoría.** Si no se aplicaron antes de Sprint 1, siguen abiertos. Ejecutar:
   ```bash
   rg "obtenerPorEntidad" <repo-codigo>/api/src/main/java/com/compapptition/api/controller/LogController.java -B2
   # Esperado: @PreAuthorize("hasRole('ADMIN_SISTEMA')")
   rg "obtenerInscritosDetalle" <repo-codigo>/api/src/main/java/com/compapptition/api/service/CompeticionService.java -A5
   # Esperado: filtro codigoInvitacion = null si !puedeGestionarPlantilla
   ```
   Si el sprint 1 los arrastró, no es regresión, es deuda heredada. Pero son los siguientes en la cola.

---

## Recomendaciones para Sprint 2 (Producción + secrets)

Basadas en el plan original y el estado actual:

### Bloqueantes (no abrir a usuarios reales sin esto)

1. **T2.1 — Crear `application-prod.properties`.** Sobreescribe:
   - `spring.jpa.hibernate.ddl-auto=validate` (S-9; nunca `update` en prod).
   - `spring.jpa.show-sql=false` (S-9).
   - `spring.jpa.properties.hibernate.format_sql=false`.
   - `logging.level.com.compapptition.api=INFO` (S-30).
   - `logging.level.org.springframework.security=WARN` (S-30).
   - `app.cors.allowed-origins=https://compapptition.com` (S-22; sin `localhost`).
   - Confirmar arranque con `--spring.profiles.active=prod` antes de exponer.

2. **T2.2 — Rotar `JWT_SECRET` y DB password.** El `.env` actual contiene `JWT_SECRET=<JWT_SECRET_REDACTED>` y `DB_PASS=<DB_PASS_REDACTED>` (ver D31, valores reales redactados). La rotación efectiva se ejecuta en el momento del despliegue beta 0.0.1 para no invalidar las sesiones de pruebas internas en curso. Comando preparado:
   ```bash
   openssl rand -base64 64    # nuevo JWT_SECRET
   # Cambiar password en panel del hosting MySQL
   # Reiniciar API → todos los users re-login
   ```

3. **T2.3 — Mover secrets fuera del filesystem del repo.** Aunque `.env` está en `.gitignore`, sigue al lado del código. Opciones:
   - `~/.compapptition/api.env` y `spring.config.import=optional:file:${user.home}/.compapptition/api.env[.properties]`.
   - Variables de entorno del PaaS (Render, Railway, hosting compartido VPS systemd unit).

4. **T2.4 — Limpiar `hs_err_pid*.log` y `replay_pid*.log` del repo (S-21).** Bajo impacto pero contienen stack traces internos.

5. **T2.5 — Quitar DevTools del JAR de producción (S-10).** En `pom.xml`, asegurar `<scope>runtime</scope>` y `<optional>true</optional>` en `spring-boot-devtools`. Verificar que `mvn package -DskipTests` produce un JAR sin DevTools en `BOOT-INF/lib/`.

### Importantes (mejor antes de pruebas, pero no bloqueante)

6. **Hotfix S-33** (este sprint): `REFRESH_COOKIE_PATH = "/auth"`.

7. **Si quedaron pendientes S-7 y S-31** del hotfix S0, integrarlos en el commit de cierre de Sprint 1 o como primer commit de Sprint 2.

### Defensa en profundidad (Sprint 4)

- S-11 rate-limit en `/auth/login`, `/auth/registro`, `/auth/recuperar-password` (Bucket4j).
- S-8 access token en cookie HttpOnly y eliminar `?token=` SSE (depende del switch FE).
- S-25 headers de seguridad: `Strict-Transport-Security`, `Content-Security-Policy`.

---

## Métrica final post-Sprint 1

- **Cerrados Sprint 1:** 4 (S-17, S-20, S-22 estructural, S-26) + verificación funcional.
- **Nuevos Sprint 1:** 1 (S-33 cookie path/logout incoherente, 🔵 defensa en profundidad).
- **Severidad veredicto cliente:** **🟠** (los altos restantes son del Sprint 2: secrets en `.env`, ddl-auto=update en prod, DevTools en runtime).
- **Listo para abrir a usuarios reales:** **NO**. Requiere Sprint 2 completo (especialmente rotación de `JWT_SECRET` y `application-prod.properties`).
- **Listo para empezar Sprint 2:** **SÍ**, idealmente con el hotfix S-33 incluido en el commit de cierre de Sprint 1 (5 min).

## Apéndice — Archivos clave revisados

| Archivo | Líneas relevantes | Estado |
|---|---|---|
| `controller/AuthController.java` | 65-72 (login), 85-98 (refresh), 108-119 (logout), 156-183 (cookies) | ✅ Sprint 1 OK; cookie path `/auth/refresh` ver S-33 |
| `service/AuthService.java` | 100-126 (login + revocación), 140-179 (refresh), 188-196 (logout) | ✅ Sprint 1 OK |
| `config/CorsConfig.java` | 29-35 (constructor con @Value), 57-69 (matching) | ✅ Sprint 1 OK |
| `config/SecurityConfig.java` | 67-68 (allowedOriginsCsv), 96-113 (corsConfigurationSource) | ✅ Sprint 1 OK |
| `resources/application.properties` | 51 (`app.cors.allowed-origins=http://localhost:*,${app.frontend-url}`) | ✅ Sprint 1 OK; falta `application-prod.properties` (Sprint 2) |
| `repository/RefreshTokenRepository.java` | 41-42 (`@Modifying revocarTodosPorUsuario`) | ✅ Sin cambios; consumido por login ahora |
| `front-web/src/app/core/services/auth.service.ts` | 75-82 (refreshToken con `withCredentials:true`, body `{}`) | ✅ Alineado Sprint 1 |
| `front-web/src/app/core/interceptors/refresh.interceptor.ts` | 27-90 (single-flight pattern) | ✅ Sin tocar; sigue funcionando con nuevo flujo |
| `dto/auth/RefreshTokenRequest.java` | — | ✅ ELIMINADA |
| `dto/auth/AuthResponse.java` | 22-23 (refreshToken sigue en JSON) | ⚠️ Defensa en profundidad — anotación posterior, no Sprint 1 |
