---
version: 1.0.0
description: Ejecuta la colección Postman con Newman contra el servidor local y reporta resultados (pass/fail/detalles). Requiere servidor corriendo en localhost:8080.
command: /run-tests
arguments: "[carpeta] — opcional: nombre de carpeta a ejecutar (ej: Auth, Logs)"
---

# run-tests

Ejecuta los tests Newman/Postman del proyecto.

## Uso

```
/run-tests              # Ejecuta toda la colección
/run-tests Auth         # Solo la carpeta Auth
/run-tests Logs         # Solo la carpeta Logs
```

## Precondiciones

- Newman instalado: `npm install -g newman`
- Servidor corriendo: `mvn spring-boot:run` en el backend

## Output

```
Tests ejecutados: X
  ✅ Passed:  X
  ❌ Failed:  X

Fallos:
- [Nombre request] > [Test]: [mensaje]
```

## Implementación

Ver `.claude/commands/run-tests.md`
