# Conocimiento de dominio — Compapptition

> Esta regla define **el vocabulario y los enums específicos del dominio Compapptition**. Sirve para que Claude no introduzca renombres espontáneos en cada sesión.
>
> Está pensada como **plantilla**: si la usas en otro proyecto, sustituye el contenido por tu propio dominio. Los patrones genéricos (controllers no contienen lógica, services no construyen respuestas HTTP, etc.) **no van aquí** — viven en el manual técnico, donde se mantienen sincronizados con el código.

## Entidades principales

| Entidad | Descripción | Relaciones clave |
|---|---|---|
| `Competicion` | Competición deportiva con formato y visibilidad | tiene `Configuracion`, `EquipoCompeticion`, `Evento`, `UsuarioCompeticion`. |
| `Equipo` | Equipo con `escudoUrl` (Cloudinary) y código de invitación si es privado | tiene `Jugador` y `Manager`; se inscribe en `Competicion` vía `EquipoCompeticion`. |
| `Jugador` | Persona física con datos físicos y dorsal; opcionalmente vinculada a `Usuario` | pertenece a `Equipo`; vinculación vía `SolicitudVinculacion`. |
| `Evento` | Partido programado o jugado | pertenece a `Competicion`, tiene `Estadistica` por jugador. |
| `Invitacion` | Invitación con token UUID, expiración 7 días | rol ofrecido + destinatario + estado. |
| `Notificacion` | Evento informativo dirigido a un usuario | tiene `tipo` + `payload` JSON; no es polimórfica. |

## Imágenes

- **Convención post-D19:** las imágenes son **`String` con la URL Cloudinary** (`escudoUrl`, `fotoUrl`, `iconoUrl`). **No** son `byte[]` BLOB en BD.
- Subida vía signed upload: el backend devuelve firma corta, el frontend POSTea a Cloudinary, se guarda la URL final.

## Visibilidad de equipos y competiciones

- **Convención post-D22:** `PUBLICA` y `PRIVADA`. **No** existen `GESTIONADO` y `ESTANDAR` (eliminados). Una competición o equipo `PUBLICA` aparece en búsquedas; `PRIVADA` requiere código de invitación de 8 caracteres (alfabeto sin `0/O/1/I/L`).

## Roles del sistema

| Rol | Contexto | Permisos clave |
|---|---|---|
| `esAdminSistema` | Flag global en `Usuario` | Gestión de tickets, deportes, tipos-estadística, logs. |
| `ADMIN_COMPETICION` | Rol en `UsuarioCompeticion` | CRUD de la competición, calendarios, gestionar roles. |
| `MANAGER_EQUIPO` | Vía gestor del `Equipo` | Plantilla, aceptar inscripciones, vinculaciones. |
| `ARBITRO` | Rol en `UsuarioCompeticion` | Cargar resultados y estadísticas. |
| `JUGADOR` | Vinculado a `Jugador` aceptado por su manager | Lectura completa, mensajería. |
| `INVITADO` | Cualquiera autenticado en una competición pública | Lectura básica. |

## Tipos de competición y calendarios

| Formato | Generador | Descripción |
|---|---|---|
| `LIGA` | `GeneradorLiga` | Round-robin, una vuelta. |
| `LIGA_IDA_VUELTA` | `GeneradorLiga` | Round-robin, dos vueltas. |
| `PLAYOFF` | `GeneradorPlayoff` | Bracket eliminación directa con seeding y byes. |
| `LIGA_PLAYOFF` | Liga → Playoff | Fase de grupos + eliminatoria final. |
| `GRUPOS_PLAYOFF` | `GeneradorGruposPlayoff` | Distribución por bombos + playoff. |
| `EVENTO_UNICO` | — | Un único evento, sin calendario. |

**Avance automático:** `EventoService.procesarAvancePlayoff()` rellena el ganador en la siguiente ronda del bracket tras registrar resultado.

## Estados de eventos y tickets

- `EstadoEvento`: `PROGRAMADO`, `EN_CURSO`, `FINALIZADO`, `APLAZADO`.
- `EstadoTicket`: `ABIERTO`, `EN_PROCESO`, `RESUELTO`, `CERRADO` (post-D37).

## Reglas de negocio clave

- **Inscripción de equipo a competición:** sólo en estado `BORRADOR` de la competición; bloqueada cuando está `ACTIVA`.
- **Dorsales:** únicos por equipo dentro de una competición.
- **Estadísticas:** por `TipoEstadistica` (`ENTERO` / `DECIMAL` / `BOOLEANO` / `TIEMPO`), acumulables.
- **Log de auditoría:** `LogService.registrar()` → `LogAsyncWriter.escribir()` `@Async`. **FK fix:** llamar `logService.clearCompeticion(id)` ANTES de `competicionRepository.delete(id)`.
- **Invitaciones:** token UUID, 7 días de expiración; ruta pública `/invitaciones/aceptar?token=…`.
- **JWT:** *access token* corto (15 min) + *refresh token* rotatorio en cookie HttpOnly (revocable).
- **Clasificación:** calculada al registrar resultado de un evento de liga.
- **Mensajería:** 1-a-1 únicamente. Conversación implícita al primer mensaje.

## Convenciones de naming

- `XxxSimpleDTO` para listados; `XxxDetalleDTO` para vista individual.
- `XxxCrearDTO`, `XxxActualizarDTO`, `XxxFiltroDTO` para entradas.
- `XxxRepository`, `XxxService`, `XxxMapper` (MapStruct).
- `XxxFilter` para filtros HTTP, `XxxInterceptor` para handlers.

## Punteros de referencia

- Diagrama ER: `docs/70-diagramas/er-diagram.md`.
- Flujos de lógica: `docs/70-diagramas/flujos-logica.md`.
- Tokens visuales: `docs/70-diagramas/tokens-referencia.md`.
- Inventario de endpoints: `docs/20-manual-tecnico/06-endpoints.md`.
