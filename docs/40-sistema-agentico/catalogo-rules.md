# Catálogo de reglas globales

Las reglas globales viven en `.claude/rules/*.md` y se cargan al inicio de cada sesión a través de la cabecera de `CLAUDE.md`. Son **lo primero** que Claude lee, por encima del prompt del usuario.

> Las reglas retiradas (`backend-patterns.md`, `frontend-patterns.md`) están en [`archive/rules-deprecated/`](../../archive/rules-deprecated/). Se descontinuaron al consolidar el patrón en el manual técnico, donde es más fácil de mantener actualizado.

## Las tres reglas vigentes

### 1. `golden-rule.md` — dónde se escribe código

Define **el modelo de repositorio actual**. En 0.0.1 dice esencialmente:

- Código fuente de backend → único sitio: `compapptition/api`.
- Código fuente de frontend → único sitio: `compapptition/front-web`.
- Documentación, planes, agentes, contexto → `proyecto-tfg/` (proyecto guía, sólo docs).

La regla protege de un caso real que ocurrió en la historia del proyecto: hubo un período (D01..D17) en el que existían **dos copias** del código — una "guía" donde Claude practicaba y una "real" donde se desplegaba. Eso generó inconsistencias y llevó a D14, una decisión que **se revertió en D15**, hasta que en D20 se consolidó al modelo actual.

La evolución completa D01 → D19 → D20 está documentada en [`archive/golden-rule-evolucion.md`](../../archive/golden-rule-evolucion.md).

### 2. `domain-knowledge.md` — vocabulario del dominio

Define **cómo se llaman las cosas en este proyecto** para que Claude no introduzca renombres espontáneos:

- `escudoUrl` (no `escudo`, no `imagenUrl`, no `escudoBytes`). Decisión D19: las imágenes son `String` con la URL Cloudinary, **no** bytes en BD.
- `Visibilidad` enum: `PUBLICA` y `PRIVADA` (no `GESTIONADO` y `ESTANDAR`, anterior). Decisión D22.
- `RolCompeticion` enum: `ADMIN_COMPETICION`, `ARBITRO`, `MANAGER_EQUIPO`, `JUGADOR`, `INVITADO`.
- `EstadoEvento` enum: `PROGRAMADO`, `EN_CURSO`, `FINALIZADO`, `APLAZADO`.
- `Notificacion` lleva `tipo` (string corto) + `payload` (JSON). No es polimórfica vía herencia.
- Conversación 1-a-1 (no grupos en 0.0.1).
- Convención DTO: `XxxSimpleDTO` (listados) y `XxxDetalleDTO` (vistas).

Sin esta regla, Claude tiende a "mejorar" nombres a su gusto en cada sesión, lo que rompe consistencia con el código existente.

### 3. `uiux-criteria.md` — criterios de UX/UI

Define **cómo deben verse y comportarse las pantallas**:

- Paleta principal: naranja vivo `#ff7a1a`, gradientes y fondos radiales especificados.
- Tipografía: jerarquía clara, alturas de línea legibles.
- Espaciado: tokens consistentes, no valores mágicos.
- Estados: hover, active, focus visibles; *focus ring* no oculto.
- Errores: nunca toast aislado para errores críticos; siempre con contexto en el formulario.
- Empty states: mensaje + icono + CTA, no pantalla vacía.
- Accesibilidad mínima: contraste WCAG AA, navegable por teclado, labels asociados a inputs.
- Motion: transiciones suaves pero cortas (≤ 200 ms); sin animaciones largas que distraigan.

Detalle del catálogo de tokens en [`docs/70-diagramas/tokens-referencia.md`](../70-diagramas/tokens-referencia.md).

## Por qué tres reglas y no más

Una regla más que se quiso añadir en su día fue `backend-patterns.md` (recetas concretas de cómo escribir un controlador, un servicio, un mapper). Se descartó como regla viva porque:

1. Esos patrones **viven mejor en el manual técnico** ([`docs/20-manual-tecnico/`](../20-manual-tecnico/)), donde se mantienen sincronizados con el código real.
2. Como regla cargada en cada sesión, eran ruido innecesario: Claude ya conoce los patrones de Spring Boot y Angular; sólo necesita las **decisiones específicas** del proyecto.

Por eso quedaron en `archive/rules-deprecated/` y la regla `domain-knowledge.md` se concentró únicamente en **lo que es específico del dominio Compapptition**, no en lo que es estándar del framework.

## Cuándo añadir una nueva regla

Una nueva regla se añade cuando:

1. Hay un caso real en el que Claude ha hecho algo que no debía hacer **y** no se puede prevenir leyendo el código.
2. La explicación es generalizable: cubre un patrón, no un caso aislado.
3. Cabe en menos de una página. Si necesita más, va al manual técnico.

Si no cumple los tres, la regla se queda sin escribir y la prevención cae en el code review humano o en un test.
