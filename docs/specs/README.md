# `docs/specs/` — Trazabilidad por feature

Cada feature implementada con el ciclo agéntico canónico (designer → dev → reviewer) deja **una carpeta** aquí con tres ficheros versionados que **son los handoffs**:

```
docs/specs/<feature-kebab-case>/
├── spec.md              ← producido por architect (HANDOFF #1)
├── implementation.md    ← producido por dev (HANDOFF #2)
└── review.md            ← producido por reviewer (HANDOFF #3)
```

## Por qué versionar los handoffs

- **Trazabilidad lineal**: si algo falla en producción, lees los tres ficheros y localizas la fase exacta (diseño / código / revisión) y el agente responsable.
- **Auditoría académica**: el tribunal puede leer un spec y juzgar si la decisión de diseño fue razonable, sin tener que reconstruir intenciones a partir de un commit.
- **Retomar trabajo**: el implementer puede pausar y volver días después leyendo el `spec.md` íntegro y el `implementation.md` parcial. No hay memoria oral perdida.

## Plantillas

Las tres plantillas viven en [`.claude-system/templates/`](../../.claude-system/templates/):

- `spec.template.md` — 9 secciones obligatorias.
- `implementation.template.md` — 5 secciones (A..E).
- `review.template.md` — 4 secciones (I..IV).

## Ejemplo

[`example-tickets/`](example-tickets/) — feature **"Sistema de tickets de soporte"** (decisión D37, 2 mayo 2026). Caso real adelantado de 0.0.2 a 0.0.1, con los tres handoffs reconstruidos a partir del trabajo realizado. Sirve como referencia de qué profundidad y qué nivel de detalle esperar de cada handoff.

## En este repo público

Para no inflar el repo, se publican **uno o dos ejemplos curados** representativos. El histórico completo del autor vive en su repo de trabajo.

Cada release puede añadir uno o dos ejemplos más si la feature lo merece como pieza didáctica.

## Cómo ejecutar el ciclo

1. `/design-feature <stack> "<descripción>"` — crea `docs/specs/<feature>/spec.md`.
2. Revisión humana del spec (iterar si hace falta).
3. `/implement-feature docs/specs/<feature>/spec.md` — crea `implementation.md` + código en `<repo-codigo>/`.
4. `/review-feature docs/specs/<feature>/` — crea `review.md` con veredicto APTO|REGRESAR.
5. Si REGRESAR → vuelta a `/implement-feature` (el implementer relee `review.md`).
6. Si APTO → cierra la feature.
