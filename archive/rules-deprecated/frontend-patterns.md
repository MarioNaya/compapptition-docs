---
paths:
  - "frontend/**/*.ts"
  - "frontend/**/*.html"
  - "frontend/**/*.scss"
---

# Patrones Frontend — Angular 19 / Ionic 8 (Proyecto Guía)

## competiciones-web (Angular 19 — standalone + signals)

### Estructura de archivos — OBLIGATORIO

Cada componente/página usa **3 archivos separados** (nunca template/styles inline):

```
features/xxx/
├── xxx.page.ts          # Página (container): carga datos, gestiona estado
├── xxx.page.html        # Template HTML
├── xxx.page.scss        # Estilos específicos del componente
└── services/
    ├── xxx-api.service.ts      # HTTP calls (todos los dominios)
    └── xxx-state.service.ts    # Estado reactivo (solo dominios complejos)
```

```
shared/components/yyy/
├── yyy.component.ts     # Componente presentacional: @Input/@Output
├── yyy.component.html
└── yyy.component.scss
```

**Naming:** las páginas (ligadas a una ruta) siempre usan sufijo `.page.ts`. Los componentes
presentacionales reutilizables siempre usan `.component.ts`. Los ficheros existentes que sean
páginas deben renombrarse al portarlos (`lista-competiciones.component.ts` → `lista-competiciones.page.ts`).

---

### Pages vs Components

| | Page (`.page.ts`) | Component (`.component.ts`) |
|---|---|---|
| **Responsabilidad** | Container: carga datos, gestiona estado, orquesta | Presentacional: recibe datos, emite eventos |
| **Estado** | Tiene signals propios o inyecta State service | Sin estado propio (o mínimo local) |
| **API calls** | Sí (vía ApiService/StateService) | No (recibe datos por @Input) |
| **Router** | Sí (lee params, navega) | No |
| **Reutilizable** | No (ligado a una ruta) | Sí (shared/components/) |
| **Ejemplo** | `lista-competiciones.page.ts` | `evento-card.component.ts` |

---

### Carga de datos — `toSignal()` vs `takeUntilDestroyed()`

**Regla:** usar siempre `toSignal()` salvo que haya un motivo concreto para no hacerlo.

#### `toSignal()` — patrón primario (cargas simples)

Para cualquier observable HTTP que no dependa de parámetros dinámicos de ruta:

```typescript
import { toSignal } from '@angular/core/rxjs-interop';

@Component({ ... })
export class ListaDeportesPage {
  private api = inject(DeporteApiService);

  // ✅ Sin ngOnInit, sin subscribe, sin cleanup manual
  deportes = toSignal(this.api.getAll(), { initialValue: [] });
}
```

`toSignal()` gestiona el unsubscribe automáticamente cuando el componente se destruye.

#### `takeUntilDestroyed()` — para casos con parámetros dinámicos o side effects

Cuando la carga depende de route params o hay que encadenar operadores RxJS:

```typescript
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

@Component({ ... })
export class DetalleCompeticionPage implements OnInit {
  private route = inject(ActivatedRoute);
  private stateService = inject(CompeticionStateService);
  private destroyRef = inject(DestroyRef);

  ngOnInit() {
    this.route.params.pipe(
      takeUntilDestroyed(this.destroyRef)
    ).subscribe(params => {
      this.stateService.load(+params['id']);
    });
  }
}
```

**Nunca usar `.subscribe()` sin `takeUntilDestroyed()` o `toSignal()`** — es un memory leak.

---

### Servicios — API service vs State service

**Dominios simples** (CRUD básico, sin estado cross-component): solo `XxxApiService`

```typescript
// features/deportes/services/deporte-api.service.ts
@Injectable({ providedIn: 'root' })
export class DeporteApiService {
  private http = inject(HttpClient);
  private apiUrl = `${environment.apiUrl}/deportes`;

  getAll() { return this.http.get<DeporteSimpleDTO[]>(this.apiUrl); }
  getById(id: number) { return this.http.get<DeporteDetalleDTO>(`${this.apiUrl}/${id}`); }
  create(req: CreateDeporteRequest) { return this.http.post<DeporteDetalleDTO>(this.apiUrl, req); }
  update(id: number, req: UpdateDeporteRequest) { return this.http.put<DeporteDetalleDTO>(`${this.apiUrl}/${id}`, req); }
  delete(id: number) { return this.http.delete<void>(`${this.apiUrl}/${id}`); }
}
```

**Dominios complejos** (estado compartido entre múltiples componentes, e.g. competición con tabs):
`XxxApiService` + `XxxStateService`

#### Scope y reset del State service

Los State services son `providedIn: 'root'` — **su estado persiste durante toda la sesión**.
Al cargar una nueva entidad siempre hay que limpiar el estado anterior primero, para evitar
que se muestren datos de la entidad previa mientras llega la nueva carga.

```typescript
// features/competiciones/services/competicion-state.service.ts
@Injectable({ providedIn: 'root' })
export class CompeticionStateService {
  private api = inject(CompeticionApiService);

  competicion = signal<CompeticionDetalleDTO | null>(null);
  loading = signal(false);
  error = signal<string | null>(null);

  /** Llamar SIEMPRE antes de load() al navegar a una nueva entidad */
  reset() {
    this.competicion.set(null);
    this.loading.set(false);
    this.error.set(null);
  }

  load(id: number) {
    this.loading.set(true);
    this.error.set(null);
    this.api.getById(id).subscribe({
      next: data => { this.competicion.set(data); this.loading.set(false); },
      error: err => { this.error.set(err.message); this.loading.set(false); }
    });
  }
}
```

La Page que usa un State service llama a `reset()` en `ngOnInit` antes de `load()`:

```typescript
ngOnInit() {
  this.stateService.reset();
  this.route.params.pipe(takeUntilDestroyed(this.destroyRef))
    .subscribe(params => this.stateService.load(+params['id']));
}
```

---

### Ubicación de servicios

| Tipo | Ubicación |
|---|---|
| Servicio de dominio (ligado a una feature) | `features/xxx/services/xxx-api.service.ts` |
| Servicio de estado de dominio | `features/xxx/services/xxx-state.service.ts` |
| Sub-dominio de una feature | `features/xxx/services/yyy-api.service.ts` |
| Servicio global (auth, cloudinary) | `core/services/xxx.service.ts` |

**Dominios con State service:** competiciones, equipos, auth

**Dominios solo ApiService** (simples o sub-dominios de competición):
- `features/deportes/services/deporte-api.service.ts`
- `features/competiciones/services/clasificacion-api.service.ts` ← sub-dominio de competición
- `features/competiciones/services/estadistica-api.service.ts` ← sub-dominio de competición
- `features/competiciones/services/calendario-api.service.ts` ← sub-dominio de competición
- `features/invitaciones/services/invitacion-api.service.ts`
- `features/admin/services/log-api.service.ts`
- `features/admin/services/tipo-estadistica-api.service.ts`
- `features/admin/services/usuario-api.service.ts`

---

### Componente — template de referencia

```typescript
// xxx.page.ts
@Component({
  selector: 'app-xxx',
  standalone: true,
  imports: [MatCardModule, MatButtonModule],
  templateUrl: './xxx.page.html',
  styleUrl: './xxx.page.scss'
})
export class XxxPage {
  private api = inject(XxxApiService);

  // Carga simple → toSignal
  items = toSignal(this.api.getAll(), { initialValue: [] });
}
```

```html
<!-- xxx.page.html -->
@if (!items().length) {
  <p class="empty-state">No hay elementos todavía.</p>
} @else {
  @for (item of items(); track item.id) {
    <mat-card>{{ item.nombre }}</mat-card>
  }
}
```

```scss
// xxx.page.scss — SOLO layout/posicionamiento específico de esta página
// Tokens de color y clases utilitarias van en styles.scss global
:host {
  display: block;
  padding: 24px;
}
```

---

### SCSS — Global vs Component

**`styles.scss` global** contiene:
- Tokens de color (`--compapptition-*`)
- Tipografía base
- Clases utilitarias reutilizables (`.section-title`, `.error-message`, `.empty-state`)
- Tema Angular Material (dark theme)

**Component/Page SCSS** contiene solo:
- Layout y posicionamiento específico
- Modificadores de Material que solo aplican aquí
- Variantes locales sin sentido globalizar

```scss
// ✅ En page/component SCSS
.hero-card { grid-column: 1 / -1; }

// ❌ No aquí — va en styles.scss global
.error-message { color: var(--compapptition-danger); }
```

### Routing
- Lazy loading: `loadComponent: () => import('./xxx.page').then(m => m.XxxPage)`
- Guards como funciones: `canActivate: [authGuard]`

---

## competiciones-mobile (Ionic 8 — NgModule-based)

### Patrón de archivos (OBLIGATORIO — no standalone)
```
pages/xxx/
├── xxx.page.ts
├── xxx.page.html
├── xxx.page.scss
└── xxx.module.ts
```

### Module
```typescript
@NgModule({
  imports: [CommonModule, FormsModule, IonicModule, RouterModule.forChild([{ path: '', component: XxxPage }])],
  declarations: [XxxPage]
})
export class XxxPageModule {}
```

### CSS Variables
**Prefijo:** `--compapptition-*` (doble 'p' — convención del proyecto)
```scss
--compapptition-primary: #...     // ✅
--compaptition-primary: #...      // ❌ falta una 'p'
```

---

## competiciones-shared

- Interfaces TypeScript para todos los DTOs del backend
- Nomenclatura: `XxxSimpleDTO`, `XxxDetalleDTO`, `CreateXxxRequest`, `UpdateXxxRequest`
- Enums: `Rol`, `EstadoInvitacion`, `FormatoCompeticion`, etc.
- Guards: funciones (Angular 15+ style), no clases
- Interceptors: funciones `HttpInterceptorFn`

---

## API Base

```typescript
export const environment = { apiUrl: 'http://localhost:8080' };

// En servicios:
private apiUrl = `${environment.apiUrl}/entidad`;
```

---

## Testing Angular (competiciones-web)

**Ejecutar:** `/run-tests frontend` o `npx ng test --watch=false --browsers=ChromeHeadless`

### Pipes — sin TestBed (más simple, mayor ROI)

```typescript
import { MiPipe } from './mi.pipe';
import { MiEnum } from '@core/models/mi-dominio';

describe('MiPipe', () => {
  let pipe: MiPipe;
  beforeEach(() => { pipe = new MiPipe(); });

  it('debería transformar VALOR → "Etiqueta"', () => {
    expect(pipe.transform(MiEnum.VALOR)).toBe('Etiqueta');
  });
  it('debería devolver "" para null', () => { expect(pipe.transform(null)).toBe(''); });
  it('debería devolver el valor original para string desconocido', () => {
    expect(pipe.transform('OTRO')).toBe('OTRO');
  });
});
```

### Guards — signals reales (NO spies para computed signals)

Los guards usan `computed()` signals de AuthService. Los mocks DEBEN usar signals reales:

```typescript
import { signal } from '@angular/core';

const isAuthSignal = signal(false);
const mockAuthService = {
  isAuthenticated: isAuthSignal,   // signal real, no spy
  currentUser: signal(null),
  getToken: jasmine.createSpy('getToken').and.returnValue(null),
  logout: jasmine.createSpy('logout')
};

// Para cambiar el valor en cada test:
isAuthSignal.set(true);

// Para invocar el guard:
const result = TestBed.runInInjectionContext(() => miGuard({} as any, {} as any));
```

### Interceptors — provideHttpClientTesting()

```typescript
providers: [
  provideHttpClient(withInterceptors([miInterceptor])),
  provideHttpClientTesting(),  // DEBE ir después de provideHttpClient()
  { provide: AuthService, useValue: mockAuthService }
]
```

**Nunca usar `HttpClientTestingModule`** — está deprecated. Usar `provideHttpClientTesting()`.

### Services con HTTP

```typescript
TestBed.configureTestingModule({
  providers: [
    MiService,
    provideHttpClient(),
    provideHttpClientTesting()
  ]
});
const service = TestBed.inject(MiService);
const httpMock = TestBed.inject(HttpTestingController);
// afterEach: httpMock.verify();
```
