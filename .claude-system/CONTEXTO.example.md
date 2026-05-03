# Contexto Activo — <Nombre del proyecto>

## Última actualización: <YYYY-MM-DD>

## Fase actual

**Fase X — descripción corta**. Una a dos frases sobre dónde está el proyecto y qué se está haciendo ahora.

## Trabajo en curso (cierre de jornada)

**S### <NombreSesión>** — en una a tres líneas: qué se hizo hoy, decisiones generadas, *blockers*.

- Línea de detalle 1.
- Línea de detalle 2.
- Línea de detalle 3.

## Pendiente inmediato (para el usuario)

1. **Acción concreta 1** — qué hacer y por qué (≤ 2 líneas).
2. **Acción concreta 2** — qué hacer y por qué.
3. **Acción concreta 3** — opcional, sólo si es realmente lo siguiente.

## Contexto técnico relevante

- **Stack:** <una línea>.
- **Tests:** <ratio o nota de qué se está probando ahora>.
- **Build:** <success / pending / blocker>.
- **Decisiones bloqueantes pendientes:** <ninguna o lista>.

## Decisiones recientes (últimas 5)

- **D## (YYYY-MM-DD):** <título corto>. <una frase con la razón>.
- …

## Punteros clave

- **Plan vigente:** `docs/planes/<plan>.md`.
- **Decisiones:** `docs/contexto/DECISIONES.md` (D## última).
- **Manual técnico:** `docs/manuales/<manual>.md`.
- **Auditorías:** `docs/auditorias/`.

---

> **Reglas duras**:
> 1. Este fichero **no debe superar las 80 líneas**. Si crece, sintetizar.
> 2. Si el lector humano no entiende el proyecto en 60 segundos leyéndolo, está mal escrito.
> 3. Las cifras volátiles (tests, cobertura) van en otro fichero (`STATUS.md`), no aquí.
