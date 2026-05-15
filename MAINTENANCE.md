# MAINTENANCE — Cómo regenerar este repo en una nueva release

Este fichero existe para que **el yo de dentro de seis meses** (o cualquier otra persona) pueda traer una nueva versión de Compapptition a este repositorio sin partir de cero ni recordar de memoria por qué hay nueve ficheros de manual técnico en lugar de uno.

## Principios que sostienen la estructura

1. **Una sola fuente para las cifras.** Tests, cobertura, número de entidades, endpoints… todo vive en `STATUS.md`. El resto del repo nunca cita números absolutos. Esto evita que el manual técnico envejezca sólo porque alguien añadió tres entidades.
2. **Decisiones separadas de implementaciones.** `docs/50-decisiones/decisiones.md` cuenta *qué se decidió y por qué*; los detalles de *qué se implementó* viven en `sprints.md` o `features.md`. Si una decisión se revierte, se marca en su sitio (ver entrada de D14 → revertida por D15).
3. **Manual técnico troceado.** El monolito original se rompió en nueve piezas porque ningún humano lee 800 líneas de Markdown del tirón y ningún editor diff las revisa cómodamente. Cada pieza es autocontenida y enlaza al resto.
4. **Lo histórico no se borra: se archiva.** `archive/` guarda agentes y comandos retirados, versiones tempranas del *golden-rule* y manuales legacy. El presente del repo no se ensucia, y la trazabilidad sigue ahí para quien la necesite.
5. **El sistema agéntico es entregable.** `.claude-system/` se publica como plantilla MIT reutilizable. La memoria persistente real (CONTEXTO/session-log) se sustituye por **ejemplos didácticos** (`*.example.md`) más un **extracto curado** en los anexos de la memoria.

## Checklist para sacar `v0.0.x+1`

### Antes de tocar el repo

1. **Cerrar la nueva release en los repos de código** (`compapptition/api` y `compapptition/front-web`) con tests verdes y un tag `vX.Y.Z`.
2. **Volver a auditar.** Lanzar las cuatro auditorías originales (arquitectura back/front, seguridad back/front) sobre el código nuevo y dejar los informes saneados en `docs/60-auditorias/`.
3. **Confirmar que no hay credenciales sin redactar** en los nuevos informes (mirar `JWT_SECRET=`, `DB_PASS=`, `cloudinary://`, IPs concretas, dominios de hosting). Si las hay, redactar siguiendo el patrón `<JWT_SECRET_REDACTED>` antes de copiar.

### Cambios que tocan casi siempre

- `STATUS.md` — actualizar versión, fecha, número de tests, cobertura, número de entidades / controllers / endpoints, anotaciones de hardening que hayan cambiado.
- `CHANGELOG.md` — abrir bloque `vX.Y.Z` con secciones *Añadido / Cambiado / Eliminado*.
- `README.md` — solo si la *frase de una línea* del producto ha cambiado. Habitualmente no.

### Cambios que dependen de qué pasó

- **¿Aparecieron nuevas decisiones D##?** Añadirlas a `docs/50-decisiones/decisiones.md` (línea breve) y al fichero temático que corresponda (`sprints`, `features` o `procesos`).
- **¿Se reescribió un módulo grande?** Actualizar la pieza correspondiente del manual técnico (`docs/20-manual-tecnico/0X-…`). Mantener la regla de no citar cifras: si quieres dar tamaño, enlaza a `STATUS.md`.
- **¿Hay endpoints nuevos o retirados?** Sólo `docs/20-manual-tecnico/06-endpoints.md` cambia, y `STATUS.md`. El resto del manual técnico no debería citar cantidades.
- **¿Cambió el catálogo de agentes o comandos?** Re-sincronizar `docs/40-sistema-agentico/catalogo-agentes.md` y `catalogo-comandos.md` con `.claude/` real. Si retiras un agente o comando, mueve su `.md` a `archive/agents-deprecated/` o `archive/commands-deprecated/`. No lo borres del repo.
- **¿Se cierra otro Sprint?** Anotar el cierre en `docs/50-decisiones/sprints.md` con el formato de los ya existentes.

### Memoria académica

`docs/10-memoria/memoria-tfg.md` se cierra una vez. En releases posteriores **se conserva como entregable de la versión 0.0.1**: si necesitas memoria nueva, crea `memoria-tfg-vX.Y.md` al lado, no sobrescribas la original.

### Auto-generados (Javadoc / Compodoc)

No viven en este repo. Se generan en cada release desde los repos de código mediante GitHub Actions, y se sirven en GitHub Pages. Mantén actualizado el enlace en `STATUS.md` si cambia la URL.

## Lo que **no** hay que hacer

- **No re-introduzcas paths personales** (`C:\Users\…`, rutas absolutas locales). Cualquier ejemplo de comando debe usar rutas relativas o variables (`$REPO_ROOT`).
- **No copies migrations SQL crudas** al manual técnico. La sección de despliegue describe cómo recrear el esquema con el script consolidado (`schema-prod.sql`), no la historia de cada cambio.
- **No mezcles decisión + tareas en una entrada D##.** La entrada describe *la decisión y su motivación*; las tareas Tx.x van al log de Sprint correspondiente.
- **No metas más cifras al manual técnico.** Cualquier cifra nueva sólo a `STATUS.md`.

## Si todo esto se siente excesivo

Es porque la primera vez que se publicó este repo costó dos sesiones intensivas reescribir veintitantos ficheros y coordinar saneamientos. La estructura existe precisamente para que la **siguiente** vez sólo cueste actualizar ~5 ficheros y mover dos a `archive/`. La inversión inicial protege todas las versiones futuras.
