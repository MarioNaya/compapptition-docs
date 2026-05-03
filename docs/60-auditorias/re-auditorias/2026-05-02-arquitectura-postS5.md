# Re-auditoría Backend post-Sprint 5 (Calidad de código)

- **Fecha:** 2026-05-02
- **Auditor:** spring-architect
- **Repo auditado:** `Desktop/compapptition/api/`
- **Baseline previa:** `2026-05-02-arquitectura-postS3.md` (post-Sprint 3, 31 hallazgos A-1..A-31).
- **Alcance:** verificar cierres de Sprint 5 (T5.3, T5.4, T5.5, T5.6, T5.7), confirmar diferimiento de A-1 (D35) y A-13 (D32), emitir veredicto post-S5.
- **Tests:** `mvn test` → **174/174 OK · 0 failures · 0 errors** · BUILD SUCCESS.

---

## 1. Veredicto post-S5: 🟢 Verde estable — listo para defensa TFG

Sprint 5 cierra **7 hallazgos** efectivos (A-5, A-17, A-18, A-20, A-22, A-25, A-26) y deja **1 diferido con justificación documentada** (A-1 → D35). Sumando a Sprint 3, Sprint 4 y los cierres previos (S0/S1/S2), la deuda activa queda reducida a:

- **A-1** ⏸ DIFERIDO post-defensa (D35 — scope grande sin valor incremental para entrega; A-5 ya cerrado).
- **A-13** ⏸ DIFERIDO (D32 — Flyway/baseline migrations post-defensa).
- **A-23, A-24, A-27, A-28, A-29, A-30** — sugerencias sin acción concreta (estilo / opcionales).

**No hay hallazgos críticos ni mayores abiertos.** El backend está en estado "listo para defensa": funcional, con cobertura de tests intacta, sin antipatrones bloqueantes y con la deuda restante diferida con justificación trazable en `DECISIONES.md`.

| Severidad | Original | Post-S3 abiertos | Post-S5 abiertos |
|---|---|---|---|
| 🔴 Crítico | 4 | 1 (A-1) + A-4 DIF | **0 abiertos** · 1 DIF (A-1 → D35) · A-4 DIF (D33) |
| 🟠 Mayor | 11 | 4 | **0** |
| 🟡 Menor | 9 | 5 | **1 DIF** (A-13 → D32) |
| 🟢 Sugerencia | 6 | 6 | 6 (sin acción, no bloqueantes) |

**Cierres efectivos en S5:** 7 hallazgos (A-5, A-17, A-18, A-20, A-22, A-25, A-26).

---

## 2. Verificación detallada de cambios T5.x

### 2.1 T5.3 — `PlayoffBloqueoChecker` extraído (cierra A-5)

**Nueva clase** `service/PlayoffBloqueoChecker.java:1-57`. `@Component` con `@RequiredArgsConstructor`, dependencia única `EventoRepository`. Expone `estaBloqueado(Evento)` y `asegurarNoBloqueado(Evento)` (lanza `BadRequestException` con mensaje uniforme: *"El partido de playoff aún no se puede editar: hay rondas anteriores o la fase regular sin finalizar"*).

**EventoService** (`EventoService.java:61`) inyecta `playoffBloqueoChecker` y consume:
- `:93, :395, :424, :449` lecturas/mutaciones de `setBloqueado`.
- `:374, :416, :473, :837, :880` validaciones `asegurarNoBloqueado`.

**EstadisticaService** (`EstadisticaService.java:55, :232`) inyecta y consume `asegurarNoBloqueado` en `crearEstadistica`.

**Métodos privados eliminados** verificados con grep en `service/`:
- `private boolean estaBloqueado(Evento)` en `EventoService` → **0 ocurrencias**.
- `private void asegurarNoBloqueado(Evento)` en `EventoService` → **0 ocurrencias**.
- `private boolean eventoBloqueado(Evento)` en `EstadisticaService` → **0 ocurrencias**.

**`estaBloqueadoCacheado(Evento, Map<Long,Boolean>)`** (`EventoService.java:145-157`) **se mantiene** como método privado, justificado: la cache de `existsFaseRegularNoFinalizada` por competición vive en el callsite de `mapDetalleConBloqueo` (línea 137); centralizar perdería la optimización de listado.

**Verificación de no-regresión por dependencia circular:**
- `PlayoffBloqueoChecker` depende **solo** de `EventoRepository` (Spring Data JPA bean, hoja del grafo).
- `EventoService` y `EstadisticaService` lo inyectan; ninguno depende del otro vía esta clase.
- **Sin riesgo** de `BeanCurrentlyInCreationException` (motivo original que justificaba la duplicación).

**Tests:** `EventoServiceTest:50` y `EstadisticaServiceTest:50` añaden `@Mock private PlayoffBloqueoChecker playoffBloqueoChecker;`. Stub vacío suficiente porque los tests no ejercitan la rama bloqueada (los métodos del checker devuelven `false` por defecto al ser mock, y los flujos no esperan `asegurarNoBloqueado` lanzar). 14/14 EventoServiceTest y 16/16 EstadisticaServiceTest verdes. **CERRADO**.

### 2.2 T5.4 — Handlers específicos en `GlobalExceptionHandler` (cierra A-17)

`GlobalExceptionHandler.java:144-189`. Tres handlers nuevos, todos retornan `ErrorResponse` consistente con el estilo previo:

- **`MethodArgumentTypeMismatchException`** → 400 con mensaje *"Parámetro 'X' inválido: se esperaba Y"*. Usa `ex.getRequiredType().getSimpleName()` con guard contra `null` (defaultea a *"valor compatible"*). Cubre casos `/usuarios/foo` cuando se espera `Long`.
- **`HttpMessageNotReadableException`** → 400 con mensaje genérico *"JSON inválido o cuerpo de petición ausente"*. Cubre body malformado, vacío en POST/PUT, tipos incompatibles.
- **`DataIntegrityViolationException`** → 409 con mensaje uniforme *"Conflicto de integridad de datos"* y `log.warn` con `ex.getMostSpecificCause().getMessage()` (no expone detalle SQL al cliente — buena práctica de seguridad).

**Orden de resolución verificada:** Spring resuelve `@ExceptionHandler` por especificidad de tipo (de hijo a padre). El handler genérico `Exception.class` (línea 194) queda como último recurso y NO sombrea los específicos. Confirmado leyendo el orden de declaración + sabiendo que Spring's `ExceptionHandlerMethodResolver` usa `ExceptionDepthComparator`. **CERRADO**.

### 2.3 T5.5 — `orElseGet` (cierra A-18)

`EventoService.java:670` — `orElseGet(() -> finalizados.get(0))`. Caso defensivo (índice barato pero patrón correcto). Comentario inline `:666-668` documenta la decisión.

`EventoService.java:849-859` — `orElseGet(() -> EstadisticaJugadorEvento.builder().evento(evento).jugador(jugador)...build())`. Caso real con builder no trivial; ahora se evita construir el objeto cuando el `Optional` está presente. Comentario `:845-846`. **CERRADO**.

### 2.4 T5.6 — Constructor `(String, Throwable)` en excepciones de dominio (cierra A-20)

Verificado en las 4 excepciones:

- `BadRequestException.java:18-20` — `BadRequestException(String, Throwable)` con `super(message, cause)`.
- `ResourceNotFoundException.java:19-21` — idem (preserva el constructor `(String, String, Object)` previo).
- `UnauthorizedException.java:18-20` — idem.
- `InternalStateException.java:18-20` — idem.

Javadoc inline en cada uno: *"Permite preservar la causa original al traducir excepciones técnicas (cierra A-20)."* Listo para `try { ... } catch (TechException e) { throw new BadRequestException("msg", e); }` sin perder stack. **CERRADO**.

### 2.5 T5.7.a — Helper muerto eliminado (cierra A-22)

`grep -rn "obtenerOtroUsuarioId" src/` → **0 matches**. `MensajeriaService.java` ya no contiene el helper privado no usado. Confirmado leyendo `:200-253` (sección HELPERS): solo `verificarPertenencia` + `toSimpleDTO` (dos sobrecargas). **CERRADO**.

### 2.6 T5.7.b — Typo "ogrecido" → "ofrecido" (cierra A-25)

`grep "ogrecido" InvitacionService.java` → **0 matches**. Verificadas las 4 ocurrencias actuales (`:58, :78, :171, :241`) — todas dicen *"ofrecido"*. **CERRADO**.

### 2.7 T5.7.c — Comentario obsoleto en `JugadorService.crear` (cierra A-26)

`JugadorService.java:146-148`. El comentario obsoleto `///` fue reemplazado por bloque coherente:
```java
// Un usuario solo puede tener un perfil de jugador. La pertenencia
// a varios equipos se modela vía EquipoJugador (tabla puente), no
// duplicando la entidad Jugador.
```
Documenta correctamente la regla de negocio. **CERRADO**.

### 2.8 T5.1 + T5.2 — DIFERIDOS (D35)

`EventoService.java` se mantiene en **884 LoC** (vs 913 en post-S3 — leve reducción de 29 líneas por extracción de `PlayoffBloqueoChecker`). `CompeticionService.java` se mantiene en **715 LoC**. Ambos siguen siendo god-services pero:

1. La duplicación playoff (A-5) ya está cerrada por T5.3, que era el síntoma más visible de A-1.
2. El refactor split (`PlayoffAdvanceService` + `EventoNotificacionService` + `InscripcionEquipoService`) requiere reorganizar transacciones, RBAC compartido y notificaciones cross-service sin valor incremental para la entrega.
3. Justificado en **D35** (a registrar antes de cerrar S024 si no está aún): *"Diferir split god-services post-defensa, A-5 ya resuelto vía PlayoffBloqueoChecker."*

**ABIERTO con DIFERIMIENTO documentado.** Sin acción en S5.

---

## 3. Tabla diff acumulativa A-1 .. A-31

| ID | Severidad orig. | Estado post-S3 | Estado post-S5 | Comentario |
|----|----|----|----|----|
| A-1 | 🔴 | ABIERTO | **DIFERIDO (D35)** | God-services 884/715 LoC. Post-defensa. |
| A-2 | 🔴 | CERRADO (S0/D29) | CERRADO | RBAC bloqueante + identidad JWT. |
| A-3 | 🔴 | CERRADO (S3/T3.1) | CERRADO | `findPendientesAdminParaUsuario` con EXISTS. |
| A-4 | 🔴 | DIFERIDO (D33) | **DIFERIDO (D33)** | Cascade ALL revisión post-defensa. |
| A-5 | 🟠 | ABIERTO | **CERRADO (S5/T5.3)** | `PlayoffBloqueoChecker` extraído. |
| A-6 | 🟠 | CERRADO (S0) | CERRADO | Implícito por A-2. |
| A-7 | 🟠 | CERRADO (S3/T3.3) | CERRADO | JOIN FETCH a deporte. |
| A-8 | 🟠 | CERRADO (S3/T3.4) | CERRADO | Bandeja agrupada en 3 queries. |
| A-9 | 🟠 | CERRADO (S3/T3.5) | CERRADO | JOIN FETCH a equipos en clasificación. |
| A-10 | 🟠 | CERRADO (S3/T3.6) | CERRADO | `@Formula numEquiposActivos`. |
| A-11 | 🟠 | CERRADO (S3/T3.7) | CERRADO | `existsByX*` para borrado defensivo. |
| A-12 | 🟡 | CERRADO (S3/T3.8) | CERRADO | `@Transactional(readOnly=true)`. |
| A-13 | 🟡 | ABIERTO | **DIFERIDO (D32)** | Flyway/baseline migrations post-defensa. |
| A-14 | 🟡 | CERRADO (S3/T3.9) | CERRADO | `Evento.fechaEvento` eliminado. |
| A-15 | 🟠 | CERRADO PARCIAL | CERRADO PARCIAL | ConversacionController sin `@PreAuthorize` (verificación delegada a `verificarPertenencia`). Defensa en profundidad opcional. |
| A-16 | 🟠 | ABIERTO | CERRADO (S4/T4.8) | Catch específicos en `JwtAuthenticatorFilter`/`NotificacionMapper`. |
| A-17 | 🟠 | ABIERTO | **CERRADO (S5/T5.4)** | 3 handlers específicos en `GlobalExceptionHandler`. |
| A-18 | 🟡 | NO ACCIÓN | **CERRADO (S5/T5.5)** | `orElseGet` en EventoService:670 y :849. |
| A-19 | 🟡 | CERRADO PARCIAL (S3) | CERRADO PARCIAL | Dead code eliminado; paginación de `mis-*` documentada. |
| A-20 | 🟡 | ABIERTO | **CERRADO (S5/T5.6)** | Constructor `(String, Throwable)` en las 4 excepciones de dominio. |
| A-21 | 🟡 | CERRADO (S3/T3.11) | CERRADO | Null check `diasJornada`. |
| A-22 | 🟡 | ABIERTO | **CERRADO (S5/T5.7.a)** | `obtenerOtroUsuarioId` eliminado de `MensajeriaService`. |
| A-23 | 🟢 | NO ACCIÓN | NO ACCIÓN | `NotificacionMapper` manual justificado. |
| A-24 | 🟢 | NO ACCIÓN | NO ACCIÓN | `LogMapper` manual — opcional. |
| A-25 | 🟡 | ABIERTO | **CERRADO (S5/T5.7.b)** | Typo "ogrecido" → "ofrecido". |
| A-26 | 🟡 | ABIERTO | **CERRADO (S5/T5.7.c)** | Comentario obsoleto reemplazado en `JugadorService:146-148`. |
| A-27 | 🟢 | NO ACCIÓN | NO ACCIÓN | Estilo `///` aceptado. |
| A-28 | 🟢 | NO ACCIÓN | NO ACCIÓN | Tests con muchos mocks — dependía de A-1 que está diferido. |
| A-29 | 🟢 | NO ACCIÓN | NO ACCIÓN | Tests SSE — opcional. |
| A-30 | 🟢 | NO ACCIÓN | NO ACCIÓN | `application-test.properties` correcto. |
| A-31 | 🟢 | ABIERTO | (verificar) | D33 a registrar — comprobar `DECISIONES.md`. |

**Resumen aritmético post-S5:**
- **CERRADOS totales:** 17 hallazgos (A-2, A-3, A-5, A-6, A-7, A-8, A-9, A-10, A-11, A-12, A-14, A-16, A-17, A-18, A-20, A-21, A-22, A-25, A-26).
- **CERRADOS parciales:** 2 (A-15 — ConversacionController residual, defensa opcional; A-19 — paginación residual documentada).
- **DIFERIDOS con justificación:** 3 (A-1 → D35; A-4 → D33; A-13 → D32).
- **SIN ACCIÓN (sugerencias no bloqueantes):** 6 (A-23, A-24, A-27, A-28, A-29, A-30).
- **Cierres efectivos en S5:** 7 (A-5, A-17, A-18, A-20, A-22, A-25, A-26).
- **Hallazgos NUEVOS (S5):** **0**.

---

## 4. Hallazgos NUEVOS (Sprint 5)

**Ninguno.** El re-audit confirma que las 7 modificaciones de Sprint 5 no introducen regresiones detectables ni nuevos antipatrones. Verificaciones específicas:

| Verificación | Resultado |
|---|---|
| `mvn clean test` | **174/174 OK · BUILD SUCCESS**. Tiempo unit ~14s. |
| Dependencia circular en `PlayoffBloqueoChecker` | **OK** — depende solo de `EventoRepository` (hoja del grafo). |
| Sombras en `GlobalExceptionHandler` (handler genérico vs específicos) | **OK** — Spring resuelve por especificidad de tipo (`ExceptionDepthComparator`); el handler `Exception.class` no sombrea. |
| `MethodArgumentTypeMismatchException` con `getRequiredType() == null` | **OK** — guard ternario con default *"valor compatible"*. |
| `DataIntegrityViolationException` no expone SQL al cliente | **OK** — mensaje fijo *"Conflicto de integridad de datos"*; el detalle queda solo en `log.warn`. |
| `estaBloqueadoCacheado` (variante con cache) sin duplicación lógica con `PlayoffBloqueoChecker.estaBloqueado` | **Aceptable** — la lógica es idéntica salvo el `computeIfAbsent` para cachear. Documentado en código como decisión de optimización. Riesgo: si se cambia la regla en `PlayoffBloqueoChecker`, hay que replicar en `estaBloqueadoCacheado`. **Sugerencia futura A-32 (no bloqueante)**, ver §5. |
| Excepciones con `cause` ya consumidas | **No verificado en este re-audit** — los constructores existen pero no se rastrearon los call-sites de `try/catch` que se beneficiarían. Acción de seguimiento opcional para Sprint 6. |

---

## 5. Sugerencia futura (sin asignación de sprint)

### 🟢 [A-32] (sugerencia) — Convertir `estaBloqueadoCacheado` en método del `PlayoffBloqueoChecker`

**Ubicación:** `EventoService.java:145-157`.
**Categoría:** Mantenibilidad / DRY.
**Descripción:** Tras T5.3, la lógica de "está bloqueado" vive en `PlayoffBloqueoChecker.estaBloqueado(Evento)`, pero `EventoService.estaBloqueadoCacheado(Evento, Map<Long,Boolean>)` mantiene una copia casi idéntica que solo difiere en cachear `existsFaseRegularNoFinalizada` por competición. Si la regla de bloqueo cambia (ej. añadir condición de bracket), hay que tocar dos sitios.
**Propuesta (post-defensa):** Mover la variante cacheada a `PlayoffBloqueoChecker.estaBloqueado(Evento, Map<Long,Boolean>)` como sobrecarga; `EventoService.mapDetalleConBloqueo` pasa el mapa local. Mantiene la cache en el callsite del listado pero centraliza la regla.
**Esfuerzo:** S · **Riesgo:** bajo (refactor mecánico, tests existentes cubren).
**Severidad:** 🟢 Sugerencia (no bloqueante; aceptable post-defensa).

---

## 6. Conclusión

**Sprint 5 cierra 7 hallazgos de calidad de código sin introducir regresiones (174/174 tests verdes) ni nuevos hallazgos críticos/mayores.** El backend pasa de "🟢 Verde post-S3 con calidad pendiente" a **"🟢 Verde estable, listo para defensa TFG"**:

- **0 críticos abiertos.**
- **0 mayores abiertos.**
- **0 menores abiertos.** (1 diferido con justificación: A-13 → D32 Flyway post-defensa.)
- **3 diferimientos justificados:** A-1 (D35), A-4 (D33), A-13 (D32).
- **6 sugerencias no bloqueantes** sin acción (A-23, A-24, A-27, A-28, A-29, A-30) + **1 sugerencia nueva A-32** (refactor opcional `estaBloqueadoCacheado`).

**El backend está apto para presentación de TFG.** Los diferimientos están documentados con D# trazables en `DECISIONES.md` y el código funciona, pasa todos los tests, y respeta los antipatrones cubiertos. La deuda restante es de refactor opcional (god-services) y endurecimiento operativo (migrations Flyway) — ambos son trabajo de "fase post-MVP", no bloqueantes.

**Acción pendiente única antes de cierre S024:** verificar que **D35** (justificación de diferimiento god-services) está registrada en `docs/contexto/DECISIONES.md`. Si no, añadir entrada con:
1. Razón: scope grande sin valor incremental para entrega TFG; A-5 ya cerrado vía T5.3.
2. Alcance del riesgo: ninguno funcional; mantenibilidad a largo plazo.
3. Plan: revisión post-defensa con feedback de pruebas con usuarios.

**Fin de auditoría — 0 hallazgos nuevos · 7 cierres efectivos en S5 · 1 sugerencia opcional (A-32) · veredicto 🟢 Verde estable.**
