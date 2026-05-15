# MÓDULO PROYECTO

**CICLO SUPERIOR DE DESARROLLO DE APLICACIONES MULTIPLATAFORMA**

- **Nombre:** Mario Naya de Luis
- **DNI:** _<a rellenar antes de la entrega>_
- **Curso:** 2025-2026
- **Tutor:** Reynaldo Muñoz de Diego
- **Convocatoria:** Junio 2026
- **Proyecto:** **Compapptition** — Plataforma para la gestión integral de competiciones deportivas amateur (ligas, eliminatorias y formatos mixtos), construida íntegramente con un sistema de desarrollo asistido por inteligencia artificial.

---

## Repositorios del proyecto

El proyecto se entrega distribuido en tres repositorios públicos en GitHub:

- **Backend (Spring Boot + Java 21):** <https://github.com/MarioNaya/api>
- **Frontend web (Angular 21):** <https://github.com/MarioNaya/compapptition-front-web>
- **Documentación pública:** <https://github.com/MarioNaya/compapptition-docs>

> El repositorio de documentación pública (`compapptition-docs`) contiene material adicional que **complementa y completa** esta memoria: manual técnico narrado, catálogo extendido de decisiones D01..D45, informes íntegros de las trece auditorías con sus hallazgos clasificados por severidad, plantillas reutilizables del sistema agéntico bajo licencia MIT, diagramas, manual de usuario y _runbook_ de despliegue. La memoria se ha redactado para ser autosuficiente como entrega académica, pero la lectura cruzada con `compapptition-docs` ofrece una visión más precisa del contexto total del proyecto.

---

# Contenido

1. [Identificación del proyecto](#1-identificación-del-proyecto)
2. [Introducción](#2-introducción)
3. [Análisis previo, planificación y presupuesto](#3-análisis-previo-planificación-y-presupuesto)
4. [Fases de desarrollo](#4-fases-de-desarrollo)
5. [Diseño e implementación de la base de datos](#5-diseño-e-implementación-de-la-base-de-datos)
6. [Diseño de interfaz de usuario](#6-diseño-de-interfaz-de-usuario)
7. [Estructura del proyecto: clases y elementos fundamentales del desarrollo](#7-estructura-del-proyecto-clases-y-elementos-fundamentales-del-desarrollo)
8. [Pruebas](#8-pruebas)
9. [Generación del JavaDoc](#9-generación-del-javadoc)
10. [Generación y descripción de ejecutables](#10-generación-y-descripción-de-ejecutables)
11. [Manual de usuario](#11-manual-de-usuario)
12. [Desarrollo evolutivo de la aplicación](#12-desarrollo-evolutivo-de-la-aplicación)
13. [Bibliografía y documentación de referencia](#13-bibliografía-y-documentación-de-referencia)

**Anexos**:

- [Anexo A. Catálogo extendido de requisitos](#anexo-a-catálogo-extendido-de-requisitos) (≈ 70 RF/RNF detallados)
- [Anexo B. Casos de uso completos](#anexo-b-casos-de-uso-completos) (12 UC con flujo, excepciones y postcondiciones)
- [Anexo C. Validación detallada de los objetivos OG-1, OG-2 y OE-1..OE-9](#anexo-c-validación-detallada-de-los-objetivos)
- [Anexo D. Decisiones D01..D45 (registro completo)](#anexo-d-decisiones-d01d45-registro-completo)
- [Anexo E. Conclusiones, lecciones aprendidas y limitaciones](#anexo-e-conclusiones-lecciones-aprendidas-y-limitaciones)
- [Anexo F. Inventario completo de agentes y comandos del sistema agéntico](#anexo-f-inventario-completo-de-agentes-y-comandos-del-sistema-agéntico)

---

# 1. Identificación del proyecto

| Campo                        | Valor                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Denominación**             | Compapptition — Plataforma de gestión de competiciones deportivas amateur                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Autor**                    | Mario Naya de Luis                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Curso**                    | 2.º del Ciclo Formativo de Grado Superior en Desarrollo de Aplicaciones Multiplataforma (2025-2026)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Tipo de proyecto**         | Aplicación web _full-stack_ (backend REST + frontend SPA) con servicios externos integrados (CDN de imágenes, SMTP transaccional). Adicionalmente, **caso de estudio metodológico** sobre desarrollo de software íntegramente asistido por sistemas multiagente de inteligencia artificial.                                                                                                                                                                                                                                                                                                                                                                          |
| **Fundamento**               | Las ligas y torneos amateur (peñas de fútbol, ligas de baloncesto entre amigos, torneos de pádel de barrio, competiciones internas de empresas o universidades) se gestionan hoy mayoritariamente con grupos de WhatsApp y hojas de cálculo. Esto produce pérdida de información, conflictos sobre resultados, calendarios incompletos y ausencia de estadísticas históricas. **Compapptition federa todo el ciclo de vida** de una competición amateur en una sola aplicación: alta de equipos, generación automática de calendarios, registro de resultados y eventos por jugador, clasificaciones en vivo, mensajería 1-a-1 entre participantes y soporte in-app. |
| **Objetivos**                | (1) Entregar un producto funcional, seguro y mantenible defendible bajo criterios profesionales (auditorías, _tests_ automatizados, conformidad RGPD/LSSI). (2) Documentar y validar empíricamente una metodología de desarrollo asistido por agentes de IA, construida sobre Claude Code con memoria persistente y gobernanza explícita por decisiones, mostrando qué se gana, qué se pierde y qué deja de ser viable comparado con un proceso clásico. Detalle en §1.2 de la Introducción.                                                                                                                                                                         |
| **Destinatarios**            | Organizadores de ligas y torneos amateur (presidentes de peña, monitores deportivos, coordinadores de torneos universitarios o de empresa). Jugadores y aficionados que participan en esas competiciones y desean histórico de estadísticas y comunicación con el resto.                                                                                                                                                                                                                                                                                                                                                                                             |
| **Lenguaje de programación** | **Java 21** (backend) y **TypeScript 5.9** (frontend).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Base de datos**            | **MySQL 8.x** sobre InnoDB con codificación `utf8mb4`, gestionada por Hibernate vía JPA.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **Entregables**              | Tres repositorios públicos en GitHub (backend, frontend, documentación), aplicación desplegada en `https://compapptition.com` (frontend en Hostinger + backend en Railway), esta memoria académica en formato Word/PDF, manual técnico extendido en `compapptition-docs`, manual de usuario público publicado junto a la app, suite de tests automatizados verde (200/200 backend + 219/219 frontend + 14/14 E2E) y conjunto de informes de auditoría (cuatro originales más nueve re-auditorías post-Sprint).                                                                                                                                                       |

---

# 2. Introducción

## 2.1. Contexto personal y motivación

Compapptition es el proyecto del **Módulo Proyecto del CFGS DAM** del autor, desarrollado durante el curso 2025-2026. Se eligió el dominio de gestión de competiciones deportivas amateur por dos razones convergentes: (a) familiaridad personal con la frustración operativa de coordinar ligas amateur de fútbol y pádel mediante WhatsApp y hojas de cálculo dispersas, lo que prometía un caso de uso real con problemas concretos a resolver, y (b) la riqueza intrínseca del dominio — múltiples actores (organizador, manager de equipo, jugador, árbitro, espectador), múltiples formatos de competición (liga, _playoff_, mixto), eventos temporales con cargas de resultado y estadísticas, mensajería en tiempo real, integración con servicios externos — que ofrecía el grado de complejidad necesario para defender competencias técnicas a nivel ciclo superior.

El proyecto crece paralelamente a la transición profesional del autor desde desarrollo _backend_ convencional hacia ingeniería de sistemas asistidos por IA. Esta segunda dimensión transforma la naturaleza del trabajo: **el proyecto se construye íntegramente con un sistema multiagente de IA orquestado por el autor**, lo que permite pasar el mismo módulo desde un ejercicio académico estándar hacia un caso de estudio metodológico defendible. Esa segunda dimensión constituye el aporte diferencial, no la implementación en sí.

## 2.2. Doble aporte y tesis del proyecto

El módulo presenta **dos aportes diferenciados** que la memoria documenta con el mismo nivel de detalle:

1. **La aplicación Compapptition** — defendible desde criterios profesionales: 200 _tests_ unitarios verdes en _backend_ y 219 en _frontend_ con cobertura medida con umbrales bloqueantes, suite _end-to-end_ automatizada con Playwright, cuatro auditorías ejecutadas por agentes especializados con permisos acotados —independientes de los agentes implementadores y separadas del flujo de desarrollo— sobre arquitectura _backend_, arquitectura _frontend_, seguridad _backend_ y seguridad _frontend_, con re-auditorías post-Sprint en veredicto verde, y conformidad RGPD/LSSI desde el primer día de apertura de beta.

2. **La metodología de desarrollo IA-céntrica** — un sistema multiagente coreografiado sobre Claude Code con memoria persistente entre sesiones, gobernanza explícita por decisiones registradas, _skills_ y comandos _slash_ personalizados, y auditorías recurrentes como bucle de calidad. La memoria argumenta, con métricas de la propia ejecución del proyecto, que la combinación de criterio humano y agentes especializados permite alcanzar niveles de calidad, robustez y rigor reservados habitualmente a equipos pequeños trabajando varios meses, en una fracción del tiempo y por una sola persona. Esta tesis se desarrolla en detalle como subsección destacada de **§4.1 Fases de desarrollo** (apartado de metodología transversal).

## 2.3. Estado del arte — apps de gestión deportiva amateur

Existen aplicaciones consolidadas en este nicho, principalmente del mercado anglosajón:

- **TeamSnap** — el estándar _de facto_ en EE. UU. Gestiona equipos individuales con calendario, asistencias, mensajería y pagos. Modelo _premium_ freemium (gratis hasta 1 equipo). Carece de gestión a nivel competición/liga: cada equipo es una isla.
- **LeagueApps** — pensado para organizaciones que gestionan **múltiples ligas y temporadas**, con énfasis en pagos, registros e informes para gestores deportivos profesionales. Coste anual significativo; enfocado a clubes con presupuesto.
- **SportEasy** — competidor europeo con foco en clubes federados de fútbol y rugby. Cubre calendario, convocatorias y comunicación. Limitado en formatos mixtos liga + _playoff_ y sin estadísticas configurables por deporte.

**Hueco que llena Compapptition.** Una plataforma libre, multi-deporte y con especial soporte para los formatos típicos del amateur español (ligas locales con _playoff_, torneos de eliminatoria pura, formatos mixtos grupo-eliminatoria), con foco en la operativa real del organizador (calendario automático, RBAC granular por competición, mensajería 1-a-1) y bajo el modelo de coste mínimo (alojamiento compartido, sin barreras de entrada). Para un amateur que organiza una liga interna anual de su empresa, Compapptition ofrece la usabilidad de TeamSnap aplicada a varias competiciones simultáneas sin coste licencia.

## 2.4. Estado del arte — desarrollo asistido por IA

El segundo eje del proyecto exige situarlo en el panorama actual de las herramientas de asistencia con IA al desarrollo de _software_:

- **GitHub Copilot** (autocompletado en línea con LLM) y **Cursor** (IDE con _chat_ y edición multi-fichero) son las herramientas de adopción mayoritaria a finales de 2025; orientadas a **mejorar la productividad puntual** del desarrollador en tareas concretas.
- **Claude Code** (Anthropic, CLI) y **Aider** (open source) representan el siguiente paso: agentes capaces de leer, escribir, ejecutar comandos y mantener contexto a lo largo de sesiones largas. Permiten delegar tareas de mayor granularidad, no solo completar líneas.
- **Sistemas multiagente coreografiados con memoria persistente** son la frontera actual: agentes especializados con _prompts_ y permisos diferenciados, comunicándose entre sí mediante artefactos persistentes (no mensajería efímera). Frameworks como `Choreon` o patrones como `Task-aware-pointer` (ambos publicados en [marionaya.com](https://www.marionaya.com)) materializan esta tendencia.

Compapptition se construye con la tercera generación: un sistema multiagente sobre Claude Code, con memoria persistente entre sesiones y gobernanza explícita por decisiones, integrado en el flujo del autor como pieza sustantiva (no asistente puntual). El sistema realmente utilizado durante el desarrollo se compone de **trece agentes**, **diez comandos _slash_**, **tres reglas globales** y **diez _skills_** declaradas en `.claude/` del repositorio interno del autor; el detalle se describe en §4.1 (subsección "Metodología de desarrollo IA-céntrica"). Una versión refactorizada y depurada del sistema —con _handoffs_ explícitos por plantilla y separación canónica entre arquitectos diseñadores y auditores— se publica bajo licencia MIT en el repositorio público de documentación (`compapptition-docs/.claude-system/`) como artefacto reusable. Esta memoria describe el sistema real que se usó, no la versión publicada como _framework_.

---

# 3. Análisis previo, planificación y presupuesto

## 3.1. Aspectos generales de la aplicación

Compapptition es una **aplicación web** _full-stack_ accesible desde navegador en `https://compapptition.com`. Se compone de:

- **Backend REST**: API HTTP/JSON construida con Spring Boot 4 sobre Java 21, conectada a una base de datos relacional MySQL. Expone 105 _endpoints_ productivos agrupados en 17 controladores. Despliegue en Railway (plan _hobby_) con dominio `https://api.compapptition.com`.
- **Frontend SPA** (_single-page application_): aplicación de página única en Angular 21 _zoneless_ con _signals_ para gestión reactiva del estado y **sistema de diseño propio en SCSS con tokens CSS** (variables) extraído del prototipo Claude Design, sin frameworks de UI pre-empaquetados ni librerías de utilidades CSS. Tailwind CSS 4.2 se evaluó al inicio del proyecto pero se descartó: el _design system_ final no usa clases _utility_, sólo SCSS _scoped_ por feature con primitivas compartidas en `shared/`. Despliegue como _bundle_ estático en hosting compartido Hostinger.
- **Almacenamiento de imágenes**: integración con CDN de Cloudinary mediante _upload_ server-side autenticado (las credenciales nunca abandonan el _backend_).
- **Email transaccional**: SMTP del _hosting_ compartido para envíos automáticos (recuperación de contraseña, invitaciones, notificaciones de tickets).
- **Notificaciones en tiempo real**: Server-Sent Events (SSE) desde el _backend_ hacia los navegadores conectados.

El producto soporta **cinco roles distintos por competición** (administrador de competición, árbitro, manager de equipo, jugador, invitado) más un _flag_ global de administrador del sistema. Un mismo usuario puede tener distinto rol en distintas competiciones simultáneamente, y el control de acceso se evalúa **contextualmente** en cada petición sensible.

La aplicación se entrega como **versión 0.0.1 — beta privada**, abierta a usuarios reales con expectativa de tráfico bajo (red personal del autor). Las decisiones técnicas favorecen simplicidad operativa sobre escalabilidad prematura: hosting compartido, _upload_ server-side, sin sistema de colas, sin caché distribuida.

## 3.2. Especificación de requisitos

El catálogo extendido con prioridad, estado y método de verificación para los ≈ 70 requisitos completos del proyecto está disponible en el [Anexo A](#anexo-a-catálogo-extendido-de-requisitos).

### 3.2.1. Requerimientos de sistema (no funcionales)

| ID         | Requisito                                                                                                                                     |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| RNF-SEG-01 | Todas las contraseñas se almacenan con BCrypt (_workfactor_ 10 para usuarios estándar, 12 para admin de sistema).                             |
| RNF-SEG-02 | El _refresh token_ viaja en cookie `HttpOnly`, `SameSite=Strict`, `Path=/auth`, `Secure` en perfil prod.                                      |
| RNF-SEG-03 | _Rate limiting_ por IP en _endpoints_ sensibles (5-20 req/min según _endpoint_) vía Bucket4j.                                                 |
| RNF-SEG-04 | Cabeceras de seguridad HSTS, CSP, X-Frame-Options, Referrer-Policy y Permissions-Policy enviadas en producción.                               |
| RNF-SEG-05 | `JWT_SECRET` ≥ 256 bits validado al arranque (perfil prod).                                                                                   |
| RNF-SEG-06 | CORS _fail-fast_ en perfil prod si la configuración contiene `localhost`/`0.0.0.0`.                                                           |
| RNF-SEG-07 | Validación de tipo real de imágenes mediante _magic bytes_ (firma binaria), no sólo `Content-Type` declarado.                                 |
| RNF-SEG-08 | _Account lockout_ tras 5 intentos fallidos consecutivos en 15 minutos.                                                                        |
| RNF-REN-01 | Las consultas con riesgo de N+1 usan `JOIN FETCH` o proyecciones (`EXISTS`, `@Formula`).                                                      |
| RNF-REN-02 | Paginación por defecto de 10 elementos en listados grandes.                                                                                   |
| RNF-COM-01 | El _backend_ corre sobre Java 21 LTS.                                                                                                         |
| RNF-COM-02 | El _frontend_ es compatible con las dos últimas versiones estables de Chrome, Firefox, Safari y Edge.                                         |
| RNF-CAL-01 | Cobertura _unit_ del _frontend_ con umbrales bloqueantes (statements ≥ 80%, branches ≥ 60%, functions ≥ 78%, lines ≥ 80%) en `karma.conf.js`. |
| RNF-CAL-02 | El _backend_ debe alcanzar al menos 150 tests _unit_ + integración verdes en cada _release_.                                                  |
| RNF-MAN-01 | Separación estricta DTO ↔ entidad JPA. Nunca se exponen entidades en respuestas REST.                                                         |
| RNF-MAN-02 | Las decisiones arquitectónicas relevantes se registran de forma estructurada con motivación, alternativas y consecuencias (Anexo D).           |

### 3.2.2. Requerimientos de proceso o área de negocio (funcionales)

| Área                     | Requisito clave                                                                                                                                                                                                                                                                                                       |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Autenticación**        | Registro con validación de complejidad de contraseña (8+ caracteres, una mayúscula, un dígito); login con JWT _access_ (15 min) + _refresh_ (24 h) en cookie HttpOnly; _single-flight refresh_ en frontend; recuperación de contraseña por email con token de un solo uso (24 h caducidad).                           |
| **RBAC**                 | Cinco roles por competición + _flag_ global `esAdminSistema`. Evaluación contextual con `@PreAuthorize` y `RbacService`. JWT incluye lista resumida de competiciones del usuario con su rol.                                                                                                                          |
| **Competiciones**        | CRUD por administrador de sistema o competición. Cuatro formatos: `LIGA`, `LIGA_IDA_VUELTA`, `PLAYOFF`, `LIGA_PLAYOFF`, `GRUPOS_PLAYOFF`. Cuatro estados (`BORRADOR`, `INSCRIPCION`, `EN_CURSO`, `FINALIZADA`) con transiciones controladas. Visibilidad pública o privada con `codigoInvitacion` único 8 caracteres. |
| **Equipos y jugadores**  | Creación de equipo otorga rol `MANAGER_EQUIPO` automáticamente. Inscripción en competiciones abiertas. Gestión de plantilla con jugadores registrados o "fantasma" pendientes de vincular. Subida de escudo a Cloudinary.                                                                                             |
| **Calendario**           | Generación automática según formato. _Round-robin_ del círculo para liga (con descanso para impar), _bracket_ eliminatorio con ronda preliminar para _playoff_, distribución balanceada para grupos. Respeta bloqueos de fecha.                                                                                       |
| **Eventos y resultados** | Carga de resultado por administrador o árbitro, con eventos por jugador (goles, tarjetas, asistencias). Actualiza clasificación en cascada y emite notificaciones SSE.                                                                                                                                                |
| **Estadísticas**         | Cada deporte declara sus `TipoEstadistica` configurables. Dos estrategias: lineal (fútbol/baloncesto) y por _sets_ (raqueta).                                                                                                                                                                                         |
| **Mensajería**           | Conversaciones 1-a-1 entre usuarios autenticados. Persistencia siempre + entrega SSE en tiempo real al destinatario conectado.                                                                                                                                                                                        |
| **Notificaciones**       | Push SSE de invitaciones, resultados, mensajes nuevos, _tickets_ y recordatorio de partido (23-25 h antes). Histórico consultable, marcar leído, borrar.                                                                                                                                                              |
| **Tickets de soporte**   | Creación por usuario autenticado. Email automático al admin + SSE in-app. Admin gestiona estados (ABIERTO, EN_PROCESO, RESUELTO, CERRADO) y puede eliminar.                                                                                                                                                           |
| **Imágenes**             | Subida server-side autenticada a Cloudinary. La `api_secret` nunca abandona el backend. Validación de tipo y magic bytes.                                                                                                                                                                                             |
| **Administración**       | Panel admin con gestión de usuarios, deportes, tipos de estadística, tickets de soporte y consulta de logs de auditoría.                                                                                                                                                                                              |
| **Cumplimiento legal**   | Páginas accesibles sin sesión: política de privacidad, aviso legal, términos de uso. _Banner_ informativo de _cookies_. Split de emails legal (`contacto@marionaya.com`) vs operativa (`no-reply@compapptition.com`).                                                                                                 |

### 3.2.3. Requerimientos de interfaz gráfica

| Área              | Requisito                                                                                                                                                                                                                                                                                                                                                  |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tema visual**   | Paleta naranja vivo (`#FF7A1A`) sobre fondos oscuros radiales y _hairlines_ a 1 px. Gradientes orientados a sensación de movimiento. Diferenciación nítida respecto a UIs corporativas convencionales.                                                                                                                                                     |
| **Responsive**    | Adaptación a dispositivos móviles desde 360 px de ancho. _Inputs_ a 16 px para evitar zoom automático en iOS. _Navbar_ fija con _blur_ y _hamburger_ en móvil. Escalas con `clamp()`.                                                                                                                                                                      |
| **Idioma**        | Locale `es` cableado en el _frontend_ (`LOCALE_ID = 'es'`). Toda la UI en castellano.                                                                                                                                                                                                                                                                      |
| **Onboarding**    | Manual de usuario público accesible desde el _navbar_ (HTML _standalone_ con tema claro tipo email). Tour guiado opcional (`TourService` + `TourOverlayComponent`) configurable por ruta.                                                                                                                                                                  |
| **Accesibilidad** | Roles ARIA (`menu`, `menuitem`, `aria-expanded`) en componentes interactivos clave. Navegación por teclado en _dropdowns_ y modales. Contraste compatible con WCAG AA en bloques principales.                                                                                                                                                              |
| **Componentes**   | Sistema de diseño propio con átomos (avatar, button, icon, spinner, status-dot, tag, etc.), moléculas (page-header, form-field, match-row, search-bar, toast-host, confirm-dialog) y organismos (competition-card, team-card, invitation-card, data-table, calendar-strip, cookie-banner, image-upload, notification-bell, playoff-bracket, tour-overlay). |

---

# 4. Fases de desarrollo

## 4.1. Fases del proyecto

El desarrollo se organizó en **cinco fases**, cada una correspondiente a una agrupación temática de Sprints reales del proyecto. La trazabilidad detallada Sprint → decisión → cierre se consolida en el [Anexo D](#anexo-d-decisiones-d01d45-registro-completo) (decisiones D01..D45).

### 4.1.1. Fase 1: Setup, modelo de dominio y autenticación (Sprints 0-1)

Establecimiento del esqueleto del proyecto: configuración de Spring Boot 4 con Java 21, integración MapStruct, Lombok, Spring Security, JWT, conexión MySQL, primer pase del modelo de dominio (entidades centrales: `Usuario`, `Rol`, `Competicion`, `Equipo`, `Jugador`, `Evento`). Implementación del flujo de autenticación completo con JWT + _refresh token_ en cookie HttpOnly y RBAC contextual con `@PreAuthorize` y `RbacService`. Cierre del Sprint 0 (RBAC bloqueantes detectados por auditoría inicial) y Sprint 1 (`Auth hardening`: rotación de _refresh_, _single-flight_ en frontend, lockout tras 5 fallos).

### 4.1.2. Fase 2: Frontend funcional inicial y reset (Sprints 2-3)

Primera implementación del _frontend_ con un enfoque tradicional (NgModule + RxJS) que se descarta en una decisión registrada (D14 → D15) por excesiva complejidad para el alcance. Reset y adopción del **prototipo Claude Design** con arquitectura desacoplada basada en _signals_ y servicios 1-a-1 con controllers del backend (D17). Implementación de las features funcionales principales: dashboard, competiciones, equipos, jugadores, eventos, calendario, invitaciones, perfil. Sprint 2 cubre además el primer _hardening_ de producción (perfil `prod`, eliminación de devtools en el JAR, _fail-fast_ de CORS si los origins contienen `localhost`).

### 4.1.3. Fase 3: Funcionalidades de comunicación e imágenes (Sprints 3-4)

Mensajería 1-a-1 con persistencia siempre y entrega en vivo vía SSE (D18). Notificaciones push SSE para invitaciones, resultados, mensajes y recordatorios de partido. Migración del almacenamiento de imágenes desde `byte[]` BLOB en MySQL hacia Cloudinary con _upload_ server-side autenticado (D19): la `api_secret` nunca abandona el backend, los bytes de la imagen se validan con _magic bytes_ en el camino. Refactor del modelo de equipo (`GESTIONADO/ESTANDAR` → `público/privado` con `codigoInvitacion` único de 8 caracteres, D22-D23). Sprint 4 concentra la **defensa en profundidad** (D34): _rate limiting_ con Bucket4j, _account lockout_, política de _password_, _magic-bytes_ en uploads, cabeceras HSTS/CSP/X-Frame-Options/Referrer-Policy en perfil prod, sincronización multi-pestaña al cerrar sesión y _honeypot_ anti-bot en el formulario de registro.

### 4.1.4. Fase 4: Sistema de tickets, RGPD y notificación de partidos (Sprints 5-6)

Adelantamiento del sistema de **tickets de soporte in-app** desde 0.0.2 a 0.0.1 (D37): `Ticket` + `EstadoTicket` + DTOs + `TicketService` + `TicketController` con CRUD por usuario, gestión por administrador (cambio de estado, eliminación), email automático al admin al crearse y notificación in-app SSE al autor cuando cambia el estado. Implementación del **recordatorio de partido híbrido** (D36): _scheduler_ automático 23-25 h antes y _endpoint_ manual de "forzar envío". Cumplimiento legal RGPD/LSSI completo: páginas Privacidad / Aviso Legal / Términos accesibles sin sesión, _banner_ de _cookies_ informativo, split de emails legal vs operativa centralizado en `core/config/contact.ts` (D38). Manual de usuario reescrito como HTML _standalone_ con tema claro, integrado al _navbar_. Sprint 6 ampliado (D40): elevación de la cobertura de tests del _frontend_ a Tier 1+2+3 con _threshold_ bloqueante (219 tests) más suite _end-to-end_ con Playwright + Mailpit + base de datos de test (14 tests, 3 _skipped_ esperando _helpers_ de _seed_ para 0.0.2). Manual técnico apoyado en Javadoc y Compodoc autogenerados.

### 4.1.5. Fase 5: Pre-deploy, plantilla CFGS y entrega (Sprints 6+ y planificación final)

Cuatro auditorías originales (arquitectura _backend_, arquitectura _frontend_, seguridad _backend_, seguridad _frontend_) más nueve re-auditorías post-Sprint, todas con veredicto verde al cierre. Limpieza de seis _endpoints_ sin uso identificados por la auditoría A4 (P0.4). Magic bytes en validación de upload de imágenes (D42, defense in depth contra _Content-Type spoofing_). Elección definitiva del patrón de subida a Cloudinary: _server-side authenticated upload_ (D43), con la migración natural a _signed direct upload_ documentada como línea futura. Configuración de la base de datos de producción separada de la de desarrollo: dos `.env` (`.env` para _dev_ y `.env.prod` para _prod_), con perfil Spring `prod` cargando el segundo y sobrescribiendo `ddl-auto=validate`, CORS _fail-fast_ y _headers_ de seguridad. _Backend_ desplegado en Railway plan _hobby_ con auto-deploy desde `git push` a `main`; _frontend_ desplegado en Hostinger como _bundle_ estático con `.htaccess` para _fallback_ SPA, cabeceras de cache y seguridad. Cierre editorial de la memoria (D44) y adaptación a la plantilla obligatoria del centro (esta versión).

### Metodología de desarrollo IA-céntrica (transversal a las cinco fases)

Esta subsección describe el sistema metodológico aplicado a lo largo de las cinco fases. No es una fase aparte, sino el método con el que se ejecutaron todas. Constituye el aporte diferencial del proyecto.

#### Visión general

El proyecto se construye con un **sistema multiagente coreografiado sobre Claude Code** (Anthropic), con tres pilares operativos:

1. **Memoria persistente entre sesiones** — un breve resumen de estado (≤ 80 líneas) que se lee al inicio de cada sesión, un registro _append-only_ con cada decisión arquitectónica relevante (motivación, alternativas evaluadas y consecuencias) y un _log_ de sesiones con métricas. La memoria humana del autor delega a estos artefactos lo que un equipo grande mantendría en _issue trackers_ y _wikis_.
2. **Gobernanza por reglas vinculantes** — un fichero raíz `CLAUDE.md` y reglas en `.claude/rules/` (`golden-rule.md`, `domain-knowledge.md`, `uiux-criteria.md`) que establecen restricciones que el sistema respeta sin necesidad de repetirlas en cada _prompt_.
3. **Agentes especializados con permisos acotados** — cada agente tiene un _prompt_ específico y un conjunto restringido de herramientas. Hay tres agentes con función de diseño y arquitectura (`spring-architect` y `angular-architect`, que actúan tanto en diseño previo como en auditoría posterior, más `ui-designer` para el _design system_), tres agentes implementadores (`spring-dev`, `angular-dev`, `angular-tester`), un agente revisor (`code-reviewer`), tres agentes auditores (`security-auditor` y `security-auditor-front` para OWASP _backend_/_frontend_, más `real-checker` para verificar completitud frente al planning) y tres de utilidad (`context-manager`, `guide-reader`, `postman-tester`). Trece agentes vigentes en total.

#### Arquitectura de coreografía

El orquestador (el autor + Claude Code) dispara **comandos _slash_** específicos según la fase del ciclo del código. El sistema real utilizado durante el desarrollo cuenta con diez comandos vigentes:

- **Planificación e implementación** — `/plan-feature` para diseñar una nueva _feature_ consultando el estado del proyecto (genera un plan estructurado que se entrega al agente implementador) y `/gen-crud` para generar el _boilerplate_ completo CRUD de una entidad nueva (entity + DTO Simple + DTO Detalle + request + mapper + service + controller). La implementación posterior la ejecutan los agentes `spring-dev` o `angular-dev`, que escriben el código y sus tests en una sola pasada.
- **Auditoría** — `/audit-spring`, `/audit-angular`, `/audit-security`, `/audit-security-front` para auditorías de cierre de Sprint, cada una con su agente especializado. Cada comando produce un informe en `docs/auditorias/` con hallazgos numerados por categoría (T-N para arquitectura _backend_, A-N para arquitectura _frontend_, S-N para seguridad _backend_, SF-N para seguridad _frontend_).
- **Ejecución y estado** — `/run-tests` para ejecutar la colección Postman con Newman, `/check-status` para auditar el estado real del proyecto frente al planning, y `/save-context` para cerrar una sesión productiva actualizando la memoria persistente.

La separación entre agentes que **escriben** código (`spring-dev`, `angular-dev`, `angular-tester`) y agentes que lo **auditan** (`security-auditor`, `security-auditor-front`, `real-checker`, más los _architects_ que actúan también como auditores de arquitectura `angular-architect` y `spring-architect`) es estructural: prompts distintos, permisos distintos (los auditores son sólo-lectura), invocación desacoplada del flujo de desarrollo. El rastro de cada hallazgo y su cierre vive en disco (informes en `docs/auditorias/`, decisiones en el registro estructurado, planes en `docs/planes/`), no en historiales de chat efímeros.

La versión refactorizada del sistema publicada en el repositorio público formaliza estos _handoffs_ con plantillas explícitas (`spec.template.md`, `implementation.template.md`, `review.template.md`) y comandos canónicos `/design-feature`, `/implement-feature`, `/review-feature`. Esa formalización es posterior al desarrollo del producto y se ofrece como _framework_ reusable.

#### Auditorías como bucle de calidad

Las auditorías son la pieza menos intuitiva pero más sustantiva del sistema. La separación de roles entre el agente que **escribe** el código (`spring-dev`, `angular-dev`) y el agente que lo **audita** (`spring-architect` y `angular-architect` para arquitectura, `security-auditor` y `security-auditor-front` para seguridad OWASP, `real-checker` para completitud frente al planning) es **estructural**: _prompts_ distintos, permisos distintos (los auditores son sólo lectura), invocación desacoplada del flujo de desarrollo. El auditor **no sabe que el código lo escribió otro agente del mismo sistema** — opera como un revisor externo a la implementación.

Esta separación no es nominal. Las auditorías de este proyecto detectaron problemas reales que el desarrollo agéntico no había identificado: una _re-auditoría_ de seguridad detectó que la variable `JWT_SECRET` podía quedar registrada en un fichero `.env` versionado en repositorios privados, lo que motivó redacción inmediata del informe y rotación diferida de la credencial al despliegue _beta_; una auditoría posterior de arquitectura _frontend_ señaló un _helper_ HTTP de reintentos implementado pero no aplicado en los consumidores donde habría aportado robustez. Los agentes auditores operan como revisores externos: leen el código tal cual está en disco, sin acceso al historial de _prompts_ ni a las decisiones previas del implementador. Son hallazgos exactamente del tipo que un revisor riguroso señala y un revisor complaciente esconde.

#### Métricas de la propia ejecución

El log de sesiones registra cifras agregadas que ilustran el orden de magnitud del esfuerzo:

| Métrica                                                                    | Valor                                           |
| -------------------------------------------------------------------------- | ----------------------------------------------- |
| Sesiones de trabajo                                                        | 30 (S001..S030)                                 |
| Tiempo activo total                                                        | ≈ 90 horas                                      |
| Decisiones registradas                                                     | 45 (D01..D45)                                   |
| Auditorías ejecutadas                                                      | 13 (4 originales + 9 re-auditorías post-Sprint) |
| Líneas de código _backend_ de producción (Java, sin tests)                 | 19 619                                          |
| Líneas de código _frontend_ de producción (TypeScript + HTML + SCSS)       | 24 899                                          |
| **Total líneas de código de producción**                                   | **44 518**                                      |
| Tests _backend_ verdes                                                     | 200 / 200                                       |
| Tests _frontend unit_ verdes                                               | 219 / 219                                       |
| Tests _frontend_ _end-to-end_                                              | 14 / 14 ejecutables                             |

Comparado con las estimaciones clásicas de esfuerzo para proyectos de _scope_ equivalente, esta entrega supone una reducción significativa del tiempo total de desarrollo respecto a lo que tradicionalmente requeriría coordinación entre varios miembros de un equipo durante varios meses. La cuantificación precisa del factor de mejora exigiría una metodología comparativa formal (réplicas con equipos de control, métricas de productividad estandarizadas y sectores comparables) que excede el alcance de un caso de estudio único; aquí se aporta evidencia cualitativa y un proceso reproducible que invitan a esa replicación.

#### Defensa de la densidad de código

El volumen de **44 518 líneas de código de producción** es alto frente a un TFG medio (5 000 – 15 000 LoC) y puede generar la pregunta legítima de si refleja sobreingeniería. Para responder con rigor, la métrica relevante no es el total absoluto sino la **densidad por unidad funcional**:

| Métrica de densidad                                                 |        Valor | Veredicto |
| ------------------------------------------------------------------- | -----------: | :-------: |
| LoC por _endpoint_ REST (_backend_)                                 |      **187** | cuartil eficiente (referencia Spring Boot bien optimizado: 150 – 250) |
| LoC por entidad _full-stack_ (entity + DTOs + mapper + repo + service + controller) |      **853** | dentro del modelo teórico (~ 855 LoC) |
| LoC por página completa Angular (TS + HTML + SCSS)                  |      **830** | rango sano de SPA con _design system_ propio (500 – 1 000) |
| LoC de TypeScript puro por página _frontend_                        |      **247** | lógica compacta (uso de _signals_ + servicios extraídos + control flow nativo) |

El _backend_ se sitúa en el **cuartil bajo del rango "bien optimizado"** de Spring Boot, gracias al uso correcto de Lombok (evita ~30 % de _boilerplate_ de _getters_/_setters_) y MapStruct (los _mappers_ se generan en _compile-time_ sin contaminar el código fuente). El _frontend_ se mantiene en el rango sano de una SPA con _design system_ propio: la lógica TypeScript es muy compacta (247 LoC por página) y el peso adicional viene del SCSS (8 211 LoC en total), justificado por una identidad visual diferenciada y deliberada (paleta naranja vivo, gradientes radiales, _glow-cards_, _hairlines_ a 1 px) en lugar de tirar de Material o Tailwind y obtener un _look_ genérico.

El volumen total refleja la **ambición funcional del producto** y no acumulación de _boilerplate_ prescindible. Las 18 capacidades implementadas (RBAC contextual con cinco roles por competición, _Server-Sent Events_, mensajería 1-a-1 persistente, _tickets_ de soporte _in-app_, _magic-bytes upload_ a Cloudinary, _design system_ propio con 25 componentes _shared_, tres perfiles de despliegue, panel admin completo con cinco CRUDs, etc.) suman, cada una entre 500 y 3 000 LoC entre _backend_ y _frontend_, hasta los 44 518 LoC totales.

Un único punto a vigilar: la capa _repository_ tiene densidad ligeramente superior al benchmark (114 LoC por entidad frente a las 50 – 80 esperables). Refleja queries optimizadas con `JOIN FETCH` para evitar N+1 en clasificaciones, estadísticas y _bracket_, junto con proyecciones DTO directas para listados de alto tráfico. Algunas podrían refactorizarse a `Specification` o `Criteria API` para reducir LoC, pero se priorizó la legibilidad de la consulta sobre la compacidad del repositorio.

El análisis detallado con conteos por capa, comparativa contra _benchmarks_ y comando de auditoría reproducible está en el documento `2026-05-11-densidad-codigo.md` del repositorio interno del autor.

## 4.2. Planificación

El proyecto se desarrolló entre febrero y mayo de 2026, distribuido en **30 sesiones de trabajo** identificadas (S001..S030) con duración media de unas 3 horas y picos de 5-8 horas en sesiones largas (S016, S024, S028, S030). El cronograma real, registrado sesión a sesión, muestra:

- **Febrero – inicio marzo 2026**: setup técnico y modelado del dominio (Sprint 0-1).
- **Marzo – mediados abril 2026**: implementación funcional inicial del frontend, ciclo descartado y reset, adopción del prototipo Claude Design (D14/D15/D17). Inestabilidad de calendario por requerimientos paralelos del autor (formación interna y proyectos profesionales).
- **Mediados abril – principios mayo 2026**: ráfaga intensa de implementación funcional (F2-F8: layout + auth + competiciones + equipos + jugadores + eventos + calendario + invitaciones + perfil + admin) y fase de pulido F9 (D18 mensajería + SSE, D19 Cloudinary), seguida de auditorías y ciclos de remediación (Sprints 0-5 con re-auditorías).
- **Mayo 2026**: Sprint 6 ampliado (cobertura de tests + suite E2E + manual técnico, D40), tickets de soporte (D37), notificación de partido (D36), cierre editorial de la memoria (D44), preparación de despliegue (Railway backend, Hostinger frontend) y entrega.

La planificación seguida no es una _Gantt_ clásica con dependencias estáticas: cada sesión cierra ejecutando el comando `/save-context`, que actualiza la memoria de estado con la situación real del proyecto, los próximos pasos y eventuales decisiones nuevas; la siguiente sesión arranca leyendo ese resumen, lo que reduce drásticamente el tiempo de re-encuadre y permite ajustar el plan a la realidad descubierta en cada Sprint.

## 4.3. Presupuesto

Estimación de coste total del proyecto si se hubiera realizado bajo modelo profesional. Las cifras se redondean al euro; la tarifa horaria asume el valor de mercado para un perfil junior con CFGS DAM en el momento del proyecto.

### Coste de desarrollo (no facturado al ser proyecto académico)

| Concepto                                                        |  Horas | Tarifa |     Importe |
| --------------------------------------------------------------- | -----: | -----: | ----------: |
| Análisis, diseño y arquitectura                                 |     18 | 28 €/h |       504 € |
| Desarrollo _backend_ (entidades, servicios, controllers, tests) |     32 | 28 €/h |       896 € |
| Desarrollo _frontend_ (features, componentes shared, tests)     |     28 | 28 €/h |       784 € |
| Auditorías y _hardening_ (Sprints 0-5)                          |      6 | 28 €/h |       168 € |
| Documentación (memoria, manual técnico, manual usuario)         |      6 | 28 €/h |       168 € |
| **Total desarrollo año 1**                                      | **90** |        | **2 520 €** |

### Coste operativo recurrente (infraestructura)

| Servicio                                             | Plan      | Coste mensual | Coste anual |
| ---------------------------------------------------- | --------- | ------------: | ----------: |
| Hosting compartido Hostinger (frontend + email + BD) | Premium   |           5 € |        60 € |
| Railway _hobby_ (backend Java)                       | Hobby     |           5 € |        60 € |
| Cloudinary (CDN imágenes)                            | Free tier |           0 € |         0 € |
| Dominio compapptition.com (`.com`)                   | Anual     |             — |        12 € |
| **Total infraestructura año 1**                      |           |      **10 €** |   **132 €** |

### Coste de mantenimiento estimado (post-deploy)

| Concepto                               | Horas/mes | Tarifa | Importe año |
| -------------------------------------- | --------: | -----: | ----------: |
| Soporte usuarios + atención de tickets |         3 | 28 €/h |     1 008 € |
| Pequeñas correcciones (bug fixes)      |         2 | 28 €/h |       672 € |
| **Total mantenimiento año 1**          |     **5** |        | **1 680 €** |

### Total coste de propiedad (TCO) año 1

| Bloque                     |     Importe |
| -------------------------- | ----------: |
| Desarrollo inicial         |     2 520 € |
| Infraestructura recurrente |       132 € |
| Mantenimiento              |     1 680 € |
| **TCO año 1**              | **4 332 €** |

### Modelo de ingresos en versión 0.0.1

La versión actual es **beta privada gratuita**. No se cobra a usuarios. Los ingresos son nulos por diseño. Si en una versión futura el producto se monetiza, las opciones razonables serían: (a) suscripción del organizador de competición (~5 €/mes por competición activa, con primer torneo gratis), o (b) modelo _freemium_ con límites de equipos por competición y _tier_ premium para competiciones grandes. Cualquier monetización requiere registro como autónomo y emisión de facturas, lo que excede el alcance académico actual.

## 4.4. Entorno de trabajo (tecnologías de desarrollo y herramientas)

| Categoría                  | Herramientas                                                                                                                                                                                                                                                       |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Lenguajes**              | Java 21 LTS, TypeScript 5.9, SQL (MySQL 8 dialect)                                                                                                                                                                                                                 |
| **Frameworks backend**     | Spring Boot 4.0.2, Spring Security, Spring Data JPA, Spring Mail, Spring Validation                                                                                                                                                                                |
| **Librerías backend**      | MapStruct 1.6.3 (mapeo DTO ↔ entidad), Lombok (boilerplate), JJWT 0.12.6 (firma HS512), Bucket4j (rate limit), Cloudinary SDK                                                                                                                                      |
| **Frameworks frontend**    | Angular 21.2 (standalone components, signals, zoneless), FullCalendar 6. Sistema de diseño propio implementado íntegramente en SCSS con tokens CSS (variables); sin Tailwind ni librerías de utilidades CSS.                                                       |
| **Base de datos**          | MySQL 8.x sobre InnoDB, codificación `utf8mb4`, Hostinger compartido como proveedor                                                                                                                                                                                |
| **Build**                  | Maven 3.8+ (con wrapper `mvnw`) para backend, `@angular/build` (esbuild) para frontend, npm 11                                                                                                                                                                     |
| **Tests**                  | JUnit 5 + Mockito + AssertJ (backend), Karma 6.4 + Jasmine 6 + ChromeHeadless (frontend unit), Playwright 1.59 + Mailpit (frontend E2E), Newman + Postman (API)                                                                                                    |
| **Documentación generada** | maven-javadoc-plugin 3.10.1 (Javadoc), Compodoc 1.2.1 (TypeDoc para Angular)                                                                                                                                                                                       |
| **Imágenes**               | Cloudinary (CDN con transformaciones por URL)                                                                                                                                                                                                                      |
| **Email**                  | SMTP Hostinger compartido (cuenta `no-reply@compapptition.com` operativa, `contacto@marionaya.com` legal)                                                                                                                                                          |
| **Despliegue**             | Railway _hobby_ (backend) con auto-deploy desde GitHub, Hostinger compartido (frontend bundle estático)                                                                                                                                                            |
| **IDE / editor**           | Visual Studio Code para frontend y documentación, IntelliJ IDEA Community para backend                                                                                                                                                                             |
| **Control de versiones**   | Git con repositorios en GitHub (tres repositorios públicos)                                                                                                                                                                                                        |
| **Sistema agéntico**       | Claude Code (Anthropic CLI), modelos Opus 4.7 (sesiones largas) y Haiku 4.5 (utilidad). Trece agentes especializados, diez comandos _slash_, tres reglas globales y diez _skills_, declarados en `.claude/` del repositorio interno del autor. La versión refactorizada con _handoffs_ por plantilla se publica en `compapptition-docs/.claude-system/` bajo licencia MIT.            |
| **Otras herramientas**     | Postman + Newman para colecciones REST, Docker Desktop (perfil test E2E), phpMyAdmin (gestión BD Hostinger), pandoc (memoria → Word)                                                                                                                               |

---

# 5. Diseño e implementación de la base de datos

## 5.1. Diseño conceptual (diagrama ER)

El modelo relacional comprende **25 entidades JPA** distribuidas en seis "islas" temáticas:

| Isla                      | Entidades                                                                                       | Función                                                                                                                                                                      |
| ------------------------- | ----------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identidad y acceso**    | `Usuario`, `Rol`, `UsuarioRolCompeticion`, `RefreshToken`, `PasswordResetToken`                 | Cuentas, roles por competición, _refresh_ tokens persistidos, tokens de recuperación.                                                                                        |
| **Competición**           | `Competicion`, `ConfiguracionCompeticion`, `CompeticionEquipo`, `Clasificacion`                 | Cabecera de competición + parámetros (puntos por victoria, número de grupos…) + relación con equipos inscritos + estado de la clasificación.                                 |
| **Estructura deportiva**  | `Deporte`, `Equipo`, `Jugador`, `EquipoJugador`, `EquipoManager`, `SolicitudVinculacionJugador` | Catálogo de deportes, equipos públicos/privados, jugadores con vínculo opcional a `Usuario`, tablas puente para jugadores y managers, flujo de doble validación al vincular. |
| **Actividad**             | `Evento`, `EventoEquipo`, `EstadisticaJugadorEvento`, `TipoEstadistica`                         | Partidos programados con dos equipos por evento + estadísticas individuales por jugador y tipo configurable por deporte.                                                     |
| **Comunicación**          | `Conversacion`, `Mensaje`, `Notificacion`                                                       | Mensajería 1-a-1 (conversación + mensajes ordenados) + notificaciones in-app con tipo y _payload_.                                                                           |
| **Soporte y transversal** | `Ticket` (+ enum `EstadoTicket`), `Invitacion`, `LogModificacion`                               | Sistema de soporte, invitaciones por email/username con _token_ y caducidad, log auditoría de modificaciones.                                                                |

El diagrama ER textual completo con cardinalidades, _foreign keys_ y claves únicas vive en `compapptition-docs/docs/70-diagramas/er-diagram.md` del repositorio público de documentación. La sección "Mapa de entidades" del manual técnico amplía cada relación con su justificación de diseño.

## 5.2. Normalización y diseño lógico (tablas y relaciones)

El esquema cumple la **tercera forma normal (3FN)**: cada tabla representa una entidad coherente, las claves primarias son `BIGINT AUTO_INCREMENT` y las dependencias funcionales no transitivas se aíslan en tablas puente.

**Tablas puente** que materializan relaciones N:M con datos propios:

- `usuario_rol_competicion` (`usuario_id`, `competicion_id`, `rol_id`) — un usuario puede tener distinto rol en distintas competiciones.
- `equipo_jugador` (`equipo_id`, `jugador_id`, `dorsal`, `temporada`) — un jugador puede pertenecer a varios equipos en distintas temporadas, con dorsal específico.
- `equipo_manager` (`equipo_id`, `usuario_id`) — un equipo puede tener varios managers (co-gestión).
- `competicion_equipo` (`competicion_id`, `equipo_id`, `temporada`, `bloqueado`) — inscripción de equipo en competición; el flag `bloqueado` cierra la inscripción tras avanzar de fase.
- `evento_equipo` (`evento_id`, `equipo_id`, `goles`) — un partido tiene dos `evento_equipo`, uno por equipo, con su marcador propio.

**Restricciones de unicidad** clave:

- `usuario.email` UNIQUE — prevención de cuentas duplicadas.
- `usuario.username` UNIQUE — identificador interno único.
- `equipo.codigo_invitacion` UNIQUE (sólo cuando equipo es privado).
- `competicion.codigo_invitacion` UNIQUE (sólo cuando competición es privada).
- `(usuario_id, competicion_id, rol_id)` UNIQUE en la tabla puente de roles — un usuario no puede tener el mismo rol duplicado en una competición.

**Índices secundarios** sobre columnas de filtrado frecuente: `evento.fecha`, `notificacion.destinatario_id + leido`, `mensaje.conversacion_id + fecha`, `ticket.estado`, `ticket.usuario_id`, `log_modificacion.entidad + entidad_id`.

## 5.3. Implementación en SGBD

El SGBD elegido es **MySQL 8.x**, ofrecido por el plan de hosting compartido contratado. La implementación combina dos mecanismos:

- En **desarrollo local**, Hibernate genera el esquema automáticamente con `spring.jpa.hibernate.ddl-auto=update` a partir de las anotaciones JPA. Es ergonómico para iterar sobre el modelo. Cuando hace falta retirar una columna obsoleta (Hibernate `update` no borra columnas), se crea una _migration_ SQL puntual numerada en `docs/planes/migrations/NNN-descripcion.sql` y se aplica manualmente vía phpMyAdmin. Las _migrations_ aplicadas en desarrollo son las numeradas 001 a 006: `001-equipo-creador`, `002-equipo-publico-codigo`, `003-evento-drop-fecha-evento`, `004-usuario-account-lockout`, `005-evento-notificado-partido`, `006-ticket`.
- En **producción**, el esquema se carga desde un único _script_ consolidado `init-prod.sql` (1 125 líneas) que incluye 25 `CREATE TABLE`, 72 `ALTER TABLE` con _primary keys_, índices y _foreign keys_, más datos _seed_ mínimos (1 admin de sistema con _hash_ BCrypt _strength_ 12 + 7 deportes pre-cargados). Hibernate en producción usa `ddl-auto=validate`: arranca sólo si el esquema cuadra, no lo modifica nunca en _runtime_.

La separación dev / prod por dos `.env` (`.env` y `.env.prod`) y dos perfiles Spring (`default` y `prod`) garantiza que un cambio de modelo en desarrollo no impacte producción accidentalmente, y que las credenciales de cada entorno permanezcan aisladas. La cookie de _refresh_ hereda `Secure=true` automáticamente en perfil prod; el CORS se restringe al dominio `https://compapptition.com` con _fail-fast_ al arranque si la configuración contiene `localhost`.

---

# 6. Diseño de interfaz de usuario

El frontend implementa un **sistema de diseño propio** orientado a tres principios: contraste alto en fondo oscuro, paleta accent definida y minimalismo de cromos.

**Paleta y tipografía**

- Color _accent_ primario: `#FF7A1A` (naranja vivo) sobre fondos oscuros radiales (`#0A0A0F` y degradados a `#1A1A2E`).
- Texto principal: `#F5F5F7` (blanco roto), secundario `#A8A8B3`, _muted_ `#6B6B7A`.
- Tipografía sistema (`-apple-system, Segoe UI, Roboto, sans-serif`) para evitar cargas de fuentes externas; jerarquía mediante peso (700/600/500/400) y tamaño con `clamp()` para escalado responsive.

**Sistema de componentes** (organizado por niveles atómicos)

| Nivel                                | Componentes                                                                                                                                    |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Átomos** (`shared/ui/`)            | `avatar`, `button`, `icon`, `position-pill`, `spinner`, `status-dot`, `tabs`, `tag`, `team-crest`                                              |
| **Moléculas** (`shared/molecules/`)  | `confirm-dialog`, `empty-state`, `form-field`, `match-row`, `notch-card`, `page-header`, `search-bar`, `status-tag`, `team-pair`, `toast-host` |
| **Organismos** (`shared/organisms/`) | `calendar-strip`, `cookie-banner`, `image-upload`, `notification-bell`, `playoff-bracket`, `tour-overlay`                                      |
| **Componentes feature**              | `competition-card`, `team-card`, `invitation-card`, `data-table`                                                                               |

**Layouts principales**

- `auth-layout` para las páginas previas a la autenticación (login, registro, recuperar/resetear password) — fondo radial intenso, _card_ central limpia.
- `main-layout` para la app autenticada — _navbar_ fijo arriba con logo, _dropdown_ de ayuda (Tutorial / Manual / Soporte) y _dropdown_ de avatar; contenido fluido; _footer_ con links legales (Privacidad · Aviso Legal · Términos).
- `admin-layout` para el panel de administración — _sidebar_ lateral con seis secciones (Dashboard, Deportes, Tipos estadística, Usuarios, Tickets soporte, Logs), contenido a la derecha. _Sidebar_ muestra _badge_ dinámico con el conteo de tickets pendientes.

**Patrones de interacción**

- _Toasts_ para feedback no bloqueante (`ToastService` + `toast-host` global). Los mensajes vienen mapeados desde el `error.interceptor` para evitar tecnicismos al usuario.
- _Confirm dialogs_ para acciones destructivas (`ConfirmDialogService`) con variante `destructive` que tiñe el botón en rojo.
- _Empty states_ en listados vacíos con CTA para crear el primer recurso.
- _Spinner_ uniforme en cargas largas; _skeleton states_ en listados intermedios.
- _Tour guiado_ opcional invocable desde el _navbar_ (no auto-disparado en primer login para no fricción).

**Responsive**

- _Breakpoint_ principal en 768 px (tablet) y 480 px (móvil pequeño).
- _Inputs_ a 16 px en móvil para evitar zoom automático en iOS.
- _Navbar_ móvil con _hamburger_ y _drawer_ de overlay con _backdrop-filter: blur_.
- Tablas en móvil colapsan a tarjetas verticales (patrón aplicado en `data-table` con CSS Grid).

**Accesibilidad**

- Roles ARIA (`menu`, `menuitem`, `aria-expanded`) en _dropdowns_ y modales.
- _Focus trap_ en confirm-dialog y modales bloqueantes.
- _Skip-link_ para navegación por teclado.
- Contraste cumple WCAG AA en bloques principales (verificado en la re-auditoría de arquitectura _frontend_ posterior al Sprint 5).


---

# 7. Estructura del proyecto: clases y elementos fundamentales del desarrollo

## 7.1. Estructura general

El proyecto se distribuye en **dos repositorios de código** (backend Java y frontend TypeScript) y un **tercer repositorio de documentación pública** (Markdown), todos versionados con Git.

### Backend (`compapptition/api`)

```
api/
├── src/
│   ├── main/
│   │   ├── java/com/compapptition/api/
│   │   │   ├── config/             # Security, CORS, JWT, Async, RateLimit, DataInitializer
│   │   │   ├── controller/         # 17 controllers REST + 1 sólo-tests (TestOnlyController)
│   │   │   ├── service/            # 22 servicios + sub-paquetes calendario/, log/
│   │   │   ├── repository/         # Spring Data JPA repositorios (uno por entidad)
│   │   │   ├── entity/             # 25 entidades JPA + enum EstadoTicket
│   │   │   ├── dto/                # DTOs Simple + Detalle por dominio
│   │   │   ├── request/            # request classes (CrearXxxRequest, ActualizarXxxRequest)
│   │   │   ├── mapper/             # 15 mappers MapStruct
│   │   │   ├── exception/          # excepciones custom + GlobalExceptionHandler
│   │   │   └── scheduler/          # InvitacionScheduler, NotificacionPartidoScheduler
│   │   └── resources/
│   │       ├── application.properties           # común + defaults dev
│   │       ├── application-prod.properties      # overrides prod (ddl-auto=validate, CORS prod)
│   │       ├── application-test.properties      # perfil test E2E
│   │       └── banner.txt
│   └── test/
│       └── java/com/compapptition/api/
│           ├── it/                 # Integration tests con Testcontainers
│           ├── mapper/             # Unit tests de mappers MapStruct
│           ├── service/            # Unit tests de servicios
│           └── util/               # BaseUnitTest, BaseRepositoryIT, BaseIntegrationTest
├── postman/                        # Colección REST + environment + guía
├── pom.xml
├── mvnw / mvnw.cmd                 # Maven wrapper
├── .env.example                    # Plantilla de variables (sin valores reales)
├── docker-compose.test.yml         # MySQL + Mailpit para suite E2E del frontend
├── Procfile                        # Comando de arranque para Railway
└── system.properties               # java.runtime.version=21 para Railway
```

### Frontend (`compapptition/front-web`)

Estructura **feature-based** con carpetas independientes por área funcional:

```
front-web/
├── src/
│   ├── app/
│   │   ├── core/                   # transversal sin deps entre features
│   │   │   ├── config/             # contact emails, feature flags
│   │   │   ├── guards/             # auth.guard, admin.guard, guest.guard
│   │   │   ├── http/               # api-error.model, pageable, with-api-retry
│   │   │   ├── interceptors/       # auth, error, refresh (single-flight)
│   │   │   ├── models/             # tipos compartidos por dominio (Simple + Detalle)
│   │   │   └── services/           # auth, image-upload, notification, tour
│   │   ├── features/               # 14 features standalone con rutas lazy
│   │   │   ├── admin/              # dashboard, sports, stat-types, users, logs
│   │   │   ├── auth/               # login, register, forgot/reset password
│   │   │   ├── competitions/
│   │   │   ├── dashboard/
│   │   │   ├── events/
│   │   │   ├── invitations/
│   │   │   ├── legal/              # privacidad, aviso-legal, términos
│   │   │   ├── matches/
│   │   │   ├── messages/           # inbox + conversation
│   │   │   ├── notifications/
│   │   │   ├── players/
│   │   │   ├── profile/
│   │   │   ├── teams/
│   │   │   └── tickets/            # lista, nuevo, detalle (dual-mode user/admin)
│   │   ├── layout/                 # auth-layout, main-layout, navbar, footer
│   │   ├── shared/                 # ui (átomos), molecules, organisms, services, utils
│   │   ├── app.config.ts
│   │   ├── app.routes.ts
│   │   └── app.ts
│   ├── environments/               # environment.ts + environment.prod.ts
│   ├── styles.scss                 # tokens CSS globales + design system propio
│   └── test.ts                     # entry Karma (excluido de tsconfig.app.json)
├── e2e/
│   ├── fixtures/                   # ApiHelpers, MailpitClient, UiHelpers
│   └── flows/                      # 10 specs Playwright
├── public/
│   ├── manual-usuario.html         # Manual standalone publicado en /manual-usuario.html
│   └── .htaccess                   # SPA fallback + cache + headers seguridad para Hostinger
├── angular.json
├── package.json
├── playwright.config.ts
├── karma.conf.js
└── DEPLOY.md                       # Runbook deploy frontend → Hostinger
```

## 7.2. Clases y elementos fundamentales

### Entidades JPA principales (backend)

| Entidad        | Atributos clave                                                                                                 | Relaciones                                                                                 |
| -------------- | --------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `Usuario`      | username, email, password (BCrypt), nombre, apellidos, activo, esAdminSistema, intentosFallidos, bloqueadoHasta | OneToMany → `UsuarioRolCompeticion`, OneToOne → `Jugador`, OneToMany → `EquipoManager`     |
| `Competicion`  | nombre, deporte_id, formato (enum), estado (enum), publica, codigoInvitacion, fechaInicio/Fin, configuracion_id | OneToMany → `CompeticionEquipo`, OneToMany → `Evento`, OneToMany → `UsuarioRolCompeticion` |
| `Equipo`       | nombre, escudoUrl, publico, codigoInvitacion, creador_id, deporte_id                                            | OneToMany → `EquipoJugador`, OneToMany → `EquipoManager`                                   |
| `Jugador`      | nombre, apellidos, fechaNacimiento, fotoUrl, usuario_id (opcional)                                              | ManyToMany → `Equipo` vía `EquipoJugador`                                                  |
| `Evento`       | competicion_id, fecha, jornada, fase, estado, notificadoPartido                                                 | OneToMany → `EventoEquipo` (siempre 2), OneToMany → `EstadisticaJugadorEvento`             |
| `Conversacion` | usuarioA_id, usuarioB_id, fechaUltimoMensaje                                                                    | OneToMany → `Mensaje`                                                                      |
| `Mensaje`      | conversacion_id, autor_id, contenido, fecha, leido                                                              | ManyToOne → `Conversacion`, ManyToOne → `Usuario`                                          |
| `Ticket`       | usuario_id, asunto, descripcion, estado (enum), fechaCreacion, fechaActualizacion                               | ManyToOne → `Usuario`                                                                      |

### Servicios principales (backend)

| Servicio              | Responsabilidad                                                                           | Dependencias clave                                                                                   |
| --------------------- | ----------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `AuthService`         | Registro, login, refresh, logout, recuperación password, account lockout                  | `UsuarioRepository`, `RefreshTokenRepository`, `JwtService`, `BCryptPasswordEncoder`, `EmailService` |
| `RbacService`         | Resolución de roles por competición; expone métodos invocables desde `@PreAuthorize` SpEL | `UsuarioRolCompeticionRepository`                                                                    |
| `CompeticionService`  | CRUD de competiciones + transiciones de estado + asignación de roles                      | `CompeticionRepository`, `RbacService`, `LogModificacionRepository`                                  |
| `CalendarioService`   | Generador de calendario (delega en strategies por formato)                                | `EventoRepository`, generadores de cada formato                                                      |
| `NotificacionService` | Mantiene `Map<Long, SseEmitter>` por usuario, envía notificaciones SSE                    | `NotificacionRepository`                                                                             |
| `MensajeriaService`   | Conversaciones 1-a-1, persistencia + envío vía `NotificacionService`                      | `ConversacionRepository`, `MensajeRepository`, `NotificacionService`                                 |
| `CloudinaryService`   | Upload server-side autenticado con validación de tipo + magic bytes                       | Cloudinary SDK                                                                                       |
| `EmailService`        | Envío asíncrono de emails (`@Async`) con plantillas HTML                                  | `JavaMailSender`, plantillas                                                                         |
| `TicketService`       | CRUD de tickets + cambio de estado + notificaciones a admin (email + SSE)                 | `TicketRepository`, `EmailService`, `NotificacionService`                                            |

### Servicios principales (frontend)

| Servicio               | Responsabilidad                                                                                                     |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `AuthService`          | Login, refresh, logout, gestión del JWT en localStorage, _signal_ `currentUser` reactivo                            |
| `NotificationService`  | Conexión SSE a `/notificaciones/stream`, _signal_ `notificaciones` reactivo                                         |
| `ImageUploadService`   | Sube archivo al backend → recibe URL Cloudinary                                                                     |
| `TourService`          | Inicia tour guiado según ruta actual; consulta `TOUR_REGISTRY`                                                      |
| `ToastService`         | Cola de toasts con auto-dismiss configurable                                                                        |
| `ConfirmDialogService` | Diálogo modal de confirmación con variante destructive                                                              |
| Servicios por feature  | 13 servicios 1-a-1 con controllers backend (CompeticionService, EquipoService, EventoService, JugadorService, etc.) |

### Guards e interceptores (frontend)

- `auth.guard` — exige sesión válida, redirige a `/auth/login` si no hay token o caducó.
- `admin.guard` — exige `esAdminSistema=true`, redirige a `/app/dashboard` con toast de error si no.
- `guest.guard` — sólo en login/register; redirige a `/app/dashboard` si ya hay sesión.
- `auth.interceptor` — añade `Authorization: Bearer <token>` a peticiones a `apiUrl`, no a otros dominios.
- `error.interceptor` — mapea errores HTTP a mensajes user-friendly y los emite vía `ToastService`.
- `refresh.interceptor` — _single-flight_: cuando una petición devuelve 401, dispara `/auth/refresh` y retiene las demás hasta que el nuevo token esté disponible.

---

# 8. Pruebas

## 8.1. Pirámide de pruebas

El proyecto cubre las tres capas de la pirámide de tests:

| Capa                           | Herramientas                                                          | Cantidad                                       | Resultado                                                         |
| ------------------------------ | --------------------------------------------------------------------- | ---------------------------------------------- | ----------------------------------------------------------------- |
| **Unit + integración backend** | JUnit 5 + Mockito + AssertJ + Testcontainers (MySQL real para flujos) | 200                                            | 200 / 200 ✅                                                      |
| **Unit frontend**              | Karma 6.4 + Jasmine 6 + ChromeHeadless                                | 219                                            | 219 / 219 ✅                                                      |
| **End-to-end (E2E)**           | Playwright 1.59 + Mailpit + perfil `test` del backend con BD aislada  | 14 ejecutables                                 | 14 / 14 ✅ (3 _skipped_ esperando _helpers_ de _seed_ para 0.0.2) |
| **API REST**                   | Postman + Newman                                                      | colección con cobertura de los flujos críticos | OK                                                                |

**Cobertura unit del frontend** medida con umbrales bloqueantes en `karma.conf.js`:

| Métrica    | Umbral |   Real |
| ---------- | -----: | -----: |
| Statements |    80% | 84.87% |
| Branches   |    60% | 62.93% |
| Functions  |    78% | 81.32% |
| Lines      |    80% | 86.19% |

Los umbrales actúan como _ratchet_: cualquier _commit_ que reduzca la cobertura por debajo de los mínimos rompe el _build_.

## 8.2. Auditorías como capa adicional de calidad

Más allá de los _tests_ automatizados, el proyecto incorpora un mecanismo distintivo: **auditorías recurrentes ejecutadas por agentes especializados**, descritas en §4.1 (subsección "Metodología IA-céntrica"). Las auditorías producen informes en `docs/auditorias/` con hallazgos clasificados por severidad (crítico, alto, medio, bajo) y trazabilidad explícita auditoría → decisión → Sprint de cierre.

|   # | Foco                                               | Tipo     | Veredicto al cierre |
| --: | -------------------------------------------------- | -------- | :-----------------: |
|   1 | Arquitectura _backend_                             | Original |         🟢          |
|   2 | Arquitectura _frontend_                            | Original |         🟢          |
|   3 | Seguridad _backend_                                | Original |         🟢          |
|   4 | Seguridad _frontend_                               | Original |         🟢          |
|   5 | _Endpoints_ en uso (A4)                            | Análisis |         n/a         |
|   6 | Re-auditoría seguridad post-Sprint 0               | Re-audit |         🟢          |
|   7 | Re-auditoría seguridad post-Sprint 1               | Re-audit |         🟢          |
|   8 | Re-auditoría seguridad post-Sprint 2               | Re-audit |         🟢          |
|   9 | Re-auditoría seguridad post-Sprint 4               | Re-audit |         🟢          |
|  10 | Re-auditoría seguridad _frontend_ post-Sprint 4    | Re-audit |         🟢          |
|  11 | Re-auditoría arquitectura _backend_ post-Sprint 3  | Re-audit |         🟢          |
|  12 | Re-auditoría arquitectura _backend_ post-Sprint 5  | Re-audit |         🟢          |
|  13 | Re-auditoría arquitectura _frontend_ post-Sprint 5 | Re-audit |         🟢          |

Cinco hallazgos no críticos quedan diferidos al _roadmap_ post-defensa, todos registrados con justificación explícita y no como omisiones: el refactor de los dos _god-services_ del _backend_ (`EventoService` con 884 LoC y `CompeticionService` con 715 LoC) por el riesgo de regresión frente al valor incremental antes de defensa; la reducción del `CascadeType.ALL` a `{PERSIST, MERGE}` con introducción de _soft-delete_ generalizado en JPA, riesgo teórico sin _exploit_ activo en producción _beta_; la re-verificación del email al cambiarlo, una mejora de _defense in depth_ sin impacto en la integridad de la cuenta; y la unificación de los mensajes de error en el _endpoint_ de registro, que actualmente diferencia "_username_ duplicado" de "email duplicado" y permite enumeración de cuentas a un atacante motivado.

## 8.3. Cumplimiento legal verificado

- **RGPD**: Política de Privacidad publicada en `/legal/privacidad`. Responsable identificado (Mario Naya de Luis). Cesionarios declarados (Cloudinary EE. UU. con DPA estándar, Hostinger UE). Plazo de conservación documentado. Derechos ARCO + portabilidad indicados.
- **LSSI-CE**: Aviso Legal en `/legal/aviso-legal` con titularidad, naturaleza académica del servicio, limitación de responsabilidad, propiedad intelectual y jurisdicción aplicable.
- **Cookies**: _Banner_ informativo en primer acceso (no consent layer porque no se usan cookies de tracking ni analytics, sólo cookie HttpOnly funcional para _refresh token_).
- **Términos de Uso**: aceptación obligatoria al registrarse mediante checkbox vinculado a `/legal/terminos`.

---

# 9. Generación del JavaDoc

El backend se documenta automáticamente con **Javadoc** generado por el plugin `maven-javadoc-plugin 3.10.1`, configurado en `pom.xml`:

```xml
<plugin>
    <artifactId>maven-javadoc-plugin</artifactId>
    <version>3.10.1</version>
    <configuration>
        <source>21</source>
        <doclint>none</doclint>
        <failOnError>false</failOnError>
        <show>protected</show>
        <windowtitle>Compapptition API · documentación técnica</windowtitle>
        <doctitle>Compapptition API · v${project.version}</doctitle>
        <bottom>TFG · Mario Naya de Luis · 2026</bottom>
    </configuration>
</plugin>
```

**Generación local**:

```bash
cd ~/Desktop/compapptition/api
./mvnw javadoc:javadoc
# Salida: target/reports/apidocs/index.html (≈ 8 MB / 559 ficheros HTML)
```

**Generación de JAR autocontenido** (entregable offline):

```bash
./mvnw javadoc:jar
# Salida: target/api-0.0.1-SNAPSHOT-javadoc.jar (descomprimir y abrir index.html)
```

**Publicación online** (planificada como línea pre-defensa): un workflow de GitHub Actions en el repositorio `compapptition/api` ejecuta `mvn javadoc:javadoc` en cada _push_ a `main` y publica la salida en GitHub Pages, accesible en `https://marionaya.github.io/api/`. Esto permite enlazar la documentación generada desde esta memoria sin mantener manualmente _snapshots_ de archivos.

**Frontend equivalente: Compodoc**

El equivalente para el frontend Angular es **Compodoc**, que genera documentación HTML navegable a partir del _typedoc_ + comentarios JSDoc:

```bash
cd ~/Desktop/compapptition/front-web
npm run compodoc           # Salida: documentation/ (≈ 16 MB / 287 ficheros)
npm run compodoc:serve     # Sirve en http://localhost:8080
```

Compodoc autodetecta servicios, componentes, módulos, rutas y dependencias del proyecto Angular, generando una vista navegable con dependencias graficadas. Se publica en GitHub Pages del repositorio frontend siguiendo el mismo patrón que el Javadoc del backend.

---

# 10. Generación y descripción de ejecutables

## 10.1. Backend (JAR ejecutable)

El backend se empaqueta como **JAR autocontenido** con Spring Boot Maven Plugin (_fat JAR_ con todas las dependencias incluidas):

```bash
cd ~/Desktop/compapptition/api
./mvnw clean package            # genera target/api-0.0.1-SNAPSHOT.jar (~50 MB)
java -jar target/api-0.0.1-SNAPSHOT.jar --spring.profiles.active=prod
```

El JAR incluye Tomcat embebido y arranca en el puerto 8080 por defecto (sobreescribible con `--server.port=$PORT`, lo que aprovecha Railway al inyectar `$PORT` dinámicamente).

**Variables de entorno requeridas** para el arranque en perfil prod (16 variables):

```
SPRING_PROFILES_ACTIVE=prod
DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASS
JWT_SECRET (256 bits BASE64), JWT_ACCESS_TOKEN_EXPIRATION, JWT_REFRESH_TOKEN_EXPIRATION
MAIL_HOST, MAIL_PORT, MAIL_USERNAME, MAIL_PASSWORD
SUPPORT_ADMIN_EMAIL
FRONTEND_URL (debe coincidir con el origen del frontend desplegado, sin localhost)
CLOUDINARY_CLOUD_NAME, CLOUDINARY_API_KEY, CLOUDINARY_API_SECRET, CLOUDINARY_FOLDER
```

**Despliegue en Railway** (plan _hobby_ €5/mes):

1. `Procfile` y `system.properties` en la raíz del repo definen comando de arranque y versión Java 21.
2. Railway detecta automáticamente Spring Boot Maven (Nixpacks autodetect) y compila con `mvn package`.
3. Conexión del repo desde el panel Railway (Deploy from GitHub → `MarioNaya/api`).
4. Variables de entorno se setean en el panel Railway → pestaña Variables.
5. Cada `git push` a `main` dispara un nuevo build + deploy automático.
6. SSL automático (Let's Encrypt) al asignar el dominio personalizado `api.compapptition.com` mediante CNAME desde DNS de Hostinger.

## 10.2. Frontend (bundle estático)

El frontend se compila a un _bundle_ estático servible por cualquier servidor HTTP:

```bash
cd ~/Desktop/compapptition/front-web
npm run build
# Salida: dist/compapptition-front-web/browser/ (≈ 1.3 MB total, 0 source maps en prod)
```

El _bundle_ incluye:

- `index.html` (≈ 27 KB) con CSP meta y enlaces a chunks hasheados.
- ~80 chunks `chunk-XXXXXXXX.js` y `chunk-XXXXXXXX.css` con _hash_ en el nombre.
- `manual-usuario.html` (≈ 37 KB) servido como asset estático.
- `.htaccess` (≈ 6 KB) con _fallback_ SPA, headers de cache y headers de seguridad para Apache de Hostinger.
- Imágenes y fuentes en `assets/` con cache largo.

**Despliegue en Hostinger compartido**:

1. Subida del contenido de `dist/compapptition-front-web/browser/` a `public_html/` mediante File Manager o FTP.
2. El `.htaccess` configura _rewrite_ para _fallback_ SPA: cualquier ruta que no sea fichero físico cae a `index.html`, dejando que Angular Router se encargue del routing.
3. Excepción: `/manual-usuario.html` se sirve tal cual (asset estático).
4. SSL Let's Encrypt activado desde el panel Hostinger → SSL → Instalar SSL.
5. DNS: registro `A` `compapptition.com` → IP del hosting; CNAME `api.compapptition.com` → URL de Railway.

El runbook completo de deploy del frontend vive en `front-web/DEPLOY.md` con verificaciones post-deploy (`curl` a rutas SPA + asset estático + headers de seguridad presentes).

## 10.3. Suite E2E reproducible

La suite _end-to-end_ del frontend requiere arrancar localmente:

1. Backend con perfil `test` (`mvn spring-boot:run -Dspring-boot.run.profiles=test`).
2. Servicios Docker (MySQL puerto 3307 + Mailpit) vía `docker compose -f docker-compose.test.yml up -d` desde el repo backend.
3. Frontend en `localhost:4200` (`npm start`).
4. `npm run e2e` ejecuta los 14 _flows_ de Playwright contra la app real.

El perfil `test` del backend activa el `TestOnlyController` (anotado con `@Profile("test")`) que expone un endpoint `/test-only/reset` para limpiar la BD entre tests con `TRUNCATE` + reseed del admin canónico. Doble defensa: anotación `@Profile("test")` + chequeo en SecurityConfig que sólo permite `/test-only/**` cuando el perfil activo es `test`.

---

# 11. Manual de usuario

El manual de usuario completo es un **documento HTML _standalone_ con tema claro** que se sirve junto a la aplicación en `https://compapptition.com/manual-usuario.html` y se incluye en el bundle (≈ 37 KB). Está accesible:

- Desde el _navbar_ principal de la app: _dropdown_ "Ayuda" → "Manual de usuario" (abre en pestaña nueva).
- Desde el _dropdown_ del avatar: ítem "Manual de usuario".
- Directamente por URL: `https://compapptition.com/manual-usuario.html` (no requiere autenticación).

**Estructura del manual**

1. Bienvenida y para qué sirve Compapptition.
2. Inicio rápido (registro, primer login, dashboard).
3. Crear mi primera competición (liga / _playoff_ / mixta).
4. Gestionar equipos y jugadores.
5. Calendario y partidos (programar, cargar resultado, eventos por jugador).
6. Estadísticas y clasificación.
7. Mensajería 1-a-1 y notificaciones (SSE en tiempo real).
8. Perfil y configuración.
9. Invitaciones por email.
10. FAQ (errores frecuentes, qué hacer si…).
11. Contacto y soporte (sistema de tickets in-app + email de soporte).

**Diferenciación visual** intencional respecto a la app: tema claro (fondo `#FFFFFF`/`#F8F4EE`, texto `#1A1A1A`, _accent_ `#FF7A1A` en _headers_) frente al tema oscuro de la app, para que el lector tenga clara separación entre "estoy leyendo documentación" y "estoy usando la app". Sin frameworks JS — sólo HTML + CSS inline + anclas internas + `<details>` para FAQ. Imprimible decentemente desde el navegador (Chromium → Print → PDF).

La versión anterior del manual (febrero 2026, pre-Sprint F9 / pre-mensajería / pre-Cloudinary) se conserva como `archive/manuales-legacy/MANUAL_USUARIO.legacy-feb2026.md` en el repo público de documentación con encabezado "[LEGACY · NO USAR]" para preservar trazabilidad documental.

---

# 12. Desarrollo evolutivo de la aplicación

_Roadmap_ de evolución del producto desde la versión 0.0.1 entregada hacia un producto comercial. Lo aplazado responde a selección consciente de alcance para entregar una _beta_ defendible en plazo, no a falta de criterio técnico.

## 12.1. Capa de testing y calidad

- **Cierre de los 3 tests E2E _skipped_** (esperando _helpers_ de seed para 0.0.2).
- **Refactor de god-services** del _backend_ (`EventoService`, 884 LoC; `CompeticionService`, 715 LoC), diferido por riesgo de regresión frente al valor incremental antes de defensa. Desacoplar en colaboradores especializados (extracción de _checkers_, _strategies_ y _builders_).
- **Auditoría de accesibilidad WCAG 2.2 AA completa**: navegación por teclado exhaustiva, contraste, lectores de pantalla, _focus traps_ en modales.
- **Visual regression testing** (Chromatic / Percy / Playwright snapshots) sobre componentes clave del design system.

## 12.2. Capa de operaciones / DevOps

- **Pipeline CI/CD completo** (planificado para entregarse antes de defensa): GitHub Actions con build + tests + deploy automatizado a Railway (backend) y Hostinger (frontend) + workflows de Javadoc/Compodoc → GitHub Pages.
- **Observabilidad de producción**: APM (Sentry / New Relic / Datadog) para errores y performance, métricas con Prometheus + dashboard Grafana, trazas distribuidas con OpenTelemetry.
- **Alerting + on-call dashboard** — alertas por Slack/Telegram sobre 5xx sostenido, latencia P99 alta, lockouts masivos, errores SMTP.
- **BDR automatizado** — `mysqldump` programado, retención 30 días, prueba de restauración trimestral documentada.
- **Migrations versionadas** con Flyway o Liquibase — sustituir el sistema actual de scripts SQL numerados manuales.
- **Containerización con Docker + docker-compose** — facilita reproducibilidad local y abre la puerta a orquestación si el producto crece.

## 12.3. Capa de seguridad (deuda diferida + extensión)

- **Cerrar los tres hallazgos diferidos de auditoría**: reducción de `CascadeType.ALL` a `{PERSIST, MERGE}` con _soft-delete_ generalizado (arquitectura _backend_); exigir re-verificación del email al cambiarlo; unificar el mensaje de error de `/auth/registro` para que no diferencie _username_ duplicado de email duplicado (cierra enumeración de cuentas).
- **SPF / DKIM / DMARC en dominio Hostinger** completo y verificado.
- **Pen-test externo** — auditoría de un tercero independiente sobre el deploy beta.
- **Rate limit por usuario autenticado**, no sólo por IP — Bucket4j ya está integrado, sólo falta clave por _subject_.
- **Refresh token rotation con familia** — detectar reuso de refresh tokens para invalidar la familia entera.
- **2FA opcional** (TOTP por app autenticadora estilo Google Authenticator).
- **Migración a _signed direct upload_ de Cloudinary** — el _backend_ dejaría de proxar bytes; el _frontend_ subiría directamente a Cloudinary con una firma corta emitida por el _backend_. Trade-off discutido en §4.1 (Fase 5) y D43.

## 12.4. Capa de producto

- **Frontend mobile Ionic** (Fase 4 nunca iniciada en este módulo) — la app web ya está montada para reaprovechar capa de servicios; queda construir páginas Ionic con `NgModule` (D17 marcaba este patrón) y empaquetar para Android/iOS vía Capacitor.
- **Tour tutorial extendido** — el `TourService` actual tiene un _registry_ pequeño; ampliarlo a más rutas y añadir flag `tour_completed` en `Usuario` para que se dispare automáticamente en primer login.
- **Internacionalización i18n** — el frontend tiene `LOCALE_ID 'es'` cableado; abrir a inglés y catalán implicaría `@angular/localize` + extracción de strings + traducción.
- **Notificaciones push** — extender el actual SSE con Web Push API (browser) y FCM (móvil cuando exista app Ionic).
- **Multi-tenancy real** — convertir a SaaS implica modelo `Organizacion` con aislamiento de datos por _tenant_, planes, _billing_.
- **Plantillas de competición** — guardar configuraciones reutilizables.
- **Exportación de datos** (CSV/PDF de clasificaciones, calendarios, estadísticas) — además de utilidad de producto, refuerza el derecho de portabilidad RGPD.
- **Integración con calendarios externos** (`.ics export` de partidos para Google/Apple/Outlook Calendar).

## 12.5. Capa de IA y desarrollo (lo que conecta con el perfil profesional)

- **Empaquetar el sistema de agentes como framework reutilizable**: extraer `.claude-system/` a un repositorio independiente, parametrizable por proyecto. Conecta naturalmente con `Choreon-framework` y `Task-aware-pointer`.
- **Sistema de evaluación automática de salida de agentes** (_evals_) — validar que cada agente produce output en el formato esperado, con _assertions_ de calidad medibles.
- **Pipeline de auditorías programadas** — los agentes auditores ejecutándose en CI sobre cada PR, no sólo manualmente al final de un Sprint.
- **Memoria estructurada del proyecto en formato consultable** (vector store sobre `decisiones/` + `auditorias/` + `planes/`) para que sesiones futuras consulten antes de proponer cambios.

---

# 13. Bibliografía y documentación de referencia

Referencias agrupadas por categoría.

**Documentación técnica oficial**

- Spring Boot 4 Reference Documentation. Pivotal Software / VMware. <https://docs.spring.io/spring-boot/>
- Angular Documentation. Google. <https://angular.dev>
- MapStruct: Java bean mappings, the easy way! <https://mapstruct.org/documentation/>
- JJWT: Java JWT — JSON Web Token for Java and Android. <https://github.com/jwtk/jjwt>
- Bucket4j Documentation. <https://bucket4j.com/>
- Cloudinary Programmable Media Documentation. <https://cloudinary.com/documentation>
- Testcontainers for Java. <https://java.testcontainers.org/>
- Playwright Documentation. <https://playwright.dev/docs/intro>

**Estándares y normativa**

- OWASP Top 10 — 2021. The Open Worldwide Application Security Project.
- OWASP Application Security Verification Standard (ASVS) v4.0.3.
- Reglamento (UE) 2016/679 del Parlamento Europeo y del Consejo, de 27 de abril de 2016, relativo a la protección de las personas físicas en lo que respecta al tratamiento de datos personales (RGPD).
- Ley Orgánica 3/2018, de 5 de diciembre, de Protección de Datos Personales y garantía de los derechos digitales (LOPDGDD).
- Ley 34/2002, de 11 de julio, de servicios de la sociedad de la información y de comercio electrónico (LSSI-CE).
- W3C Web Content Accessibility Guidelines (WCAG) 2.1.

**Literatura sobre desarrollo asistido por IA**

- Anthropic. _Building effective agents_. <https://www.anthropic.com/engineering/building-effective-agents>
- Anthropic. _Claude Code documentation_. <https://docs.claude.com/en/docs/claude-code/>
- Weng, L. _LLM Powered Autonomous Agents_. <https://lilianweng.github.io/posts/2023-06-23-agent/>
- Willison, S. Ensayos diversos sobre desarrollo asistido por LLM. <https://simonwillison.net/>
- Huyen, C. _AI Engineering: Building Applications with Foundation Models_. O'Reilly, 2025.
- Schmid, P. Artículos diversos sobre sistemas agénticos. <https://www.philschmid.de/>

**Sistemas agénticos y memoria persistente**

- Cline. _Memory Bank documentation_. <https://docs.cline.bot/>
- mem0 documentation. <https://docs.mem0.ai/>
- Anthropic. _Model Context Protocol (MCP) specification_. <https://modelcontextprotocol.io/>

**Comparativas y casos de aplicaciones similares**

- TeamSnap. <https://www.teamsnap.com/> (consultado en abril 2026).
- LeagueApps. <https://www.leagueapps.com/> (consultado en abril 2026).
- SportEasy. <https://www.sporteasy.net/> (consultado en abril 2026).

---

# Anexos

## Anexo A. Catálogo extendido de requisitos

Subset representativo de los requisitos funcionales (RF) y no funcionales (RNF) que han guiado la implementación de 0.0.1.

- **Estado:** I (implementado), D (diferido a _roadmap_ post-defensa), R (reservado a 0.0.2).
- **Prioridad:** A (alta), M (media), B (baja).
- **Verificación:** T (test), A (auditoría), M (smoke manual).

### A.1. Requisitos funcionales

#### Autenticación y cuentas (RF-AUT)

| ID        | Requisito                                                                                                                                             | Prio | Estado | Verif. |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | :--: | :----: | :----: |
| RF-AUT-01 | El usuario puede registrarse con _username_, email y contraseña sujetos a validación (8+ caracteres, una mayúscula, un dígito).                       |  A   |   I    |  T, A  |
| RF-AUT-02 | El sistema rechaza registros con _username_ o email duplicados con mensajes diferenciados al usuario legítimo y respuesta neutra a _bots_ (honeypot). |  A   |   I    |  T, A  |
| RF-AUT-03 | El usuario puede iniciar sesión con _username_ o email + contraseña, recibiendo _access_ JWT de 15 min y _refresh_ en cookie HttpOnly de 24 h.        |  A   |   I    |   T    |
| RF-AUT-04 | Tras 5 intentos fallidos en 15 min, el sistema bloquea la cuenta 15 min y notifica al usuario por email.                                              |  A   |   I    |   T    |
| RF-AUT-05 | El usuario puede cerrar sesión, lo que invalida el _refresh token_ y notifica al resto de pestañas abiertas.                                          |  A   |   I    |  T, M  |
| RF-AUT-06 | El usuario puede solicitar recuperación de contraseña por email; el _token_ es de un solo uso y caduca a las 24 h.                                    |  A   |   I    |   T    |
| RF-AUT-07 | El sistema rota el _refresh token_ en cada `/auth/refresh`, invalidando el anterior.                                                                  |  A   |   I    |  T, A  |
| RF-AUT-08 | El _frontend_ implementa _single-flight_ en el _interceptor_ de _refresh_ para evitar carreras de tokens.                                             |  A   |   I    |   T    |

#### Usuario y perfil (RF-USU)

| ID        | Requisito                                                                                                                           | Prio | Estado | Verif. |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------- | :--: | :----: | :----: |
| RF-USU-01 | El usuario puede consultar y editar su perfil (nombre, apellidos, email, fecha de nacimiento).                                      |  A   |   I    |  T, M  |
| RF-USU-02 | El usuario puede subir y cambiar su foto de perfil con validación de tipo real (_content-type whitelist_ + _magic bytes_) y tamaño. |  A   |   I    |   T    |
| RF-USU-03 | El usuario puede cambiar su contraseña verificando la anterior.                                                                     |  A   |   I    |   T    |
| RF-USU-04 | El usuario puede consultar las competiciones en las que participa, agrupadas por rol.                                               |  A   |   I    |  T, M  |

#### Control de acceso (RF-RBAC)

| ID         | Requisito                                                                                                                                                       | Prio | Estado | Verif. |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--: | :----: | :----: |
| RF-RBAC-01 | El sistema soporta cinco roles por competición (`ADMIN_COMPETICION`, `ARBITRO`, `MANAGER_EQUIPO`, `JUGADOR`, `INVITADO`) más el _flag_ global `esAdminSistema`. |  A   |   I    |  T, A  |
| RF-RBAC-02 | Cada _endpoint_ sensible declara su política con `@PreAuthorize` y `RbacService` evalúa el contexto en cada petición.                                           |  A   |   I    |  T, A  |
| RF-RBAC-03 | El JWT incluye la lista resumida de competiciones del usuario con su rol para que el _frontend_ refleje permisos sin consultar al _backend_.                    |  M   |   I    |   T    |
| RF-RBAC-04 | Un mismo usuario puede tener distinto rol en distintas competiciones.                                                                                           |  A   |   I    |   T    |

#### Competiciones (RF-COMP)

| ID         | Requisito                                                                                                                                                              | Prio | Estado | Verif. |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--: | :----: | :----: |
| RF-COMP-01 | Un `ADMIN_SISTEMA` puede crear competiciones; un `ADMIN_COMPETICION` puede editarlas dentro de las suyas.                                                              |  A   |   I    |   T    |
| RF-COMP-02 | Cada competición soporta cuatro formatos: `LIGA`, `LIGA_IDA_VUELTA`, `PLAYOFF`, `LIGA_PLAYOFF`, `GRUPOS_PLAYOFF`.                                                      |  A   |   I    |   T    |
| RF-COMP-03 | Las competiciones tienen estados (`BORRADOR`, `INSCRIPCION`, `EN_CURSO`, `FINALIZADA`) con transiciones controladas.                                                   |  A   |   I    |   T    |
| RF-COMP-04 | Las competiciones pueden ser públicas o privadas. Las privadas requieren código de invitación de 8 caracteres único.                                                   |  A   |   I    |   T    |
| RF-COMP-05 | Una competición en `BORRADOR` permite editar inscripciones; tras `EN_CURSO`, las inscripciones quedan congeladas (cierre playoff bloqueado salvo "Reabrir" explícito). |  A   |   I    |  T, A  |

#### Equipos (RF-EQ)

| ID       | Requisito                                                                                          | Prio | Estado | Verif. |
| -------- | -------------------------------------------------------------------------------------------------- | :--: | :----: | :----: |
| RF-EQ-01 | El usuario puede crear un equipo, lo que le otorga rol `MANAGER_EQUIPO` automáticamente.           |  A   |   I    |   T    |
| RF-EQ-02 | El equipo puede ser público o privado, con `codigoInvitacion` único de 8 caracteres si es privado. |  A   |   I    |   T    |
| RF-EQ-03 | El `MANAGER_EQUIPO` puede inscribir su equipo en competiciones abiertas a inscripción.             |  A   |   I    |   T    |
| RF-EQ-04 | El `MANAGER_EQUIPO` puede subir el escudo del equipo a Cloudinary (server-side autenticado).       |  M   |   I    |   T    |

#### Jugadores y vinculaciones (RF-JUG, RF-INV)

| ID        | Requisito                                                                                                                 | Prio | Estado | Verif. |
| --------- | ------------------------------------------------------------------------------------------------------------------------- | :--: | :----: | :----: |
| RF-JUG-01 | El `MANAGER_EQUIPO` puede añadir jugadores a la plantilla de su equipo (registrados o "fantasma" pendientes de vincular). |  A   |   I    |   T    |
| RF-JUG-02 | Un jugador puede ser dado de baja del equipo por su `MANAGER_EQUIPO`.                                                     |  A   |   I    |  T, M  |
| RF-INV-01 | El `MANAGER_EQUIPO` puede invitar jugadores por email o _username_; la invitación caduca por defecto a los 7 días.        |  A   |   I    |   T    |
| RF-INV-02 | El destinatario puede aceptar o rechazar la invitación; aceptar genera la vinculación con doble validación cuando aplica. |  A   |   I    |   T    |
| RF-INV-03 | Las invitaciones aceptadas tras la fecha de inscripción cerrada se rechazan en cascada.                                   |  A   |   I    |  T, A  |

#### Calendario y partidos (RF-CAL, RF-EVT)

| ID        | Requisito                                                                                                                               | Prio | Estado | Verif. |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------- | :--: | :----: | :----: |
| RF-CAL-01 | El `ADMIN_COMPETICION` puede generar el calendario automáticamente según el formato.                                                    |  A   |   I    |   T    |
| RF-CAL-02 | El generador de `LIGA` aplica _round-robin_ del círculo con descanso para número impar de equipos.                                      |  A   |   I    |   T    |
| RF-CAL-03 | El generador de `PLAYOFF` construye el _bracket_ eliminatorio con ronda preliminar si el número de equipos no es potencia de 2.         |  A   |   I    |   T    |
| RF-CAL-04 | El generador de `GRUPOS_PLAYOFF` distribuye equipos balanceadamente y avanza los clasificados al _playoff_ al cerrar la fase de grupos. |  A   |   I    |   T    |
| RF-EVT-01 | El `ADMIN_COMPETICION` o `ARBITRO` puede cargar el resultado y los eventos (goles, tarjetas…) de un partido.                            |  A   |   I    |   T    |
| RF-EVT-02 | Cargar un resultado actualiza la clasificación en cascada y emite notificaciones SSE a los participantes.                               |  A   |   I    |  T, M  |

#### Estadísticas y clasificación (RF-EST, RF-CLA)

| ID        | Requisito                                                                                                  | Prio | Estado | Verif. |
| --------- | ---------------------------------------------------------------------------------------------------------- | :--: | :----: | :----: |
| RF-EST-01 | Cada deporte declara sus `TipoEstadistica` configurables con `valorPuntos`.                                |  A   |   I    |   T    |
| RF-EST-02 | El sistema soporta dos estrategias de cómputo: lineal (fútbol/baloncesto/voleibol) y por _sets_ (raqueta). |  M   |   I    |   T    |
| RF-CLA-01 | La clasificación se calcula a partir de los eventos de partido y se actualiza en cada cierre de partido.   |  A   |   I    |   T    |
| RF-CLA-02 | La clasificación es consultable como vista pivote por jugador.                                             |  M   |   I    |   M    |
| RF-CLA-03 | Existen _endpoints_ públicos (sin auth) para visualización externa de clasificaciones.                     |  B   |   I    |   T    |

#### Mensajería y notificaciones (RF-MSG, RF-NOT)

| ID        | Requisito                                                                                                                      | Prio | Estado | Verif. |
| --------- | ------------------------------------------------------------------------------------------------------------------------------ | :--: | :----: | :----: |
| RF-MSG-01 | Cualquier usuario autenticado puede enviar mensajes 1-a-1 a otros usuarios autenticados.                                       |  A   |   I    |   T    |
| RF-MSG-02 | Los mensajes se persisten siempre, aunque el destinatario no esté conectado.                                                   |  A   |   I    |   T    |
| RF-MSG-03 | Si el destinatario está conectado vía SSE, recibe el mensaje en tiempo real.                                                   |  A   |   I    |  T, M  |
| RF-NOT-01 | El usuario recibe notificaciones SSE de invitaciones, resultados, mensajes nuevos, _tickets_ y recordatorio de partido.        |  A   |   I    |   T    |
| RF-NOT-02 | El recordatorio de partido se envía 23-25 h antes vía _scheduler_ automático y permite forzado manual por `ADMIN_COMPETICION`. |  M   |   I    |   T    |
| RF-NOT-03 | El usuario puede consultar el histórico de notificaciones, marcar como leídas y borrar.                                        |  M   |   I    |  T, M  |

#### Tickets de soporte (RF-TIK)

| ID        | Requisito                                                                                                                  | Prio | Estado | Verif. |
| --------- | -------------------------------------------------------------------------------------------------------------------------- | :--: | :----: | :----: |
| RF-TIK-01 | El usuario autenticado puede abrir un _ticket_ describiendo un problema o sugerencia.                                      |  A   |   I    |   T    |
| RF-TIK-02 | Al crear un _ticket_, el `ADMIN_SISTEMA` recibe email + notificación SSE.                                                  |  A   |   I    |   T    |
| RF-TIK-03 | El usuario puede consultar el estado y la respuesta de sus _tickets_.                                                      |  A   |   I    |   T    |
| RF-TIK-04 | El `ADMIN_SISTEMA` puede actualizar el estado de un _ticket_; el cambio notifica al autor.                                 |  A   |   I    |   T    |
| RF-TIK-05 | El `ADMIN_SISTEMA` puede eliminar un _ticket_ desde el panel admin (botón en zona peligrosa con confirmación destructiva). |  M   |   I    |   M    |

#### Imágenes (RF-IMG)

| ID        | Requisito                                                                                                         | Prio | Estado | Verif. |
| --------- | ----------------------------------------------------------------------------------------------------------------- | :--: | :----: | :----: |
| RF-IMG-01 | Las imágenes (escudo, logo, foto) se suben directamente a Cloudinary mediante firma corta del _backend_.          |  A   |   I    |   T    |
| RF-IMG-02 | El _backend_ valida tipo real del archivo (_content-type whitelist_ + _magic bytes_) antes de subir a Cloudinary. |  A   |   I    |  T, A  |
| RF-IMG-03 | La `api_secret` de Cloudinary nunca sale del _backend_.                                                           |  A   |   I    |   A    |

#### Administración (RF-ADM)

| ID        | Requisito                                                                                                                         | Prio | Estado | Verif. |
| --------- | --------------------------------------------------------------------------------------------------------------------------------- | :--: | :----: | :----: |
| RF-ADM-01 | El `ADMIN_SISTEMA` accede a un panel con CRUD de usuarios, deportes, tipos de estadística, gestión de tickets y consulta de logs. |  A   |   I    |   M    |
| RF-ADM-02 | El sistema audita modificaciones de entidades sensibles en `LogModificacion` (quién, qué, cuándo).                                |  A   |   I    |   T    |
| RF-ADM-03 | Los logs son consultables sólo por `ADMIN_SISTEMA`.                                                                               |  A   |   I    |   T    |
| RF-ADM-04 | El sidebar admin muestra un _badge_ dinámico con el conteo de tickets pendientes (ABIERTO + EN_PROCESO).                          |  M   |   I    |   M    |

#### RGPD y LSSI (RF-LEG)

| ID        | Requisito                                                                                                    | Prio | Estado | Verif. |
| --------- | ------------------------------------------------------------------------------------------------------------ | :--: | :----: | :----: |
| RF-LEG-01 | Existen páginas accesibles sin sesión: política de privacidad, aviso legal y términos de uso.                |  A   |   I    |   M    |
| RF-LEG-02 | Existe banner de cookies informativo (la app no usa cookies de marketing/tracking).                          |  A   |   I    |   M    |
| RF-LEG-03 | El email legal/RGPD `contacto@marionaya.com` está separado del email operativo `no-reply@compapptition.com`. |  A   |   I    |   M    |

### A.2. Requisitos no funcionales

| ID         | Requisito                                                                                                                              | Prio | Estado | Verif. |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------- | :--: | :----: | :----: |
| RNF-SEG-01 | Todas las contraseñas se almacenan con BCrypt (strength 10 para usuarios, 12 para admin).                                              |  A   |   I    |   A    |
| RNF-SEG-02 | Las cookies de _refresh_ son `HttpOnly`, `SameSite=Strict`, `Path=/auth`, y `Secure` en perfil `prod`.                                 |  A   |   I    |  T, A  |
| RNF-SEG-03 | El sistema aplica _rate limiting_ por IP en _endpoints_ sensibles vía Bucket4j.                                                        |  A   |   I    |  T, A  |
| RNF-SEG-04 | El sistema envía cabeceras HSTS, CSP, X-Frame-Options y Referrer-Policy en producción.                                                 |  A   |   I    |   A    |
| RNF-SEG-05 | El sistema valida `JWT_SECRET` ≥ 256 bits en arranque (perfil `prod`).                                                                 |  A   |   I    |   A    |
| RNF-SEG-06 | CORS permite _origin_ fijo en `prod` con _fail-fast_ si la configuración contiene `localhost`/`0.0.0.0`.                               |  A   |   I    |   A    |
| RNF-REN-01 | Las consultas con riesgo de N+1 usan `JOIN FETCH` o proyecciones (`EXISTS`, `@Formula`).                                               |  A   |   I    |   A    |
| RNF-REN-02 | La paginación por defecto es de 10 elementos en listados grandes.                                                                      |  M   |   I    |   T    |
| RNF-USA-01 | El _frontend_ es _responsive_ a dispositivos móviles (≥ 360 px de ancho).                                                              |  A   |   I    |   M    |
| RNF-USA-02 | Los _inputs_ usan `font-size: 16px` para evitar el _zoom_ automático en iOS.                                                           |  A   |   I    |   M    |
| RNF-USA-03 | El idioma por defecto del _frontend_ es español (`LOCALE_ID = 'es'`).                                                                  |  A   |   I    |   T    |
| RNF-MAN-01 | El _backend_ aplica separación estricta DTO ↔ entidad JPA.                                                                             |  A   |   I    |   A    |
| RNF-MAN-02 | Las decisiones arquitectónicas relevantes se registran de forma estructurada con motivación, alternativas y consecuencias (Anexo D).  |  A   |   I    |   A    |
| RNF-CAL-01 | La cobertura _unit_ del _frontend_ tiene umbrales bloqueantes en `karma.conf.js` (statements 80, branches 60, functions 78, lines 80). |  A   |   I    |   T    |
| RNF-CAL-02 | El _backend_ debe alcanzar al menos 150 tests _unit_ + integración verdes en cada _release_.                                           |  A   |   I    |   T    |
| RNF-CAL-03 | Cada _Sprint_ debe cerrar con una re-auditoría que confirme veredicto verde antes de avanzar al siguiente.                             |  A   |   I    |   A    |
| RNF-COM-01 | El _backend_ corre sobre Java 21 LTS.                                                                                                  |  A   |   I    |   A    |
| RNF-COM-02 | El _frontend_ es compatible con las dos últimas versiones estables de Chrome, Firefox, Safari y Edge.                                  |  A   |   I    |   M    |

### A.3. Requisitos diferidos a 0.0.2 o post-defensa

| ID     | Requisito                                                          | Razón del diferimiento                                             |
| ------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| R-MOB  | _Frontend_ móvil con Ionic.                                        | Fuera del alcance de 0.0.1 (planificado en Fase 4 nunca iniciada). |
| R-EXP  | Exportación de datos de competición (CSV/PDF).                     | Útil pero no bloqueante para la _beta_ privada.                    |
| R-I18N | Internacionalización (catalán, inglés).                            | Pospuesto hasta validar mercado en castellano.                     |
| R-2FA  | Autenticación en dos factores opcional.                            | Diferido tras validar tracción real.                               |
| R-OBS  | Observabilidad APM + métricas Prometheus.                          | Diferido hasta migración fuera de _hosting_ compartido.            |
| R-SEED | _Helpers_ de _seed_ en suite E2E (3 tests con _skip_ a la espera). | Cierre planificado para 0.0.2.                                     |

## Anexo B. Casos de uso completos

Subset representativo de los casos de uso principales. Cada caso describe el flujo en términos de actor, precondiciones, secuencia principal, alternativas/excepciones y postcondiciones.

### UC-01. Registro de usuario

- **Actor primario:** Usuario anónimo.
- **Actores secundarios:** Servicio SMTP del _hosting_.
- **Precondiciones:** El usuario no tiene cuenta en el sistema.
- **Flujo principal:**
  1. El usuario accede al formulario de registro.
  2. Introduce _username_, email y contraseña; el cliente valida formato y complejidad.
  3. El cliente envía `POST /auth/registro`.
  4. El _backend_ valida unicidad de _username_ y email, crea el `Usuario` con BCrypt, asigna roles base.
  5. El _backend_ responde 201 con la pareja JWT _access_ + cookie _refresh_.
  6. El cliente redirige al _dashboard_.
- **Excepciones:**
  - 4a. _Username_ o email duplicado → respuesta 409 con mensaje específico.
  - 4b. Honeypot rellenado → respuesta 200 ficticia sin crear cuenta (silencio anti-bot).
  - 4c. Contraseña no cumple política → respuesta 400 con mensaje guía.
- **Postcondiciones:** Existe un `Usuario` activo con sesión iniciada.
- **Requisitos cubiertos:** RF-AUT-01, RF-AUT-02, RNF-SEG-01.

### UC-02. Inicio de sesión

- **Actor primario:** Usuario registrado.
- **Precondiciones:** La cuenta no está bloqueada.
- **Flujo principal:**
  1. El usuario introduce _username_ o email + contraseña.
  2. El cliente envía `POST /auth/login`.
  3. El _backend_ valida credenciales con BCrypt, genera JWT _access_ (15 min) y _refresh_ (24 h).
  4. El _backend_ devuelve el _access_ en _body_ y el _refresh_ en cookie HttpOnly.
  5. El cliente persiste el _access_ en `localStorage` y redirige al _dashboard_.
- **Excepciones:**
  - 3a. Credenciales incorrectas → 401 + incremento de `intentosFallidos`.
  - 3b. 5.º fallo en 15 min → cuenta bloqueada 15 min, email al usuario.
- **Postcondiciones:** Sesión activa.
- **Requisitos cubiertos:** RF-AUT-03, RF-AUT-04, RNF-SEG-02.

### UC-03. Recuperación de contraseña

- **Actor primario:** Usuario que ha olvidado su contraseña.
- **Actores secundarios:** Servicio SMTP.
- **Precondiciones:** Email registrado en el sistema.
- **Flujo principal:**
  1. Usuario solicita recuperación introduciendo su email.
  2. _Backend_ genera _token_ UUID con caducidad 24 h y envía email con enlace `/reset-password?token=...`.
  3. Usuario abre el enlace, introduce nueva contraseña.
  4. _Backend_ valida _token_, actualiza contraseña con BCrypt, invalida el _token_.
  5. Usuario es redirigido al _login_.
- **Excepciones:**
  - 2a. Email no registrado → respuesta 200 idéntica (no se filtra existencia de cuentas).
  - 4a. _Token_ caducado o usado → 400 con mensaje de re-solicitar.
- **Postcondiciones:** Contraseña actualizada; resto de sesiones activas se mantienen.
- **Requisitos cubiertos:** RF-AUT-06.

### UC-04. Crear competición

- **Actor primario:** `ADMIN_SISTEMA`.
- **Precondiciones:** Sesión iniciada con rol `ADMIN_SISTEMA`.
- **Flujo principal:**
  1. Acceder al formulario "Nueva competición".
  2. Cumplimentar nombre, deporte, formato (`LIGA`, `PLAYOFF`, `LIGA_PLAYOFF`, `GRUPOS_PLAYOFF`), visibilidad (pública/privada), fechas.
  3. Enviar `POST /competiciones`.
  4. _Backend_ valida y persiste; estado inicial `BORRADOR`.
  5. Asigna automáticamente al creador como `ADMIN_COMPETICION`.
  6. Redirige al detalle de la competición creada.
- **Excepciones:**
  - 3a. Validación falla → 400 con detalle del campo.
  - 3b. Usuario sin permiso `@PreAuthorize` → 403.
- **Postcondiciones:** Competición creada en estado `BORRADOR` lista para configurar e inscribir equipos.
- **Requisitos cubiertos:** RF-COMP-01, RF-COMP-02, RF-RBAC-02.

### UC-05. Inscribir equipo en competición

- **Actor primario:** `MANAGER_EQUIPO`.
- **Precondiciones:** Competición en estado `INSCRIPCION` (o `BORRADOR` si pública); equipo creado por el manager.
- **Flujo principal:**
  1. El manager accede al detalle de la competición y pulsa "Inscribir mi equipo".
  2. Selecciona uno de sus equipos.
  3. Confirma. El cliente envía `POST /competiciones/{id}/equipos`.
  4. _Backend_ valida que la competición admite inscripciones, que el equipo no esté inscrito ya y que cumple cupo.
  5. Persiste `CompeticionEquipo`.
- **Excepciones:**
  - 4a. Competición cerrada → 409.
  - 4b. Equipo duplicado → 409.
  - 4c. Cupo lleno → 409.
- **Postcondiciones:** Equipo inscrito y visible en la lista de la competición.
- **Requisitos cubiertos:** RF-EQ-03, RF-COMP-05.

### UC-06. Generar calendario

- **Actor primario:** `ADMIN_COMPETICION`.
- **Precondiciones:** Competición con al menos 2 equipos inscritos; estado `INSCRIPCION` o `BORRADOR`.
- **Flujo principal:**
  1. Pulsar "Generar calendario" en el detalle de la competición.
  2. _Backend_ invoca `CalendarioService` que delega en el generador correspondiente al formato.
  3. Se persisten los `Evento` (partidos) con fecha sugerida.
  4. La competición pasa a estado `EN_CURSO`.
- **Excepciones:**
  - 1a. Calendario ya generado → confirmación de regenerar (borra el anterior).
  - 2a. Conflicto con bloqueos de fecha → reagenda en el siguiente _slot_ disponible.
- **Postcondiciones:** Lista de partidos visible en pestañas "Calendario" y "Partidos".
- **Requisitos cubiertos:** RF-CAL-01, RF-CAL-02, RF-CAL-03, RF-CAL-04.

### UC-07. Cargar resultado de partido

- **Actor primario:** `ADMIN_COMPETICION` o `ARBITRO`.
- **Precondiciones:** Partido programado y no cerrado.
- **Flujo principal:**
  1. Acceder al detalle del partido.
  2. Introducir resultado (marcador) y eventos (goles, tarjetas, etc.) por jugador.
  3. Pulsar "Cerrar partido". Cliente envía `POST /eventos/{id}/cerrar`.
  4. _Backend_ persiste eventos, actualiza clasificación en cascada.
  5. _Backend_ emite notificaciones SSE a participantes y _managers_ implicados.
- **Excepciones:**
  - 3a. Partido bloqueado por _playoff_ cerrado → requiere "Reabrir" explícito.
  - 4a. Validación de eventos falla (jugador no del equipo) → 400.
- **Postcondiciones:** Partido cerrado, clasificación actualizada, notificaciones enviadas.
- **Requisitos cubiertos:** RF-EVT-01, RF-EVT-02, RF-CLA-01, RF-NOT-01.

### UC-08. Consultar clasificación

- **Actor primario:** Cualquier usuario (autenticado o anónimo si la competición es pública).
- **Precondiciones:** Competición con al menos un partido cerrado.
- **Flujo principal:**
  1. Acceder al detalle de la competición → pestaña "Clasificación".
  2. Cliente solicita `GET /competiciones/{id}/clasificacion`.
  3. _Backend_ devuelve filas ordenadas por puntos, diferencia y otros criterios del deporte.
  4. UI renderiza tabla.
- **Postcondiciones:** Visualización de la clasificación actualizada.
- **Requisitos cubiertos:** RF-CLA-01, RF-CLA-03.

### UC-09. Enviar mensaje 1-a-1

- **Actor primario:** Usuario autenticado.
- **Actor secundario:** Destinatario (otro usuario autenticado).
- **Precondiciones:** Conocer el destinatario por _username_ o haberlo localizado en un detalle (jugador, manager).
- **Flujo principal:**
  1. Pulsar "Enviar mensaje" desde el perfil del destinatario o desde la bandeja.
  2. Escribir y enviar. Cliente envía `POST /conversaciones/{id}/mensajes` (crea conversación si no existe).
  3. _Backend_ persiste el `Mensaje`.
  4. Si el destinatario tiene SSE activo, recibe `mensaje-nuevo` en tiempo real.
- **Excepciones:**
  - 2a. Destinatario no existe → 404.
  - 2b. Destinatario es `INVITADO` → 403 (los invitados no reciben mensajes).
- **Postcondiciones:** Mensaje persistido y entregado en vivo o en próxima conexión.
- **Requisitos cubiertos:** RF-MSG-01, RF-MSG-02, RF-MSG-03.

### UC-10. Crear ticket de soporte

- **Actor primario:** Usuario autenticado.
- **Actor secundario:** `ADMIN_SISTEMA` (recibe notificación).
- **Precondiciones:** Sesión activa.
- **Flujo principal:**
  1. Abrir "Soporte" desde el menú de ayuda → "Nuevo ticket".
  2. Cumplimentar asunto, descripción, categoría (sugerencia/incidencia/consulta).
  3. Enviar. Cliente envía `POST /tickets`.
  4. _Backend_ persiste con `EstadoTicket = ABIERTO`, envía email a `app.support.admin-email` y notifica SSE al admin si está conectado.
- **Excepciones:**
  - 3a. _Rate limit_ excedido (5 _tickets_ / hora) → 429.
- **Postcondiciones:** Ticket abierto y visible en la lista del usuario y del admin.
- **Requisitos cubiertos:** RF-TIK-01, RF-TIK-02, RNF-SEG-03.

### UC-11. Subir escudo de equipo (Cloudinary server-side upload)

- **Actor primario:** `MANAGER_EQUIPO`.
- **Actor secundario:** Cloudinary CDN.
- **Precondiciones:** El usuario es manager del equipo cuyo escudo se va a cambiar.
- **Flujo principal:**
  1. Pulsar "Cambiar escudo" en el detalle del equipo.
  2. Seleccionar imagen desde el explorador del navegador.
  3. Cliente envía `POST /imagenes/equipo/{id}/escudo` con `multipart/form-data` (campo `file`).
  4. _Backend_ resuelve `@PreAuthorize` + `RbacService` y verifica que el usuario es manager del equipo destino.
  5. `CloudinaryService` valida el `MultipartFile`: no nulo/no vacío, _content-type_ en _whitelist_ (`image/jpeg`, `image/png`, `image/webp`, `image/gif`), tamaño ≤ 5 MB.
  6. _Backend_ invoca `cloudinary.uploader().upload(file.getBytes(), opciones)` autenticándose con sus credenciales.
  7. Cloudinary almacena el archivo y devuelve `secure_url` (HTTPS público).
  8. _Backend_ persiste `secure_url` en `Equipo.escudoUrl` y devuelve la entidad actualizada al cliente.
  9. La UI refresca el escudo apuntando directamente a la CDN de Cloudinary.
- **Excepciones:**
  - 4a. Sin permiso (no es manager) → 403.
  - 5a. _Content-type_ no permitido → 400.
  - 5b. Archivo > 5 MB → 400.
  - 5c. _Magic bytes_ no coinciden con formato declarado → 400 (cierra Content-Type spoofing).
- **Postcondiciones:** `Equipo.escudoUrl` apunta a la nueva imagen en CDN. La `api_secret` no abandona el servidor.
- **Requisitos cubiertos:** RF-EQ-04, RF-IMG-01, RF-IMG-02, RF-IMG-03.

### UC-12. Aceptar invitación a equipo

- **Actor primario:** Usuario destinatario de la invitación.
- **Actor secundario:** `MANAGER_EQUIPO` que la emitió.
- **Precondiciones:** Existe `Invitacion` con _token_ válido y no caducada.
- **Flujo principal:**
  1. Usuario abre el enlace del email o accede a su bandeja `/app/invitations`.
  2. Pulsa "Aceptar".
  3. Cliente envía `POST /invitaciones/{token}/aceptar`.
  4. _Backend_ valida _token_, vincula el usuario al equipo con el rol indicado.
  5. _Backend_ notifica al _manager_ vía SSE.
- **Excepciones:**
  - 3a. _Token_ caducado → 410.
  - 3b. Usuario ya vinculado al equipo → 409.
- **Postcondiciones:** Vinculación creada, manager notificado.
- **Requisitos cubiertos:** RF-INV-01, RF-INV-02, RF-NOT-01.

## Anexo C. Validación detallada de los objetivos

### OG-1 — Producto

Se ha entregado una aplicación funcional, segura y mantenible que cubre el ciclo completo de gestión de competiciones deportivas amateur, lista para desplegar en `compapptition.com` con base de datos MySQL gestionada (BD prod separada de dev), almacenamiento de imágenes en Cloudinary y correo transaccional configurado. La aplicación ha superado cuatro auditorías sobre arquitectura _backend_, arquitectura _frontend_, seguridad _backend_ y seguridad _frontend_, todas con veredicto verde tras los Sprints de mitigación documentados en D29..D34.

Recorrido por objetivos específicos:

- **OE-1 (modelado del dominio).** Cumplido. El modelo relacional tiene veinticinco entidades distribuidas en seis islas. Los DTOs siguen la convención `Simple` (listados) y `Detalle` (vistas individuales), nunca exponen entidades JPA al _frontend_.
- **OE-2 (autenticación + RBAC).** Cumplido. JWT de 15 minutos + _refresh-cookie_ HttpOnly de 24 horas, _single-flight_ en _frontend_, _lockout_ tras 5 fallos en 15 minutos, RBAC granular con cinco roles por competición + _flag_ global `esAdminSistema`.
- **OE-3 (frontend moderno).** Cumplido. Angular 21 _zoneless_ con _signals_, navegación _responsive_, _design system_ propio implementado íntegramente en SCSS con tokens CSS (sin Tailwind ni librerías de utilidades).
- **OE-4 (defensa en profundidad).** Cumplido. _Rate limiting_ con Bucket4j, validación de _magic bytes_, cabeceras HSTS/CSP/X-Frame-Options/Referrer-Policy, _honeypot_ anti-bot en registro, cierre de sesión multi-pestaña.
- **OE-5 (cobertura de tests + auditorías).** Cumplido. 200 tests unitarios verdes en _backend_ (objetivo era ≥ 150), 219 tests _unit_ verdes en _frontend_ con _threshold_ de cobertura bloqueante, 14 tests E2E con Playwright, trece auditorías documentadas con veredicto verde al cierre y trazabilidad completa auditoría → decisión → Sprint de cierre.
- **OE-6 (RGPD/LSSI).** Cumplido. Política de privacidad, aviso legal, términos de uso y _banner_ informativo de _cookies_ disponibles desde el primer día de apertura a usuarios externos.
- **OE-9 (despliegue beta).** Cumplido a nivel preparatorio. La aplicación está lista para producción con perfiles `prod` con _fail-fast_ de configuración, correo transaccional desde `no-reply@compapptition.com` y email legal `contacto@marionaya.com`. Backend en Railway, frontend en Hostinger.

### OG-2 — Metodología

Validado empíricamente como caso de estudio único, con limitaciones de generalización reconocidas. La metodología propuesta —orquestación multiagente con Claude Code, memoria persistente entre sesiones (estado, registro de decisiones y _log_ de sesiones) y gobernanza por decisiones explícitas— ha permitido a un solo desarrollador entregar el alcance descrito en aproximadamente 90 horas de trabajo activo distribuidas en 30 sesiones productivas.

- **OE-7 (sistema multiagente).** Cumplido. Trece agentes vigentes organizados por función del ciclo del código (3 con responsabilidad de diseño/arquitectura, 3 implementadores, 1 revisor, 3 auditores y 3 de utilidad), diez comandos _slash_, tres reglas globales y diez _skills_. El sistema realmente utilizado durante el desarrollo vive en `.claude/` del repositorio interno del autor; una versión refactorizada y depurada se publica bajo licencia MIT en el repositorio público `compapptition-docs/.claude-system/` para permitir su reutilización como _framework_.
- **OE-8 (trazabilidad de decisiones).** Cumplido. Cuarenta y cinco decisiones registradas (D01..D45) con motivación, alternativas evaluadas y consecuencias. Casos de reversión (D14 → D15) y corrección retrospectiva (D41) están documentados sin maquillaje, lo que constituye evidencia de un proceso real, no de una narrativa idealizada.

**Grado de cumplimiento global.** De los nueve objetivos específicos planteados al inicio del proyecto, los nueve se cumplen con la profundidad esperada. Cinco hallazgos no críticos quedan diferidos como deuda técnica conocida y justificada (refactor de _god-services_ del _backend_, reducción de cascadas JPA con _soft-delete_, re-verificación de email al cambiarlo, y unificación del mensaje de error en el _endpoint_ de registro contra enumeración de cuentas), no como omisiones.

## Anexo D. Decisiones D01..D45 (registro completo)

Listado sintético de las cuarenta y cinco decisiones registradas durante el proyecto. Cada decisión documenta motivación, alternativas evaluadas y consecuencias. Se conservan también las decisiones revertidas (D14 → D15) y las correctivas posteriores (D41), porque ilustran el proceso real del proyecto y no una narrativa idealizada.

| ID        | Decisión                                                                         |
| --------- | -------------------------------------------------------------------------------- |
| D01..D13  | Setup inicial, modelo de dominio, primer pase del frontend, golden rule v1       |
| D14 → D15 | Reversión: descarte del frontend NgModule + RxJS por excesiva complejidad        |
| D16       | Reset frontend                                                                   |
| D17       | Adopción del prototipo Claude Design + arquitectura desacoplada signals/services |
| D18       | Mensajería 1-a-1 + notificaciones SSE                                            |
| D19       | Imágenes URL Cloudinary (vs `byte[]` BLOB)                                       |
| D20       | Repositorio único de trabajo (eliminación del modelo guía+real)                  |
| D22-D23   | Refactor `GESTIONADO/ESTANDAR` → `público/privado` con `codigoInvitacion`        |
| D26-D27   | Sistema de auditorías cliente/servidor separadas                                 |
| D29       | Sprint 0: RBAC bloqueantes                                                       |
| D30       | Sprint 1: Auth hardening                                                         |
| D31       | Mitigación dual del hallazgo de `JWT_SECRET` registrado en `.env`: redacción inmediata del informe + rotación diferida de credenciales al despliegue beta |
| D33       | Sprint 3: drop columna `evento.fecha_evento`                                     |
| D34       | Sprint 4: defense in depth (Bucket4j, lockout, magic-bytes, CSP)                 |
| D35       | Sprint 5: calidad de código backend                                              |
| D36       | Notificación de partido C híbrida (auto scheduler + manual endpoint)             |
| D37       | Sistema de tickets de soporte 0.0.1                                              |
| D38       | Split de emails legal vs operativa                                               |
| D40       | Sprint 6 ampliado (tests Tier 1+2+3 + suite E2E + manual técnico)                |
| D41       | Rediseño del sistema agéntico publicable (13 agentes, 10 comandos)               |
| D42       | Validación de magic bytes en upload de imágenes                                  |
| D43       | Cloudinary server-side authenticated upload (vs signed direct)                   |
| D44       | Cierre editorial de la memoria TFG                                               |
| D45       | BCrypt strength 12 para admin de sistema                                         |

Una vista compacta de las decisiones (una línea por decisión) está disponible en el repositorio público de documentación (`compapptition-docs/docs/50-decisiones/`), donde se reagrupan por categoría (cierres de _sprint_, decisiones de producto, decisiones operativas y meta del sistema agéntico).

## Anexo E. Conclusiones, lecciones aprendidas y limitaciones

### E.1. La tesis IA-céntrica, validada

El argumento central del proyecto —que un desarrollo asistido por agentes bien orquestado permite a una sola persona alcanzar niveles de calidad de un equipo pequeño en una fracción del tiempo— queda validado empíricamente por las métricas de la propia ejecución: 30 sesiones, ≈ 90 horas humanas totales, 200 + 219 tests verdes, 13 auditorías en verde, 45 decisiones documentadas, _stack_ moderno, cumplimiento RGPD/LSSI desde el primer día, defensa en profundidad real (no decorativa).

La tesis no afirma que la IA _sustituya_ al ingeniero, sino que **un ingeniero con un sistema de orquestación maduro produce, con su mismo criterio, un alcance que sería difícil de abordar en solitario sin estas herramientas**. La cuantificación precisa del factor de mejora exigiría una metodología comparativa formal que excede el alcance de un caso de estudio único.

Este resultado tiene implicaciones para la gestión de proyectos _software_: la unidad operativa puede ya no ser "el equipo de seis", sino "el ingeniero con su flujo de agentes". El proyecto no agota el debate, pero aporta un caso de estudio completo donde discutirlo.

### E.2. Lecciones aprendidas

- **La memoria es lo crítico.** El ingrediente diferencial frente a flujos asistidos clásicos no es el modelo, sino la disciplina de mantener un estado consultable entre sesiones.
- **Las auditorías recurrentes no son opcionales.** Sin ellas, el desarrollo agéntico tiende a derivar a sobre-ingeniería y a inseguridad sutil.
- **Las reglas valen más que los _prompts_.** Lo que se escribe una vez en `.claude/rules/` se aplica para siempre; lo que se dice en un _prompt_ sólo dura una sesión.
- **El _commit log_ no sustituye al registro estructurado de decisiones.** Los _commits_ registran el _qué_; las decisiones registran el _por qué_.
- **El humano sigue siendo el árbitro.** La autonomía de los agentes está acotada por la confianza ganada caso a caso, no concedida de entrada.

### E.3. Limitaciones del trabajo

- El módulo entrega 0.0.1, no un producto comercial. Faltan capas operativas (observabilidad completa, pen-test externo, BDR programada, _multi-tenancy_) discutidas en §12.
- La metodología se valida con un caso. Generalizar a equipos o dominios distintos requiere replicación independiente.
- La dependencia de un servicio comercial concreto (API de Anthropic) introduce un riesgo operacional que un proyecto crítico debería mitigar (modelos _self-hosted_, multi-vendor).

## Anexo F. Inventario completo de agentes y comandos del sistema agéntico

Inventario del sistema **realmente utilizado durante el desarrollo del proyecto**, declarado en `.claude/` del repositorio interno del autor.

### F.1. Trece agentes vigentes agrupados por función

| Grupo                         | Agentes                                                                 | Modifica código | Función                                                                                                |
| ----------------------------- | ----------------------------------------------------------------------- | :-------------: | ------------------------------------------------------------------------------------------------------ |
| Arquitectura y diseño (3)     | `spring-architect`, `angular-architect`, `ui-designer`                  |  parcial (UI)   | Diseño previo (planificación de _feature_) y auditoría posterior de arquitectura. `ui-designer` aplica el _design system_ en SCSS/HTML. |
| Implementación (3)            | `spring-dev`, `angular-dev`, `angular-tester`                           |       ✓         | Escriben código de aplicación y tests (`spring-dev` para el _backend_, `angular-dev` para el _frontend_, `angular-tester` para tests Karma adicionales). |
| Revisión (1)                  | `code-reviewer`                                                         |       ❌        | Revisa calidad de código: bugs, antipatrones, violaciones de convención.                              |
| Auditoría (3)                 | `security-auditor`, `security-auditor-front`, `real-checker`            |       ❌        | OWASP _backend_ (`security-auditor`), client-side _frontend_ (`security-auditor-front`) y completitud frente al planning (`real-checker`). |
| Utilidad (3)                  | `context-manager`, `guide-reader`, `postman-tester`                     |  parcial (docs) | Actualiza la memoria persistente entre sesiones, lee documentación de referencia y ejecuta la colección Postman con Newman. |

### F.2. Diez comandos _slash_

| Grupo                  | Comandos                                                                       |
| ---------------------- | ------------------------------------------------------------------------------ |
| Planificación (2)      | `/plan-feature`, `/gen-crud`                                                  |
| Auditorías (4)         | `/audit-spring`, `/audit-angular`, `/audit-security`, `/audit-security-front` |
| Ejecución y estado (4) | `/run-tests`, `/check-status`, `/save-context`, `/adapt-to-real` (deprecated tras la unificación de repositorios) |

Para cada comando existe además una _skill_ equivalente (mismo nombre, declarada en `.claude/skills/`) que permite invocarlo desde cualquier sub-agente sin pasar por la línea de comandos del orquestador.

### F.3. Tres reglas globales

Vinculantes en cada sesión, declaradas en `.claude/rules/`:

- `golden-rule.md` — dónde se escribe código (en los repositorios reales) frente a dónde se escribe documentación (en el repositorio interno del autor).
- `domain-knowledge.md` — vocabulario y _enums_ del dominio Compapptition (roles, estados, formatos de competición).
- `uiux-criteria.md` — criterios visuales y de UX del _design system_ propio.

### F.4. Versión refactorizada publicada como _framework_

Una versión depurada del sistema —con renombre canónico de los agentes auditores (`spring-auditor`, `angular-auditor` separados de los _architects_ que pasan a ser exclusivamente diseñadores), incorporación de comandos `/design-feature`, `/implement-feature` y `/review-feature` y formalización de tres plantillas de _handoff_ (`spec.template.md`, `implementation.template.md`, `review.template.md`)— se publica bajo licencia **MIT** en `compapptition-docs/.claude-system/` del repositorio público. Esa versión es **posterior al desarrollo del producto** y se ofrece como _framework_ reusable, no como reflejo literal del sistema realmente operado en este TFG.
