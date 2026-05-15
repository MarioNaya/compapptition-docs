# Anexo — Extractos curados de decisiones

Selección de **diez decisiones representativas** del proyecto, con su rationale completo. Sirven como evidencia académica de cómo se gobernó la arquitectura.

> Para la lista completa, ver [`docs/50-decisiones/decisiones.md`](../../50-decisiones/decisiones.md).

## Criterio de selección

De las 39 decisiones registradas (D01..D40 con un hueco intencional en D39), se extraen aquí las que cumplen al menos uno de:

1. **Marcaron un cambio de rumbo significativo** del proyecto.
2. **Ilustran el proceso de corrección** (decisión revertida o sustituida).
3. **Documentan una elección técnica con alternativas reales evaluadas.**
4. **Conectan con un Sprint completo** posterior.

## Las diez decisiones

### D14 → D15 → D16 — La trilogía de plantillas (Mar 2026)

**Por qué se incluye:** ilustra el **proceso de reversión** mejor que ninguna otra entrada.

- **D14 (8 mar)** — Adoptar NGX-Admin como plantilla base. Razón: reutilizar layouts admin probados.
- **D15 (8 mar, mismo día)** — Sustituir NGX-Admin por **CoreUI** (Angular 21.2.1). Razón: NGX-Admin sólo soporta Angular 15, incompatible con signals/standalone.
- **D16 (31 mar)** — **Descartar el frontend completo** y rehacerlo desde cero con arquitectura desacoplada. Razón: auditoría detectó *god components*, servicios duplicados con firmas contradictorias, `as any` en código de permisos, y solo cinco *shared components* para 30 páginas.

**Lección:** una **plantilla heredada** que no encaja con tu *stack* es coste oculto que aparenta acelerar. El reset documentado en D16 es preferible al *refactor forever*. Detalle en [`docs/50-decisiones/procesos.md`](../../50-decisiones/procesos.md).

### D17 (2026-04-22) — Adopción del prototipo *Claude Design* + arquitectura desacoplada

**Por qué se incluye:** marca el reinicio del frontend con criterio.

**Decisión:** Angular 21.2 + Tailwind 4.2, signals + servicios 1:1 con controllers, **sin NgRx**, paleta naranja `#ff7a1a` con tipografía Barlow Condensed + Inter + JetBrains Mono.

**Alternativas descartadas:** mantener guía sincronizada (innecesario), NgRx (over-engineering), plantilla admin (ya descartada en D16).

### D18 (2026-04-23) — F9 ampliado

**Por qué se incluye:** decisión de **alcance funcional** con análisis explícito de alternativas.

**Decisión:** ampliar el sprint F9 de "pulido" a un bloque completo: landing pública, shell con hamburger, dashboard enriquecido con widgets, bracket SVG, mensajería 1-a-1, notificaciones SSE, *responsive global*.

**Alternativas evaluadas:** MVP conservador (sin notifs/mensajes — producto plano, no defendible), polling en lugar de SSE (menos demo-able), mensajería con realtime/grupos (riesgo alto, ganancia baja para MVP), sidebar en lugar de topbar + **+** global (rompe el prototipo).

**Lección:** documentar **lo que se descartó** es tan valioso como documentar **lo que se eligió**.

### D19 (2026-04-23) — Imágenes como URL en Cloudinary

**Por qué se incluye:** decisión técnica con impacto en payload, BD y operación.

**Decisión:** sustituir `byte[]` BLOB por `String` con URL Cloudinary en escudos, fotos, iconos. Razones: payload (×1.33 con Base64 en JSON), caché CDN global, transformaciones por URL params, *backups* livianos.

**Alternativas:** mantener BLOB (penaliza payload sin beneficio), filesystem del servidor (complejidad de despliegue), S3 + CloudFront (curva de aprendizaje mayor sin tier gratuito comparable).

### D20 (2026-04-24) — Fin de la sincronización guía ↔ real

**Por qué se incluye:** **decisión meta** sobre el modelo de trabajo agéntico, con consecuencias profundas.

**Decisión:** eliminar el modelo dual de repositorios (guía + real). Todo código vive sólo en los repos reales. La guía pasa a ser **archivo histórico** + sede de docs/agentes/contexto.

**Consecuencias:** 5 agentes y 2 comandos retirados a `archive/`. `golden-rule.md` reescrito. Velocidad de desarrollo aumenta al desaparecer la doble escritura.

**Lección:** una regla operativa es un **constructo vivo**. Si la práctica diverge durante una semana, lo que toca es revisar la regla, no forzar la práctica.

### D26 (2026-05-02) — Sistema de auditorías con tres agentes especializados

**Por qué se incluye:** decisión meta sobre el **proceso** de calidad.

**Decisión:** implementar tres agentes propios (`angular-architect`, `spring-architect`, `security-auditor`) en lugar de externalizar a un servicio comercial. Comandos `/audit-angular`, `/audit-spring`, `/audit-security`. Outputs en `docs/auditorias/YYYY-MM-DD-<tipo>.md`.

**Razones:** control sobre alcance y formato, conocimiento del *stack*, integración con la memoria persistente, coste cero. **Auditorías son obligatorias antes de abrir a usuarios reales.**

### D29..D34 — Los seis Sprints (2026-05-02)

**Por qué se incluyen:** documentan el **ritmo de cierre** de hallazgos. Cada Sprint tiene su `D##` propia con: tareas cerradas, hallazgos cerrados (S-N para backend, SF-N para frontend), hallazgos diferidos, justificación.

- **D29 — Sprint 0** (RBAC bloqueantes) — identificador del operador siempre desde JWT.
- **D30 — Sprint 1** (Auth hardening) — refresh cookie HttpOnly + single-flight.
- **D31 — S-2 mitigación dual** — redacción inmediata + rotación de secrets diferida.
- **D32 — Sprint 2** (Producción + secrets) — perfil `prod` *fail-fast*.
- **D33 — Sprint 3** (Performance / N+1) — EXISTS, JOIN FETCH, `@Formula`.
- **D34 — Sprint 4** (Defense in depth) — rate limit, lockout, password complexity, magic-bytes, CSP.

**Lección:** los hallazgos de auditoría se cierran en **bloques temáticos cohesionados**, no a parches. Cada bloque cierra una decisión `D##` con trazabilidad completa.

### D35 (2026-05-02) — Sprint 5 cerrado + refactor diferido post-defensa

**Por qué se incluye:** ilustra **diferimiento responsable**: T5.1/T5.2 (refactor de god-services `EventoService` 913 LOC y `ClasificacionService` 715 LOC) se difieren post-defensa.

**Justificación:** "scope grande + riesgo de regresión > valor incremental para entrega TFG. Los antipatrones específicos quedaron cerrados aisladamente sin necesidad del refactor estructural completo."

**Lección:** **diferir es una decisión legítima** si va con justificación y queda registrada como deuda técnica conocida.

### D38 (2026-05-02) — Split de emails legal vs operativa

**Por qué se incluye:** decisión menor pero **bien estructurada**: separa responsabilidades, centraliza en `core/config/contact.ts`, evita afectar BD ni lógica al cambiar destino futuro.

**Lección:** las decisiones pequeñas también merecen `D##` cuando establecen un convenio que se reutilizará en otros sitios.

### D40 (2026-05-03) — Sprint 6 ampliado (cierre técnico)

**Por qué se incluye:** cierre del proyecto antes de release con un sprint dedicado a tests + manual técnico.

**Decisión:** Tier 1+2+3 unit tests con threshold bloqueante, suite E2E real (Playwright + Mailpit + BD test), `TestOnlyController` con `@Profile("test")` + check `app.test-mode.enabled` doble defensa, manual técnico apoyado en Javadoc + Compodoc.

**Lección:** un sprint dedicado a **tests + manual técnico antes del cierre** es la diferencia entre "código que funciona" y "código defendible".

## Cómo leer estos extractos

Estas diez decisiones representan el **40 %** de las entradas registradas, pero cubren el **80 %** del aprendizaje metodológico del proyecto. Si tienes una hora para entender Compapptition desde el ángulo de gobernanza, este es el orden de lectura recomendado.

La lista completa con una línea por decisión está en [`docs/50-decisiones/decisiones.md`](../../50-decisiones/decisiones.md).
