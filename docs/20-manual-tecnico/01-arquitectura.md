# 1. Arquitectura

## Estilo arquitectónico

Compapptition es un **monolito modular** servido como dos procesos: backend Spring Boot (REST + SSE) y frontend Angular (SPA estática). La elección consciente es:

- **Monolito** porque el dominio cabe holgadamente en un proceso, las transacciones cruzan agregados con frecuencia (inscribir un equipo toca usuario, equipo, jugador, invitación, notificación) y partir antes de tiempo añadiría latencia y complejidad sin ganancia.
- **Modular** porque el código del backend está separado por *feature folders* y cada feature tiene su trío `controller / service / repository` aislado de los demás. La cohesión es alta dentro de un módulo y la mayoría de los servicios sólo dependen vía `*Mapper` y `*Repository`.

## Capas y responsabilidades

```
┌────────────────────────────────────────────────────────┐
│                Cliente (navegador)                     │
│             Angular 21 zoneless + Tailwind             │
└──────────────┬─────────────────────────────────────────┘
               │ HTTPS (REST + SSE)
               ▼
┌────────────────────────────────────────────────────────┐
│                       API Backend                      │
│                                                        │
│  ┌──────────────┐    ┌──────────────────────────────┐  │
│  │ Filter chain │ ─▶ │ JwtAuthenticationFilter      │  │
│  │              │    │ RateLimitFilter              │  │
│  │              │    │ AccountLockoutFilter         │  │
│  └──────────────┘    └──────────────────────────────┘  │
│           │                                            │
│           ▼                                            │
│  ┌─────────────────┐                                   │
│  │ @RestController │  validación @Valid + @PreAuth     │
│  └────────┬────────┘                                   │
│           ▼                                            │
│  ┌─────────────────┐                                   │
│  │   @Service      │  lógica de negocio + transacción  │
│  │ (orquesta)      │                                   │
│  └────────┬────────┘                                   │
│           ▼                                            │
│  ┌─────────────────┐    ┌────────────────┐             │
│  │  @Repository    │ ─▶ │  MapStruct     │             │
│  │ (Spring Data)   │    │  Entity↔DTO    │             │
│  └────────┬────────┘    └────────────────┘             │
└───────────┼────────────────────────────────────────────┘
            ▼
        MySQL 8
```

## Principios de diseño aplicados

| Principio | Cómo se manifiesta |
|---|---|
| **Separation of concerns** | Controller no toca BD, Service no construye respuestas HTTP, Repository no orquesta transacciones de negocio. |
| **Dependency inversion** | Los servicios dependen de la abstracción `*Repository` (interfaz) que Spring Data implementa, no de Hibernate directamente. |
| **DTO frontera** | El controlador habla DTO, nunca expone Entity. Esto evita serializar lazy proxies, romper N+1 implícitos y filtra el contrato hacia el cliente. |
| **Doble validación** | Bean Validation en el DTO (`@Valid`) antes de entrar al servicio; reglas de negocio dentro del servicio (existencia, unicidad contextual, autorización fina). |
| **Idempotencia donde tiene sentido** | `PUT` para actualizar, `DELETE` que devuelve 204 igual que ya estuviera borrado, `POST` con cuerpo único para crear. |
| **Errores con identidad** | Excepciones de dominio (`RecursoNoEncontradoException`, `OperacionNoPermitidaException`, `ConflictoEstadoException`) traducidas a HTTP en un único `@RestControllerAdvice`. |

## Anatomía típica de una feature backend

Tomando *equipo* como ejemplo, cada feature contiene:

```
controller/EquipoController.java       — endpoints REST
service/EquipoService.java             — lógica
service/impl/EquipoServiceImpl.java    — opcional cuando hay >1 implementación
repository/EquipoRepository.java       — JPA + queries derivadas
entity/Equipo.java                     — entidad JPA
dto/EquipoSimpleDTO.java               — para listados
dto/EquipoDetalleDTO.java              — para vistas individuales
dto/EquipoCrearDTO.java / EquipoActualizarDTO.java — entrada
mapper/EquipoMapper.java               — MapStruct
```

Convenio firme: **un Service no llama a un Controller**. Si dos servicios necesitan colaborar, lo hacen vía interfaces de servicio inyectadas.

## Anatomía típica de una feature frontend

```
features/equipos/
├── pages/                 — páginas conectadas a rutas (lazy load)
│   ├── lista-equipos/
│   ├── detalle-equipo/
│   └── editar-equipo/
├── components/            — piezas presentacionales sin estado de feature
├── services/equipo.service.ts   — wrapper HTTP, devuelve Observable<…>
├── models/equipo.model.ts       — interfaces que reflejan los DTO del back
└── routes.ts                    — rutas standalone con loadComponent
```

Reglas:

- **Componentes presentacionales no inyectan servicios HTTP**. Reciben `input()` y emiten `output()`.
- **Páginas** son las que orquestan signals + servicios.
- **Estado no compartido** vive en signals locales del componente; **estado compartido** (sesión, notificaciones) vive en servicios *singleton* de `core/state/`.

## Flujo de datos típico (read)

```
Componente → service.ts → HttpClient.get<…> → backend
                                                ↓
                                            Controller
                                                ↓
                                            Service
                                                ↓
                                          Repository → MySQL
                                                ↓
                                            Entity
                                                ↓
                                            Mapper → DTO
                                                ↓
                                            JSON response
                                                ↓
Componente ← signal/computed ← Observable
```

## Flujo de datos típico (write)

Igual, con `POST/PUT/PATCH/DELETE` y `@Valid` en el DTO de entrada. La transacción se abre en el método `@Transactional` del Service.

## Notificaciones tiempo real

`/notificaciones/stream` es SSE. El backend mantiene en memoria `Map<userId, Sinks.Many<Notificacion>>` (Reactor). Al producirse un evento (nueva invitación, mensaje, partido próximo), el servicio relevante publica en el Sink del destinatario y el cliente recibe el evento sin polling. La conexión sobrevive al cambio de pestaña pero se reabre automáticamente con backoff si se cae.

## Por qué no hay capa "facade" o "use case"

Spring Service ya juega ese papel. Añadir una capa adicional (UseCase / Interactor) sólo aporta valor cuando el dominio tiene casos de uso transversales que combinan múltiples servicios; en 0.0.1 los servicios de dominio cubren cada caso completo (`InvitacionService.aceptar()`, `EquipoService.inscribirEnCompeticion()`) sin necesidad de orquestación adicional.
