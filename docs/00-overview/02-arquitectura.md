# 2. Arquitectura panorámica

Esta página resume **a vista de pájaro** cómo se montan las piezas. El detalle por capas vive en [`docs/20-manual-tecnico/`](../20-manual-tecnico/).

## Tres procesos

```
┌─────────────────────────┐         ┌─────────────────────────┐
│ Frontend web            │  HTTPS  │ Backend API             │
│ Angular 21 zoneless     │ ───────▶│ Spring Boot 4 / Java 21 │
│ Standalone + Signals    │ ◀─────  │ JJWT, MapStruct, JPA    │
│ Tailwind 4              │  SSE    │                         │
└─────────────────────────┘         └────────┬────────────────┘
                                             │ JDBC
                                             ▼
                                    ┌─────────────────────────┐
                                    │ MySQL 8                 │
                                    │ Esquema único           │
                                    └─────────────────────────┘
```

A esto se añaden dos servicios externos: **Cloudinary** (almacenamiento de imágenes con upload firmado, no se proxyean por el backend) y **SMTP** del hosting para emails transaccionales.

El frontend móvil (Ionic 8 + Angular NgModule) está diseñado pero no implementado: forma parte de 0.0.2.

## Backend: capas y responsabilidades

| Capa | Responsabilidad | Implementación |
|---|---|---|
| Controller | Recibe HTTP, valida autorización con `@PreAuthorize`, devuelve DTO. **No tiene lógica de negocio.** | Spring MVC |
| Service | Orquesta casos de uso, transacciones, validaciones de negocio. | `@Service` + `@Transactional` |
| Repository | Acceso a datos, métodos derivados y consultas con `@Query`. | Spring Data JPA |
| Entity | Modelo de dominio persistente. | Hibernate / JPA |
| Mapper | Traducción Entity ↔ DTO. | MapStruct 1.6.3 |
| DTO | Contrato HTTP. Por entidad existen variantes `Simple` (listados) y `Detalle` (vistas individuales). | POJOs inmutables |
| Filtros / interceptors | Auth (JWT bearer + fallback `?token=` en SSE), rate limiting, account lockout, RBAC dinámico. | `OncePerRequestFilter`, `HandlerInterceptor` |

## Frontend web: cómo se organiza

Angular 21 **zoneless** desde el primer día. Cada feature es standalone, sin NgModules, y usa **signals** para estado reactivo. La arquitectura sigue tres anillos:

```
┌─ core/             ─ Servicios singleton, modelos, guards, interceptores, RBAC.
│
├─ shared/           ─ Componentes y pipes reutilizables sin estado.
│
└─ features/         ─ Páginas y componentes de negocio. Carga lazy por ruta.
```

El RBAC se evalúa **dos veces**: en el guard de ruta (rebote rápido si no toca) y dentro del componente con signals derivados (esconde/desactiva controles según rol). Backend siempre tiene la última palabra con `@PreAuthorize`.

## Auth

```
[ login ] → POST /auth/login
              ↓
        access JWT (15 min, bearer en header)
        refresh JWT (cookie HttpOnly, Path=/auth, SameSite=Strict)
              ↓
[ uso ] ── access ──▶ Bearer
[ expira ] ── refresh ──▶ POST /auth/refresh (single-flight en frontend)
[ logout ] ── DELETE /auth/refresh (borra cookie)
```

El interceptor del frontend implementa **single-flight**: si dos llamadas chocan con un 401 simultáneamente, solo una dispara el refresh y el resto se reintenta tras el resultado. Ver detalle en [`docs/20-manual-tecnico/04-auth-rbac.md`](../20-manual-tecnico/04-auth-rbac.md).

## Notificaciones tiempo real

`GET /notificaciones/stream` abre un SSE persistente al backend autenticado con `?token=` (porque `EventSource` no soporta headers). El backend mantiene un `Map<userId, Sinks.Many<Notificacion>>` y empuja eventos al cambiar estado relevante: nueva invitación, partido próximo, mensaje nuevo, ticket actualizado. El frontend reconecta automáticamente con backoff si la conexión se corta.

## Imágenes

Subida directa cliente → Cloudinary mediante **upload firmado**: el backend devuelve una firma corta cuando el frontend pide subir una imagen, el frontend POSTea a Cloudinary, y solo guarda en la BD la URL final. El backend **no proxea** los bytes, lo que permite subir escudos, fotos y avatares sin saturarlo.

## Seguridad: defensa en profundidad

Por capas, de fuera a dentro:

1. **Rate limiting**: 5–20 req/min en endpoints sensibles (login, refresh, contacto, registro).
2. **Account lockout**: 5 fallos en 15 minutos bloquean la cuenta otros 15.
3. **Política de contraseña**: 8+ caracteres, una mayúscula y un dígito, hash BCrypt.
4. **JWT**: firma HS256 con `JWT_SECRET` rotado entre dev y prod, expiración corta.
5. **RBAC dinámico**: cada endpoint protegido valida rol contra la competición concreta vía `RbacService`.
6. **Validación de uploads**: comprobación de magic bytes, no solo de extensión.
7. **Perfil `prod`** distinto: `ddl-auto=validate`, CORS fail-fast, headers HSTS/CSP/X-Frame-Options/Referrer-Policy.

Detalle en [`docs/20-manual-tecnico/05-defense-in-depth.md`](../20-manual-tecnico/05-defense-in-depth.md).

## Pruebas

- **Backend**: tests JUnit con MockMvc + Testcontainers cuando aplica.
- **Frontend unit**: Karma + Jasmine, threshold de cobertura **bloqueante** en `karma.conf.js`.
- **Frontend E2E**: Playwright sobre la app real, sin mockear la capa de aplicación. La pila E2E levanta MySQL y Mailpit en docker (`docker-compose.test.yml`) y usa un `TestOnlyController` con `@Profile("test")` para reset entre tests.

Estrategia detallada en [`docs/20-manual-tecnico/07-pruebas.md`](../20-manual-tecnico/07-pruebas.md). Cifras concretas en [`STATUS.md`](../../STATUS.md).

## Despliegue

Beta privada en hosting compartido con MySQL gestionada y Java 21 disponible. Procedimiento operacional, scripts de esquema y variables de entorno en [`docs/20-manual-tecnico/08-despliegue.md`](../20-manual-tecnico/08-despliegue.md).

## Cómo se construyó

El repo se desarrolló con **Claude Code** y un **sistema multi-agente** que vive en `.claude/` (no committeado al repo de producción, sí al repo de docs). Ocho agentes especializados (`spring-architect`, `angular-architect`, `security-auditor`, etc.) más siete comandos slash, una memoria persistente (`CONTEXTO.md` + `DECISIONES.md` + `session-log.md`) y reglas globales (`golden-rule`, `domain-knowledge`, `uiux-criteria`). Todo el sistema, su evolución y su uso están documentados en [`docs/40-sistema-agentico/`](../40-sistema-agentico/) — y la plantilla reutilizable, en [`.claude-system/`](../../.claude-system/).
