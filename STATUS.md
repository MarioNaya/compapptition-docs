# STATUS — Compapptition v0.0.1

> **Foto:** 2026-05-03 al cierre del Sprint 6 ampliado. Las cifras se actualizan en cada release. Si lees esto y la versión es posterior, contrasta con [`CHANGELOG.md`](CHANGELOG.md).

## Versión documentada

| Campo | Valor |
|---|---|
| Release | `v0.0.1` |
| Fecha | 2026-05-03 |
| Estado | Beta privada |
| Repos de código | `compapptition/api` (Spring Boot) y `compapptition/front-web` (Angular) |

## Stack

| Capa | Tecnología |
|---|---|
| Backend | Spring Boot 4.0.2, Java 21, MySQL 8 |
| Frontend web | Angular 21.2, TypeScript 5.9, Tailwind 4.2, zoneless |
| Localización | `LOCALE_ID = 'es'` |
| Auth | JWT (15 min) + refresh cookie HttpOnly + single-flight refresh |
| Storage | Cloudinary (signed upload) |
| Email | Hosting compartido (SMTP) — operativa: `no-reply@compapptition.com`; legal/RGPD: `contacto@marionaya.com` |

## Inventario funcional

| Capa | Cantidad |
|---|---|
| Entidades JPA | 24 |
| DTOs | 34+ |
| Mappers MapStruct | 14 |
| Services | 27 |
| Controllers REST | 17 |
| Endpoints en uso (vigentes) | 105 (tras eliminar 6 endpoints sin uso pre-deploy en P0.4) |
| Endpoints reservados-0.0.2 (admin sin UI, búsqueda histórica) | 8 |
| Roles RBAC por competición | 5 (`ADMIN_COMPETICION`, `ARBITRO`, `MANAGER_EQUIPO`, `JUGADOR`, `INVITADO`) + flag `esAdminSistema` |

## Sistema agéntico

| Capa | Cantidad |
|---|---|
| Agentes vigentes | 13 (3 designers + 3 implementers + 1 reviewer + 4 auditores + 2 utilidad) |
| Comandos vigentes | 10 (3 ciclo del código + 4 auditorías + 3 utilidad) |
| Reglas globales | 3 (`golden-rule`, `domain-knowledge`, `uiux-criteria`) |
| Plantillas de handoff | 3 (`spec`, `implementation`, `review`) |
| Agentes en archive | 2 (`guide-reader`, `real-checker` — D20) |
| Comandos en archive | 2 (`/adapt-to-real`, `/gen-crud` — D20) |

Detalle en [`docs/40-sistema-agentico/`](docs/40-sistema-agentico/) y plantilla reutilizable en [`.claude-system/`](.claude-system/).

## Tests

| Suite | Resultado |
|---|---|
| Backend JUnit | 200 / 200 ✅ |
| Frontend unit (Karma + Jasmine) | 219 / 219 ✅ |
| Frontend E2E (Playwright + Mailpit) | 14 / 14 ejecutables ✅ (3 skipped pendientes de helpers seed para 0.0.2) |
| Cobertura unit frontend (statements / branches / functions / lines) | 84.87 / 62.93 / 81.32 / 86.19 — threshold bloqueante en `karma.conf.js` |

Estrategia y herramientas detalladas en [`docs/20-manual-tecnico/07-pruebas.md`](docs/20-manual-tecnico/07-pruebas.md).

## Seguridad y hardening (resumen)

- Rate limiting por endpoint sensible (5–20 req/min).
- Account lockout: 5 fallos en 15 min bloquean 15 min.
- Password policy: 8+ caracteres, mayúscula y dígito.
- Magic-bytes check en uploads.
- Perfil `prod`: `ddl-auto=validate`, CORS fail-fast, headers HSTS/CSP/X-Frame.
- 4 auditorías originales + 6 re-auditorías post-sprint, todas con veredicto 🟢 al cierre. Detalle en [`docs/60-auditorias/`](docs/60-auditorias/).

## Documentación auto-generada

| Tipo | Herramienta | Servida en |
|---|---|---|
| API Java (Javadoc) | `maven-javadoc-plugin 3.10.1` | GitHub Pages del repo `compapptition/api` |
| API Angular (Compodoc) | `@compodoc/compodoc` | GitHub Pages del repo `compapptition/front-web` |

Los enlaces concretos se publican junto al despliegue. Mientras tanto, ambos se generan localmente con `mvn javadoc:javadoc` y `npm run compodoc:serve`.

## Cifras volátiles (¿dónde NO buscar?)

Si quieres saber cuántos tests hay, cuánto cubre la suite o cuántos endpoints existen, busca aquí. **Otros documentos del repo evitan citar estas cifras** para no quedar desactualizados — referencian este fichero.
