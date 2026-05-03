Lanza una auditoría de seguridad sobre los dos repos del proyecto real (`Desktop/compapptition/api` y `front-web`).

## Qué hace

Invoca el agente `security-auditor` para que:
1. Lea `docs/contexto/CONTEXTO.md` y `DECISIONES.md` para entender el threat model actual y decisiones que afectan a seguridad (D19 imágenes, D22 codigoInvitacion, D24 entrega a usuarios reales).
2. Inventarie endpoints, DTOs y configuración (SecurityConfig, JwtAuthenticatorFilter, application.properties, CorsConfig).
3. Aplique cobertura OWASP API Top 10 + extras (XSS, CSRF, secrets en repo, dependencias vulnerables, rate limiting).
4. Modele amenazas con vector de ataque concreto (curl/payload), impacto y probabilidad por hallazgo.
5. Verifique que cada hallazgo no esté ya mitigado por otra capa antes de marcarlo crítico.
6. Emita un informe priorizado en `docs/auditorias/YYYY-MM-DD-seguridad.md` con un veredicto final 🟢/🟡/🔴 y una lista clara de bloqueantes pre-lanzamiento.

## Uso

```
/audit-security                # Auditoría completa (recomendado antes de prod)
/audit-security auth           # Solo flujos de autenticación
/audit-security endpoints      # Solo IDOR/BFLA en endpoints
/audit-security config         # Solo configuración (CORS, headers, secrets)
```

## Argumentos opcionales

`$ARGUMENTS` — área concreta a auditar. Si está vacío, audita todo.

## Output esperado

- Fichero `docs/auditorias/YYYY-MM-DD-seguridad.md`.
- Veredicto final 🟢 sin bloqueantes / 🟡 mejoras necesarias / 🔴 crítico — no abrir a usuarios.
- 3 hallazgos más explotables resaltados.

## Cuándo usar

- **Obligatorio antes de abrir la app a usuarios reales** (D24 marca este momento).
- Después de cualquier cambio en autenticación, RBAC o endpoints públicos.
- Antes de un push a producción tras un sprint de features.
- Como check periódico de regresión de seguridad.

## Instrucción para el agente

Usa el agente `security-auditor` con el siguiente prompt:

> Audita la seguridad del proyecto real (backend `Desktop/compapptition/api` + frontend `Desktop/compapptition/front-web`) siguiendo el proceso de tu definición. Scope: $ARGUMENTS (si está vacío, todo). Lee primero `docs/contexto/CONTEXTO.md` y las últimas 8 decisiones de `DECISIONES.md` (D17-D25 — varias afectan a seguridad: D19 imágenes URL, D22 código invitación, D24 entrega a usuarios). Aplica todas las fases (reconocimiento, análisis sistemático OWASP API Top 10 + XSS/CSRF/secrets/CORS/dependencias, modelado de amenazas, verificación, informe). Entrega el informe en `docs/auditorias/YYYY-MM-DD-seguridad.md` con la fecha real de hoy. Al terminar, devuelve: path del informe, veredicto final (🟢/🟡/🔴) y los 3 hallazgos más críticos con su vector de ataque resumido.
