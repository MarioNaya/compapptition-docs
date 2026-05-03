---
version: 1.0.0
description: Auditoria senior de Angular sobre el frontend del proyecto real. Cubre arquitectura, antipatrones y codigo limpio. Genera informe en docs/auditorias. Solo-lectura.
command: /audit-angular
---

# audit-angular

Audita el frontend Angular del proyecto real con un agente senior especializado en arquitectura y código limpio.

## Uso

```
/audit-angular                         # Auditoría completa de front-web
/audit-angular dashboard               # Solo el feature dashboard
/audit-angular shared/organisms        # Solo una carpeta
/audit-angular features/competitions   # Solo un módulo
```

## Output

- Informe estructurado en `docs/auditorias/YYYY-MM-DD-frontend-arquitectura.md` con:
  - Resumen ejecutivo + tabla de hallazgos por severidad.
  - Hallazgos por categoría (arquitectura, antipatrones, código limpio, performance, accesibilidad).
  - Cada hallazgo: ID, ubicación exacta, descripción, impacto, propuesta de refactor con código, esfuerzo, riesgo.
  - Plan de acción ordenado por ROI.
  - Apéndice de ficheros analizados.
- Resumen final al usuario con conteo + 3 hallazgos con mejor ROI.

## Cobertura

- **Arquitectura:** separación features/services, lazy loading, gestión de estado, organización shared/molecules/organisms.
- **Antipatrones:** signals, control flow `@if/@for/@switch`, `inject()`, suscripciones sin liberar, HTTP en componentes.
- **Código limpio:** duplicación, complejidad, responsabilidades mezcladas, archivos > 400 líneas.
- **Performance:** OnPush, trackBy, funciones en template, lazy loading.
- **Accesibilidad:** semántica, ARIA, labels, keyboard.

## Cuándo usar

- Antes de un release con usuarios reales.
- Tras una sesión densa de desarrollo para detectar deuda introducida.
- Como input para un sprint de refactor planificado.

## Implementación

Ver `.claude/commands/audit-angular.md`. El agente usado es `angular-auditor`.

## Distinción importante

- **`/audit-angular`** invoca a `angular-auditor`: audita lo YA implementado.
- **`/design-feature angular`** invoca a `angular-architect`: diseña lo que se va a implementar (produce `spec.md`).
