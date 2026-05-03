# Catálogo de comandos vigentes

> Los comandos retirados (`/adapt-to-real`, `/gen-crud`) están en [`archive/commands-deprecated/`](../../archive/commands-deprecated/) con su razón. Decisión D20. El comando `/plan-feature` se transformó en `/design-feature` en D41.

## Los diez comandos vigentes

Agrupados por **fase del ciclo del código**:

### Ciclo del código (designer → dev → reviewer)

| Comando | Qué hace | Agente invocado |
|---|---|---|
| `/design-feature <stack> "<desc>"` | Produce `spec.md` para una feature antes de implementarla. | `spring-architect` o `angular-architect` |
| `/implement-feature <path-spec>` | Implementa la feature siguiendo el `spec.md`. Produce `implementation.md`. | `spring-dev` o `angular-dev` (delega a `angular-tester`) |
| `/review-feature <path>` | Revisa la feature. Produce `review.md` con veredicto APTO/REGRESAR. | `code-reviewer` |

### Auditoría sistémica

| Comando | Qué hace | Agente invocado |
|---|---|---|
| `/audit-spring` | Audita el backend en busca de antipatrones, deuda y violaciones de patrón. | `spring-auditor` |
| `/audit-angular` | Audita el frontend Angular. | `angular-auditor` |
| `/audit-security` | OWASP Top 10 backend. | `security-auditor` |
| `/audit-security-front` | OWASP frontend. | `security-auditor-front` |

### Memoria y operativa

| Comando | Qué hace | Agente / acción |
|---|---|---|
| `/check-status` | Resumen rápido del estado: tests, cobertura, endpoints, pendientes. | Orquestador (lectura directa). |
| `/save-context` | Cierra la sesión: actualiza `CONTEXTO.md`, registra D## si se pasa. | `context-manager` |
| `/run-tests` | Ejecuta colección Postman vía Newman. | `postman-tester` |

## Detalle por comando

### `/design-feature <stack> "<descripción>"`

**Stack:** `spring` o `angular`. **Descripción:** entre comillas.

```
/design-feature spring  "Endpoint para listar competiciones favoritas del usuario"
/design-feature angular "Página de configuración de notificaciones"
```

**Bajo el capó:**

1. Determinar `<feature-kebab-case>` a partir de la descripción.
2. Crear `docs/specs/<feature>/`.
3. Invocar al architect designer.
4. El architect copia `spec.template.md` a la carpeta y rellena.
5. Devuelve path + resumen de criterios + riesgos.

**Después:** revisión humana del spec. Si todo bien, lanzar `/implement-feature`.

### `/implement-feature <path-al-spec>`

```
/implement-feature docs/specs/competiciones-favoritas/spec.md
```

**Bajo el capó:**

1. Leer el spec.
2. Determinar el stack (sección 2 del spec o explícito).
3. Invocar al implementer.
4. El implementer lee spec, implementa, ejecuta tests, produce `implementation.md`.

**Reglas:**

- Implementer **no modifica el spec**.
- Implementer **no commitea sin instrucción explícita**.

### `/review-feature <path>`

```
/review-feature docs/specs/competiciones-favoritas/
/review-feature docs/specs/competiciones-favoritas/spec.md
```

**Bajo el capó:**

1. Leer `spec.md` y `implementation.md`.
2. Leer cada fichero tocado.
3. Verificar criterios cubiertos.
4. Producir `review.md` con veredicto APTO o REGRESAR.

**Si REGRESAR:** vuelta a `/implement-feature`. El implementer relee `review.md` y itera.

### `/audit-spring`, `/audit-angular`, `/audit-security`, `/audit-security-front`

Cada uno invoca al auditor correspondiente con un prompt estándar:

- Repos a auditar (ruta absoluta, fija).
- Alcance (qué carpetas, qué tipo de hallazgo).
- Formato del informe (estilo, severidades).
- Ruta de salida (`docs/auditorias/YYYY-MM-DD-<area>.md`).

El usuario sólo escribe el comando; el comando se encarga del resto.

### `/check-status`

Lectura directa del orquestador:

- `docs/contexto/CONTEXTO.md`.
- `git log --oneline -10`.
- Resultado de tests si está disponible.

Devuelve un resumen en 10–15 líneas. Útil al volver al proyecto tras un parón.

### `/save-context`

```
/save-context                                # actualiza CONTEXTO.md
/save-context D##: descripción de decisión   # también añade entrada D##
```

Bajo el capó:

1. Lee la sesión viva.
2. Re-genera `CONTEXTO.md` (≤ 80 líneas).
3. Si hay D##, añade entrada completa en `DECISIONES.md`.
4. Cierra la entrada del día en `session-log.md`.

### `/run-tests`

Ejecuta Newman:

```bash
newman run <coleccion>.json -e <env>.json --reporters cli,json
```

Lee el JSON y reporta endpoints rotos por status code y tiempo. Requiere backend en `localhost:8080`.

## Skills vs comandos

`.claude-system/skills/<nombre>/SKILL.md` y `.claude-system/commands/<nombre>.md` apuntan al mismo conjunto. La duplicación existe por compatibilidad con dos formas históricas de declarar invocaciones en Claude Code.

## Convenciones al añadir un nuevo comando

Si una tarea repetitiva aparece tres veces en distintas sesiones, **se convierte en comando**:

1. Crear `.claude-system/commands/<nombre>.md` y `.claude-system/skills/<nombre>/SKILL.md`.
2. Probarlo dos sesiones consecutivas.
3. Si funciona, añadirlo a este catálogo.
4. Si después de tres usos no aporta valor, retirar a `archive/commands-deprecated/`.

Ejemplo histórico: `/adapt-to-real` se creó cuando guía y real eran dos repos distintos; al consolidarse en uno (D20), perdió sentido. `/plan-feature` se transformó en `/design-feature` cuando el ciclo agéntico canónico exigió un contrato cerrado de spec (D41).
