# Documentacion Tecnica - COMPAPPTITION

## Indice

1. [Descripcion General](#1-descripcion-general)
2. [Arquitectura del Sistema](#2-arquitectura-del-sistema)
3. [Backend - API REST](#3-backend---api-rest)
4. [Frontend Web](#4-frontend-web)
5. [Frontend Mobile](#5-frontend-mobile)
6. [Libreria Compartida](#6-libreria-compartida)
7. [Base de Datos](#7-base-de-datos)
8. [Seguridad y Autenticacion](#8-seguridad-y-autenticacion)
9. [Despliegue](#9-despliegue)
10. [API Reference](#10-api-reference)

---

## 1. Descripcion General

### 1.1 Proposito

COMPAPPTITION es una aplicacion de gestion de competiciones deportivas que permite a los usuarios crear y administrar ligas, torneos y eventos deportivos. La plataforma ofrece funcionalidades como:

- Creacion y gestion de competiciones con diferentes formatos
- Administracion de equipos y jugadores
- Programacion de partidos y eventos
- Registro de resultados y calculo automatico de clasificaciones
- Gestion de estadisticas de jugadores
- Sistema de roles y permisos

### 1.2 Stack Tecnologico

| Componente | Tecnologia | Version |
|------------|------------|---------|
| Backend | Spring Boot | 3.2.1 |
| Base de Datos | MySQL / H2 | 8.x / 2.x |
| Frontend Web | Angular | 19.0.0 |
| UI Web | Angular Material | 19.0.0 |
| Frontend Mobile | Ionic + Angular | 8.0.0 + 20.0.0 |
| Bridge Nativo | Capacitor | 8.0.2 |
| Autenticacion | JWT | HS512 |

### 1.3 Estructura del Proyecto

```
proyecto-tfg/
├── backend/
│   └── competiciones-api/          # API REST Spring Boot
├── frontend/
│   ├── competiciones-web/          # Aplicacion Angular
│   ├── competiciones-mobile/       # Aplicacion Ionic
│   └── competiciones-shared/       # Libreria compartida
├── database/
│   └── scripts/                    # Scripts SQL
├── docker/                         # Configuracion Docker
└── docs/                           # Documentacion
```

---

## 2. Arquitectura del Sistema

### 2.1 Diagrama de Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENTES                                  │
├─────────────────────────────────┬───────────────────────────────┤
│     Web App (Angular 19)        │   Mobile App (Ionic 8)        │
│     - Angular Material          │   - Ionic Components          │
│     - FullCalendar              │   - Capacitor                 │
└─────────────────────────────────┴───────────────────────────────┘
                              │
                              │ HTTPS / REST API
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    BACKEND (Spring Boot 3.2)                     │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │ Controllers  │  │  Services    │  │  Repositories        │   │
│  │ (REST API)   │──│  (Logica)    │──│  (JPA/Hibernate)     │   │
│  └──────────────┘  └──────────────┘  └──────────────────────┘   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │  Security    │  │   JWT        │  │  MapStruct           │   │
│  │  (Spring)    │  │  (Auth)      │  │  (Mappers)           │   │
│  └──────────────┘  └──────────────┘  └──────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ JDBC
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    BASE DE DATOS                                 │
│                    MySQL 8.x / H2                                │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 Patron de Diseno

El proyecto sigue una arquitectura de capas:

1. **Capa de Presentacion**: Controllers REST que exponen endpoints
2. **Capa de Negocio**: Services que implementan la logica
3. **Capa de Persistencia**: Repositories JPA para acceso a datos
4. **Capa de Seguridad**: Filtros JWT y configuracion Spring Security

---

## 3. Backend - API REST

### 3.1 Configuracion

**Archivo Principal**: `application.yml`

```yaml
server:
  port: 8080
  servlet:
    context-path: /api

spring:
  datasource:
    url: jdbc:mysql://localhost:3306/competiciones_db
    username: ${DB_USERNAME:root}
    password: ${DB_PASSWORD:root}
  jpa:
    hibernate:
      ddl-auto: update

jwt:
  secret: ${JWT_SECRET:clave-secreta-muy-larga}
  access-token-expiration: 900000      # 15 minutos
  refresh-token-expiration: 604800000  # 7 dias
```

### 3.2 Estructura de Paquetes

```
com.tfg.competiciones/
├── config/                 # Configuracion (Security, JWT, CORS)
├── controller/             # Controladores REST
├── dto/                    # Data Transfer Objects
├── entity/                 # Entidades JPA
├── exception/              # Excepciones personalizadas
├── mapper/                 # MapStruct mappers
├── repository/             # Repositorios JPA
├── service/                # Servicios de negocio
└── CompeticionesApiApplication.java
```

### 3.3 Entidades del Dominio

#### Usuario
```java
@Entity
public class Usuario {
    Long id;
    String username;
    String email;
    String password;        // BCrypt encoded
    String nombre;
    String apellidos;
    boolean activo;
    LocalDateTime fechaCreacion;
    Set<Rol> roles;
}
```

#### Competicion
```java
@Entity
public class Competicion {
    Long id;
    String nombre;
    String descripcion;
    Deporte deporte;
    Usuario creador;
    LocalDate fechaInicio;
    LocalDate fechaFin;
    EstadoCompeticion estado;  // BORRADOR, ACTIVA, FINALIZADA, CANCELADA
    boolean publica;
    boolean inscripcionAbierta;
    boolean estadisticasActivas;
    ConfiguracionCompeticion configuracion;
}
```

#### ConfiguracionCompeticion
```java
@Entity
public class ConfiguracionCompeticion {
    Long id;
    FormatoCompeticion formato;  // EVENTO_UNICO, LIGA, LIGA_IDA_VUELTA,
                                 // PLAYOFF, LIGA_PLAYOFF, GRUPOS_PLAYOFF
    int puntosVictoria;          // Default: 3
    int puntosEmpate;            // Default: 1
    int puntosDerrota;           // Default: 0
    int numEquiposPlayoff;
    int partidosEliminatoria;
}
```

#### Equipo
```java
@Entity
public class Equipo {
    Long id;
    String nombre;
    String descripcion;
    String escudoUrl;
    TipoEquipo tipo;  // GESTIONADO, ESTANDAR
    LocalDateTime fechaCreacion;
}
```

#### Jugador
```java
@Entity
public class Jugador {
    Long id;
    String nombre;
    String apellidos;
    Integer dorsal;
    String posicion;
    String fotoUrl;
    Usuario usuario;  // Vinculacion opcional con usuario
}
```

#### Evento
```java
@Entity
public class Evento {
    Long id;
    Competicion competicion;
    Integer jornada;
    LocalDateTime fechaHora;
    String lugar;
    EstadoEvento estado;  // PROGRAMADO, EN_CURSO, FINALIZADO, SUSPENDIDO, APLAZADO
    Integer resultadoLocal;
    Integer resultadoVisitante;
}
```

### 3.4 Servicios Principales

| Servicio | Responsabilidad |
|----------|-----------------|
| `AuthService` | Autenticacion, registro, recuperacion de contrasena |
| `CompeticionService` | CRUD competiciones, inscripcion equipos |
| `EquipoService` | CRUD equipos, gestion de jugadores |
| `EventoService` | CRUD eventos, registro de resultados |
| `ClasificacionService` | Calculo automatico de clasificaciones |
| `JugadorService` | CRUD jugadores |
| `DeporteService` | Gestion de deportes y tipos de estadisticas |
| `UsuarioService` | Gestion de usuarios |
| `EmailService` | Envio de correos electronicos |

### 3.5 Mappers (MapStruct)

Los mappers convierten entre entidades JPA y DTOs:

```java
@Mapper(componentModel = "spring")
public interface CompeticionMapper {
    CompeticionDTO toDTO(Competicion entity);
    Competicion toEntity(CompeticionCreateRequest request);
    void updateEntity(@MappingTarget Competicion entity, CompeticionUpdateRequest request);
}
```

---

## 4. Frontend Web

### 4.1 Estructura del Proyecto

```
competiciones-web/src/app/
├── core/
│   ├── guards/           # AuthGuard, GuestGuard
│   ├── interceptors/     # AuthInterceptor, ErrorInterceptor
│   ├── models/           # Interfaces TypeScript
│   └── services/         # Servicios HTTP
├── features/
│   ├── auth/             # Login, Registro, Recuperar password
│   ├── competiciones/    # CRUD competiciones
│   ├── equipos/          # CRUD equipos
│   ├── eventos/          # Gestion de eventos
│   ├── home/             # Pagina principal
│   └── jugadores/        # Gestion de jugadores
├── layouts/
│   └── main-layout/      # Layout principal con navegacion
├── shared/
│   ├── components/       # Componentes reutilizables
│   ├── directives/       # Directivas personalizadas
│   └── pipes/            # Pipes personalizados
└── app.routes.ts         # Configuracion de rutas
```

### 4.2 Rutas Principales

```typescript
export const routes: Routes = [
  { path: '', redirectTo: '/home', pathMatch: 'full' },
  { path: 'home', component: HomeComponent },
  { path: 'auth', loadChildren: () => import('./features/auth/auth.routes') },
  { path: 'competiciones', loadChildren: () => import('./features/competiciones/competiciones.routes') },
  { path: 'equipos', canActivate: [authGuard], loadChildren: () => import('./features/equipos/equipos.routes') },
  { path: 'jugadores', canActivate: [authGuard], loadChildren: () => import('./features/jugadores/jugadores.routes') }
];
```

### 4.3 Servicios

Los servicios siguen el patron de inyeccion de dependencias de Angular:

```typescript
@Injectable({ providedIn: 'root' })
export class CompeticionService {
  private readonly API_URL = `${environment.apiUrl}/competiciones`;

  constructor(private http: HttpClient) {}

  getPublicas(page = 0, size = 20): Observable<PageResponse<Competicion>> {
    const params = new HttpParams()
      .set('page', page.toString())
      .set('size', size.toString());
    return this.http.get<PageResponse<Competicion>>(`${this.API_URL}/publicas`, { params });
  }

  crear(request: CompeticionCreateRequest): Observable<Competicion> {
    return this.http.post<Competicion>(this.API_URL, request);
  }
}
```

### 4.4 Componentes Standalone

Los componentes web utilizan el patron standalone de Angular 19:

```typescript
@Component({
  selector: 'app-lista-competiciones',
  standalone: true,
  imports: [CommonModule, RouterLink, ReactiveFormsModule, MatCardModule, ...],
  template: `...`,
  styles: [`...`]
})
export class ListaCompeticionesComponent implements OnInit {
  private competicionService = inject(CompeticionService);

  competiciones = signal<Competicion[]>([]);
  loading = signal(true);

  ngOnInit(): void {
    this.loadCompeticiones();
  }
}
```

### 4.5 Guards e Interceptors

**AuthGuard**: Protege rutas que requieren autenticacion
```typescript
export const authGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);

  if (authService.isAuthenticated()) {
    return true;
  }
  router.navigate(['/auth/login'], { queryParams: { returnUrl: state.url } });
  return false;
};
```

**AuthInterceptor**: Anade token JWT a las peticiones
```typescript
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const authService = inject(AuthService);
  const token = authService.getToken();

  if (token) {
    req = req.clone({
      setHeaders: { Authorization: `Bearer ${token}` }
    });
  }
  return next(req);
};
```

---

## 5. Frontend Mobile

### 5.1 Estructura del Proyecto

```
competiciones-mobile/src/app/
├── components/           # Componentes compartidos
├── core/
│   ├── guards/           # Guards de navegacion
│   ├── interceptors/     # Interceptors HTTP
│   ├── models/           # Interfaces TypeScript
│   └── services/         # Servicios HTTP
├── pages/
│   ├── competiciones/    # Lista de competiciones
│   ├── crear-equipo/     # Crear/editar equipo
│   ├── detalle-competicion/
│   ├── detalle-equipo/
│   ├── equipos/          # Lista de equipos
│   ├── home/
│   ├── login/
│   ├── mis-competiciones/
│   ├── perfil/
│   └── registro/
└── tabs/                 # Navegacion por tabs
```

### 5.2 Navegacion por Tabs

```typescript
const routes: Routes = [
  {
    path: 'tabs',
    component: TabsPage,
    children: [
      { path: 'home', loadChildren: () => import('../pages/home/home.module') },
      { path: 'competiciones', loadChildren: () => import('../pages/competiciones/competiciones.module') },
      { path: 'equipos', loadChildren: () => import('../pages/equipos/equipos.module') },
      { path: 'mis-competiciones', loadChildren: () => import('../pages/mis-competiciones/mis-competiciones.module') },
      { path: 'perfil', loadChildren: () => import('../pages/perfil/perfil.module') }
    ]
  }
];
```

### 5.3 Paginas (NgModule-based)

Las paginas mobile utilizan el patron NgModule tradicional:

```typescript
// equipos.module.ts
@NgModule({
  imports: [
    CommonModule,
    FormsModule,
    IonicModule,
    RouterModule.forChild(routes)
  ],
  declarations: [EquiposPage]
})
export class EquiposPageModule {}

// equipos.page.ts
@Component({
  selector: 'app-equipos',
  templateUrl: './equipos.page.html',
  styleUrls: ['./equipos.page.scss'],
  standalone: false
})
export class EquiposPage implements OnInit {
  equipos: Equipo[] = [];
  loading = true;

  constructor(private equipoService: EquipoService) {}
}
```

### 5.4 Componentes Ionic

```html
<!-- equipos.page.html -->
<ion-header>
  <ion-toolbar>
    <ion-title>Equipos</ion-title>
  </ion-toolbar>
</ion-header>

<ion-content>
  <ion-refresher slot="fixed" (ionRefresh)="doRefresh($event)">
    <ion-refresher-content></ion-refresher-content>
  </ion-refresher>

  <ion-searchbar placeholder="Buscar equipos..."
                 (ionInput)="onSearch($event)"
                 debounce="300">
  </ion-searchbar>

  <ion-list>
    <ion-item *ngFor="let equipo of equipos"
              [routerLink]="['/tabs/equipos', equipo.id]">
      <ion-avatar slot="start">
        <ion-icon name="shield"></ion-icon>
      </ion-avatar>
      <ion-label>
        <h2>{{ equipo.nombre }}</h2>
        <p>{{ equipo.numJugadores }} jugadores</p>
      </ion-label>
    </ion-item>
  </ion-list>

  <ion-fab vertical="bottom" horizontal="end" slot="fixed">
    <ion-fab-button routerLink="/tabs/equipos/nuevo">
      <ion-icon name="add"></ion-icon>
    </ion-fab-button>
  </ion-fab>
</ion-content>
```

### 5.5 Variables CSS Personalizadas

El proyecto mobile utiliza variables CSS con el prefijo `--compapptition-`:

```scss
:root {
  --compapptition-primary: #F2BB16;
  --compapptition-primary-dark: #D4A012;
  --compapptition-surface: #1E1E1E;
  --compapptition-surface-light: #2D2D2D;
  --compapptition-text-primary: #FFFFFF;
  --compapptition-text-secondary: #AAAAAA;
  --compapptition-border: #333333;
}
```

---

## 6. Libreria Compartida

### 6.1 Proposito

La libreria `@competiciones/shared` contiene codigo compartido entre las aplicaciones web y mobile:

- Modelos/Interfaces TypeScript
- Servicios base abstractos
- Guards de navegacion
- Interceptors HTTP
- Utilidades comunes

### 6.2 Estructura

```
competiciones-shared/src/lib/
├── guards/
│   ├── auth.guard.ts
│   └── guest.guard.ts
├── interceptors/
│   ├── auth.interceptor.ts
│   └── error.interceptor.ts
├── models/
│   ├── competicion.model.ts
│   ├── equipo.model.ts
│   ├── evento.model.ts
│   ├── jugador.model.ts
│   ├── page.model.ts
│   └── user.model.ts
├── services/
│   ├── base-auth.service.ts
│   ├── base-competicion.service.ts
│   ├── base-equipo.service.ts
│   └── base-jugador.service.ts
└── utils/
    ├── date.utils.ts
    └── estado.utils.ts
```

### 6.3 Modelos Principales

```typescript
// equipo.model.ts
export interface Equipo {
  id: number;
  nombre: string;
  descripcion?: string;
  escudoUrl?: string;
  tipo: TipoEquipo;
  fechaCreacion: string;
  numJugadores: number;
  jugadores?: JugadorSimple[];
}

export enum TipoEquipo {
  GESTIONADO = 'GESTIONADO',
  ESTANDAR = 'ESTANDAR'
}

export interface EquipoCreateRequest {
  nombre: string;
  descripcion?: string;
  escudoUrl?: string;
  tipo?: TipoEquipo;
}

export interface EquipoUpdateRequest {
  nombre?: string;
  descripcion?: string;
  escudoUrl?: string;
}
```

---

## 7. Base de Datos

### 7.1 Diagrama ER (Simplificado)

```
┌─────────────┐     ┌─────────────────┐     ┌─────────────┐
│   Usuario   │────<│UsuarioRolComp. │>────│ Competicion │
└─────────────┘     └─────────────────┘     └─────────────┘
       │                                           │
       │                                           │
       ▼                                           ▼
┌─────────────┐     ┌─────────────────┐     ┌─────────────┐
│   Jugador   │────<│  EquipoJugador  │>────│   Equipo    │
└─────────────┘     └─────────────────┘     └─────────────┘
                                                   │
                                                   │
                                                   ▼
                    ┌─────────────────┐     ┌─────────────┐
                    │  EventoEquipo   │>────│   Evento    │
                    └─────────────────┘     └─────────────┘
```

### 7.2 Tablas Principales

| Tabla | Descripcion |
|-------|-------------|
| `usuarios` | Usuarios del sistema |
| `roles` | Roles disponibles (ADMIN, USER) |
| `deportes` | Deportes disponibles |
| `tipos_estadistica` | Tipos de estadisticas por deporte |
| `competiciones` | Competiciones/torneos |
| `configuracion_competicion` | Configuracion de cada competicion |
| `equipos` | Equipos |
| `jugadores` | Jugadores |
| `equipo_jugador` | Relacion equipo-jugador |
| `competicion_equipo` | Equipos inscritos en competiciones |
| `eventos` | Partidos/eventos |
| `evento_equipo` | Equipos en cada evento (local/visitante) |
| `clasificacion` | Tabla de clasificacion |
| `estadistica_jugador_evento` | Estadisticas de jugadores en eventos |

### 7.3 Scripts de Base de Datos

**Ubicacion**: `database/scripts/`

- `001_schema.sql` - Creacion de tablas
- `002_seed_data.sql` - Datos iniciales (deportes, roles, etc.)

---

## 8. Seguridad y Autenticacion

### 8.1 Flujo de Autenticacion

```
┌──────────┐         ┌──────────┐         ┌──────────┐
│  Cliente │         │  Backend │         │   BD     │
└────┬─────┘         └────┬─────┘         └────┬─────┘
     │                    │                    │
     │  POST /auth/login  │                    │
     │  {email, password} │                    │
     │───────────────────>│                    │
     │                    │  Buscar usuario    │
     │                    │───────────────────>│
     │                    │<───────────────────│
     │                    │                    │
     │                    │  Validar BCrypt    │
     │                    │                    │
     │  {accessToken,     │                    │
     │   refreshToken}    │                    │
     │<───────────────────│                    │
     │                    │                    │
     │  GET /api/equipos  │                    │
     │  Authorization:    │                    │
     │  Bearer {token}    │                    │
     │───────────────────>│                    │
     │                    │  Validar JWT       │
     │                    │  Extraer usuario   │
     │                    │───────────────────>│
     │  {equipos}         │<───────────────────│
     │<───────────────────│                    │
```

### 8.2 Configuracion JWT

```java
@Configuration
public class JwtService {
    private final String secret;
    private final long accessTokenExpiration = 900000;  // 15 min
    private final long refreshTokenExpiration = 604800000;  // 7 dias

    public String generateAccessToken(UserDetails userDetails) {
        return Jwts.builder()
            .subject(userDetails.getUsername())
            .issuedAt(new Date())
            .expiration(new Date(System.currentTimeMillis() + accessTokenExpiration))
            .signWith(getSigningKey(), Jwts.SIG.HS512)
            .compact();
    }
}
```

### 8.3 Configuracion CORS

```java
@Configuration
public class SecurityConfig {
    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration configuration = new CorsConfiguration();
        configuration.setAllowedOrigins(Arrays.asList(
            "http://localhost:4200",  // Angular dev
            "http://localhost:8100"   // Ionic dev
        ));
        configuration.setAllowedMethods(Arrays.asList("GET", "POST", "PUT", "DELETE", "OPTIONS"));
        configuration.setAllowedHeaders(Arrays.asList("*"));
        configuration.setAllowCredentials(true);
        return new UrlBasedCorsConfigurationSource();
    }
}
```

### 8.4 Endpoints Publicos vs Protegidos

| Tipo | Endpoints |
|------|-----------|
| **Publicos** | `/auth/**`, `/v3/api-docs/**`, `/swagger-ui/**` |
| **Lectura publica** | `GET /competiciones/publicas/**`, `GET /deportes/**` |
| **Protegidos** | Todos los demas (requieren JWT valido) |

---

## 9. Despliegue

### 9.1 Requisitos

- **Java**: 17+
- **Node.js**: 18+
- **MySQL**: 8.x
- **Maven**: 3.8+

### 9.2 Variables de Entorno

```bash
# Backend
DB_HOST=localhost
DB_PORT=3306
DB_NAME=competiciones_db
DB_USERNAME=root
DB_PASSWORD=root
JWT_SECRET=tu-clave-secreta-muy-larga-y-segura

# Frontend
API_URL=http://localhost:8080/api
```

### 9.3 Docker Compose

```yaml
version: '3.8'
services:
  db:
    image: mysql:8.0
    environment:
      MYSQL_DATABASE: competiciones_db
      MYSQL_ROOT_PASSWORD: root
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

  backend:
    build:
      context: .
      dockerfile: docker/Dockerfile.backend
    ports:
      - "8080:8080"
    depends_on:
      - db
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - DB_HOST=db

  frontend:
    build:
      context: .
      dockerfile: docker/Dockerfile.frontend
    ports:
      - "80:80"
    depends_on:
      - backend

volumes:
  mysql_data:
```

### 9.4 Comandos de Construccion

```bash
# Backend
cd backend/competiciones-api
mvn clean package -DskipTests
java -jar target/competiciones-api-0.0.1-SNAPSHOT.jar

# Frontend Web
cd frontend/competiciones-web
npm install
npm run build

# Frontend Mobile
cd frontend/competiciones-mobile
npm install
ionic build
npx cap sync android
```

---

## 10. API Reference

### 10.1 Autenticacion

#### POST /auth/registro
Registra un nuevo usuario.

**Request Body:**
```json
{
  "username": "usuario1",
  "email": "usuario@email.com",
  "password": "password123",
  "nombre": "Juan",
  "apellidos": "Garcia"
}
```

**Response:** `201 Created`
```json
{
  "accessToken": "eyJhbGciOiJIUzUxMiJ9...",
  "refreshToken": "eyJhbGciOiJIUzUxMiJ9...",
  "user": {
    "id": 1,
    "username": "usuario1",
    "email": "usuario@email.com"
  }
}
```

#### POST /auth/login
Inicia sesion.

**Request Body:**
```json
{
  "email": "usuario@email.com",
  "password": "password123"
}
```

### 10.2 Competiciones

#### GET /competiciones/publicas
Lista competiciones publicas activas (paginado).

**Query Params:** `page`, `size`

**Response:**
```json
{
  "content": [
    {
      "id": 1,
      "nombre": "Liga Amateur 2024",
      "estado": "ACTIVA",
      "deporteNombre": "Futbol",
      "numEquipos": 8
    }
  ],
  "totalElements": 15,
  "totalPages": 2
}
```

#### POST /competiciones
Crea una nueva competicion.

**Request Body:**
```json
{
  "nombre": "Mi Liga",
  "descripcion": "Liga amateur",
  "deporteId": 1,
  "fechaInicio": "2024-03-01",
  "fechaFin": "2024-06-30",
  "publica": true,
  "configuracion": {
    "formato": "LIGA",
    "puntosVictoria": 3,
    "puntosEmpate": 1,
    "puntosDerrota": 0
  }
}
```

### 10.3 Equipos

#### GET /equipos
Lista todos los equipos.

**Response:**
```json
[
  {
    "id": 1,
    "nombre": "Real Madrid CF",
    "tipo": "GESTIONADO",
    "numJugadores": 25
  }
]
```

#### POST /equipos/{id}/jugadores/{jugadorId}
Agrega un jugador al equipo.

**Query Params:** `dorsal` (opcional)

### 10.4 Eventos

#### POST /competiciones/{id}/eventos/{eventoId}/resultado
Registra el resultado de un evento.

**Request Body:**
```json
{
  "resultadoLocal": 2,
  "resultadoVisitante": 1
}
```

---

## Anexos

### A. Codigos de Error HTTP

| Codigo | Significado |
|--------|-------------|
| 200 | OK |
| 201 | Created |
| 400 | Bad Request - Datos invalidos |
| 401 | Unauthorized - Token invalido o expirado |
| 403 | Forbidden - Sin permisos |
| 404 | Not Found - Recurso no encontrado |
| 409 | Conflict - Duplicado |
| 500 | Internal Server Error |

### B. Estados de Competicion

| Estado | Descripcion |
|--------|-------------|
| `BORRADOR` | Competicion en preparacion, editable |
| `ACTIVA` | Competicion en curso |
| `FINALIZADA` | Competicion terminada |
| `CANCELADA` | Competicion cancelada |

### C. Formatos de Competicion

| Formato | Descripcion |
|---------|-------------|
| `EVENTO_UNICO` | Partido unico |
| `LIGA` | Todos contra todos (una vuelta) |
| `LIGA_IDA_VUELTA` | Todos contra todos (ida y vuelta) |
| `PLAYOFF` | Eliminatoria directa |
| `LIGA_PLAYOFF` | Liga + fase eliminatoria |
| `GRUPOS_PLAYOFF` | Fase de grupos + eliminatoria |
