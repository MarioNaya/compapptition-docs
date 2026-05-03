# 7. Estrategia de pruebas

> Cifras concretas (número de tests, cobertura) en [`STATUS.md`](../../STATUS.md). Aquí están **decisiones, herramientas y criterios** que las gobiernan.

## Pirámide en uso

```
        ┌────────────┐
        │  E2E (Playwright)  │  ← lentos, pocos, sobre stack real
        ├────────────────────┤
        │ Unit/component     │  ← rápidos, muchos, aislados
        │ (Karma + Jasmine)  │
        ├────────────────────┤
        │ Tests JUnit (back) │  ← rápidos, muchos, MockMvc + repo real con perfil test
        └────────────────────┘
```

## Backend — JUnit + MockMvc

Tres tipos:

1. **Unit puros** — servicios con dependencias mockeadas. Validan lógica de negocio aislada.
2. **Slice tests** — `@DataJpaTest` para repositorios, `@WebMvcTest` para controladores. Aceleran el feedback al testear sólo la capa relevante.
3. **Integration tests** — `@SpringBootTest` con perfil `test` y BD MySQL real (vía docker-compose para CI; H2/MySQL local para dev). Exclusivos para flujos que cruzan varias capas (login + refresh, registro completo, recuperar password).

Convenciones:

- Un test por método público de servicio en su versión positiva, más uno por cada rama de error.
- Asserts con AssertJ (`assertThat(…)`).
- Datos de prueba construidos con builders (`UsuarioTestBuilder`, `CompeticionTestBuilder`) para legibilidad.
- Sin mocks que mientan: si un servicio depende de otro real (Cloudinary, SMTP), se mockea ese; pero la BD es real cuando se prueba persistencia.

## Frontend — unit con Karma + Jasmine

Organizados en **tres tiers** según el plan de Sprint 6:

| Tier | Qué cubre | Cómo |
|---|---|---|
| **Tier 1 — stateful & utils** | Servicios de estado (`AuthService`, `NotificationService`), utilidades puras, computed signals con varias ramas. | Sin TestBed cuando es posible (puro JS). Para signals, `effect` dentro del test. |
| **Tier 2 — HTTP-thin services** | Servicios cuya responsabilidad es traducir llamadas a `HttpClient`. | `provideHttpClientTesting()` + `HttpTestingController`. Un test por método del servicio. |
| **Tier 3 — componentes con lógica** | Componentes que tienen *templating* significativo, computed signals propios o lógica de presentación. | `TestBed` mínimo, mocks de servicios, `fixture.componentInstance` para chequear signals. |

**Componentes presentacionales puros** (sólo `input()` y `output()`) **no se testean unitariamente**: su correctitud se valida en los componentes/páginas que los consumen y en los tests E2E. Testear botones individuales infla el contador sin aportar valor.

### Coverage threshold bloqueante

`karma.conf.js` declara umbrales mínimos por dimensión (statements / branches / functions / lines). Por debajo de esos valores, `npm test` falla. Esto hace imposible reducir cobertura silenciosamente al añadir código nuevo.

```javascript
// karma.conf.js (extracto)
coverageReporter: {
  check: {
    global: {
      statements: 80,
      branches: 60,
      functions: 78,
      lines: 80,
    },
  },
}
```

Los valores reales actuales se publican en [`STATUS.md`](../../STATUS.md) y siempre quedan **por encima** del threshold para tener margen.

## Frontend — E2E con Playwright

### Stack

```
docker-compose.test.yml  ─ MySQL (3307) + Mailpit (1025/8025)
spring profile=test       ─ TestOnlyController activo (@Profile("test") + check de propiedad)
playwright.config.ts      ─ webServer = ng serve, locale es-ES, retries 1 en CI
e2e/fixtures/test.ts      ─ helpers `mailpit` y `api`
e2e/flows/*.spec.ts       ─ flujos completos
```

### Diez flujos cubiertos en 0.0.1

| # | Flujo |
|---|---|
| 01 | Registro + login |
| 02 | Recuperar password (vía Mailpit) |
| 03 | Crear competición |
| 04 | Invitar a equipo + aceptar |
| 05 | Inscribir equipo + ver calendario *(skipped, requiere helpers de seed)* |
| 06 | Cargar resultado + clasificación *(skipped, requiere helpers de seed)* |
| 07 | Mensajería 1-a-1 *(skipped, requiere helpers de seed)* |
| 08 | Ticket de soporte (alta + cambio estado + email) |
| 09 | Invitación con tres roles distintos |
| 10 | Vinculación user→jugador |

Los tres `skipped` están explícitos en el código (`test.skip(…)`) con comentario de bloqueo (necesitan helpers de seed que se entregan en 0.0.2). El número de tests E2E ejecutables vs skipped vive en [`STATUS.md`](../../STATUS.md).

### Por qué sin mocks de aplicación

Las decisiones consciente y razonadas:

- **Sí**, mockear navegador, sistema y red sería más rápido.
- **Pero** un test E2E que mockea el backend ya no es E2E: es otro test unit del frontend.
- El valor del E2E está en validar el **contrato real** entre cliente y servidor, incluyendo serialización JSON, validaciones cruzadas, autorización, estado en BD y notificaciones por email.
- Por eso los tests usan MySQL real (en compose, aislada de dev) y Mailpit como SMTP real.

### `TestOnlyController`

Endpoint privado activo sólo con `@Profile("test")` **y** propiedad `app.test-mode.enabled=true`. Doble defensa: no basta con activar el perfil por error.

```
POST /test-only/reset    → vacía y re-siembra la BD para el siguiente test.
POST /test-only/seed/{nombre} → siembra escenarios estándar.
```

Si en producción alguien pretendiera invocarlo, devolvería 404 (el bean ni siquiera existe).

## Pre-commit y CI

- **Pre-commit recomendado** (gitleaks/trufflehog) sobre el repo de código antes de abrir PR.
- **CI** ejecuta `mvn test` (backend) y `npm run test:ci` (frontend unit con coverage check).
- E2E se lanza en una *job* aparte porque levanta docker compose y tarda más; ejecutado al menos en cada release y bajo demanda.

## Cuándo escribir un test

| Cambio | Test que toca añadir |
|---|---|
| Nuevo método en servicio | Unit del servicio + integration si cruza capas. |
| Nuevo endpoint | Test de controlador (slice) + actualización colección Postman. |
| Nuevo computed signal o util | Unit Tier 1. |
| Nuevo servicio HTTP-thin | Unit Tier 2 con `provideHttpClientTesting()`. |
| Nuevo flujo de usuario | Spec Playwright si es trazable end-to-end. |
| Hot fix con riesgo de regresión | Test que reproduzca el bug antes de arreglarlo. |

## Lo que **no** se testea (por decisión)

- Setters/getters generados.
- DTOs sin lógica.
- Componentes presentacionales puros (cubiertos por el padre y por E2E).
- Frameworks: Spring, Angular, MapStruct ya están testeados aguas arriba.
- "Mock de Cloudinary" en E2E — el único test que toca imágenes mockea la respuesta de Cloudinary porque firmar uploads en compose añadiría secretos al CI sin valor.
