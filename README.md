# Compapptition — Documentación oficial

[![Release](https://img.shields.io/badge/release-v0.0.1-blue)](CHANGELOG.md)
[![Estado](https://img.shields.io/badge/estado-beta_pública-brightgreen)](STATUS.md)
[![Docs license](https://img.shields.io/badge/docs-CC_BY_4.0-lightgrey)](LICENSE)
[![Plantilla agéntica](https://img.shields.io/badge/.claude--system-MIT-green)](LICENSE)
[![Backend tests](https://img.shields.io/badge/backend-200%2F200-brightgreen)](STATUS.md)
[![Frontend unit](https://img.shields.io/badge/frontend_unit-226%2F226-brightgreen)](STATUS.md)
[![Frontend E2E](https://img.shields.io/badge/frontend_E2E-14%2F14-brightgreen)](STATUS.md)

> 🚀 **Pruébala en producción:** la _beta_ de Compapptition está desplegada y abierta a feedback en **[https://compapptition.com](https://compapptition.com)**. Esta documentación es independiente del repositorio de código y se puede leer sin necesidad de clonar nada.

App web para gestionar competiciones deportivas amateur. Federa lo que hoy se hace a mano en grupos de WhatsApp y hojas de cálculo: alta de equipos, calendario de partidos, resultados y clasificación, mensajería, soporte. Pensada para ligas locales y torneos puntuales.

**Versión documentada:** v0.0.1 (release inicial, 2026-05).
**Estado:** beta privada — abierta a feedback.

## Empezar a leer

| Quieres… | Ve a |
|---|---|
| Saber **qué es Compapptition** en 5 minutos | [`docs/00-overview/`](docs/00-overview/) |
| Leer la **memoria académica del TFG** | [`docs/10-memoria/memoria-tfg.md`](docs/10-memoria/memoria-tfg.md) |
| Entender **cómo está construida** | [`docs/20-manual-tecnico/`](docs/20-manual-tecnico/) |
| Aprender a **usar la app** como organizador o jugador | [`docs/30-manual-usuario/`](docs/30-manual-usuario/) (también HTML público servido junto a la app) |
| Ver **cómo se construyó** con un sistema multi-agente de Claude Code | [`docs/40-sistema-agentico/`](docs/40-sistema-agentico/) |
| Repasar las **decisiones de diseño** | [`docs/50-decisiones/`](docs/50-decisiones/) |
| Auditar **arquitectura y seguridad** | [`docs/60-auditorias/`](docs/60-auditorias/) |
| Consultar **diagramas** (ER, flujos, despliegue) | [`docs/70-diagramas/`](docs/70-diagramas/) |
| Conocer la **plantilla agéntica** reutilizable (MIT) | [`.claude-system/`](.claude-system/) |

> Todo el contenido es Markdown plano + diagramas Mermaid embebidos: se lee directamente en GitHub sin clonar, o offline con cualquier editor. La memoria del TFG está además exportable a PDF (ver [Cómo usar este repo](#cómo-usar-este-repo)).

## Lo importante en una pantalla

- **Stack:** Spring Boot 4 + Java 21 + MySQL en backend; Angular 21 _zoneless_ + _signals_ con _design system_ propio en SCSS en frontend web.
- **Auth:** JWT corto (15 min) + refresh cookie HttpOnly, RBAC con cinco roles por competición.
- **Tamaño:** 25 entidades, 18 controladores, 113 endpoints (105 en uso público + 8 reservados para 0.0.2). ~44 500 líneas de código de producción (19 619 Java + 24 899 TS/HTML/SCSS).
- **Tests:** suite real automatizada — ver [`STATUS.md`](STATUS.md) para cifras concretas.
- **Auditorías:** 4 originales (arquitectura back/front, seguridad back/front) + 6 re-auditorías post-sprint, todas en `docs/60-auditorias/`.
- **Sistema agéntico:** repo construido con un equipo de subagentes de Claude Code (13 vigentes: 3 designers + 3 implementers + 1 reviewer + 4 auditores + 2 utilidad) — la metodología es parte de la entrega.

## Por qué este repo es público

Este repositorio acompaña a la app **Compapptition** y a su Trabajo de Fin de Grado. Contiene la memoria, el manual técnico, las decisiones que dieron forma al producto y el sistema multi-agente con el que se construyó. Sirve para tres audiencias:

1. **Tribunal y revisores** del TFG — todo lo necesario para evaluar el proyecto está aquí.
2. **Curioso técnico** que quiere ver una aplicación real con auditorías honestas, decisiones documentadas y un proceso reproducible.
3. **Otro proyecto que quiera arrancar con un sistema agéntico parecido** — el directorio [`.claude-system/`](.claude-system/) es una plantilla reutilizable bajo licencia MIT.

## Documentación auto-generada del código

| Tipo | Herramienta | Cómo regenerar | Plan de publicación |
|---|---|---|---|
| API Java (Javadoc) | `maven-javadoc-plugin 3.10.1` | `./mvnw javadoc:javadoc` en `compapptition/api` | GitHub Pages del repo de código en cada release. Empaquetable como JAR offline con `./mvnw javadoc:jar` (entregable al tribunal). |
| API Angular (Compodoc) | `@compodoc/compodoc 1.2.1` | `npm run compodoc` en `compapptition/front-web` | GitHub Pages del repo de código en cada release. |

El **manual técnico narrado** que sintetiza ambos vive en [`docs/20-manual-tecnico/`](docs/20-manual-tecnico/) — punto de entrada [`docs/20-manual-tecnico/README.md`](docs/20-manual-tecnico/README.md).

## Capturas

La _beta_ está desplegada y operativa en **[https://compapptition.com](https://compapptition.com)** — la forma más rápida de ver capturas reales es entrar a la app. El manual de usuario público (HTML _standalone_ con tema claro) está disponible directamente en [https://compapptition.com/manual-usuario.html](https://compapptition.com/manual-usuario.html). Un set curado de capturas para la defensa se publicará junto al release `v0.0.2`.

## Cómo usar este repo

No requiere instalación: es Markdown plano. Las opciones habituales son tres:

### 1. Leer en GitHub
La forma más rápida. Cada carpeta tiene su propio `README.md` como punto de entrada. Empieza por la tabla de [Empezar a leer](#empezar-a-leer).

### 2. Clonar y leer en local
```bash
git clone https://github.com/MarioNaya/compapptition-docs.git
cd compapptition-docs
${EDITOR:-code} .
```

### 3. Construir la memoria PDF (entregable académico)

La memoria en Markdown ([`docs/10-memoria/memoria-tfg.md`](docs/10-memoria/memoria-tfg.md)) se convierte a DOCX y PDF con [Pandoc](https://pandoc.org/) y una plantilla CFGS DAM:

```bash
cd docs/10-memoria
pandoc memoria-tfg.md \
  --reference-doc=/ruta/a/Plantilla_proyecto.docx \
  -o memoria-tfg.docx
# Abrir en Word, revisar índice y exportar a PDF.
```

> La plantilla `Plantilla_proyecto.docx` es la oficial del CFGS DAM y no se versiona en este repo. Si la necesitas, pídela al autor. Los ficheros `memoria-tfg.docx` y `memoria-tfg.pdf` también se regeneran a demanda y se entregan al tribunal junto al release, no se versionan aquí.

### 4. Regenerar la documentación auto-generada del código

Vive en los repos hermanos `compapptition-api` y `compapptition-front-web` (ver tabla en [Documentación auto-generada del código](#documentación-auto-generada-del-código)). Resumen:

```bash
# Backend → Javadoc HTML
cd compapptition-api && ./mvnw javadoc:javadoc

# Frontend → Compodoc HTML
cd compapptition-front-web && npm run compodoc
```

### 5. Reutilizar el sistema multi-agente en otro proyecto

El directorio [`.claude-system/`](.claude-system/) es una plantilla autocontenida de subagentes + comandos + reglas (MIT). Cópialo a tu proyecto, ajusta `AGENTS.md` raíz y los placeholders del catálogo. Ver [`docs/40-sistema-agentico/`](docs/40-sistema-agentico/) para la guía completa.

## Estructura del repo

```
compapptition-docs/
├── AGENTS.md             # Punto de entrada del sistema multi-agente
├── CHANGELOG.md          # Historial de versiones de la documentación
├── MAINTENANCE.md        # Cómo regenerar contenidos cuando salga 0.0.2
├── STATUS.md             # Cifras concretas de tests / estado por release
├── README.md             # Este fichero
├── LICENSE               # CC BY 4.0 (docs) + MIT (`.claude-system/`)
├── docs/
│   ├── 00-overview/      # Qué es Compapptition en 5 min
│   ├── 10-memoria/       # Memoria académica del TFG (Markdown → PDF)
│   ├── 20-manual-tecnico/ # Manual técnico narrado (arquitectura, despliegue)
│   ├── 30-manual-usuario/ # Manual de usuario (público en la app)
│   ├── 40-sistema-agentico/ # Cómo se construyó con un equipo de agentes
│   ├── 50-decisiones/    # Registro de decisiones de diseño (D01-D50)
│   ├── 60-auditorias/    # 4 auditorías + 6 re-auditorías post-sprint
│   ├── 70-diagramas/     # ER, secuencia, despliegue (Mermaid + PNG)
│   └── specs/            # Especificaciones de features pendientes
├── archive/              # Material histórico previo a v0.0.1
└── .claude-system/       # Plantilla multi-agente reutilizable (MIT)
```

## Contacto y licencia

- Autor: Mario Naya de Luis.
- Contacto académico: `contacto@marionaya.com`.
- Documentación: licencia **CC BY 4.0** (ver [`LICENSE`](LICENSE)).
- Plantilla `.claude-system/`: licencia **MIT**.

## Releases

- `v0.0.1` (2026-05) — release inicial, este repo. Beta privada con organizador, jugador, calendario, resultados, clasificación, mensajería 1-a-1 y tickets de soporte.

Ver [`CHANGELOG.md`](CHANGELOG.md) para el detalle por versión y [`MAINTENANCE.md`](MAINTENANCE.md) para cómo se regenera la documentación cuando salga 0.0.2.
