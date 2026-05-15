# Decisiones de proceso

Decisiones meta sobre **cómo se trabajó** el proyecto: sistema agéntico, gobernanza, infraestructura, secrets, modelo de repositorios.

## D14 → D15 → D16 — La trilogía de plantillas frontend

> Este episodio ilustra cómo se gestiona una decisión equivocada y un *reset*. Las tres entradas se conservan vivas para preservar la trazabilidad.

### D14 (2026-03-08) — NGX-Admin como plantilla base

Inicialmente: usar **NGX-Admin** como plantilla base del frontend real, aplicando encima el design system de Compapptition. Razón: acelerar reutilizando layouts admin probados.

### D15 (2026-03-08, supercede D14) — CoreUI Angular en lugar de NGX-Admin

Al día siguiente: NGX-Admin usa Angular 15, **incompatible** con signals/standalone. Sustituida por **CoreUI Angular** (Angular 21.2.1) verificado en local.

### D16 (2026-03-31, descarta el frontend completo) — Reset y arquitectura desacoplada

Tres semanas después, una auditoría detecta:

- *God components* con responsabilidades mezcladas.
- Servicios duplicados con firmas contradictorias entre `core/services/` y `features/*/services/`.
- `as any` en código de permisos.
- Sólo cinco componentes *shared* para >30 páginas.

**Decisión:** descartar lo construido y **rehacer desde cero** con arquitectura desacoplada. Mario estudia Angular en profundidad antes de dar instrucciones precisas. **Esto desemboca después en D17** (adopción del prototipo Claude Design + signals + servicios 1:1 con controllers).

### Lecciones del episodio

- Una **plantilla heredada** que no tiene exactamente tu stack es un coste oculto: aparenta acelerar pero arrastra la app a su versión de framework.
- Auditar pronto y honestamente vale más que avanzar deprisa con base débil.
- Un *reset* documentado con D## es preferible a un refactor *forever* sin compromiso.

## D20 (2026-04-24) — Fin de la sincronización guía ↔ real

Durante meses convivieron dos repositorios: **guía** (`proyecto-tfg/backend` y `proyecto-tfg/frontend`) y **real** (`compapptition/api` y `compapptition/front-web`).

**Patrón inicial:** la guía como banco de pruebas, el real como producción. Funcionaba al inicio.

**Lo que falló:** mantener dos copias generaba **deriva constante** (la guía iba ~50 ficheros detrás), ruido de commits, y el comando `/adapt-to-real` empezó a ser un cuello de botella en el flujo. Mario empezó a iterar directamente en el real para evitar la doble escritura.

**Decisión:** eliminar el modelo dual. La guía pasa a ser **archivo histórico** (sólo `docs/`, `.claude/`, contexto y memoria). Todo el código vive sólo en los repos reales.

**Consecuencias:**

- Cinco agentes específicos del modelo dual → *deprecated* (`spring-dev`, `angular-dev`, `angular-tester`, `guide-reader`, `real-checker`).
- Dos comandos retirados: `/adapt-to-real`, `/gen-crud`.
- `golden-rule.md` reescrito a la versión actual.
- Velocidad de desarrollo aumenta al desaparecer la doble escritura.

## D26 (2026-05-02) — Sistema de auditorías con tres agentes especializados

**Decisión:** crear tres agentes propios — `angular-architect`, `spring-architect`, `security-auditor` — en lugar de externalizar a un servicio comercial.

**Proceso:** reconocimiento → análisis dirigido (*grep* de patrones) → verificación → informe estructurado (IDs, severidad, propuesta, esfuerzo, riesgo). Comandos slash `/audit-angular`, `/audit-spring`, `/audit-security`. *Outputs* en `docs/auditorias/YYYY-MM-DD-<tipo>.md`.

**Razones:** más control sobre el alcance y formato; conocimiento del *stack* específico; integración con la memoria persistente (`CONTEXTO.md` / `DECISIONES.md`); coste operativo cero.

**Las auditorías son obligatorias antes de abrir la app a usuarios reales.**

## D27 (2026-05-02) — División de la auditoría de seguridad: API + frontend

**Problema detectado tras D26:** un solo `security-auditor` cubría ~85 % en backend y solo dos hallazgos relevantes en *client-side* en una primera ronda.

**Decisión:** separar en dos agentes:

- **`security-auditor`** (API): JWT, IDOR, validación, CORS, *secret leaks*.
- **`security-auditor-front`** (cliente): guards, *token storage*, XSS, CSP, dependencias npm con CVE.

Salidas paralelas en `2026-05-02-seguridad.md` y `2026-05-02-seguridad-front.md`. Con cruce de referencias para evitar duplicados e identificar dónde el backend compensa la superficie del cliente.

## D28 (2026-05-02) — Diferir SF-2 / SF-4 a refactor coordinado

Hallazgos de *client-side* sobre *auth storage hygiene*: SF-2 (`localStorage` de información que no debería) y SF-4 (JWT no contiene `email`/`nombre`).

**Decisión:** abordar ambos como un único refactor coordinado en Sprint 1 (D30), porque mitigar SF-2 sin SF-4 aporta valor marginal: aún hay que recuperar `email`/`nombre` de algún sitio. Plan: `GET /usuarios/me` o claims extendidos + cookie-only refresh.

## D31 (2026-05-02) — Mitigación dual del hallazgo S-2 (secrets en informes)

Una auditoría dejó valores reales de `JWT_SECRET` y `DB_PASS` en `docs/auditorias/2026-05-02-seguridad.md` (al ilustrar el vector de ataque) y en `2026-05-02-seguridad-postS1.md` (T2.2).

**Decisión dual:**

1. **Inmediato (versionado):** redactar los valores reales en los informes, sustituirlos por placeholders `<JWT_SECRET_REDACTED>` / `<DB_PASS_REDACTED>`. Verificación con `grep` global: 0 ocurrencias residuales.
2. **Diferido (productivo):** rotación efectiva de `JWT_SECRET` y password de BD al momento del *deploy* beta 0.0.1, para no invalidar las sesiones de pruebas internas en curso. Acción manual del autor en panel del hosting + `openssl rand -base64 64` para `JWT_SECRET`.

**Adicionalmente:** se completó el `README.md` del API con instrucciones "Instalación rápida (tribunal / nueva máquina)" basadas en `cp .env.example .env`. Esto cierra una segunda preocupación: que un revisor externo pudiera intentar arrancar el proyecto con valores que no debe usar.

**Verificación de redacción:** auditoría posterior con `gitleaks` y `trufflehog` antes del primer push público de cualquier repo.

## Cómo se aplica todo esto

Las decisiones de proceso son **operativas**, no presentables como ferature. Pero son la diferencia entre un proyecto que avanza durante seis meses con criterio y otro que se desfonda al primer obstáculo no previsto. Por eso aparecen en el repo: parte del entregable del TFG es **cómo se decidió**, no sólo **qué se construyó**.

Detalle del proceso D## en general en [`docs/40-sistema-agentico/gobernanza-decisiones.md`](../40-sistema-agentico/gobernanza-decisiones.md).

## D41 (2026-05-03) — Rediseño del sistema agéntico para ciclo completo + harness engineering

**Por qué se incluye:** corrección importante a una decisión equivocada anterior (D20 parcial), y a la vez incorporación explícita de los **4 pilares de harness engineering** que el sistema cubría implícitamente.

### Lo que estaba mal

Tras D20 (eliminación del modelo dual guía+real), se interpretó que `spring-dev`, `angular-dev` y `angular-tester` debían pasar a `archive/agents-deprecated/` porque "su patrón de operación dependía de la guía". **Era una lectura demasiado literal:** D20 invalida el modelo de **dos repos paralelos**, no la necesidad de **agentes especializados que escriban código**. El resultado fue que el sistema agéntico publicado tenía:

- Auditores que critican el código (`spring-architect`, `angular-architect` con rol auditor).
- Un orquestador que escribe código ad-hoc, sin agente especializado para ello.
- **Sin pipeline canónico** `diseño → implementación → revisión → auditoría` que cualquier sistema agéntico defendible necesita.
- **Sin contratos cerrados** entre fases. Los handoffs eran orales, en la conversación, perdidos al cierre de sesión.
- **Sin punto de entrada** estándar para el orquestador. `CLAUDE.md` mezclaba reglas del repo con descripción del sistema.

### Lo que se decide

Tres sub-decisiones consolidadas en D41:

1. **Resolver el conflicto semántico de "architect".** Los `spring-architect`/`angular-architect` actuales (auditores) se renombran a `spring-auditor`/`angular-auditor`. Se crean nuevos `spring-architect`/`angular-architect` con rol **designer** (output: `spec.md`). Es la convención industria-estándar (architect = quien diseña).

2. **Recuperar developers y tester** como vigentes, reescritos sin referencias al modelo dual ni `/adapt-to-real`. `spring-dev` cubre tests JUnit como parte del oficio (no se crea `spring-tester`). `angular-tester` se mantiene aparte por las particularidades de Karma + signals + fakeAsync.

3. **Comandos granulares de orquestación** y **contratos cerrados de handoff:** `/design-feature`, `/implement-feature`, `/review-feature`. El antiguo `/plan-feature` se transforma en `/design-feature`. Tres plantillas en `.claude-system/templates/` definen los handoffs:
   - `spec.template.md` (architect → dev) — 9 secciones obligatorias.
   - `implementation.template.md` (dev → reviewer) — 5 secciones (A..E).
   - `review.template.md` (reviewer → usuario) — 4 secciones (I..IV) con veredicto APTO/REGRESAR.

4. **`AGENTS.md` raíz** como punto de entrada del orquestador con mapa conceptual del sistema, distinto de `CLAUDE.md` (que pasa a contener sólo reglas específicas del repo).

5. **Convención `docs/specs/<feature>/`** para trazabilidad lineal por feature: cada feature genera `spec.md → implementation.md → review.md` versionados. Si algo falla en producción, el rastro está en disco.

6. **Mapeo explícito de los 4 pilares de harness engineering** a piezas concretas en `docs/40-sistema-agentico/arquitectura.md`:

   | Pilar | Pieza |
   |---|---|
   | Contexto | `AGENTS.md` + `CLAUDE.md` + reglas + plantillas. |
   | Memoria | `CONTEXTO.md` + `DECISIONES.md` + `session-log.md` + `docs/specs/<feature>/`. |
   | Herramientas | tools por agente + comandos granulares + plantillas. |
   | Validación | criterios numerados + tests + reviewer + auditores + `STATUS.md`. |

### Resultado

- **13 agentes vigentes** (antes 8): 3 designers + 3 implementers + 1 reviewer + 4 auditores + 2 utilidad.
- **10 comandos vigentes** (antes 8): 3 del ciclo del código + 4 auditorías + 3 utilidad.
- 3 plantillas de handoff en `.claude-system/templates/`.
- `AGENTS.md` raíz + `AGENTS.md.example` reusable.
- Convención `docs/specs/<feature>/` con un ejemplo curado real (`example-tickets/` reconstruido desde D37).

### Lecciones

- **Una D## puede corregir parcialmente otra D## sin invalidarla.** D20 sigue válida en su parte central (eliminación del modelo dual); D41 corrige la consecuencia errónea de retirar agentes que no dependían realmente del modelo dual.
- **Restricción "no aumentar complejidad" se respeta** haciendo explícito lo que ya era implícito (los 4 pilares ya estaban; ahora tienen tabla). Sólo se añaden 4 agentes (3 reescritos desde archive + 1 designer) y 3 comandos (transformación de uno + 2 nuevos), no decenas.
- **Plantillas cerradas son sustituibles del agente.** Si en el futuro se cambia el agente concreto (otro modelo, otro framework), el contrato sigue siendo el mismo: leer `spec.md`, producir `implementation.md`. Es la única forma de que el sistema agéntico escale más allá de un proveedor concreto.
