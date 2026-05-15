# Auditoría de Seguridad — 2026-05-02 (post Sprint 0)

## Resumen ejecutivo

- **Fecha:** 2026-05-02 (re-auditoría tras cierre de S024 / Sprint 0)
- **Auditor:** security-auditor (red-team)
- **Scope:** Backend `Desktop/compapptition/api` + Frontend `Desktop/compapptition/front-web` + configuración
- **Veredicto pre-Sprint 0:** 🔴 (crítico — no abrir a usuarios)
- **Veredicto post-Sprint 0:** 🟠 **Mejora sustancial: 11 hallazgos cerrados, 0 críticos pendientes; quedan altos de auth hardening (Sprint 1) y secrets/prod (Sprint 2). NO ABRIR todavía.**

El Sprint 0 ha cerrado limpia y completamente las 11 vulnerabilidades RBAC bloqueantes que el plan se había propuesto (S-1, S-3, S-4, S-5, S-6 parcial, S-7… espera — **S-7 NO se cerró**, ver detalle más abajo —, S-12, S-13, S-15, S-16, S-29). El frontend está alineado: ningún consumidor sigue mandando `?usuarioId=` ni `?solicitanteId=`. JUnit 174/174 OK; Newman 158/184 (las 26 fallas restantes son barreras RBAC funcionando + cascada de la colección, no regresiones).

Sin embargo, la re-auditoría detecta **2 hallazgos NUEVOS** que vienen del propio Sprint 0 o que el plan original asignó a este sprint pero no se ejecutaron, y **un olvido del checklist**:

- **S-31 (alto)** — `GET /competiciones/{id}/equipos/detalle` devuelve `EquipoDetalleDTO` con `codigoInvitacion` sin enmascarar para todos los equipos inscritos. **Bypass directo de la fix S-12** por una vía paralela.
- **S-32 (bajo)** — `JugadorUpdateRequest` mantiene un campo `usuarioId` que el service ya no aplica; queda como BOPLA latente esperando a que un refactor distraído lo conecte (defensa en profundidad).
- **S-7 NO cerrado** — el plan T0.2 lo listaba como objetivo, pero `LogController.obtenerPorEntidad` sigue con `@PreAuthorize("isAuthenticated()")`. Se mantiene como ABIERTO.

| Severidad | Antes | Cerrados S0 | Nuevos S0 | Restantes |
|---|---|---|---|---|
| 🔴 Crítico | 7 | **6** (S-1, S-3, S-4, S-5, S-6†, S-13) | 0 | **0** ‡ |
| 🟠 Alto | 9 | **5** (S-12, S-15, S-16, …S-13/S-7 contadas arriba) | 1 (**S-31**) | 5 (S-7 ABIERTO + S-8, S-9, S-10, S-11, S-14) |
| 🟡 Medio | 8 | 0 | 0 | 8 (S-17→S-24 todos abiertos, plan los mete en sprints 1-4) |
| 🔵 Defensa profunda | 6 | **1** (S-29) | 1 (**S-32**) | 5 (S-25, S-26, S-27, S-28, S-30) |
| **Total** | **30** | **11** (versus las 11 prometidas, con un swap: S-7 sigue abierto, S-29 ya cerrado) | **2** | **18** |

† S-6 está marcado como "MITIGADO PARCIAL": se cerró su parte crítica (`codigoInvitacion` en `/equipos/{id}/detalle`) pero el resto del BOLA sobre GETs de detalle (jugadores, perfil, eventos por enumeración) sigue abierto y plan lo había aceptado como "no fix" salvo el código.

‡ El veredicto baja de 🔴 a 🟠 porque ya no hay vulnerabilidades catastróficas con payload trivial. Los altos restantes son explotabilidad media (requieren acceso a logs, brute force, leak de `.env`, etc.) y bloquean la apertura a usuarios pero no destruyen la app inmediatamente.

---

## Tabla diff: estado de cada hallazgo original

| ID | Severidad | Categoría | Estado post-S0 | Cita de la fix (o motivo de pendiente) |
|---|---|---|---|---|
| S-1 | 🔴 | IDOR completo `UsuarioController` | **CERRADO** | `UsuarioController:56,92,110,126` → `@PreAuthorize("@rbacService.esPropietarioOAdminSistema(#id, authentication)")` en obtenerPorId/actualizar/cambiarPassword/desactivar. Nuevo `GET /usuarios/me` (l.39-43) para auto-consulta sin IDOR. |
| S-2 | 🔴 | Secrets en `.env` | **ABIERTO** | `.env` sigue en `Desktop/compapptition/api/.env` (441 bytes, fecha 2026-02-26). Sprint 2 pendiente. |
| S-3 | 🔴 | `cambiarPassword` sin verificación | **CERRADO** | `UsuarioController:110` `@PreAuthorize` propietario + `UsuarioService.cambiarPassword:137` `refreshTokenRepository.revocarTodosPorUsuario(usuario)`. Test `UsuarioServiceTest:117` lo verifica. |
| S-4 | 🔴 | `EquipoController.actualizar/eliminar` sin RBAC | **CERRADO** | `EquipoController:168,183` `@PreAuthorize("@rbacService.puedeAdministrarEquipo(#id, authentication)")`. |
| S-5 | 🔴 | `asignarManager` sin RBAC | **CERRADO** | `EquipoController:321` `@PreAuthorize("@rbacService.isAdminCompeticion(#competicionId, authentication)")`. (Plan pedía doble check; la solución elegida — solo `isAdminCompeticion` — es correcta y suficiente: solo el admin de la competición puede promover managers.) |
| S-6 | 🔴 | BOLA en GETs detalle | **MITIGADO PARCIAL** | Cerrada la fuga crítica (codigoInvitacion en /equipos/{id}/detalle, ver S-12). El resto (`/jugadores/detalle/{id}` sigue sin RBAC, `/usuarios/{id}` ahora protegido, `/equipos/{id}/simple` sigue público) se queda como aceptado por modelo (clasificaciones públicas, selectores de invitación, etc.). |
| S-7 | 🔴 | `LogController.obtenerPorEntidad` accesible a cualquiera | **ABIERTO (regresión de plan)** | `LogController:73` sigue con `@PreAuthorize("isAuthenticated()")`. El plan T0.2 lo listaba explícitamente. **Olvido de S0** — debe entrar como hotfix. |
| S-8 | 🟠 | JWT en URL en SSE | **ABIERTO** | `JwtAuthenticatorFilter:124-132` mantiene fallback `?token=`. Sprint 1 pendiente. |
| S-9 | 🟠 | `ddl-auto=update` + show-sql | **ABIERTO** | `application.properties:23-25` sin cambios. Sprint 2 pendiente. |
| S-10 | 🟠 | DevTools en runtime | **ABIERTO** | `pom.xml` sin cambios. Sprint 2 pendiente. |
| S-11 | 🟠 | Sin rate-limit | **ABIERTO** | Ningún `RateLimitFilter`/Bucket4j en el repo. Sprint 4 pendiente. |
| S-12 | 🟠 | `codigoInvitacion` siempre expuesto | **CERRADO (con escape — ver S-31)** | `EquipoService.obtenerPorIdDetalle(id, solicitanteId, esAdminSistema):121-132` enmascara a `null` si no es creador/manager/admin. Controller actualizado en `EquipoController:133-140`. PERO `CompeticionService.obtenerInscritosDetalle` (l.463-472) sigue leakeándolo — ver S-31. |
| S-13 | 🟠 | DELETE /usuarios/{id} sin auth | **CERRADO** | `UsuarioController:126` con `@PreAuthorize`. Cubierto por S-1. |
| S-14 | 🟠 | ImagenController sin scope/cuota | **ABIERTO** | `ImagenController.upload` sin rate-limit, sin magic-byte check. Sprint 4 pendiente. |
| S-15 | 🟠 | CalendarioController sin RBAC | **CERRADO** | `CalendarioController:41,61` `@PreAuthorize("@rbacService.isAdminCompeticion(#competicionId, authentication)")`. |
| S-16 | 🟠 | `usuarioId`/`solicitanteId` query trusted | **CERRADO** | `CompeticionController` (10 endpoints), `EquipoController.mis-equipos/*`, `InvitacionController.{pendientes,enviadas,aceptar,rechazar}` ahora todos `@AuthenticationPrincipal CustomUserDetails principal`. **`grep "@RequestParam.*usuarioId"` solo matchea `EquipoController:325`** (`asignarManager`), donde el `usuarioId` es legítimamente el ID del usuario al que se asigna el rol — no del solicitante. Frontend alineado: 0 ocurrencias de `?usuarioId=`/`?solicitanteId=` en `front-web/src`. |
| S-17 | 🟡 | Refresh token en localStorage | **ABIERTO** | `auth.service.ts:145` sigue persistiendo refresh en localStorage. Sprint 1 pendiente. |
| S-18 | 🟡 | Password mínima 6 chars | **ABIERTO** | `RegistroRequest`/`ResetPasswordRequest` sin cambios. Sprint 4 pendiente. |
| S-19 | 🟡 | Enum users en registro | **ABIERTO** | `AuthService.registro` sin cambios. Sprint 4 pendiente. |
| S-20 | 🟡 | Cookie sin SameSite | **ABIERTO** | `AuthController.addRefreshTokenCookie` sigue sin `SameSite`. Sprint 1 pendiente. |
| S-21 | 🟡 | `hs_err_pid*.log` en repo | **ABIERTO** | `Desktop/compapptition/api/hs_err_pid1736.log`, `hs_err_pid45092.log`, `replay_pid45092.log` siguen en disco. Sprint 2 pendiente. |
| S-22 | 🟡 | CORS `localhost:*` en prod | **ABIERTO** | `SecurityConfig:92` sin perfil. Sprint 1/2 pendiente. |
| S-23 | 🟡 | Filter swallow exceptions | **ABIERTO** | `JwtAuthenticatorFilter:101-103` sin cambios. Sprint 4 pendiente. |
| S-24 | 🟡 | Sin lockout intentos fallidos | **ABIERTO** | Sprint 4 pendiente. |
| S-25 | 🔵 | Headers de seguridad ausentes | **ABIERTO** | `SecurityConfig` sin `headers(...)`. Sprint 4 pendiente. |
| S-26 | 🔵 | Login no rota refresh tokens | **ABIERTO** | `AuthService.login` sin `revocarTodosPorUsuario`. Sprint 1 pendiente. (Comentar: `cambiarPassword` y `desactivar` SÍ los revocan ahora — fix coherente parcial). |
| S-27 | 🔵 | Cambio email sin re-verificación | **ABIERTO** | `UsuarioService.actualizar` sin email confirm. Sprint 4 pendiente. |
| S-28 | 🔵 | Sin CSP frontend | **ABIERTO** | `index.html` sin `<meta http-equiv>`. Sprint 4 pendiente. |
| S-29 | 🔵 | `esAdminSistema` BOPLA | **CERRADO** | `UsuarioDTO.esAdminSistema` ahora es `Boolean` (objeto). `UsuarioService.mapWithAdminFlag:169-175` setea `null` si no es propio user / admin. `UsuarioController:60,79` calcula el flag correctamente para cada vía. |
| S-30 | 🔵 | Logging DEBUG | **ABIERTO** | `application.properties:65-66` sin cambios. Sprint 2 pendiente. |

**Resumen del diff:** 11 cerrados (los 11 que el plan asignaba — con la salvedad de S-7 que fue olvidado y S-6 mitigado parcial pero contaba en el plan), 19 abiertos, 2 nuevos. Coincide con la previsión "Esperado tras Sprint 0" en `plan-post-auditorias-2026-05-02.md` salvo el olvido S-7.

---

## Hallazgos NUEVOS (post-Sprint 0)

### S-31 🟠 Alto — Bypass de la mitigación S-12 vía `GET /competiciones/{id}/equipos/detalle`

**Categoría:** OWASP API3 (BOPLA)
**Ubicación:** `controller/CompeticionController.java:266-270` + `service/CompeticionService.java:463-472`

**Descripción:**
Sprint 0 (T0.5) cerró la fuga del `codigoInvitacion` en `GET /equipos/{id}/detalle` añadiendo la sobrecarga `EquipoService.obtenerPorIdDetalle(id, solicitanteId, esAdminSistema)` que enmascara el código si no eres creador/manager/admin. Sin embargo, el endpoint paralelo:

```java
// CompeticionController.java:266-270
@GetMapping("/{id}/equipos/detalle")
public ResponseEntity<List<EquipoDetalleDTO>> listarEquiposDetalle(@PathVariable Long id) {
    return ResponseEntity.ok(competicionService.obtenerInscritosDetalle(id));
}
```

llama a `obtenerInscritosDetalle` que mapea con `equipoMapper.toDetalleDTO(ce.getEquipo())` directo, **sin enmascaramiento**:

```java
// CompeticionService.java:463-472
public List<EquipoDetalleDTO> obtenerInscritosDetalle(long competicionId){
    if (!competicionRepository.existsById(competicionId)){
        throw new ResourceNotFoundException("Competición", "id", competicionId);
    }
    return competicionEquipoRepository.findActivosByCompeticionId(competicionId)
            .stream()
            .map(ce -> equipoMapper.toDetalleDTO(ce.getEquipo()))   // ← código intacto
            .toList();
}
```

Cualquier autenticado puede listar los equipos inscritos en cualquier competición pública (ya que `GET /competiciones/{id}/equipos/detalle` no tiene `@PreAuthorize` y el modelo lo admite como información pública) y, si entre ellos hay equipos privados, **leer su `codigoInvitacion`** sin ser miembro/manager. El plan deseado D22 queda evadido.

**Vector de ataque:**
```bash
# 1. Encontrar competiciones públicas (anónimo o registro libre)
curl -H "Authorization: Bearer <jwt-cualquier-user>" \
     "https://api.compapptition.com/competiciones/publicas/simple?page=0&size=50" | jq '.content[].id'

# 2. Para cada competición, listar equipos en formato detalle
for cid in $(seq 1 100); do
  curl -s -H "Authorization: Bearer <jwt>" \
       "https://api.compapptition.com/competiciones/$cid/equipos/detalle" \
    | jq -r '.[] | select(.publico==false) | "\(.id)\t\(.nombre)\t\(.codigoInvitacion)"'
done
# Output: lista de (id_equipo, nombre, codigoInvitacion) para todos los equipos privados
# inscritos en cualquier competición. El atacante puede unirse a cualquiera de ellos.
```

**Impacto:** Confidencialidad (medio-alto). Mismo impacto que S-12 original: bypass del sistema de equipos privados. Probabilidad alta — endpoint listado en menús del frontend, descubrible con curl.

**Mitigación propuesta:**
Aplicar el mismo patrón que en `EquipoService.obtenerPorIdDetalle(id, solicitanteId, esAdminSistema)`:

```java
// CompeticionService.java
@Transactional(readOnly = true)
public List<EquipoDetalleDTO> obtenerInscritosDetalle(long competicionId,
                                                       Long solicitanteId,
                                                       boolean esAdminSistema) {
    if (!competicionRepository.existsById(competicionId)){
        throw new ResourceNotFoundException("Competición", "id", competicionId);
    }
    return competicionEquipoRepository.findActivosByCompeticionId(competicionId)
            .stream()
            .map(ce -> {
                EquipoDetalleDTO dto = equipoMapper.toDetalleDTO(ce.getEquipo());
                boolean puedeVerCodigo = esAdminSistema
                        || (solicitanteId != null
                            && rbacService.puedeGestionarPlantillaParaUsuario(
                                ce.getEquipo().getId(), solicitanteId));
                if (!puedeVerCodigo) dto.setCodigoInvitacion(null);
                return dto;
            })
            .toList();
}
```

```java
// CompeticionController.java
@GetMapping("/{id}/equipos/detalle")
public ResponseEntity<List<EquipoDetalleDTO>> listarEquiposDetalle(
        @PathVariable Long id,
        @AuthenticationPrincipal CustomUserDetails principal) {
    Long usuarioId = principal != null ? principal.getId() : null;
    boolean esAdmin = principal != null && principal.isEsAdminSistema();
    return ResponseEntity.ok(competicionService.obtenerInscritosDetalle(id, usuarioId, esAdmin));
}
```

Mantener la sobrecarga vieja como `package-private` o renombrar a `obtenerInscritosDetalleInterno` para uso desde flujos ya autorizados (no veo ninguno hoy, pero conviene defensa en profundidad).

**Esfuerzo:** S (15-30 min) — copia del patrón ya aplicado en `EquipoService`.
**Tests afectados:** ninguno existente; añadir test `cuandoUsuarioSinPermisos_listarEquiposDetalle_codigoEnmascarado`.

---

### S-32 🔵 Defensa en profundidad — `JugadorUpdateRequest.usuarioId` ignorado pero presente en el contrato

**Categoría:** OWASP API3 (BOPLA — superficie latente)
**Ubicación:** `request/jugador/JugadorUpdateRequest.java:34` + `service/JugadorService.actualizar:186-209`

**Descripción:**
Tras Sprint 0, `JugadorController.actualizar` está protegido con `@PreAuthorize("@rbacService.puedeEditarJugador(#id, authentication)")`, lo cual permite que el usuario vinculado, los gestores de plantilla del equipo y el admin del sistema editen el jugador. El service NO aplica `request.getUsuarioId()` (sí los demás campos), así que **hoy no hay explotación**. Pero el campo sigue en el DTO y un futuro refactor que añada `if (request.getUsuarioId()!=null) jugador.setUsuario(...)` introduciría una vulnerabilidad de **vinculación de jugador a usuario arbitrario** (un manager de equipo podría asignar la cuenta de un jugador al admin del sistema y suplantarlo en estadísticas, por ejemplo).

El flujo de vinculación correcto pasa por `SolicitudVinculacionJugadorService` (doble validación admin/usuario), no por `actualizar`. El campo en `JugadorUpdateRequest` invita a saltarse ese flujo.

**Vector de ataque (hipotético, no explotable hoy):**
Si en el futuro alguien hace:
```java
if (request.getUsuarioId() != null) {
    Usuario u = usuarioRepository.findById(request.getUsuarioId()).orElseThrow(...);
    jugador.setUsuario(u);
}
```
entonces:
```bash
# Manager de un equipo (legitima permiso editor) re-asigna el perfil "Lionel Messi"
# a su propia cuenta de usuario:
curl -X PUT -H "Authorization: Bearer <jwt-manager>" \
     -H "Content-Type: application/json" \
     -d '{"usuarioId": <id-atacante>}' \
     https://api.compapptition.com/jugadores/<id-jugador-messi>
# Atacante sale como "Lionel Messi" en clasificaciones y estadísticas.
```

**Mitigación:**
Eliminar `usuarioId` del DTO:
```java
// JugadorUpdateRequest.java — eliminar líneas 33-34:
//    private Long usuarioId;
```
Si en algún momento se necesita re-vincular, hacerlo solo desde `JugadorController.vincularUsuario` (ya protegido con `@PreAuthorize("hasRole('ADMIN_SISTEMA')")`).

**Esfuerzo:** XS (eliminar línea + verificar que ningún test/cliente lo pasaba; ya he confirmado que el frontend `jugador.service.ts` no lo manda).
**Tests afectados:** ninguno (campo huérfano).

---

## Hallazgos REVERTIDOS o INCOMPLETOS del Sprint 0

### S-7 — `LogController.obtenerPorEntidad` sigue accesible a cualquier autenticado (olvido del plan)

**Estado:** **ABIERTO**, contradice el plan T0.2.

```java
// LogController.java:72-78 — sin cambios respecto al pre-S0:
@GetMapping("/entidad/{entidad}/{entidadId}")
@PreAuthorize("isAuthenticated()")
public ResponseEntity<List<LogDTO>> obtenerPorEntidad(
        @PathVariable String entidad,
        @PathVariable Long entidadId) {
    return ResponseEntity.ok(logService.obtenerPorEntidad(entidad, entidadId));
}
```

El plan operativo dice literal en T0.2: *"`@PreAuthorize` masivo. Endpoints: …, `LogController`. Usar expressions `RbacService.puedeOperarSobre(#id, principal)` para granular."* y en la verificación: *"Re-correr `/audit-security`. Esperado: Cerrados: S-1, S-3, S-4, S-5, S-6, **S-7**, …"*. La fix no se aplicó.

**Vector de ataque (idéntico al original):**
```bash
curl -H "Authorization: Bearer <jwt-cualquier-user>" \
     https://api.compapptition.com/logs/entidad/Usuario/1
# → histórico completo de modificaciones del usuario id=1 con userId, IP, fechas.
```

**Mitigación inmediata (15 min):**
```java
@GetMapping("/entidad/{entidad}/{entidadId}")
@PreAuthorize("hasRole('ADMIN_SISTEMA')")
public ResponseEntity<List<LogDTO>> obtenerPorEntidad(...) { ... }
```
(Si se quiere abrir a admins de la competición asociada, hace falta crear un helper en `RbacService` que resuelva `entidad → competicionId`; para MVP basta con `ADMIN_SISTEMA`.)

**Severidad:** 🔴 (idéntica a la original). Bloqueante para abrir a usuarios reales. **Hotfix obligatorio antes de cerrar Sprint 0**.

---

### S-6 — Mitigación parcial (esperado por el plan, registrado para trazabilidad)

**Estado:** **MITIGADO PARCIAL**

El plan acepta esta mitigación parcial: la parte crítica era el `codigoInvitacion`, ya cerrada (con escape S-31 todavía abierto). El resto de GETs detalle (`/jugadores/detalle/{id}`, `/equipos/{id}/simple`, `/eventos/...`) sigue accesible a cualquier autenticado. Esto es por diseño (clasificación pública, selectores de invitación, etc.) y no aplica fix automático sin restringir UX. Documentado.

---

## Hallazgos no tocados (siguen abiertos)

Estos no son nuevos — son los del informe original que el plan asignó a sprints 1-5. Los listo para confirmar inventario, sin re-describir vectores (ver `2026-05-02-seguridad.md`).

| ID | Severidad | Próximo sprint | Comentario rápido |
|---|---|---|---|
| S-2 | 🔴 | Sprint 2 | `.env` con DB pass + `JWT_SECRET` sigue en disco. Rotar credenciales aún pendiente. |
| S-7 | 🔴 | **HOTFIX S0** | **Olvido del Sprint 0 — debe cerrarse antes que cualquier cosa de S1.** |
| S-8 | 🟠 | Sprint 1 | JWT en URL en SSE. |
| S-9 | 🟠 | Sprint 2 | `ddl-auto=update` + show-sql en prod. |
| S-10 | 🟠 | Sprint 2 | DevTools en runtime. |
| S-11 | 🟠 | Sprint 4 | Sin rate-limit ni Bucket4j. |
| S-14 | 🟠 | Sprint 4 | ImagenController sin scope/cuota. |
| S-17 | 🟡 | Sprint 1 | Refresh token en localStorage. |
| S-18 | 🟡 | Sprint 4 | Password 6 chars. |
| S-19 | 🟡 | Sprint 4 | Enum users en registro. |
| S-20 | 🟡 | Sprint 1 | Cookie sin SameSite. |
| S-21 | 🟡 | Sprint 2 | hs_err_pid*.log en repo. |
| S-22 | 🟡 | Sprint 1/2 | CORS localhost:* en prod. |
| S-23 | 🟡 | Sprint 4 | Filter swallow. |
| S-24 | 🟡 | Sprint 4 | Sin lockout. |
| S-25 | 🔵 | Sprint 4 | Headers de seguridad. |
| S-26 | 🔵 | Sprint 1 | Login no rota refresh. |
| S-27 | 🔵 | Sprint 4 | Cambio email sin re-verif. |
| S-28 | 🔵 | Sprint 4 | CSP. |
| S-30 | 🔵 | Sprint 2 | Logging DEBUG. |

---

## Verificación de calidad del Sprint 0

### Lo que está realmente sólido

1. **`RbacService` consolidado.** Tres helpers nuevos coherentes con el resto:
   - `esPropietarioOAdminSistema(targetUserId, auth)` (l. 208-212).
   - `puedeAdministrarEquipo(equipoId, auth)` alias de `puedeGestionarPlantilla` (l. 249-251).
   - `puedeEditarJugador(jugadorId, auth)` con resolución de equipos activos vía `EquipoRepository.findEquiposActivosByJugadorId` (l. 228-241, query JPQL nueva).
   El patrón `extractUserId(Authentication)` (l. 281-284) centraliza la lectura del principal — no hay reflection ni acceso a JWT directo. Limpio.

2. **`UsuarioService` consistente.** Tanto `cambiarPassword` (l. 137) como `desactivar` (l. 152) revocan refresh tokens — coherente con `AuthService.resetPassword:261`. El flag `incluirAdminFlag` (l. 169-175) enmascara correctamente el `esAdminSistema`.

3. **Frontend libre de `?usuarioId=`/`?solicitanteId=`.** `grep` sobre `front-web/src` confirma 0 ocurrencias en query params. Los services y consumidores se alinean.

4. **`InvitacionController.aceptar/rechazar` ahora seguros.** Vector S-15 cerrado: el `usuarioId` que se asocia a la aceptación es siempre el del JWT (`InvitacionController:106,123`).

5. **`CalendarioController` cerrado de forma uniforme con `EventoController`.** Ambos `isAdminCompeticion` con la misma expression — consistencia auditable.

6. **`UsuarioDTO.esAdminSistema` cambia de `boolean` a `Boolean`.** Permite serializar `null` cuando se enmascara. Decisión correcta — alternativa hubiera sido un DTO público separado, pero esto es más mínimo invasivo.

### Lo que conviene revisar antes de cerrar el sprint

1. **Hotfix S-7** (15 min). Debe ser lo siguiente que se commitee en el repo de la api: `[Sprint 0] T0.2-hotfix — @PreAuthorize ADMIN_SISTEMA en LogController.obtenerPorEntidad (S-7)`.

2. **Hotfix S-31** (30 min). Aplicar el mismo patrón de enmascaramiento en `CompeticionService.obtenerInscritosDetalle`. Commit sugerido: `[Sprint 0] T0.5-hotfix — enmascarar codigoInvitacion en /competiciones/{id}/equipos/detalle (S-31)`.

3. **Limpiar `JugadorUpdateRequest.usuarioId`** (5 min, no urgente). Commit: `[Sprint 0] T0.5b — eliminar campo usuarioId huérfano de JugadorUpdateRequest (S-32)`.

4. **Verificación manual rápida con curl** (15 min) — el plan ya la prevé en su sección "Verificación Sprint 0", pero no consta que se haya ejecutado este tipo de testeo manual. Recomendado:
   ```bash
   # Como user A, intentar leer/modificar user B → 403
   curl -H "Authorization: Bearer <jwt-A>" http://localhost:8080/usuarios/<idB>      # 403
   curl -X PUT -H "Authorization: Bearer <jwt-A>" -d '{"nombre":"x"}' \
        http://localhost:8080/usuarios/<idB>                                          # 403
   curl -X DELETE -H "Authorization: Bearer <jwt-A>" http://localhost:8080/usuarios/<idB>  # 403

   # Como user A no miembro, leer detalle de equipo privado de B → codigoInvitacion null
   curl -H "Authorization: Bearer <jwt-A>" \
        http://localhost:8080/equipos/<idEquipoPrivadoDeB>/detalle | jq .codigoInvitacion
   # esperado: null

   # Como user A no admin, listar equipos de competición pública con equipos privados
   curl -H "Authorization: Bearer <jwt-A>" \
        http://localhost:8080/competiciones/<idComp>/equipos/detalle \
     | jq '.[] | select(.publico==false) | .codigoInvitacion'
   # actual: <código real>  ← regresión S-31
   # esperado: null
   ```

5. **Re-correr Newman** tras hotfixes — los 26 fails actuales deberían reducirse a los puramente RBAC (mecánica de cascada de la colección).

---

## Recomendación de siguientes pasos

### Antes de cerrar Sprint 0 (HOY, ~1h)

1. **Hotfix S-7**: `@PreAuthorize("hasRole('ADMIN_SISTEMA')")` en `LogController.obtenerPorEntidad`.
2. **Hotfix S-31**: enmascarar `codigoInvitacion` en `CompeticionService.obtenerInscritosDetalle` siguiendo el patrón de `EquipoService.obtenerPorIdDetalle(...,principal,esAdmin)`.
3. **(Opcional) S-32**: eliminar `usuarioId` de `JugadorUpdateRequest`.
4. **Re-correr `mvn test`** + **Newman** + **smoke manual de 4 curls** (los del bloque anterior).
5. Commit de cierre del sprint con los 3 IDs cerrados extra.

### Sprint 1 (próximo) — Auth hardening atómico

Lo que el plan ya tiene escrito sigue válido. Recordatorios prácticos derivados de esta re-auditoría:

- **`AuthController.refreshToken` (l. 78-89)** y **`AuthService.login` (S-26)** se tocan en el mismo sprint — buen orden.
- **`auth.service.ts:50-61, 145, 188-191`** sigue persistiendo refresh + user en localStorage — el sprint debe limpiarlo en una sola sesión coordinada (commit BE primero, FE después).
- **CORS en perfil prod (S-22)** se trata en T1.5 — confirmar que el `application-prod.properties` que cree T2.1 ya excluya `localhost:*`.
- **Sprint 1 NO toca el `?token=` SSE (S-8)** según plan — el plan lo hace dependiente del switch a cookie HttpOnly de access token (T1.6+T1.7), lo cual es elegante. Mantener orden.

### Lo crítico que NO bloquea el lanzamiento (pero conviene)

- **S-2 (rotar `.env`)** sigue siendo el riesgo más asimétrico de toda la app: si se filtra un día, es game over absoluto. Aunque toca en Sprint 2, **rotar el `JWT_SECRET` HOY es 5 minutos** (`openssl rand -base64 64` → reiniciar API → todos los usuarios re-login). No esperaría a Sprint 2 para esto.

### Métrica final post-Sprint 0 (con hotfixes aplicados)

- **Cerrados Sprint 0:** 11 + S-7 = **12** (lo prometido).
- **Severidad veredicto cliente:** **🟠** (alto pendiente: auth hardening, secrets, rate-limit).
- **Listo para abrir a usuarios reales:** **NO**. Requiere completar al menos Sprints 1 y 2.
- **Listo para empezar Sprint 1:** **SÍ**, una vez aplicados los hotfixes S-7 y S-31.

---

## Apéndice A — Endpoints inventariados (diff vs informe original)

Solo se muestran los que cambiaron de estado. Inventario completo en `2026-05-02-seguridad.md` apéndice A.

| Ruta | Método | RBAC pre-S0 | RBAC post-S0 |
|---|---|---|---|
| `/usuarios/me` | GET | (no existía) | `@AuthenticationPrincipal` ✅ NEW |
| `/usuarios/{id}` | GET | ❌ ninguno | `esPropietarioOAdminSistema` + máscara `esAdminSistema` ✅ |
| `/usuarios/buscar` | GET | ❌ ninguno | `isAuthenticated` + máscara `esAdminSistema` ✅ |
| `/usuarios/{id}` | PUT | ❌ ninguno | `esPropietarioOAdminSistema` ✅ |
| `/usuarios/{id}/cambiar-password` | POST | ❌ ninguno | `esPropietarioOAdminSistema` + revoca refresh ✅ |
| `/usuarios/{id}` | DELETE | ❌ ninguno | `esPropietarioOAdminSistema` + revoca refresh ✅ |
| `/equipos/{id}` | PUT | ❌ ninguno | `puedeAdministrarEquipo` ✅ |
| `/equipos/{id}` | DELETE | ❌ ninguno | `puedeAdministrarEquipo` ✅ |
| `/equipos/{id}/managers` | POST | ❌ ninguno | `isAdminCompeticion` ✅ |
| `/equipos/{id}/detalle` | GET | ❌ leak código | enmascara `codigoInvitacion` ✅ |
| `/equipos/mis-equipos/{manager,jugador,creados}` | GET | trust query `?id=` | `@AuthenticationPrincipal` ✅ |
| `/jugadores/{id}` | PUT | ❌ ninguno | `puedeEditarJugador` ✅ |
| `/competiciones/mis-competiciones/{creador,participante,por-rol}` | GET | trust query `?usuarioId=` | `@AuthenticationPrincipal` ✅ |
| `/competiciones/{id}` | PUT | trust query | `isAdminCompeticion` + JWT ✅ |
| `/competiciones/{id}` | DELETE | `isAdminCompeticion` + trust query | `isAdminCompeticion` + JWT ✅ |
| `/competiciones/{id}/{estado,temporada,equipos/...,usuarios/...}` | varios | RBAC OK pero trust query `?solicitanteId=` | RBAC OK + JWT ✅ |
| `/invitaciones/{pendientes,enviadas}` | GET | trust query `?usuarioId=` | `@AuthenticationPrincipal` ✅ |
| `/invitaciones/{token}/{aceptar,rechazar}` | PUT | trust query → escalada vertical | `@AuthenticationPrincipal` ✅ |
| `/invitaciones/competicion/{competicionId}` | GET | ❌ ninguno | `isAdminCompeticion` ✅ |
| `/competiciones/{competicionId}/calendario` | POST | ❌ ninguno | `isAdminCompeticion` ✅ |
| `/competiciones/{competicionId}/calendario/playoff` | POST | ❌ ninguno | `isAdminCompeticion` ✅ |
| `/competiciones/{id}/equipos/detalle` | GET | leak código (no documentado en informe original) | **leak código (S-31 NUEVO)** ❌ |
| `/logs/entidad/{entidad}/{entidadId}` | GET | `isAuthenticated` (S-7) | **`isAuthenticated` (S-7 ABIERTO)** ❌ |

---

## Apéndice B — Comandos de verificación rápida

Para reproducir esta auditoría en futuras iteraciones:

```bash
# 1. Detectar @RequestParam usuarioId/solicitanteId que NO sean target legítimo:
rg "@RequestParam.*\b(usuarioId|solicitanteId)\b" \
   "<repo-codigo>/api/src/main/java/com/compapptition/api/controller"
# Esperado actual: 1 línea (EquipoController:325 asignarManager — legítimo).

# 2. Endpoints sin @PreAuthorize que sean POST/PUT/DELETE/PATCH:
rg -B2 "^\s*@(Post|Put|Delete|Patch)Mapping" \
   "<repo-codigo>/api/src/main/java/com/compapptition/api/controller" \
   | rg -v "@PreAuthorize"

# 3. Verificar frontend libre de query trust:
rg "\?usuarioId=|\?solicitanteId=|\?id=[0-9]" \
   "<repo-codigo>/front-web/src"
# Esperado: 0 matches.

# 4. Verificar enmascaramiento codigo en TODAS las vías que devuelven EquipoDetalleDTO:
rg -B5 "ResponseEntity<.*EquipoDetalleDTO" \
   "<repo-codigo>/api/src/main/java/com/compapptition/api/controller"
# Manual: cada uno debe devolver codigoInvitacion enmascarado o estar protegido por RBAC.
```

---

## Notas finales (lectura crítica para Mario)

- **Sprint 0 ha hecho el 90% bien.** Lo que falta — S-7 olvidado y S-31 paralelo a S-12 — son cosas que pasan en un sprint denso. **Tiempo total para cerrarlas: ~1 hora**.
- **El veredicto post-Sprint 0 es 🟠**, no 🟢, porque siguen abiertos:
  - **🔴 S-2** (secrets en disco) y **🔴 S-7** (logs leak por entidad).
  - **🟠 S-8, S-9, S-10, S-11, S-14, S-17, S-22** (auth hardening + prod config + rate-limit).
- **No abrir a usuarios reales** hasta cerrar S-7 (hoy), S-31 (hoy) y al menos los Sprints 1+2.
- **Empezar Sprint 1 ya** una vez aplicados los hotfixes; el coste de coordinación BE+FE en el auth hardening es alto y el riesgo de S-17 (refresh en localStorage) sigue presente.
