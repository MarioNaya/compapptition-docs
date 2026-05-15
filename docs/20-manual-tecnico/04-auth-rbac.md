# 4. Autenticación y RBAC

## Visión general

Compapptition usa **JWT corto** para acceso y **refresh token largo** en cookie HttpOnly. La autorización se evalúa en **dos niveles**: filtros de seguridad de Spring (autenticación, validación del token) y `@PreAuthorize` por endpoint con un servicio dinámico de RBAC (`RbacService`) que verifica el rol contra la competición concreta.

## Flujo de autenticación

### Registro

```
POST /auth/registro
{ email, password, nombre, apellidos, fechaNacimiento }
   → 201 Created
   → Devuelve usuario + access token + refresh cookie
```

Validaciones:

- Email formato válido y único.
- Password ≥ 8 caracteres, al menos una mayúscula y un dígito.
- Hash BCrypt antes de persistir.

### Login

```
POST /auth/login
{ email, password }
   → 200 OK
   → Body: { accessToken, expiresIn, tokenType: "Bearer" }
   → Set-Cookie: refresh=…; Path=/auth; HttpOnly; Secure; SameSite=Strict
```

Si el usuario está bloqueado por *account lockout*, devuelve `423 Locked` con cabecera `Retry-After`.

### Uso normal

El cliente envía `Authorization: Bearer <accessToken>` en cada petición REST. Para SSE (`/notificaciones/stream`), usa `?token=<accessToken>` porque `EventSource` no soporta headers personalizados — el filtro JWT lee también este parámetro.

### Refresh

```
POST /auth/refresh                    (cookie incluida automáticamente)
   → 200 OK
   → Body: { accessToken, expiresIn }
   → Set-Cookie: refresh=…   (rotado)
```

El backend rota el refresh en cada uso (rotación + *blocklist* del anterior). Si el refresh está expirado o revocado, devuelve `401`. El interceptor del frontend implementa **single-flight refresh**:

- Si dos peticiones reciben `401` simultáneamente, sólo una llama a `/auth/refresh`.
- Las demás se bloquean hasta que la promesa de refresh resuelva, y se reintentan con el nuevo access token.
- Si el refresh falla, todas las peticiones pendientes se cancelan y se redirige a login.

### Logout

```
DELETE /auth/refresh                  (cookie incluida)
   → 204 No Content
   → Set-Cookie: refresh=; Max-Age=0
```

### Recuperar contraseña

```
POST /auth/recuperar-password
{ email }
   → 202 Accepted (siempre, no revela si el email existe)
```

Si existe, el backend genera un `PasswordResetToken` y envía email con link a `/recuperar-password?token=…`. El token expira a la hora.

```
POST /auth/reset-password
{ token, nuevaPassword }
   → 200 OK
```

## RBAC

### Cinco roles por competición

| Rol | Quién | Qué puede |
|---|---|---|
| `ADMIN_COMPETICION` | Quien crea la competición o un admin invitado | CRUD de competición, calendario, equipos, resultados, estadísticas, invitaciones, gestión de roles. |
| `ARBITRO` | Invitado por admin | Cargar resultados y estadísticas de partidos asignados. |
| `MANAGER_EQUIPO` | Quien crea un equipo o un manager invitado | CRUD de su equipo, jugadores, gestión de invitaciones a su equipo. |
| `JUGADOR` | Vinculado a una entidad `Jugador` aceptada por su manager | Lectura completa de la competición, mensajería. |
| `INVITADO` | Cualquiera autenticado y registrado en una competición pública | Lectura básica. |

Más una **bandera global** `esAdminSistema` que da acceso al panel de administración del sistema (gestión de tickets, deportes, tipos de estadística, logs).

### Cómo se aplica

Cada endpoint sensible declara su política con `@PreAuthorize` apoyándose en `RbacService`:

```java
@PostMapping("/competiciones/{competicionId}/eventos")
@PreAuthorize("@rbacService.esAdminCompeticion(#competicionId, principal)")
public EventoDetalleDTO crearEvento(@PathVariable Long competicionId, @RequestBody @Valid EventoCrearDTO dto, …)
```

`RbacService` resuelve el `userId` del principal autenticado y consulta `UsuarioCompeticion` para evaluar:

- `esAdminCompeticion(competicionId, principal)` — `ADMIN_COMPETICION`.
- `esArbitroDeCompeticion(competicionId, principal)`.
- `esMiembroCompeticion(competicionId, principal)` — cualquier rol válido.
- `puedeEditarEquipo(equipoId, principal)` — manager del equipo o admin global.
- `esAdminSistema(principal)`.
- … y otras combinaciones específicas.

### Matriz de permisos (resumen)

| Acción | Admin Comp | Árbitro | Manager Eq | Jugador | Invitado |
|---|:-:|:-:|:-:|:-:|:-:|
| Ver competición pública | ✓ | ✓ | ✓ | ✓ | ✓ |
| Crear evento | ✓ | – | – | – | – |
| Cargar resultado | ✓ | ✓ | – | – | – |
| Cargar estadística | ✓ | ✓ | – | – | – |
| Invitar a competición | ✓ | – | – | – | – |
| Crear equipo | (cualquier autenticado) | | | | |
| Editar su equipo | – | – | ✓ | – | – |
| Aceptar inscripción a equipo | – | – | ✓ | – | – |
| Aprobar vinculación jugador | – | – | ✓ | – | – |
| Mensajería 1-a-1 con miembros | ✓ | ✓ | ✓ | ✓ | – |
| Abrir ticket de soporte | (cualquier autenticado) | | | | |
| Gestionar tickets | (admin sistema) | | | | |

### En el frontend

Los guards y los componentes usan signals derivadas del `AuthService`:

```typescript
const rolesEnComp = computed(() => sesion()?.competiciones ?? []);
const esAdminEsta = computed(() => rolesEnComp().some(c => c.id === competicionId() && c.rol === RolCompeticion.ADMIN_COMPETICION));

@if (esAdminEsta()) {
  <button (click)="crearEvento()">Programar partido</button>
}
```

Pero el backend siempre tiene la última palabra: si el frontend mostrara por error un botón de admin a un jugador, la llamada al endpoint sería rechazada con `403`.

## Tokens — detalles operativos

| Token | Lugar | TTL | Rotación |
|---|---|---|---|
| Access | header `Authorization` | 15 min | Cada login y cada refresh. |
| Refresh | cookie `refresh` (HttpOnly, Secure, SameSite=Strict, Path=/auth) | 30 días | Rotación en cada uso, *blocklist* del anterior. |
| Password reset | URL signed (en email) | 1 hora | Un solo uso. |

`JWT_SECRET` es distinto en dev y prod. Su rotación invalida todos los access tokens activos (los refresh siguen funcionando sólo si el `JWT_SECRET` no es lo único que firma; en este sistema la firma se basa exclusivamente en él, así que rotar implica re-login en todos los clientes).

## SSE y autenticación

`EventSource` no permite añadir headers, así que `/notificaciones/stream` acepta `?token=<accessToken>` como fallback. El filtro `JwtAuthenticationFilter` lo lee y lo trata exactamente igual que `Authorization: Bearer …`. El access token va por la URL (sobre HTTPS) durante 15 minutos, lo cual es aceptable para una conexión persistente.

Mejora futura (0.0.2): WebSocket con autenticación en el handshake usando token efímero.
