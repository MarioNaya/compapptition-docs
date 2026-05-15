# Diagrama Entidad-Relación — Compapptition

> Renderiza con cualquier visor Mermaid: GitHub, IntelliJ (plugin Mermaid), VS Code (extensión Markdown Preview Mermaid).

```mermaid
erDiagram

    USUARIO {
        Long id PK
        String username UK
        String email UK
        String password
        String nombre
        String apellidos
        Boolean activo
    }

    DEPORTE {
        Long id PK
        String nombre UK
        String descripcion
        String icono
        Boolean activo
    }

    ROL {
        Long id PK
        String nombre UK
        String descripcion
    }

    COMPETICION {
        Long id PK
        Long deporte_id FK
        Long creador_id FK
        String nombre
        Boolean publica
        Boolean inscripcionAbierta
        Boolean estadisticasActivas
        LocalDate fechaInicio
        LocalDate fechaFin
        Integer temporadaActual
        EstadoCompeticion estado
    }

    CONFIGURACION_COMPETICION {
        Long id PK
        Long competicion_id FK "UNIQUE"
        Integer puntosVictoria
        Integer puntosEmpate
        Integer puntosDerrota
        FormatoCompeticion formato
        Integer numEquiposPlayoff
        Integer partidosEliminatoria
    }

    EQUIPO {
        Long id PK
        String nombre
        String descripcion
        String escudoUrl
        TipoEquipo tipo
    }

    JUGADOR {
        Long id PK
        Long usuario_id FK "nullable"
        String nombre
        String apellidos
        Integer dorsal
        String posicion
        String fotoUrl
    }

    TIPO_ESTADISTICA {
        Long id PK
        Long deporte_id FK
        String nombre
        String descripcion
        TipoValor tipoValor
        Integer orden
        Boolean activo
    }

    EVENTO {
        Long id PK
        Long competicion_id FK
        Integer temporada
        Integer jornada
        LocalDateTime fechaHora
        String lugar
        EstadoEvento estado
        Integer resultadoLocal
        Integer resultadoVisitante
    }

    CLASIFICACION {
        Long id PK
        Long competicion_id FK
        Long equipo_id FK
        Integer temporada
        Integer posicion
        Integer puntos
        Integer partidosJugados
        Integer victorias
        Integer empates
        Integer derrotas
        Integer golesFavor
        Integer golesContra
        Integer diferenciaGoles
    }

    COMPETICION_EQUIPO {
        Long id PK
        Long competicion_id FK
        Long equipo_id FK
        Boolean activo
        LocalDateTime fechaInscripcion
    }

    EQUIPO_JUGADOR {
        Long id PK
        Long equipo_id FK
        Long jugador_id FK
        Integer dorsalEquipo
        Boolean activo
        LocalDateTime fechaAlta
        LocalDateTime fechaBaja
    }

    EVENTO_EQUIPO {
        Long id PK
        Long evento_id FK
        Long equipo_id FK
        Boolean esLocal
    }

    EQUIPO_MANAGER {
        Long id PK
        Long equipo_id FK
        Long competicion_id FK
        Long usuario_id FK
    }

    USUARIO_ROL_COMPETICION {
        Long id PK
        Long usuario_id FK
        Long competicion_id FK
        Long rol_id FK
        LocalDateTime fechaAsignacion
    }

    ESTADISTICA_JUGADOR_EVENTO {
        Long id PK
        Long evento_id FK
        Long jugador_id FK
        Long tipo_estadistica_id FK
        BigDecimal valor
    }

    INVITACION {
        Long id PK
        Long emisor_id FK
        String destinatarioEmail
        Long destinatario_id FK "nullable"
        Long competicion_id FK "nullable"
        Long equipo_id FK "nullable"
        String rolOfrecido
        String token UK
        EstadoInvitacion estado
        LocalDateTime fechaExpiracion
    }

    LOG_MODIFICACION {
        Long id PK
        Long usuario_id FK
        Long competicion_id FK "nullable"
        String entidad
        Long entidadId
        AccionLog accion
        String datosAnteriores
        String datosNuevos
        String ipAddress
    }

    %% ── Dominio: Usuarios y roles ──────────────────────────────
    USUARIO ||--o| JUGADOR                  : "tiene perfil de jugador"
    USUARIO ||--o{ COMPETICION              : "crea"
    USUARIO ||--o{ USUARIO_ROL_COMPETICION  : "tiene roles en competiciones"
    USUARIO ||--o{ EQUIPO_MANAGER           : "gestiona equipos"
    USUARIO ||--o{ LOG_MODIFICACION         : "genera logs"

    ROL    ||--o{ USUARIO_ROL_COMPETICION   : "se asigna en"

    %% ── Dominio: Deporte y estadísticas ────────────────────────
    DEPORTE ||--o{ COMPETICION              : "categoriza"
    DEPORTE ||--o{ TIPO_ESTADISTICA         : "define tipos de stat"

    TIPO_ESTADISTICA ||--o{ ESTADISTICA_JUGADOR_EVENTO : "tipifica"

    %% ── Dominio: Competición ───────────────────────────────────
    COMPETICION ||--||  CONFIGURACION_COMPETICION : "tiene configuración"
    COMPETICION ||--o{  COMPETICION_EQUIPO         : "inscribe equipos"
    COMPETICION ||--o{  EVENTO                     : "organiza eventos"
    COMPETICION ||--o{  CLASIFICACION              : "tiene tabla de clasificación"
    COMPETICION ||--o{  USUARIO_ROL_COMPETICION    : "asigna roles"
    COMPETICION ||--o{  EQUIPO_MANAGER             : "asigna managers"
    COMPETICION ||--o{  INVITACION                 : "genera invitaciones"
    COMPETICION ||--o{  LOG_MODIFICACION           : "registra cambios"

    %% ── Dominio: Equipo ────────────────────────────────────────
    EQUIPO ||--o{ COMPETICION_EQUIPO        : "participa en competiciones"
    EQUIPO ||--o{ EQUIPO_JUGADOR            : "tiene jugadores"
    EQUIPO ||--o{ EVENTO_EQUIPO             : "juega en eventos"
    EQUIPO ||--o{ EQUIPO_MANAGER            : "es gestionado por"
    EQUIPO ||--o{ CLASIFICACION             : "aparece en tabla"
    EQUIPO ||--o{ INVITACION                : "invita a jugadores"

    %% ── Dominio: Jugador ───────────────────────────────────────
    JUGADOR ||--o{ EQUIPO_JUGADOR                : "pertenece a equipos"
    JUGADOR ||--o{ ESTADISTICA_JUGADOR_EVENTO    : "acumula estadísticas"

    %% ── Dominio: Evento ────────────────────────────────────────
    EVENTO ||--o{ EVENTO_EQUIPO                  : "enfrenta dos equipos"
    EVENTO ||--o{ ESTADISTICA_JUGADOR_EVENTO     : "registra stats de jugadores"
```

---

## Leyenda de enums

| Entidad | Campo | Valores posibles |
|---|---|---|
| `Competicion` | `estado` | `BORRADOR`, `ACTIVA`, `FINALIZADA`, `CANCELADA` |
| `ConfiguracionCompeticion` | `formato` | `EVENTO_UNICO`, `LIGA`, `LIGA_IDA_VUELTA`, `PLAYOFF`, `LIGA_PLAYOFF`, `GRUPOS_PLAYOFF` |
| `Evento` | `estado` | `PROGRAMADO`, `EN_CURSO`, `FINALIZADO`, `SUSPENDIDO`, `APLAZADO` |
| `TipoEstadistica` | `tipoValor` | `ENTERO`, `DECIMAL`, `BOOLEANO`, `TIEMPO` |
| `Equipo` | `tipo` | `GESTIONADO`, `ESTANDAR` |
| `Invitacion` | `estado` | `PENDIENTE`, `ACEPTADA`, `RECHAZADA`, `EXPIRADA` |
| `LogModificacion` | `accion` | `CREAR`, `EDITAR`, `ELIMINAR` |
| `Rol` | `nombre` | `ADMIN_SISTEMA`, `ADMIN_COMPETICION`, `ARBITRO`, `MANAGER_EQUIPO`, `JUGADOR`, `INVITADO` |

## Tablas de relación N:M (con atributos propios)

| Tabla | Entidades que conecta | Atributos extra |
|---|---|---|
| `competicion_equipo` | Competicion ↔ Equipo | `activo`, `fechaInscripcion` |
| `equipo_jugador` | Equipo ↔ Jugador | `dorsalEquipo`, `activo`, `fechaAlta`, `fechaBaja` |
| `evento_equipo` | Evento ↔ Equipo | `esLocal` |
| `equipo_manager` | Equipo ↔ Competicion ↔ Usuario | — |
| `usuario_rol_competicion` | Usuario ↔ Competicion ↔ Rol | `fechaAsignacion` |
| `estadistica_jugador_evento` | Evento ↔ Jugador ↔ TipoEstadistica | `valor` |
