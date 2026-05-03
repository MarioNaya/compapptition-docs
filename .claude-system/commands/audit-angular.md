Lanza una auditoría de arquitectura, antipatrones y código limpio del frontend Angular del proyecto real (`<repo-codigo>/front-web`).

## Qué hace

Invoca el agente `angular-auditor` para que:
1. Lea `docs/contexto/CONTEXTO.md` y `DECISIONES.md` para conocer el estado y las decisiones recientes (no auditar como bug lo que es decisión consciente).
2. Inventarie features, services y componentes.
3. Aplique heurísticas sistemáticas de antipatrones modernos (signals, control flow, inject, OnPush, suscripciones).
4. Verifique cada hallazgo (segunda lectura, código de propuesta validado mentalmente).
5. Emita un informe estructurado en `docs/auditorias/YYYY-MM-DD-frontend-arquitectura.md` con severidades, ubicaciones exactas, propuestas de refactor, esfuerzo y plan de acción ordenado por ROI.

## Uso

```
/audit-angular                         # Auditoría completa del front-web
/audit-angular dashboard               # Solo el módulo/feature dashboard
/audit-angular shared/organisms        # Solo una carpeta
```

## Argumentos opcionales

`$ARGUMENTS` — scope a auditar. Si está vacío, audita todo el frontend.

## Output esperado

- Fichero `docs/auditorias/YYYY-MM-DD-frontend-arquitectura.md`.
- Resumen final con conteo de hallazgos por severidad y los 3 más impactantes.

## Cuándo usar

- Cierre de sprint, antes de un release con usuarios reales.
- Tras una sesión de desarrollo intensa para detectar deuda.
- Como input para una sesión de refactor planificada.

## Distinción importante

- **`/audit-angular`** invoca a `angular-auditor`: audita lo YA implementado.
- **`/design-feature angular`** invoca a `angular-architect`: diseña lo que se va a implementar (produce `spec.md`).

## Instrucción para el agente

Usa el agente `angular-auditor` con el siguiente prompt:

> Audita el frontend en `<repo-codigo>/front-web` siguiendo el proceso de tu definición. Scope: $ARGUMENTS (si está vacío, todo). Lee primero `docs/contexto/CONTEXTO.md` y las últimas 5 decisiones de `DECISIONES.md` para no marcar como bugs las decisiones conscientes. Aplica todas las fases (reconocimiento, análisis dirigido, verificación, informe). Entrega el informe en `docs/auditorias/YYYY-MM-DD-frontend-arquitectura.md` con la fecha real de hoy. Al terminar, devuelve el path del informe y un resumen de hallazgos por severidad, además de los 3 hallazgos con mejor ROI.
