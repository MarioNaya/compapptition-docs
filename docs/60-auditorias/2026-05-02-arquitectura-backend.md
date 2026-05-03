# Auditoría Backend Spring Boot — Arquitectura, Calidad y Antipatrones

- **Fecha:** 2026-05-02
- **Auditor:** spring-architect
- **Repo:** `Desktop/compapptition/api/` (Spring Boot 4.0.2, Java 21, JJWT 0.12.6, MapStruct 1.6.3, MySQL/H2)
- **Scope:** controllers (16), services (26), repositorios (24), mappers (14), entidades (24), config (9), tests (33 archivos), exception handler, scheduler.
- **Auditoría hermana:** `2026-05-02-seguridad.md` (30 hallazgos, IDs S-N). Esta auditoría cubre **arquitectura/calidad**; cuando un punto cruza con seguridad se referencia con `[ref S-N]`.

---

## 1. Veredicto: 🟡 Amarillo — listo para piloto controlado, no para producción abierta

El backend muestra un **nivel de calidad notable para un TFG**: separación de capas correcta, DTOs duales `Simple/Detalle` bien aplicados, MapStruct con políticas explícitas, `@Transactional(readOnly = true)` en la mayoría de lecturas, RBAC centralizado en `RbacService`, `@RestControllerAdvice` global, JWT stateless, logging asíncrono desacoplado, SSE bien encapsulado y tests unitarios + integración con H2 cubriendo flujos críticos.

Lo que arrastra deuda y bloquea “producción abierta”:

1. **Cascade `ALL` por defecto en TODAS las relaciones to-many** (Equipo, Competicion, Evento, Jugador, Usuario, Conversacion, Deporte). Cualquier `repository.delete()` sobre la raíz desencadena eliminación recursiva masiva sin protección. Se mitiga por las comprobaciones `getCompeticiones().isEmpty()`, pero estas a su vez fuerzan lecturas LAZY innecesarias.
2. **`SolicitudVinculacionJugadorService.pendientesParaUsuario` ejecuta `repo.findAll()` y filtra en memoria** — escalabilidad rota.
3. **Identidad del usuario duplicada en query string + JWT** en ~14 endpoints — antipatrón estructural (también es el bloqueante S-1, S-16 en seguridad).
4. **N+1 latente en listados** que devuelven `CompeticionSimpleDTO` (acceso a `deporte.nombre` con `findByPublicasActivas` y similares sin `JOIN FETCH`).
5. **`MensajeriaService.listarConversaciones` dispara 2 queries por conversación** dentro de un stream síncrono.
6. **Lógica de bloqueo de playoff duplicada** entre `EventoService.estaBloqueado` y `EstadisticaService.eventoBloqueado` (con comentario que reconoce el problema).
7. **`ddl-auto=update` + `show-sql=true`** en producción.
8. **Endpoints sin `@PreAuthorize`** en operaciones sensibles: `JugadorController.actualizar`, `EquipoController` (CRUD básico, ver D22), `CalendarioController` (ambos endpoints), `ConversacionController` (sin verificación de membresía a nivel anotación, se delega al service), `UsuarioController.actualizar/desactivar/cambiarPassword`.

**Resumen severidades (esta auditoría):**

| Severidad | Cantidad |
|---|---|
| 🔴 Crítico | 4 |
| 🟠 Mayor | 11 |
| 🟡 Menor | 9 |
| 🟢 Sugerencia | 6 |

Total: **30 hallazgos**.

---

## 2. Resumen ejecutivo — qué brilla y qué arrastra

### Lo que brilla

- **Capas limpias**: controllers REST → services con `@Transactional` → repositories `JpaRepository`. Sin acceso a repos desde controllers. Sin lógica de negocio en controllers (con la excepción de la conversión cookie en `AuthController`).
- **Constructor injection con Lombok** (`@RequiredArgsConstructor`). **Cero `@Autowired` en campos**.
- **DTOs Simple/Detalle** consistentes y mappers MapStruct bien configurados (`unmappedTargetPolicy = IGNORE`, `nullValuePropertyMappingStrategy = IGNORE`).
- **Excepciones de dominio** propias (`BadRequestException`, `ResourceNotFoundException`, `UnauthorizedException`, `InternalStateException`) con `@RestControllerAdvice` global que las traduce a HTTP coherente.
- **JWT stateless** con extracción de claims sin tocar BD; claims con `userId` y `esAdminSistema` para evitar lookups en cada request.
- **Auditoría asíncrona** desacoplada (`LogService` + `LogAsyncWriter @Async @Transactional`) con captura defensiva.
- **Notificaciones SSE** con `ConcurrentHashMap` + `CopyOnWriteArrayList` y limpieza de emitters en callbacks.
- **Tests JUnit con Mockito** que mockean repos correctamente y aserciones AssertJ (no `assertNotNull` débiles). Integración con H2 + perfil `test` + `application-test.properties` con `ddl-auto=create-drop`. 174/174 OK.
- **Anti-edición playoff** (`EventoService.estaBloqueado` + `asegurarNoBloqueado`) bien aislado y reutilizable, aunque duplicado en `EstadisticaService`.
- **CORS y `@EnableMethodSecurity`** habilitados; `SecurityConfig` STATELESS, BCrypt para passwords, refresh-token rotation.
- **Lazy fetch por defecto** en TODAS las asociaciones to-one. Sin un solo `FetchType.EAGER` en el código.
- **Convención hispana coherente** (`obtenerPorIdSimple/Detalle`, `crear`, `actualizar`, `eliminar`) — fácil de leer.

### Lo que arrastra deuda

- **Identidad por query**: `usuarioId`/`solicitanteId` viajan repetidamente como `@RequestParam` cuando podrían leerse del JWT (≈14 ocurrencias). Antipatrón de diseño + superficie IDOR.
- **Cascade ALL por todas partes** en entidades raíz; la comprobación `equipo.getCompeticiones().isEmpty()` antes de borrar es la única red.
- **`findAll()` filtrado en memoria** en `SolicitudVinculacionJugadorService.pendientesParaUsuario`.
- **N+1 latente** en `CompeticionRepository.findByPublicasActivas`, `findByCreadorId`, `findByUsuarioParticipante`, `findByUsuarioYRol`, `findByJugadorUsuarioId` — todas sin `JOIN FETCH` para `deporte` que el mapper lee.
- **N+1 explícito** en `MensajeriaService.toSimpleDTO` (2 queries por conversación) y en `ClasificacionService.calcularClasificacion` (`eventoEquipoRepository.findByEventoId(evento.getId())` por cada evento finalizado dentro del bucle).
- **Duplicación** de lógica de bloqueo playoff entre `EventoService` y `EstadisticaService` (admitida en comentario).
- **God-services con muchas dependencias**: `EventoService` (14 deps inyectadas, 913 LoC), `CompeticionService` (12 deps, 676 LoC), `EquipoService` (8 deps, 542 LoC), `EstadisticaService` (11 deps, 437 LoC). No son inmanejables, pero rozan la frontera.
- **`@Transactional` (no readOnly)** en operaciones puramente de lectura (`obtenerInscritosSimple/Detalle`).
- **`@PreAuthorize` ausente** en endpoints sensibles (`UsuarioController`, `JugadorController.actualizar`, `EquipoController.eliminar/actualizar`, `CalendarioController`, `ConversacionController`).
- **Manejador genérico** `Exception.class` en `GlobalExceptionHandler` y `JwtAuthenticatorFilter` que silencia *cualquier* error con `log.error` + 500 genérico.
- **Mensajes hard-coded en español** en excepciones — sin i18n; aceptable para TFG.
- **Typos** en mensajes de excepción (`"Rol ogrecido desconocido"` en `InvitacionService:241`).
- **`fechaEvento` sincronizado por `@PrePersist/@PreUpdate`** con `fechaHora` — duplicación de columna en BD que parece código muerto / migración a medias.
- **`competicion.getEquipos().stream().filter(...).count()` dentro de `@Mapping(expression = ...)`** en `CompeticionMapper.toDetalleDTO` y `toInfoDTO` — fuerza inicialización LAZY del set entero solo para contar.

---

## 3. Hallazgos

### 3.1 Arquitectura y separación de capas

#### 🔴 [A-1] God-services con responsabilidad difusa
**Ubicación:** `service/EventoService.java` (913 LoC, 14 dependencias inyectadas), `service/CompeticionService.java` (676 LoC, 12 dependencias), `service/EquipoService.java` (542 LoC, 8 dependencias).
**Categoría:** Arquitectura · Cohesión.
**Descripción:** `EventoService` mezcla 5 responsabilidades distintas: CRUD de eventos, registro de resultado + recálculo de clasificación, avance automático de bracket playoff (~210 LoC: `procesarAvancePlayoff`, `encontrarSerie`, `determinarGanador`, `determinarGanadorPartidoUnico`, `determinarGanadorAgregado`, `determinarGanadorBestOf`), notificación a participantes (~50 LoC), estadísticas por evento. Inyecta 14 colaboradores (incluido `equipoManagerRepository`, `equipoJugadorRepository`, `usuarioRolCompeticionRepository` solo para fan-out de notificación). `CompeticionService` mezcla CRUD, gestión de equipos inscritos, gestión de roles, transición de temporada y notificaciones. La regla informal “si tienes >5 dependencias, el servicio tiene >1 responsabilidad” se rompe.
**Impacto:** Mantenibilidad. Tests con 14 `@Mock` indican fricción al evolucionar. Riesgo de mezclar transacciones con responsabilidades dispares.
**Propuesta:**
- Extraer `PlayoffAdvanceService` (`procesarAvancePlayoff`, `encontrarSerie`, todo `determinarGanador*`).
- Extraer `EventoNotificacionService` (toda la lógica de fan-out a managers + roles + jugadores con cuenta).
- En `CompeticionService`, mover gestión de inscripciones a un `InscripcionEquipoService` (ya existen `competicionEquipoRepository.findActivos…` que pueden migrar).
**Esfuerzo:** L · **Riesgo de regresión:** medio (toca 5+ tests) · **Tests afectados:** `EventoServiceTest`, `CompeticionServiceTest`, posibles ITs.

---

#### 🔴 [A-2] Identidad de usuario duplicada en query string + JWT (acoplamiento + IDOR)
**Ubicación:** `controller/CompeticionController.java:118, 130, 146, 180, 196, 217, 237, 282, 302, 362`; `controller/EquipoController.java:307`; `controller/InvitacionController.java:62, 74, 101, 116`.
**Categoría:** Arquitectura · API design.
**Descripción:** Endpoints como `PUT /competiciones/{id}?usuarioId=X` o `PUT /invitaciones/{token}/aceptar?usuarioId=X` exigen `@RequestParam Long usuarioId` cuando ese dato YA está en el JWT y disponible vía `@AuthenticationPrincipal CustomUserDetails`. Es:
1. **Antipatrón estructural** — la identidad del actor no debe transitar por la API; siempre del contexto de seguridad.
2. **Bug de seguridad** ya catalogado como S-1/S-16 en la auditoría hermana (escalada de privilegios al manipular el query).
3. Crea acoplamiento entre frontend y backend que genera errores de cableado al cambiar contratos.
**Impacto:** Doble: arquitectónico (acoplamiento + duplicación) y seguridad (suplantación). Cuando el frontend olvida pasar el query, el endpoint rompe; cuando lo pasa con un ID ajeno, se ejecuta como ese usuario.
**Propuesta:**
```java
// actual
@PutMapping("/{id}")
public ResponseEntity<CompeticionDetalleDTO> actualizar(
        @PathVariable Long id,
        @Valid @RequestBody CompeticionUpdateRequest request,
        @RequestParam Long usuarioId) {
    return ResponseEntity.ok(competicionService.actualizar(id, request, usuarioId));
}

// propuesto
@PutMapping("/{id}")
@PreAuthorize("@rbacService.isAdminCompeticion(#id, authentication)")
public ResponseEntity<CompeticionDetalleDTO> actualizar(
        @PathVariable Long id,
        @Valid @RequestBody CompeticionUpdateRequest request,
        @AuthenticationPrincipal CustomUserDetails user) {
    return ResponseEntity.ok(competicionService.actualizar(id, request, user.getId()));
}
```
Aplicar el patrón a los 14 sitios listados. Eliminar `validarPermisoEdicion` cuando ya está cubierto por `@PreAuthorize` (si `RbacService.isAdminCompeticion` engloba creador o admin).
**Esfuerzo:** M · **Riesgo de regresión:** medio (si frontend manda el query, no falla; si depende del query, sí). Toca contratos. **Tests afectados:** ITs de competición/invitación, posible Postman colección.

---

#### 🔴 [A-3] `findAll()` filtrado en memoria en bandeja de pendientes
**Ubicación:** `service/SolicitudVinculacionJugadorService.java:193-197`.
**Categoría:** Performance · Antipatrón JPA.
**Descripción:**
```java
List<SolicitudVinculacionJugador> pendientesAdmin = repo.findAll().stream()
        .filter(s -> s.getEstado() == Estado.PENDIENTE_ADMIN)
        .filter(s -> rbacService.puedeGestionarPlantillaParaUsuario(s.getEquipo().getId(), usuarioId))
        .toList();
```
Y dentro del filtro, `puedeGestionarPlantillaParaUsuario` ejecuta hasta **3 queries adicionales por solicitud** (`existsByIdAndCreadorId`, `existsByEquipoIdAndUsuarioId`, `existsAdminCompeticionForEquipo`). El comentario reconoce el problema (`"basta con un filtro post-fetch"`). Cuando haya 1k solicitudes, esto degenera en miles de consultas y un `findAll()` que carga toda la tabla.
**Impacto:** Escalabilidad. Inaceptable en cuanto crezca la tabla.
**Propuesta:** Crear consulta JPQL específica que reciba `usuarioId` y la lista de equipos donde es legitimo (creador + manager + admin de comp del equipo), todo en una sola query con `IN` o `EXISTS`. Ejemplo:
```java
@Query("SELECT s FROM SolicitudVinculacionJugador s " +
       "WHERE s.estado = 'PENDIENTE_ADMIN' " +
       "AND (s.equipo.creador.id = :usuarioId " +
       "  OR EXISTS (SELECT m FROM EquipoManager m WHERE m.equipo = s.equipo AND m.usuario.id = :usuarioId) " +
       "  OR EXISTS (SELECT urc FROM UsuarioRolCompeticion urc " +
       "             JOIN s.equipo.competiciones ce " +
       "             WHERE urc.usuario.id = :usuarioId " +
       "             AND urc.competicion.id = ce.competicion.id " +
       "             AND urc.rol.nombre = 'ADMIN_COMPETICION'))")
List<SolicitudVinculacionJugador> findPendientesAdminParaUsuario(@Param("usuarioId") Long usuarioId);
```
**Esfuerzo:** S · **Riesgo de regresión:** bajo (cambio aislado) · **Tests afectados:** añadir IT en `SolicitudVinculacionJugadorService`.

---

#### 🔴 [A-4] Cascade ALL en TODAS las relaciones to-many con orphanRemoval
**Ubicación:** `entity/Equipo.java:60-77`, `entity/Competicion.java:83-100`, `entity/Evento.java:93-98`, `entity/Jugador.java:59-64`, `entity/Usuario.java:68`, `entity/Conversacion.java:58`, `entity/Deporte.java:45`.
**Categoría:** JPA · Riesgo de pérdida de datos.
**Descripción:** Casi todas las raíces declaran `cascade = CascadeType.ALL, orphanRemoval = true` para sus colecciones to-many. Implicaciones:
- Eliminar un `Equipo` cascadea a `EquipoJugador`, `CompeticionEquipo`, `EventoEquipo`, `EquipoManager`, `Clasificacion`. Si por alguna ruta llega un `delete` directo (no a través de `EquipoService.eliminar`, que valida `getCompeticiones().isEmpty()`), se borra el histórico.
- En `Competicion`, cascade ALL incluye `eventos`, `clasificaciones`, `usuariosRol` y la `configuracion`. Eliminar competición destruye historial completo. Y precisamente esto bloqueaba antes el log de auditoría: hubo que añadir `LogService.clearCompeticion` (`CompeticionService.java:319`) para limpiar FK en logs antes de borrar — solo eso evita constraint violation.
- `Usuario.rolesCompeticion` con cascade ALL: borrar usuario → borra todos sus URC. Aceptable si se diseña para soft-delete.
- En cuanto el dominio crezca y aparezca un endpoint `DELETE` con persistencia transitiva por error, se pierde data.
**Impacto:** Riesgo de pérdida masiva de datos en operaciones legítimas o por bug.
**Propuesta:**
- Sustituir `CascadeType.ALL` por `{PERSIST, MERGE}` en las raíces que **no quieren** propagar borrado (Equipo, Competicion, Usuario, Deporte). Mantener `REMOVE` solo donde forme parte de la semántica (ej. `Evento → EventoEquipo`, `Conversacion → Mensaje`).
- En `Equipo` y `Competicion` consolidar política: el borrado físico no debería tocar historial. Considerar **soft-delete** con flag `eliminado/activo` y filtro a nivel servicio.
- Dejar `orphanRemoval = true` solo donde la colección es composición real (Competicion → ConfiguracionCompeticion, Evento → EventoEquipo).
**Esfuerzo:** M · **Riesgo de regresión:** alto (cambia semántica de cascade — habrá que revisar tests de eliminación) · **Tests afectados:** ITs de Competicion/Equipo/Evento; revisar `eliminar()` en cada service.

---

#### 🟠 [A-5] Lógica de bloqueo de playoff duplicada con comentario que lo reconoce
**Ubicación:** `service/EventoService.java:108-119` (`estaBloqueado`) y `service/EstadisticaService.java:426-436` (`eventoBloqueado`).
**Categoría:** Código limpio · Duplicación.
**Descripción:** La misma lógica con misma firma, mismo cuerpo y mismo recurso de repo se replica en dos services. El comentario en `EstadisticaService:422` dice: *"Réplica simplificada de la lógica de bloqueo de playoff que vive en EventoService.estaBloqueado. Se mantiene aquí para evitar la dependencia circular EventoService↔EstadisticaService."* Esto es síntoma de mal diseño: la dependencia circular se evitaría si la lógica viviera en su propio service o en una clase utilitaria.
**Impacto:** Si cambia la regla de bloqueo (ej. añadir reglas para grupos+playoff), hay que modificarla en dos sitios. Riesgo de drift silencioso.
**Propuesta:** Extraer a un componente puro:
```java
@Component
@RequiredArgsConstructor
public class PlayoffBloqueoChecker {
    private final EventoRepository eventoRepository;
    public boolean estaBloqueado(Evento e) { ... }
    public void asegurarNoBloqueado(Evento e) { ... }
}
```
Inyectar en `EventoService` y `EstadisticaService`. Eliminar la duplicación.
**Esfuerzo:** S · **Riesgo de regresión:** bajo · **Tests afectados:** ninguno si se respeta el contrato.

---

#### 🟠 [A-6] Validación de permisos vive en service Y `@PreAuthorize` (defensa, pero confunde)
**Ubicación:** `service/CompeticionService.java:558-564` (`validarPermisoEdicion`) llamado desde `actualizar`, `eliminar`, `cambiarTemporada`, `altaEquipo`, `bajaEquipo`, `cambiarEstado`, `quitarUsuario`. Estos endpoints ya tienen `@PreAuthorize("@rbacService.isAdminCompeticion(#id, authentication)")`.
**Categoría:** Arquitectura · Defensa en profundidad vs duplicación.
**Descripción:** Cuando hay defensa en profundidad coherente está bien. Pero aquí el service usa `validarPermisoEdicion(competicion, usuarioId)` que recibe un `usuarioId` por parámetro — y ese parámetro viene del query string (A-2). Si el query no coincide con el JWT, `@PreAuthorize` autoriza pero el service falla. Resultado: el contrato de error es ambiguo; al usuario legítimo le devuelve "No tienes permisos" si el frontend manda mal el query.
**Impacto:** Confusión semántica y mensaje de error contraintuitivo. Hace dura la lectura del código.
**Propuesta:** Una vez aplicada A-2 (eliminar `usuarioId` del query y leerlo de `@AuthenticationPrincipal`), `validarPermisoEdicion` se vuelve redundante con `@PreAuthorize`. Eliminarlo del service o mantenerlo solo para flujos internos donde no haya `@PreAuthorize`. Documentar la elección.
**Esfuerzo:** S · **Riesgo de regresión:** bajo · **Tests afectados:** ITs de competición.

---

### 3.2 JPA / persistencia

#### 🟠 [A-7] N+1 latente en listados que mapean `deporteNombre`
**Ubicación:** `repository/CompeticionRepository.java:31-33` (`findByPublicasActivas`), `41-45` (`findByCreadorId`), `53-58` (`findByUsuarioParticipante`), `68-75` (`findByUsuarioYRol`), `86-95` (`findByJugadorUsuarioId`); explotado en `CompeticionMapper.toSimpleDTO` línea 70 (`source = "deporte.nombre"`).
**Categoría:** Performance · JPA N+1.
**Descripción:** `findByPublicasActivas` y similares NO incluyen `LEFT JOIN FETCH c.deporte`. Como `deporte` es `@ManyToOne LAZY`, cuando el mapper accede a `competicion.getDeporte().getNombre()` para cada elemento de la página, se dispara una query por fila. Para una página de 10 ítems = 1 + 10 queries. La búsqueda paginada (`searchPublicas`, línea 152) sí lo hace bien — la inconsistencia evidencia que el problema se vio una vez pero no se generalizó.
**Impacto:** Performance en endpoints públicos (`GET /competiciones/publicas/simple`). Solo 11 queries por página de 10, pero degrada con concurrencia y el pool Hikari es de 4 conexiones.
**Propuesta:** Añadir `LEFT JOIN FETCH c.deporte` en las cinco queries listadas. La distinct para `Page` con join fetch a `ManyToOne` no rompe el `count`.
```java
@Query("SELECT c FROM Competicion c " +
       "LEFT JOIN FETCH c.deporte " +
       "WHERE c.publica = true AND c.estado = 'ACTIVA'")
Page<Competicion> findByPublicasActivas(Pageable pageable);
```
**Esfuerzo:** S · **Riesgo de regresión:** bajo · **Tests afectados:** ninguno (las consultas ya devuelven Competicion).

---

#### 🟠 [A-8] N+1 explícito en `MensajeriaService.listarConversaciones`
**Ubicación:** `service/MensajeriaService.java:64-70` y `208-228` (helper `toSimpleDTO`).
**Categoría:** Performance · N+1.
**Descripción:** `listarConversaciones` itera la lista de conversaciones del usuario y para cada una llama a `toSimpleDTO`, que ejecuta:
- `mensajeRepository.findTopByConversacionId(...)` (1 query por conversación).
- `mensajeRepository.countByConversacionIdAndAutorIdNotAndLeidoAtIsNull(...)` (1 query más).
Total: `1 + 2N` queries. Con 50 conversaciones, son 101 queries por petición de bandeja.
**Impacto:** Performance directa en bandeja de mensajería; cualquier polling habitual desde el frontend lo amplifica.
**Propuesta:** Reescribir como una sola consulta agrupada que devuelva el último mensaje y el contador no leído por conversación. Ejemplo en SQL pseudo:
```sql
SELECT c.id, c.fecha_ultimo_mensaje,
       (SELECT m.contenido FROM mensaje m
        WHERE m.conversacion_id = c.id ORDER BY m.fecha_envio DESC LIMIT 1) AS ultimo,
       (SELECT COUNT(*) FROM mensaje m
        WHERE m.conversacion_id = c.id
        AND m.autor_id <> :usuarioId AND m.leido_at IS NULL) AS unread
FROM conversacion c
WHERE c.usuario_a_id = :usuarioId OR c.usuario_b_id = :usuarioId
ORDER BY c.fecha_ultimo_mensaje DESC
```
O bien materializar en `Conversacion` los campos `ultimoMensaje` y un contador denormalizado actualizado en `enviarMensaje`/`marcarComoLeido`.
**Esfuerzo:** M · **Riesgo de regresión:** bajo · **Tests afectados:** `MensajeriaServiceTest`.

---

#### 🟠 [A-9] N+1 en `ClasificacionService.calcularClasificacion` (bucle por evento)
**Ubicación:** `service/ClasificacionService.java:289-309`.
**Categoría:** Performance · N+1 dentro de transacción de mutación.
**Descripción:** Por cada `evento` finalizado:
```java
List<EventoEquipo> equiposEvento = eventoEquipoRepository.findByEventoId(evento.getId());
```
En una temporada con N partidos, son N queries adicionales solo para los equipos. Con 200 eventos por liga grande, +200 queries. La query `eventoRepository.findFinalizadosByCompeticionIdAndTemporada` no hace `JOIN FETCH e.equipos`, así que cuando se accede aquí los `EventoEquipo` están lazy, pero el flujo opta por una query nueva en lugar de aprovechar el grafo.
**Impacto:** El recálculo se invoca tras cada `registrarResultado` y desde `cambiarEstado` cuando se reabre. Latencia visible en cuanto la temporada crezca.
**Propuesta:** Añadir variante en `EventoRepository`:
```java
@Query("SELECT DISTINCT e FROM Evento e " +
       "LEFT JOIN FETCH e.equipos ee " +
       "LEFT JOIN FETCH ee.equipo " +
       "WHERE e.competicion.id = :competicionId AND e.estado = 'FINALIZADO' " +
       "AND (e.temporada = :temporada OR (:temporada = 1 AND e.temporada IS NULL))")
List<Evento> findFinalizadosByCompeticionIdAndTemporadaWithEquipos(...);
```
Y eliminar la llamada a `eventoEquipoRepository.findByEventoId` dentro del bucle.
**Esfuerzo:** S · **Riesgo de regresión:** bajo · **Tests afectados:** `ClasificacionServiceTest` (ya cubierto pero asegurar el contrato).

---

#### 🟠 [A-10] `numEquipos` en `CompeticionMapper` fuerza inicialización de colección lazy
**Ubicación:** `mapper/CompeticionMapper.java:41-44, 57-60`.
**Categoría:** Performance · JPA.
**Descripción:**
```java
@Mapping(target = "numEquipos",
    expression = "java(competicion.getEquipos() != null ? " +
        "(int) competicion.getEquipos().stream()" +
        ".filter(e -> e.isActivo()).count() : 0)")
```
Esto fuerza la inicialización de la colección `equipos` (lazy) cargando TODAS las inscripciones solo para contar. Para `findByIdWithDetails` (que NO hace fetch de equipos), cada acceso al mapper de detalle dispara N queries para los `CompeticionEquipo`.
**Impacto:** Performance + acoplamiento del mapper al estado de hidratación de Hibernate.
**Propuesta:** Calcular en una query dedicada `competicionEquipoRepository.countActivosByCompeticionId(id)` y pasarlo al mapper como contexto, o exponerlo como un campo derivado en una proyección JPA. Alternativa rápida: añadir `@Formula("(SELECT COUNT(*) FROM competicion_equipo ce WHERE ce.competicion_id = id AND ce.activo = true)")` directamente en la entidad `Competicion`.
**Esfuerzo:** S · **Riesgo de regresión:** bajo · **Tests afectados:** `CompeticionMapperTest` (ajustar fixture).

---

#### 🟠 [A-11] `equipo.getCompeticiones().isEmpty()` antes de eliminar fuerza N queries
**Ubicación:** `service/EquipoService.java:245-247`, `service/JugadorService.java:223-225`.
**Categoría:** Performance · JPA.
**Descripción:**
```java
if (!equipo.getCompeticiones().isEmpty()) {
    throw new BadRequestException("No se puede eliminar un equipo inscrito en competiciones");
}
```
Inicializa toda la colección `competiciones` solo para comprobar `isEmpty()`. Equivalente correcto: `equipoRepository.existsActiveCompeticionByEquipoId(id)` o `Hibernate.size(equipo.getCompeticiones())` para comprobar tamaño sin hidratar.
**Impacto:** Una query SELECT * extra en operación de borrado. Pequeño pero repetido.
**Propuesta:** Añadir `boolean existsByEquipoId` en `CompeticionEquipoRepository` y reemplazar la comprobación.
**Esfuerzo:** S · **Riesgo de regresión:** bajo · **Tests afectados:** ninguno.

---

#### 🟡 [A-12] `@Transactional` (no `readOnly`) en métodos de pura lectura
**Ubicación:** `service/CompeticionService.java:442` (`obtenerInscritosSimple`), `462` (`obtenerInscritosDetalle`).
**Categoría:** JPA · Optimización trivial.
**Descripción:** Estos métodos solo leen y mapean. Deberían ser `@Transactional(readOnly = true)` para que Hibernate active el modo `FlushMode.MANUAL` y evite el flush al fin de transacción.
**Impacto:** Microperformance + buena práctica.
**Propuesta:** Cambiar a `@Transactional(readOnly = true)`. Buscar en el resto del código si aplica:
```bash
grep -n "@Transactional$" service/*.java
```
**Esfuerzo:** S · **Riesgo de regresión:** ninguno · **Tests afectados:** ninguno.

---

#### 🟡 [A-13] `ddl-auto=update` y `show-sql=true` en producción
**Ubicación:** `src/main/resources/application.properties:23-24`.
**Categoría:** JPA · Configuración.
**Descripción:** `ddl-auto=update` deja que Hibernate altere el esquema en runtime — peligroso (no migra correctamente todas las situaciones, deja columnas huérfanas, no soporta rename). `show-sql=true` con `format_sql` registra cada SQL en consola → ruido en logs y leak en performance. La auditoría hermana ya señala (S-XX) la migración 002 manual aplicada para `Equipo.tipo`, lo que confirma que el equipo mezcla `update` automático con migrations manuales.
**Impacto:** Deuda operativa + riesgos de pérdida de columnas en futuros refactors.
**Propuesta:**
- Producción: `spring.jpa.hibernate.ddl-auto=validate` y migrations con Flyway o Liquibase. Existe `docs/planes/migrations/` — formalizar.
- Test: ya usa `create-drop` en `application-test.properties`. Bien.
- `show-sql=false` en prod; en dev se puede dejar.
**Esfuerzo:** M (instalar Flyway, generar migration baseline) · **Riesgo de regresión:** medio · **Tests afectados:** ninguno.

---

#### 🟡 [A-14] `Evento.fechaEvento` vs `Evento.fechaHora` con sincronización por `@PrePersist/@PreUpdate`
**Ubicación:** `entity/Evento.java:44-54`.
**Categoría:** Modelado · Código muerto.
**Descripción:** Hay dos columnas: `fecha_hora` (usada en lógica) y `fecha_evento` que se sincroniza automáticamente con `fecha_hora` en `@PrePersist`/`@PreUpdate`. Aparenta migración a medias o legacy. Ningún query usa `fechaEvento` (revisado con grep). El método `sincronizarFechaEvento` es código boilerplate sin valor.
**Impacto:** Confusión de modelo + columna duplicada en BD.
**Propuesta:** Eliminar campo y columna `fecha_evento`. Migration drop. Si se mantiene por compatibilidad histórica, marcar `@Deprecated` y documentar.
**Esfuerzo:** S · **Riesgo de regresión:** bajo (verificar que no haya otros consumidores fuera del code base, ej. SQL externo) · **Tests afectados:** ninguno.

---

### 3.3 Antipatrones / Spring idiomático

#### 🟠 [A-15] `@PreAuthorize` ausente en endpoints sensibles
**Ubicación:**
- `controller/UsuarioController.java:35, 46, 58, 73, 87` (todos: get-by-id, buscar por username, actualizar, cambiarPassword, desactivar — solo el método se basa en `@PathVariable id` sin verificación de que coincide con el JWT).
- `controller/JugadorController.java:96-99` (`actualizar` — sin `@PreAuthorize`).
- `controller/EquipoController.java:140-145, 154-159, 167-171` (crear, actualizar, eliminar — sin `@PreAuthorize`).
- `controller/CalendarioController.java:38-43, 56-63` (generar/playoff — sin `@PreAuthorize`).
- `controller/ConversacionController.java:44-114` (todos los endpoints — defensa solo en service via `verificarPertenencia`, no a nivel anotación).
- `controller/EstadisticaController.java:50-56` (`crear /estadisticas` — sin `@PreAuthorize`; lógica delegada a `EstadisticaService.usuarioTienePermisoRegistrar`).
**Categoría:** Spring · Defensa en profundidad / cruza con seguridad.
**Descripción:** Mezcla coherencia: hay endpoints con `@PreAuthorize` y otros donde la regla queda solo en el service. Aunque la lógica esté replicada en el service (lo cual también es un smell — A-6), tener el guard a nivel anotación es defensa en profundidad y hace explícito el contrato. La auditoría hermana cataloga esto como S-1, S-3, S-7 etc; aquí se enfatiza la dimensión arquitectónica.
**Impacto:** Inconsistencia en la API + riesgo si el guard del service se rompe en una refactorización.
**Propuesta:** Añadir `@PreAuthorize` donde proceda. Los casos:
```java
// UsuarioController
@PutMapping("/{id}")
@PreAuthorize("hasRole('ADMIN_SISTEMA') or #id == authentication.principal.id")
public ResponseEntity<UsuarioDTO> actualizar(...) { ... }

// EquipoController
@DeleteMapping("/{id}")
@PreAuthorize("@rbacService.puedeGestionarPlantilla(#id, authentication)")
public ResponseEntity<Void> eliminar(@PathVariable Long id) { ... }

// CalendarioController
@PostMapping
@PreAuthorize("@rbacService.isAdminCompeticion(#competicionId, authentication)")
public ResponseEntity<List<EventoDetalleDTO>> generar(...) { ... }

// EstadisticaController
@PostMapping
@PreAuthorize("isAuthenticated()")  // detalle se valida en service por equipo del jugador
public ResponseEntity<EstadisticaJugadorDTO> crear(...) { ... }
```
**Esfuerzo:** S · **Riesgo de regresión:** medio (si el frontend depende de algún rol implícito) · **Tests afectados:** ITs.

---

#### 🟠 [A-16] `catch (Exception e)` genérico que silencia bugs
**Ubicación:** `config/JwtAuthenticatorFilter.java:101-103`, `service/log/LogService.java:80-82` (intencional, justificado), `service/log/LogAsyncWriter.java:72-74` (idem), `service/NotificacionService.java:150-152, 163-167` (parcialmente justificado), `mapper/NotificacionMapper.java:49-51`.
**Categoría:** Antipatrón · Manejo de errores.
**Descripción:**
- `JwtAuthenticatorFilter` traga `Exception`: si el token tiene formato malformado, expirado, o cualquier otra anomalía, simplemente loggea y continúa la cadena. Esto es razonable (no queremos romper el filtro), pero el log usa `logger.error` y eso satura ante un atacante que mande basura. Lo correcto es loggear `WARN` con info mínima.
- `NotificacionService.enviarPorSse` captura `Exception` y solo loggea — adecuado pero también podría perder errores críticos.
- `NotificacionMapper.toDTO` captura `Exception` al deserializar JSON. Aquí lo correcto sería capturar `JsonProcessingException` específico.
**Impacto:** Errores reales se silencian sin alerta; logs ruidosos.
**Propuesta:**
```java
// JwtAuthenticatorFilter
} catch (ExpiredJwtException e) {
    logger.debug("JWT expirado: {}", e.getMessage());
} catch (JwtException e) {
    logger.warn("JWT inválido: {}", e.getMessage());
}
```
En `NotificacionMapper`, capturar `JsonProcessingException`. En filtros, distinguir warn vs error.
**Esfuerzo:** S · **Riesgo de regresión:** bajo · **Tests afectados:** ninguno.

---

#### 🟠 [A-17] `GlobalExceptionHandler` con `Exception.class` como último recurso devuelve 500 silencioso
**Ubicación:** `exception/GlobalExceptionHandler.java:138-148`.
**Categoría:** Antipatrón · Manejo de errores.
**Descripción:** El handler `Exception` devuelve 500 con mensaje genérico. Hay categorías concretas no manejadas: `ConstraintViolationException` (Bean Validation @PathVariable), `MethodArgumentTypeMismatchException` (mal tipo en `@PathVariable Long id` cuando llega texto), `HttpMessageNotReadableException` (JSON malformado), `DataIntegrityViolationException` (FK constraint, unique constraint). Todas caen en 500 cuando deberían ser 400.
**Impacto:** El cliente recibe "Ha ocurrido un error interno" cuando realmente envió un body malformado.
**Propuesta:** Añadir handlers específicos:
```java
@ExceptionHandler(MethodArgumentTypeMismatchException.class)
public ResponseEntity<ErrorResponse> handleTypeMismatch(MethodArgumentTypeMismatchException ex) {
    // 400 con mensaje "Parámetro X esperado tipo Y"
}

@ExceptionHandler(HttpMessageNotReadableException.class)
public ResponseEntity<ErrorResponse> handleBadJson(HttpMessageNotReadableException ex) {
    // 400 "JSON inválido"
}

@ExceptionHandler(DataIntegrityViolationException.class)
public ResponseEntity<ErrorResponse> handleDataIntegrity(DataIntegrityViolationException ex) {
    // 409 "Conflicto de integridad de datos"
}
```
**Esfuerzo:** S · **Riesgo de regresión:** bajo · **Tests afectados:** ninguno.

---

#### 🟡 [A-18] `Optional.orElse(...)` que crea instancias innecesarias
**Ubicación:** `service/EventoService.java:670-671`, `750`, `786`, `626-628`.
**Categoría:** Antipatrón · Optional.
**Descripción:**
```java
Evento conEquipos = eventoRepository.findByIdWithEquipos(evento.getId()).orElse(evento);
```
`orElse(evento)` evalúa siempre la expresión, incluso si el Optional está presente. Cuando el fallback es un valor ya construido sin coste, está bien. Pero cuando hay objetos pesados, es preferible `orElseGet(() -> evento)`.
**Impacto:** Mínimo aquí (la referencia es barata), pero patrón a corregir.
**Propuesta:** En este caso concreto, `orElse(evento)` está bien. Marcar como sugerencia preventiva: usar `orElseGet` cuando la expresión sea cara.
**Esfuerzo:** S · **Riesgo de regresión:** ninguno · **Tests afectados:** ninguno.

---

#### 🟡 [A-19] Faltan paginación en listados que pueden crecer
**Ubicación:** `controller/EquipoController.java:81-107` (`mis-equipos/manager`, `mis-equipos/jugador`, `mis-equipos/creados`), `controller/CompeticionController.java:117-148` (`mis-competiciones/*`), `service/JugadorService.java:130-132` (`obtenerTodos`), `service/EquipoService.java:69-87` (`obtenerTodosDetalle/Simple`).
**Categoría:** Performance · API design.
**Descripción:** Devuelven `List<>` sin paginar. Para "mis-competiciones" y "mis-equipos" un usuario suele tener pocas, pero `obtenerTodos` de jugadores devuelve TODA la base de jugadores sin paginar — peligro escalable. La paginación está bien implementada en `EquipoService.buscar`, `CompeticionService.obtenerPublicas` etc.; el patrón existe, falta aplicarlo.
**Impacto:** Performance + eventual carga de respuestas masivas.
**Propuesta:** Paginar los endpoints que pueden crecer (>100 items). Para "mis-competiciones" donde el límite natural es ~20 por usuario, aceptable dejar sin paginar pero documentarlo.
**Esfuerzo:** M · **Riesgo de regresión:** medio (cambia el contrato — el frontend espera array directo) · **Tests afectados:** ITs.

---

#### 🟡 [A-20] Excepciones de dominio sin causa encadenada
**Ubicación:** `exception/BadRequestException.java`, `exception/ResourceNotFoundException.java`, etc. (4 archivos).
**Categoría:** Antipatrón · Exception handling.
**Descripción:** No revisé el constructor pero, si solo aceptan `String`, falta el `Throwable cause` para encadenar excepciones.
**Impacto:** Stack traces perdidos cuando se traduce una excepción técnica a una de dominio.
**Propuesta:** Añadir constructor `(String message, Throwable cause)` y usarlo donde aplique.
**Esfuerzo:** S · **Riesgo de regresión:** ninguno · **Tests afectados:** ninguno.

---

#### 🟡 [A-21] NPE potencial en `CalendarioService.generarCalendario`
**Ubicación:** `service/CalendarioService.java:159`.
**Categoría:** Robustez · NPE.
**Descripción:**
```java
public List<Evento> generarCalendario(Competicion competicion, LocalDateTime fechaInicio, Integer diasJornada) {
    ...
    if (diasJornada < 0) {  // NPE si diasJornada == null
```
La firma acepta `Integer` (puede ser null). El controller delega `request.getDiasJornada()` desde el body — si el cliente no lo manda y el DTO no exige `@NotNull`, llega null.
**Impacto:** NPE en runtime.
**Propuesta:** Añadir guarda `if (diasJornada == null || diasJornada < 0)` o `@NotNull` en el DTO `CalendarioGenerarRequest`.
**Esfuerzo:** S · **Riesgo de regresión:** bajo · **Tests afectados:** uno nuevo defensivo.

---

#### 🟡 [A-22] Helper `obtenerOtroUsuarioId` en `MensajeriaService` no se utiliza
**Ubicación:** `service/MensajeriaService.java:202-206`.
**Categoría:** Código limpio · Código muerto.
**Descripción:** Método privado declarado pero no llamado desde ningún sitio (verificado con grep — solo aparece en su declaración).
**Impacto:** Ruido.
**Propuesta:** Eliminar.
**Esfuerzo:** S · **Riesgo de regresión:** ninguno · **Tests afectados:** ninguno.

---

### 3.4 MapStruct / DTOs

#### 🟢 [A-23] `NotificacionMapper` manual está bien justificado
**Ubicación:** `mapper/NotificacionMapper.java`.
**Categoría:** MapStruct · Sugerencia.
**Descripción:** Manual porque deserializa JSON. El comentario lo explica. **No es un problema**, simplemente confirmar que está bien y no hay deuda. La política `unmappedTargetPolicy = IGNORE` sí está aplicada en el resto.
**Propuesta:** ninguna.

---

#### 🟢 [A-24] `LogMapper` manual — verificar si MapStruct sería viable
**Ubicación:** Mencionado en CONTEXTO.md como mapper manual. No leído en esta auditoría.
**Categoría:** MapStruct · Sugerencia.
**Descripción:** Si el motivo es alguna transformación que MapStruct sí soporta (`@Mapping(qualifiedByName)`, `expression`), valdría la pena migrar. Si es por enriquecer con datos externos, mantener manual.
**Propuesta:** Revisar `LogMapper.java` (no incluido en este pase) y decidir.

---

### 3.5 Código limpio

#### 🟡 [A-25] Typos en mensajes de error
**Ubicación:** `service/InvitacionService.java:241` (`"Rol ogrecido desconocido"` — debe ser `ofrecido`).
**Categoría:** Código limpio.
**Descripción:** Typo visible al usuario final.
**Propuesta:** Corregir.
**Esfuerzo:** S · **Riesgo de regresión:** ninguno · **Tests afectados:** revisar si algún test asserta el mensaje literal.

---

#### 🟡 [A-26] Comentario obsoleto sobre lógica de jugador-usuario
**Ubicación:** `service/JugadorService.java:154-155`.
**Descripción:**
```java
/// Revisa si el usuario tiene perfil de jugador ya.
/// Hay que revisar esto porque quiero que un usuario pueda ser jugador en varios equipos.
```
La regla actual sí permite jugar en varios equipos a través de `EquipoJugador`, no creando un nuevo `Jugador`. El comentario `Hay que revisar esto` es nota personal en el código de producción.
**Propuesta:** Eliminar o sustituir por explicación clara de la regla.

---

#### 🟢 [A-27] Comentarios `///` (Javadoc-like) usados como divisores
**Ubicación:** múltiples (`/// === CONSULTAS ... === ///`).
**Descripción:** Estilo personal coherente y aceptable. Ningún cambio recomendado, pero anotado para que el lector sepa que no son JavaDoc reales.

---

### 3.6 Tests

#### 🟢 [A-28] Tests con muchos `@Mock` reflejan dependencia alta
**Ubicación:** `test/service/EventoServiceTest.java` (15 mocks), `test/service/CompeticionServiceTest.java` (similar).
**Categoría:** Tests · Indicador de smell.
**Descripción:** El número de mocks por test es proporcional al número de dependencias del SUT. EventoServiceTest tiene 15 `@Mock` — coincide con A-1 (14 dependencias en `EventoService`). Los tests **están bien escritos** (AssertJ, casos negativos cubiertos) pero la fricción al añadir nuevos casos crece. Después de aplicar A-1 (split del service), estos tests deberían simplificarse.
**Propuesta:** No cambiar tests aún. Tras aplicar A-1, los tests del nuevo `PlayoffAdvanceService` y `EventoNotificacionService` saldrán naturalmente y el de `EventoService` se reducirá.

---

#### 🟢 [A-29] Tests no cubren escenarios de concurrencia SSE ni reconexión
**Ubicación:** `test/service/NotificacionServiceTest.java`.
**Descripción:** No revisado a fondo; mencionar que SSE con `CopyOnWriteArrayList` es difícil de testear pero un IT con `WebTestClient` capturando un emitter podría dar confianza.
**Propuesta:** Añadir IT mínimo si se quiere endurecer la garantía.

---

#### 🟢 [A-30] `application-test.properties` está bien aislado
**Ubicación:** `src/test/resources/application-test.properties`.
**Descripción:** H2 en memoria, mail deshabilitado, logging WARN, secret JWT hardcoded de 64 bytes. Buen patrón. Cero deuda en este archivo.

---

## 4. Plan de acción recomendado

### 4.1 Bloqueantes pre-producción (resolver antes de abrir a usuarios reales sin acompañamiento)

| ID | Hallazgo | Esfuerzo | ROI |
|---|---|---|---|
| **A-2** | Eliminar `usuarioId` por query string; leer del JWT (también S-1, S-16) | M | Altísimo (cierra IDOR + mejora API) |
| **A-3** | Reemplazar `findAll()` + filter en `pendientesParaUsuario` por query JPQL | S | Alto |
| **A-4** | Revisar y reducir `cascade = CascadeType.ALL` en raíces para evitar borrado masivo accidental | M | Alto |
| **A-15** | Añadir `@PreAuthorize` en endpoints sensibles sin protección anotada | S | Alto |

### 4.2 Importante (resolver antes de open beta)

| ID | Hallazgo | Esfuerzo | ROI |
|---|---|---|---|
| **A-5** | Extraer `PlayoffBloqueoChecker` y eliminar duplicación | S | Medio-alto |
| **A-7** | `JOIN FETCH c.deporte` en queries de Competicion | S | Medio-alto |
| **A-8** | Reescribir `MensajeriaService.toSimpleDTO` para evitar 2N+1 | M | Medio-alto |
| **A-9** | Variante de `findFinalizadosByCompeticionIdAndTemporada` con join fetch a `equipos` | S | Medio |
| **A-13** | `ddl-auto=validate` + Flyway/Liquibase | M | Medio |
| **A-17** | Handlers específicos en `GlobalExceptionHandler` (typeMismatch, BadJson, DataIntegrity) | S | Medio |
| **A-21** | Guard NPE en `CalendarioService.generarCalendario` | S | Medio |

### 4.3 Defensa en profundidad y limpieza

| ID | Hallazgo | Esfuerzo | ROI |
|---|---|---|---|
| **A-1** | Split de `EventoService` y `CompeticionService` | L | Medio (calidad a futuro) |
| **A-6** | Limpiar `validarPermisoEdicion` redundante tras A-2 | S | Bajo-medio |
| **A-10** | Sustituir `numEquipos` expression por count query / `@Formula` | S | Bajo-medio |
| **A-11** | `existsByEquipoId` en lugar de `getCompeticiones().isEmpty()` | S | Bajo |
| **A-12** | `@Transactional(readOnly = true)` en lecturas en `CompeticionService` | S | Bajo |
| **A-14** | Eliminar `Evento.fechaEvento` (código muerto) | S | Bajo |
| **A-16** | Catch específico en `JwtAuthenticatorFilter` y `NotificacionMapper` | S | Bajo |
| **A-19** | Paginar `obtenerTodos` de Jugadores y Equipos | M | Bajo (mientras BD pequeña) |
| **A-20** | Constructor `(message, Throwable cause)` en excepciones de dominio | S | Bajo |
| **A-22** | Eliminar helper muerto `obtenerOtroUsuarioId` | S | Bajo |
| **A-25** | Typo `ogrecido` → `ofrecido` | S | Bajo |
| **A-26** | Eliminar comentario obsoleto en `JugadorService` | S | Bajo |

### 4.4 Sugerencias / sin acción inmediata

A-18 (orElseGet preventivo), A-23 (NotificacionMapper OK), A-24 (revisar LogMapper), A-27 (estilo `///`), A-28 (mocks numerosos — se resolverá tras A-1), A-29 (tests SSE), A-30 (test config OK).

---

## 5. Apéndices

### 5.1 Inventario por capa

#### Controllers (16)
- `AuthController` (174 LoC) — registro/login/refresh/logout/recovery. **Bien**. Cookie HTTP-only segura.
- `CompeticionController` (365 LoC) — CRUD + listas por rol + gestión de equipos/usuarios. Bien estructurado pero 11 `@RequestParam Long usuarioId` (A-2).
- `EquipoController` (310 LoC) — CRUD + plantilla + invitación. Faltan algunos `@PreAuthorize` (A-15).
- `EventoController` (288 LoC) — CRUD + resultado + estadísticas. Bien protegido por `@PreAuthorize`.
- `EstadisticaController` (148 LoC) — consultas + crear con permisos en service.
- `ClasificacionController` (136 LoC) — solo lecturas + recálculo manual sin protección.
- `JugadorController` (131 LoC) — operaciones globales protegidas por `ADMIN_SISTEMA`; falta protección en `actualizar`.
- `InvitacionController` (119 LoC) — usa `@PreAuthorize("@rbacService.puedeInvitar(#request, ...)")` correctamente. `usuarioId` por query (A-2).
- `NotificacionController` (121 LoC) — limpio, todo via `@AuthenticationPrincipal`.
- `ConversacionController` (115 LoC) — limpio pero sin `@PreAuthorize`; verificación delegada al service.
- `DeporteController` (111 LoC) — protegido por rol global.
- `SolicitudVinculacionJugadorController` (103 LoC) — guard mixto.
- `UsuarioController` (99 LoC) — **sin** `@PreAuthorize` en operaciones que tocan otros usuarios (A-15).
- `LogController` (91 LoC) — protegido.
- `TipoEstadisticaController` (90 LoC) — no revisado.
- `ImagenController` (69 LoC) — no revisado.
- `CalendarioController` (65 LoC) — **sin** `@PreAuthorize` (A-15).

#### Services (26)
- `EventoService` (913 LoC, 14 deps) — **god-service** (A-1). Buen funcionamiento pero requiere split.
- `CompeticionService` (676 LoC, 12 deps) — **god-service** (A-1).
- `EquipoService` (542 LoC, 8 deps) — borderline; bien estructurado.
- `EstadisticaService` (437 LoC, 11 deps) — duplicación de `eventoBloqueado` (A-5).
- `InvitacionService` (405 LoC, 12 deps) — bien acotado pero typo (A-25).
- `ClasificacionService` (381 LoC, 6 deps) — bucle con N+1 (A-9).
- `SolicitudVinculacionJugadorService` (329 LoC, 8 deps) — `findAll()` (A-3).
- `AuthService` (316 LoC, 8 deps) — **bien**. JWT + refresh rotation correctos.
- `NotificacionService` (254 LoC, 4 deps) — SSE + persistencia. Bien.
- `CalendarioService` (243 LoC, 5 deps) — orquesta strategy. NPE potencial (A-21).
- `MensajeriaService` (229 LoC, 5 deps) — N+1 en bandeja (A-8) y método muerto (A-22).
- `RbacService` (232 LoC, 5 deps) — `@Transactional(readOnly)` aplicado a clase entera. Bien.
- `EmailService` (232 LoC) — `@Async` correcto.
- `JugadorService` (263 LoC, 4 deps) — comentarios obsoletos (A-26).
- `UsuarioRolCompeticionService` (162 LoC) — bien desacoplado.
- `UsuarioService` (155 LoC) — sencillo y correcto.
- `TipoEstadisticaService` (149 LoC) — soft-delete bien aplicado.
- `DeporteService` (172 LoC) — limpio.
- `CloudinaryService` (127 LoC) — captura específica.
- `LogService` + `LogAsyncWriter` — desacoplo correcto. `@Async @Transactional` separados, captura defensiva.
- `ConfiguracionCompeticionService` (90 LoC) — pequeño y limpio.
- Calendario (paquete `service/calendario`): `GeneradorPlayoff`, `GeneradorLiga`, `GeneradorGruposPlayoff`, `CalendarioUtils`, `GeneradorCalendario` (interfaz). **Patrón Strategy bien aplicado**.

#### Repositorios (24)
- En general bien: `@Query` con JPQL, parámetros nombrados, `JOIN FETCH` explícito en consultas detalle. Faltan `JOIN FETCH` en `CompeticionRepository.findByPublicasActivas` y similares (A-7).
- `EquipoJugadorRepository.competicionesConConflictoJugador` — query compleja y bien documentada.

#### Entidades (24)
- Lazy fetch correcto en to-one. **Cascade ALL ubicuo** (A-4).
- `Evento` con campo huérfano `fechaEvento` (A-14).
- `Equipo.codigoInvitacion` UNIQUE 8-chars con generación SecureRandom — bien.

#### Mappers (14)
- 13 MapStruct + 1 manual (`LogMapper` + `NotificacionMapper` por JSON). `unmappedTargetPolicy = IGNORE` y `nullValuePropertyMappingStrategy = IGNORE` aplicado consistentemente.
- `CompeticionMapper.numEquipos` con expresión Java fuerza inicialización lazy (A-10).

#### Config (9)
- `SecurityConfig`, `JwtService`, `JwtAuthenticatorFilter`, `CustomUserDetails`, `CorsConfig`, `AsyncConfig`, `DataInitializer`, `CloudinaryConfig`, `CustomUserDetailsService`. Estructura clásica y limpia. Catch genérico en filter (A-16).

#### Excepción (5 + handler)
- 4 excepciones de dominio + `ErrorResponse` + `GlobalExceptionHandler`. Faltan handlers específicos (A-17).

#### Tests (33 archivos, 174 OK)
- Unitarios: `service/*Test.java` (12 archivos) + `mapper/*Test.java` (6 archivos).
- Integración: `it/*IT.java` (8 archivos: Auth, Campeonato, Invitacion, Mensajeria + repos) en `BaseIntegrationTest` con H2.
- Util: `BaseUnitTest`, `BaseIntegrationTest`, `BaseRepositoryIT`, `MySQLTestContainer` (no usado actualmente; sustituido por H2 — confirmar si sigue vigente o eliminar).

### 5.2 Smell típico — Ejemplo

```java
// service/CompeticionService.java:558-564
private void validarPermisoEdicion(Competicion competicion, long usuarioId) {
    if (!Objects.equals(competicion.getCreador().getId(), usuarioId) &&
            !usuarioRolCompeticionService.tieneRol(
                    usuarioId, competicion.getId(), Rol.RolNombre.ADMIN_COMPETICION)) {
        throw new BadRequestException("No tienes permisos para editar esta competición");
    }
}
```
Cruza tres antipatrones: (1) recibe `usuarioId` que viene del query string en lugar de del JWT (A-2), (2) duplica la regla que ya está en `RbacService.isAdminCompeticion` aplicada vía `@PreAuthorize` (A-6), (3) lanza `BadRequestException` cuando semánticamente debería ser `UnauthorizedException` o `AccessDeniedException` (HTTP 403). El cliente recibe 400 cuando el problema es de autorización.

### 5.3 Tests JUnit verificados

- Total declarado en CONTEXTO.md: 174/174 OK (cierre S020). No reejecutado en esta auditoría — confirmado solo por inventario de archivos. Recomendación: ejecutar `./mvnw test` antes de aplicar los hallazgos para tener baseline verde.

### 5.4 Cruzes con auditoría de seguridad (`2026-05-02-seguridad.md`)

| ID arquitectura | Cruza con seguridad |
|---|---|
| A-2 | S-1 (IDOR UsuarioController), S-16 (escalada vía `?usuarioId=`) |
| A-15 | S-3 a S-7 (varios endpoints sin `@PreAuthorize`) |
| A-16 | S-XX (logs con stack traces visibles) |
| A-17 | Indirectamente: 500 silencioso enmascara errores de explotación |

Resolver A-2 cierra de un golpe varios bloqueantes de la auditoría de seguridad.

---

**Fin de auditoría — 30 hallazgos (4 críticos, 11 mayores, 9 menores, 6 sugerencias).**
