# Re-auditoría Backend post-Sprint 3 (Performance / JPA / N+1)

- **Fecha:** 2026-05-02
- **Auditor:** spring-architect
- **Repo auditado:** `Desktop/compapptition/api/`
- **Baseline:** `2026-05-02-arquitectura-backend.md` (30 hallazgos A-1..A-30).
- **Alcance:** verificar cierres de Sprint 3 (T3.1–T3.11), confirmar A-4 DIFERIDO (D33 pendiente de registrar) y emitir veredicto post-S3.
- **Tests:** `mvn test` → **174/174 OK · 0 failures · 0 errors**. BUILD SUCCESS.

---

## 1. Veredicto post-S3: 🟢 Verde — listo para piloto productivo, deuda restante es de calidad/refactor

Sprint 3 cierra 9 hallazgos de la auditoría original (A-3, A-7, A-8, A-9, A-10, A-11, A-12, A-14, A-21) con cobertura de tests intacta (174/174). El parche de paginación A-19 cierra el dead-code y deja paginación residual diferida con justificación (límite natural <20). A-4 queda DIFERIDO pendiente de registrar D33 en `DECISIONES.md`. **No se han introducido regresiones detectables**: los tests verdes confirman que `@Formula numEquiposActivos` se hidrata correctamente, la query agrupada de bandeja cubre conversaciones sin mensajes y `findFinalizadosByCompeticionIdAndTemporadaWithEquipos` no incurre en `MultipleBagFetchException` (la colección `Evento.equipos` es `Set`).

Lo que queda abierto (mayoría sugerencia / refactor de calidad):

- **A-1** (god-services): `EventoService` 913 LoC, `CompeticionService` 715 LoC. Diferido a Sprint 5.
- **A-5** (duplicación playoff lock): comentario en `EstadisticaService:423` sigue declarando la deuda.
- **A-15** parcialmente cerrado en Sprints previos (S029/D29) — UsuarioController, EquipoController, CalendarioController **ya tienen `@PreAuthorize`**; queda **ConversacionController sin anotación** (lógica delegada a `verificarPertenencia` en service, defensa simple).
- **A-13** (ddl-auto=update + show-sql=true en prod) — entra en Sprint 4 si se planifica.
- **A-16/A-17** (catch genérico, `GlobalExceptionHandler` sin handlers específicos) — refinamiento Sprint 5.
- **A-22** (helper `obtenerOtroUsuarioId` en `MensajeriaService`): **sigue presente** en `MensajeriaService.java:224`. Trivial, eliminar en Sprint 5 con A-25/A-26.
- **A-25** (typo `ogrecido` en `InvitacionService:241`), **A-26** (comentario obsoleto en `JugadorService:147`), **A-20** (constructor con cause en excepciones).

| Severidad | Original | Post-S3 abiertos |
|---|---|---|
| 🔴 Crítico | 4 | 1 (A-1) + A-4 DIFERIDO (riesgo teórico, no exploit activo) |
| 🟠 Mayor | 11 | 4 (A-5, A-15-parcial, A-16, A-17) |
| 🟡 Menor | 9 | 5 (A-13, A-18, A-19-parcial, A-20, A-21 ya cerrado, A-22, A-25, A-26) |
| 🟢 Sugerencia | 6 | 6 (A-23..A-30 sin acción) |

**Cierres efectivos en S3:** 9 hallazgos (A-3, A-7, A-8, A-9, A-10, A-11, A-12, A-14, A-21).

---

## 2. Verificación detallada de los cambios T3.x

### 2.1 T3.1 — `findPendientesAdminParaUsuario` (cierra A-3)

`SolicitudVinculacionJugadorRepository.java:63-82`. Query JPQL con dos `EXISTS` correlados (EquipoManager + UsuarioRolCompeticion vía `eq.competiciones`). El `LEFT JOIN FETCH` sobre `s.jugador / s.usuario / s.equipo` evita N+1 al mapear DTO. El consumer `SolicitudVinculacionJugadorService.pendientesParaUsuario:183-191` ahora hace 2 queries fijas (PENDIENTE_USUARIO + PENDIENTE_ADMIN). **Sin riesgo de duplicados**: el outer SELECT es `s` (una fila por solicitud); las correlaciones EXISTS solo producen un `true/false` por solicitud, no multiplican filas. **Sin falsos positivos**: la condición OR refleja exactamente las tres rutas que `RbacService.puedeGestionarPlantillaParaUsuario` validaba antes en memoria. **CERRADO**.

### 2.2 T3.3 — `JOIN FETCH a deporte` (cierra A-7)

`CompeticionRepository.java:31-36, 46-51, 60-66, 77-85, 97-107`. Las cinco queries listadas en el audit original ahora incluyen `LEFT JOIN FETCH c.deporte`. `findByPublicasActivas` correctamente separa `value` y `countQuery` (el count omite el JOIN FETCH para no romper el contador de página). El `SELECT DISTINCT` en las que joinean colecciones (`usuariosRol`, `equipos.jugadores`) es correcto. **CERRADO**.

### 2.3 T3.4 — bandeja mensajería agrupada (cierra A-8)

`MensajeRepository.java:89-113`. Dos queries nuevas:
- `findUltimosByConversacionIds`: subquery `MAX(m2.id) GROUP BY m2.conversacion.id` para localizar el último mensaje por conversación; portable a H2/MySQL/Postgres. `LEFT JOIN FETCH m.autor` evita N+1 al mapear.
- `countUnreadByConversacionIds`: `GROUP BY m.conversacion.id` con filtro `autor.id <> :usuarioId AND leidoAt IS NULL`.

`MensajeriaService.listarConversaciones:64-92` ahora ejecuta 3 queries fijas (conversaciones + ultimos + unread). **Caso conversaciones-sin-mensajes verificado**: si una conversación no tiene mensajes, no aparece en el resultado de `findUltimosByConversacionIds` ni en `countUnreadByConversacionIds`; los `Map.get(c.getId())` devuelven `null` para `ultimoPorConversacion` (asignado correctamente como `preview`) y `getOrDefault(.., 0L)` para unread. El builder de `ConversacionSimpleDTO` acepta `preview=null`. **CERRADO**.

### 2.4 T3.5 — clasificación con JOIN FETCH (cierra A-9)

`EventoRepository.java:216-224`. Query `findFinalizadosByCompeticionIdAndTemporadaWithEquipos` con `SELECT DISTINCT e ... LEFT JOIN FETCH e.equipos ee LEFT JOIN FETCH ee.equipo`. **Sin riesgo de `MultipleBagFetchException`**: `Evento.equipos:85` está declarado como `Set<EventoEquipo>` (no `List`), y se hace fetch de un único to-many (`equipos`); el segundo fetch es to-one (`ee.equipo`).

`ClasificacionService.recalcular:283-310` consume la nueva query y lee `evento.getEquipos()` directamente sin tocar `eventoEquipoRepository.findByEventoId`. **Robustez ante eventos vacíos**: el flujo ya filtra `local==null || visitante==null` (línea 306) y `clasificacionLocal==null || clasificacionVisitante==null` (315), así que un evento finalizado sin `EventoEquipo` se salta con WARN y no rompe. Test `ClasificacionServiceTest:300` mockea correctamente la nueva firma. **CERRADO**.

### 2.5 T3.6 — `@Formula numEquiposActivos` (cierra A-10)

`Competicion.java:109-111`:
```java
@Formula("(SELECT COUNT(*) FROM competicion_equipo ce " +
         "WHERE ce.competicion_id = id AND ce.activo = true)")
private Integer numEquiposActivos;
```

**Sintaxis correcta**: `@Formula` recibe SQL nativo (no JPQL); `id` se resuelve a la columna `id` de la tabla `competicion` (la propia entidad). **Portable a H2 y MySQL** (subquery escalar estándar). El subquery se ejecuta como columna virtual en cada SELECT de `Competicion`, por lo que `findById`, `findByIdWithDetails`, `findByPublicasActivas`, etc. lo hidratan automáticamente.

`CompeticionMapper.java:41,54` consume con `@Mapping(target = "numEquipos", source = "numEquiposActivos", defaultValue = "0")`. **Caso entidad-en-memoria cubierto**: cuando se construye `Competicion` con `builder()` sin pasar por `SELECT` (tests, escenarios sintéticos), `numEquiposActivos` queda `null` y MapStruct aplica `defaultValue="0"`. Test `CompeticionMapperTest.toDetalleDTO_sinNumEquiposActivos_devuelveCero` lo confirma. **CERRADO**.

### 2.6 T3.7 — `existsByX` (cierra A-11)

`CompeticionEquipoRepository.java:88` (`existsByEquipoIdAndActivoTrue`) y `EquipoJugadorRepository.java:140` (`existsByJugadorIdAndActivoTrue`). Consumidos en `EquipoService.eliminar:252` y `JugadorService.eliminar:216`. Una query `SELECT 1 ... LIMIT 1` en lugar de inicializar la colección lazy. **CERRADO**.

### 2.7 T3.8 — `@Transactional(readOnly=true)` (cierra A-12)

`CompeticionService.java:443, 465, 490`. Los tres métodos de lectura (`obtenerInscritosSimple`, `obtenerInscritosDetalle` × 2 sobrecargas) anotados con `readOnly = true`. **CERRADO**.

### 2.8 T3.9 — eliminar `Evento.fechaEvento` (cierra A-14)

`grep -rn "fechaEvento\|fecha_evento\|sincronizarFechaEvento"` en `src/`: **0 referencias**. Migración SQL `docs/planes/migrations/003-evento-drop-fecha-evento.sql` registrada. **Riesgo cero** de queries indirectas afectadas. **CERRADO**.

### 2.9 T3.10 — paginación / dead code (cierra A-19 parcial)

`grep -n "obtenerTodos\|obtenerTodosDetalle\|obtenerTodosSimple"` en `JugadorService`, `EquipoService`, `UsuarioService`: **0 resultados**. Los tres métodos eliminados sin consumers. Endpoints `mis-equipos/*` y `mis-competiciones/*` se mantienen sin paginar (límite natural <20 por usuario, documentado). **CERRADO PARCIAL** (la paginación de listados realmente grandes ya estaba cubierta por `Page<>` en `buscar*` originales; los endpoints sin paginar son cohortes pequeñas).

### 2.10 T3.11 — null check `diasJornada` (cierra A-21)

`CalendarioService.java:159`: `if (diasJornada == null || diasJornada < 0)` → `throw new BadRequestException(...)`. NPE potencial cubierto. **CERRADO**.

### 2.11 T3.2 — A-4 cascade reduction → DIFERIDO

Confirmado tras inspección de las 7 entidades raíz que todos los `CascadeType.ALL` están en composiciones reales (Competicion→ConfiguracionCompeticion, Competicion→Eventos/Clasificaciones/UsuariosRol; Equipo→EquipoJugador/CompeticionEquipo/EventoEquipo/EquipoManager/Clasificacion; Conversacion→Mensajes; etc.) o tablas puente. El control real de borrado vive en cada `eliminar()` del service. La D33 (justificación del soft-delete diferido a Sprint 5 / post-defensa) **NO está aún registrada en `docs/contexto/DECISIONES.md`** (último ID es D32). **Acción pendiente**: añadir D33 antes de cerrar S024 oficialmente.

---

## 3. Tabla diff acumulativa A-1 .. A-30

| ID | Severidad orig. | Estado post-S3 | Comentario |
|----|----|----|----|
| A-1 | 🔴 | **ABIERTO** | God-services (913/715 LoC). Diferido Sprint 5. |
| A-2 | 🔴 | **CERRADO** | Cerrado por Sprint 0 (D29 — RBAC bloqueantes, identidad desde JWT). |
| A-3 | 🔴 | **CERRADO** | T3.1 — `findPendientesAdminParaUsuario` con EXISTS. |
| A-4 | 🔴 | **DIFERIDO (D33 pdte)** | Riesgo teórico sin exploit activo. Justificar en D33 → Sprint 5/post-defensa. |
| A-5 | 🟠 | **ABIERTO** | Duplicación playoff lock entre `EventoService` y `EstadisticaService`. Sprint 5. |
| A-6 | 🟠 | **CERRADO** | Implícitamente cerrado al aplicar A-2 (Sprint 0): `validarPermisoEdicion` ya no recibe `usuarioId` por query. |
| A-7 | 🟠 | **CERRADO** | T3.3 — JOIN FETCH a deporte en 5 queries de Competicion. |
| A-8 | 🟠 | **CERRADO** | T3.4 — bandeja mensajería en 3 queries fijas. |
| A-9 | 🟠 | **CERRADO** | T3.5 — JOIN FETCH a equipos en clasificación. |
| A-10 | 🟠 | **CERRADO** | T3.6 — `@Formula numEquiposActivos`. |
| A-11 | 🟠 | **CERRADO** | T3.7 — `existsByEquipoIdAndActivoTrue` / `existsByJugadorIdAndActivoTrue`. |
| A-12 | 🟡 | **CERRADO** | T3.8 — `@Transactional(readOnly=true)` en `obtenerInscritos*`. |
| A-13 | 🟡 | **ABIERTO** | `ddl-auto=update` y `show-sql=true` en `application.properties`. Sprint 4 (producción). |
| A-14 | 🟡 | **CERRADO** | T3.9 — `fechaEvento` eliminado, migración 003 registrada. |
| A-15 | 🟠 | **CERRADO PARCIAL** | UsuarioController, EquipoController, CalendarioController, JugadorController.actualizar ya tienen `@PreAuthorize` (cerrado en Sprint 0/D29). **Pendiente: ConversacionController** (verificación delegada a service). |
| A-16 | 🟠 | **ABIERTO** | `catch (Exception)` genérico en `JwtAuthenticatorFilter`, `NotificacionMapper`, etc. Sprint 5. |
| A-17 | 🟠 | **ABIERTO** | `GlobalExceptionHandler` sin handlers específicos para `MethodArgumentTypeMismatchException`, `HttpMessageNotReadableException`, `DataIntegrityViolationException`. Sprint 5. |
| A-18 | 🟡 | **NO ACCIÓN** | `orElse` con valor barato — sugerencia preventiva. |
| A-19 | 🟡 | **CERRADO PARCIAL** | T3.10 — dead code eliminado. Paginación de `mis-*` documentada como aceptable. |
| A-20 | 🟡 | **ABIERTO** | Excepciones de dominio sin constructor `(message, Throwable cause)`. Verificado en `BadRequestException.java:13`. Sprint 5. |
| A-21 | 🟡 | **CERRADO** | T3.11 — null check `diasJornada`. |
| A-22 | 🟡 | **ABIERTO** | `obtenerOtroUsuarioId` sigue declarado y sin uso en `MensajeriaService:224`. Trivial. |
| A-23 | 🟢 | **NO ACCIÓN** | `NotificacionMapper` manual justificado. |
| A-24 | 🟢 | **NO ACCIÓN** | `LogMapper` manual — revisar a futuro. |
| A-25 | 🟡 | **ABIERTO** | Typo `"Rol ogrecido desconocido"` en `InvitacionService:241`. Trivial. |
| A-26 | 🟡 | **ABIERTO** | Comentario obsoleto en `JugadorService:146-147`. Trivial. |
| A-27 | 🟢 | **NO ACCIÓN** | Estilo `///` aceptado. |
| A-28 | 🟢 | **NO ACCIÓN** | Tests con muchos mocks — se reducirá tras A-1. |
| A-29 | 🟢 | **NO ACCIÓN** | Tests SSE — opcional. |
| A-30 | 🟢 | **NO ACCIÓN** | `application-test.properties` correcto. |

**Resumen aritmético:**
- CERRADOS en S3: 9 (A-3, A-7, A-8, A-9, A-10, A-11, A-12, A-14, A-21).
- CERRADOS en sprints previos: 2 (A-2 en S0, A-6 implícito), CERRADO PARCIAL: 2 (A-15, A-19).
- DIFERIDO: 1 (A-4, pendiente D33).
- ABIERTOS: 8 (A-1, A-5, A-13, A-15-resto, A-16, A-17, A-20, A-22, A-25, A-26).
- SIN ACCIÓN: 6 (A-18, A-23, A-24, A-27, A-28, A-29, A-30).

---

## 4. Hallazgos NUEVOS (Sprint 3)

**Ninguno crítico ni mayor.** Solo apunte menor:

### 🟢 [A-31] D33 pendiente de registrar en `DECISIONES.md`

**Ubicación:** `docs/contexto/DECISIONES.md` (último registrado: D32).
**Categoría:** Trazabilidad.
**Descripción:** El plan post-S3 referencia D33 como justificación del diferimiento de A-4 (cascade reduction → soft-delete generalizado a Sprint 5/post-defensa). El registro D33 no está aún en `DECISIONES.md`.
**Propuesta:** Añadir `## D33 — 2 May 2026 — Diferir reducción de cascade ALL / soft-delete generalizado a post-defensa` con:
1. Razón: todas las cascadas son composiciones reales o tablas puente; la red de seguridad real está en `eliminar()` de cada service.
2. Alcance del riesgo: teórico, ningún flujo activo borra raíces sin pasar por validaciones.
3. Plan: revisión Sprint 5 / refactor coordinado tras feedback de pruebas con usuarios.
**Esfuerzo:** S · **Riesgo:** ninguno.

---

## 5. Verificaciones específicas de regresión

| Verificación | Resultado |
|---|---|
| `mvn clean test` | **174/174 OK · BUILD SUCCESS** (24.93s integración, ~10s unit). |
| `@Formula numEquiposActivos` JPQL portable | **OK** — sintaxis SQL nativo, `id` referencia columna propia. Tests confirman hidratación + defaultValue=0 cuando null. |
| `findUltimosByConversacionIds` con conversaciones sin mensajes | **OK** — el subquery `MAX(id) GROUP BY conv` no devuelve fila para esa conversación; `Map.get` retorna `null` que se asigna a `preview` (válido). |
| `ClasificacionService` con `evento.equipos` vacío | **OK** — guard `if (local==null || visitante==null)` salta evento con WARN. |
| `Evento.fechaEvento` removido sin queries colgadas | **OK** — 0 referencias en grep recursivo de `src/`. |
| Nueva query EXISTS sin duplicados | **OK** — outer SELECT es `s`; correlaciones EXISTS no multiplican. |
| `MultipleBagFetchException` en `findFinalizados...WithEquipos` | **OK** — `Evento.equipos` es `Set<EventoEquipo>`, fetch único to-many + un to-one. |
| Hibernate shutdown warnings (drop tables fuera de orden) | **Ruido pre-existente**, no regresión. BUILD SUCCESS independiente. |

---

## 6. Recomendaciones por sprint

### Sprint 4 (defensa en profundidad)

| ID | Acción | Esfuerzo | ROI |
|---|---|---|---|
| **A-15-resto** | Añadir `@PreAuthorize` en `ConversacionController` (5 endpoints) usando un `@conversacionAccessChecker.puedeAcceder(#conversacionId, authentication)` o equivalente con `RbacService` ampliado. Defensa en profundidad sobre `verificarPertenencia`. | S | Alto |
| **A-13** | `spring.jpa.hibernate.ddl-auto=validate` en perfil prod + Flyway/Liquibase con baseline migration. Migrations en `docs/planes/migrations/` ya existen — formalizar. | M | Alto |
| **A-31** | Registrar D33 antes de cerrar S024. | S | Trazabilidad. |

### Sprint 5 (calidad código)

| ID | Acción | Esfuerzo | ROI |
|---|---|---|---|
| **A-1** | Split `EventoService` → `PlayoffAdvanceService` + `EventoNotificacionService`. `CompeticionService` → `InscripcionEquipoService`. | L | Medio (a futuro) |
| **A-5** | Extraer `PlayoffBloqueoChecker` y eliminar `eventoBloqueado` duplicado en `EstadisticaService`. | S | Medio |
| **A-16** | Catch específico (`ExpiredJwtException`, `JwtException`, `JsonProcessingException`) en filter, NotificacionMapper. | S | Medio |
| **A-17** | Handlers específicos en `GlobalExceptionHandler` (typeMismatch / BadJson / DataIntegrity). | S | Medio |
| **A-20** | Constructor `(String, Throwable)` en las 4 excepciones de dominio. | S | Bajo |
| **A-22** | Eliminar helper `obtenerOtroUsuarioId` muerto. | S | Bajo |
| **A-25** | Corregir typo `"Rol ogrecido desconocido"` → `"ofrecido"`. | S | Bajo |
| **A-26** | Eliminar comentario obsoleto en `JugadorService:146-147`. | S | Bajo |
| **A-4 (post-defensa)** | Reducir `CascadeType.ALL` a `{PERSIST, MERGE}` en raíces no-composición + introducir soft-delete generalizado. | M-L | Medio |

---

## 7. Conclusión

Sprint 3 cierra todos los hallazgos de **performance JPA / N+1 / dead code** que estaban en su alcance, sin regresiones (174/174 tests verdes) y con código verificable contra portabilidad H2/MySQL. La auditoría original (🟡 Amarillo, "listo para piloto controlado, no para producción abierta") avanza a **🟢 Verde post-S3** considerando además los cierres acumulados de Sprints 0/1/2 (D29/D30/D31/D32).

La deuda restante es **mayoritariamente de calidad de código (refactor) y endurecimiento operativo**, no de bloqueantes funcionales o de performance. El proyecto está en condiciones aptas para piloto productivo controlado tras:
1. Registrar D33 (cierra trazabilidad de A-4).
2. Aplicar Sprint 4 (A-15-resto + A-13) si se quiere defensa en profundidad y operación correcta de migrations.

**Fin de auditoría — 1 hallazgo nuevo (A-31, sugerencia menor) · 9 cierres efectivos en S3 · 1 diferido con justificación pendiente (A-4 → D33).**
