# Decisiones — vista compacta

Una línea por decisión. Las explicaciones detalladas están en los otros tres ficheros de esta carpeta.

| ID | Fecha | Decisión | Motivo |
|---|---|---|---|
| **D01** | Feb 2026 | Archivos separados (`.ts/.html/.scss`) en Angular. | Legibilidad y mantenibilidad. |
| **D02** | Feb 2026 | `Pages` (`.page.ts`) vs `Components` (`.component.ts`). | Separación de responsabilidades. |
| **D03** | Feb 2026 | API service + State service en flujos complejos; sólo API en simples. | Evitar over-engineering. |
| **D04** | Feb 2026 | Servicios de dominio en `features/xxx/services/`, globales en `core/services/`. | Cohesión y localización. |
| **D05** | Feb 2026 | SCSS global para tokens, component SCSS sólo para *layout*. | Evitar duplicación. |
| **D06** | Feb 2026 | `toSignal()` como patrón primario, `takeUntilDestroyed()` para route params. | API moderna y *leak prevention*. |
| **D07** | Feb 2026 | State services con `reset()` obligatorio antes de `load()`. | Evitar datos obsoletos al navegar. |
| **D08** | Feb 2026 | Clasificación y estadísticas como sub-dominios de competición. | Simplicidad organizativa. |
| **D09** | Mar 2026 | Renombrar pages existentes `.component.ts` → `.page.ts`. | Consistencia. |
| **D10** | 2026-03-07 | Design system rediseñado — naranja vivo `#ff7a1a`, gradientes 45°, fondo radial, fuente Inter. | El estilo previo daba aspecto amateur. |
| **D11** | 2026-03-07 | Estilo metálico aplicado globalmente (`.metal-card`, `.metal-list-item`, `.metal-form-container`). | Consistencia visual; evitar reinventar el patrón en cada página. |
| **D12** | 2026-03-07 | Navbar con *glass morphism* y borde inferior naranja *hairline*. | Aspecto moderno; nav activo diferenciable. |
| **D13** | 2026-03-07 | Capa de modelos por dominio con *barrel* por carpeta (`from '@core/models/competicion'`). | Imports limpios; refactors internos sin tocar consumers. |
| **D14** | 2026-03-08 | NGX-Admin como plantilla base. | Reutilizar layouts admin probados. **Revertida por D15.** |
| **D15** | 2026-03-08 | Sustituir NGX-Admin por **CoreUI Angular** (Angular 21.2.1). | NGX-Admin usaba Angular 15 — incompatible con signals/standalone. **Obsoleta tras D16.** |
| **D16** | 2026-03-31 | Descartar el frontend web actual y recrearlo con arquitectura desacoplada. | Auditoría detectó *god components*, servicios duplicados, `as any` en permisos. |
| **D17** | 2026-04-22 | Adopción del prototipo *Claude Design* + Angular signals + servicios 1:1 con controllers, sin NgRx. | Prototipo HTML coherente como guía visual; signals son suficientes. |
| **D18** | 2026-04-23 | F9 ampliado: shell reestructurado, dashboard enriquecido, bracket *playoff*, mensajería 1-a-1, notificaciones SSE, *responsive* global. | Producto necesita ambición funcional para ser defendible. |
| **D19** | 2026-04-23 | Imágenes como **URL** en Cloudinary, no `byte[]` en BD. | Payload, caché CDN, transformaciones por URL. |
| **D20** | 2026-04-24 | **Fin de la sincronización guía ↔ real.** Trabajar sólo en repos reales. | Mantener dos copias generaba deriva sin valor. |
| **D21** | 2026-04-27 | Módulo de incorporación de jugadores: dos vías (alta + invitación), `SolicitudVinculacionJugador` con doble validación. | Reemplaza búsqueda global insegura. |
| **D22** | 2026-05-01 | Eliminada distinción `GESTIONADO`/`ESTANDAR`; modelo **público / privado** con código de invitación. | La distinción anterior no aportaba valor; este modelo es más intuitivo. |
| **D23** | 2026-05-01 | Endpoint `GET /competiciones/mis-competiciones/por-rol` para dashboard. | Dashboard mostraba lista vacía a jugadores con el endpoint anterior. |
| **D24** | 2026-05-01 | Cierre de "Primera versión para pruebas de usuarios". | Bugfixes masivos cerrados; tests al 100 %. |
| **D25** | 2026-05-01 | Tour tutorial guiado **nativo** (sin librería externa). | Scope reducido; control total del *look*; sin dependencias. |
| **D26** | 2026-05-02 | Sistema de auditorías con tres agentes especializados (`angular-architect`, `spring-architect`, `security-auditor`). | Auditoría obligatoria antes de abrir a usuarios reales. |
| **D27** | 2026-05-02 | Auditoría de seguridad dividida en API (`security-auditor`) y *client-side* (`security-auditor-front`). | Cobertura cliente desigual con un solo agente. |
| **D28** | 2026-05-02 | Diferir SF-2/SF-4 (auth storage hygiene) a refactor coordinado backend+front. | Sin SF-4, mitigar SF-2 aporta valor marginal. |
| **D29** | 2026-05-02 | Sprint 0 (RBAC bloqueantes): identificador del operador siempre desde JWT. | Eliminar query params de auto-consulta y endurecer `@PreAuthorize`. |
| **D30** | 2026-05-02 | Sprint 1 (Auth hardening atómico): refresh cookie *HttpOnly* + *single-flight* + allow-list. | Cierra hallazgos S-17/S-20/S-22/SF-2/SF-4. |
| **D31** | 2026-05-02 | S-2 mitigación dual: redacción inmediata de informes + rotación de secrets diferida al despliegue beta. | Evitar invalidar sesiones de pruebas internas. |
| **D32** | 2026-05-02 | Sprint 2 (Producción + secrets): perfil `prod` *fail-fast* CORS, *devtools* fuera del JAR, sin *crash dumps* en repo. | Hardening previo a *deploy*. |
| **D33** | 2026-05-02 | Sprint 3 (Performance / N+1): *EXISTS*, JOIN FETCH, `@Formula`, `existsByX`. **A-4 (cascade) DIFERIDO** post-defensa. | Quick wins de rendimiento sin impacto de modelo. |
| **D34** | 2026-05-02 | Sprint 4 (Defense in depth): rate limit, account lockout, password complexity, magic-bytes, headers, CSP. | Capas externas para reducir superficie de ataque. |
| **D35** | 2026-05-02 | Sprint 5 (Calidad de código) cerrado; refactor *god-services* T5.1/T5.2 **DIFERIDO** post-defensa. | Riesgo de regresión > valor incremental para defensa. |
| **D36** | 2026-05-02 | Notificación de partido **híbrida** (auto *scheduler* + endpoint manual). | Cubre el caso normal y el cambio de fecha/lugar. |
| **D37** | 2026-05-02 | Tickets de soporte adelantados de 0.0.2 → 0.0.1 (in-app desde día 1). | Cobertura de soporte y trazabilidad de issues. |
| **D38** | 2026-05-02 | Split de emails: `contacto@marionaya.com` (legal/RGPD) vs `no-reply@compapptition.com` (operativa). | Separación clara de responsabilidades. |
| **D40** | 2026-05-03 | Sprint 6 ampliado: Tier 1+2+3 unit + suite E2E Playwright + Mailpit + BD test + manual técnico apoyado en Javadoc + Compodoc. | Cobertura sólida y manual técnico *defendible*. |
| **D41** | 2026-05-03 | Rediseño del sistema agéntico publicable: ciclo completo `architect → dev → reviewer → auditor` con **handoffs cerrados** (plantillas `spec/implementation/review`), `AGENTS.md` raíz como punto de entrada, trazabilidad por feature en `docs/specs/<feature>/`, renombre `*-architect` (auditores) → `*-auditor` y nuevos `*-architect` como **designers**, recuperación de `spring-dev`/`angular-dev`/`angular-tester` (su retirada en D20 fue un error). | Sin estos elementos el sistema agéntico no es defendible como pieza de portfolio ni eficiente como sistema de desarrollo. Aplica los 4 pilares de harness engineering (contexto/memoria/herramientas/validación) explícitamente. |

> Las entradas D14, D15 y D16 se conservan porque ilustran el **proceso real** del proyecto: una decisión que cambia, otra que la corrige, y un *reset* posterior que cambia de aproximación. Cómo trazar el camino completo, no sólo el destino, es lo que hace defendible el TFG.

> D41 corrige parcialmente D20: la retirada del modelo dual guía+real fue correcta, pero la retirada simultánea de los developers especializados no lo fue. Otro ejemplo, junto con D14→D15, de que reconocer un error y registrar la corrección como nueva D## es preferible a reescribir la historia.

> Hay un pequeño hueco entre D38 y D40 (no existe D39): correlativo no asignado en el momento por encadenarse dos cierres en el mismo día, sin reasignación posterior. Se documenta para no inducir a pensar que falta una decisión.
