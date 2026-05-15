# compapptition-docs — CLAUDE.md

> **El mapa del sistema agéntico vive en [`AGENTS.md`](AGENTS.md)** (raíz). Léelo primero si llegas como orquestador. Este fichero contiene **las reglas específicas de este repo de docs** (qué editar, qué no), no el catálogo de agentes.

Documentación oficial pública de Compapptition v0.0.1. Repo de **sólo documentación**: aquí no hay código fuente de aplicación.

## Qué es y qué no es este repo

- **Sí es:** memoria académica del TFG, manual técnico, decisiones, auditorías, descripción del sistema agéntico con el que se construyó la app, plantilla reutilizable del sistema (`.claude-system/`).
- **No es:** repositorio de código de Compapptition. El código vive en `compapptition/api` y `compapptition/front-web`.

## Trabajos posibles aquí

| Tarea | Permitido |
|---|:-:|
| Editar `docs/`, `STATUS.md`, `CHANGELOG.md`, `MAINTENANCE.md` | ✓ |
| Añadir nuevas auditorías a `docs/60-auditorias/` | ✓ |
| Mover ficheros retirados a `archive/` con README contextualizador | ✓ |
| Actualizar `.claude-system/` con cambios sincronizados con el repo de trabajo | ✓ |
| Crear ficheros con paths personales (`C:\Users\…`) | ✗ |
| Citar credenciales sin redactar | ✗ |
| Añadir cifras absolutas fuera de `STATUS.md` | ✗ |
| Borrar entradas históricas de `decisiones.md` | ✗ |

## Antes de hacer un commit en este repo

- Ejecutar `gitleaks` o `trufflehog` localmente.
- Verificar `grep -ri "C:\\\\Users\\\\mario"` → 0 ocurrencias.
- Verificar que el repo no contiene nombres de proveedor de hosting, IPs internas ni prefijos de cuenta de BD (busca con tu propio `grep` sobre los patrones específicos de tu entorno) → 0 ocurrencias esperadas.
- Confirmar que todas las cifras volátiles citadas están alineadas con `STATUS.md`.

## Mantenimiento por release

Para llevar la documentación a la siguiente release (`v0.0.2`, etc.), seguir [`MAINTENANCE.md`](MAINTENANCE.md). El procedimiento está pensado para que actualizar el repo cueste *editar 5 ficheros* y *mover 1 o 2 a archive/*, no rehacer todo desde cero.

## Memoria persistente del TFG

Este repo **no incluye** la memoria persistente real del proyecto Compapptition (`CONTEXTO.md` ni `session-log.md` íntegros). Esos viven en el repo de trabajo del autor. Lo que se publica aquí son:

- Plantillas didácticas en `.claude-system/CONTEXTO.example.md` y `.claude-system/session-log.example.md`.
- Extracto curado y saneado de 5–8 sesiones representativas en `docs/10-memoria/anexos/extractos-session-log.md`.
