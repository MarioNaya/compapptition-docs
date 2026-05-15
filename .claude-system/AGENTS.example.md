# AGENTS.md — Sistema multi-agente de `<tu proyecto>`

> Plantilla genérica del `AGENTS.md` raíz. Cópiala a la raíz de tu repo y adáptala. Mantén ≤ 120 líneas.

## Empezar como orquestador

1. Lee `docs/contexto/CONTEXTO.md` — estado actual del proyecto (≤ 80 líneas).
2. Lee este fichero para conocer el sistema agéntico.
3. Lee las reglas globales en `.claude/rules/`.
4. Sigue los comandos granulares para tareas del ciclo de código.

## Mapa conceptual

Lista de agentes vigentes agrupados por fase:

```
DISEÑO (input: descripción → output: spec.md)
  <stack>-architect       designer

IMPLEMENTACIÓN (input: spec.md → output: código + implementation.md)
  <stack>-dev             implementer
  <stack>-tester          generador de specs (si aplica)

REVISIÓN PUNTUAL (post-implementación)
  code-reviewer

AUDITORÍA (cierre de sprint, sin spec)
  <stack>-auditor
  security-auditor*

MEMORIA
  context-manager
```

## Pipeline canónico

```
[descripción] → /design-feature → architect → spec.md
              → /implement-feature → dev → implementation.md
              → /review-feature → reviewer → review.md (APTO|REGRESAR)
              → [opcional, cierre de sprint] /audit-* → auditor → informe
```

## Contratos de handoff

Tres plantillas cerradas en `.claude/templates/`:

- `spec.template.md` — handoff architect → dev (9 secciones).
- `implementation.template.md` — handoff dev → reviewer (5 secciones).
- `review.template.md` — handoff reviewer → usuario (4 secciones).

Trazabilidad: cada feature en `docs/specs/<feature>/` con los tres ficheros versionados.

## Cuatro pilares

| Pilar | Pieza |
|---|---|
| Contexto | AGENTS.md + CLAUDE.md + reglas globales + plantillas. |
| Memoria | CONTEXTO.md + DECISIONES.md + session-log.md + docs/specs/<feature>/. |
| Herramientas | Tools en cada agent.md + comandos granulares + plantillas. |
| Validación | Criterios en spec + tests + reviewer + auditores + STATUS.md. |

## Cuándo delegar y cuándo ejecutar

- Editar pocos ficheros conocidos → orquestador directo.
- Diseñar / implementar / revisar / auditar → comandos granulares.
- Cerrar sesión → `/save-context`.

## Reglas globales

- `.claude/rules/golden-rule.md` — dónde se escribe.
- `.claude/rules/domain-knowledge.md` — vocabulario del dominio.
- `.claude/rules/uiux-criteria.md` — UX/UI (si aplica).

## Más detalle

- Arquitectura: `docs/40-sistema-agentico/arquitectura.md`.
- Catálogos: `docs/40-sistema-agentico/catalogo-{agentes,comandos,rules}.md`.
- Memoria persistente: `docs/40-sistema-agentico/memoria-persistente.md`.
- Gobernanza D##: `docs/40-sistema-agentico/gobernanza-decisiones.md`.
