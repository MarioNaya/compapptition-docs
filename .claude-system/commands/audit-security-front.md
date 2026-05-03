Lanza una auditoría de seguridad **client-side** sobre el frontend Angular del proyecto real (`Desktop/compapptition/front-web`). Complementa a `/audit-security` (que es API-céntrico).

## Qué hace

Invoca el agente `security-auditor-front` para que:
1. Lea `docs/contexto/CONTEXTO.md` y `DECISIONES.md` para entender el threat model actual y decisiones que afectan a seguridad cliente (D18 SSE token URL, D19 imágenes Cloudinary, D24 entrega a usuarios reales).
2. Lea el informe previo del backend (`docs/auditorias/YYYY-MM-DD-seguridad.md`) si existe — evita duplicar hallazgos puramente backend; cruza IDs.
3. Inventarie rutas+guards, interceptors, storage, build config y dependencias npm.
4. Aplique cobertura completa client-side (token storage, guards, interceptors, XSS, open redirects, bundle hygiene, CSP, post-logout memory, forms, SSE, npm deps, logout completeness, error handling).
5. Modele amenazas con vector de ataque concreto (consola DevTools, URL, payload XSS) e impacto.
6. Verifique falsos positivos (si el backend ya bloquea, baja a 🔵 defensa en profundidad).
7. Emita un informe priorizado en `docs/auditorias/YYYY-MM-DD-seguridad-front.md` con veredicto 🟢/🟡/🔴 y bloqueantes pre-lanzamiento.

## Uso

```
/audit-security-front                # Auditoría completa client-side (recomendado)
/audit-security-front guards         # Solo route guards y RBAC cliente
/audit-security-front interceptors   # Solo interceptors (auth, error, refresh race)
/audit-security-front xss            # Solo sanitización, innerHTML, bypassSecurityTrust*
/audit-security-front storage        # Solo token storage hygiene
/audit-security-front bundle         # Solo bundle/build (source maps, environment.prod, console.log)
/audit-security-front deps           # Solo dependencias npm y CVEs
```

## Argumentos opcionales

`$ARGUMENTS` — área concreta a auditar. Si está vacío, audita todo.

## Output esperado

- Fichero `docs/auditorias/YYYY-MM-DD-seguridad-front.md` con IDs `SF-N`.
- Veredicto final 🟢 sin bloqueantes / 🟡 mejoras necesarias / 🔴 crítico — no abrir a usuarios.
- 3 hallazgos más explotables resaltados con vector cliente.

## Cuándo usar

- **Junto a `/audit-security` antes de abrir la app a usuarios reales** (D24 marca este momento).
- Después de cambios en `AuthService`, guards, interceptors, sanitización o build config.
- Antes de un push a producción tras un sprint con cambios en frontend.
- Como check periódico de regresión client-side.

## Instrucción para el agente

Usa el agente `security-auditor-front` con el siguiente prompt:

> Audita la seguridad client-side del proyecto real (frontend `Desktop/compapptition/front-web`) siguiendo el proceso de tu definición de agente. Scope: $ARGUMENTS (si está vacío, todo). Lee primero `docs/contexto/CONTEXTO.md` y las últimas 8-10 decisiones de `DECISIONES.md` (D17-D26 — varias afectan a seguridad cliente: D18 SSE token URL, D19 imágenes Cloudinary, D22 codigoInvitacion, D24 entrega a usuarios, D25 tour overlay nativo). Lee también el informe backend más reciente en `docs/auditorias/` (si existe) para cruzar IDs y evitar duplicados — los hallazgos puramente backend no se repiten, los que tienen contraparte cliente sí pero enfocados desde el lado cliente. Aplica todas las fases (reconocimiento, análisis sistemático A-P, modelado de amenazas, verificación cruzada con backend, informe). Entrega el informe en `docs/auditorias/YYYY-MM-DD-seguridad-front.md` con la fecha real de hoy, IDs `SF-N`. Al terminar, devuelve: path del informe, veredicto final (🟢/🟡/🔴), 3 hallazgos más críticos con vector de ataque cliente resumido (1 línea cada uno), y conteo total por severidad.
