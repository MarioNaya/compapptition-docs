# Arquitectura Angular — Decisiones de Diseño

> Notas de referencia para el proyecto **Compapptition** y desarrollo profesional en Angular.

---

## 1. ¿Componentes enrutados desde el main o pages completas con Router?

### Opción A — Cambio manual de componentes desde AppComponent

```html
<app-home *ngIf="currentView === 'home'"></app-home>
<app-dashboard *ngIf="currentView === 'dashboard'"></app-dashboard>
```

| ✅ Ventajas | ❌ Problemas |
|---|---|
| Simplicidad inicial | Sin URLs reales (mal para UX) |
| Menos configuración | No se pueden compartir enlaces |
| Útil para apps pequeñas | No escala |
| | Sin lazy loading |
| | Difícil de testear |

> ⚠️ Solo válido para prototipos o apps muy simples.

---

### Opción B — Navegación con Angular Router ✅ Recomendado

```typescript
const routes: Routes = [
  { path: '', component: HomeComponent },
  { path: 'dashboard', component: DashboardComponent }
];
```

```html
<router-outlet></router-outlet>
```

**Ventajas clave:**

- 🌍 **URLs reales** — `/dashboard`, `/login`, navegación web estándar y compartible.
- ⚡ **Lazy loading** — se carga solo lo necesario, mejor rendimiento.
- 🧩 **Separación de responsabilidades** — cada página es independiente.
- 🔐 **Guards y resolvers** — autenticación (`canActivate`), precarga de datos (`resolve`).
- 🧪 **Testabilidad** — cada página aislada y testeable por separado.

---

### Conclusión sobre routing

> **No uses AppComponent como controlador de vistas.**
> **Usa el Router como sistema de navegación principal** y componentes internos para construir cada página.

---

## 2. Arquitectura real en proyectos profesionales

No es una cosa u otra. Es una **combinación de capas**:

```
App
 ├── Layout (header, sidebar)
 └── RouterOutlet
      ├── HomePage
      ├── DashboardPage
      │     ├── StatsComponent
      │     ├── ChartComponent
      │     └── TableComponent
      └── ProfilePage
```

- **Router** → cambia páginas.
- **Componentes** → construyen la UI dentro de cada página.

El cambio manual de componentes (`*ngIf`) sigue siendo válido **dentro de una página** para microinteracciones (tabs, modales, etc.):

```html
<!-- Dentro de una page — esto está bien -->
<app-tab1 *ngIf="tab === 1"></app-tab1>
<app-tab2 *ngIf="tab === 2"></app-tab2>
```

---

## 3. Estructura de carpetas recomendada para un proyecto profesional

```
/src/app
  /core          → servicios singleton, guards, interceptors
  /shared        → componentes, pipes y directivas reutilizables
  /features
    /auth
    /competitions
    /dashboard
```

---

## 4. Pages sin componentes propios — ¿Está bien?

### Situación actual (típica en fases iniciales)

- Pages + routing ✅
- Uso directo de Angular Material / DaisyUI ✅
- Pocos o ningún componente propio ⚠️

Las pages están actuando como contenedor + lógica + UI concreta a la vez. Funciona, pero **mezcla responsabilidades**.

### ¿Cuándo es un problema?

- Se repiten estructuras (listas, cards, formularios…).
- Las pages crecen demasiado.
- Quieres cambiar de librería UI.
- Quieres testear partes concretas.

---

## 5. Abstracción sobre librerías UI — el salto a nivel profesional

Los proyectos profesionales no reinventan botones, pero sí **crean componentes propios encima de las librerías UI**.

### Sin abstracción (nivel actual)

```html
<!-- Repetido en cada page -->
<button mat-raised-button color="primary">
  Crear competición
</button>
```

### Con abstracción (nivel profesional)

```html
<!-- En la page -->
<app-primary-button (click)="crear()">
  Crear competición
</app-primary-button>
```

```html
<!-- Dentro de app-primary-button -->
<button mat-raised-button color="primary">
  <ng-content></ng-content>
</button>
```

### ¿Por qué merece la pena?

| Beneficio | Descripción |
|---|---|
| 🔁 Reutilización | Cambias el estilo en un sitio y cambia en toda la app |
| 🔄 Independencia de librerías | Hoy Material, mañana otra — solo cambias el wrapper |
| 🧼 Pages más limpias | Menos HTML ruidoso, más semántica de dominio |
| 🧪 Testabilidad | Testeas `<app-competition-list>`, no toda la page |

---

## 6. Regla de oro — cuándo extraer un componente

```
🟢 Extrae componente cuando:
   - Se repite en más de un sitio
   - Tiene lógica propia
   - Tiene entidad conceptual (card, list, form…)

🔴 No extraigas cuando:
   - Es tan genérico que no aporta semántica (app-div-con-padding)
   - Solo lo usas una vez y no va a crecer
```

---

## 7. Componentes a extraer en Compapptition (ejemplos concretos)

| Componente | Ubicación sugerida |
|---|---|
| `competition-card` | `/features/competitions/components` |
| `competition-list` | `/features/competitions/components` |
| `competition-form` | `/features/competitions/components` |
| `confirm-dialog` | `/shared/components` |
| `page-header` | `/shared/components` |

---

## 8. Resumen ejecutivo

| Nivel | Qué tienes | Qué te falta |
|---|---|---|
| ✅ Correcto | Routing + pages | — |
| ✅ Correcto | Uso de librería UI | — |
| ⚠️ Mejorable | Pocas abstracciones propias | Componentes de dominio |
| ⚠️ Mejorable | Pages con demasiada responsabilidad | Extraer listas, cards, formularios |

> **Lo que haces no está mal, es nivel intermedio.**
> Para subir a nivel profesional: crea componentes con significado de dominio y no dejes que las pages crezcan sin control.
