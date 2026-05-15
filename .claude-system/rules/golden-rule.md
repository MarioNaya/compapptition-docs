# Golden rule — Repositorio único de trabajo

> **Regla operativa principal del sistema agéntico**. Define dónde se escribe cada tipo de cosa. Versión vigente desde D20 (24 abril 2026) en el proyecto Compapptition.
>
> **Histórico:** Esta regla ha tenido tres versiones (origen → relajación → actual). El recorrido completo está documentado en [`archive/golden-rule-evolucion.md`](../../archive/golden-rule-evolucion.md).

## Dónde se escribe cada cosa

| Recurso | Ruta orientativa | Código fuente | Documentación | Sistema agéntico |
|---|---|:-:|:-:|:-:|
| **Repo de código backend** | `<repo-codigo>/api/` | ✓ | — | — |
| **Repo de código frontend** | `<repo-codigo>/front-web/` | ✓ | — | — |
| **Repo de docs y contexto** | `<repo-docs>/` | ✗ | ✓ (`docs/`) | ✓ (`.claude/`) |

**Todo código nuevo va al repo de código.** El repo de docs no recibe código fuente; sólo documentación, decisiones, planes y configuración del sistema agéntico.

## Qué vive en cada sitio

### Repo(s) de código

- Lógica de aplicación, tests, configuración del *runner*.
- `pom.xml`, `package.json`, `build.gradle`, etc.
- Pipeline de CI específico de la build.

### Repo de docs

- `docs/contexto/CONTEXTO.md` — estado actual de sesión (≤ 80 líneas).
- `docs/contexto/DECISIONES.md` — historial D## (append-only).
- `docs/planes/` — hojas de ruta, *backlogs*, plans transicionales.
- `docs/logs/session-log.md` — log granular por sesión.
- `docs/manuales/` — manuales técnicos del proyecto.
- `docs/auditorias/` — informes de auditores agénticos.
- `.claude/` — agentes, comandos, *skills*, reglas.
- `CLAUDE.md` (raíz) — cabecera de entrada para Claude.

## Regla práctica para Claude

1. Si el usuario pide implementar feature, *fix* o cambio de UI/UX → **escribir en el repo de código**.
2. Si el usuario pide actualizar contexto, decisiones, planes o agentes → **escribir en el repo de docs**.
3. Si el usuario pide leer código → leer del **repo de código**, no de copias antiguas en otro sitio.

## Cuando esta regla no aplica

Si tu proyecto tiene un único repositorio (código + docs juntos), simplifica la tabla a una sola fila: todo va al mismo sitio. La regla sigue valiendo conceptualmente: **separa código de docs en directorios** aunque vivan en el mismo repo.

## Excepciones permitidas

- *Snippets* de configuración o ejemplos en docs (`docs/manuales/`) están bien, son ilustración, no código ejecutado.
- Plantillas (`*.example.md`, `*.example.json`) en `.claude-system/` son artefactos del sistema agéntico, no código de aplicación.
