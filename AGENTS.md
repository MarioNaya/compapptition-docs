# AGENTS.md — Sistema multi-agente de Compapptition

> **Punto de entrada** del orquestador y de cualquier agente coding que cargue este repo. Mantén este fichero **breve** (≤ 120 líneas). El detalle profundo vive en [`docs/40-sistema-agentico/`](docs/40-sistema-agentico/).

## Empezar como orquestador

1. Lee `docs/contexto/CONTEXTO.md` del **repo de trabajo** del autor — el repo público no incluye la memoria persistente íntegra, sólo plantillas didácticas en [`.claude-system/CONTEXTO.example.md`](.claude-system/CONTEXTO.example.md) y un extracto curado en [`docs/10-memoria/anexos/extractos-session-log.md`](docs/10-memoria/anexos/extractos-session-log.md).
2. Lee este fichero para conocer el sistema agéntico.
3. Lee las **reglas globales** en [`.claude-system/rules/`](.claude-system/rules/): `golden-rule.md`, `domain-knowledge.md`, `uiux-criteria.md`.
4. Sigue los comandos granulares para tareas del ciclo de código.

## Mapa conceptual — 13 agentes en 5 grupos

```mermaid
flowchart LR
  subgraph DIS["🎨 DISEÑO<br/>in: descripción → out: spec.md"]
    SA[spring-architect]
    AA[angular-architect]
    UD[ui-designer]
  end
  subgraph IMP["🔨 IMPLEMENTACIÓN<br/>in: spec.md → out: código + implementation.md"]
    SD[spring-dev<br/>+ JUnit]
    AD[angular-dev]
    AT[angular-tester]
  end
  subgraph REV["🔍 REVISIÓN PUNTUAL<br/>post-implementación"]
    CR[code-reviewer]
  end
  subgraph AUD["⚖️ AUDITORÍA<br/>cierre de sprint, sin spec"]
    SAU[spring-auditor]
    AAU[angular-auditor]
    SEC[security-auditor]
    SECF[security-auditor-front]
  end
  subgraph MEM["💾 MEMORIA / EJECUCIÓN"]
    CM[context-manager]
    PT[postman-tester]
  end

  AD -. invoca .-> AT
  DIS --> IMP --> REV
  REV -. APTO .-> Cerrar([feature cerrada])
  REV -. REGRESAR .-> IMP
```

Los grupos no son módulos rígidos: el orquestador puede saltar de uno a otro según el comando granular invocado.

## Pipeline canónico con handoffs

```mermaid
sequenceDiagram
  autonumber
  actor U as Usuario
  participant Arc as *-architect
  participant Dev as *-dev (+ angular-tester)
  participant Rev as code-reviewer
  participant Aud as *-auditor / security-auditor*

  U->>Arc: /design-feature stack "<desc>"
  Arc->>U: HANDOFF #1 — spec.md (9 secciones)
  Note over U: revisión humana del spec
  U->>Dev: /implement-feature path-spec
  Dev->>Rev: HANDOFF #2 — implementation.md (5 secciones)
  Rev->>U: HANDOFF #3 — review.md (APTO o REGRESAR)
  alt veredicto APTO
    U-->>U: feature cerrada
  else veredicto REGRESAR
    U->>Dev: re-implementar (relee review.md)
    Dev->>Rev: implementation.md actualizado
    Rev->>U: review.md (segunda pasada)
  end
  Note over U,Aud: cierre de sprint (opcional, sin spec)
  U->>Aud: /audit-spring | /audit-angular | /audit-security | /audit-security-front
  Aud->>U: informe en docs/auditorias/
```

## Contratos de handoff (plantillas cerradas)

Las tres plantillas en [`.claude-system/templates/`](.claude-system/templates/):

- **HANDOFF #1 → `spec.md`** — 9 secciones (contexto, patrón, modelo, contrato HTTP, validaciones, criterios numerados, tests, riesgos, out of scope).
- **HANDOFF #2 → `implementation.md`** — 5 secciones (ficheros tocados, commit hash, resultado tests, criterios ✓/✗, notas).
- **HANDOFF #3 → `review.md`** — 4 secciones (veredicto APTO|REGRESAR, hallazgos por severidad, propuestas, criterios pendientes).

Trazabilidad por feature: cada feature genera una carpeta `docs/specs/<feature>/` con `spec.md → implementation.md → review.md` versionados. Si algo falla en producción, el rastro está en disco.

## Cuatro pilares de harness engineering

| Pilar | Pieza vigente |
|---|---|
| **Contexto** | `AGENTS.md` (este fichero) + `CLAUDE.md` (reglas del repo) + `.claude-system/rules/{golden-rule,domain-knowledge,uiux-criteria}.md` + plantillas en `.claude-system/templates/`. |
| **Memoria** | `docs/contexto/CONTEXTO.md` (≤ 80 líneas, estado vivo) + `docs/contexto/DECISIONES.md` (D## append-only) + `docs/logs/session-log.md` (sesión) + `docs/specs/<feature>/` (trazabilidad por feature). |
| **Herramientas** | Tools declaradas en cada `agent.md` (YAML `tools:`) + comandos granulares (`/design-feature`, `/implement-feature`, `/review-feature`, `/audit-*`, `/check-status`, `/save-context`, `/run-tests`) + plantillas como contratos. |
| **Validación** | Criterios de aceptación numerados en cada `spec.md` (sección 6) + tests obligatorios (sección 7) + `code-reviewer` post-implementación + `*-auditor` y `security-auditor*` en cierre de sprint + cifras volátiles en `STATUS.md`. |

Estos pilares no son una capa nueva — son **una lectura del sistema** que ya existe.

## Cuándo delegar y cuándo ejecutar directamente

| Situación | Camino |
|---|---|
| Editar 3 ficheros conocidos por nombre | Orquestador directo. |
| "Diseña la feature X" no trivial | `/design-feature` → architect produce spec. |
| "Implementa lo que dice este spec" | `/implement-feature` → dev. |
| "Revisa esta feature" | `/review-feature` → code-reviewer. |
| "¿Hay deuda técnica en el módulo X?" | `/audit-spring` o `/audit-angular`. |
| "¿Hay vulnerabilidades?" | `/audit-security` o `/audit-security-front`. |
| Cierra la sesión y guarda contexto | `/save-context`. |

**Heurística:** delegar lo que requiere lectura masiva o rol especializado; ejecutar directamente lo que requiere síntesis con contexto vivo.

## Reglas globales

- [`.claude-system/rules/golden-rule.md`](.claude-system/rules/golden-rule.md) — dónde se escribe código vs docs.
- [`.claude-system/rules/domain-knowledge.md`](.claude-system/rules/domain-knowledge.md) — vocabulario y enums de Compapptition.
- [`.claude-system/rules/uiux-criteria.md`](.claude-system/rules/uiux-criteria.md) — criterios visuales y de UX.

## Más detalle

- Arquitectura completa del sistema: [`docs/40-sistema-agentico/arquitectura.md`](docs/40-sistema-agentico/arquitectura.md).
- Catálogo de agentes: [`docs/40-sistema-agentico/catalogo-agentes.md`](docs/40-sistema-agentico/catalogo-agentes.md).
- Catálogo de comandos: [`docs/40-sistema-agentico/catalogo-comandos.md`](docs/40-sistema-agentico/catalogo-comandos.md).
- Memoria persistente: [`docs/40-sistema-agentico/memoria-persistente.md`](docs/40-sistema-agentico/memoria-persistente.md).
- Gobernanza D##: [`docs/40-sistema-agentico/gobernanza-decisiones.md`](docs/40-sistema-agentico/gobernanza-decisiones.md).
- Replicar el sistema en otro proyecto: [`docs/40-sistema-agentico/construir-tu-sistema.md`](docs/40-sistema-agentico/construir-tu-sistema.md).
