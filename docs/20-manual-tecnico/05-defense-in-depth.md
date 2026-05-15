# 5. Defensa en profundidad

Capas concéntricas: una sola defensa fallando no compromete el sistema. Por orden, de fuera hacia dentro:

## 1. TLS / hosting

- Todo tráfico va por HTTPS. El hosting compartido provee certificado y renovación automática.
- HSTS activado en producción mediante `Strict-Transport-Security: max-age=31536000; includeSubDomains` (configurado en `SecurityConfig`).

## 2. CORS

- En `dev`: `localhost:4200` permitido.
- En `prod`: solo el dominio público de Compapptition. **Fail-fast**: si la propiedad `cors.allowed-origins` está vacía o ausente, la aplicación no arranca.
- Sin `*`. Sin reflexión del `Origin` solicitado.

## 3. Headers de seguridad

`SecurityFilterChain` añade en producción:

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Content-Security-Policy: default-src 'self'; img-src 'self' https://res.cloudinary.com data:; connect-src 'self'; frame-ancestors 'none'
```

(En dev se relaja CSP para que `ng serve` recargue cómodamente.)

## 4. Rate limiting

Implementado con **Bucket4j** (token bucket en memoria) en un filtro previo a la cadena de Spring Security. Endpoints sensibles tienen sus propios buckets:

| Endpoint | Límite |
|---|---|
| `POST /auth/login` | 10 req / min / IP |
| `POST /auth/registro` | 5 req / min / IP |
| `POST /auth/refresh` | 20 req / min / IP |
| `POST /auth/recuperar-password` | 3 req / min / IP |
| `POST /tickets` | 10 req / hora / usuario |

Al exceder, devuelve `429 Too Many Requests` con `Retry-After`.

## 5. Account lockout

`AccountLockoutFilter` cuenta los `POST /auth/login` fallidos por usuario:

- 5 fallos en 15 min → cuenta bloqueada 15 min.
- Cada login exitoso pone el contador a 0.
- El bloqueo se limpia automáticamente al expirar el plazo.

Mensaje al cliente: `423 Locked` con `Retry-After`. No revela si la cuenta existe.

## 6. Política de contraseñas

Validación en el DTO de registro y de cambio de password:

- `@Size(min = 8)`.
- `@Pattern(regexp = ".*[A-Z].*")` — al menos una mayúscula.
- `@Pattern(regexp = ".*[0-9].*")` — al menos un dígito.

Hash con BCrypt (cost 10).

## 7. JWT

- Algoritmo HS256.
- Clave `JWT_SECRET` (≥ 256 bits) gestionada por entorno, **distinta en dev y prod**, fuera del repo.
- Claims: `sub` (email), `userId`, `esAdminSistema`, `competiciones[]` (roles cacheados), `exp` (15 min).
- Validación al recibir: firma, `exp`, presencia de `userId`. Si falla cualquier check, `401`.

## 8. RBAC y `@PreAuthorize`

Cada endpoint protegido evalúa el rol contra el recurso concreto vía `RbacService` (ver [`04-auth-rbac.md`](04-auth-rbac.md)). Defensa contra **IDOR** (insecure direct object reference): que conozcas el ID de una competición no implica que puedas modificarla.

## 9. Validación de entrada

- `@Valid` en cada DTO de entrada.
- Bean Validation con mensajes específicos.
- En servicios, validaciones de negocio adicionales: existencia, unicidad contextual, transiciones de estado válidas, autorización fina más allá del rol (por ejemplo, "no puedes eliminarte a ti mismo de una competición que has creado").

## 10. Validación de uploads

`/imagenes/upload` no procesa los bytes (van directos a Cloudinary), pero antes de devolver la firma:

- Comprueba `Content-Type` declarado.
- Lee primeros 8 bytes para verificar **magic bytes** y rechazar archivos disfrazados (`image/png` declarado pero contenido PE/ELF).
- Limita tamaño máximo (configurable, por defecto 5 MB).

## 11. SQL injection / XSS

- **SQL injection**: no aplica con Spring Data JPA + `@Param`. Toda consulta usa parámetros tipados.
- **XSS reflejado**: el frontend de Angular **escapa por defecto** todo binding `{{ … }}` y `[innerHTML]` solo se permite en bloques marcados explícitamente (`DomSanitizer`), revisados en code review.
- Las plantillas de email son HTML predefinido del backend con interpolación `{nombreUsuario}`, sin contenido de usuario en `script` ni `href`.

## 12. CSRF

- API stateless con JWT en header → no susceptible a CSRF clásico.
- Refresh cookie es `SameSite=Strict` y `Path=/auth`, no se envía cross-origin.
- Endpoints `POST /auth/refresh` aceptan sólo `Origin` permitido por CORS (mismo dominio).

## 13. Secretos y `.env`

- Backend lee `.env` con `spring-dotenv` (perfil dev) o variables de entorno del hosting (perfil prod).
- `.env` nunca se commitea: `.gitignore` lo bloquea.
- Auditoría D31 redactó cualquier secreto que se hubiera infiltrado en informes (sustituido por `<JWT_SECRET_REDACTED>`, etc.).
- Pre-commit hook recomendado: `gitleaks` o `trufflehog` antes de cualquier push público.

## 14. Logs

- Logs de aplicación en `WARN` por defecto en producción.
- Eventos de seguridad (login OK/KO, cambio password, cambio rol, lockout) escritos a la tabla `Log` vía `LogAsyncWriter`.
- Sin PII en logs (no se loggea password ni token completos; sólo prefijo de email para correlación).

## 15. Perfil `prod` distinto a `dev`

- `ddl-auto=validate` (en dev es `update`).
- CORS estricto.
- Logging WARN.
- Cookies `Secure=true`.
- Variables de entorno obligatorias (`DB_URL`, `DB_USER`, `DB_PASS`, `JWT_SECRET`, `CLOUDINARY_*`, `SPRING_MAIL_*`). Si falta cualquiera, fallo en arranque.

## Auditorías

Cuatro auditorías originales (arquitectura back/front, seguridad back/front) y seis re-auditorías post-sprint validan estas medidas. Veredicto al cierre: 🟢 todas. Detalle saneado en [`docs/60-auditorias/`](../60-auditorias/).
