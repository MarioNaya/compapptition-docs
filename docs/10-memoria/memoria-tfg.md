# Compapption — Plataforma para la gestión integral de competiciones deportivas amateur, construida íntegramente con un sistema de desarrollo asistido por inteligencia artificial

**Trabajo Fin de Grado**
Autor: Mario Naya de Luis
Tutor: Reynaldo Muñoz de Diego
Convocatoria: Mayo 2026

---

## Repositorios del proyecto

El TFG se entrega distribuido en tres repositorios públicos en GitHub:

- **Backend (Spring Boot + Java 21):** <https://github.com/MarioNaya/api>
- **Frontend web (Angular 21):** <https://github.com/MarioNaya/compapptition-front-web>
- **Documentación pública:** <https://github.com/MarioNaya/compapptition-docs>

> El repositorio de documentación pública (`compapptition-docs`) contiene **material adicional que complementa y completa la información ofrecida en esta memoria**: manual técnico narrado, catálogo extendido de decisiones D01..D41, informes íntegros de las trece auditorías con sus hallazgos clasificados por severidad, plantillas reutilizables del sistema agéntico bajo licencia MIT, diagramas, manual de usuario, *runbook* de despliegue y archivo histórico del proceso. La memoria se ha redactado para ser autosuficiente como entrega académica, pero **la lectura cruzada con `compapptition-docs` ofrece una visión más precisa del contexto total del proyecto** y es la fuente de verdad sobre cifras, trazabilidad y procedimientos.

---

## Resumen

Se presenta **Compapption**, una aplicación web para la gestión de competiciones deportivas amateur (ligas, eliminatorias y formatos mixtos) que cubre el ciclo completo: registro de competiciones, inscripción de equipos, gestión de plantillas, programación de partidos, registro de resultados y eventos, generación automática de estadísticas y clasificación, mensajería 1-a-1 entre participantes y notificaciones en tiempo real. La aplicación se compone de un *backend* en **Spring Boot 4 sobre Java 21** con persistencia **MySQL** y un *frontend* en **Angular 21 zoneless con signals** y **Tailwind 4**, integrando autenticación **JWT con refresh-cookie** *HttpOnly*, control de acceso basado en roles, *rate limiting*, defensa en profundidad y servicios externos (Cloudinary para imágenes, SMTP del hosting compartido para correo).

El TFG presenta dos aportes diferenciados. El primero es la **aplicación en sí**, defendible desde criterios profesionales: 200 *tests* unitarios verdes, cuatro auditorías ejecutadas por agentes especializados con permisos acotados —independientes de los agentes implementadores y separadas del flujo de desarrollo— sobre arquitectura *backend*, arquitectura *frontend*, seguridad *backend* y seguridad *frontend*, con re-auditorías post-Sprint en veredicto verde, y conformidad con RGPD/LSSI desde el primer día de apertura de beta. El segundo —y el que constituye la tesis principal— es la **metodología de desarrollo íntegramente centrada en inteligencia artificial agéntica** con la que la aplicación ha sido construida: un sistema multiagente coreografiado sobre Claude Code con memoria persistente entre sesiones, gobernanza explícita por decisiones registradas, *skills* y comandos slash personalizados, y auditorías recurrentes como bucle de calidad.

La memoria documenta ambos aportes con el mismo nivel de detalle y argumenta, con métricas de la propia ejecución del proyecto, que la combinación de criterio humano y agentes especializados permite alcanzar niveles de calidad, robustez y rigor habitualmente reservados a equipos pequeños trabajando varios meses, en una fracción del tiempo y por una sola persona.

**Palabras clave:** competiciones deportivas, gestión amateur, Spring Boot, Angular, sistemas agénticos, desarrollo asistido por IA, Claude Code, memoria persistente, RBAC, JWT.

## Abstract

This work presents **Compapption**, a web application for managing amateur sports competitions (leagues, knockout brackets and mixed formats) covering the full lifecycle: competition registration, team enrolment, roster management, fixture scheduling, result and event recording, automatic statistics and standings, one-to-one messaging between participants, and real-time notifications. The application is built with a **Spring Boot 4 backend on Java 21** with **MySQL** persistence and an **Angular 21 zoneless front-end with signals** and **Tailwind 4**, featuring **JWT** authentication with **HttpOnly refresh-cookie**, role-based access control, rate limiting, defense in depth, and integration with third-party services (Cloudinary for images, SMTP del hosting for email).

The thesis offers two differentiated contributions. The first is the **application itself**, defensible against professional standards: 200 passing unit tests, four audits executed by specialised agents with scoped permissions — independent from the implementer agents and decoupled from the development flow — covering backend architecture, front-end architecture, backend security and front-end security, with post-Sprint re-audits all in green status, and full RGPD/LSSI compliance from the first day of beta opening. The second — and the one that constitutes the main thesis — is the **fully AI-agentic development methodology** with which the application was built: a choreographed multi-agent system on top of Claude Code with persistent cross-session memory, explicit governance through recorded decisions, custom skills and slash commands, and recurrent audits as a quality loop.

This memoir documents both contributions with the same level of detail, and argues, using metrics from the project's own execution, that combining human judgement with specialised agents enables levels of quality, robustness and rigour normally reserved for small teams working over several months, achieved in a fraction of that time by a single person.

**Keywords:** sports competition management, amateur leagues, Spring Boot, Angular, agentic systems, AI-assisted development, Claude Code, persistent memory, RBAC, JWT.

---

# 1. Introducción

## 1.1. Contexto personal y motivación

Este Trabajo Fin de Grado se inscribe en una transición profesional concreta: de una primera carrera centrada en gestión y liderazgo a una segunda etapa como ingeniero de *software* especializado en sistemas agénticos, posición que el autor ocupa actualmente en Hiberus, donde diseña arquitecturas de memoria persistente y patrones de orquestación entre agentes basados en grandes modelos de lenguaje para proyectos de gran escala. La motivación del proyecto, por tanto, va más allá del trámite académico: se trata de **producir una pieza de portfolio que demuestre, con un caso de estudio completo, que el desarrollo profesional asistido por agentes ha alcanzado un punto de madurez que justifica replantear los procesos clásicos** —*scrum* humano puro, *pair programming* tradicional, revisión por pares como única fuente de calidad— por flujos donde criterio humano y agentes especializados colaboran de manera estructurada.

La elección del dominio de aplicación no es accidental. La gestión de competiciones deportivas amateur es un ejemplo paradigmático de problema con baja barrera tecnológica pero alta carga operativa: cualquier persona con una hoja de cálculo puede llevar una liga de oficina, pero la fricción acumulada (mensajes sueltos en *WhatsApp*, calendarios desordenados, resultados que se pierden) es alta. Existen soluciones comerciales —*TeamSnap*, *LeagueApps*, *SportEasy*— pero suelen estar pensadas para clubes profesionales o semiprofesionales, con *pricing* y modelos de adopción que las hacen incómodas para grupos reducidos. **El hueco que llena Compapption** es el de la organización amateur autogestionada, sin ánimo de lucro, donde la barrera de entrada importa más que la profundidad de funcionalidades.

## 1.2. Objetivos generales

El proyecto persigue dos objetivos generales, concebidos como complementarios:

- **OG-1 (producto):** entregar una aplicación funcional, segura y mantenible que cubra todo el ciclo de vida de una competición deportiva amateur, defendible ante un tribunal académico con criterios industriales y abierta a una beta real con usuarios externos.
- **OG-2 (metodología):** documentar y validar empíricamente un método de desarrollo asistido por agentes de IA, basado en orquestación multiagente, memoria persistente entre sesiones y gobernanza por decisiones explícitas, mostrando qué se gana, qué se pierde y qué deja de ser viable comparado con un proceso clásico.

## 1.3. Objetivos específicos

Derivados de los anteriores, se enumeran los siguientes objetivos específicos:

- **OE-1.** Modelar el dominio de competiciones, equipos, jugadores, partidos, eventos, estadísticas, clasificaciones, invitaciones, mensajería y notificaciones en un esquema relacional consistente, con DTOs proyectados a las necesidades del cliente para no exponer la entidad JPA al frontend.
- **OE-2.** Implementar autenticación con JWT, *refresh token* en cookie *HttpOnly* con *single-flight* y bloqueo de cuenta tras intentos fallidos, junto con un sistema RBAC granular (admin de sistema, admin de competición, manager de equipo, jugador, espectador).
- **OE-3.** Construir un *frontend* moderno (Angular 21 *zoneless* con *signals*) que consuma la API del *backend* y ofrezca una experiencia de usuario adaptada a móvil y escritorio.
- **OE-4.** Aplicar defensa en profundidad: *rate limiting*, validación de tipo real de imágenes mediante *magic-bytes*, cabeceras de seguridad (HSTS, CSP, X-Frame-Options, *Referrer-Policy*), sincronización de cierre de sesión multi-pestaña y *honeypot* anti-bot en el registro.
- **OE-5.** Cubrir el dominio con tests unitarios (≥150 backend), tests de integración Postman para los flujos críticos y auditorías independientes de arquitectura y seguridad por pasada de Sprint, persiguiendo veredicto verde.
- **OE-6.** Cumplir con RGPD y LSSI-CE desde el primer día de apertura a usuarios externos: política de privacidad, aviso legal, términos de uso y banner informativo de *cookies*.
- **OE-7.** Diseñar un sistema multiagente sobre Claude Code que cubra implementación, arquitectura, calidad, seguridad y gobernanza, con memoria persistente entre sesiones (`CONTEXTO.md`, `DECISIONES.md`, `session-log.md`) y *skills* y comandos slash personalizados.
- **OE-8.** Documentar todas las decisiones relevantes con trazabilidad completa (D01..D38 y siguientes), de forma que un revisor pueda reconstruir el porqué de cada cambio sin abrir un *ticket*.
- **OE-9.** Desplegar una *beta* pública controlada en hosting compartido con base de datos MySQL gestionada, dominios reales (`compapption.com` y `api.compapption.com`), correo SMTP con remitente propio y almacenamiento de imágenes en Cloudinary.

## 1.4. Estructura de la memoria

La memoria está organizada en doce capítulos. Tras esta introducción, el **capítulo 2** revisa el estado del arte tanto de aplicaciones de gestión deportiva amateur como, sobre todo, de herramientas de desarrollo asistido por IA, posicionando la aproximación elegida. El **capítulo 3** detalla el análisis de requisitos funcionales y no funcionales. El **capítulo 4** describe el diseño técnico de la aplicación: arquitectura, modelo de datos y justificación del *stack*. El **capítulo 5** —el más largo y el central de la tesis— documenta la metodología de desarrollo IA-céntrica: arquitectura del sistema multiagente, gestión de memoria entre sesiones, gobernanza por decisiones, *skills* y comandos slash, auditorías recurrentes como bucle de calidad, conexión con marcos personales del autor (`Choreon-framework` y `Task-aware-pointer`) y métricas reales del proyecto. El **capítulo 6** narra la implementación, organizada por retos técnicos clave. El **capítulo 7** detalla las pruebas y auditorías. El **capítulo 8** documenta el despliegue *beta*. El **capítulo 9** recoge las conclusiones, limitaciones y líneas futuras. La **bibliografía** y los **anexos** cierran el documento.

---

# 2. Estado del arte

## 2.1. Aplicaciones de gestión deportiva amateur

El espacio de aplicaciones para gestionar competiciones deportivas en el ámbito amateur está parcialmente cubierto por tres categorías de productos, ninguna de las cuales encaja perfectamente con la propuesta de Compapption:

- **Plataformas comerciales generalistas para clubes** (*TeamSnap*, *LeagueApps*, *SportEasy*). Pensadas para clubes con presupuesto y necesidad de funcionalidad amplia: gestión de pagos, escuelas deportivas, comunicación masiva con padres y madres. Las funcionalidades solapan en parte con Compapption (calendario, plantillas, partidos, resultados) pero el modelo comercial (suscripción mensual, *onboarding* asistido, llamadas de venta) y la complejidad de la interfaz están por encima de lo que un grupo de oficina o un equipo de barrio necesita.
- **Hojas de cálculo compartidas y grupos de mensajería**. La solución *de facto* para la mayoría de competiciones amateur reales: una hoja de Google con la clasificación que alguien actualiza a mano y un grupo de *WhatsApp* para los avisos. Funciona y es gratuita, pero la fricción se acumula partido a partido y dependes de que esa "alguien" siga siendo voluntario.
- **Aplicaciones de federación o circuito específico**. *Apps* desarrolladas por federaciones autonómicas o circuitos privados (pádel, *running*) que sólo sirven a sus competiciones cerradas. No abren a competiciones autogestionadas.

Compapption se posiciona en el hueco intermedio: la facilidad de adopción de una hoja de cálculo (gratis, registro inmediato, sin venta), la riqueza funcional de las plataformas comerciales (calendario, estadísticas, mensajería, notificaciones en tiempo real) y la apertura semántica de no estar atado a una federación.

## 2.2. Desarrollo asistido por inteligencia artificial: panorama actual

El segundo —y en este TFG el principal— campo a revisar es el del desarrollo de *software* asistido por inteligencia artificial. Desde la liberación de **GitHub Copilot** en 2021 y la posterior aparición de modelos generales de gran tamaño (la familia GPT, Claude, Gemini, Llama y derivados), la disciplina ha evolucionado con rapidez.

### 2.2.1. Tres paradigmas en uso

A día de hoy conviven tres paradigmas operativos:

1. **Auto-completado en tiempo real** (Copilot, *Cursor*, *Continue*). El asistente sugiere fragmentos de código mientras el ingeniero teclea. La integración es de baja fricción, pero la responsabilidad de la arquitectura, la coherencia entre archivos y la calidad final sigue siendo enteramente humana. Los estudios académicos de los últimos tres años muestran ganancias de productividad reales (≈30-50% en tareas rutinarias) pero también un incremento de defectos de seguridad atribuibles a sugerencias asumidas sin verificación.
2. **Edición agéntica de proyectos** (*Cursor* en modo *agent*, *Aider*, *Cline*). Un agente lee y modifica varios archivos en secuencia para implementar una *feature* o corregir un *bug*, dialogando con el usuario en lenguaje natural. Aporta contexto entre archivos pero suele perder coherencia en sesiones largas y carece de memoria estructurada entre sesiones.
3. **Sistemas multiagente con memoria persistente** (*Claude Code* con orquestación personalizada, *Devin*, *Cognition*). Varios agentes especializados —desarrollo, arquitectura, revisión, seguridad— coordinados por un agente principal o por reglas explícitas, con artefactos de memoria que sobreviven a la sesión. Es el paradigma que adopta este TFG.

### 2.2.2. Posicionamiento de la metodología de Compapption

La metodología documentada en el capítulo 5 toma el tercer paradigma como base y añade dos elementos que el autor considera diferenciales:

- **Memoria estructurada de tres niveles**: estado actual (`CONTEXTO.md`, ≤80 líneas, leído al arranque de cada sesión), historial de decisiones (`DECISIONES.md`, D01..D38), y log granular de sesiones (`session-log.md`, métricas por sesión). La distinción entre estado, decisiones y métricas es deliberada y se discute en detalle en §5.2.
- **Gobernanza explícita por reglas vinculantes**: archivos en `.claude/rules/` que constituyen el contrato entre el autor y los agentes. La regla más relevante es la "regla de oro" que reguló durante meses qué directorios podían ser modificados (§5.4).

### 2.2.3. Marcos personales del autor

Este TFG se conecta con dos *frameworks* personales del autor en desarrollo paralelo:

- **`Choreon-framework`**: marco para *Spec-Driven Development* con arquitectura coreografiada entre agentes. Los principios de orquestación que se aplican aquí son una instancia concreta del modelo más general de `Choreon`.
- **`Task-aware-pointer`**: patrón de memoria que optimiza qué fragmento del contexto inicial se carga al comenzar una tarea, evitando saturar la ventana de contexto con información irrelevante. La estrategia de cargar `CONTEXTO.md` (≤80 líneas) y bajo demanda el resto es una aplicación concreta de este patrón.

Ambos *frameworks* están publicados en [marionaya.com](https://www.marionaya.com) y se mencionan aquí únicamente como contexto profesional del autor; la metodología de Compapption es independiente y autocontenida.

---

# 3. Análisis de requisitos

## 3.1. Requisitos funcionales

El catálogo de requisitos funcionales se organiza por dominio, no por iteración. Se listan los más relevantes; el catálogo completo está en el anexo A.

**Autenticación y usuarios**

- RF-1. Un usuario debe poder registrarse con *username*, *email* y contraseña, aceptando explícitamente Términos y Política de privacidad.
- RF-2. La contraseña debe cumplir como mínimo 8 caracteres, una mayúscula y un dígito.
- RF-3. Tras 5 intentos fallidos consecutivos, la cuenta queda bloqueada 15 minutos.
- RF-4. Un usuario debe poder recuperar su contraseña vía email con enlace de un solo uso.
- RF-5. Un usuario debe poder editar su perfil, cambiar contraseña y solicitar la baja.

**Competiciones, equipos y jugadores**

- RF-6. Un usuario autenticado debe poder crear una competición, eligiendo deporte, formato (liga, *playoff*, mixto) y reglas específicas.
- RF-7. El creador de una competición es por defecto su admin y puede transferir el rol o invitar admins adicionales.
- RF-8. Un usuario debe poder crear un equipo, ser su manager por defecto y transferir el rol.
- RF-9. El manager de un equipo debe poder invitar a jugadores por *email* (con o sin cuenta).
- RF-10. El admin de competición debe poder inscribir equipos por código compartido, invitación directa o aprobación de solicitudes.

**Calendario, partidos, resultados**

- RF-11. La aplicación debe generar el calendario automáticamente según el formato de la competición.
- RF-12. El admin debe poder cambiar fecha, hora y lugar de cualquier partido programado.
- RF-13. Quien tenga rol de admin de competición o manager de uno de los equipos debe poder cargar resultado y eventos del partido.
- RF-14. La clasificación debe actualizarse automáticamente con cada resultado válido.

**Mensajería y notificaciones**

- RF-15. Cualquier par de usuarios con contexto compartido (mismo equipo, misma competición o invitación pendiente) debe poder iniciar una conversación 1-a-1.
- RF-16. La aplicación debe notificar en tiempo real (SSE) los eventos relevantes: mensajes, invitaciones, cambios de estado de tickets, resultados cargados, cambios de partido.
- RF-17. Un usuario debe poder consultar el histórico de notificaciones, marcarlas como leídas y eliminarlas.

**Soporte**

- RF-18. Un usuario autenticado debe poder abrir un *ticket* de soporte desde el *dropdown* de ayuda del *navbar*.
- RF-19. El admin de sistema debe poder gestionar todos los *tickets* desde el panel admin.

**Documentación**

- RF-20. La aplicación debe ofrecer un manual de usuario accesible sin salir del *frontend*.
- RF-21. La aplicación debe ofrecer un *tour* guiado por las vistas principales.

## 3.2. Requisitos no funcionales

- RNF-1. **Seguridad.** La aplicación debe seguir las recomendaciones del OWASP Top 10 en lo aplicable: cabeceras HSTS/CSP/X-Frame-Options/Referrer-Policy, autenticación con JWT firmado con HMAC-SHA512, *refresh token* en cookie *HttpOnly Secure SameSite=Strict*, *rate limiting*, validación de subida de archivos por *magic-bytes*, *honeypot* anti-bot, *single-flight* en refresh para evitar carrera de tokens, sincronización multi-pestaña al cerrar sesión.
- RNF-2. **Cumplimiento legal.** RGPD/LOPDGDD para datos personales, LSSI-CE para presencia online: política de privacidad, aviso legal, términos de uso, banner informativo de *cookies*, derechos ARCO operativos.
- RNF-3. **Rendimiento.** Una página debe cargar en ≤2 s en red 4G; las consultas paginadas no deben superar 200 ms en P95; los *endpoints* críticos del *dashboard* deben evitar problemas N+1.
- RNF-4. **Escalabilidad.** La arquitectura debe permitir un escalado vertical razonable hasta varios centenares de usuarios concurrentes sin rediseño. Multi-tenant *real* (varias organizaciones aisladas) queda fuera del alcance del TFG.
- RNF-5. **Mantenibilidad.** Cobertura de tests unitarios suficiente para detectar regresiones en *services* y *mappers*; auditorías de arquitectura y seguridad recurrentes en veredicto verde.
- RNF-6. **Usabilidad.** Interfaz adaptada a móvil y escritorio, manual de usuario disponible, *tour* guiado integrado.
- RNF-7. **Disponibilidad.** Sin SLA formal por la naturaleza no comercial del servicio; objetivo 99% de disponibilidad medida por monitorización ad-hoc.

## 3.3. Casos de uso principales

Se documentan los flujos completos en el anexo B. Los casos de uso principales son:

- CU-1. Registro y primer login de un usuario nuevo.
- CU-2. Creación de competición liga + inscripción de equipos + generación de calendario + carga de resultado de jornada + visualización de clasificación.
- CU-3. Aceptación de invitación de equipo desde *email*.
- CU-4. Conversación 1-a-1 entre dos usuarios.
- CU-5. Apertura y resolución de *ticket* de soporte.
- CU-6. Recuperación de contraseña.
- CU-7. Aplicación administrativa: bloqueo de cuenta tras intentos fallidos, eliminación de cuenta por solicitud RGPD.

---

# 4. Diseño

## 4.1. Arquitectura general

Compapption sigue una arquitectura clásica de tres capas con separación nítida entre cliente y servidor:

```
┌─────────────────────────────────────────────────────────────────┐
│  Cliente (navegador del usuario)                                │
│  • Angular 21 zoneless · signals · standalone components        │
│  • Tailwind 4 · LOCALE_ID 'es'                                  │
│  • SSE para notificaciones en tiempo real                       │
└──────────────────┬──────────────────────────────────────────────┘
                   │  HTTPS
                   ▼
┌─────────────────────────────────────────────────────────────────┐
│  Servidor de aplicación (hosting compartido (VPS))                         │
│  • Spring Boot 4 · Java 21                                      │
│  • Spring Security (JWT + refresh cookie)                       │
│  • RBAC con @PreAuthorize + RbacService                         │
│  • Bucket4j (rate limiting) · async logging                     │
└──────┬──────────────────────────────┬─────────────┬─────────────┘
       │                              │             │
       ▼                              ▼             ▼
┌─────────────┐            ┌──────────────────┐ ┌─────────────┐
│  MySQL 8    │            │  Cloudinary      │ │  SMTP       │
│  hosting    │            │  (imágenes)      │ │  hosting    │
└─────────────┘            └──────────────────┘ └─────────────┘
```

La elección de cada componente está justificada en §4.5.

## 4.2. Modelo de datos

El modelo persistente cuenta con **24 entidades JPA** que se agrupan en cinco subdominios:

- **Auth y usuarios:** `Usuario`, `Rol`, `UsuarioRolCompeticion`.
- **Competición:** `Competicion`, `Configuracion` (reglas), `Deporte`, `TipoEstadistica`.
- **Equipo y jugadores:** `Equipo`, `Jugador`, `EquipoJugador`, `EquipoManager`, `SolicitudVinculacionJugador`.
- **Partidos y eventos:** `Evento`, `Estadistica`, `Clasificacion`.
- **Operación:** `Conversacion`, `Mensaje`, `Notificacion`, `Invitacion`, `Ticket` (incorporada en sesión S026), `LogModificacion`.

El diagrama entidad-relación completo está en el anexo C. Los puntos de modelado más relevantes son:

- **DTOs Simple+Detalle**: cada entidad relevante se proyecta a dos DTOs (`*SimpleDTO` para listados ligeros, `*DetalleDTO` con relaciones cargadas). MapStruct genera el mapeo en compilación.
- **`@Formula` y `@Where`**: se usan para cálculos derivados no triviales (p. ej. `numEquiposActivos` en `Competicion`) sin viajar a la base de datos.
- **JOIN FETCH explícitos** en queries críticas para evitar N+1 (D33).
- **Soft-delete por flag `activo`** en `EquipoJugador` para preservar histórico estadístico al dar de baja a un jugador.

## 4.3. Autenticación y RBAC

La autenticación combina dos artefactos:

- **Access token JWT** firmado con HMAC-SHA512, 15 minutos de vida, almacenado en `localStorage` del cliente. Contiene `sub` (id de usuario), `userId`, `esAdminSistema` y la lista `competiciones` con los roles del usuario en cada competición a la que pertenece.
- **Refresh token** en cookie *HttpOnly Secure SameSite=Strict Path=/auth*, 7 días de vida, no accesible desde JavaScript. Se usa para emitir nuevos *access tokens* sin pedir credenciales al usuario.

El cliente usa un *interceptor* con *single-flight*: si varias peticiones reciben 401 simultáneas, sólo una dispara el *refresh* y las demás esperan el resultado, evitando una carrera de tokens.

El **RBAC** opera en dos niveles:

- **Anotación `@PreAuthorize`** en cada *endpoint* del *backend* con expresiones como `@rbacService.isAdminCompeticion(#competicionId, authentication)`.
- **Guards de Angular** y *signals computed* en el *frontend* que ocultan o deshabilitan acciones que el usuario no puede realizar, sin esperar la respuesta del *backend*.

El *frontend* nunca toma decisiones de seguridad: sólo refleja lo que el *backend* permitirá. La doble capa es ergonomía + defensa, no autoridad.

## 4.4. Defensa en profundidad

La sesión de *Sprint 4* (D34) introdujo un conjunto coordinado de medidas de defensa en profundidad:

- **Bucket4j** para *rate limiting* por IP en los *endpoints* sensibles (login, register, recuperar-password).
- **Magic-bytes** en la subida de imágenes: se verifica que el contenido del archivo coincida con la cabecera declarada (`image/jpeg`, `image/png`, `image/webp`); cualquier discrepancia se rechaza.
- **Cabeceras de seguridad**: `Strict-Transport-Security`, `Content-Security-Policy` con `connect-src` y `img-src` explícitos, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`.
- **Sincronización multi-pestaña** de cierre de sesión vía evento `storage` del navegador: si el usuario cierra sesión en una pestaña, todas las demás se cierran a los pocos segundos.
- **Honeypot anti-bot** en el formulario de registro: un campo oculto por CSS y `aria-hidden` que los humanos no rellenan. Si llega no vacío, el *backend* simula éxito sin crear cuenta (no se le informa al *bot* de que ha sido detectado).
- **Galería de UI oculta en producción**: la ruta `/_ui` que sirve la galería de componentes para desarrollo se elimina del bundle de producción mediante una construcción condicional.

## 4.5. Justificación del *stack*

| Componente | Elección | Por qué |
|---|---|---|
| Lenguaje *backend* | **Java 21** | LTS reciente, *records*, *pattern matching*, *virtual threads* disponibles |
| Marco *backend* | **Spring Boot 4.0.2** | Estándar industrial; ecosistema maduro de Security, Data, Mail |
| Persistencia | **MySQL 8** | El hosting ofrece MySQL gestionado en su plan; soporte transaccional suficiente |
| Imágenes | **Cloudinary** | *Free tier* generoso (25 GB), entrega CDN, transformaciones *on-the-fly* |
| Correo | **SMTP del hosting** | Mismo proveedor que el *hosting*; remitente con dominio propio sin coste extra |
| Lenguaje *frontend* | **TypeScript 5.9** | Tipado estático moderno con *narrowing* avanzado |
| Marco *frontend* | **Angular 21.2 zoneless con signals** | Reactividad estructural, mejor *performance* sin Zone.js |
| Estilos | **Tailwind 4.2** | Utility-first acelera el desarrollo y reduce SCSS custom |
| Mapper | **MapStruct 1.6.3** | Mapeo en compilación, sin reflexión, errores en *build* |
| JWT | **JJWT 0.12.6** | Implementación moderna y bien mantenida |
| Pruebas | **JUnit 5 + Mockito + AssertJ + Postman/Newman** | Cobertura unitaria + integración externa |

El criterio dominante en la elección no fue novedad por novedad, sino **idoneidad para el contexto académico-profesional**: cada pieza es una herramienta que un ingeniero podría defender en una entrevista técnica sin pestañear.

---

# 5. Metodología de desarrollo IA-céntrico

> *Este capítulo es el central de la tesis. Documenta la metodología con la que se ha construido la aplicación, justifica las decisiones de diseño del propio sistema multiagente y aporta métricas reales de la ejecución.*

## 5.1. Visión general del sistema

El desarrollo de Compapption se ha realizado íntegramente sobre **Claude Code** (la CLI oficial de Anthropic), con una capa de orquestación personalizada construida durante el propio proyecto. El sistema combina cinco elementos que se discuten en las secciones siguientes:

1. Un **catálogo de agentes especializados** (`.claude/agents/`) que cubren los roles habituales de un equipo: desarrollo, arquitectura, revisión, seguridad, documentación.
2. Un **subsistema de memoria persistente entre sesiones** (`docs/contexto/`, `docs/logs/`) con tres niveles: estado actual, historial de decisiones y log granular de sesiones.
3. Un conjunto de **skills** y **comandos slash** (`.claude/skills/`, `.claude/commands/`) que reducen a un solo *prompt* las operaciones recurrentes.
4. Un cuerpo de **reglas vinculantes** (`.claude/rules/`) que constituye el contrato entre autor y agentes y que evoluciona con el proyecto.
5. Un **bucle de auditorías recurrentes** (`docs/auditorias/`) que sustituye la revisión por pares como fuente principal de calidad.

El argumento defendido en este capítulo es que **estos cinco elementos, combinados, permiten a una sola persona mantener un proyecto profesional con la disciplina y calidad de un equipo pequeño**.

## 5.2. Arquitectura del sistema multiagente

El catálogo de agentes desplegados en `.claude/agents/` al cierre de la sesión S026 incluye:

- **`spring-dev`** — implementación de *features* en el *backend* siguiendo los patrones establecidos del proyecto (Spring Boot 4, MapStruct, Lombok, RBAC con `@PreAuthorize`). Verifica compilación con `mvn clean compile` al terminar.
- **`angular-dev`** — implementación en el *frontend* siguiendo el patrón estándalone + signals.
- **`spring-architect`** — auditor *senior* de arquitectura *backend*: Spring Boot, JPA, antipatrones, código limpio. Solo lectura, genera informe en `docs/auditorias/`.
- **`angular-architect`** — equivalente para *frontend*.
- **`security-auditor`** — auditor *red-team* del *backend*: OWASP Top 10, JWT, IDOR, exposición de DTOs, *secrets*, validación insuficiente.
- **`security-auditor-front`** — auditor *red-team* *client-side*: bypass de *guards*, *leaks* en *interceptors*, XSS por sanitización rota, *open redirects*, fugas en *bundle*, *token storage hygiene*.
- **`code-reviewer`** — revisor de calidad de código (bugs, antipatrones, lógica de negocio). Distinto de los *architect* en que no audita el modelo, sino la implementación.
- **`postman-tester`** — ejecutor de tests Newman/Postman.
- **`angular-tester`** — ejecutor y generador de tests Angular.
- **`context-manager`** — actualiza `CONTEXTO.md`, `DECISIONES.md` y `session-log.md` al cierre de cada sesión.
- **`guide-reader`** — explorador del repositorio guía (`proyecto-tfg`) para responder preguntas sobre decisiones, planes y agentes.
- **`real-checker`** *(deprecated D20)* — auditor que comparaba estado del repo guía con el real. Quedó obsoleto cuando se unificó la fuente de verdad en el repositorio real.

A esto se añaden los agentes integrados de Claude Code: `Plan` (planificación de implementación), `Explore` (búsqueda en el código), `general-purpose` (tareas no especializadas).

**Patrón de coreografía adoptado.** El agente principal de la sesión es el conversacional de Claude Code, que delega en *subagents* especializados cuando la tarea lo requiere. La delegación es explícita y parametrizada: cada llamada a un *subagent* incluye un *prompt* autocontenido con el contexto necesario, y el *subagent* devuelve un resultado sintetizado al agente principal. No hay paso de mensajes entre *subagents*: el grafo es siempre estrella, con el agente principal en el centro.

Esta decisión —estrella en lugar de cadena— es deliberada. Una cadena de agentes (donde el resultado de A se pasa directo a B) es más expresiva pero también más frágil: un error en A se propaga sin oportunidad de inspección humana. La estrella mantiene al agente principal como única autoridad de coordinación y permite al usuario interrumpir, redirigir o supervisar sin tener que entender el estado interno de cada *subagent*.

## 5.3. Gestión de memoria y contexto entre sesiones

Uno de los problemas centrales del desarrollo asistido por IA es que la **ventana de contexto del modelo es finita y la sesión es efímera**. Si no se diseña una estrategia de memoria, cada sesión empieza desde cero, repitiendo decisiones ya tomadas, olvidando convenciones acordadas, y forzando al humano a re-explicar todo. Compapption resuelve este problema con un **subsistema de memoria persistente de tres niveles** que vive en el repositorio `proyecto-tfg`.

### 5.3.1. Nivel 1: estado actual (`CONTEXTO.md`)

Documento de **≤80 líneas** que se carga al inicio de cada sesión. Contiene:

- Fase actual del proyecto.
- Trabajo realizado en sprints recientes.
- Pendiente inmediato.
- Contexto técnico relevante (*stack*, decisiones activas).
- Las cinco decisiones más recientes.
- Punteros a documentos clave.

La restricción de ≤80 líneas es un parámetro deliberado: lo suficiente para reconstruir el estado del proyecto, lo bastante corto para no consumir presupuesto de contexto. El valor concreto se ajustó iterativamente; valores más bajos (40 líneas) perdían contexto crítico, valores más altos (150 líneas) saturaban innecesariamente.

### 5.3.2. Nivel 2: historial de decisiones (`DECISIONES.md`)

Listado cronológico de decisiones estratégicas con identificador correlativo (D01, D02, ..., D38, ...). Cada decisión registra:

- Identificador y fecha.
- Título descriptivo.
- Contexto (qué motivó la decisión).
- Decisión tomada.
- Alternativas consideradas y por qué se descartaron.

`DECISIONES.md` no se carga por defecto en cada sesión —sería demasiado largo—, pero los agentes pueden consultarlo bajo demanda cuando una conversación toca un tema previamente decidido. Es la memoria de largo plazo del proyecto.

### 5.3.3. Nivel 3: log granular (`session-log.md`)

Cada sesión productiva queda registrada con: fecha, hora de inicio y cierre, duración, tareas completadas, contexto actualizado, decisiones nuevas registradas. El log permite reconstruir métricas reales del proyecto (§5.8).

### 5.3.4. Patrón "task-aware pointer"

La estrategia que combina los tres niveles es una aplicación concreta del patrón **`Task-aware-pointer`** del autor: cargar al inicio el mínimo necesario (CONTEXTO.md) y consultar el resto bajo demanda según la tarea actual. La alternativa —cargar todo al inicio— es inviable: un proyecto con 38 decisiones y 26 sesiones no cabría en la ventana de contexto sin desplazar el código mismo.

## 5.4. Gobernanza por reglas vinculantes

El subdirectorio `.claude/rules/` contiene los archivos que constituyen el **contrato entre el autor y los agentes**: lo que se puede hacer, lo que no se puede hacer, y lo que requiere autorización previa.

La regla más significativa de toda la historia del proyecto es la conocida internamente como "regla de oro", recogida en `.claude/rules/golden-rule.md`. Su evolución resume el aprendizaje del sistema:

1. **D01..D19 (estricta).** Los agentes podían leer el código real (`compapptition/api`, `compapptition/front-web`) pero **nunca escribir** en él. Toda nueva implementación ocurría primero en el repositorio guía (`proyecto-tfg/backend/`, `proyecto-tfg/frontend/`) y se "portaba" al real con un agente específico (`/adapt-to-real`). El motivo era la **trazabilidad**: cualquier cambio pasaba por una doble validación humana antes de entrar al repositorio real.
2. **D19 (relajación parcial).** Tras semanas de fricción operativa (cada cambio implicaba esfuerzo de portabilidad doble), la regla se relajó: los agentes podían escribir directamente en el real, pero seguían existiendo los repositorios duplicados.
3. **D20 (eliminación).** El repositorio guía se vacía de código. El código sólo vive en el real. La guía conserva docs, agentes, decisiones y planes. La trazabilidad se garantiza ahora por `git log` y `DECISIONES.md`, no por duplicación.

Esta evolución es ilustrativa: una regla excesivamente conservadora puede generar más fricción que la que evita. La gobernanza es viva, no un código moral inmutable.

Otras reglas activas:

- Convenciones de código por proyecto (Spring Boot patterns, Angular standalone+signals, MapStruct, Lombok).
- Política de tests: añadir tests unitarios al cubrir nueva funcionalidad de servicio o mapper; los controllers se cubren en Postman.
- Política de auditorías: ejecutar las cuatro auditorías originales tras hitos significativos y re-auditar tras cada Sprint.

## 5.5. *Skills* y comandos slash

`.claude/skills/` y `.claude/commands/` contienen operaciones recurrentes empaquetadas para invocarse con un único comando. Las más usadas:

- **`/save-context`** — al final de una sesión productiva, dispara al `context-manager` para que actualice `CONTEXTO.md`, registre decisiones nuevas y cierre la entrada de `session-log.md`.
- **`/check-status`** — invoca al `real-checker` (modo audit-only desde D20) para reportar progreso del proyecto real respecto al planning.
- **`/run-tests`** — invoca al `postman-tester` con la colección Newman.
- **`/plan-feature`** — invoca al agente `Plan` con contexto del proyecto para generar un plan estructurado de implementación.
- **`/audit-spring`, `/audit-angular`, `/audit-security`, `/audit-security-front`** — disparan los auditores especializados.
- **`/gen-crud`** *(deprecated tras D20)* — generaba el *boilerplate* completo de un CRUD en el repositorio guía. Se retiró cuando dejó de tener sentido la duplicación guía/real.

El valor de los *skills* no es técnico —cualquiera podría escribir esos *prompts* a mano— sino **cognitivo**: reducen la fricción de hacer lo correcto. Si "actualizar el contexto" es un comando único, ocurre todos los días; si es una serie de pasos a recordar, ocurre una vez al mes.

## 5.6. Auditorías recurrentes como bucle de calidad

El sustituto principal de la "revisión por pares humana" en este TFG es el **bucle de auditorías recurrentes**. La cadencia es:

1. **Cuatro auditorías originales** al cierre de la fase F9 ampliada: arquitectura *backend*, arquitectura *frontend*, seguridad *backend*, seguridad *frontend*. Las ejecutan agentes auditores especializados (`spring-auditor`, `angular-auditor`, `security-auditor`, `security-auditor-front`) con permisos de solo lectura, *prompts* y reglas de evaluación distintas a las de los agentes implementadores (`spring-dev`, `angular-dev`), e invocación desacoplada del flujo de desarrollo. Cada una genera un informe en `docs/auditorias/` con hallazgos clasificados por severidad (crítico, alto, medio, bajo).
2. **Sprints de remediación** que cierran los hallazgos críticos y altos, con identificadores trazables (Sprint 0 al Sprint 5).
3. **Re-auditorías post-Sprint** para verificar que los hallazgos quedan cerrados sin introducir regresiones.
4. **Decisión de diferir** explícitamente los hallazgos no resueltos (con identificador, justificación y fecha objetivo).

Al cierre de la sesión S026 el conjunto de auditorías incluye 13 informes en `docs/auditorias/`: las 4 originales más 9 re-auditorías por Sprint. **Todas en veredicto verde** salvo elementos diferidos a la *roadmap* post-defensa, que están documentados en el plan canónico.

Auditar la propia metodología: una de las re-auditorías de seguridad (post-S1) detectó un fallo crítico en la rotación de tokens que el desarrollo agéntico no había identificado durante la implementación. Esto justifica empíricamente el bucle: **el mismo sistema que escribe el código no es buen juez de su seguridad; el juicio adecuado lo da otro agente con prompt distinto y enfoque adversarial**.

## 5.7. Decisiones (D01..D38+) como traza completa

`DECISIONES.md` es la documentación primaria del proyecto. A diferencia del *commit log* —que cuenta el qué—, las decisiones cuentan el **por qué**. Un revisor que entre en frío puede reconstruir el razonamiento detrás de cualquier elección sin abrir un *issue tracker*.

Decisiones particularmente representativas:

- **D17.** Adopción del repo guía vs real (revertida por D20).
- **D18.** F9 ampliado con mensajería 1-a-1 y notificaciones SSE.
- **D19.** Imágenes vía Cloudinary con *signed upload*, sustituyendo `byte[]` previo.
- **D29..D35.** Sprints 0-5 con hallazgos por *bloqueante crítico*, *seguridad atómica*, *rendimiento N+1*, *defensa en profundidad*, *calidad código*.
- **D31.** Rotación de credenciales tras descubrir que un informe de auditoría inicial las contenía hardcoded; implementa la redacción retroactiva.
- **D36.** Notificación automática de partidos (24h antes) con *fallback* manual.
- **D37.** Sistema de tickets in-app adelantado a la versión 0.0.1.
- **D38.** Separación de buzones legal vs operativa centralizada en una constante TypeScript.

Cada decisión es una unidad de coherencia: si más adelante el equipo (o el autor en una sesión futura, o un agente) cuestiona una elección, el contexto de la decisión está disponible para retomar el debate con conocimiento, no desde cero.

## 5.8. Métricas reales de ejecución

Datos extraídos del `session-log.md` y del repositorio al cierre de S026:

| Métrica | Valor |
|---|---|
| Sesiones productivas registradas | 26 |
| Duración media por sesión | ≈175 min |
| Decisiones estratégicas registradas | 40 (D01..D41 con hueco intencional en D39) |
| Auditorías ejecutadas | 13 (4 originales + 8 post-Sprint + 1 análisis A4 endpoints) |
| Sprints de remediación | 6 (S0..S5) + Sprint 6 ampliado (tests + manual técnico) |
| *Hotfixes* documentados | 8 |
| Tests JUnit en *backend* | 200 (200/200 verdes, post P0.4 + magic-bytes) |
| Tests unit *frontend* (Karma + Jasmine) | 219 (219/219 verdes, *coverage threshold* bloqueante 80/60/78/80) |
| Tests E2E (Playwright + Mailpit + BD test) | 14 ejecutables / 17 totales (3 *skipped* a la espera de *seed helpers* 0.0.2) |
| Tests Postman | 107 (113 originales − 6 retirados en P0.4) |
| Endpoints REST | 113 (105 vigentes + 8 reservados-0.0.2; 6 retirados pre-deploy en P0.4) |
| Entidades JPA | 24 |
| Migraciones SQL | 6 (002..006 + 001 inicial) |
| Líneas de código en `compapptition/api` | 19 539 (`src/main/java`) + 5 877 (`src/test/java`) = 25 416 LoC Java |
| Líneas de código en `compapptition/front-web` | 11 346 (`src` `.ts/.html/.scss`) + 3 061 (`*.spec.ts`) + 658 (`e2e`) = 15 065 LoC TS/HTML/SCSS |

La interpretación de estas métricas, comparadas con un proyecto de scope equivalente desarrollado por un equipo humano clásico, está en §9.2.

## 5.9. Limitaciones detectadas y mitigaciones

El método tiene límites bien identificados durante la ejecución:

- **Drift entre sesiones.** Sin la disciplina del nivel 1 de memoria, los agentes proponen soluciones inconsistentes entre sesiones. Mitigación: `CONTEXTO.md` y la disciplina de cargarlo siempre al inicio.
- **Sobre-ingeniería.** Los agentes generales tienden a añadir capas, abstracciones, *factories*, *handlers* que no estaban en la *especificación*. Mitigación: *prompts* explícitos pidiendo simplicidad y revisión humana del *diff* antes de aceptar.
- **Alucinaciones de API.** Los agentes pueden inventar métodos o anotaciones que no existen. Mitigación: ejecutar `mvn clean compile` y `npm run build` tras cada cambio significativo, no esperar a final de sprint.
- **Estimaciones humanas no aplican.** Con desarrollo agéntico bien orquestado, las estimaciones humanas tradicionales (1 día = 8 h) son típicamente 3-5× excesivas. El autor calibra estimaciones específicas para su flujo agéntico.
- **Dependencia operativa de un servicio externo.** Si la API de Anthropic está caída, el desarrollo se detiene. Mitigación documental: la metodología es replicable con cualquier modelo capaz, no exclusiva de Claude.

---

# 6. Implementación

> *Este capítulo narra los retos técnicos clave de la implementación, organizado por reto. No pretende sustituir al código fuente como documentación canónica; sirve para que el tribunal pueda navegar las piezas más sustantivas con un mapa.*

## 6.1. Autenticación: JWT con refresh-cookie y single-flight

El módulo de autenticación combina varias piezas no triviales:

- `AuthService` (*backend*) gestiona registro, login, refresh, logout, recuperación y reset de contraseña.
- `JwtAuthenticatorFilter` valida el *access token* en cada petición.
- En el *frontend*, un `refresh.interceptor` con *single-flight* protegido por `BehaviorSubject` evita la carrera de tokens cuando varias peticiones reciben 401 simultáneas.
- El cierre de sesión multi-pestaña usa el evento `storage` del navegador.

El módulo de autenticación cristalizó como resultado del Sprint 1 (decisión D30, *Auth hardening*) tras la auditoría de seguridad inicial (informe `2026-05-02-seguridad.md`). El diseño combina cuatro piezas no triviales que se refinaron iterativamente.

**`AuthService` en backend.** Centraliza el flujo completo: registro con validación de complejidad de contraseña (mínimo 8 caracteres, una mayúscula, un dígito), login con verificación BCrypt, generación de pareja *access* JWT (15 minutos) + *refresh* JWT (24 horas), refresh con rotación, logout que invalida la cookie y recuperación de contraseña por correo con token de un solo uso. Los métodos críticos están protegidos por `@Transactional` y emiten eventos de dominio que el *logger* asíncrono registra.

**`JwtAuthenticatorFilter` como filtro de cabecera.** Extiende `OncePerRequestFilter` y se ejecuta antes del filtro estándar de Spring Security. Valida el *access token* del *header* `Authorization: Bearer <token>` y, en caso de *endpoints* SSE, acepta también el `?token=` por *query string* (necesario porque `EventSource` del navegador no soporta cabeceras personalizadas).

**`refresh.interceptor` en frontend con *single-flight*.** El reto resuelto aquí merece detalle porque ilustra una clase de *bug* típica de SPAs con autenticación. Cuando varias peticiones HTTP simultáneas reciben un 401 al expirar el *access token*, el comportamiento *naive* es que cada una dispare su propio *refresh*. El servidor invalida el primer *refresh*, los siguientes fallan con 401 y el usuario es expulsado. La solución implementada usa un `BehaviorSubject<boolean>` que protege la sección crítica: la primera petición que detecta 401 dispara el *refresh* y emite a `true`; las siguientes esperan a que ese sujeto emita y reintentan con el nuevo token. Si el *refresh* falla, todas se rechazan en cascada y se cierra sesión.

**Cierre multi-pestaña por `storage event`.** Cuando una pestaña cierra sesión, el evento del navegador notifica a las demás pestañas abiertas que también limpien estado y redirijan al *login*. Esto evita el caso de pestañas zombi que mantienen UI privilegiada con sesión inválida.

Las decisiones D29 (Sprint 0, RBAC bloqueantes), D30 (*Auth hardening*), D31 (mitigación dual de S-2 con redacción inmediata + rotación diferida) y D34 (Sprint 4, *defense in depth*: *rate limit*, *lockout*, *magic-bytes*, CSP) refinaron progresivamente este módulo. La trazabilidad completa de auditoría → decisión → cierre está en `docs/auditorias/` y `docs/50-decisiones/sprints.md`.

## 6.2. RBAC: `@PreAuthorize` + `RbacService`

Cada *endpoint* sensible declara su política con una expresión SpEL que invoca al *bean* `RbacService`. El *frontend* consume la lista `competiciones` del JWT para reflejar la misma política sin esperar al *backend*.

El sistema RBAC opera en dos niveles: el **rol global** (administrador del sistema) y los **roles por competición** (`ADMIN_COMPETICION`, `ARBITRO`, `MANAGER_EQUIPO`, `JUGADOR`, `INVITADO`). Cada `Usuario` puede tener distinto rol en distintas competiciones, lo que requiere evaluación contextual en cada petición.

**Mecanismo de evaluación.** Cada *endpoint* sensible declara su política con una expresión SpEL que invoca el *bean* `RbacService`:

```java
@PreAuthorize("@rbacService.puedeEditarCompeticion(#idCompeticion, principal)")
@PutMapping("/competiciones/{idCompeticion}")
public CompeticionDetalleDTO actualizar(...)
```

`RbacService` resuelve el rol del usuario en la competición concreta consultando `UsuarioRolCompeticion` y aplicando reglas de jerarquía (un `ADMIN_COMPETICION` hereda capacidades de roles inferiores). El *frontend* recibe en el JWT la lista resumida de competiciones con su rol, lo que permite reflejar la política sin esperar al *backend* (oculta menús, deshabilita botones), aunque el *backend* siempre tiene la última palabra.

**Matriz operativa de roles × acciones representativas:**

| Acción | ADMIN_SISTEMA | ADMIN_COMP | ÁRBITRO | MANAGER | JUGADOR | INVITADO |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Crear competición | ✓ | — | — | — | — | — |
| Editar configuración de competición | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ |
| Generar calendario | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ |
| Cargar resultado de partido | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ |
| Inscribir equipo | ✓ | ✓ | ✗ | ✓ (su equipo) | ✗ | ✗ |
| Editar plantilla de equipo | ✓ | ✓ | ✗ | ✓ (su equipo) | ✗ | ✗ |
| Ver clasificación | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Enviar mensaje 1-a-1 | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ |
| Ver detalle de jugador | ✓ | ✓ | ✓ | ✓ (su equipo) | ✓ (sí mismo) | ✗ |
| Crear *ticket* de soporte | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ |

**Caso de uso completo: editar la configuración de una competición.**

1. El cliente envía `PUT /competiciones/42` con el JWT en el *header*.
2. `JwtAuthenticatorFilter` valida la firma y extrae el `principal` (el usuario autenticado).
3. Spring Security resuelve la expresión `@PreAuthorize`: invoca `rbacService.puedeEditarCompeticion(42, principal)`.
4. `RbacService` consulta `UsuarioRolCompeticion` filtrando por `idUsuario` y `idCompeticion=42`.
5. Si el rol resuelto es `ADMIN_COMPETICION` o `esAdminSistema=true`, devuelve `true`. En cualquier otro caso devuelve `false`.
6. Si la evaluación es `false`, Spring Security responde 403 sin llegar al *controller*.
7. Si es `true`, el *controller* delega en `CompeticionService.actualizar(...)`, que aplica validaciones de negocio adicionales antes de persistir.

Este diseño garantiza tres propiedades: la política RBAC vive junto al *endpoint* que la aplica (legibilidad), el estado de roles está centralizado en una sola tabla (consistencia), y el *frontend* nunca decide solo (defensa en profundidad).

## 6.3. Mensajería 1-a-1 con SSE

`Conversacion` y `Mensaje` modelan la mensajería; `NotificacionService` mantiene un mapa concurrente de `SseEmitter` por usuario y entrega los mensajes en tiempo real a las pestañas activas. Los mensajes se persisten siempre, incluso si el destinatario no está conectado.

La mensajería en tiempo real combina dos canales: **persistencia siempre** (los mensajes se almacenan en BD aunque el destinatario no esté conectado) y **entrega en vivo** vía Server-Sent Events cuando lo está.

**Estructura del backend.** `NotificacionService` mantiene un `ConcurrentHashMap<Long, SseEmitter>` que asocia el `idUsuario` a la conexión SSE actual. Cuando un usuario abre el *endpoint* `GET /notificaciones/stream?token=...`, se crea (o reutiliza) su *emitter*. Cuando otro usuario le envía un mensaje, `MensajeriaService` persiste el mensaje y delega a `NotificacionService.notificarMensajeNuevo(idDestinatario, dto)`, que recupera el *emitter* y emite. Si el destinatario no tiene *emitter* activo (no conectado), el mensaje queda en BD esperando la próxima conexión.

**Manejo de *timeouts* en backend.** Spring permite configurar un *timeout* sobre el `SseEmitter`. La implementación usa `0L` (sin *timeout*): la conexión vive mientras el cliente la mantenga. Esto evita reconexiones innecesarias por cierres del servidor. La consecuencia es que el servidor debe tolerar conexiones largas (potencialmente miles si el sistema escalara), lo que en *hosting* compartido limita el techo del producto. Es una limitación conocida y aceptada para 0.0.1.

**Reconexión automática del cliente con *backoff*.** El *frontend* usa la API nativa `EventSource`, que reconecta automáticamente cuando la conexión se corta (red intermitente, suspensión del navegador, reinicio del servidor). El intervalo de reconexión se controla con la cabecera `retry: <ms>` que el *backend* emite al inicio de cada conexión:

```java
emitter.send(SseEmitter.event()
    .name("connected")
    .reconnectTime(3000)
    .data("ok"));
```

Para evitar tormenta de reconexiones tras una caída del servidor, el *frontend* implementa **backoff exponencial con *jitter*** sobre el `retry` base: 3 segundos para la primera reconexión, 6 segundos para la siguiente, hasta un techo de 60 segundos, con ±20% de *jitter* aleatorio. Esto se programa fuera de `EventSource` (que no soporta *backoff* nativo) escuchando el evento `error` y forzando `eventSource.close()` + `setTimeout(reconectar, delay)`.

**Eventos transmitidos.** El *stream* emite cuatro tipos de evento: `mensaje-nuevo`, `notificacion`, `partido-proximo` (recordatorio antes del partido), `ticket-actualizado`. Cada evento es un JSON tipado que el *frontend* procesa con un *handler* específico. `NotificacionService` (cliente) mantiene la lista en `signal()` y los componentes que la consumen reaccionan automáticamente sin llamadas HTTP adicionales.

**Limitación reconocida.** SSE es unidireccional (servidor → cliente). Para una conversación bidireccional el cliente sigue usando POST clásico al *backend*. Esto es deliberado: WebSocket añadiría complejidad infraestructural sin valor incremental para el volumen actual.

## 6.4. Generación de calendario

`CalendarioService` encapsula la generación automática del calendario según el formato de la competición:

- `LIGA` y `LIGA_IDA_VUELTA` — *round-robin* clásico.
- `PLAYOFF` — *bracket* eliminatorio aleatorio.
- `LIGA_PLAYOFF` — fase de liga seguida de eliminatoria con los N primeros.
- `GRUPOS_PLAYOFF` — fase de grupos *round-robin* seguida de eliminatoria.

`CalendarioService` actúa como *strategy resolver*: recibe la competición y delega en el generador apropiado según `formatoCompeticion`. Cada generador es una clase específica con interfaz común (`generar(competicion: Competicion): List<Partido>`).

**`LIGA` y `LIGA_IDA_VUELTA` — *round-robin* con algoritmo del círculo.** Para `n` equipos, se generan `n-1` jornadas en `LIGA` (cada equipo se enfrenta a todos los demás una vez) o `2(n-1)` jornadas en `LIGA_IDA_VUELTA`. Si `n` es impar, se añade un equipo "fantasma" cuyos partidos cuentan como descanso. El algoritmo del círculo fija un equipo y rota los demás:

```
Equipo 0 fijo
Equipos 1..n-1 rotan en sentido horario una posición por jornada
Cada jornada se forman parejas (0, n-1), (1, n-2), ..., ((n/2)-1, n/2)
```

El test asociado (`CalendarioServiceTest.testLigaRoundRobinNumImpar`) verifica que con 7 equipos se generan exactamente 7 jornadas con un descanso por jornada y todos los enfrentamientos exactamente una vez.

**`PLAYOFF` — *bracket* eliminatorio.** Si el número de equipos no es potencia de 2, se introduce una ronda preliminar con los equipos peor clasificados (o aleatorios si no hay clasificación previa) hasta dejar un cuadro de potencia 2. La implementación construye el árbol de eliminatorias de forma recursiva: cada partido tiene `siguientePartido` que se rellena al cargar el resultado del actual. El test asociado verifica que con 5 equipos se generan correctamente la ronda preliminar (1 partido) + cuartos (2 partidos jugando contra los 3 directamente clasificados) + semis + final.

**`LIGA_PLAYOFF` — composición.** Se ejecuta primero el generador de `LIGA` y, al finalizar la fase regular (todos los partidos cerrados), un *trigger* de `EventoService` invoca el generador de `PLAYOFF` con los `N` primeros equipos según clasificación final. `N` es configurable en la competición (típicamente 4 u 8).

**`GRUPOS_PLAYOFF` — generador compuesto.** Distribuye los equipos en `G` grupos balanceados, ejecuta `LIGA` dentro de cada grupo, y al cerrar todos los grupos genera el *playoff* con los clasificados de cada grupo (típicamente 2 por grupo). La distribución usa un *snake draft* sobre la clasificación previa si existe, o aleatorio si no.

**Validación cruzada con bloqueos de fecha.** Cada generador respeta los bloqueos de fecha de la competición (descansos por *playoffs* en otras ligas, festivos del organizador). Los partidos se programan en *slots* horarios disponibles, separados por al menos 30 minutos para permitir cambios de pista.

Los algoritmos completos con sus tests ocupan aproximadamente 400 líneas en `CalendarioService` y 600 líneas de tests. Cobertura unitaria al 87% (los caminos no cubiertos son *edge cases* con menos de 3 equipos, no operativos).

## 6.5. Estadísticas y clasificación

La clasificación se recalcula al cargar resultados; las estadísticas individuales se acumulan a partir de los eventos del partido (goles, asistencias, tarjetas). El sistema es agnóstico al deporte: cada deporte declara sus `TipoEstadistica` (p. ej. `GOL`, `ASISTENCIA`, `TARJETA_AMARILLA` para fútbol; `PUNTO`, `REBOTE`, `ASISTENCIA` para baloncesto).

El modelo de estadísticas está diseñado para no requerir cambios estructurales al añadir un deporte nuevo. La extensibilidad se logra con una tripla `Deporte` → `TipoEstadistica` → `EstadisticaJugadorEvento` donde solo el catálogo de tipos cambia entre deportes.

**Estructura del modelo:**

```
Deporte (id, nombre)
   ↓ 1..*
TipoEstadistica (id, deporte_id, codigo, nombre, valorPuntos)
   ↓ 1..*
EstadisticaJugadorEvento (id, evento_id, jugador_id, tipoEstadistica_id, valor, minuto)
```

`Deporte` define los deportes soportados. `TipoEstadistica` define los tipos de evento computables para cada deporte (un `GOL` en fútbol, un `TRIPLE` en baloncesto). `EstadisticaJugadorEvento` registra el evento concreto durante el partido, con referencia al `TipoEstadistica` y datos específicos si la estadística los requiere.

**Cómputo de clasificación y estadísticas individuales.** `ClasificacionService` proyecta los `EstadisticaJugadorEvento` agrupados por jugador y equipo, aplicando los `valorPuntos` configurados por deporte. Un `GOL` en fútbol vale 1 punto en estadística individual y contribuye al marcador del equipo; un `TRIPLE` en baloncesto vale 3 puntos al marcador y 1 al contador "triples del jugador". El servicio es agnóstico al deporte: lee la configuración y la aplica.

**Ejemplo: añadir tenis al catálogo de deportes.**

Pasos sin cambio de código:

1. Insertar `Deporte("Tenis")` en BD.
2. Insertar tipos de estadística asociados: `JUEGO_GANADO` (`valorPuntos=1`), `SET_GANADO` (`valorPuntos=0`, derivado), `ACE` (`valorPuntos=0`), `DOBLE_FALTA` (`valorPuntos=0`).

Pasos que sí requieren código (mínimos):

1. Adaptar el cálculo de clasificación si el deporte es por *sets* (no es lineal como fútbol). Esto vive en una *strategy* con implementaciones por *familia* de deporte (`PuntosPorPartido`, `PuntosPorSets`).
2. Adaptar la UI del formulario de carga de eventos para que ofrezca los `TipoEstadistica` del deporte seleccionado (esto ya está dinámicamente alimentado desde la API; sin cambio).

La separación entre **catálogo** (cambia con datos) y **estrategias de cómputo** (cambia con código) acota el coste de añadir deportes. En 0.0.1 hay dos estrategias implementadas (lineal por puntos para fútbol/baloncesto/voleibol y por *sets* para deportes de raqueta). Esto cubre los deportes amateur más comunes.

## 6.6. Imágenes: Cloudinary con *upload* server-side autenticado

El *frontend* envía la imagen al *backend* como `multipart/form-data`; el *backend* valida tipo y tamaño, sube los *bytes* a Cloudinary mediante el SDK Java autenticado con sus credenciales de servidor, y devuelve al cliente la URL HTTPS pública resultante para que se persista en la entidad correspondiente. Las imágenes se sirven después directamente desde la CDN de Cloudinary, no desde el *backend*.

La gestión de imágenes (escudos de equipos, logos de competiciones, fotos de jugadores) cristalizó en la decisión **D19** del 23 de abril de 2026, después de evaluar tres alternativas. La propuesta inicial almacenaba imágenes como `byte[]` BLOB en la entidad MySQL; las alternativas eran *filesystem* del servidor o un servicio de *object storage* (Cloudinary, S3+CloudFront).

**Por qué se descartó el BLOB en MySQL.** Tres razones: el *payload* JSON inflaba un 33% por la codificación Base64, los *backups* de la BD crecían linealmente con cada nueva imagen sin necesidad operativa, y el *backend* tenía que serializar/deserializar *bytes* pesados en cada lectura. Para una aplicación con potencialmente miles de imágenes, era ineficiente.

**Por qué se descartó el *filesystem* del servidor.** Hostilidad operacional: *hosting* compartido sin garantía de que un *deploy* preserve los archivos subidos por usuarios; complicación al rotar servidores; sin CDN incluido.

**Por qué se eligió Cloudinary.** Tres ventajas operativas: CDN global incluido (carga rápida en cualquier parte), transformaciones por URL (`w_200,h_200,c_thumb` en la URL ya devuelve el *thumbnail*), y un *tier* gratuito generoso para una *beta* privada.

**Patrón de subida implementado: *server-side authenticated upload*.** Existen dos patrones canónicos para subir a Cloudinary desde una aplicación web:

- ***Server-side upload* (el implementado):** el *frontend* envía el archivo al *backend*; el *backend* lo proxea a Cloudinary autenticándose con sus credenciales (`cloud_name`, `api_key`, `api_secret`).
- ***Signed direct upload*:** el *backend* solo emite una firma corta y el *frontend* sube directamente a Cloudinary sin pasar por el servidor.

Ambos protegen la `api_secret` (nunca sale del servidor en ninguno de los dos). La elección del *server-side upload* en 0.0.1 se justifica por tres razones: permite **validar tipo y tamaño en el camino** sin confiar en lo que diga el cliente; **mantiene una única ruta de subida** que el RBAC del *backend* ya cubre con `@PreAuthorize`; y simplifica la implementación del cliente, que solo hace un `POST multipart` ordinario en lugar de orquestar la firma + el *upload* directo + la confirmación.

El flujo concreto, paso a paso:

1. El *frontend* envía `POST /imagenes/{entidad}/{id}` con `multipart/form-data` que incluye el archivo y, opcionalmente, una subcarpeta lógica (`escudos`, `fotos`, `iconos`).
2. El *backend* valida que el usuario tiene permiso sobre la entidad destino (`@PreAuthorize` + `RbacService`).
3. `CloudinaryService.upload(file, folderSuffix)` valida el `MultipartFile`: no nulo, no vacío, *content-type* en *whitelist* (`image/jpeg`, `image/png`, `image/webp`, `image/gif`), tamaño ≤ 5 MB.
4. El *backend* invoca `cloudinary.uploader().upload(file.getBytes(), opciones)` del SDK Java, configurado con las credenciales `cloud_name` + `api_key` + `api_secret` que solo viven en el `.env` del servidor. El destino es `{CLOUDINARY_FOLDER}/{folderSuffix}` con `unique_filename=true` y `overwrite=false`.
5. Cloudinary almacena el archivo en su CDN y devuelve un mapa con `secure_url` (HTTPS público), `public_id` y metadatos.
6. El *backend* persiste `secure_url` en el campo correspondiente de la entidad (`escudoUrl`, `fotoUrl`, `iconoUrl`).
7. Las siguientes peticiones de lectura devuelven esa URL al *frontend*, que la usa directamente en `<img src>` apuntando a la CDN de Cloudinary; el *backend* deja de intervenir.

**Trade-off conocido y línea futura.** El patrón *server-side* hace que el *backend* sea cuello de botella en subidas grandes: cada *upload* consume *socket* y RAM del JAR para mover los *bytes* a Cloudinary. Para una *beta* privada con archivos ≤ 5 MB es asumible. Si el producto creciera y la concurrencia de subidas se volviese significativa, la migración natural sería al patrón *signed direct upload* (el *frontend* sube directo a Cloudinary con una firma corta emitida por el *backend*). La validación de tipo y tamaño quedaría compartida entre cliente (preflight) y un *upload preset* configurado en el panel de Cloudinary. Ese refactor está documentado como línea futura en §9.5; no es bloqueante para 0.0.1 porque el volumen previsto está muy por debajo del techo del JAR.

La trazabilidad completa de la decisión (alternativas evaluadas, justificación del *byte[]* descartado) está en `DECISIONES.md` D19.

## 6.7. Rate limiting y honeypot

Bucket4j aplica un *rate limit* por IP en endpoints sensibles (login, register, recuperar). El *honeypot* añade un campo oculto al formulario de registro que los humanos no rellenan; cualquier registro con ese campo no vacío recibe respuesta de éxito sin crear cuenta.

El sistema de defensa contra abuso combina dos mecanismos complementarios: *rate limiting* a nivel de IP con Bucket4j (defensa contra fuerza bruta y *flooding*) y *honeypot* en formularios de registro (defensa contra *bots* automatizados).

**Configuración de Bucket4j.** El `RateLimitFilter` se interpone antes de los *endpoints* sensibles (login, register, recuperación de contraseña, refresh). Por cada IP se mantiene un *token bucket* con dos parámetros: `capacity` (tamaño del *bucket*) y `refillRate` (tokens añadidos por unidad de tiempo). Configuraciones por *endpoint*:

| Endpoint | Capacidad | Refill | Lectura |
|---|---|---|---|
| `POST /auth/login` | 10 | 10 / 5 min | 10 intentos en 5 minutos, regenera 1 cada 30 segundos |
| `POST /auth/register` | 5 | 5 / 15 min | 5 registros desde la misma IP en 15 minutos |
| `POST /auth/recuperar` | 3 | 3 / 15 min | Más restrictivo, contra abuso de email |
| `POST /auth/refresh` | 30 | 30 / 1 min | Permisivo, refrescos legítimos son frecuentes |
| `POST /tickets` | 5 | 5 / 1 hora | Soporte: *spam* de *tickets* es típico de *bots* |

Cuando una IP agota su *bucket*, recibe `HTTP 429 Too Many Requests` con cabecera `Retry-After` indicando segundos hasta el siguiente *token* disponible. El *bucket* se mantiene en memoria (`Map<String, Bucket>`); para una *beta* privada esto es suficiente. En producción a escala se migraría a Redis.

**Combinación con *account lockout*.** Bucket4j protege a nivel de IP, pero el atacante puede rotar IPs. Por eso se añade *lockout* a nivel de cuenta: `AccountLockoutService` mantiene un contador de fallos de *login* por `username`; al quinto fallo en 15 minutos, la cuenta se bloquea otros 15 minutos. El bloqueo se notifica al usuario por email para que sepa que alguien intenta entrar y pueda actuar.

**Honeypot anti-bot en registro.** El formulario de registro incluye un campo oculto al usuario humano pero visible en el HTML:

```html
<input type="text" name="website" tabindex="-1" autocomplete="off"
       style="position:absolute; left:-9999px;" aria-hidden="true">
```

Un humano no rellena ese campo. Un *bot* automatizado que rellene formularios programáticamente sí lo rellena. El *backend* procesa el campo así (pseudocódigo):

```
si registro.website != null y registro.website != "":
    devolver respuesta de éxito SIN crear cuenta
    log "honeypot triggered" con IP
sino:
    proceder con registro normal
```

La clave del *honeypot* está en el **silencio**: no devuelve error, devuelve éxito. El *bot* cree que ha registrado correctamente, no reintenta, no aprende. La cuenta no existe. Esto es preferible a rechazar explícitamente, que entrenaría a *bots* a evitar el campo.

**Trampas adicionales.** Adicionalmente al campo `website`, se mide el tiempo entre la carga del formulario y el envío. Registros completados en menos de 800 ms son marcados como sospechosos (un humano necesita más para escribir). Estas trampas no se documentan en la UI ni en la API pública para preservar su efectividad.

## 6.8. Sistema de tickets de soporte (S026)

Implementado en la sesión S026, sustituye al `mailto:` originalmente previsto para 0.0.1:

- *Backend*: `Ticket` (con `EstadoTicket`), `TicketRepository`, `TicketMapper`, `TicketService`, `TicketController`.
- Email automático al admin de sistema al crear *ticket*.
- Notificación in-app SSE al autor cuando el admin cambia el estado.
- *Frontend*: feature `tickets/` con páginas de lista, creación y detalle. Integrado al *dropdown* de ayuda del *navbar* como tercera opción junto a "Tutorial guiado" y "Manual de usuario".

---

# 7. Pruebas y calidad

## 7.1. Pirámide de pruebas

- **Unitarias (JUnit + Mockito + AssertJ):** 200 tests al cierre de la entrega 0.0.1, 0 fallos. Cubren mappers (con `SpringExtension` + `@Import` para los `*MapperImpl` generados por MapStruct), services (con `MockitoExtension` y mocks de repositorios y dependencias).
- **Integración Postman:** 113 *requests* organizados por colección, ejecutados con Newman. Cubren los flujos críticos (auth, competición, equipo, partido, ticket).
- **Frontend Karma:** pendiente Sprint 6 según `plan-post-auditorias`. Único bloqueante restante de la fase F10.

## 7.2. Auditorías

Documentadas en `docs/auditorias/`:

- 4 originales: arquitectura *backend*, arquitectura *frontend*, seguridad *backend*, seguridad *frontend*.
- 9 re-auditorías post-Sprint: post-S0, post-S1, seguridad-post-S1, seguridad-post-S2, arquitectura-post-S3, seguridad-post-S4, seguridad-front-post-S4, arquitectura-post-S5, arquitectura-front-post-S5.
- Auditoría adicional en S026: endpoints sin uso (A4 del plan pre-deploy).

Veredicto al cierre de S026: **🟢 Verde estable** en arquitectura *backend*, **🟢 Verde** en arquitectura *frontend*, **🟢/🟢** en seguridad. Hallazgos diferidos documentados en plan canónico con justificación.

### Tabla resumen de las 13 auditorías

| # | Foco | Tipo | Veredicto al cierre | Notas |
|---|---|---|:-:|---|
| 1 | Arquitectura *backend* | Original | 🟢 | Refactor *god-services* T5.1/T5.2 diferido post-defensa con justificación. |
| 2 | Arquitectura *frontend* | Original | 🟢 | AF-23..AF-26 sugerencias no bloqueantes. |
| 3 | Seguridad *backend* | Original | 🟢 | S-2 cubierto por D31 (rotación de *secrets* diferida al despliegue beta). |
| 4 | Seguridad *frontend* | Original | 🟢 | SF-2/SF-4 cubiertos por D30 (Sprint 1 *Auth hardening*). |
| 5 | Endpoints en uso (A4) | Análisis | n/a | Identificó 6 *endpoints* retirados pre-deploy en P0.4. |
| 6 | Re-auditoría seguridad post-Sprint 0 | Re-audit | 🟢 | — |
| 7 | Re-auditoría seguridad post-Sprint 1 | Re-audit | 🟢 | T2.2 (rotación) diferida bajo D31. |
| 8 | Re-auditoría seguridad post-Sprint 2 | Re-audit | 🟢 | — |
| 9 | Re-auditoría seguridad post-Sprint 4 (*backend*) | Re-audit | 🟢 | S-27/S-37 (re-verify *email* + revelación de existencia) diferidos post-defensa. |
| 10 | Re-auditoría seguridad *frontend* post-Sprint 4 | Re-audit | 🟢 | SF-16..SF-20 *polish bundle*/SRI/npm asignados a Sprint 5 — cerrados. |
| 11 | Re-auditoría arquitectura post-Sprint 3 (Performance / N+1) | Re-audit | 🟢 | A-4 *cascade reduction* diferido. |
| 12 | Re-auditoría arquitectura *backend* post-Sprint 5 (Calidad) | Re-audit | 🟢 | A-32 sugerencia menor. |
| 13 | Re-auditoría arquitectura *frontend* post-Sprint 5 | Re-audit | 🟢 | AF-23..AF-26 sugerencias no bloqueantes. |

Patrón observado: cada auditoría original abrió en 🟡 o 🔴; el cierre en 🟢 se consigue **siempre con un Sprint dedicado** posterior (Sprint 0..5), no con parches puntuales. Detalle saneado en `docs/60-auditorias/` del repositorio público de documentación.

## 7.3. Cumplimiento legal verificado

- Privacidad RGPD: documento publicado en `/legal/privacidad`. Responsable: Mario Naya de Luis. Cesionarios: Cloudinary (DPA estándar) + proveedor de hosting (UE).
- Aviso legal LSSI-CE: documento publicado en `/legal/aviso-legal`.
- Términos de uso: documento publicado en `/legal/terminos`.
- Banner informativo de cookies: componente standalone con flag localStorage idempotente.
- Checkbox de aceptación obligatorio en `RegisterPage`.

---

# 8. Despliegue beta 0.0.1

## 8.1. Arquitectura de despliegue

```
┌─────────────────────────┐    ┌──────────────────────┐
│ compapption.com         │    │ api.compapption.com  │
│ (frontend Angular,      │◄───│ (backend Spring JAR, │
│  servido como estático  │    │  perfil prod)        │
│  desde el hosting)       │    └──────────┬───────────┘
└─────────────────────────┘               │
                                          ▼
                              ┌──────────────────────┐
                              │ MySQL del hosting      │
                              │ (base de datos prod) │
                              └──────────────────────┘
```

## 8.2. Diferencias dev/prod

- Dos bases de datos: dev sigue como `<schema-dev>`; prod es nueva con esquema importado vía `init-prod.sql` consolidado.
- `application-prod.properties` activa `ddl-auto=validate`, log a WARN, CSP estricto, CORS limitado al dominio real.
- `.env.prod` con credenciales nuevas (no rotadas de dev: simplemente distintas porque son DBs distintas).
- Cloudinary: cuenta única para 0.0.1 (alta pendiente al cierre de S026).

## 8.3. Pasos de despliegue

*Runbook* completo y reproducible en `docs/20-manual-tecnico/08-despliegue.md` del repositorio público. Resumen aquí en formato breve:

1. **Esquema de base de datos.** Crear la base de datos vacía en el panel del *hosting* (`CREATE SCHEMA compapption CHARACTER SET utf8mb4`) y aplicar el script consolidado `schema-prod.sql`. Verificar con `SHOW TABLES` (24 tablas) y `DESCRIBE usuario; DESCRIBE competicion`.
2. **Variables de entorno.** Configurar en el panel del *hosting* las variables requeridas: `DB_URL`, `DB_USER`, `DB_PASS`, `JWT_SECRET` (≥256 bits aleatorios, distinto de dev), `CLOUDINARY_CLOUD_NAME`/`API_KEY`/`API_SECRET`, `SPRING_MAIL_HOST`/`PORT`/`USERNAME`/`PASSWORD`, `CORS_ALLOWED_ORIGINS=https://compapptition.com`, `SPRING_PROFILES_ACTIVE=prod`.
3. **Despliegue del *backend*.** `mvn clean package -DskipTests=false` → subir `target/api-<version>.jar` al *hosting* → ajustar la entrada de "aplicaciones Java" del panel → reiniciar. Verificar arranque con `curl https://api.compapptition.com/actuator/health` → `{"status":"UP"}`.
4. **Despliegue del *frontend*.** `npm ci && npm run build -- --configuration=production` → subir `dist/compapption-front-web/` a la raíz del dominio → asegurar que el *hosting* reenvía cualquier ruta no-archivo a `index.html` (Angular hace *routing* en cliente).
5. **DNS y email.** `A`/`CNAME` apuntando al *hosting*; `MX` para correo gestionado; `SPF` (`v=spf1 include:<hosting> -all`) y `DKIM` configurados; `DMARC` con política `quarantine` recomendado.
6. **Verificación pre-go-live (*checklist* breve).** Variables OK, suite de *tests* verde en último *build*, *suite* E2E ejecutada al menos una vez contra *pre-prod*, `gitleaks`/`trufflehog` ejecutados sobre los repos de código, `JWT_SECRET` rotado, *backup* automático activado, plan de *rollback* escrito.
7. **Plan de *rollback*.** *Backend*: conservar el JAR anterior; sustituirlo y reiniciar. *Frontend*: conservar la *build* anterior. Base de datos: restaurar desde el último *backup* si el cambio fue de esquema.

---

# 9. Conclusiones

## 9.1. Validación de los objetivos

**OG-1 (producto).** Se ha entregado una aplicación funcional, segura y mantenible que cubre el ciclo completo de gestión de competiciones deportivas amateur, lista para desplegar en *hosting* compartido bajo el dominio `compapption.com` con base de datos MySQL gestionada, almacenamiento de imágenes en Cloudinary y correo transaccional configurado. La aplicación ha superado cuatro auditorías independientes (arquitectura *backend*, arquitectura *frontend*, seguridad *backend*, seguridad *frontend*), todas con veredicto verde tras los Sprints de mitigación documentados en D29..D34.

Recorrido por objetivos específicos:

- **OE-1 (modelado del dominio).** Cumplido. El modelo relacional tiene veinticinco entidades distribuidas en cinco islas (identidad y acceso, competición y roles, equipos y plantilla, partidos y *ranking*, comunicación). Los DTOs siguen la convención `Simple` (listados) y `Detalle` (vistas individuales), nunca exponen entidades JPA al *frontend*.
- **OE-2 (autenticación + RBAC).** Cumplido. JWT de 15 minutos + *refresh-cookie* HttpOnly de 24 horas, *single-flight* en *frontend*, *lockout* tras 5 fallos en 15 minutos, RBAC granular con cinco roles por competición + *flag* global `esAdminSistema`.
- **OE-3 (frontend moderno).** Cumplido. Angular 21 *zoneless* con *signals*, Tailwind 4, navegación *responsive*, *design system* propio.
- **OE-4 (defensa en profundidad).** Cumplido. *Rate limiting* con Bucket4j, validación de *magic bytes*, cabeceras HSTS/CSP/X-Frame-Options/Referrer-Policy, *honeypot* anti-bot en registro, cierre de sesión multi-pestaña.
- **OE-5 (cobertura de tests + auditorías).** Cumplido. 200 tests unitarios verdes en *backend* (objetivo era ≥ 150), 219 tests *unit* verdes en *frontend* con *threshold* de cobertura bloqueante, 14 tests E2E con Playwright (3 con *skip* explícito esperando *helpers* de *seed* para 0.0.2), trece auditorías documentadas con veredicto verde al cierre y trazabilidad completa auditoría → decisión → Sprint de cierre.
- **OE-6 (RGPD/LSSI).** Cumplido. Política de privacidad, aviso legal, términos de uso y *banner* informativo de *cookies* disponibles desde el primer día de apertura a usuarios externos.
- **OE-9 (despliegue beta).** Cumplido a nivel preparatorio. La aplicación está lista para producción con perfiles `prod` con *fail-fast* de configuración, correo transaccional desde `no-reply@compapptition.com` y email legal `contacto@marionaya.com`. El *deploy* efectivo en `compapption.com` se ejecuta inmediatamente antes de la defensa.

**OG-2 (metodología).** Validado empíricamente como caso de estudio único, con limitaciones de generalización reconocidas en §9.4. La metodología propuesta —orquestación multiagente con Claude Code, memoria persistente en `CONTEXTO.md` + `DECISIONES.md` + `session-log.md`, y gobernanza por decisiones explícitas— ha permitido a un solo desarrollador entregar el alcance descrito en aproximadamente 75 horas de trabajo activo distribuidas en 29 sesiones productivas.

Recorrido por objetivos específicos:

- **OE-7 (sistema multiagente).** Cumplido. Trece agentes vigentes organizados por fase del ciclo del código (3 *designers* + 3 *implementers* + 1 *reviewer* + 4 auditores + 2 utilidad), diez comandos *slash* y tres reglas globales. El sistema completo está documentado y publicado bajo licencia MIT en `.claude-system/` para permitir su reutilización.
- **OE-8 (trazabilidad de decisiones).** Cumplido. Cuarenta y una decisiones registradas (D01..D41) con motivación, alternativas evaluadas y consecuencias. Casos de reversión (D14 → D15) y corrección retrospectiva (D41) están documentados sin maquillaje, lo que constituye evidencia de un proceso real, no de una narrativa idealizada.

**Grado de cumplimiento global.** De los nueve objetivos específicos planteados al inicio del proyecto, los nueve se cumplen con la profundidad esperada. Los hallazgos de auditoría diferidos post-defensa (T5.1, T5.2, A-4, S-27, S-37) están registrados como deuda técnica conocida con justificación, no como omisiones.

La validación de la tesis de OG-2 se desarrolla en §9.2.

## 9.2. La tesis IA-céntrica, validada

El argumento central del TFG —que un desarrollo asistido por agentes bien orquestado permite a una sola persona alcanzar niveles de calidad de un equipo pequeño en una fracción del tiempo— queda **validado empíricamente** por las métricas del propio proyecto:

- 26 sesiones, ≈75 horas humanas totales (≈175 min × 26).
- 200 tests verdes, 13 auditorías en verde, 41 decisiones documentadas.
- *Stack* moderno (Spring Boot 4, Angular 21 *zoneless*).
- Cumplimiento RGPD/LSSI desde el primer día de apertura.
- Defensa en profundidad real (no decorativa).

Comparado con las estimaciones clásicas de esfuerzo para proyectos de *scope* equivalente, esta entrega supone una reducción significativa del tiempo total de desarrollo respecto a lo que tradicionalmente requeriría coordinación entre varios miembros de un equipo durante varios meses. La tesis no afirma que la IA *sustituya* al ingeniero, sino que **un ingeniero con un sistema de orquestación maduro produce, con su mismo criterio, un alcance que sería difícil de abordar en solitario sin estas herramientas**. La cuantificación precisa de ese factor exigiría una metodología comparativa formal (réplicas con equipos de control, métricas de productividad estandarizadas y sectores comparables) que excede el alcance de un caso de estudio único; aquí se aporta evidencia cualitativa y un proceso reproducible que invitan a esa replicación.

Este resultado tiene implicaciones para la gestión de proyectos *software*: la unidad operativa puede ya no ser "el equipo de seis", sino "el ingeniero con su flujo de agentes". El TFG no agota el debate, pero aporta un caso de estudio completo donde discutirlo.

## 9.3. Lecciones aprendidas

- **La memoria es lo crítico.** El ingrediente diferencial frente a flujos asistidos clásicos no es el modelo, sino la disciplina de mantener un estado consultable entre sesiones.
- **Las auditorías recurrentes no son opcionales.** Sin ellas, el desarrollo agéntico tiende a derivar a sobre-ingeniería y a inseguridad sutil.
- **Las reglas valen más que los *prompts*.** Lo que se escribe una vez en `.claude/rules/` se aplica para siempre; lo que se dice en un *prompt* sólo dura una sesión.
- **El *commit log* no sustituye a `DECISIONES.md`.** Los *commits* registran el *qué*; las decisiones registran el *por qué*.
- **El humano sigue siendo el árbitro.** La autonomía de los agentes está acotada por la confianza ganada caso a caso, no concedida de entrada.

## 9.4. Limitaciones del trabajo

- El TFG entrega 0.0.1, no un producto comercial. Faltan capas operativas (observabilidad, CI/CD, BDR, *multi-tenancy*) discutidas en §9.5.
- La metodología se valida con un caso. Generalizar a equipos o dominios distintos requiere replicación.
- La dependencia de un servicio comercial concreto (API de Anthropic) introduce un riesgo operacional que un proyecto crítico debería mitigar (modelos *self-hosted*, multi-vendor).

## 9.5. Líneas futuras

Documentadas en detalle en `docs/planes/plan-pre-deploy-2026-05-02.md` (sección "Líneas futuras"). Resumen por capa:

- **Testing y calidad:** Sprint 6 (tests Angular F10), tests E2E con Playwright, refactor de *god-services*, auditoría WCAG completa.
- **Operaciones:** *pipeline* CI/CD, observabilidad (APM, métricas Prometheus, OpenTelemetry), *alerting*, BDR automatizada, contenerización.
- **Seguridad:** cierre de hallazgos diferidos, SPF/DKIM/DMARC, *pen-test* externo, 2FA opcional.
- **Producto:** *frontend* móvil Ionic (Fase 4 prevista no iniciada), *tour* tutorial extendido, exportación de datos, internacionalización i18n, *multi-tenancy* real.
- **IA y desarrollo:** empaquetar el sistema de agentes como *framework* reutilizable conectado con `Choreon` y `Task-aware-pointer`; pipeline de auditorías programadas en CI.

---

# 10. Bibliografía

> *Las referencias se listan agrupadas por categoría. El estilo de citación se ajustará al exigido por el centro en la entrega final (APA 7.ª o IEEE).*

**Documentación técnica oficial**

- Spring Boot 4 Reference Documentation. Pivotal Software / VMware. <https://docs.spring.io/spring-boot/>
- Angular Documentation. Google. <https://angular.dev>
- MapStruct: Java bean mappings, the easy way! <https://mapstruct.org/documentation/>
- JJWT: Java JWT — JSON Web Token for Java and Android. <https://github.com/jwtk/jjwt>
- Bucket4j Documentation. <https://bucket4j.com/>
- Tailwind CSS Documentation. <https://tailwindcss.com/docs>
- Cloudinary Programmable Media Documentation. <https://cloudinary.com/documentation>
- Testcontainers for Java. <https://java.testcontainers.org/>

**Estándares y normativa**

- OWASP Top 10 — 2021. The Open Worldwide Application Security Project.
- OWASP Application Security Verification Standard (ASVS) v4.0.3.
- Reglamento (UE) 2016/679 del Parlamento Europeo y del Consejo, de 27 de abril de 2016, relativo a la protección de las personas físicas en lo que respecta al tratamiento de datos personales (RGPD).
- Ley Orgánica 3/2018, de 5 de diciembre, de Protección de Datos Personales y garantía de los derechos digitales (LOPDGDD).
- Ley 34/2002, de 11 de julio, de servicios de la sociedad de la información y de comercio electrónico (LSSI-CE).
- W3C Web Content Accessibility Guidelines (WCAG) 2.1.

**Literatura sobre desarrollo asistido por IA**

- Anthropic. *Building effective agents*. <https://www.anthropic.com/engineering/building-effective-agents>
- Anthropic. *Claude Code documentation*. <https://docs.claude.com/en/docs/claude-code/>
- Weng, L. *LLM Powered Autonomous Agents*. <https://lilianweng.github.io/posts/2023-06-23-agent/>
- Willison, S. Ensayos diversos sobre desarrollo asistido por LLM. <https://simonwillison.net/>
- Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O'Reilly, 2025.
- Schmid, P. Artículos diversos sobre sistemas agénticos. <https://www.philschmid.de/>

**Sistemas agénticos y memoria persistente**

- Cline. *Memory Bank documentation*. <https://docs.cline.bot/>
- mem0 documentation. <https://docs.mem0.ai/>
- Anthropic. *Model Context Protocol (MCP) specification*. <https://modelcontextprotocol.io/>

**Comparativas y casos de aplicaciones similares**

- TeamSnap. <https://www.teamsnap.com/> (consultado en abril 2026).
- LeagueApps. <https://www.leagueapps.com/> (consultado en abril 2026).
- SportEasy. <https://www.sporteasy.net/> (consultado en abril 2026).

---

# 11. Anexos

## Anexo A. Catálogo de requisitos

> *Subset representativo de los requisitos funcionales (RF) y no funcionales (RNF) que han guiado la implementación de 0.0.1. La trazabilidad completa entre requisito → decisión → Sprint → test vive en `DECISIONES.md` y `docs/auditorias/`. Estado: I (implementado), D (diferido a roadmap post-defensa), R (reservado a 0.0.2). Prioridad: A (alta), M (media), B (baja). Verificación: T (test), A (auditoría), M (smoke manual).*

### A.1. Requisitos funcionales

#### Autenticación y cuentas (RF-AUT)

| ID | Requisito | Prio | Estado | Verif. |
|---|---|:-:|:-:|:-:|
| RF-AUT-01 | El usuario puede registrarse con *username*, email y contraseña sujetos a validación (8+ caracteres, una mayúscula, un dígito). | A | I | T, A |
| RF-AUT-02 | El sistema rechaza registros con *username* o email duplicados con mensajes diferenciados al usuario legítimo y respuesta neutra a *bots* (honeypot). | A | I | T, A |
| RF-AUT-03 | El usuario puede iniciar sesión con *username* o email + contraseña, recibiendo *access* JWT de 15 min y *refresh* en cookie HttpOnly de 24 h. | A | I | T |
| RF-AUT-04 | Tras 5 intentos fallidos en 15 min, el sistema bloquea la cuenta 15 min y notifica al usuario por email. | A | I | T |
| RF-AUT-05 | El usuario puede cerrar sesión, lo que invalida el *refresh token* y notifica al resto de pestañas abiertas. | A | I | T, M |
| RF-AUT-06 | El usuario puede solicitar recuperación de contraseña por email; el *token* es de un solo uso y caduca a las 24 h. | A | I | T |
| RF-AUT-07 | El sistema rota el *refresh token* en cada `/auth/refresh`, invalidando el anterior. | A | I | T, A |
| RF-AUT-08 | El *frontend* implementa *single-flight* en el *interceptor* de *refresh* para evitar carreras de tokens. | A | I | T |

#### Usuario y perfil (RF-USU)

| ID | Requisito | Prio | Estado | Verif. |
|---|---|:-:|:-:|:-:|
| RF-USU-01 | El usuario puede consultar y editar su perfil (nombre, apellidos, email, fecha de nacimiento). | A | I | T, M |
| RF-USU-02 | El usuario puede subir y cambiar su foto de perfil con validación de tipo real (*magic bytes*) y tamaño. | A | I | T |
| RF-USU-03 | El usuario puede cambiar su contraseña verificando la anterior. | A | I | T |
| RF-USU-04 | El usuario puede consultar las competiciones en las que participa, agrupadas por rol. | A | I | T, M |

#### Control de acceso (RF-RBAC)

| ID | Requisito | Prio | Estado | Verif. |
|---|---|:-:|:-:|:-:|
| RF-RBAC-01 | El sistema soporta cinco roles por competición (`ADMIN_COMPETICION`, `ARBITRO`, `MANAGER_EQUIPO`, `JUGADOR`, `INVITADO`) más el *flag* global `esAdminSistema`. | A | I | T, A |
| RF-RBAC-02 | Cada *endpoint* sensible declara su política con `@PreAuthorize` y `RbacService` evalúa el contexto en cada petición. | A | I | T, A |
| RF-RBAC-03 | El JWT incluye la lista resumida de competiciones del usuario con su rol para que el *frontend* refleje permisos sin consultar al *backend*. | M | I | T |
| RF-RBAC-04 | Un mismo usuario puede tener distinto rol en distintas competiciones. | A | I | T |

#### Competiciones (RF-COMP)

| ID | Requisito | Prio | Estado | Verif. |
|---|---|:-:|:-:|:-:|
| RF-COMP-01 | Un `ADMIN_SISTEMA` puede crear competiciones; un `ADMIN_COMPETICION` puede editarlas dentro de las suyas. | A | I | T |
| RF-COMP-02 | Cada competición soporta cuatro formatos: `LIGA`, `LIGA_IDA_VUELTA`, `PLAYOFF`, `LIGA_PLAYOFF`, `GRUPOS_PLAYOFF`. | A | I | T |
| RF-COMP-03 | Las competiciones tienen estados (`BORRADOR`, `INSCRIPCION`, `EN_CURSO`, `FINALIZADA`) con transiciones controladas. | A | I | T |
| RF-COMP-04 | Las competiciones pueden ser públicas o privadas. Las privadas requieren código de invitación de 8 caracteres único. | A | I | T |
| RF-COMP-05 | Una competición en `BORRADOR` permite editar inscripciones; tras `EN_CURSO`, las inscripciones quedan congeladas (cierre playoff bloqueado salvo "Reabrir" explícito). | A | I | T, A |

#### Equipos (RF-EQ)

| ID | Requisito | Prio | Estado | Verif. |
|---|---|:-:|:-:|:-:|
| RF-EQ-01 | El usuario puede crear un equipo, lo que le otorga rol `MANAGER_EQUIPO` automáticamente. | A | I | T |
| RF-EQ-02 | El equipo puede ser público o privado, con `codigoInvitacion` único de 8 caracteres si es privado. | A | I | T |
| RF-EQ-03 | El `MANAGER_EQUIPO` puede inscribir su equipo en competiciones abiertas a inscripción. | A | I | T |
| RF-EQ-04 | El `MANAGER_EQUIPO` puede subir el escudo del equipo a Cloudinary (server-side autenticado). | M | I | T |

#### Jugadores y vinculaciones (RF-JUG, RF-INV)

| ID | Requisito | Prio | Estado | Verif. |
|---|---|:-:|:-:|:-:|
| RF-JUG-01 | El `MANAGER_EQUIPO` puede añadir jugadores a la plantilla de su equipo (registrados o "fantasma" pendientes de vincular). | A | I | T |
| RF-JUG-02 | Un jugador puede ser dado de baja del equipo por su `MANAGER_EQUIPO`. | A | I | T, M |
| RF-INV-01 | El `MANAGER_EQUIPO` puede invitar jugadores por email o *username*; la invitación caduca por defecto a los 7 días. | A | I | T |
| RF-INV-02 | El destinatario puede aceptar o rechazar la invitación; aceptar genera la vinculación con doble validación cuando aplica. | A | I | T |
| RF-INV-03 | Las invitaciones aceptadas tras la fecha de inscripción cerrada se rechazan en cascada. | A | I | T, A |

#### Calendario y partidos (RF-CAL, RF-EVT)

| ID | Requisito | Prio | Estado | Verif. |
|---|---|:-:|:-:|:-:|
| RF-CAL-01 | El `ADMIN_COMPETICION` puede generar el calendario automáticamente según el formato. | A | I | T |
| RF-CAL-02 | El generador de `LIGA` aplica *round-robin* del círculo con descanso para número impar de equipos. | A | I | T |
| RF-CAL-03 | El generador de `PLAYOFF` construye el *bracket* eliminatorio con ronda preliminar si el número de equipos no es potencia de 2. | A | I | T |
| RF-CAL-04 | El generador de `GRUPOS_PLAYOFF` distribuye equipos balanceadamente y avanza los clasificados al *playoff* al cerrar la fase de grupos. | A | I | T |
| RF-EVT-01 | El `ADMIN_COMPETICION` o `ARBITRO` puede cargar el resultado y los eventos (goles, tarjetas…) de un partido. | A | I | T |
| RF-EVT-02 | Cargar un resultado actualiza la clasificación en cascada y emite notificaciones SSE a los participantes. | A | I | T, M |

#### Estadísticas y clasificación (RF-EST, RF-CLA)

| ID | Requisito | Prio | Estado | Verif. |
|---|---|:-:|:-:|:-:|
| RF-EST-01 | Cada deporte declara sus `TipoEstadistica` configurables con `valorPuntos`. | A | I | T |
| RF-EST-02 | El sistema soporta dos estrategias de cómputo: lineal (fútbol/baloncesto/voleibol) y por *sets* (raqueta). | M | I | T |
| RF-CLA-01 | La clasificación se calcula a partir de los eventos de partido y se actualiza en cada cierre de partido. | A | I | T |
| RF-CLA-02 | La clasificación es consultable como vista pivote por jugador. | M | I | M |
| RF-CLA-03 | Existen *endpoints* públicos (sin auth) para visualización externa de clasificaciones. | B | I | T |

#### Mensajería y notificaciones (RF-MSG, RF-NOT)

| ID | Requisito | Prio | Estado | Verif. |
|---|---|:-:|:-:|:-:|
| RF-MSG-01 | Cualquier usuario autenticado puede enviar mensajes 1-a-1 a otros usuarios autenticados. | A | I | T |
| RF-MSG-02 | Los mensajes se persisten siempre, aunque el destinatario no esté conectado. | A | I | T |
| RF-MSG-03 | Si el destinatario está conectado vía SSE, recibe el mensaje en tiempo real. | A | I | T, M |
| RF-NOT-01 | El usuario recibe notificaciones SSE de invitaciones, resultados, mensajes nuevos, *tickets* y recordatorio de partido. | A | I | T |
| RF-NOT-02 | El recordatorio de partido se envía 23-25 h antes vía *scheduler* automático y permite forzado manual por `ADMIN_COMPETICION`. | M | I | T |
| RF-NOT-03 | El usuario puede consultar el histórico de notificaciones, marcar como leídas y borrar. | M | I | T, M |

#### Tickets de soporte (RF-TIK)

| ID | Requisito | Prio | Estado | Verif. |
|---|---|:-:|:-:|:-:|
| RF-TIK-01 | El usuario autenticado puede abrir un *ticket* describiendo un problema o sugerencia. | A | I | T |
| RF-TIK-02 | Al crear un *ticket*, el `ADMIN_SISTEMA` recibe email + notificación SSE. | A | I | T |
| RF-TIK-03 | El usuario puede consultar el estado y la respuesta de sus *tickets*. | A | I | T |
| RF-TIK-04 | El `ADMIN_SISTEMA` puede actualizar el estado de un *ticket*; el cambio notifica al autor. | A | I | T |

#### Imágenes (RF-IMG)

| ID | Requisito | Prio | Estado | Verif. |
|---|---|:-:|:-:|:-:|
| RF-IMG-01 | Las imágenes (escudo, logo, foto) se suben directamente a Cloudinary mediante firma corta del *backend*. | A | I | T |
| RF-IMG-02 | El *backend* valida tipo real del archivo (*content-type whitelist* + *magic bytes*) antes de subir a Cloudinary. | A | I | T, A |
| RF-IMG-03 | La `api_secret` de Cloudinary nunca sale del *backend*. | A | I | A |

#### Administración (RF-ADM)

| ID | Requisito | Prio | Estado | Verif. |
|---|---|:-:|:-:|:-:|
| RF-ADM-01 | El `ADMIN_SISTEMA` accede a un panel con CRUD de usuarios, deportes, tipos de estadística y consulta de logs. | A | I | M |
| RF-ADM-02 | El sistema audita modificaciones de entidades sensibles en `LogModificacion` (quién, qué, cuándo). | A | I | T |
| RF-ADM-03 | Los logs son consultables solo por `ADMIN_SISTEMA`. | A | I | T |

#### RGPD y LSSI (RF-LEG)

| ID | Requisito | Prio | Estado | Verif. |
|---|---|:-:|:-:|:-:|
| RF-LEG-01 | Existen páginas accesibles sin sesión: política de privacidad, aviso legal y términos de uso. | A | I | M |
| RF-LEG-02 | Existe banner de cookies informativo (la app no usa cookies de marketing/tracking). | A | I | M |
| RF-LEG-03 | El email legal/RGPD `contacto@marionaya.com` está separado del email operativo `no-reply@compapptition.com`. | A | I | M |

### A.2. Requisitos no funcionales

| ID | Requisito | Prio | Estado | Verif. |
|---|---|:-:|:-:|:-:|
| RNF-SEG-01 | Todas las contraseñas se almacenan con BCrypt (strength 10). | A | I | A |
| RNF-SEG-02 | Las cookies de *refresh* son `HttpOnly`, `SameSite=Strict`, `Path=/auth`, y `Secure` en perfil `prod`. | A | I | T, A |
| RNF-SEG-03 | El sistema aplica *rate limiting* por IP en *endpoints* sensibles vía Bucket4j. | A | I | T, A |
| RNF-SEG-04 | El sistema envía cabeceras HSTS, CSP, X-Frame-Options y Referrer-Policy en producción. | A | I | A |
| RNF-SEG-05 | El sistema valida `JWT_SECRET` ≥ 256 bits en arranque (perfil `prod`). | A | I | A |
| RNF-SEG-06 | CORS permite *origin* fijo en `prod` con *fail-fast* si la configuración contiene `localhost`/`0.0.0.0`. | A | I | A |
| RNF-REN-01 | Las consultas con riesgo de N+1 usan `JOIN FETCH` o proyecciones (`EXISTS`, `@Formula`). | A | I | A |
| RNF-REN-02 | La paginación por defecto es de 10 elementos en listados grandes. | M | I | T |
| RNF-USA-01 | El *frontend* es *responsive* a dispositivos móviles (≥ 360 px de ancho). | A | I | M |
| RNF-USA-02 | Los *inputs* usan `font-size: 16px` para evitar el *zoom* automático en iOS. | A | I | M |
| RNF-USA-03 | El idioma por defecto del *frontend* es español (`LOCALE_ID = 'es'`). | A | I | T |
| RNF-MAN-01 | El *backend* aplica separación estricta DTO ↔ entidad JPA. | A | I | A |
| RNF-MAN-02 | Las decisiones arquitectónicas relevantes se registran en `DECISIONES.md` con motivación, alternativas y consecuencias. | A | I | A |
| RNF-CAL-01 | La cobertura *unit* del *frontend* tiene umbrales bloqueantes en `karma.conf.js` (statements 80, branches 60, functions 78, lines 80). | A | I | T |
| RNF-CAL-02 | El *backend* debe alcanzar al menos 150 tests *unit* + integración verdes en cada *release*. | A | I | T |
| RNF-CAL-03 | Cada *Sprint* debe cerrar con una re-auditoría que confirme veredicto verde antes de avanzar al siguiente. | A | I | A |
| RNF-COM-01 | El *backend* corre sobre Java 21 LTS. | A | I | A |
| RNF-COM-02 | El *frontend* es compatible con las dos últimas versiones estables de Chrome, Firefox, Safari y Edge. | A | I | M |

### A.3. Requisitos diferidos a 0.0.2 o post-defensa

| ID | Requisito | Razón del diferimiento |
|---|---|---|
| R-MOB | *Frontend* móvil con Ionic. | Fuera del alcance de 0.0.1 (planificado en Fase 4). |
| R-EXP | Exportación de datos de competición (CSV/PDF). | Útil pero no bloqueante para la *beta* privada. |
| R-I18N | Internacionalización (catalán, inglés). | Pospuesto hasta validar mercado en castellano. |
| R-2FA | Autenticación en dos factores opcional. | Diferido tras validar tracción real. |
| R-OBS | Observabilidad APM + métricas Prometheus. | Diferido hasta migración fuera de *hosting* compartido. |
| R-SEED | *Helpers* de *seed* en suite E2E (3 tests con *skip* a la espera). | Cierre planificado para 0.0.2. |

## Anexo B. Casos de uso

> *Subset representativo de los casos de uso principales. Cada caso describe el flujo en términos de actor, precondiciones, secuencia principal, alternativas/excepciones y postcondiciones. La trazabilidad UC ↔ requisito ↔ test está cubierta por la suite Playwright (`e2e/flows/`) y por los tests JUnit / Karma asociados.*

### UC-01. Registro de usuario

- **Actor primario:** Usuario anónimo.
- **Actores secundarios:** Servicio SMTP del *hosting*.
- **Precondiciones:** El usuario no tiene cuenta en el sistema.
- **Flujo principal:**
  1. El usuario accede al formulario de registro.
  2. Introduce *username*, email y contraseña; el cliente valida formato y complejidad.
  3. El cliente envía `POST /auth/registro`.
  4. El *backend* valida unicidad de *username* y email, crea el `Usuario` con BCrypt, asigna roles base.
  5. El *backend* responde 201 con la pareja JWT *access* + cookie *refresh*.
  6. El cliente redirige al *dashboard*.
- **Excepciones:**
  - 4a. *Username* o email duplicado → respuesta 409 con mensaje específico.
  - 4b. Honeypot rellenado → respuesta 200 ficticia sin crear cuenta (silencio anti-bot).
  - 4c. Contraseña no cumple política → respuesta 400 con mensaje guía.
- **Postcondiciones:** Existe un `Usuario` activo con sesión iniciada.
- **Requisitos cubiertos:** RF-AUT-01, RF-AUT-02, RNF-SEG-01.

### UC-02. Inicio de sesión

- **Actor primario:** Usuario registrado.
- **Precondiciones:** La cuenta no está bloqueada.
- **Flujo principal:**
  1. El usuario introduce *username* o email + contraseña.
  2. El cliente envía `POST /auth/login`.
  3. El *backend* valida credenciales con BCrypt, genera JWT *access* (15 min) y *refresh* (24 h).
  4. El *backend* devuelve el *access* en *body* y el *refresh* en cookie HttpOnly.
  5. El cliente persiste el *access* en `localStorage` y redirige al *dashboard*.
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
  2. *Backend* genera *token* UUID con caducidad 24 h y envía email con enlace `/reset-password?token=...`.
  3. Usuario abre el enlace, introduce nueva contraseña.
  4. *Backend* valida *token*, actualiza contraseña con BCrypt, invalida el *token*.
  5. Usuario es redirigido al *login*.
- **Excepciones:**
  - 2a. Email no registrado → respuesta 200 idéntica (no se filtra existencia de cuentas).
  - 4a. *Token* caducado o usado → 400 con mensaje de re-solicitar.
- **Postcondiciones:** Contraseña actualizada; resto de sesiones activas se mantienen (no es revocación global).
- **Requisitos cubiertos:** RF-AUT-06.

### UC-04. Crear competición

- **Actor primario:** `ADMIN_SISTEMA`.
- **Precondiciones:** Sesión iniciada con rol `ADMIN_SISTEMA`.
- **Flujo principal:**
  1. Acceder al formulario "Nueva competición".
  2. Cumplimentar nombre, deporte, formato (`LIGA`, `PLAYOFF`, `LIGA_PLAYOFF`, `GRUPOS_PLAYOFF`), visibilidad (pública/privada), fechas.
  3. Enviar `POST /competiciones`.
  4. *Backend* valida y persiste; estado inicial `BORRADOR`.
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
  4. *Backend* valida que la competición admite inscripciones, que el equipo no esté inscrito ya y que cumple cupo.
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
  2. *Backend* invoca `CalendarioService` que delega en el generador correspondiente al formato.
  3. Se persisten los `Evento` (partidos) con fecha sugerida.
  4. La competición pasa a estado `EN_CURSO`.
- **Excepciones:**
  - 1a. Calendario ya generado → confirmación de regenerar (borra el anterior).
  - 2a. Conflicto con bloqueos de fecha → reagenda en el siguiente *slot* disponible.
- **Postcondiciones:** Lista de partidos visible en pestañas "Calendario" y "Partidos".
- **Requisitos cubiertos:** RF-CAL-01, RF-CAL-02, RF-CAL-03, RF-CAL-04.

### UC-07. Cargar resultado de partido

- **Actor primario:** `ADMIN_COMPETICION` o `ARBITRO`.
- **Precondiciones:** Partido programado y no cerrado.
- **Flujo principal:**
  1. Acceder al detalle del partido.
  2. Introducir resultado (marcador) y eventos (goles, tarjetas, etc.) por jugador.
  3. Pulsar "Cerrar partido". Cliente envía `POST /eventos/{id}/cerrar`.
  4. *Backend* persiste eventos, actualiza clasificación en cascada.
  5. *Backend* emite notificaciones SSE a participantes y *managers* implicados.
- **Excepciones:**
  - 3a. Partido bloqueado por *playoff* cerrado → requiere "Reabrir" explícito.
  - 4a. Validación de eventos falla (jugador no del equipo) → 400.
- **Postcondiciones:** Partido cerrado, clasificación actualizada, notificaciones enviadas.
- **Requisitos cubiertos:** RF-EVT-01, RF-EVT-02, RF-CLA-01, RF-NOT-01.

### UC-08. Consultar clasificación

- **Actor primario:** Cualquier usuario (autenticado o anónimo si la competición es pública).
- **Precondiciones:** Competición con al menos un partido cerrado.
- **Flujo principal:**
  1. Acceder al detalle de la competición → pestaña "Clasificación".
  2. Cliente solicita `GET /competiciones/{id}/clasificacion`.
  3. *Backend* devuelve filas ordenadas por puntos, diferencia y otros criterios del deporte.
  4. UI renderiza tabla.
- **Postcondiciones:** Visualización de la clasificación actualizada.
- **Requisitos cubiertos:** RF-CLA-01, RF-CLA-03.

### UC-09. Enviar mensaje 1-a-1

- **Actor primario:** Usuario autenticado.
- **Actor secundario:** Destinatario (otro usuario autenticado).
- **Precondiciones:** Conocer el destinatario por *username* o haberlo localizado en un detalle (jugador, manager).
- **Flujo principal:**
  1. Pulsar "Enviar mensaje" desde el perfil del destinatario o desde la bandeja.
  2. Escribir y enviar. Cliente envía `POST /conversaciones/{id}/mensajes` (crea conversación si no existe).
  3. *Backend* persiste el `Mensaje`.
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
  4. *Backend* persiste con `EstadoTicket = ABIERTO`, envía email a `app.support.admin-email` y notifica SSE al admin si está conectado.
- **Excepciones:**
  - 3a. *Rate limit* excedido (5 *tickets* / hora) → 429.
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
  4. *Backend* resuelve `@PreAuthorize` + `RbacService` y verifica que el usuario es manager del equipo destino.
  5. `CloudinaryService` valida el `MultipartFile`: no nulo/no vacío, *content-type* en *whitelist* (`image/jpeg`, `image/png`, `image/webp`, `image/gif`), tamaño ≤ 5 MB.
  6. *Backend* invoca `cloudinary.uploader().upload(file.getBytes(), opciones)` autenticándose con sus credenciales (`cloud_name`, `api_key`, `api_secret`) que solo viven en el `.env` del servidor; destino `{CLOUDINARY_FOLDER}/escudos`.
  7. Cloudinary almacena el archivo y devuelve `secure_url` (HTTPS público).
  8. *Backend* persiste `secure_url` en `Equipo.escudoUrl` y devuelve la entidad actualizada al cliente.
  9. La UI refresca el escudo apuntando directamente a la CDN de Cloudinary; el *backend* no vuelve a intervenir en la entrega.
- **Excepciones:**
  - 4a. Sin permiso (no es manager) → 403.
  - 5a. *Content-type* no permitido → 400 con mensaje "Tipo de archivo no permitido. Permitidos: jpg, png, webp, gif".
  - 5b. Archivo > 5 MB → 400 con mensaje "El archivo excede el tamaño máximo permitido (5 MB)".
  - 5c. Archivo vacío → 400 con mensaje "El archivo no puede estar vacío".
  - 6a. Cloudinary devuelve error de IO → 500 logueado en servidor + mensaje genérico al cliente ("No se pudo subir la imagen").
- **Postcondiciones:** `Equipo.escudoUrl` apunta a la nueva imagen en CDN. La `api_secret` no abandona el servidor en ningún paso.
- **Requisitos cubiertos:** RF-EQ-04, RF-IMG-01, RF-IMG-02, RF-IMG-03.

### UC-12. Aceptar invitación a equipo

- **Actor primario:** Usuario destinatario de la invitación.
- **Actor secundario:** `MANAGER_EQUIPO` que la emitió.
- **Precondiciones:** Existe `Invitacion` con *token* válido y no caducada.
- **Flujo principal:**
  1. Usuario abre el enlace del email o accede a su bandeja `/app/invitations`.
  2. Pulsa "Aceptar".
  3. Cliente envía `POST /invitaciones/{token}/aceptar`.
  4. *Backend* valida *token*, vincula el usuario al equipo con el rol indicado.
  5. *Backend* notifica al *manager* vía SSE.
- **Excepciones:**
  - 3a. *Token* caducado → 410.
  - 3b. Usuario ya vinculado al equipo → 409.
- **Postcondiciones:** Vinculación creada, manager notificado.
- **Requisitos cubiertos:** RF-INV-01, RF-INV-02, RF-NOT-01.

## Anexo C. Diagrama entidad-relación

Diagrama ER textual con cardinalidades, FK y claves únicas: ver `docs/70-diagramas/er-diagram.md` del repositorio público de documentación (`compapptition-docs`). Mapa de las cinco islas de entidades (identidad y acceso, competición y roles, equipos y plantilla, partidos y ranking, comunicación) en `docs/20-manual-tecnico/03-modelo-datos.md` §"Mapa de entidades".

## Anexo D. Inventario de endpoints REST

Tabla completa con los 113 endpoints (105 vigentes + 8 reservados-0.0.2), agrupados por *controller*, con verbo HTTP, ruta, política RBAC y descripción: ver `docs/20-manual-tecnico/06-endpoints.md` del repositorio público de documentación. Sección "Por controlador" enumera los 17 *controllers* con su catálogo completo. Sección "Endpoints retirados antes de 0.0.1" documenta los 6 retirados en P0.4 (cuatro variantes `/simple` redundantes con sus pares `/detalle` + dos consultas de clasificación por equipo trivialmente filtrables en cliente).

## Anexo E. Inventario de agentes y *skills*

Tabla completa con los 13 agentes vigentes agrupados por fase del ciclo del código (3 *designers* + 3 *implementers* + 1 *reviewer* + 4 *auditores* + 2 utilidad), sus permisos de herramientas declarados en YAML, y los 10 comandos *slash* asociados: ver `docs/40-sistema-agentico/catalogo-agentes.md` y `docs/40-sistema-agentico/catalogo-comandos.md` del repositorio público de documentación. Las plantillas de *handoff* cerrado entre agentes (`spec` → `implementation` → `review`) están en `.claude-system/templates/` y documentadas en `docs/40-sistema-agentico/handoffs.md`.

## Anexo F. Decisiones D01..D41

Reproducción curada del archivo `docs/contexto/DECISIONES.md`. Vista compacta (una línea por decisión) en `docs/50-decisiones/decisiones.md`. Vistas temáticas: cierres de sprint (`sprints.md`), decisiones de producto (`features.md`), decisiones operativas y meta del sistema agéntico (`procesos.md`).

## Anexo G. Manual de usuario

Reproducción de `front-web/public/manual-usuario.html` en formato impresión. La versión de febrero 2026 (pre-D16, pre-mensajería, pre-Cloudinary) se conserva como `archive/manuales-legacy/MANUAL_USUARIO.legacy-feb2026.md` en el repositorio público con un encabezado "[LEGACY · NO USAR]" para preservar la trazabilidad documental.

## Anexo H. Manual técnico de despliegue

*Runbook* completo con topología, variables de entorno requeridas (DB_URL, DB_USER, DB_PASS, JWT_SECRET, CLOUDINARY_*, SPRING_MAIL_*, CORS_ALLOWED_ORIGINS, SPRING_PROFILES_ACTIVE), procedimiento de creación de esquema desde cero, despliegue del JAR de *backend*, despliegue del *bundle* de *frontend*, configuración DNS y email (SPF/DKIM, DMARC opcional), *checklist* pre-go-live y plan de *rollback*: ver `docs/20-manual-tecnico/08-despliegue.md` del repositorio público de documentación.
