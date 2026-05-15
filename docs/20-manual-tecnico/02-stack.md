# 2. Stack técnico (detalle)

> Vista panorámica corta en [`../00-overview/03-stack.md`](../00-overview/03-stack.md). Aquí entra el detalle: qué se usa, en qué versión y por qué.

## Backend — Spring Boot 4 + Java 21

| Componente | Lib | Notas |
|---|---|---|
| Framework | Spring Boot 4.0.2 | Autoconfig, dev-tools, actuator. |
| Web | Spring MVC | Controlador clásico, no WebFlux (no se necesita). |
| Persistencia | Spring Data JPA + Hibernate | `derive` para queries simples, `@Query` para uniones JOIN FETCH. |
| BD | MySQL 8 | UTC en backend, `Europe/Madrid` para presentación cliente. |
| Validación | Bean Validation (Jakarta) | `@NotNull`, `@Email`, `@Size`, `@Pattern`. |
| Seguridad | Spring Security | Filter chain custom, JWT propio (no OAuth). |
| Auth tokens | JJWT 0.12.6 | Firma HS256 con `JWT_SECRET`. |
| Mapeo | MapStruct 1.6.3 | Compile-time, `componentModel = "spring"`. |
| Rate limit | Bucket4j 8.x | Token bucket en memoria por IP/usuario. |
| Email | Spring Mail (SMTP) | Plantillas HTML inline, sin Thymeleaf adicional. |
| Cloud images | Cloudinary SDK | Sólo para firmar uploads, los bytes nunca pasan por backend. |
| Tests | JUnit 5 + MockMvc | Spring Test, TestEntityManager para repos. |
| Docs | maven-javadoc-plugin 3.10.1 | Pages publicado en GitHub Pages del repo de código. |

### Configuración por perfil

```yaml
# application.yml (default = dev)
spring.jpa.hibernate.ddl-auto: update
spring.datasource.url: jdbc:mysql://localhost:3306/compapptition_dev
logging.level.com.compapptition: DEBUG
cors.allowed-origins: http://localhost:4200
```

```yaml
# application-prod.yml
spring.jpa.hibernate.ddl-auto: validate     # nunca toca el esquema
spring.datasource.url: ${DB_URL}            # requerido o fail-fast
cors.allowed-origins: https://compapptition.com
server.servlet.session.cookie.secure: true
logging.level.com.compapptition: WARN
```

```yaml
# application-test.yml (E2E)
spring.jpa.hibernate.ddl-auto: create-drop
spring.datasource.url: jdbc:mysql://localhost:3307/compapptition_e2e
app.test-mode.enabled: true                 # habilita TestOnlyController
spring.mail.host: localhost                 # Mailpit
spring.mail.port: 1025
```

## Frontend — Angular 21 zoneless

| Componente | Lib | Notas |
|---|---|---|
| Lenguaje | TypeScript 5.9 | `strict: true`, `noImplicitOverride`, `noUncheckedIndexedAccess`. |
| Framework | Angular 21.2 | Standalone components, signals, zoneless desde bootstrap. |
| Build | Angular CLI / @angular/build (esbuild) | Builder oficial. |
| Styles | Tailwind 4.2 | Sin SCSS personalizado; `@layer` para utilities propias. |
| Estado | Signals + RxJS | RxJS solo para HTTP y SSE; UI reactiva con signals. |
| Forms | Reactive forms | `FormBuilder` + validators. |
| HTTP | `HttpClient` | Interceptores en orden auth → refresh → error. |
| i18n | `LOCALE_ID = 'es'` registrado en bootstrap | Date pipes, currency, números en español. |
| Date utils | `date-fns` + `date-fns/locale/es` | No moment. |
| Tests unit | Karma + Jasmine | `ng test`, threshold bloqueante. |
| Tests E2E | Playwright | `@playwright/test`. |
| Doc auto | @compodoc/compodoc | `npm run compodoc:serve`. |

### Bootstrap y zoneless

```typescript
// main.ts
bootstrapApplication(AppComponent, {
  providers: [
    provideZonelessChangeDetection(),
    provideRouter(routes, withViewTransitions()),
    provideHttpClient(withInterceptorsFromDi()),
    { provide: LOCALE_ID, useValue: 'es' },
    { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true },
    { provide: HTTP_INTERCEPTORS, useClass: RefreshInterceptor, multi: true },
    { provide: HTTP_INTERCEPTORS, useClass: ErrorInterceptor, multi: true },
  ],
});
```

Sin `provideZoneChangeDetection()`. El componente se actualiza solo cuando cambia un signal o una promesa observada con `toSignal()`.

## Infraestructura local

| Servicio | Cómo se levanta | Notas |
|---|---|---|
| Backend dev | `mvn spring-boot:run` | Lee `.env` del repo. |
| Frontend dev | `npm run start` (= `ng serve --port 4200`) | Proxy a backend via `proxy.conf.json`. |
| Stack E2E | `docker compose -f docker-compose.test.yml up -d` | MySQL `localhost:3307` + Mailpit `localhost:1025`/`localhost:8025`. |
| Mailpit UI | `http://localhost:8025` | Inspeccionar emails generados durante tests. |

## Gestión de dependencias

- Backend: Maven, `pom.xml` declara la versión exacta. Dependabot habilitado en el repo de código.
- Frontend: npm, `package-lock.json` committeado. Renovate o Dependabot recomendados en 0.0.2.

## Lo que **no** hay (deliberado)

- **Lombok**: Java 21 + `record` + IDE-friendly basta. Evita "magia" extra y problemas con `mvn javadoc:javadoc`.
- **OpenAPI / springdoc**: el contrato cliente-servidor se valida con tests JUnit + tests E2E reales y tipos TypeScript. Añadir OpenAPI implicaría mantener anotaciones extra sin valor inmediato. Reconsiderable en 0.0.2.
- **Cypress**: Playwright cubre lo necesario con mejor DX y soporte de paralelismo.
- **Material / PrimeNG**: design system propio sobre Tailwind (tokens en `docs/70-diagramas/tokens-referencia.md`).
- **NgRx / Akita**: signals son suficientes para el tamaño del estado de cliente.

## Reglas que se aplican siempre

1. **Una versión, una fuente** — la versión de Angular y Spring se actualiza en `pom.xml` / `package.json`; cualquier doc se referencia a esos.
2. **No introducir dependencias sin discutirlo** — auditoría manual de cada nueva lib (huella del bundle, mantenimiento, alternativas).
3. **Nada de polyfills indeterminados** — el target ECMAScript del proyecto es el por defecto del Angular CLI; si una lib requiere un polyfill, se evalúa en lugar de añadirlo.
