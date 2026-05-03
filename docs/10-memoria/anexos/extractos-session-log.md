# Anexo — Extractos curados del *session log*

Selección de **siete sesiones representativas** del trabajo con Claude Code, saneadas para publicación. Pretenden dar evidencia del **proceso real**, no presentar una narrativa heroica.

> El log completo (que contiene metadatos del entorno local del autor) **no se publica**. Esta selección lo sustituye en su rol evidencial.

## Criterio de selección

De ~30 sesiones productivas registradas, se eligen aquí las que cumplen al menos uno de:

1. **Cierran una decisión `D##`** importante.
2. **Incluyen un cambio de orientación** del proyecto.
3. **Ilustran un fallo y su recuperación**, no sólo éxitos.
4. **Muestran el ritual de cierre** con `/save-context`.

## Las siete sesiones

### S005 — Adopción del prototipo + reset arquitectónico (2026-04-22)

- **Inicio:** mañana.
- **Foco:** validar el prototipo HTML generado con Claude Design como referente visual canónico; planificar el frontend desde cero con arquitectura desacoplada.
- **Resultado:** decisión **D17** registrada. Plan F0–F10 aprobado con margen del 30 % sobre 23 días disponibles. F0 (tokens base) completada en sesión.
- **Notas:** se descartan NGX-Admin y CoreUI definitivamente (D14/D15) tras D16.
- **Decisiones generadas:** D17.

### S008 — F9 ampliado: shell + dashboard + bracket + mensajería + SSE (2026-04-23)

- **Foco:** ampliar el sprint F9 de "pulido" a "rearquitectura UX + 5 features de ambición".
- **Resultado:** decisión **D18** con plan detallado; auditoría Explore previa documenta los 7 *gaps* a cerrar (navbar sin hamburger, 0 breakpoints Tailwind en templates, ausencia de notifs/mensajes/bracket, 62 % de cobertura de endpoints).
- **Notas:** alternativas descartadas explícitamente con razón ("polling vs SSE" — SSE suma 1 día y aporta valor demo).
- **Decisiones generadas:** D18, D19 (imágenes Cloudinary).

### S011 — Fin del modelo guía+real (D20, 2026-04-24)

- **Foco:** consolidar prácticas reales tras una semana de iteración directa en el real.
- **Resultado:** decisión **D20** registrada. Cinco agentes y dos comandos retirados a `archive/`. `golden-rule.md` reescrito.
- **Notas:** la decisión formaliza algo que ya era práctica de facto durante días. Coste de retraso > coste de cambio.
- **Decisiones generadas:** D20.

### S019 — Bug crítico de dashboard a jugadores (2026-05-01)

- **Foco:** investigar por qué el dashboard mostraba lista vacía a usuarios con rol JUGADOR.
- **Resultado:** se identifica que `findByUsuarioParticipante` (vía `UsuarioRolCompeticion`) no cubre el flujo `JUGADOR` (que va por `Competicion → Equipo → EquipoJugador → Jugador`). Solución: nuevo endpoint `GET /competiciones/mis-competiciones/por-rol`.
- **Decisiones generadas:** **D23**.
- **Lección:** un bug de UI puede tener raíz en el modelo de datos. La solución no es parchear el filtro frontend; es exponer un endpoint backend que respete las cuatro vías de participación.

### S022 — Auditoría dual de seguridad (2026-05-02)

- **Foco:** ejecutar auditorías paralelas con `security-auditor` (API) y `security-auditor-front` (cliente).
- **Resultado:** decisión **D27** registrada (división del audit). Salidas en `2026-05-02-seguridad.md` y `2026-05-02-seguridad-front.md`.
- **Notas:** primer hallazgo del cliente que el agente API no había visto: SF-21 (frontend manda `refreshToken` en body además de cookie). Confirma que la división aporta cobertura real.
- **Decisiones generadas:** D27, D28.

### S026 — D31 mitigación dual S-2 (2026-05-02, mismo día que S022)

- **Foco:** la auditoría dejó valores reales de `JWT_SECRET` y `DB_PASS` en informes versionados.
- **Resultado:** decisión **D31** con mitigación dual: redacción inmediata de informes (sustitución por `<…_REDACTED>`) + rotación productiva diferida al despliegue beta. Verificación con `grep` global → 0 ocurrencias residuales.
- **Notas:** ejemplo de **decisión rápida** ante un problema de seguridad. La dualidad evita invalidar sesiones de pruebas en curso.
- **Decisiones generadas:** D31.

### S027 — Sprint 6 ampliado: tests + manual técnico (2026-05-03)

- **Inicio:** mañana.
- **Foco:** dejar tests Tier 1+2+3 + suite E2E + manual técnico cerrados antes del despliegue beta.
- **Resultado:** decisión **D40** registrada. Tests verdes con threshold bloqueante. Suite E2E con 14 tests en 10 archivos (3 con skip explícito esperando helpers de seed para 0.0.2). Manual técnico generado apoyado en Javadoc + Compodoc.
- **Notas:** la sesión más larga del proyecto. Coordinación de muchas piezas en paralelo (Karma, Playwright, docker-compose, fixtures, manual técnico).
- **Decisiones generadas:** D40.

## Patrones observados

Tres patrones recurrentes que emergieron del log al releerlo:

1. **Las decisiones grandes (D##) se concentran en pocas sesiones por mes**, no en todas. Una sesión típica avanza implementación; la decisional es excepcional.
2. **El ritual `/save-context` se cumple casi siempre**. Las pocas veces que se saltó, la siguiente sesión empezó con confusión y costó ~30 min recuperar contexto.
3. **Los retrocesos** (D14→D15, D16) están escritos sin maquillaje. El proyecto ganó al no esconderlos.

## Qué se ha sometido a saneamiento

- Marcas temporales y tags internos del entorno del autor.
- Identificadores de proceso y rutas absolutas.
- Cualquier cita textual que pudiera contener nombres de terceros.

Lo que **se conserva intacto**: las decisiones, los hallazgos técnicos, los nombres de los agentes, las cifras de tests por sesión.
