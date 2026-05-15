# `.claude-system/` — Plantilla reutilizable de sistema agéntico

Esta carpeta contiene una **versión saneada y publicable** del sistema multi-agente con el que se construyó Compapptition. Está pensada para ser **clonada en otro proyecto** y servir de punto de partida para tu propio sistema.

**Licencia:** MIT (más permisiva que la del resto del repo, que es CC BY 4.0).

## Cómo usar

```bash
# en la raíz de tu proyecto:
cp -r path/to/compapptition-docs/.claude-system/ .claude/
```

Después:

1. Renombra `CLAUDE.md.example` → `CLAUDE.md` (en la raíz de tu repo) y adáptalo a tu proyecto.
2. Copia `CONTEXTO.example.md` → `docs/contexto/CONTEXTO.md` y rellénalo.
3. Crea `docs/contexto/DECISIONES.md` vacío con cabecera "D01 — Adopción del sistema agéntico de Compapptition como base".
4. Copia `session-log.example.md` → `docs/logs/session-log.md` y abre tu primera entrada.
5. Reescribe `rules/domain-knowledge.md` con el vocabulario de tu dominio (la versión actual está adaptada a Compapptition).
6. Decide qué agentes y comandos vas a usar y borra los que no necesites de `agents/` y `commands/`.

## Qué incluye

- `agents/` — los 13 agentes vigentes del sistema en 0.0.1, saneados (sin paths personales). Ver [`docs/40-sistema-agentico/catalogo-agentes.md`](../docs/40-sistema-agentico/catalogo-agentes.md).
- `commands/` — los 10 comandos vigentes. Ver [`docs/40-sistema-agentico/catalogo-comandos.md`](../docs/40-sistema-agentico/catalogo-comandos.md).
- `skills/` — equivalente *skill* de cada comando.
- `rules/` — las 3 reglas globales (`golden-rule`, `domain-knowledge`, `uiux-criteria`).
- `CLAUDE.md.example` — plantilla de cabecera del proyecto.
- `CONTEXTO.example.md` — plantilla de memoria persistente "viva".
- `session-log.example.md` — plantilla de log granular por sesión.

## Lo que **no** incluye

- Memoria persistente real (`CONTEXTO.md` y `session-log.md` reales del proyecto Compapptition). Sólo plantillas didácticas.
- `settings.local.json` — tokens locales y rutas concretas, irrepetibles.
- Agentes y comandos retirados — esos están en [`../archive/`](../archive/) con su razón.

## Manual completo

La forma de operar este sistema (delegación entre orquestador y agentes, gobernanza de decisiones D##, rituales de cierre con `/save-context`) está documentada en:

- [`../docs/40-sistema-agentico/arquitectura.md`](../docs/40-sistema-agentico/arquitectura.md) — visión global.
- [`../docs/40-sistema-agentico/memoria-persistente.md`](../docs/40-sistema-agentico/memoria-persistente.md) — el patrón `CONTEXTO.md` + `DECISIONES.md` + `session-log.md`.
- [`../docs/40-sistema-agentico/gobernanza-decisiones.md`](../docs/40-sistema-agentico/gobernanza-decisiones.md) — proceso `D##` con ejemplos reales.
- [`../docs/40-sistema-agentico/construir-tu-sistema.md`](../docs/40-sistema-agentico/construir-tu-sistema.md) — guía paso a paso para arrancar el tuyo.

## Filosofía en una frase

Un sistema agéntico **no son los agentes**: son los agentes + las reglas + la memoria persistente + el ritual de cierre. Sin las cuatro piezas, lo que tienes es un asistente con menús, no un compañero de proyecto.
