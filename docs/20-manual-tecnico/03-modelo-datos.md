# 3. Modelo de datos

## Mapa de entidades

Las entidades del dominio se agrupan en cinco grandes islas. Las flechas indican relaciones de propiedad o referencia, no FK literales.

```
   ┌─────────────────────┐
   │ Identidad y acceso  │
   ├─────────────────────┤
   │ Usuario             │
   │ RefreshToken        │
   │ PasswordResetToken  │
   │ Log                 │
   └──────┬──────────────┘
          │
          │ es admin/manager/jugador/árbitro de…
          ▼
   ┌─────────────────────┐                ┌──────────────────────┐
   │ Competición y roles │ ──── invita ──▶│ Invitacion           │
   ├─────────────────────┤                │ SolicitudVinculacion │
   │ Competicion         │                └──────────────────────┘
   │ Deporte             │
   │ Temporada           │
   │ UsuarioCompeticion  │  (rol RBAC por competición)
   └──────┬──────────────┘
          │
          ▼
   ┌─────────────────────┐
   │ Equipos y plantilla │
   ├─────────────────────┤
   │ Equipo              │
   │ Jugador             │
   │ EquipoCompeticion   │  (relación n-m enriquecida)
   └──────┬──────────────┘
          │
          ▼
   ┌─────────────────────┐                ┌──────────────────────┐
   │ Partidos y ranking  │                │ Comunicación         │
   ├─────────────────────┤                ├──────────────────────┤
   │ Evento              │                │ Conversacion         │
   │ Estadistica         │                │ Mensaje              │
   │ TipoEstadistica     │                │ Notificacion         │
   │ Clasificacion       │                │ Ticket               │
   └─────────────────────┘                └──────────────────────┘
```

Detalle del ER en [`docs/70-diagramas/er-diagram.md`](../70-diagramas/er-diagram.md).

## Entidades principales

### Usuario

Identidad del sistema. Un usuario puede tener cero o más roles en distintas competiciones (`UsuarioCompeticion`) y puede estar **vinculado** a una entidad `Jugador` real cuando se inscribe a un equipo.

Campos clave:

- `id`, `email` (único), `passwordHash` (BCrypt).
- `nombre`, `apellidos`, `fechaNacimiento`.
- `esAdminSistema` — flag global para administración del sistema.
- `intentosFallidos`, `bloqueadoHasta` — para account lockout.
- `creadoEn`, `actualizadoEn`.

### Competicion

El agregado raíz del producto. Toda inscripción, calendario, clasificación y mensajería cuelga de aquí.

Campos clave:

- `id`, `nombre`, `descripcion`, `escudoUrl` (Cloudinary).
- `deporte` (FK a `Deporte`).
- `formato` — enum (`LIGA`, `COPA`, `MIXTA`).
- `visibilidad` — enum (`PUBLICA`, `PRIVADA`).
- `numEquiposActivos` — `@Formula` derivada en lectura.
- `creadaPor` (FK a `Usuario`), `creadaEn`.

### Equipo

Pertenece a su creador (manager por defecto), opcionalmente compite en una o más competiciones (relación rica vía `EquipoCompeticion`).

Campos clave:

- `id`, `nombre`, `escudoUrl`, `colorPrimario`, `colorSecundario`.
- `creadoPor` (FK a `Usuario`), `creadoEn`.

### Jugador

La persona física que juega. **Distinta de Usuario**: un usuario puede no estar registrado y aun así existir como jugador en la plantilla. Cuando un usuario real reclama ese jugador, se crea una `SolicitudVinculacion` que el manager del equipo aprueba.

Campos clave:

- `id`, `nombre`, `apellidos`, `fechaNacimiento`, `dorsal`.
- `equipo` (FK), `usuario` (FK, nullable hasta vincular).

### Evento

Un partido programado o jugado. Pertenece a una competición y una jornada.

Campos clave:

- `id`, `competicion`, `jornada`, `fechaHora`.
- `equipoLocal`, `equipoVisitante` (FK a `Equipo`).
- `golesLocal`, `golesVisitante`, `estado` (`PROGRAMADO`, `EN_CURSO`, `FINALIZADO`, `APLAZADO`).
- `notificadoProximidad` — flag para evitar reenvío de notif "partido próximo".

### Estadistica

Detalle por jugador en un evento (gol, asistencia, tarjeta, etc.). Define una relación rica `evento ↔ jugador ↔ tipoEstadistica`.

### Clasificacion

Vista derivada por `competicion + temporada + equipo`. Calculada por servicio, no entidad mutable directamente desde fuera. Recalculo idempotente al cargar resultado.

### Invitacion

Una invitación creada por un admin de competición o manager de equipo, dirigida a un email o a un usuario existente, con un rol específico (`ADMIN_COMPETICION`, `ARBITRO`, `MANAGER_EQUIPO`, `JUGADOR`, `INVITADO`). Estado: `PENDIENTE`, `ACEPTADA`, `RECHAZADA`, `EXPIRADA`.

### SolicitudVinculacion

Una persona registrada pide ser vinculada a un `Jugador` existente. El manager del equipo aprueba o rechaza.

### Notificacion

Persiste todo evento informativo dirigido a un usuario: invitación nueva, partido próximo, mensaje sin leer, ticket actualizado. Soporta `leida` (boolean) y `creadaEn`.

### Conversacion / Mensaje

Mensajería 1-a-1 entre dos usuarios que comparten al menos una competición. Una `Conversacion` agrupa los mensajes; cada `Mensaje` es de un `emisor` a un `receptor` con `texto` y `leido` (timestamp nullable).

### Ticket

Soporte. Lo abre cualquier usuario autenticado, lo gestiona un usuario con `esAdminSistema=true`. Estados: `ABIERTO`, `EN_CURSO`, `RESUELTO`, `CERRADO`. Notificación email + SSE al admin al crear, al reportador al cambiar estado.

### Log

Registro asíncrono de acciones relevantes (login, intentos fallidos, cambios de rol). Escritura desacoplada vía `LogAsyncWriter`.

## Relaciones notables

| Relación | Cardinalidad | Notas |
|---|---|---|
| `Competicion` ↔ `Equipo` | n-m vía `EquipoCompeticion` | Inscripción rica con fecha de alta y estado. |
| `Equipo` ↔ `Jugador` | 1-n | El jugador "vive" en su equipo principal. |
| `Usuario` ↔ `Jugador` | 0-1 ↔ 0-1 | Vinculación opcional vía solicitud aprobada. |
| `Usuario` ↔ `Competicion` | n-m vía `UsuarioCompeticion` | Lleva el rol RBAC. |
| `Conversacion` ↔ `Mensaje` | 1-n | Sin grupos, sólo 1-a-1 en 0.0.1. |

## Integridad y rendimiento

- Claves únicas: `email` en `Usuario`, `(equipo, dorsal)` en `Jugador`, `(competicion, equipo)` en `EquipoCompeticion`.
- Índices: en `creadaEn` y `fechaHora` para listados ordenados, en FKs altamente consultadas.
- `existsByX` en lugar de `findByX` cuando solo importa la presencia: evita instanciar la entidad.
- `JOIN FETCH` explícito en consultas de listados que mostrarían `LazyInitializationException` con el `OpenInView` desactivado.
- `@Formula("(SELECT COUNT(*) FROM equipo_competicion ec WHERE ec.competicion_id = id AND ec.estado = 'ACTIVO')")` en `Competicion.numEquiposActivos` — mantenida automáticamente sin trigger.
- Tres queries fijas para la bandeja de notificaciones (no leídas, leídas paginadas, total) en lugar de una mega-query con N filtros, para que el plan de ejecución sea estable y barato.

## Esquema en producción

El esquema se gestiona vía script consolidado `schema-prod.sql` (ver [`08-despliegue.md`](08-despliegue.md)). En desarrollo, Hibernate `ddl-auto=update` evoluciona el esquema en local; cualquier cambio de modelo se traduce a una migración manual en el script consolidado al cerrar release.
