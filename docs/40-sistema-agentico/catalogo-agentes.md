# Catálogo de agentes vigentes

> Los agentes deprecated (`guide-reader`, `real-checker`) están en [`archive/agents-deprecated/`](../../archive/agents-deprecated/) con la razón de su retirada (D20). Decisión D41 (2026-05-03) **recuperó** `spring-dev`, `angular-dev` y `angular-tester`, que habían sido archivados por error.

## Los doce agentes vigentes en 0.0.1

Agrupados por **fase del ciclo de vida del código**:

### DISEÑO — input: descripción → output: `spec.md`

| Agente | Modifica código | Cuándo invocar | Output |
|---|:-:|---|---|
| [`spring-architect`](#spring-architect) | ❌ | Diseñar feature backend antes de implementar (`/design-feature spring`). | `docs/specs/<feature>/spec.md` |
| [`angular-architect`](#angular-architect) | ❌ | Diseñar feature frontend antes de implementar (`/design-feature angular`). | `docs/specs/<feature>/spec.md` |
| [`ui-designer`](#ui-designer) | ✏️ (sólo SCSS/templates de UI) | Aplicar/actualizar el design system propio en una página o componente. | Código SCSS/HTML modificado |

### IMPLEMENTACIÓN — input: `spec.md` → output: código + `implementation.md`

| Agente | Modifica código | Cuándo invocar | Output |
|---|:-:|---|---|
| [`spring-dev`](#spring-dev) | ✓ (sólo `<repo-codigo>/api`) | Implementar feature backend a partir de spec (`/implement-feature`). Escribe JUnit en una pasada. | Código + `implementation.md` |
| [`angular-dev`](#angular-dev) | ✓ (sólo `<repo-codigo>/front-web`) | Implementar feature frontend a partir de spec. Delega tests a `angular-tester` cuando aplica. | Código + `implementation.md` |
| [`angular-tester`](#angular-tester) | ✓ (sólo specs Karma) | Generar tests Tier 1 + Tier 3 cuando `angular-dev` lo invoca. | `*.spec.ts` con coverage threshold respetado |

### REVISIÓN PUNTUAL — input: `spec.md` + `implementation.md` → output: `review.md`

| Agente | Modifica código | Cuándo invocar | Output |
|---|:-:|---|---|
| [`code-reviewer`](#code-reviewer) | ❌ | Revisar una feature concreta tras implementación (`/review-feature`). | `docs/specs/<feature>/review.md` con veredicto APTO/REGRESAR |

### AUDITORÍA — input: repo o área amplia → output: informe en `docs/auditorias/`

| Agente | Modifica código | Cuándo invocar | Output |
|---|:-:|---|---|
| [`spring-auditor`](#spring-auditor) | ❌ | Auditoría de arquitectura backend YA implementada (`/audit-spring`). | Informe en `docs/auditorias/` |
| [`angular-auditor`](#angular-auditor) | ❌ | Auditoría de arquitectura frontend YA implementada (`/audit-angular`). | Informe |
| [`security-auditor`](#security-auditor) | ❌ | OWASP backend (`/audit-security`). | Informe |
| [`security-auditor-front`](#security-auditor-front) | ❌ | OWASP frontend (`/audit-security-front`). | Informe |

### MEMORIA / EJECUCIÓN

| Agente | Modifica código | Cuándo invocar | Output |
|---|:-:|---|---|
| [`context-manager`](#context-manager) | ✏️ (sólo `docs/contexto/`) | Cierre de sesión productiva (`/save-context`). | `CONTEXTO.md` + (opcional) entrada `D##` |
| [`postman-tester`](#postman-tester) | ❌ (lectura + Newman) | Ejecutar la colección Postman (`/run-tests`). | Resumen de pase/fallo |

## Detalle por agente

### spring-architect

**Rol:** designer senior de Spring Boot / Java 21. Su trabajo es producir el `spec.md` de una feature **antes** de que `spring-dev` la implemente. Es un contrato cerrado: si lo hace bien, el implementer no necesita hacer preguntas.

**Tools:** `Read, Grep, Glob, Bash, WebFetch, WebSearch, Write` (sólo para escribir el spec).

**Cuándo usarlo:** comando `/design-feature spring "<descripción>"`.

**Output canónico:** `docs/specs/<feature>/spec.md` con 9 secciones obligatorias (contexto, patrón, modelo, contrato HTTP, validaciones, criterios de aceptación numerados, tests, riesgos, out of scope).

### angular-architect

**Rol:** designer senior de Angular 21+ zoneless + signals. Mismo patrón que `spring-architect` pero para frontend.

**Cuándo usarlo:** `/design-feature angular "<descripción>"`.

**Output canónico:** `docs/specs/<feature>/spec.md`.

### ui-designer

**Rol:** especialista en el *design system* propio (paleta naranja `#ff7a1a`, tokens, gradientes).

**Modifica:** SCSS/templates de UI. No toca lógica de aplicación.

**Cuándo usarlo:** al renderizar una nueva página, para alinearla con el sistema visual sin reinventar primitivas.

### spring-dev

**Rol:** implementer senior de Spring Boot. Consume `spec.md` y produce código + tests JUnit + `implementation.md`.

**Tools:** `Read, Write, Edit, Grep, Glob, Bash`.

**Cuándo usarlo:** comando `/implement-feature docs/specs/<feature>/spec.md` (cuando el spec es para backend).

**Output canónico:** código en `<repo-codigo>/api/` + `docs/specs/<feature>/implementation.md`.

**Notable:** escribe los tests JUnit como parte del oficio. No se delega a un tester separado.

### angular-dev

**Rol:** implementer senior de Angular. Consume `spec.md` y produce código + tests Tier 2 + `implementation.md`. Delega Tier 1/Tier 3 a `angular-tester` cuando el spec lo requiere.

**Tools:** `Read, Write, Edit, Grep, Glob, Bash`.

**Cuándo usarlo:** `/implement-feature` con spec frontend.

**Output canónico:** código en `<repo-codigo>/front-web/` + `implementation.md`.

### angular-tester

**Rol:** generador de specs Karma + Jasmine para Tier 1 (stateful + utils + computed signals) y Tier 3 (componentes con muchas ramas). Invocado por `angular-dev` o por el orquestador directamente cuando hace falta cobertura adicional.

**Tools:** `Bash, Read, Write, Edit, Grep, Glob`.

**Cuándo usarlo:** dentro de `/implement-feature` (vía `angular-dev`) cuando el spec señala tests que merecen un especialista.

### code-reviewer

**Rol:** revisor de calidad transversal en el ciclo del código. Lee `spec.md` + `implementation.md` y verifica que cada criterio de aceptación está cubierto y respaldado por código real. Emite veredicto APTO o REGRESAR.

**Tools:** `Read, Grep, Glob`.

**Cuándo usarlo:** comando `/review-feature docs/specs/<feature>/`.

**Output canónico:** `docs/specs/<feature>/review.md`.

### spring-auditor

**Rol:** auditor senior de Spring Boot. Audita código YA implementado (no diseña). Genera informe con severidades y propuestas de refactor en `docs/auditorias/`.

**Distinción crítica:** **`spring-architect`** diseña ANTES; **`spring-auditor`** audita DESPUÉS. Convención industria-estándar (D-J/D41).

**Cuándo usarlo:** `/audit-spring`.

### angular-auditor

**Rol:** equivalente al `spring-auditor` para frontend Angular.

**Cuándo usarlo:** `/audit-angular`.

### security-auditor

**Rol:** *red-team* del backend. OWASP Top 10, JWT, IDOR, exposición de DTOs, secret leaks, configuración insegura.

**Cuándo usarlo:** `/audit-security`.

### security-auditor-front

**Rol:** equivalente *red-team* para frontend. Bypass de guards, leaks en interceptors, XSS, *open redirects*, fugas en bundle, *token storage hygiene*, deps npm con CVE.

**Cuándo usarlo:** `/audit-security-front`.

### context-manager

**Rol:** mantiene la memoria persistente del proyecto. Modifica únicamente `docs/contexto/CONTEXTO.md` y `docs/contexto/DECISIONES.md`.

**Cuándo usarlo:** comando `/save-context`.

### postman-tester

**Rol:** ejecutor de Newman/Postman.

**Cuándo usarlo:** `/run-tests`.

## Cómo se invoca un agente

Desde el orquestador, con la herramienta `Agent` y `subagent_type`:

```
Agent(
  description: "Diseñar tickets de soporte",
  subagent_type: "spring-architect",
  prompt: "Diseña la feature 'sistema de tickets'. Stack: spring. ..."
)
```

El agente arranca con su prompt de sistema (definido en su `.md` en `.claude-system/agents/`) + el prompt concreto que envía el orquestador.

## Convención de informes (auditores)

Todos los auditores escriben en `docs/auditorias/` siguiendo el patrón de nombre:

```
YYYY-MM-DD-<area>[-<sufijo>].md
```

Cada informe abre con un **resumen ejecutivo** (3–5 líneas con veredicto 🟢/🟡/🔴) y enumera hallazgos por severidad. El orquestador usa esos veredictos para decidir si se cierra el sprint o se requiere otra ronda.

## Convención de handoffs (ciclo del código)

Los outputs de architect/dev/reviewer viven en `docs/specs/<feature>/` siguiendo plantillas cerradas en `.claude-system/templates/`. Detalle en [`handoffs.md`](handoffs.md).
