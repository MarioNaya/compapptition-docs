---
version: 1.0.0
description: Auditoria de seguridad red-team sobre los dos repos del proyecto real. Cobertura OWASP API Top 10, JWT, IDOR, secrets y dependencias. Genera informe en docs/auditorias con veredicto y bloqueantes pre-lanzamiento. Solo-lectura.
command: /audit-security
---

# audit-security

Auditoría de seguridad sobre el proyecto real (api + front-web). Pensado para ejecutarse **antes de abrir la app a usuarios reales**.

## Uso

```
/audit-security                # Auditoría completa (recomendado)
/audit-security auth           # Solo flujos de autenticación / JWT
/audit-security endpoints      # Solo endpoints (IDOR/BFLA)
/audit-security config         # Solo configuración (CORS, headers, secrets)
/audit-security dependencies   # Solo dependencias y CVEs conocidos
```

## Output

- Informe estructurado en `docs/auditorias/YYYY-MM-DD-seguridad.md` con:
  - Veredicto final 🟢 / 🟡 / 🔴 (¿se puede lanzar a usuarios reales?).
  - Threat model resumido (superficies, actores, escenarios).
  - Hallazgos con: ID, OWASP category, ubicación, descripción, **vector de ataque concreto** (curl/payload), impacto, probabilidad, severidad, mitigación con código.
  - Plan de acción separando bloqueantes pre-lanzamiento del resto.
  - Apéndices: inventario de endpoints, configuración revisada, dependencias top.
- Resumen final al usuario con veredicto + 3 hallazgos más explotables.

## Cobertura

- **OWASP API Top 10** (BOLA/IDOR, broken auth, BOPLA, resource consumption, BFLA, sensitive flows, SSRF, misconfig, inventory, unsafe consumption).
- **JWT lifecycle:** firma, expiración, refresh, fallback `?token=` en SSE.
- **IDOR / BFLA:** endpoints con `{id}` y permisos a nivel de objeto/función.
- **BOPLA:** propiedades sensibles en DTOs (passwords, tokens, codigoInvitacion).
- **Validación de entrada:** `@Valid`, anotaciones, sanitización.
- **Inyección:** queries nativas, concatenación de strings.
- **CORS y headers** de seguridad.
- **Configuración:** secrets en repo, ddl-auto en producción, devtools.
- **Frontend:** XSS, token storage, sanitización de URLs.
- **Dependencias:** CVEs en pom.xml y package.json.
- **Rate limiting:** endpoints críticos (login, recuperar, /codigo/).

## Cuándo usar

- **Obligatorio antes de abrir la app a usuarios reales** (D24).
- Después de cambios en autenticación, RBAC o nuevos endpoints públicos.
- Antes de un push a producción tras un sprint de features.
- Como check periódico de regresión.

## Implementación

Ver `.claude/commands/audit-security.md`. El agente usado es `security-auditor`.
