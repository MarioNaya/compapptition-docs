# 3. Stack tecnológico

Catálogo completo de tecnologías y herramientas. Si buscas **por qué** está cada cosa, mira la tabla; si buscas **versiones concretas**, baja a *Inventario detallado*.

## Resumen ejecutivo

| Capa | Tecnología | Por qué |
|---|---|---|
| Lenguaje backend | **Java 21** | LTS, *records*, *pattern matching*, estabilidad. |
| Framework backend | **Spring Boot 4.0.2** | Madurez, ecosistema (Security, Data JPA, Validation), arranque rápido en hosting compartido. |
| ORM | **Hibernate / JPA** | Esquema versionable, migración futura a otro motor si hace falta. |
| Mapper | **MapStruct 1.6.3** | Traducción Entity↔DTO en compile-time, sin reflection en hot path. |
| Auth | **JJWT 0.12.6** | API limpia, soporte HS256, lib estándar Java. |
| Rate limit | **Bucket4j** | Modelo *token bucket* puro Java, sin Redis adicional. |
| BD | **MySQL 8** | Hosting compartido lo provee, soporte amplio, conocido. |
| Lenguaje frontend | **TypeScript 5.9** | Tipado fuerte ahorra clases enteras de bug en runtime. |
| Framework frontend | **Angular 21.2** | Standalone + signals + zoneless ya estables, ecosistema grande, tipado integral. |
| Estilos | **Tailwind 4.2** | *Utility-first*, sin SCSS personalizado, *purge* automático. |
| Estado | **Signals** | Reactividad de grano fino, sin RxJS para todo. |
| HTTP | **HttpClient (RxJS)** | Interceptores, cancelación, manejo de 401 con *single-flight*. |
| Testing back | **JUnit 5 + MockMvc** | Estándar Spring, *slice tests* y *integration tests* claros. |
| Testing front unit | **Karma + Jasmine** | Por defecto en Angular CLI, *coverage* con `karma-coverage`. |
| Testing front E2E | **Playwright** | Multi-navegador, control fino, paralelismo, mejor DX que Cypress. |
| Email tests | **Mailpit** (Docker) | Captura SMTP local, UI web para inspección. |
| Imágenes | **Cloudinary** (signed upload) | CDN incluido, sin proxy de bytes por el backend. |
| Email transaccional | **SMTP del hosting** | Cuenta operativa `no-reply@compapptition.com`, cuenta legal `contacto@marionaya.com`. |
| Build front | **Angular CLI / esbuild** | Estándar, *tree-shaking*, no se sale del runner oficial. |
| Build back | **Maven** | Estándar Spring, plugins de javadoc y test conocidos. |
| Doc auto back | **maven-javadoc-plugin 3.10.1** | Javadoc HTML servido en GitHub Pages. |
| Doc auto front | **@compodoc/compodoc** | Equivalente a Javadoc para Angular, navegable. |

## Inventario detallado por capa

### Backend (`compapptition/api`)

```
java               21
spring-boot        4.0.2
spring-security    integrado
spring-data-jpa    integrado
spring-validation  integrado
mapstruct          1.6.3
jjwt-api/impl/jackson  0.12.6
bucket4j-core      8.x
mysql-connector-j  8.x
maven-javadoc-plugin   3.10.1
```

Configuración por perfil:

- `default` (dev) — `ddl-auto=update`, CORS abierto a `localhost`, logging verboso.
- `prod` — `ddl-auto=validate`, CORS *fail-fast* contra el dominio público, headers de seguridad, logging WARN.
- `test` — `ddl-auto=create-drop`, conecta a MySQL del compose de tests, expone `TestOnlyController` con endpoints de reset.

### Frontend web (`compapptition/front-web`)

```
typescript         5.9
angular            21.2 (standalone, signals, zoneless)
@angular/cli       21.x
tailwind           4.2
rxjs               7.x
signals            integrados en Angular
karma              6.x
jasmine            5.x
karma-coverage     2.x  (threshold bloqueante)
playwright         1.4x
@compodoc/compodoc 1.x
```

Configuración Angular:

- `LOCALE_ID = 'es'` registrado en bootstrap.
- `DateFnsModule` con `localeEs`.
- `provideHttpClient(withInterceptorsFromDi())` y los interceptores en orden: `auth`, `refresh`, `error`.
- *Builder* nativo `@angular/build` con esbuild.

### Stack de tests E2E (sólo en CI / dev)

```
docker-compose.test.yml:
  mysql:8           puerto 3307, DB `compapptition_e2e`
  mailpit           SMTP 1025, web UI 8025
```

Backend levanta con perfil `test`; frontend con `npm run e2e`. Mailpit captura emails y los expone vía API REST que las fixtures de Playwright consumen.

### Servicios externos

| Servicio | Uso | Notas |
|---|---|---|
| **Cloudinary** | Imágenes (signed upload) | `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` en `.env` del backend. |
| **SMTP del hosting** | Email transaccional + contactos legales | Dos cuentas: `no-reply@compapptition.com` (operativa, recuperar password, notif soporte) y `contacto@marionaya.com` (legal/RGPD/ARCO). |
| **GitHub Pages** | Javadoc + Compodoc auto-generados por release | Workflow en cada repo de código. |

## Lo que **no** está en el stack (deliberadamente)

- **Redis** o cache externa: no hace falta para el tamaño de 0.0.1; el rate limit con Bucket4j en memoria es suficiente.
- **Kafka / RabbitMQ**: las notificaciones tiempo real se resuelven con SSE en proceso.
- **Docker en producción**: hosting compartido sin Docker, despliegue como JAR + servicio del panel.
- **Microservicios**: 0.0.1 es un monolito por diseño; partir antes de tiempo es un *antipattern* aquí.
- **Frontend bundler distinto a esbuild**: Angular CLI hace todo lo necesario.

## Justificaciones controvertidas

Tres elecciones que pueden levantar cejas y por qué se mantienen:

1. **Tailwind 4** sin componentes de librería (Material, PrimeNG): la app tiene un *design system* propio en archivos de tokens; las primitivas se construyen a medida y los componentes con identidad propia (botones, modales, toasts) ya están bajo control. Importar una librería entera para nuestros tres tipos de botón no compensa el coste de bundle ni la fricción de tematizar.
2. **JWT corto (15 min) + refresh largo en cookie**: alternativa a sesión clásica. Aporta sin servidor *stateful*, encaja mejor con la futura app móvil y simplifica el SSE (`?token=` legítimo). Riesgo de revocación inmediata cubierto con la rotación del `JWT_SECRET` y el *blocklist* de refresh tokens.
3. **MapStruct en lugar de devolver entidades**: contrato HTTP claro, evita exponer relaciones lazy, evita problemas N+1 al serializar y deja a MapStruct generar el código de mapping en compile-time.

## Versiones concretas en uso

Las versiones absolutas se actualizan en cada release y viven en `STATUS.md` (este repo) y en los `pom.xml` / `package.json` de los repos de código. Si necesitas una cifra exacta, la fuente canónica es esa.
