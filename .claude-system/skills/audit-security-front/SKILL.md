---
version: 1.0.0
description: Auditoria de seguridad red-team client-side sobre el frontend Angular del proyecto real. Cobertura guards, interceptors, XSS, sanitizacion, token storage, open redirects, bundle hygiene y dependencias npm. Genera informe en docs/auditorias con veredicto y bloqueantes pre-lanzamiento. Solo-lectura. Complementa a /audit-security (API).
command: /audit-security-front
---

# audit-security-front

Auditoría de seguridad **client-side** sobre el frontend Angular del proyecto real. Pensado para ejecutarse junto a `/audit-security` (que es API-céntrico) **antes de abrir la app a usuarios reales**.

## Por qué un agente aparte

`/audit-security` cubre el frontend pero superficialmente — el peso real es backend (~85% de los hallazgos). Esta auditoría profundiza en superficies puramente cliente que el agente API no inspecciona con profundidad: guards bypass, race conditions en interceptors, XSS por sanitización rota, open redirects, fugas en bundle/source maps, hygiene de localStorage tras logout, dependencias npm con CVE.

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

## Output

- Informe estructurado en `docs/auditorias/YYYY-MM-DD-seguridad-front.md` con:
  - Veredicto final 🟢 / 🟡 / 🔴 (¿se puede lanzar a usuarios reales desde el lado cliente?).
  - Threat model client-side (atacante con XSS, device compartido, MITM, extensión maliciosa, bundle prod descargado).
  - Relación con auditoría backend (cruzar IDs S- ↔ SF-).
  - Hallazgos con: ID `SF-N`, categoría, ubicación, descripción, **vector de ataque cliente** (consola DevTools / URL / XSS), pre-requisitos, impacto, probabilidad, severidad, mitigación con código Angular.
  - Plan de acción separando bloqueantes pre-lanzamiento del resto.
  - Apéndices: rutas+guards, interceptors, storage inventory, build config, dependencias.
- Resumen final al usuario con veredicto + 3 hallazgos más explotables.

## Cobertura

- **Token storage hygiene:** qué hay en localStorage/sessionStorage/cookies, limpieza al logout, sync entre tabs.
- **Route guards / RBAC client-side:** bypass por URL directa, lazy loading sin `canMatch`, open redirects en `returnUrl`.
- **Interceptors:** auth (allow-list de URLs externas), error (leaks en consola), refresh race conditions, retry storms.
- **XSS y sanitización:** `[innerHTML]`, `bypassSecurityTrust*`, Cloudinary URLs sin validar dominio, `target="_blank"` sin `rel="noopener"`.
- **Open redirects:** `returnUrl`/`next`/`redirect` con bypass por `//evil.com`.
- **Bundle / build hygiene:** source maps en prod, secrets en `environment.prod.ts`, `console.log` con datos sensibles, service worker cacheando autenticadas.
- **CSP, headers cliente:** `<meta http-equiv="CSP">`, `referrer-policy`, `<base href>`.
- **Memoria post-logout:** signals/services con datos sensibles, SSE abierto, caches.
- **Forms:** validación, autocomplete, GET vs POST, CAPTCHA en flujos críticos.
- **SSE / EventSource:** cierre al logout, reconexión con token caducado, multi-tab.
- **Dependencias npm:** versiones con CVE conocido, paquetes no usados en bundle.
- **Logout completeness:** `localStorage.clear()` vs `removeItem` selectivo, revocación backend, replaceUrl, evento `storage`.
- **Error handling:** stack traces visibles, error reporting con tokens.

## Cuándo usar

- **Junto a `/audit-security` antes de abrir la app a usuarios reales** (D24).
- Después de cambios en `AuthService`, guards, interceptors, sanitización, build config.
- Antes de un push a producción tras un sprint con cambios en frontend.
- Como check periódico de regresión client-side.

## Implementación

Ver `.claude/commands/audit-security-front.md`. El agente usado es `security-auditor-front`.
