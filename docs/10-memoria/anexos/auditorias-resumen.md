# Anexo — Resumen de auditorías

Trece informes de auditoría del proyecto, una línea cada uno con veredicto al cierre. Detalle completo en [`docs/60-auditorias/`](../../60-auditorias/).

## Tabla resumen

| # | Fecha | Foco | Tipo | Veredicto al cierre | Hallazgos abiertos restantes |
|---|---|---|---|:-:|---|
| 1 | 2026-05-02 | Arquitectura backend | Original | 🟢 | Refactor de god-services T5.1/T5.2 diferido post-defensa con justificación. |
| 2 | 2026-05-02 | Arquitectura frontend | Original | 🟢 | AF-23..AF-26 sugerencias no bloqueantes. |
| 3 | 2026-05-02 | Seguridad backend | Original | 🟢 | S-2 cubierto por D31 (rotación de secrets diferida al despliegue beta). |
| 4 | 2026-05-02 | Seguridad frontend | Original | 🟢 | SF-2/SF-4 cubiertos por D30 (Sprint 1 *Auth hardening*). |
| 5 | 2026-05-02 | Endpoints en uso (A4) | Análisis | n/a | Identificó 6 endpoints retirados pre-deploy (P0.4). |
| 6 | 2026-05-02 | Re-auditoría seguridad post-Sprint 0 (RBAC bloqueantes) | Re-audit | 🟢 | — |
| 7 | 2026-05-02 | Re-auditoría seguridad post-Sprint 1 (Auth hardening) | Re-audit | 🟢 | T2.2 (rotación) diferida bajo D31. |
| 8 | 2026-05-02 | Re-auditoría seguridad post-Sprint 2 (Producción + secrets) | Re-audit | 🟢 | — |
| 9 | 2026-05-02 | Re-auditoría seguridad post-Sprint 4 (Defense in depth, backend) | Re-audit | 🟢 | S-27/S-37 (re-verify email + revelación de existencia) diferidos post-defensa. |
| 10 | 2026-05-02 | Re-auditoría seguridad frontend post-Sprint 4 | Re-audit | 🟢 | SF-16..SF-20 *polish* bundle/SRI/npm asignados a Sprint 5 — cerrados. |
| 11 | 2026-05-02 | Re-auditoría arquitectura post-Sprint 3 (Performance / N+1) | Re-audit | 🟢 | A-4 *cascade reduction* diferido. |
| 12 | 2026-05-02 | Re-auditoría arquitectura backend post-Sprint 5 (Calidad) | Re-audit | 🟢 | A-32 sugerencia (mover `estaBloqueadoCacheado` al checker). |
| 13 | 2026-05-02 | Re-auditoría arquitectura frontend post-Sprint 5 | Re-audit | 🟢 | AF-23..AF-26 sugerencias no bloqueantes. |

## Cómo leer la columna "Veredicto al cierre"

- 🔴 **Rojo:** hallazgos críticos sin mitigación. Bloqueante de release.
- 🟡 **Amarillo:** hallazgos serios con plan pero sin cerrar. Permite avanzar con seguimiento.
- 🟢 **Verde:** hallazgos cerrados o aceptados con justificación. Listo.

## Patrón observado en la trayectoria

Cada auditoría original abrió en 🟡 o 🔴. El cierre en 🟢 se consigue **siempre con un Sprint dedicado** posterior (Sprint 0..5), no con parches puntuales. Esto es lo que permite afirmar que las auditorías han funcionado como mecanismo de calidad real, no como ritual de cumplimiento.

## Hallazgos diferidos post-defensa

Cinco hallazgos no se cerraron antes de la entrega y se documentan como **deuda técnica conocida**:

- **T5.1 / T5.2** — refactor de god-services `EventoService` (913 LOC) y `ClasificacionService` (715 LOC). Razón: scope grande + riesgo de regresión > valor incremental para defensa.
- **A-4** — *cascade reduction* / *soft-delete* generalizado. Razón: cambio de modelo amplio sin necesidad operativa actual.
- **S-27** — *email re-verify*. Razón: scope con UI nueva.
- **S-37** — `AuthService.registro` revela existencia de username/email. Razón: requiere coordinación con flujo *recuperar password* para mantener mensajes consistentes.

Todos quedan registrados como D## específica o como nota en la decisión de cierre del Sprint correspondiente.
