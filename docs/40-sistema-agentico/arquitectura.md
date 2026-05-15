# Arquitectura del sistema agéntico

## Vista global

```mermaid
flowchart TB
  ORQ([Orquestador<br/>Claude Code])
  ORQ -. lee al inicio .-> AG[AGENTS.md<br/>mapa del sistema]
  ORQ -. lee al inicio .-> CTX[docs/contexto/CONTEXTO.md<br/>estado vivo]
  ORQ -. respeta .-> RUL[.claude-system/rules/<br/>3 reglas globales]

  ORQ -- delega --> SUB[Subagentes 13<br/>.claude-system/agents/]
  ORQ -- ejecuta directo --> CMD[Comandos / skills 10<br/>.claude-system/commands/]

  CMD -. invocan .-> SUB
  SUB -. usan .-> TPL[.claude-system/templates/<br/>spec / implementation / review]

  SUB --> MEM[(Memoria persistente)]
  CMD --> MEM
  ORQ --> MEM

  subgraph MEM
    direction LR
    M1[CONTEXTO.md<br/>≤ 80 líneas]
    M2[DECISIONES.md<br/>D## append-only]
    M3[session-log.md<br/>por sesión]
    M4[docs/specs/&lt;feature&gt;/<br/>spec→impl→review]
  end
```

## Cuatro pilares de harness engineering

> Los cuatro pilares no son una capa nueva — son **una lectura del sistema** que ya existe.

| Pilar | Pieza vigente |
|---|---|
| **Contexto** | `AGENTS.md` (mapa del sistema) + `CLAUDE.md` (reglas del repo) + `.claude-system/rules/{golden-rule,domain-knowledge,uiux-criteria}.md` + plantillas en `.claude-system/templates/`. |
| **Memoria** | `docs/contexto/CONTEXTO.md` (≤ 80 líneas) + `docs/contexto/DECISIONES.md` (D## append-only) + `docs/logs/session-log.md` (sesión) + `docs/specs/<feature>/` (trazabilidad por feature). |
| **Herramientas** | Tools declaradas en cada `agent.md` (YAML `tools:`) + comandos granulares (`/design-feature`, `/implement-feature`, `/review-feature`, `/audit-*`, `/check-status`, `/save-context`, `/run-tests`) + plantillas como contratos. |
| **Validación** | Criterios de aceptación numerados en cada `spec.md` (sección 6) + tests obligatorios (sección 7) + `code-reviewer` post-implementación + `*-auditor` y `security-auditor*` en cierre de sprint + cifras volátiles en `STATUS.md`. |

## Pipeline canónico del código (con handoffs)

```mermaid
sequenceDiagram
  autonumber
  actor U as Usuario
  participant Arc as *-architect
  participant Dev as *-dev
  participant Tst as angular-tester
  participant Rev as code-reviewer
  participant Aud as *-auditor / security*

  U->>Arc: /design-feature stack "<desc>"
  Arc-->>U: HANDOFF #1 — spec.md (9 secciones)
  Note over U: revisión humana
  U->>Dev: /implement-feature path-spec
  opt si spec lo requiere
    Dev->>Tst: invoca para Tier 1/3
    Tst-->>Dev: specs Karma generados
  end
  Dev-->>Rev: HANDOFF #2 — implementation.md (5 secciones)
  Rev-->>U: HANDOFF #3 — review.md (APTO o REGRESAR)
  alt APTO
    U-->>U: feature cerrada
  else REGRESAR
    Rev->>Dev: review.md con hallazgos
    Dev-->>Rev: implementation.md actualizado
    Rev-->>U: review.md (segunda pasada)
  end
  Note over U,Aud: cierre de sprint (sin spec)
  U->>Aud: /audit-spring | /audit-angular | /audit-security*
  Aud-->>U: informe en docs/auditorias/
```

Detalle de los contratos cerrados: [`handoffs.md`](handoffs.md). Trazabilidad por feature: [`docs/specs/`](../specs/).

## Las cuatro piezas

### 1. Orquestador

La conversación principal con Claude Code. Es quien lee el prompt del usuario, decide qué hacer, y conserva el contexto vivo de la sesión.

**Responsabilidades:**

- Leer al inicio `AGENTS.md` (mapa) + `CONTEXTO.md` (estado).
- Aplicar las reglas globales antes de cualquier acción.
- Decidir si una tarea conviene **delegar a un subagente** (cuando es lectura masiva, auditoría o investigación) o **ejecutar directamente** (cuando es edición concreta y rápida).
- Llamar a comandos `/algo` cuando la tarea coincide con una *skill* registrada.

### 2. Subagentes (`.claude-system/agents/*.md`)

Doce agentes vigentes en cuatro fases (DISEÑO / IMPLEMENTACIÓN / REVISIÓN / AUDITORÍA), más MEMORIA/EJECUCIÓN. Catálogo completo en [`catalogo-agentes.md`](catalogo-agentes.md).

**Ventajas operativas:**

- **Aislamiento de contexto**: el agente no ve el historial completo de la conversación, sólo lo que el orquestador le pasa.
- **Permisos acotados**: por ejemplo, `security-auditor` sólo tiene `Read`, `Grep`, `Glob`, `Write` (informes), `Bash` (gitleaks) y `WebSearch`/`WebFetch`. No puede `Edit`. Por diseño es **inmodificador**.
- **Reutilización**: el mismo prompt complejo se invoca decenas de veces sin reescribirlo.
- **Especialización**: cada agente acumula instrucciones específicas a su rol.

### 3. Comandos / *skills* (`.claude-system/commands/*.md`)

Diez comandos vigentes. Catálogo completo en [`catalogo-comandos.md`](catalogo-comandos.md).

A diferencia de los agentes, los comandos **no tienen su propia ventana de contexto aislada** por defecto: ejecutan en el orquestador. Algunos invocan agentes; en ese caso heredan los beneficios de aislamiento.

### 4. Reglas globales (`.claude-system/rules/*.md`)

Tres reglas vigentes: `golden-rule.md` (dónde se escribe código), `domain-knowledge.md` (vocabulario del dominio), `uiux-criteria.md` (criterios visuales). Catálogo completo en [`catalogo-rules.md`](catalogo-rules.md).

## Cómo se decide entre orquestador, agente o comando

| Situación | Camino |
|---|---|
| Editar 3 ficheros conocidos por nombre | Orquestador directo. |
| "Diseña esta feature" no trivial | `/design-feature` → architect produce spec. |
| "Implementa lo que dice este spec" | `/implement-feature` → dev. |
| "Revisa esta feature" | `/review-feature` → code-reviewer. |
| "¿Hay deuda técnica en el módulo X?" | `/audit-spring` o `/audit-angular`. |
| "¿Hay vulnerabilidades?" | `/audit-security` o `/audit-security-front`. |
| Cierra la sesión y guarda contexto | `/save-context`. |

**Heurística que se ha consolidado:** delegar lo que requiere lectura masiva o experticia angosta; ejecutar directamente lo que requiere síntesis con contexto vivo.

## Composición concreta del repo de Compapptition

El sistema vive en `.claude/` del proyecto de trabajo. Su evolución relevante:

- **Inicio (D01..D17)** — sistema con doble repo (guía + real) y agentes específicos del modelo dual.
- **D19** — relajación del *golden-rule* original.
- **D20 (2026-04-24)** — eliminación del modelo guía+real. Cinco agentes a *deprecated* (incluidos `spring-dev`, `angular-dev`, `angular-tester`).
- **D41 (2026-05-03)** — corrección importante: `spring-dev`, `angular-dev`, `angular-tester` se **recuperan como vigentes** (su retirada fue un error: D20 invalida el modelo dual, no la necesidad de developers especializados). Renombre de `*-architect` a `*-auditor`; nuevos `*-architect` como **designers**. Plantillas de handoff cerrado y `AGENTS.md` raíz como punto de entrada.

A partir de D41, el sistema vigente queda en:

- **13 agentes** (ver [`catalogo-agentes.md`](catalogo-agentes.md)).
- **10 comandos** (ver [`catalogo-comandos.md`](catalogo-comandos.md)).
- **3 reglas** (ver [`catalogo-rules.md`](catalogo-rules.md)).

Los retirados se preservan en [`archive/`](../../archive/).

## Lo que hace este sistema funcional

Tres prácticas que se han demostrado clave:

1. **Memoria persistente al cierre**: `CONTEXTO.md` se actualiza al final de cada sesión productiva (vía `/save-context`). La siguiente sesión arranca **leyendo ese fichero primero**.
2. **Decisiones gobernadas (`D##`)**: cualquier cambio de orientación se documenta como una decisión `D##` con motivación, fecha y consecuencias. Casos como D14 (revertida por D15) son trazables. D41 corrige una decisión equivocada (la retirada errónea de los developers).
3. **Subagentes inmodificadores para auditoría + handoffs cerrados para implementación**: separar quién *audita* de quién *implementa* fuerza la honestidad. Los handoffs (`spec.md` → `implementation.md` → `review.md`) garantizan que la trazabilidad sobreviva al cierre de sesión.

Estas tres prácticas, más que el inventario de agentes en sí, son lo que hace que el sistema escale a un proyecto real durante meses.
