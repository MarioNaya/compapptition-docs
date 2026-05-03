# Agentes retirados

Dos agentes del sistema multi-agente original que dejaron de tener sentido tras **D20 (24 abril 2026)**, cuando se eliminó el modelo guía + real.

| Agente | Por qué se retiró | Reemplazo |
|---|---|---|
| `guide-reader.md` | Leía la guía como única fuente. | El orquestador lee el repo real con `Read`/`Grep`/`Glob`. |
| `real-checker.md` | Comparaba guía vs real. | Tras D20 no hay nada que comparar; si se necesita auditar el real, se usan `code-reviewer` o los `*-auditor`. |

## Tres agentes que **volvieron** como vigentes

`spring-dev`, `angular-dev` y `angular-tester` también estuvieron en este directorio durante un tiempo (entre D20 y D41), pero fue un **error de interpretación** de D20: la decisión invalidaba el modelo dual de repos, no la necesidad de developers especializados.

**D41 (2026-05-03)** los recupera como vigentes en `.claude-system/agents/`, reescritos sin referencias al modelo dual ni a `/adapt-to-real`. Detalle del episodio en [`docs/50-decisiones/procesos.md`](../../docs/50-decisiones/procesos.md).

## Qué pasó con sus prompts

Los `.md` originales de `guide-reader` y `real-checker`, con sus prompts y herramientas declaradas, están en esta carpeta tal cual estaban en el momento de retirada. Si quieres replicar el patrón en otro contexto donde tengas dos repos (guía + producción), pueden servirte de plantilla.

## Cómo se cuenta el episodio

La cronología completa está en [`docs/50-decisiones/procesos.md`](../../docs/50-decisiones/procesos.md):

- **D20 — Fin de la sincronización guía ↔ real** (2026-04-24).
- **D41 — Rediseño del sistema agéntico** (2026-05-03), con la corrección del error parcial de D20.

Y en [`docs/40-sistema-agentico/gobernanza-decisiones.md`](../../docs/40-sistema-agentico/gobernanza-decisiones.md).
