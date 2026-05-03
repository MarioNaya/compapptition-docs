# Gobernanza de decisiones (D##)

## El proceso D## en una página

1. Una sesión llega a un **cruce de caminos**: dos formas razonables de hacer algo, no obvias, con consecuencias persistentes.
2. El orquestador (o el usuario) lo propone como **decisión candidata**: nombre corto, motivación, alternativas, recomendación.
3. El usuario aprueba (o rechaza, o pide más exploración).
4. Si se aprueba, recibe un código `D##` correlativo y entra en `DECISIONES.md` con:
   - **Fecha**.
   - **Título** en una línea.
   - **Contexto y motivación** (por qué se necesita decidir esto ahora).
   - **Alternativas evaluadas** (al menos dos, con pros y contras).
   - **Decisión** (qué se elige).
   - **Consecuencias** (qué cambia, qué se rompe, qué hay que migrar).
   - Opcional: *próximas tareas* derivadas.
5. Si en el futuro la decisión cambia de orientación, **no se reescribe**: una nueva D## la sustituye con anotación cruzada (`Reemplaza D14`, `Revierte D14`).

## Ejemplo real: D14 revertida por D15

> Este es un caso histórico real del proyecto. Sirve para ilustrar cómo se maneja una decisión que se demuestra equivocada.

### D14 — Trasladar la lógica de inscripción a un controller

**Fecha:** ~mediados del proyecto, fase F4.

**Contexto:** durante la implementación de inscripciones de equipos a competiciones, apareció lógica compleja de validación cruzada (capacidad de la competición, estado del equipo, rol del solicitante). Se debatió si esa lógica debía vivir en el `EquipoCompeticionController` o en el `EquipoCompeticionService`.

**Decisión adoptada:** mover toda la validación al controller, dejando el service como pasarela hacia el repository. Argumento principal: "el controller es el guardián de la API; las validaciones HTTP deben quedar a su nivel".

**Consecuencias:**

- Controller ganó >80 líneas de lógica de negocio.
- Service quedó casi vacío.
- Tests del controller tuvieron que mockear todo.

### D15 — Revertir D14: la lógica vuelve al service

**Fecha:** la sesión siguiente.

**Contexto:** al intentar reutilizar la inscripción desde otro flujo (invitación a equipo + auto-inscripción), no se podía: la lógica vivía en el controller y no se podía llamar a un controller desde otro. Aparte, los tests del controller eran enormes y frágiles.

**Decisión adoptada:** volver al patrón estándar Controller↔Service, devolver toda la validación al `EquipoCompeticionService`.

**Consecuencias:**

- Reescritura de la sección.
- D14 marcada como **revertida** en el `DECISIONES.md`.
- Aprendizaje incorporado al `domain-knowledge.md` como recordatorio: *"controllers no contienen lógica de negocio; si la validación se quiere reutilizar, vive en service"*.

### Lo que se aprendió como sistema

Este episodio motivó dos cambios de proceso:

1. **Antes de aprobar una D## que rompe un patrón establecido**, el orquestador debe preguntar: *"¿esta lógica se va a reutilizar desde otro punto?"*. Si la respuesta es sí o quizás, romper el patrón estándar tiene mayor coste.
2. **El historial de D## es honesto**: una decisión revertida queda visible. No se borra ni se renumera. Esto evita la tentación de "reescribir la historia" y mantiene la trazabilidad real del proyecto.

## Otra clase de decisión: D20 — eliminar el modelo guía+real

**Fecha:** 2026-04-24 (mediados del proyecto).

**Contexto:** durante meses convivieron dos repositorios — uno "guía" (`proyecto-tfg/backend` y `proyecto-tfg/frontend`) y uno "real" (`compapptition/api` y `compapptition/front-web`). La idea original era usar el guía como sandbox y el real como producción. En la práctica, mantener sincronizados los dos consumía esfuerzo desproporcionado.

**Alternativas:**

- A) Mantener el modelo dual y automatizar más la sincronización.
- B) **Consolidar**: eliminar el código del guía, dejarlo sólo como repositorio de documentación.

**Decisión adoptada:** B. El guía pasa a ser **archivo histórico** y única fuente de docs/agentes/contexto. Todo el código vive sólo en los repos reales.

**Consecuencias:**

- 5 agentes específicos del modelo dual (`spring-dev`, `angular-dev`, `angular-tester`, `guide-reader`, `real-checker`) → *deprecated* a `archive/agents-deprecated/`. **Nota retrospectiva (D41):** retirar a la vez los tres developers (`spring-dev`, `angular-dev`, `angular-tester`) fue un exceso; D41 los recuperó como agentes de implementación dentro del nuevo pipeline. Solo `guide-reader` y `real-checker` permanecen archivados.
- 2 comandos (`/adapt-to-real`, `/gen-crud`) → *deprecated*.
- `golden-rule.md` → reescrito (versión D20 actual).
- Velocidad de desarrollo aumentó al desaparecer la doble escritura.

## Cuándo algo es una D## y cuándo no

| Es D## | No es D## |
|---|---|
| Cambia un patrón arquitectónico. | Es un *bug fix* concreto. |
| Cambia un convenio de naming a nivel proyecto. | Renombras una variable local. |
| Cambia la composición del sistema agéntico. | Ajustas un prompt de un agente. |
| Cambia una librería principal. | Añades una dep transitiva. |
| Cambia un perfil/entorno (dev → prod). | Añades una variable de entorno opcional. |
| Cambia el alcance de una release. | Re-priorizas tareas dentro de un sprint. |

Si dudas si algo es D##, lo es. Sobrar D## es más barato que faltar D##.

## Cómo se publica el historial

Para 0.0.1, el historial completo se separa en cuatro vistas en [`docs/50-decisiones/`](../50-decisiones/):

- `decisiones.md` — todas las D## con una línea cada una (lectura rápida).
- `sprints.md` — cierres de Sprint 0..6 (decisiones operativas con resumen del sprint).
- `features.md` — decisiones de producto (qué se incluye, qué no).
- `procesos.md` — decisiones meta sobre el sistema agéntico, gobernanza, agentes.

El `DECISIONES.md` original (en el proyecto guía) **no se publica íntegro**: contiene tareas T## de implementación que no aportan valor a un lector externo. Lo que se publica es la **vista curada**.
