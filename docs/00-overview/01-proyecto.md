# 1. ¿Qué es Compapptition?

## En una frase

**Compapptition es una aplicación web para organizar competiciones deportivas amateur** — torneos relámpago, ligas locales o pachangas semanales — sustituyendo los grupos de WhatsApp y las hojas de cálculo por un único sitio donde se gestionan equipos, calendario, resultados, clasificaciones, mensajería entre miembros y soporte.

## El problema que resuelve

Cualquiera que haya organizado una liga del barrio sabe la mecánica:

- Un grupo de WhatsApp para coordinar fechas.
- Una hoja de cálculo compartida con la clasificación, que se rompe cada vez que alguien la edita en el móvil.
- Un PDF con las normas del torneo que nadie sabe dónde está.
- Otro hilo separado para arbitrajes, sanciones o cambios de fecha.
- Y, al final, alguien que dedica más tiempo a coordinar que a jugar.

Compapptition une esas cuatro o cinco herramientas paralelas en un solo flujo, con roles claros (organizador, árbitro, manager de equipo, jugador) y notificaciones automáticas en cada paso del torneo.

## Funcionalidades de la versión 0.0.1

- Crear competiciones, configurar deporte y reglas básicas (público/privado, formato, número de equipos).
- Inscribir equipos por invitación con un código corto, vincular jugadores reales a usuarios registrados.
- Generar calendario de partidos respetando bloqueos por playoff y disponibilidad.
- Cargar resultados, calcular clasificación automáticamente, resolver desempates.
- Mensajería 1-a-1 entre miembros de la misma competición.
- Sistema de tickets de soporte con notificación al admin del sistema y respuesta vía email + SSE.
- Gestión de imágenes (logos, escudos) en Cloudinary con upload firmado.
- Notificaciones en tiempo real por SSE: invitaciones, cambios de calendario, partidos próximos, mensajes nuevos.
- Cinco roles RBAC por competición: `ADMIN_COMPETICION`, `ARBITRO`, `MANAGER_EQUIPO`, `JUGADOR`, `INVITADO`, más un flag global `esAdminSistema`.

## Lo que **no** está en 0.0.1

- App móvil nativa (Ionic 8) — diseñada y dimensionada, ejecución en 0.0.2.
- Estadísticas avanzadas y exportación a CSV/Excel.
- Pasarela de pago para inscripciones de equipos.
- Búsqueda histórica de competiciones cerradas (los endpoints existen y están reservados, sin UI).
- Integración con calendarios externos (Google Calendar, iCal).
- Federación con organizaciones deportivas reales (LFP, federaciones autonómicas).

## Para quién es este repo

Tres lectores muy distintos vienen aquí, y la documentación intenta servir a los tres sin maltratar a ninguno:

1. **Tribunal académico del TFG** — busca rigor, evidencia y trazabilidad. Encuentra: memoria con metodología y resultados, auditorías honestas pre/post sprint, decisiones documentadas con su motivación, manual técnico estructurado.
2. **Curioso técnico** — quiere ver una aplicación real bien hecha y poder navegarla rápido. Encuentra: README de cinco minutos, manual técnico troceado, diagramas, sistema agéntico documentado como entregable propio.
3. **Otro proyecto que quiera arrancar con un sistema multi-agente similar** — encuentra `.claude-system/` con plantillas reutilizables (MIT) y el documento `40-sistema-agentico/construir-tu-sistema.md`.

## Stack en una frase

Spring Boot 4 sobre Java 21 con MySQL en el backend; Angular 21 zoneless con Tailwind 4 en el frontend web; JWT corto + refresh cookie HttpOnly; Cloudinary para imágenes; SMTP del hosting para email transaccional. Detalle en [`03-stack.md`](03-stack.md).

## Releases

- `v0.0.1` — release documentado actualmente. Beta privada. Foto del repositorio en [`STATUS.md`](../../STATUS.md).
- `v0.0.2` — siguiente, sin fecha pública. Roadmap aproximado en la memoria académica.

## Por dónde seguir

- ¿Cómo está construida arquitectónicamente? → [`02-arquitectura.md`](02-arquitectura.md).
- ¿Qué tecnologías concretas usa? → [`03-stack.md`](03-stack.md).
- ¿Qué hay debajo del capó del backend? → [`docs/20-manual-tecnico/`](../20-manual-tecnico/).
- ¿Cómo se construyó con un sistema agéntico? → [`docs/40-sistema-agentico/`](../40-sistema-agentico/).
