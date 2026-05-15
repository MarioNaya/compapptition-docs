# 60 — Auditorías

Trece informes de auditoría sobre Compapptition v0.0.1, con saneamiento aplicado. Cuatro originales + cinco re-auditorías de seguridad post-sprint + dos re-auditorías de arquitectura post-sprint + un análisis de uso de endpoints.

## Las cuatro originales (raíz de la carpeta)

| Fichero | Foco | Veredicto |
|---|---|---|
| `2026-05-02-arquitectura-backend.md` | Arquitectura Spring Boot: capas, antipatrones, deuda técnica. | 🟡 → 🟢 tras Sprints 3+5. |
| `2026-05-02-arquitectura-frontend.md` | Arquitectura Angular 21 zoneless: estructura, signals, lazy loading. | 🟡 → 🟢 tras Sprint 5. |
| `2026-05-02-seguridad.md` | OWASP backend: JWT, IDOR, secret leaks, validación. | 🔴 → 🟢 tras Sprints 0+1+2+4. |
| `2026-05-02-seguridad-front.md` | OWASP frontend: guards, token storage, XSS, CSP. | 🟡 → 🟢 tras Sprints 1+4. |

## Análisis adicional

| Fichero | Foco |
|---|---|
| `2026-05-02-endpoints-uso.md` | Cruce de endpoints REST contra consumos del frontend. Identificó 6 endpoints retirados pre-deploy. |

## Re-auditorías post-sprint

En `re-auditorias/`. Cada una verifica que los cierres del sprint correspondiente no abrieron regresiones nuevas:

| Fichero | Sprint cubierto | Veredicto |
|---|---|---|
| `2026-05-02-seguridad-postS0.md` | Sprint 0 (RBAC bloqueantes) | 🟢 |
| `2026-05-02-seguridad-postS1.md` | Sprint 1 (Auth hardening) | 🟢 |
| `2026-05-02-seguridad-postS2.md` | Sprint 2 (Producción + secrets) | 🟢 |
| `2026-05-02-seguridad-postS4.md` | Sprint 4 (Defense in depth) | 🟢 |
| `2026-05-02-seguridad-front-postS4.md` | Sprint 4 (lado cliente) | 🟢 |
| `2026-05-02-arquitectura-postS3.md` | Sprint 3 (Performance / N+1) | 🟢 |
| `2026-05-02-arquitectura-postS5.md` | Sprint 5 (Calidad backend) | 🟢 |
| `2026-05-02-arquitectura-front-postS5.md` | Sprint 5 (Calidad frontend) | 🟢 |

## Cómo se hicieron

Los informes los generaron tres agentes especializados del sistema multi-agente del proyecto (`spring-architect`, `angular-architect`, `security-auditor` + `security-auditor-front`). El proceso y razones están documentados en [`docs/40-sistema-agentico/catalogo-agentes.md`](../40-sistema-agentico/catalogo-agentes.md).

## Saneamiento aplicado

Cada informe pasó por:

1. **Redacción D31** — credenciales reales sustituidas por `<…_REDACTED>` (JWT_SECRET, DB_PASS, …).
2. **Saneo de paths personales** — `C:\Users\…` → `<repo-docs>` o `<repo-codigo>`.
3. **Saneo de referencias de hosting** — nombre de proveedor, IPs concretas, schemas con prefijo de cuenta → marcadores genéricos.

## Cómo se decide el veredicto

- 🔴 **Rojo:** hallazgos críticos sin mitigación. Bloqueante de release.
- 🟡 **Amarillo:** hallazgos serios con plan de mitigación pero aún sin cerrar. Permite avanzar pero requiere seguimiento.
- 🟢 **Verde:** hallazgos cerrados o aceptados con justificación. Listo para release o sprint siguiente.

Cualquier hallazgo aceptado o diferido se documenta en la decisión `D##` correspondiente (ver [`docs/50-decisiones/`](../50-decisiones/)).
