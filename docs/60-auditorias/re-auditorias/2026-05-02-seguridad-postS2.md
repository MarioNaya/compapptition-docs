# Auditoría de Seguridad — 2026-05-02 (post Sprint 2: Producción + secrets)

## Resumen ejecutivo

- **Fecha:** 2026-05-02 (re-auditoría tras cierre del Sprint 2 / S024)
- **Auditor:** security-auditor (red-team)
- **Scope:** Backend `Desktop/compapptition/api` — perfil de producción, devtools out, crash dumps out. Frontend NO tocado en S2 (último estado válido = post-S1).
- **Veredicto post-S0:** 🔴 → **post-S1:** 🟠 → **post-S2:** 🟢 **Listo para Sprint 3.** Los 5 ítems prometidos por Sprint 2 (S-9, S-10, S-21, S-22 estructural, S-30) están **CERRADOS** o **MITIGADOS**. El único 🔴 restante (S-2 secrets en `.env`) está formalmente **DIFERIDO bajo D31** con plan operativo documentado y disparador concreto (deploy beta 0.0.1). No bloquea avance interno; sí sigue siendo bloqueante para la apertura efectiva a usuarios reales en internet.

Sprint 2 ha hecho exactamente lo que prometió y nada más:

- **T2.1 (S-9 + S-22 + S-30):** `application-prod.properties` creado con `ddl-auto=validate`, `show-sql=false`, logs `WARN` (paquete propio en `INFO`), `app.cors.allowed-origins=${app.frontend-url}` (sin localhost), límites multipart 5 MB. Activación por `--spring.profiles.active=prod` o `SPRING_PROFILES_ACTIVE=prod`. Empaquetado en el JAR (`BOOT-INF/classes/application-prod.properties` confirmado).
- **T2.2 (S-10):** `pom.xml` añade `<excludeDevtools>true</excludeDevtools>` al `spring-boot-maven-plugin`. DevTools sigue declarado `runtime+optional` para no romper `mvn spring-boot:run` en dev. **Verificación funcional:** `jar tf target/api-0.0.1-SNAPSHOT.jar | grep -ci devtools` → `0`. Cerrado.
- **T2.4 (S-21):** Borrados `hs_err_pid1736.log`, `hs_err_pid45092.log`, `replay_pid45092.log` (737 + 744 + 7776 líneas, total ~9.3 K líneas eliminadas en commit `b1774c5`). `.gitignore` ampliado con sección "JVM crash dumps (S-21)" cubriendo `hs_err_pid*.log`, `hs_err_pid*.mdmp`, `replay_pid*.log`, `replay_pid*.dump`, `core.*`. `ls api/` ya no muestra ningún crash dump. Cerrado.
- **T2.3 (S-2):** **DIFERIDO bajo D31.** Decisión documentada: redacción inmediata de credenciales en informes versionados (verificado: 0 ocurrencias residuales en `docs/auditorias/`), rotación productiva (`JWT_SECRET` + DB pass hosting compartido) ejecutada manualmente por Mario en el momento del despliegue beta 0.0.1. README ampliado con sección "Instalación rápida (tribunal / nueva máquina)" basada en `cp .env.example .env`. **No es ABIERTO sin tratar — es ABIERTO con plan operativo cerrado y disparador concreto.**
- **T2.5 (Flyway):** Diferido a post-defensa (no afecta a la postura de seguridad inmediata; mientras `ddl-auto=validate` esté activo en prod, no hay migración silenciosa).

| Severidad | Pre-S1 | Cerrados S1 | Cerrados S2 | Diferidos S2 | Restantes post-S2 |
|---|---|---|---|---|---|
| 🔴 Crítico | 1 (S-2) | 0 | 0 | **1 (S-2)** | 0 efectivos / 1 diferido |
| 🟠 Alto | 5 | 0 | **2 (S-9, S-10)** | 0 | 3 (S-8, S-11, S-14) |
| 🟡 Medio | 5 (post-S1) | 3 (S1) | **2 (S-21, S-22 cierre)** | 0 | 3 (S-18, S-19, S-23, S-24) |
| 🔵 Defensa | 5 | 1 (S-26) + 1 nuevo (S-33) | **1 (S-30)** + 1 nuevo S2 (S-33 cerrado) | 0 | 4 (S-25, S-27, S-28, S-32) |
| **Total** | **18-19** | **4 (+1 nuevo)** | **5 (+1 cerrado del nuevo S1)** | **1** | **10-11** |

---

## Threat model — cambios respecto a post-S1

Sin cambios cualitativos en el modelo de amenazas. Sprint 2 no toca controladores, services, JWT, frontend ni la lógica de autorización: solo configuración runtime y empaquetado. Las superficies de exposición son las mismas. Lo que cambia es el **endurecimiento operacional** del activo "configuración productiva":

- En post-S1, arrancar el JAR en prod con la config por defecto significaba: schema mutable en runtime (ddl-auto=update) → drift silencioso entre código y BD; SQL crudo + binds en logs (`show-sql=true`, `format_sql=true`, `org.hibernate.orm.jdbc.bind=DEBUG` por herencia del `org.springframework.security=DEBUG` global), CORS abierto a `localhost:*`, DevTools cargado en runtime con LiveReload server escuchando en `:35729`. Cualquier operador con acceso al servidor podía leer queries, datos de binds (incluyendo passwords pre-hash en login si llegara a aparecer un log que las contuviera) y abusar del LiveReload.
- En post-S2 con `--spring.profiles.active=prod`: schema solo se valida; SQL fuera de logs; CORS restringido al dominio del frontend; DevTools no incluido en el bytecode. **El operator-side risk baja un escalón completo.**

---

## Tabla diff cumulativa (estado original → post-S0 → post-S1 → post-S2)

Solo se listan IDs con cambio en S2 o relevantes. Resto se mantiene contra post-S1.

| ID | Severidad | Pre-S0 | Post-S0 | Post-S1 | **Post-S2** | Cita / nota |
|---|---|---|---|---|---|---|
| S-1 | 🔴 | ABIERTO | CERRADO | CERRADO | CERRADO | sin cambios |
| **S-2** | 🔴 | ABIERTO | ABIERTO | ABIERTO | **DIFERIDO (D31)** | `.env` sigue al lado del repo (gitignored). Redacción de informes ejecutada (0 ocurrencias residuales). Rotación productiva planificada para deploy beta 0.0.1. **No abrir a usuarios sin completar la rotación.** |
| S-3 | 🔴 | ABIERTO | CERRADO | CERRADO | CERRADO | — |
| S-4 | 🔴 | ABIERTO | CERRADO | CERRADO | CERRADO | — |
| S-5 | 🔴 | ABIERTO | CERRADO | CERRADO | CERRADO | — |
| S-6 | 🔴 | ABIERTO | MITIGADO PARCIAL | MITIGADO PARCIAL | MITIGADO PARCIAL | sin cambios — pendiente Sprint 3/4 |
| S-7 | 🔴/🟠 | ABIERTO | ABIERTO | CERRADO (commit `981dbdb`) | CERRADO | `LogController.obtenerPorEntidad:75` con `@PreAuthorize("hasRole('ADMIN_SISTEMA')")` confirmado |
| S-8 | 🟠 | ABIERTO | ABIERTO | ABIERTO | **ABIERTO** | JWT en URL en SSE; pendiente Sprint 4 (depende del switch FE a access token en cookie) |
| **S-9** | 🟠 | ABIERTO | ABIERTO | ABIERTO | **CERRADO** ✅ | `application-prod.properties:10-12` activa `ddl-auto=validate`, `show-sql=false`, `format_sql=false`. `application.properties` (default dev) mantiene `update`/`true`. Empaquetado en JAR confirmado. |
| **S-10** | 🟠 | ABIERTO | ABIERTO | ABIERTO | **CERRADO** ✅ | `pom.xml:188-204` añade `<excludeDevtools>true</excludeDevtools>` al `spring-boot-maven-plugin`. Verificación: `jar tf target/api-0.0.1-SNAPSHOT.jar` → `grep -ci devtools` = `0`. DevTools sigue activo en `mvn spring-boot:run` (dev). |
| S-11 | 🟠 | ABIERTO | ABIERTO | ABIERTO | **ABIERTO** | Sin Bucket4j / RateLimitFilter; pendiente Sprint 4 |
| S-12 | 🟠 | ABIERTO | CERRADO | CERRADO | CERRADO | — |
| S-13 | 🟠 | ABIERTO | CERRADO | CERRADO | CERRADO | — |
| S-14 | 🟠 | ABIERTO | ABIERTO | ABIERTO | **ABIERTO** | ImagenController sin scope/cuota; pendiente Sprint 4 |
| S-15 | 🟠 | ABIERTO | CERRADO | CERRADO | CERRADO | — |
| S-16 | 🟠 | ABIERTO | CERRADO | CERRADO | CERRADO | — |
| S-17 | 🟡 | ABIERTO | ABIERTO | CERRADO | CERRADO | — |
| S-18 | 🟡 | ABIERTO | ABIERTO | ABIERTO | **ABIERTO** | password mínima 6 chars; Sprint 4 |
| S-19 | 🟡 | ABIERTO | ABIERTO | ABIERTO | **ABIERTO** | enumeración por mensaje en registro; Sprint 4 |
| S-20 | 🟡 | ABIERTO | ABIERTO | CERRADO | CERRADO | — |
| **S-21** | 🟡 | ABIERTO | ABIERTO | ABIERTO | **CERRADO** ✅ | 3 archivos crash dump borrados en commit `b1774c5` (~9.3 K líneas removidas). `.gitignore:53-58` añade sección "JVM crash dumps (S-21)". `ls api/` no muestra ningún `hs_err_*` ni `replay_*`. |
| **S-22** | 🟡 | ABIERTO | ABIERTO | MITIGADO PARCIAL | **CERRADO** ✅ | `application-prod.properties:28` define `app.cors.allowed-origins=${app.frontend-url}` (sin `localhost:*`). Estructura ya validada en S1. **Caveat operacional:** ver F-34 abajo (riesgo si `FRONTEND_URL` no se configura correctamente en `.env` del servidor de prod). |
| S-23 | 🟡 | ABIERTO | ABIERTO | ABIERTO | **ABIERTO** | JwtAuthenticatorFilter swallow; Sprint 4 |
| S-24 | 🟡 | ABIERTO | ABIERTO | ABIERTO | **ABIERTO** | sin lockout intentos fallidos; Sprint 4 |
| S-25 | 🔵 | ABIERTO | ABIERTO | ABIERTO | **ABIERTO** | headers de seguridad; Sprint 4 |
| S-26 | 🔵 | ABIERTO | ABIERTO | CERRADO | CERRADO | — |
| S-27 | 🔵 | ABIERTO | ABIERTO | ABIERTO | **ABIERTO** | no se invalida JWT al cambiar password; Sprint 4 |
| S-28 | 🔵 | ABIERTO | ABIERTO | ABIERTO | **ABIERTO** | falta CSP; Sprint 4 |
| S-29 | 🔵 | ABIERTO | CERRADO | CERRADO | CERRADO | — |
| **S-30** | 🔵 | ABIERTO | ABIERTO | ABIERTO | **CERRADO** ✅ | `application-prod.properties:18-22` activa `logging.level.root=WARN`, `com.compapptition.api=INFO`, `org.springframework.security=WARN`, `org.hibernate.SQL=WARN`, `org.hibernate.orm.jdbc.bind=WARN`. Default dev sigue con `DEBUG`. |
| S-31 | 🟠 | nuevo S0 | ABIERTO | VERIFICAR | CERRADO (S1) | — |
| S-32 | 🔵 | nuevo S0 | ABIERTO | ABIERTO | CERRADO (commit `368768a`) | — |
| **S-33** | 🔵 | — | — | NUEVO S1 | **CERRADO** ✅ | `AuthController:40` `REFRESH_COOKIE_PATH = "/auth"` (era `/auth/refresh`). Logout ahora recibe la cookie correctamente. |

**Cumulativo desde el informe original:**
- **Cerrados:** 11 (S0) + 4 (S1) + 5 (S2) + 4 cerrados como hotfixes entre sprints (S-7, S-31, S-32, S-33) = **24** de 30 originales + S-33.
- **Diferidos:** 1 (S-2 con D31).
- **Abiertos efectivos:** S-6 (mitigado parcial), S-8, S-11, S-14, S-18, S-19, S-23, S-24, S-25, S-27, S-28 → **11**, todos asignados a Sprint 3/4.
- **Mitigaciones parciales:** S-6.

---

## Hallazgos NUEVOS post-Sprint 2

### S-34 🟡 Medio — Riesgo operacional: `app.cors.allowed-origins` en prod depende exclusivamente de `FRONTEND_URL`, sin defensa en profundidad

**Categoría:** OWASP API8 (Security Misconfiguration) — operacional, no exploit directo
**Ubicación:** `src/main/resources/application-prod.properties:28` + `application.properties:46`

**Descripción:**
La cadena de configuración en perfil prod es:

```
app.cors.allowed-origins=${app.frontend-url}      (application-prod.properties:28)
app.frontend-url=${FRONTEND_URL}                  (application.properties:46)
FRONTEND_URL=...                                  (.env / variable de entorno del host)
```

Si Mario despliega el JAR con `--spring.profiles.active=prod` pero el `.env` del servidor mantiene `FRONTEND_URL=http://localhost:4200` (que es lo que viene de `.env.example`, exactamente la plantilla del repo), el resultado es:

- El frontend público en `https://compapptition.com` recibe **403 Invalid CORS request** en cada petición (rotura funcional inmediata, fácil de detectar).
- Pero no hay un fail-fast a nivel de arranque que diga "estás en perfil prod y `FRONTEND_URL` apunta a localhost". La aplicación arranca sin advertencia.

**Caso peor (improbable pero posible):** `.env` con `FRONTEND_URL=` vacío. El placeholder `${FRONTEND_URL}` se expande a string vacío, `app.cors.allowed-origins` queda vacío, el `Arrays.stream(...).split(",").filter(s -> !s.isEmpty())` produce lista vacía, y **CorsConfig** + **SecurityConfig** rechazan TODOS los Origin headers. Vuelve a ser una rotura funcional, no un agujero de seguridad — pero confunde el diagnóstico.

**Lo que NO ocurre (importante para no inflar la severidad):** no hay forma de que un misconfig deje CORS *abierto*. La estructura por enumeración explícita garantiza que cualquier valor inválido se traduce en "ningún origin permitido", nunca en "cualquier origin permitido". Por eso esto es 🟡 (operacional) y no 🟠 (security misconfig explotable).

**Vector de ataque:** ninguno directo. Categoría: causa indirecta de tiempo de respuesta a incidentes (deploy roto) y riesgo de que el operador "arregle" el problema añadiendo `*` a `app.cors.allowed-origins` por desesperación, lo cual SÍ sería explotable.

**Mitigación propuesta (opción A, mínima):** validación de arranque en `CorsConfig`:

```java
public CorsConfig(@Value("${app.cors.allowed-origins:http://localhost:4200}")
                  String allowedOriginsCsv,
                  @Value("${spring.profiles.active:default}") String activeProfile) {
    this.allowedOrigins = Arrays.stream(allowedOriginsCsv.split(","))
            .map(String::trim).filter(s -> !s.isEmpty()).toList();
    if ("prod".equals(activeProfile)) {
        boolean hasLocalhost = allowedOrigins.stream()
                .anyMatch(o -> o.contains("localhost") || o.contains("127.0.0.1"));
        if (allowedOrigins.isEmpty() || hasLocalhost) {
            throw new IllegalStateException(
                "Perfil prod activo pero app.cors.allowed-origins inválido: " + allowedOrigins +
                ". Configura FRONTEND_URL al dominio público.");
        }
    }
}
```

**Mitigación propuesta (opción B, documental):** añadir al README sección "Checklist deploy beta" que incluya explícitamente "verificar `FRONTEND_URL=https://...` antes de arrancar con `--spring.profiles.active=prod`".

**Esfuerzo:** XS (5 min para opción A, 10 para opción B). Opción A es defensiva (fail-fast) y compatible con el espíritu de "operator-side risk".

**Severidad:** 🟡 operacional. **No bloquea el cierre de Sprint 2.** Sería un arreglo natural en Sprint 3 o como hotfix antes del deploy beta.

---

### S-35 🔵 Defensa en profundidad — `application-prod.properties` incluido en el JAR repackaged: aceptable pero verificar override por env vars

**Categoría:** OWASP API8 (Security Misconfiguration) — informativo
**Ubicación:** `target/api-0.0.1-SNAPSHOT.jar` → `BOOT-INF/classes/application-prod.properties`

**Descripción:**
Confirmado: el JAR de prod contiene tanto `application.properties` (default dev) como `application-prod.properties` (overrides prod). Esto es el comportamiento estándar de Spring Boot y es correcto: cuando se arranca con `--spring.profiles.active=prod`, los valores de `application-prod.properties` sobreescriben los de `application.properties` en runtime.

**Implicación operacional:** cualquier operador con el JAR puede `unzip` y leer ambos ficheros. Como ninguno contiene secretos (los secretos viven en `${VAR}` que se resuelven desde el `.env` del host), esto es seguro. **Pero** cualquier valor que se considere "público no-secreto" en estos ficheros queda expuesto si el JAR se filtra (incluyendo nombres de propiedades, estructura de logging, valor literal de `app.invitation-expiration-days=7`, etc.).

**Verificación realizada:**
```bash
$ jar tf target/api-0.0.1-SNAPSHOT.jar | grep -E "application(-[a-z]+)?\.properties"
BOOT-INF/classes/application-prod.properties
BOOT-INF/classes/application.properties
$ jar tf target/api-0.0.1-SNAPSHOT.jar | grep -ci devtools
0
```

**Riesgo:** muy bajo. No es realmente una vulnerabilidad — se documenta para que cuando llegue Sprint 3/4 alguien recuerde que **NO meter nunca un secreto literal** en estos ficheros (mantener el patrón `${VAR}` siempre).

**Mitigación:** ninguna acción requerida. Mantener la convención actual (todos los secretos vía env var, fichero solo con plumbing y nombres de propiedades).

---

## Verificación estática y empaquetado

```bash
# 1. application-prod.properties existe y contiene los 5 bloques esperados
ls <repo-codigo>/api/src/main/resources/
# application.properties  application-prod.properties  banner.txt   ✅

# 2. pom.xml tiene <excludeDevtools>true</excludeDevtools> dentro del plugin
grep -B1 -A1 "excludeDevtools" pom.xml
#     <excludeDevtools>true</excludeDevtools>   ✅ (líneas 188-204)

# 3. JAR de prod no incluye devtools
jar tf target/api-0.0.1-SNAPSHOT.jar | grep -ci devtools
# 0   ✅

# 4. JAR de prod sí incluye application-prod.properties (overrides cargan)
jar tf target/api-0.0.1-SNAPSHOT.jar | grep "application-prod"
# BOOT-INF/classes/application-prod.properties   ✅

# 5. .gitignore tiene la sección JVM crash dumps
grep -A6 "JVM crash dumps" .gitignore
# ### JVM crash dumps (S-21) ###
# hs_err_pid*.log
# hs_err_pid*.mdmp
# replay_pid*.log
# replay_pid*.dump
# core.*   ✅

# 6. Disco limpio de crash dumps
ls api/ | grep -iE "hs_err|replay_pid|core\."
# (vacío)   ✅

# 7. Nada de crash dumps tracked en git
cd api && git ls-files | grep -iE "hs_err|replay_pid"
# (vacío)   ✅

# 8. Commits de cierre Sprint 2 en su sitio
cd api && git log --oneline -1
# b1774c5 [Sprint 2] Producción + secrets — perfil prod + JAR sin devtools + crash dumps fuera del repo   ✅
cd proyecto-tfg && git log --oneline -2
# c1e34c10 docs: cierre Sprint 2 + D32 (S024)
# 594f22a3 docs: D31 — redactar credenciales reales en informes + plan rotación deploy beta   ✅

# 9. Hotfixes anteriores (S-7, S-32, S-33) confirmados estables tras Sprint 2
grep -B2 "obtenerPorEntidad" api/.../controller/LogController.java
#     @GetMapping(...)
#     @PreAuthorize("hasRole('ADMIN_SISTEMA')")
#     public ResponseEntity<...> obtenerPorEntidad(...)   ✅ S-7 sigue cerrado
grep "REFRESH_COOKIE_PATH" api/.../controller/AuthController.java
#     private static final String REFRESH_COOKIE_PATH = "/auth";   ✅ S-33 sigue cerrado

# 10. Ningún secreto literal residual en informes versionados
cd proyecto-tfg && grep -rE "(DB_PASS|JWT_SECRET)\s*=\s*[A-Za-z0-9+/]" docs/auditorias
# (vacío)   ✅ D31 redacción ejecutada
```

---

## Verificación de regresiones (lo que NO se ha roto)

Sprint 2 modifica solo `pom.xml`, `.gitignore` y añade `application-prod.properties`. No toca:

- Ningún `controller/*.java` → IDOR/BFLA cerrados en S0 (S-1, S-3, S-4, S-5, S-7, S-12, S-13, S-15, S-16, S-29, S-31, S-32) siguen cerrados.
- Ningún `service/*.java` → revocación de refresh en login (S-26), redacción de `codigoInvitacion` (S-31), nada cambia.
- `JwtAuthenticatorFilter`, `AuthController`, `AuthService`, `CorsConfig`, `SecurityConfig` → S-17/S-20/S-22-estructura/S-26/S-33 cerrados en S1 siguen cerrados.
- Frontend → no auditado en este Sprint (sin cambios).

**No se detectan regresiones.** El cambio en `pom.xml` para excluir devtools es idempotente y backward-compatible (dev sigue funcionando con `mvn spring-boot:run`).

---

## Lo que está sólido en Sprint 2

1. **Decisión correcta sobre profiles.** Mantener `application.properties` con valores dev y sobreescribir solo lo necesario en `application-prod.properties` es el patrón canónico de Spring Boot. Evita la trampa común de duplicar TODA la configuración (que lleva a desincronización: añades una propiedad nueva y se te olvida en uno de los dos ficheros).

2. **DevTools out vía plugin, no vía dependency scope.** Quitar la dependencia o cambiar su scope a `provided` rompería `mvn spring-boot:run`. El truco `<excludeDevtools>true</excludeDevtools>` quita devtools SOLO del JAR repackaged, dejando dev intacto. Esta es la solución correcta y está bien comentada en el `pom.xml` (líneas 189-196).

3. **Crash dumps + .gitignore preventivo.** No solo se borran los 3 ficheros existentes (737 + 744 + 7776 líneas que filtraban registros JVM internos del proceso), sino que se añade el patrón al `.gitignore` para evitar que reaparezcan. La sección está nominalmente vinculada a S-21 (`### JVM crash dumps (S-21) ###`), lo cual ayuda a mantener trazabilidad en el futuro.

4. **D31 como decisión razonada, no atajo.** La diferencia entre "no rotamos porque da pereza" y "no rotamos porque rotar AHORA dispara re-login global y no aporta valor incremental cuando el `.env` no se ha filtrado del filesystem local + tenemos plan operativo concreto para el momento del deploy" es enorme. D31 es lo segundo. Está documentado, tiene disparador concreto (deploy beta 0.0.1), tiene comando preparado (`openssl rand -base64 64`), y la redacción inmediata del valor expuesto en informes ya se hizo (verificado: 0 ocurrencias residuales). Esto es ingeniería madura.

5. **README operacional para tribunal.** La sección "Instalación rápida" basada en `cp .env.example .env` cubre el caso de uso "alguien clona el repo y quiere arrancarlo en su máquina", que es exactamente lo que el tribunal va a hacer. Incluye notas de degradación graciosa (sin Cloudinary o sin SMTP la app sigue funcionando), lo que evita la situación clásica de "no arranca por una variable que no necesito en local".

---

## Lo que conviene revisar

1. **Hotfix S-34 (5-10 min, opcional pre-deploy).** Añadir validación de arranque en `CorsConfig` que falle si `spring.profiles.active=prod` y los origins permitidos contienen `localhost`/`127.0.0.1` o están vacíos. Defense-in-depth contra misconfig operacional. No bloqueante, pero ahorra una hora de debugging si el deploy beta falla por `FRONTEND_URL` mal configurado.

2. **Smoke test del JAR prod en local.** Antes del deploy beta, ejecutar:
   ```bash
   FRONTEND_URL=https://example.com java -jar target/api-0.0.1-SNAPSHOT.jar --spring.profiles.active=prod
   ```
   Verificar:
   - Arranca sin `Could not resolve placeholder` (todas las `${VAR}` resueltas).
   - Logs por consola en `WARN`/`INFO`, no SQL ni binds.
   - `curl -i -H "Origin: https://example.com" http://localhost:8080/auth/login` devuelve `Access-Control-Allow-Origin: https://example.com`.
   - `curl -i -H "Origin: http://localhost:4200" http://localhost:8080/auth/login` devuelve `403 Invalid CORS request`.
   - `GET /actuator/loggers` (si actuator estuviera habilitado, no es el caso) o intentar provocar una rotación de schema → debe fallar con `Schema-validation: missing column ...` en lugar de migrar silenciosamente.

3. **Antes de F10/Sprint 4: revisar dependencias.** `pom.xml` tiene Spring Boot 4.0.2 (releasado dic 2025), JJWT 0.12.6, MapStruct 1.6.3, Cloudinary 2.0.0. Versiones razonables pero conviene `mvn dependency:tree` + revisión de CVEs en pre-prod. No bloqueante.

---

## Recomendaciones para Sprint 3 (Performance / N+1 / paginación)

Basado en el plan canónico `docs/planes/plan-post-auditorias-2026-05-02.md`. Sprint 3 NO es de seguridad; aborda los `🟠`/`🟡` de "Unrestricted Resource Consumption" desde el ángulo de eficiencia (no de DoS pero relacionado).

### Bloqueantes pre-deploy beta

Ninguno desde la perspectiva de seguridad de Sprint 3. Los bloqueantes pre-deploy efectivos son:
- **Rotación de `JWT_SECRET` y DB pass** (S-2, D31, acción manual de Mario).
- **Smoke test JAR prod** (S-34 caveat).

### Importantes para Sprint 3

7. **Pre-flight de auditoría N+1.** Antes de tocar repositorios, activar `org.hibernate.SQL=DEBUG` en perfil dev (ya está) y registrar peticiones realistas (cargar dashboard, listar competiciones, listar plantilla de un equipo grande, vista detalle de partido). Contar SELECTs por petición. Cualquier endpoint con >10 SELECTs y O(N) entidades es candidato. Hacerlo ANTES del refactor para tener baseline cuantitativo.

8. **Paginación en endpoints sin acotar.** Lista de competiciones públicas, lista de partidos, lista de notificaciones, conversaciones, mensajes. Sin paginación + crecimiento lineal del dataset = ataque trivial de consumo de memoria del cliente y servidor. Elegir entre `Pageable`/`Page<T>` (Spring Data) o cursor-based (más complejo, mejor para SSE). En el contexto del TFG, `Pageable` con `size=20` por defecto es más que suficiente.

9. **Proyecciones DTO directas en queries.** `@Query("SELECT new com.compapptition.api.dto.... FROM ...")` o interface projections. Quita N+1 sin tener que poner `@EntityGraph` por todas partes.

### Saltar a Sprint 4 (defense-in-depth) si Sprint 3 se pospone

Si Mario quiere optimizar el camino al deploy beta y Sprint 3 puede esperar, los `🟠` restantes de Sprint 4 son los que más mueven la aguja:

- **S-11 rate-limit** (Bucket4j) en `/auth/login`, `/auth/registro`, `/auth/recuperar-password`, `/equipos/codigo/{codigo}`. 1 hora bien invertida. Bloquea brute-force y enumeración.
- **S-25 + S-28 headers de seguridad** (HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Content-Security-Policy básica). Configurable en `SecurityConfig` con `http.headers(...)`. 30 min.
- **S-23 swallow en JwtAuthenticatorFilter** → rechazar 401 explícito en lugar de continuar la cadena con principal anónimo. Cubre edge cases donde un token mal formado deja la petición pasar al endpoint con `Authentication` null.
- **S-24 lockout intentos fallidos** + Loki/contador en BD por IP/usuario. Defense-in-depth sobre rate-limit.
- **S-27 invalidar JWT al cambiar password** vía claim `password_version` en el token + comparar contra el campo en BD. Cierra ventana de hijack tras reset.

### Asignados a "después" sin urgencia

- **S-8 JWT en URL en SSE.** Requiere migrar de EventSource a `fetch` + ReadableStream o usar cookie de access token. Cambio relevante en frontend; mejor diferir hasta tener Sprint 4 completo.
- **S-14 cuotas en upload de imagen.** Requiere tabla de uso por usuario. Bajo riesgo en escala beta.
- **S-18, S-19** sin urgencia operativa para deploy beta.

---

## Métrica final post-Sprint 2

- **Cerrados Sprint 2:** 5 (S-9, S-10, S-21, S-22 cierre completo, S-30).
- **Diferidos Sprint 2:** 1 (S-2, D31, plan operativo cerrado).
- **Nuevos Sprint 2:** 1 🟡 operacional (S-34 placeholder en prod CORS) + 1 🔵 informativo (S-35 properties en JAR).
- **Severidad veredicto cliente:** **🟢** para "puedo seguir construyendo y abrir Sprint 3"; **🟡 condicionado** para "abrir a usuarios reales sin completar D31".
- **Listo para abrir a usuarios reales:** **NO sin completar la rotación de D31** (acción manual de Mario en deploy beta). Una vez completada esa rotación + smoke test del JAR prod, **SÍ** desde el ángulo de Sprint 0-2.
- **Listo para empezar Sprint 3:** **SÍ**. Sin deuda heredada bloqueante de Sprint 2.

---

## Apéndice — Archivos clave revisados

| Archivo | Líneas relevantes | Estado |
|---|---|---|
| `src/main/resources/application-prod.properties` | 1-32 (entero) | ✅ NUEVO Sprint 2 — bloques JPA endurecido + logging WARN + CORS prod + multipart |
| `src/main/resources/application.properties` | 23-25 (`ddl-auto=update`, `show-sql=true`), 51 (CORS dev), 67-70 (logging DEBUG) | ✅ Default dev intacto; sobreescrito en prod |
| `pom.xml` | 188-205 (spring-boot-maven-plugin), 147-153 (devtools dep) | ✅ `<excludeDevtools>true</excludeDevtools>` confirmado; devtools sigue runtime+optional para dev |
| `.gitignore` | 53-58 (sección JVM crash dumps) | ✅ Patrones añadidos (5 patrones) |
| `target/api-0.0.1-SNAPSHOT.jar` | `BOOT-INF/classes/application-prod.properties`, sin devtools | ✅ Empaquetado correcto |
| `README.md` | sección "Instalación rápida (tribunal / nueva máquina)" | ✅ Añadido (commit `55a3bcc`, pre-S2 en realidad pero alineado) |
| `docs/contexto/DECISIONES.md` | D31 (S-2 redacción + diferimiento), D32 (Sprint 2 cierre) | ✅ Documentado en guía |
| `controller/AuthController.java` | 40 (`REFRESH_COOKIE_PATH = "/auth"`), 170-194 (cookies) | ✅ S-33 cerrado, sin tocar en S2 |
| `controller/LogController.java` | 75-79 (`@PreAuthorize("hasRole('ADMIN_SISTEMA')")`) | ✅ S-7 cerrado, sin tocar en S2 |
| `config/CorsConfig.java` | 29-35 (constructor con `@Value` y default localhost) | ✅ Sin tocar en S2; consume `${app.cors.allowed-origins}` |
| `config/SecurityConfig.java` | 67-68 (allowedOriginsCsv) | ✅ Sin tocar en S2; consume `${app.cors.allowed-origins}` |
| `hs_err_pid*.log`, `replay_pid*.log` | — | ✅ ELIMINADOS (3 ficheros, ~9.3K líneas) |

---

## Apéndice — Veredicto resumido para sprint planning

```
Severidad agregada del backend (post-S2):
  🔴 = 0 efectivos (1 diferido bajo D31)
  🟠 = 3 (S-8, S-11, S-14) — todos asignados a Sprint 4
  🟡 = 4 (S-18, S-19, S-23, S-24, S-34) — Sprint 3/4
  🔵 = 4 (S-25, S-27, S-28) + S-35 informativo — Sprint 4

Acciones bloqueantes pre-apertura usuarios reales:
  1. D31 — rotar JWT_SECRET + DB pass en deploy beta 0.0.1
  2. S-34 (recomendado) — fail-fast en CorsConfig si prod + localhost
  3. Sprint 4 mínimo — rate-limit + headers de seguridad

Acciones bloqueantes pre-Sprint 3: ninguna
Acciones bloqueantes pre-Sprint 4: ninguna
```
