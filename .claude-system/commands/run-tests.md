Ejecuta la colección de tests Postman con Newman y reporta los resultados.

## Flujo

1. **Verificar precondiciones:**

```bash
# ¿Newman instalado?
newman --version

# ¿Servidor corriendo?
curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/actuator/health 2>/dev/null || echo "000"
```

Si el servidor no responde (código != 200): reportar "El servidor no está disponible. Levanta la API con `mvn spring-boot:run`" y detener.

2. **Encontrar la colección y el environment:**

```bash
# Buscar colecciones disponibles
find <repo-codigo>/postman -name "*.json" 2>/dev/null
find <repo-docs> -name "*.postman_collection.json" 2>/dev/null
```

3. **Ejecutar Newman:**

```bash
newman run <coleccion.json> \
  [--environment <environment.json>] \
  --reporters cli \
  --timeout-request 15000 \
  --delay-request 100
```

Si `$ARGUMENTS` especifica una carpeta (ej: "Auth", "Logs"), añadir `--folder "$ARGUMENTS"`.

4. **Reportar resultados** con este formato:

```
## Resultados Newman — [timestamp]

Tests ejecutados: X
  ✅ Passed:  X
  ❌ Failed:  X
  ⚠️  Skipped: X
Tiempo total: Xs

### Fallos (si los hay):
- [Nombre request] > [Nombre test]: [mensaje]
  Response: [código HTTP] [body relevante]
```

5. Si hay fallos, sugerir posibles causas (token expirado, datos de prueba faltantes, endpoint incorrecto).

## Argumentos opcionales

`$ARGUMENTS` puede ser:
- vacío → ejecuta toda la colección Postman
- nombre de carpeta → solo esa carpeta Postman (ej: `/run-tests Auth`)
- `real` o `guia` → ejecuta la colección del proyecto especificado
- `frontend` → ejecuta los tests Angular del frontend guía:
  ```bash
  cd <repo-docs>/frontend/competiciones-web
  npx ng test --watch=false --browsers=ChromeHeadless
  ```
- `frontend --coverage` → igual + `--code-coverage` (genera reporte en `coverage/`)
- `all` → ejecuta backend (Postman) + frontend (ng test) secuencialmente; reporta resultados de ambos
