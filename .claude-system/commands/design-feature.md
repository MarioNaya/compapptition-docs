Diseña una feature antes de implementarla. Invoca al architect designer correspondiente para que produzca un `spec.md` siguiendo la plantilla cerrada.

## Uso

```
/design-feature spring  "Endpoint para listar competiciones favoritas del usuario"
/design-feature angular "Página de configuración de notificaciones"
```

## Argumentos

`$ARGUMENTS` con dos partes:

1. **Stack** — `spring` o `angular`. Determina qué architect designer se invoca.
2. **Descripción libre de la feature** — entre comillas, en español o inglés.

## Output

- Fichero `docs/specs/<feature-kebab-case>/spec.md` siguiendo la plantilla `.claude-system/templates/spec.template.md`.
- Resumen al usuario con: path del spec, criterios de aceptación principales, riesgos detectados.

## Flujo (HANDOFF #1 — `architect → dev`)

1. Determinar `<feature-kebab-case>` a partir de la descripción.
2. Crear carpeta `docs/specs/<feature-kebab-case>/` si no existe.
3. Invocar al agente:
   - Stack `spring` → `spring-architect`
   - Stack `angular` → `angular-architect`
4. El architect:
   - Lee `docs/contexto/CONTEXTO.md`.
   - Lee la descripción de la feature.
   - Identifica patrones canónicos del proyecto.
   - Copia `spec.template.md` a `docs/specs/<feature>/spec.md` y rellena las 9 secciones.
5. Devuelve al usuario el path + resumen de criterios + riesgos.

## ⚠️ DETENERSE aquí

**No implementar.** Tras este comando, el usuario revisa el spec y, si está conforme, lanza `/implement-feature docs/specs/<feature>/spec.md`.

Si el spec necesita iteración, el usuario edita manualmente el fichero o vuelve a invocar `/design-feature` con instrucciones más concretas.

## Cuándo usar

- Al iniciar una feature nueva que no es trivial.
- Cuando hay ambigüedad técnica que conviene resolver antes de tocar código.
- Cuando una refactorización mayor merece un contrato explícito.

## Cuándo **no** usar

- Bug fix puntual de una línea.
- Renombrado trivial.
- Feature que ya tiene spec aprobado (entonces directamente `/implement-feature`).

## Distinción importante

- **`/design-feature`** invoca al architect (designer): produce spec.
- **`/audit-spring`** o **`/audit-angular`** invoca al auditor: revisa código YA implementado.

## Instrucción para el agente

Pasa al architect este prompt:

> Diseña la feature "<descripción>". Stack: <spring|angular>. Lee primero `docs/contexto/CONTEXTO.md`. Sigue tu proceso de cuatro fases (reconocimiento → decisiones → redacción del spec → notas para el implementer). Tu único output permitido es `docs/specs/<feature-kebab-case>/spec.md` siguiendo `.claude-system/templates/spec.template.md`. Asegúrate de que la sección 6 (criterios de aceptación) está numerada y los criterios son observables sin debugger. Devuelve path del spec + resumen de criterios + riesgos detectados.
