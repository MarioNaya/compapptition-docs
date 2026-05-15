# Flujos de lógica de negocio — Compapptition Backend

> Diagramas Mermaid. Se renderizan en GitHub, IntelliJ (plugin Mermaid) y VS Code.

---

## 1. Ciclo de vida de una competición

```mermaid
flowchart TD
    A([Admin crea competición]) --> B[CompeticionService.crear\nEstado: BORRADOR\nSe asigna rol ADMIN_COMPETICION al creador]
    B --> C[Configurar parámetros\nPUT /competiciones/id\npuntos, formato, fechas...]
    C --> D[Inscribir equipos\nPOST /competiciones/id/equipos/equipoId]
    D --> E[ClasificacionService.inicializarClasificacionEquipo\nSe crea fila en clasificacion\ntemporada = temporadaActual]
    E --> F{¿Suficientes equipos\nsegun formato?}
    F -- No --> D
    F -- Sí --> G[Activar competición\nPATCH /competiciones/id/estado?estado=ACTIVA]
    G --> H[CalendarioService.generarCalendario\nPOST /competiciones/id/calendario]
    H --> I[Se crean Eventos PROGRAMADOS\nsegún formato: liga, playoff, grupos...]
    I --> J([Competición ACTIVA en curso])
    J --> K[Jugar eventos y registrar resultados]
    K --> L{¿Nueva temporada?}
    L -- Sí --> M[PATCH /competiciones/id/temporada?nueva=N\ntemporadaActual++\nSe inicializan nuevas filas en clasificacion]
    M --> H
    L -- No --> N[PATCH /competiciones/id/estado?estado=FINALIZADA]
    N --> O([Competición FINALIZADA])
```

---

## 2. Invitación y alta de miembros

```mermaid
flowchart TD
    A([Admin / Manager envía invitación]) --> B[POST /invitaciones\nInvitacionService.crearInvitacion\nSe genera token UUID\nfechaExpiracion = ahora + 7 días]
    B --> C[EmailService.enviarInvitacion\nEmail con enlace al token]
    C --> D([Destinatario recibe email])
    D --> E{¿Acepta?}

    E -- No --> F[PUT /invitaciones/token/rechazar\nEstado → RECHAZADA]
    F --> Z([Fin])

    E -- Sí --> G{¿Token válido\ny no expirado?}
    G -- No --> H[Error 400 — Expirada o inválida]
    G -- Sí --> I{rolOfrecido}

    I -- ADMIN_COMPETICION --> J[Crear UsuarioRolCompeticion\nrol = ADMIN_COMPETICION]
    I -- MANAGER_EQUIPO --> K[Crear EquipoManager\n+ UsuarioRolCompeticion\nrol = MANAGER_EQUIPO]
    I -- JUGADOR --> L{¿Usuario ya tiene\nperfil Jugador?}
    L -- No --> M[Crear Jugador\nvincular usuario_id]
    L -- Sí --> N[Usar Jugador existente]
    M --> O[Crear EquipoJugador\nactivo = true]
    N --> O

    J --> P[Estado invitación → ACEPTADA]
    K --> P
    O --> P
    P --> Z2([Miembro dado de alta])
```

---

## 3. Registro de resultado y recálculo de clasificación

```mermaid
flowchart TD
    A([Árbitro / Admin registra resultado]) --> B[POST /competiciones/id/eventos/id/resultado\nResultadoRequest: resultadoLocal, resultadoVisitante]
    B --> C{¿Evento ya FINALIZADO?}
    C -- Sí --> D[Error 400 — Ya está finalizado]
    C -- No --> E[EventoService.registrarResultado\nEvento.estado → FINALIZADO\nGuardar resultadoLocal y resultadoVisitante]
    E --> F[ClasificacionService.recalcularClasificacion]
    F --> G[Cargar competicion → obtener temporadaActual]
    G --> H[Cargar clasificaciones de esa temporada\nReset de todos los contadores a 0]
    H --> I[Cargar eventos FINALIZADOS de esa temporada]
    I --> J{Para cada evento\ncon resultado completo}
    J --> K[Cargar EventoEquipo → local y visitante]
    K --> L{Resultado}
    L -- Local gana --> M[victorias++ local\nderrotas++ visitante\npuntos según config]
    L -- Visitante gana --> N[derrotas++ local\nvictorias++ visitante\npuntos según config]
    L -- Empate --> O[empates++ ambos\npuntos según config]
    M --> P[Actualizar goles y diferencia]
    N --> P
    O --> P
    P --> J
    J -- Fin eventos --> Q[Ordenar por puntos → difGoles → golesFavor]
    Q --> R[Asignar posiciones 1..N]
    R --> S[clasificacionRepository.saveAll]
    S --> T([Clasificación actualizada])
```

---

## 4. Generación de calendario

```mermaid
flowchart TD
    A([Admin genera calendario]) --> B[POST /competiciones/id/calendario\nCalendarioGenerarRequest: fechaInicio]
    B --> C[CalendarioService.generarCalendarioPorId\nCargar competicion + equipos activos + config]
    C --> D{FormatoCompeticion}

    D -- LIGA --> E[GeneradorLiga\nRound-robin simple\ncada equipo juega contra todos una vez]
    D -- LIGA_IDA_VUELTA --> F[GeneradorLiga\nRound-robin doble\nida y vuelta]
    D -- LIGA_PLAYOFF --> G[GeneradorLiga\nFase liga primero]
    D -- PLAYOFF --> H[GeneradorPlayoff\nBracket eliminatorio\n1 vs N, 2 vs N-1...]
    D -- GRUPOS_PLAYOFF --> I[GeneradorGruposPlayoff\nDistribución por bombos\nRound-robin dentro de cada grupo\nvía GeneradorLiga.generarRoundRobin]
    D -- EVENTO_UNICO --> J[Un único evento\nprogramado para la fechaInicio]

    E --> K[Guardar eventos en BD]
    F --> K
    G --> L[Guardar fase de liga\nluego POST /calendario/playoff\npara fase eliminatoria]
    H --> K
    I --> K
    J --> K
    K --> M([Eventos PROGRAMADOS creados])

    N([Admin lanza playoff seeded]) --> O[POST /competiciones/id/calendario/playoff\nrondaInicial opcional]
    O --> P[Cargar clasificación actual\nTomar top N según numEquiposPlayoff]
    P --> Q[GeneradorPlayoff.generarBracket\n1 clasificado vs N, 2 vs N-1...]
    Q --> K
```

---

## 5. Estadísticas

```mermaid
flowchart TD
    subgraph CONFIG ["Configuración previa (una vez por deporte)"]
        A([Admin crea tipos de estadística]) --> B[POST /tipos-estadistica/deporte/id\nTipoEstadisticaService.crear\nnombre único por deporte\ntipoValor: ENTERO/DECIMAL/BOOLEANO/TIEMPO]
    end

    subgraph REGISTRO ["Registro partido a partido"]
        C([Árbitro / Admin registra stat]) --> D[POST /competiciones/id/eventos/id/estadisticas\nEstadisticaRequest: jugadorId, tipoEstadisticaId, valor]
        D --> E{¿Ya existe esa combinación\nevento+jugador+tipo?}
        E -- Sí --> F[UPDATE — sobrescribe valor]
        E -- No --> G[INSERT nueva fila]
        F --> H([EstadisticaJugadorEvento guardada])
        G --> H
    end

    subgraph CONSULTA ["Consultas y rankings"]
        I([Frontend solicita datos]) --> J{Tipo de consulta}
        J -- Partido concreto --> K[GET /competiciones/id/eventos/id/estadisticas\nTodas las stats de todos los jugadores del partido]
        J -- Jugador en partido --> L[GET /estadisticas/evento/id/jugador/id\nStats de un jugador en ese partido concreto]
        J -- Jugador en competición --> M[GET /estadisticas/competicion/id/jugador/id\nDesglosadas por evento]
        J -- Acumulado jugador --> N[GET /estadisticas/competicion/id/jugador/id/acumulado\nSuma por tipo de estadística]
        J -- Ranking competición --> O[GET /estadisticas/competicion/id/ranking/tipoId\nTodos los jugadores ordenados por total desc]
        J -- Temporada jugador --> P[GET /estadisticas/jugador/id/temporada/N\nToda la temporada N de ese jugador]
        J -- Carrera completa --> Q[GET /estadisticas/jugador/id\nToda la carrera del jugador]
    end
```

---

## 6. Temporadas

```mermaid
flowchart TD
    A([Temporada en curso]) --> B{¿Fin de temporada?}
    B -- No --> A
    B -- Sí --> C[Admin lanza nueva temporada\nPATCH /competiciones/id/temporada?nueva=N]
    C --> D{nueva > temporadaActual?}
    D -- No --> E[Error 400]
    D -- Sí --> F[Competicion.temporadaActual = N\nGuardar en BD]
    F --> G[Para cada equipo activo en la competición\nClasificacionService.inicializarClasificacionEquipo]
    G --> H[¿Existe Clasificacion para\ncompeticion + equipo + nuevaTemporada?]
    H -- No --> I[Crear nueva fila en clasificacion\ncon todos los contadores a 0\ntemporada = N]
    H -- Sí --> J[No hace nada — ya existe]
    I --> K([Nueva temporada iniciada])
    J --> K
    K --> L[Los eventos nuevos se crean\ncon temporada = temporadaActual\nautomáticamente en EventoService.crear]
    L --> M[La clasificación solo refleja\nlos eventos de la temporada actual]
    M --> N[Las temporadas anteriores\nson consultables via\nGET /clasificaciones/competicion/id/temporada/N]
```
