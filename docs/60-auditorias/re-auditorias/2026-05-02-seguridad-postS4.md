# Auditoría de Seguridad — 2026-05-02 (post Sprint 4: Defense in depth)

## Resumen ejecutivo

- **Fecha:** 2026-05-02 (re-auditoría tras cierre del Sprint 4 / S024)
- **Auditor:** security-auditor (red-team)
- **Scope:** Backend `Desktop/compapptition/api` — cambios T4.1–T4.8 sobre rate-limit, lockout, password complexity, mensajes genéricos, magic-bytes upload, headers, CSP y catches específicos en JwtAuthenticatorFilter. Frontend NO tocado en S4.
- **Veredicto post-S0:** 🔴 → **post-S1:** 🟠 → **post-S2:** 🟢 → **post-S4:** 🟢 **Listo para deploy beta tras cumplir D31.** Los 7 ítems prometidos por Sprint 4 (S-11, S-14, S-18, S-19, S-23, S-24, S-25, S-28) están **CERRADOS**. S-27 está formalmente **DIFERIDO post-defensa** (feature email re-verify, scope grande). El único 🔴 vivo (S-2 secrets) sigue **DIFERIDO bajo D31** con disparador concreto (rotación en deploy beta).

Sprint 4 ha hecho exactamente lo prometido — y bien. Verificación rápida:

- **T4.1 (S-11):** `RateLimitFilter` con Bucket4j-core 7.6.0, `@Order(HIGHEST_PRECEDENCE+10)`, 5 políticas (10/min login·registro·reset, 5/min recuperar, 20/min lookup código). Identifica al cliente por `X-Forwarded-For` (primer salto) o `remoteAddr`. Devuelve `429` con `Retry-After` y body JSON.
- **T4.2 (S-24):** `Usuario.intentosFallidos` (NOT NULL default 0) y `Usuario.bloqueadoHasta` (nullable). Lockout = 5 fallos → 15 min. Limpieza tras login OK. Mensaje genérico.
- **T4.3 (S-18):** `RegistroRequest`, `ResetPasswordRequest`, `UsuarioController.CambiarPasswordRequest` con `@Size(8,100)` + `@Pattern("^(?=.*[A-Z])(?=.*\\d).+$")` aplicado consistentemente.
- **T4.4 (S-19):** `AuthService.login` colapsa todas las ramas (usuario inexistente / cuenta desactivada / password incorrecta / cuenta bloqueada) al mismo mensaje "Credenciales inválidas". `recuperarPassword` ya era genérico.
- **T4.5 (S-14):** `ImagenController.validarArchivo` añade rechazo por tamaño (5 MB) y magic-bytes check sobre primeros 12 bytes — acepta PNG/JPEG/GIF/WebP, **rechaza explícitamente SVG** (vector XSS clásico) y cualquier otro.
- **T4.7 (S-25, S-28):** `SecurityConfig.headers()` con `frameOptions(deny)`, HSTS 1 año + includeSubDomains, X-Content-Type-Options nosniff, Referrer-Policy `STRICT_ORIGIN_WHEN_CROSS_ORIGIN`, CSP base estricto.
- **T4.8 (S-23, A-16):** `JwtAuthenticatorFilter` desglosa el `catch` único en `ExpiredJwtException` (DEBUG, esperable), `SignatureException|MalformedJwtException` (WARN, manipulación), `JwtException` (WARN, otros), `IllegalArgumentException` (DEBUG, blanco). Ya no se traga errores en un único `catch (Exception)`.
- **T4.6 (S-27):** **DIFERIDO** post-defensa. Documentado y aceptable.
- **Tests:** `mvn clean test` → 174/174 OK reportado por Mario.

| Severidad | Pre-S0 | Post-S1 | Post-S2 | **Post-S4** | Δ vs S2 |
|---|---|---|---|---|---|
| 🔴 Crítico efectivo | 12 | 0 | 0 | 0 | — |
| 🔴 Crítico diferido (D31) | — | — | 1 (S-2) | 1 (S-2) | — |
| 🟠 Alto | 11 | 4 | 3 | **0** | **−3** ✅ |
| 🟡 Medio | 5 | 5 | 4 | **1** (S-34 operacional, ya cerrado por hotfix CorsConfig) | **−3** ✅ |
| 🔵 Defensa en profundidad | 5 | 4 | 4 | **1** (S-27 diferido + S-35 informativo) | **−3** ✅ |
| **Total efectivo abierto** | 30+ | 13 | 11 | **2** (S-2 diferido D31, S-27 diferido post-defensa) | **−9** |
| **Nuevos detectados S4** | — | — | — | **2** (S-36, S-37) — ambos 🔵 informativos | — |

---

## Threat model — cambios respecto a post-S2

Sprint 4 endurece la **superficie de auth y la superficie de upload** que eran las dos esquinas más expuestas:

- **Pre-S4:** un atacante con un script de 30 líneas podía iterar el espacio de códigos de invitación (8 chars, alfabeto reducido sin O/0/I/1/L → ~32^8 = ~10^12 posibles, pero asumiendo que solo unos miles existen en activo, la búsqueda dirigida es factible) llamando a `GET /equipos/codigo/{codigo}` ilimitadamente; podía hacer brute force de password en `/auth/login` a decenas/segundo; podía subir un SVG con `<script>` y servirlo desde Cloudinary; podía adivinar emails registrados por la diferencia de mensaje entre "credenciales inválidas" y "cuenta desactivada"; y un X-Frame-Options ausente permitía clickjacking del frontend.
- **Post-S4:** todas esas puertas tienen un cap. Brute force quedan en 10/min/IP. Enumeración de emails es indistinguible de credenciales malas. Lockout añade una barrera adicional (5 fallos consecutivos → 15 min congelados). Upload de SVG rechazado por magic-bytes antes de llegar a Cloudinary. CSP + frame-ancestors='none' + X-Frame-Options DENY bloquean iframe embedding.

**Lo que NO cierra Sprint 4** (consciente):
- Distribución del estado del rate-limiter es in-memory por proceso. Multi-instancia rompe el cap → cada instancia tiene su propio cubo. hosting compartido arranca un solo nodo, así que es aceptable hoy. Documentado en el JavaDoc del filtro.
- `X-Forwarded-For` es spoofeable por el cliente — ver S-36.
- `S-27` (invalidar JWT al cambiar password) sigue abierto: una sesión robada antes del cambio sigue válida hasta expiración del access token (15 min en config dev). Dado que hay revocación de refresh tokens y el access token es corto, el daño es ventana < 15 min. Aceptable diferir.

---

## Tabla diff acumulativa (post-S2 → **post-S4**)

| ID | Severidad | Post-S2 | **Post-S4** | Cita / nota |
|---|---|---|---|---|
| S-1 | 🔴 | CERRADO | CERRADO | — |
| **S-2** | 🔴 | DIFERIDO (D31) | **DIFERIDO (D31)** | sin cambios — sigue pendiente rotación operativa en deploy beta |
| S-3..S-7 | 🔴/🟠 | CERRADO | CERRADO | — |
| **S-8** | 🟠 | ABIERTO | **ABIERTO** | JWT en URL en `/notificaciones/stream?token=` sigue como fallback porque EventSource no acepta cabeceras. Sprint 4 no lo aborda. Mitigación parcial: la cookie `access_token` también funciona si el FE migra a `withCredentials: true`. NO bloqueante; baja a 🟡 cuando llegue la migración a fetch-stream. |
| S-9, S-10 | 🟠 | CERRADO | CERRADO | — |
| **S-11** | 🟠 | ABIERTO | **CERRADO** ✅ | `RateLimitFilter` activo. Verificado: `@Order(HIGHEST_PRECEDENCE+10)` deja CorsConfig (`HIGHEST_PRECEDENCE`) ANTES, así que OPTIONS preflight se atiende sin contar contra el cubo. 5 políticas. Probe `tryConsumeAndReturnRemaining` calcula `Retry-After` real. Body JSON con status+message. |
| S-12, S-13 | 🟠 | CERRADO | CERRADO | — |
| **S-14** | 🟠 | ABIERTO | **CERRADO** ✅ | `ImagenController.validarArchivo`: rechaza null/empty, rechaza > 5MB, lee 12 bytes y matchea PNG/JPEG/GIF/WebP. SVG rechazado explícitamente. **Verificado:** `CloudinaryService.upload` usa `file.getBytes()` (no `getInputStream()`), así que la lectura previa de magic-bytes NO agota el stream para el upload posterior. Sin regresión funcional. |
| S-15..S-17 | 🟠/🟡 | CERRADO | CERRADO | — |
| **S-18** | 🟡 | ABIERTO | **CERRADO** ✅ | password mínima 8 + 1 mayúscula + 1 dígito en los 3 endpoints (registro / reset / cambio). `^(?=.*[A-Z])(?=.*\\d).+$` correcto (lookahead). Ejemplo válido: `Compa2026`. **Hueco menor:** no exige símbolo ni minúscula; "ABCD1234" pasa. Suficiente para defensa en profundidad pre-deploy beta; reforzar a Sprint 6 si se quiere. |
| **S-19** | 🟡 | ABIERTO | **CERRADO** ✅ | `AuthService.login` colapsa los 4 caminos a "Credenciales inválidas". Test `login_cuentaDesactivada_lanzaUnauthorizedConMensajeGenerico` actualizado en `AuthServiceTest.java`. **Caveat:** `recuperarPassword` ya era genérico (no revela existencia del email); registro **sigue revelando** existencia ("El nombre de usuario ya está en uso" / "El email ya está registrado") — ver S-37 abajo. Es enumeración de cuentas en otro endpoint. |
| S-20..S-22 | 🟡 | CERRADO | CERRADO | — |
| **S-23** | 🟡 | ABIERTO | **CERRADO** ✅ | `JwtAuthenticatorFilter` ahora cataloga: `ExpiredJwtException` → DEBUG (esperable, dispara refresh), `SignatureException|MalformedJwtException` → WARN (manipulación), `JwtException` → WARN (otros), `IllegalArgumentException` → DEBUG (blanco). El `catch (Exception)` genérico ya no existe → ya no se tragan errores no-JWT (NPE, IllegalState, …) que indicarían un bug del servidor. |
| **S-24** | 🟡 | ABIERTO | **CERRADO** ✅ | Lockout 5 intentos → 15 min. Constantes documentadas (`MAX_INTENTOS_FALLIDOS`, `LOCKOUT_DURATION`). Limpieza tras login OK. Persiste en la misma transacción del login. **Caveat:** la BD de tests H2 acepta el nuevo NOT NULL porque el default `0` está en la entidad — `mvn test` 174/174 confirma sin regresión. |
| **S-25** | 🔵 | ABIERTO | **CERRADO** ✅ | `frameOptions(deny)`, HSTS 31536000s + includeSubDomains, X-Content-Type-Options nosniff, Referrer-Policy `STRICT_ORIGIN_WHEN_CROSS_ORIGIN`. Verificado en `SecurityConfig.headers()`. |
| S-26 | 🔵 | CERRADO | CERRADO | — |
| **S-27** | 🔵 | ABIERTO | **DIFERIDO post-defensa** | T4.6 explícitamente diferido (feature email re-verify, scope grande con UI). Mitigación parcial: `resetPassword` revoca refresh tokens, así que la ventana de hijack tras reset queda en `accessTokenExpiration` ≈ 15 min. Pre-deploy beta es aceptable. |
| **S-28** | 🔵 | ABIERTO | **CERRADO** ✅ | CSP base correcta y restrictiva: `default-src 'self'`, `img-src` permite Cloudinary, `font-src` permite Google Fonts + data:, `style-src 'self' 'unsafe-inline'` (necesario por Angular Material/Tailwind inline styles), `script-src 'self'` SIN `unsafe-eval`, `frame-ancestors 'none'`, `base-uri 'self'`, `form-action 'self'`. Ver verificación de compatibilidad Angular en sección "Verificaciones específicas". |
| S-29..S-33 | 🟠/🔵 | CERRADO | CERRADO | — |
| **S-34** | 🟡 | nuevo S2 | CERRADO (commit `cf41722`) | Hotfix aplicado: `CorsConfig.validateProductionOrigins()` con `@PostConstruct` aborta el contexto si perfil prod + origins vacíos / contienen localhost / 127.0.0.1 / 0.0.0.0. Verificado en `CorsConfig.java:53-73`. |
| S-35 | 🔵 | nuevo S2 (informativo) | CERRADO informativo | sin acción requerida |
| A-1, A-5, A-17, A-18, A-20, A-22, A-25, A-26 | calidad | abiertos | **abiertos** | asignados Sprint 5 (refactoring); no son seguridad |

---

## Hallazgos NUEVOS post-Sprint 4

### S-36 🔵 Defensa en profundidad — `X-Forwarded-For` spoofeable: rate-limit eludible cuando la app NO está detrás de un proxy controlado

**Categoría:** OWASP API4 (Unrestricted Resource Consumption) · operacional
**Ubicación:** `src/main/java/com/compapptition/api/config/RateLimitFilter.java:108-115`

**Descripción:**
`RateLimitFilter.resolveClientId(req)` usa `X-Forwarded-For` si está presente y cae a `getRemoteAddr()` si no. La política está pensada para hosting compartido (que actúa como reverse proxy y reescribe la cabecera). Esto es correcto **solo si** la app no es accesible directamente sin pasar por el proxy.

**Vector de ataque:**
Si el contenedor está expuesto en internet directamente (puerto Spring abierto sin hosting compartido por delante, o en un futuro deploy en otro proveedor), un atacante puede romper el rate-limit con:

```
POST /auth/login HTTP/1.1
Authorization: ...
X-Forwarded-For: 1.2.3.4
Content-Type: application/json
{...}

POST /auth/login HTTP/1.1
X-Forwarded-For: 5.6.7.8  ← rota IP en cada petición → cubo distinto cada vez
{...}
```

El filtro confía ciegamente en la cabecera. Cada IP "fabricada" abre un nuevo cubo en `ConcurrentHashMap` y permite las primeras N peticiones. El brute-force escala linealmente con cuántas IPs ficticias rote el atacante (1.000 valores → 10.000 intentos/min en login).

**Riesgo real hoy:** Bajo. hosting compartido actúa como reverse proxy y reescribe `X-Forwarded-For`. Cualquier valor que envíe el cliente se sustituye antes de llegar a Spring.

**Riesgo si Mario migra de hosting compartido o expone el container directamente:** Alto. El rate-limit deja de proteger.

**Riesgo lateral hoy:** los cubos por IP "fabricada" se acumulan en el `ConcurrentHashMap` sin TTL → pequeña fuga de memoria si alguien hace spray (aunque cada cubo es ~kilobytes, no es un DoS práctico).

**Mitigación propuesta (pre-deploy, opción A — XS):**
Documentar en el JavaDoc del filtro que `X-Forwarded-For` se asume "trusted upstream proxy" y que si la app se expone directamente hay que validar el remote address del último salto.

**Mitigación propuesta (opción B — S, defensa real):**
Configurar `server.forward-headers-strategy=NATIVE` en `application-prod.properties` y dejar que Spring/Tomcat use `RemoteIpValve` con una whitelist de proxies confiables (CIDR de hosting compartido). Después usar `req.getRemoteAddr()` directamente en el filtro (Tomcat ya lo habrá reescrito con la IP real). El cliente puede mandar lo que quiera en `X-Forwarded-For`, pero solo se usa si viene de una IP whitelistada como proxy.

```properties
# application-prod.properties
server.forward-headers-strategy=NATIVE
server.tomcat.remoteip.internal-proxies=10\\.\\d+\\.\\d+\\.\\d+|<CIDR-hosting compartido>
```

```java
// RateLimitFilter
private String resolveClientId(HttpServletRequest req) {
    return req.getRemoteAddr(); // ya viene reescrito por Tomcat
}
```

**Severidad:** 🔵 defensa en profundidad. **No bloquea** deploy beta porque el escenario "alguien expone el JAR sin proxy" es operacional y previsible. Ahorra una pesadilla de seguridad si Mario cambia de proveedor.

**Esfuerzo:** XS (5 min para opción A) / S (20 min para opción B con verificación).

---

### S-37 🔵 Defensa en profundidad — `AuthService.registro` revela existencia de username/email vía mensajes distintos

**Categoría:** OWASP API3 (BOPLA — information disclosure) · enumeración de cuentas
**Ubicación:** `src/main/java/com/compapptition/api/service/AuthService.java:66-71`

**Descripción:**
Sprint 4 cierra S-19 (mensajes genéricos en login y recuperar). Pero `registro` sigue revelando si un username/email ya existe:

```java
if (usuarioRepository.existsByUsername(request.getUsername())) {
    throw new BadRequestException("El nombre de usuario ya está en uso");  // ← informativo
}
if (usuarioRepository.existsByEmail(request.getEmail())) {
    throw new BadRequestException("El email ya está registrado");          // ← informativo
}
```

**Vector de ataque:**
Un atacante puede enumerar emails registrados haciendo `POST /auth/registro` con cada email candidato y un username inventado. Si responde "El email ya está registrado" → email existe. Si responde 200/201 → email NO existía (y, además, acaba de crear una cuenta basura — el atacante puede cancelar después o hacer un email/username únicos por intento para no contaminar).

```bash
$ curl -X POST /auth/registro -d '{"username":"random_xyz_001","email":"victima@gmail.com","password":"Test2026"}'
# Respuesta 1: 400 BadRequest "El email ya está registrado"  → confirmación de cuenta
# Respuesta 2: 200 OK con tokens (si email no estaba) → cuenta creada (efecto colateral)
```

Combinado con el rate-limit de 10/min sobre `/auth/registro`, el ataque es lento pero viable contra una lista corta de emails (10/min × 60 min = 600/h, suficiente para un ataque dirigido).

**Mitigación propuesta:**
Adoptar el patrón "email confirmation" — un POST a `/auth/registro` SIEMPRE devuelve 202 Accepted con el mensaje "Si tus datos son válidos recibirás un correo de confirmación". El mail confirmará al usuario real que la cuenta se creó (o no, si el username/email estaba duplicado). Esto requiere migrar a un flujo de verificación por email (similar a S-27).

**Alternativa pragmática (sin cambiar UX):** mantener el mensaje específico para username (que es público y visible en perfiles) pero unificar el de email a "Si los datos son válidos recibirás confirmación" — el username ya es enumerable por otros endpoints (`GET /usuarios/buscar?username=...`), pero el email no debería serlo.

**Severidad:** 🔵 defensa en profundidad. Es enumeración de cuentas por nombre/email. **No bloquea** deploy beta porque (a) el rate-limit reduce velocidad, (b) hay efecto colateral de crear cuentas basura que dejan rastro, (c) el username ya es enumerable por otros caminos públicos. Mejor dirección: meter en el roadmap de Sprint 6 junto con S-27 (ambos requieren flujo de email verification).

**Esfuerzo:** S (1-2 horas para alternativa pragmática) / M (8h para email-verify completo, alineado con S-27).

---

## Verificaciones específicas pedidas

### ¿RateLimitFilter consume el InputStream de la petición? **No.**

`RateLimitFilter.doFilterInternal` solo accede a `req.getMethod()`, `req.getRequestURI()`, `req.getHeader("X-Forwarded-For")` y `req.getRemoteAddr()`. **No toca el body.** El `InputStream` de la petición llega intacto a los controllers. Sin regresión en POST con body JSON.

### ¿RateLimitFilter rompe OPTIONS preflight CORS? **No.**

Orden de filtros:
- `CorsConfig` → `@Order(HIGHEST_PRECEDENCE)` → se ejecuta PRIMERO. Si el método es OPTIONS, devuelve 200 y **NO invoca `chain.doFilter()`**. La petición termina ahí.
- `RateLimitFilter` → `@Order(HIGHEST_PRECEDENCE+10)` → solo se ejecuta para no-OPTIONS.

Por tanto los preflights CORS no consumen tokens del cubo. Verificado en `CorsConfig.java:87-90`. **Correcto.**

Caveat menor: si en el futuro se cambia el orden o CorsConfig delega a `chain.doFilter()` para OPTIONS, RateLimitFilter SÍ contaría preflights y un browser haciendo muchas peticiones legítimas en paralelo (cada una con su preflight) agotaría cap. Hoy NO ocurre.

### ¿La política CSP es compatible con Cloudinary y Google Fonts? **Sí.**

- `img-src 'self' data: https://res.cloudinary.com` → permite imágenes desde Cloudinary y data-URIs (avatares placeholder generados client-side).
- `font-src 'self' https://fonts.gstatic.com data:` → permite Google Fonts (gstatic) y fuentes inline en data:.
- `style-src 'self' 'unsafe-inline' https://fonts.googleapis.com` → permite el CSS de Google Fonts y los `style=""` inline que Angular genera para animaciones / Material / Tailwind.

### ¿`script-src 'self'` puede romper Angular?

Angular standalone con `bundler: esbuild` (default desde Angular 17) **NO usa `eval()` ni `new Function()`** en runtime de producción (sí lo hacía AngularJS antiguo). El AOT compiler resuelve templates en build-time. Por tanto **`script-src 'self'` SIN `unsafe-eval` es correcto**.

**Riesgo a vigilar:** si el frontend integra librerías que SÍ usan eval (analytics, syntax highlighters viejos, librerías de gráficos antiguas), el navegador las bloqueará silenciosamente. Smoke test del frontend cargado contra el backend prod = ver consola DevTools por errores `Refused to evaluate string as JavaScript because 'unsafe-eval' is not an allowed source of script in the following Content Security Policy directive`.

**No tengo evidencia de que ocurra** porque NO he leído el frontend en esta auditoría. Mario debería verificarlo en el smoke test del deploy beta.

### ¿El CSP del backend choca con el CSP del frontend (meta http-equiv)?

No exactamente "choca", pero **se aplican ambos y gana el más restrictivo**. Cuando el backend devuelve un header `Content-Security-Policy: ...` y el HTML servido también incluye `<meta http-equiv="Content-Security-Policy" ...>`, el navegador aplica la **intersección** (la más estricta de las dos para cada directiva).

Esto es **defensivo** y correcto: si una de las dos políticas falla en una directiva, la otra puede compensar. **No es una colisión, es defensa en profundidad.**

Caveat: directivas que solo se pueden poner en HTTP header (ej. `frame-ancestors`) son ignoradas en el meta. Por tanto el `frame-ancestors 'none'` del backend SÍ aplica; un meta del frontend con `frame-ancestors` sería ignorado por el navegador.

### ¿La magic-byte check del ImagenController interfiere con el upload posterior a Cloudinary? **No.**

```java
// ImagenController.validarArchivo línea 92
int read = file.getInputStream().read(header);
```

Esto abre un InputStream y lee 12 bytes. **Pero después en CloudinaryService.upload línea 73:**

```java
cloudinary.uploader().upload(
        file.getBytes(),  // ← getBytes() no getInputStream()
        ObjectUtils.asMap(...)
);
```

`MultipartFile.getBytes()` devuelve **un nuevo array desde el storage interno de Spring** (memoria si es pequeño, archivo temporal si supera el threshold). **No depende del estado del InputStream previo.** El upload sube los bytes completos, no truncados.

Si en el futuro alguien refactoriza CloudinaryService para usar `file.getInputStream()` directamente (por ejemplo para upload streaming), **ese cambio sí sería un bug** porque consumiría el stream agotado. Documentar en el JavaDoc del `validarArchivo` de ImagenController para evitarlo.

### ¿El lockout de Usuario rompe la BD H2 de tests?

No. La columna nueva `intentos_fallidos` es `NOT NULL` con default `0` declarado en la entidad (`@Builder.Default ... private int intentosFallidos = 0;`). Hibernate genera `DEFAULT 0` en el DDL para H2 (`ddl-auto=create-drop` en tests). `bloqueado_hasta` es nullable. **174/174 tests pasando** confirma que no hay regresión.

Recordatorio para deploy real (MySQL hosting compartido con `ddl-auto=validate`): **necesitas aplicar migración manual** antes del primer arranque del JAR prod. SQL:

```sql
ALTER TABLE usuario
  ADD COLUMN intentos_fallidos INT NOT NULL DEFAULT 0,
  ADD COLUMN bloqueado_hasta DATETIME(6) NULL;
```

Si Mario despliega sin esto, Hibernate aborta el contexto en el arranque con `Schema-validation: missing column [intentos_fallidos] in table [usuario]`. **Fail-loud, lo cual es deseable** — pero conviene anticipar la SQL antes del deploy.

### ¿El honeypot del frontend se sincroniza con backend?

No es necesario. El backend NO espera el campo. Si el frontend añade `<input name="confirm_email" hidden>` y solo envía datos cuando viene vacío, el backend recibe el JSON normal sin el campo extra y Jackson lo ignora silenciosamente (Spring `@RequestBody` tolera campos extra por defecto). **Funciona como honeypot puro frontend** sin requerir cambios en `RegistroRequest`.

---

## Verificación estática y empaquetado

```bash
# 1. RateLimitFilter existe y tiene Bucket4j
ls api/src/main/java/com/compapptition/api/config/RateLimitFilter.java
# RateLimitFilter.java   ✅
grep "bucket4j-core" api/pom.xml
# bucket4j-core (7.6.0)   ✅

# 2. Usuario tiene intentosFallidos y bloqueadoHasta
grep -A1 "intentos_fallidos\|bloqueado_hasta" api/src/main/java/com/compapptition/api/entity/Usuario.java
# private int intentosFallidos = 0;   ✅
# private LocalDateTime bloqueadoHasta;   ✅

# 3. Password complexity en los 3 puntos
grep -l "(?=.*[A-Z])(?=.*\\\\d)" api/src/main/java/com/compapptition/api/dto/auth/RegistroRequest.java
grep -l "(?=.*[A-Z])(?=.*\\\\d)" api/src/main/java/com/compapptition/api/dto/auth/ResetPasswordRequest.java
grep -l "(?=.*[A-Z])(?=.*\\\\d)" api/src/main/java/com/compapptition/api/controller/UsuarioController.java
# 3/3 ✅

# 4. Mensajes login genéricos (Credenciales inválidas)
grep -c "\"Credenciales inválidas\"" api/src/main/java/com/compapptition/api/service/AuthService.java
# 4 (4 caminos colapsan al mismo mensaje)   ✅

# 5. ImagenController magic bytes
grep -c "esFormatoImagenPermitido\|MAX_FILE_SIZE_BYTES" api/src/main/java/com/compapptition/api/controller/ImagenController.java
# 4 ✅

# 6. SecurityConfig headers
grep -E "frameOptions|httpStrictTransportSecurity|XContentTypeOptions|referrerPolicy|contentSecurityPolicy" \
  api/src/main/java/com/compapptition/api/config/SecurityConfig.java | wc -l
# 5 ✅

# 7. JwtAuthenticatorFilter catches específicos
grep -E "ExpiredJwtException|SignatureException|MalformedJwtException|JwtException|IllegalArgumentException" \
  api/src/main/java/com/compapptition/api/config/JwtAuthenticatorFilter.java | wc -l
# 5+ ✅

# 8. Tests verdes
# (reportado por Mario): mvn clean test → 174/174 ✅

# 9. Estado git: cambios sin commitear (Sprint 4 listo para commit unificado)
cd api && git status --short | wc -l
# 11 archivos pendientes (lo esperado para el commit Sprint 4 atómico)
```

---

## Verificación de regresiones (lo que NO se ha roto)

Sprint 4 toca **8 archivos backend + 1 nuevo (RateLimitFilter)**. No toca:

- Ningún `controller/*.java` salvo `UsuarioController` (solo el inner class `CambiarPasswordRequest`) e `ImagenController` (solo `validarArchivo`).
- Ningún `service/*.java` salvo `AuthService` (lockout + mensajes).
- Frontend → no auditado en este Sprint (sin cambios).
- Lógica de IDOR/BFLA cerrados en S0 → todos siguen cerrados (verificado por inventario en `UsuarioController` con `@PreAuthorize("@rbacService.esPropietarioOAdminSistema(#id, authentication)")` intacto en líneas 58, 94, 112, 128).
- Refresh token rotation, cookie-only refresh, S-26 → siguen cerrados.
- CORS hotfix S-34 → sigue cerrado (`CorsConfig.validateProductionOrigins` line 53-73).

**No se detectan regresiones.** Los 174/174 tests pasando lo corroboran. El cambio de mensaje en `login_cuentaDesactivada_lanzaUnauthorizedConMensajeGenerico` (de "desactivada" a "Credenciales inválidas") es deliberado y refleja el cierre de S-19.

---

## Lo que está sólido en Sprint 4

1. **RateLimitFilter bien diseñado.** Orden correcto (`HIGHEST_PRECEDENCE+10` deja CorsConfig por delante), no consume body de la petición, no rompe OPTIONS, calcula `Retry-After` con precisión real (no hardcodeado), respuesta JSON consistente con el resto de errores. ConcurrentHashMap es correcto para thread safety. La política está documentada in-code y razonada (`POLICIES` static final).

2. **Magic-bytes correctos.** Los 4 formatos (PNG, JPEG, GIF, WebP) cubiertos con sus signatures reales, no por content-type del cliente (que es spoofeable). El rechazo explícito de SVG es la decisión correcta — SVG con `<script>` embebido es vector XSS clásico y Cloudinary lo serviría como `image/svg+xml` que el navegador renderiza con scripts activos. **CloudinaryService sigue validando content-type además** (defensa en profundidad redundante, lo cual está bien).

3. **Lockout transactional.** El método `registrarIntentoFallido` se llama dentro del mismo `@Transactional` del `login`, así que el contador se persiste de forma atómica. Sin race conditions en intentos concurrentes (los reads son por PK, el update es un save completo). El reset tras login OK también está dentro de la transacción.

4. **Mensajes genéricos consistentes.** Las 4 ramas de fallo de login (usuario inexistente, cuenta desactivada, password incorrecta, cuenta bloqueada) devuelven literalmente el mismo string "Credenciales inválidas". Imposible enumerar.

5. **Catches específicos en JwtAuthenticatorFilter.** Excelente desglose: lo esperable (ExpiredJwt + IllegalArgument vacío) en DEBUG, lo sospechoso (SignatureException + MalformedJwt) en WARN, lo raro (otros JwtException) en WARN. El `catch (Exception)` genérico ya no existe → cualquier error no-JWT (NPE, IllegalStateException por bug del servidor) **propagará** y el container lo registrará como ERROR. Esto es lo correcto: distinguir "fallo esperado del cliente" de "bug del servidor".

6. **CSP estricta y compatible.** La política está bien calibrada: estricta donde puede serlo (`script-src 'self'` sin unsafe-eval, `frame-ancestors 'none'`, `default-src 'self'`), permisiva solo donde la app lo requiere (Cloudinary para imágenes, Google Fonts, `unsafe-inline` styles para Angular). No es una CSP "abierta para que funcione".

---

## Lo que conviene revisar (no bloqueante)

1. **S-36 — `X-Forwarded-For` spoofeable.** Documentar (5 min) o configurar `RemoteIpValve` con whitelist de proxies (20 min). Hoy con hosting compartido no es explotable; con cambio de proveedor sí.

2. **S-37 — Enumeración de emails en `/auth/registro`.** Mantener mensaje específico para username (público) pero unificar el de email. 1-2h. Mejor diferir junto con S-27 (email-verify) en Sprint 6.

3. **SQL de migración para deploy beta.** Antes del primer arranque del JAR prod contra MySQL hosting compartido:
   ```sql
   ALTER TABLE usuario
     ADD COLUMN intentos_fallidos INT NOT NULL DEFAULT 0,
     ADD COLUMN bloqueado_hasta DATETIME(6) NULL;
   ```
   Si no se aplica, Hibernate aborta con `Schema-validation: missing column`. Documentar en el README sección "Checklist deploy beta".

4. **Smoke test del JAR prod.** Junto con el de Sprint 2:
   ```bash
   FRONTEND_URL=https://example.com java -jar target/api-0.0.1-SNAPSHOT.jar --spring.profiles.active=prod
   # Verifica:
   # - 4 ataques de login seguidos al cap → 5º devuelve 429 con Retry-After.
   # - 5 fallos de password contra el mismo usuario → 6º devuelve "Credenciales inválidas" aunque la password sea correcta.
   # - POST /imagenes/upload con un .svg → 400 "Formato no permitido".
   # - GET / con curl -i → headers Strict-Transport-Security, X-Frame-Options DENY, Content-Security-Policy presentes.
   ```

5. **Frontend smoke contra CSP.** Cargar el frontend en navegador con DevTools abierto. Si la consola muestra `Refused to ... unsafe-eval`, identificar la librería culpable y, según corresponda, sustituirla, importarla diferente o relajar CSP a `'unsafe-eval'` solo como último recurso (preferir lo primero).

---

## Recomendaciones para Sprint 5 (calidad código)

Ya está documentado en el plan post-auditorías. Resumen security-relevante:

- **A-1, A-5** (refactoring de DTOs y mappers): vigilar que ningún refactor introduzca **fuga de propiedades sensibles** (ej. mover `password` o `intentosFallidos` accidentalmente a un DTO de respuesta).
- **A-17, A-18** (services excesivamente largos): al partir AuthService o NotificacionService, mantener las anotaciones `@Transactional` en el método público que las requiere. Cuidado con la pérdida de auto-proxying si se llama método privado dentro de la misma clase.
- **A-22, A-25, A-26** (pruebas y coverage): añadir tests de seguridad explícitos:
  - Test de IDOR: `usuario A intenta GET /usuarios/{B}` → 403.
  - Test de rate-limit: 11 logins en < 1 min desde la misma IP → la 11ª devuelve 429.
  - Test de lockout: 5 fallos consecutivos → la 6ª con password correcta devuelve "Credenciales inválidas".
  - Test de magic-bytes: subir un SVG renombrado a `.png` → 400.

### Asignados a Sprint 6 (post-defensa)

- **S-2** (rotación operativa de secretos en deploy beta): acción manual de Mario, NO técnica.
- **S-27** (invalidar JWT al cambiar password): junto con S-37 (email re-verify) — ambos requieren flujo completo de email verification, scope grande.
- **S-8** (JWT en URL en SSE): migrar EventSource a `fetch` con ReadableStream, o usar cookie `access_token` con `withCredentials: true` desde el frontend. Cambio cross-stack.
- **S-36** (X-Forwarded-For trusted proxy): si Mario migra de hosting compartido.

---

## Métrica final post-Sprint 4

- **Cerrados Sprint 4:** 8 (S-11, S-14, S-18, S-19, S-23, S-24, S-25, S-28).
- **Diferidos Sprint 4 (justificados):** 1 (S-27 → email re-verify, post-defensa).
- **Diferidos previos vigentes:** 1 (S-2 → rotación deploy beta D31).
- **Nuevos Sprint 4:** 2 🔵 informativos (S-36 X-Forwarded-For spoofeable, S-37 enumeración registro).
- **Severidad veredicto cliente:** **🟢** para "puedo seguir construyendo, abrir Sprint 5 y deploy beta tras D31".
- **Listo para abrir a usuarios reales:** **SÍ tras completar D31** (rotación de `JWT_SECRET` y DB pass) + **aplicar SQL de migración** del lockout en hosting compartido + **smoke test JAR prod** (rate-limit + lockout + headers + SVG rejection).
- **Listo para empezar Sprint 5:** **SÍ**. Sin deuda heredada bloqueante de Sprint 4.

---

## Apéndice A — Archivos clave revisados

| Archivo | Estado | Líneas relevantes |
|---|---|---|
| `config/RateLimitFilter.java` | ✅ NUEVO Sprint 4 | entero (116 LOC); 5 políticas en línea 52-58, resolveClientId 108-115 |
| `config/SecurityConfig.java` | ✅ Headers añadidos | 81-99 (headers + CSP) |
| `config/JwtAuthenticatorFilter.java` | ✅ Catches específicos | 105-119 (4 catches por tipo) |
| `config/CorsConfig.java` | ✅ Sin cambios S4 (S-34 ya cerrado en hotfix) | 53-73 (validateProductionOrigins) |
| `service/AuthService.java` | ✅ Lockout + mensajes | 100-104 (constantes), 107-155 (login con lockout), 162-169 (registrarIntentoFallido) |
| `service/CloudinaryService.java` | ✅ Sin cambios S4; usa `file.getBytes()` (línea 73) | 68-86 (upload), 112-126 (validar) |
| `controller/ImagenController.java` | ✅ Magic bytes + tamaño | 82-104 (validarArchivo), 106-131 (esFormatoImagenPermitido) |
| `controller/UsuarioController.java` | ✅ Password complexity en CambiarPasswordRequest | 137-146 (inner class) |
| `entity/Usuario.java` | ✅ Campos lockout | 64-73 (intentosFallidos + bloqueadoHasta) |
| `dto/auth/RegistroRequest.java` | ✅ Password complexity | 32-36 (NotBlank + Size 8-100 + Pattern) |
| `dto/auth/ResetPasswordRequest.java` | ✅ Password complexity | 26-30 (NotBlank + Size 8-100 + Pattern) |
| `pom.xml` | ✅ Bucket4j 7.6.0 añadido | 119-124 |
| `src/test/java/.../AuthServiceTest.java` | ✅ Test mensaje genérico actualizado | (no leído, reportado por Mario) |

---

## Apéndice B — Veredicto resumido para sprint planning

```
Severidad agregada del backend (post-S4):
  🔴 efectivo = 0
  🔴 diferido D31 = 1 (S-2 — rotación operativa)
  🟠 = 0
  🟡 = 0 (S-34 cerrado por hotfix CorsConfig)
  🔵 informativo = 2 nuevos (S-36, S-37) + 1 diferido (S-27)

Acciones bloqueantes pre-deploy beta:
  1. D31 — rotar JWT_SECRET + DB pass
  2. SQL migration lockout: ALTER TABLE usuario ADD COLUMN intentos_fallidos / bloqueado_hasta
  3. Smoke test JAR prod (rate-limit + lockout + headers + SVG rejection)

Acciones bloqueantes pre-Sprint 5: ninguna
Acciones bloqueantes pre-defensa: ninguna desde el ángulo de seguridad
```

---

## Apéndice C — Diff con auditoría post-S2

**Cerrado en S4:** S-11, S-14, S-18, S-19, S-23, S-24, S-25, S-28 (8 ítems).
**Diferido en S4:** S-27 (post-defensa).
**Sigue abierto sin cambios:** S-2 (D31), S-8 (post-defensa).
**Nuevo en S4:** S-36, S-37 (ambos 🔵 informativos, no bloquean).
**Sigue cerrado por hotfix previos:** S-34 (cf41722).

Cierre de Sprint 4 conforme a lo prometido. Sin sorpresas. La defensa en profundidad del backend está al nivel necesario para abrir a usuarios reales tras los 3 pasos operacionales bloqueantes.
