# 20 — Manual técnico

Documentación detallada del sistema. Pensada para alguien que quiere **entender, mantener o auditar** Compapptition en profundidad. Para una visión panorámica más corta, ve a [`../00-overview/`](../00-overview/).

| # | Fichero | Sobre qué |
|---|---|---|
| 1 | [`01-arquitectura.md`](01-arquitectura.md) | Capas, principios, dependencias entre módulos. |
| 2 | [`02-stack.md`](02-stack.md) | Inventario de tecnologías con justificación. |
| 3 | [`03-modelo-datos.md`](03-modelo-datos.md) | Entidades, relaciones, claves de integridad. |
| 4 | [`04-auth-rbac.md`](04-auth-rbac.md) | JWT, refresh, RBAC dinámico, matriz de permisos. |
| 5 | [`05-defense-in-depth.md`](05-defense-in-depth.md) | Defensas en capas: rate limit, lockout, validaciones, headers. |
| 6 | [`06-endpoints.md`](06-endpoints.md) | Inventario REST: vigentes, reservados-0.0.2, retirados. |
| 7 | [`07-pruebas.md`](07-pruebas.md) | Estrategia y pirámide de tests, herramientas, criterios de cobertura. |
| 8 | [`08-despliegue.md`](08-despliegue.md) | Runbook desde cero hasta beta privada en hosting. |
| 9 | [`09-anexos.md`](09-anexos.md) | Diagramas ER, flujos, tokens de diseño y referencias cruzadas. |

> Las cifras absolutas (número de tests, cobertura, número de entidades) viven en [`STATUS.md`](../../STATUS.md). Aquí encontrarás *cómo* se hacen las cosas, no *cuántas*.
