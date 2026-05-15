# Construir tu propio sistema agéntico

Esta página explica cómo arrancar un sistema multi-agente similar al de Compapptition, en otro proyecto, a partir de la plantilla [`.claude-system/`](../../.claude-system/) (licencia MIT).

## Pre-requisitos

- **Claude Code** instalado y configurado.
- Un proyecto en el que vayas a trabajar con sesiones largas (semanas o meses).
- Un repositorio donde vivirá la documentación y `.claude/`.

## Paso 1 — Copia la plantilla

```bash
cp -r .claude-system/ <tu-repo>/.claude/
```

La plantilla trae:

- `agents/` con 13 agentes vigentes saneados (3 designers + 3 implementers + 1 reviewer + 4 auditores + 2 utilidad).
- `commands/` con 10 comandos (3 del ciclo de código + 4 auditorías + 3 utilidad).
- `skills/` con la versión *skill* de cada comando.
- `rules/` con las 3 reglas globales (necesitarás reescribir `domain-knowledge.md` para tu dominio).
- `templates/` con las 3 plantillas de handoff (`spec.template.md`, `implementation.template.md`, `review.template.md`).
- `AGENTS.md.example` — punto de entrada del orquestador, mapa del sistema.
- `CLAUDE.md.example` — reglas específicas del repo.
- `CONTEXTO.example.md` y `session-log.example.md` — plantillas de memoria persistente.

## Paso 2 — Adapta `AGENTS.md` y `CLAUDE.md`

**`AGENTS.md.example` → `AGENTS.md`** (raíz de tu repo). Es el **punto de entrada** del orquestador con el mapa del sistema. Adapta:

- Lista de agentes vigentes (puedes recortar los que no uses).
- Pipeline canónico para tu stack.
- Mapa de los 4 pilares.

**`CLAUDE.md.example` → `CLAUDE.md`** (raíz). Reglas específicas del repo:

- Qué se puede editar y qué no.
- Verificaciones antes del commit.
- Convenciones de tu proyecto que Claude no infiere de los ficheros.

`AGENTS.md` y `CLAUDE.md` son los dos primeros ficheros que Claude lee al abrir el proyecto. **Junto** dan todo el contexto. Mantén los dos por debajo de 120 líneas cada uno.

## Paso 3 — Reescribe `domain-knowledge.md`

Es **la regla más específica**. La de Compapptition habla de competiciones, equipos, RBAC. La tuya hablará de tu dominio.

Recomendación: empieza vacía. Cada vez que Claude renombre algo a su gusto y te toque corregirlo, añade una entrada a `domain-knowledge.md`. En tres semanas tendrás un documento útil sin esfuerzo deliberado.

## Paso 4 — Inicializa la memoria persistente

Crea (en un sitio versionado de tu repo, por ejemplo `docs/contexto/`):

- `CONTEXTO.md` partiendo de `CONTEXTO.example.md`. Rellena: fase del proyecto, próximo paso, stack en cuatro líneas.
- `DECISIONES.md` con una primera entrada D01 que sea: *"Adopción del sistema agéntico de Compapptition como base"*.
- `session-log.md` con la primera entrada de hoy.

## Paso 5 — Arranca un comando útil

Asegúrate de que `/save-context` y `/check-status` funcionan en tu repo:

- `/save-context` debe poder reescribir `CONTEXTO.md` y añadir a `DECISIONES.md` cuando le pasas decisiones.
- `/check-status` debe poder leer tu repo y reportar estado básico.

Estos dos son los pilares operativos: si funcionan, el resto cae por su peso.

## Paso 6 — Decide qué agentes mantener

No todos los proyectos necesitan los 13. Recomendación inicial:

- **Mantén siempre**: `code-reviewer`, `context-manager`, al menos un dúo `*-architect` (designer) + `*-dev` (implementer) del lenguaje principal.
- **Mantén el ciclo del código**: si quieres usar `/design-feature → /implement-feature → /review-feature`, necesitas `architect`, `dev` y `reviewer` para el stack que uses. Sin uno de los tres, el pipeline cojea.
- **Añade auditores según stack**: `spring-auditor`/`angular-auditor` si quieres `/audit-spring`/`/audit-angular`. Si haces algo distinto, **escribe un agente equivalente** copiando el patrón de prompt.
- **Añade si toca seguridad**: `security-auditor` y `security-auditor-front` si manejas datos sensibles.
- **Añade si tienes diseño propio**: `ui-designer` con tus tokens.
- **Quita los que no usarías**: dejar agentes inertes en `.claude/agents/` ensucia el catálogo.

## Paso 7 — Establece el ritual de cierre

El **ritual** es lo que evita que el sistema se degrade:

- Al final de cada sesión productiva, ejecutas `/save-context`.
- Si tomaste una decisión arquitectónica, le pasas `D##: <descripción>` para que la registre.
- Ocasionalmente, abres `DECISIONES.md` y añades manualmente la **motivación detallada** de una D## importante.

Este ritual cuesta < 2 minutos por sesión. La diferencia entre hacerlo y no hacerlo es la diferencia entre un sistema agéntico que **aguanta seis meses** y uno que se desfonda en dos.

## Paso 8 — Publica tus auditorías

`security-auditor` y los architects escriben informes a `docs/auditorias/`. Esos informes son **evidencia** de que tu proceso funciona. Mantenerlos versionados te permite (a) ver evolución temporal del proyecto, (b) presentar el sistema agéntico como entregable propio en un TFG/presentación/portfolio.

## Errores comunes

| Error | Síntoma | Cómo prevenirlo |
|---|---|---|
| Memoria sobre-detallada | `CONTEXTO.md` con 200 líneas. | Disciplina del ≤ 80. Si crece, sintetizar. |
| Falsas D## | Cada cambio de variable es D##. | Filtro: ¿cambia patrón / convención / arquitectura? Si no, no es D##. |
| Agentes que se usan dos veces | `/agents` lleno de agentes inertes. | Revisión cada release: si no se usó, archive. |
| Reglas que crecen sin límite | `golden-rule.md` con 500 líneas. | Cualquier patrón general va al manual técnico, no a la regla. |
| Saltarse el cierre | `session-log.md` con entradas abiertas de hace una semana. | Hacer `/save-context` una constante; preferible "save-context vacío" antes que nada. |

## Cuándo este patrón **no** es para ti

- Proyecto de un día. No compensa la inversión inicial.
- Trabajas con otro programador en el mismo agente. La memoria persistente asume **un único orquestador**; con varios humanos en paralelo aparecen conflictos de merge en `CONTEXTO.md`.
- Tu dominio es tan generalista que las reglas globales no aportan ("hazme un blog en Next.js").

## Lecturas recomendadas

- [`arquitectura.md`](arquitectura.md) — la pieza completa del sistema.
- [`gobernanza-decisiones.md`](gobernanza-decisiones.md) — el proceso D## en detalle, con ejemplos reales (D14 → D15).
- [`memoria-persistente.md`](memoria-persistente.md) — cómo funciona `CONTEXTO.md` + `DECISIONES.md` + `session-log.md`.
