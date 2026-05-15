# CHANGELOG — Compapptition Docs

Registro de cambios del repositorio de documentación. Las versiones siguen al producto: `v0.0.1` documenta la beta inicial, `v0.0.2` documentará la siguiente, etc.

## v0.0.1 — 2026-05 (release inicial)

Primera publicación. La documentación cubre la beta privada de Compapptition.

### Añadido

- `README.md` con introducción de 5 minutos y mapa de navegación.
- `STATUS.md` con cifras volátiles (versión, tests, cobertura, inventario) — único punto donde se citan números.
- `MAINTENANCE.md` con el procedimiento para regenerar el repo en futuras releases.
- `docs/00-overview/` — qué es Compapptition, arquitectura panorámica y stack.
- `docs/10-memoria/memoria-tfg.md` — memoria académica completa, con tres anexos (decisiones representativas, sesiones de trabajo curadas, resumen de auditorías).
- `docs/20-manual-tecnico/` — manual técnico troceado en 9 ficheros (arquitectura, stack, modelo, auth/RBAC, defensa en profundidad, endpoints, pruebas, despliegue, anexos).
- `docs/30-manual-usuario/` — puntero al manual público servido junto a la app.
- `docs/40-sistema-agentico/` — descripción del sistema multi-agente con el que se construyó la app: arquitectura, catálogo de agentes/comandos/reglas vigentes, memoria persistente, gobernanza de decisiones, guía de cómo construir uno equivalente.
- `docs/50-decisiones/` — decisiones de diseño separadas en cuatro vistas (decisiones de alto nivel, cierres de sprint, decisiones de producto, decisiones operativas).
- `docs/60-auditorias/` — 4 auditorías originales + 6 re-auditorías post-sprint, todas saneadas de credenciales y rutas personales.
- `docs/70-diagramas/` — diagrama ER, flujos lógicos, tokens de diseño.
- `.claude-system/` — plantilla reutilizable del sistema multi-agente, con plantillas didácticas (`*.example.md`) y los agentes/comandos/reglas vigentes saneados.
- `archive/` — material histórico no canónico (golden-rule original, agentes y comandos retirados, manuales legacy), conservado con README contextualizador en cada subcarpeta.
- `AGENTS.md` raíz como punto de entrada del orquestador con mapa conceptual del sistema agéntico (D41).
- `docs/specs/` con convención de carpeta por feature y un ejemplo curado real (`example-tickets/`) reconstruido a partir de D37, mostrando los tres handoffs del ciclo (`spec` → `implementation` → `review`).
- `.claude-system/templates/` con las tres plantillas de handoff cerrado: `spec.template.md` (architect → dev, 9 secciones), `implementation.template.md` (dev → reviewer, 5 secciones), `review.template.md` (reviewer → usuario, 4 secciones con veredicto APTO/REGRESAR).
- `docs/40-sistema-agentico/handoffs.md` — referencia rápida de los contratos cerrados.

### Cambiado

- **Sistema agéntico** (D41): rediseño para cubrir el ciclo completo de vida del código (`architect → dev → reviewer → auditor`) con harness engineering explícito (4 pilares: contexto / memoria / herramientas / validación) y handoffs como contratos cerrados.
  - Renombre: `spring-architect` y `angular-architect` (eran auditores) → `spring-auditor` y `angular-auditor`. Convención industria-estándar.
  - Nuevos `spring-architect` y `angular-architect` con rol **DESIGNER** (output: `spec.md`).
  - Recuperados como vigentes: `spring-dev`, `angular-dev`, `angular-tester` (su retirada en D20 fue un error: D20 invalida el modelo dual de repos, no la necesidad de developers especializados).
  - Comando `/plan-feature` transformado en `/design-feature`. Nuevos `/implement-feature` y `/review-feature`.
  - Resultado: **13 agentes vigentes** (antes 8) y **10 comandos vigentes** (antes 8).
- **`CLAUDE.md` raíz** simplificado para cubrir sólo reglas específicas del repo de docs; el mapa del sistema agéntico vive ahora en `AGENTS.md`.

### Eliminado (de `<repo-codigo>/api`, no de este repo)

- 6 endpoints REST sin uso (4 variantes `/simple` + 2 `/clasificaciones .../equipo/{equipoId}`) identificados por la auditoría A4 y eliminados pre-deploy con sus métodos service correspondientes y entradas Postman. Tests JUnit siguen verdes (199/199). Inventario en `docs/20-manual-tecnico/06-endpoints.md`.

### Notas de saneamiento

- Auditorías de seguridad pasadas por la decisión de redacción D31 (credenciales sustituidas por marcadores `<JWT_SECRET_REDACTED>`, `<DB_PASS_REDACTED>`, etc.).
- Rutas personales (`C:\Users\…`, `Desktop\compapptition`) eliminadas del cuerpo publicable; sólo persisten en `archive/` como evidencia del entorno de desarrollo original, donde no aportan valor de uso.
- Cifras absolutas trasladadas a `STATUS.md` para evitar que el resto del repo envejezca.

## Próximas versiones

- `v0.0.2` — actualización de inventario, capturas de la beta pública desplegada, posible adopción de un generador de sitio (MkDocs Material) si la memoria crece > 60 páginas.
