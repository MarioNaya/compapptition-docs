# Ejecutar Tests — Compapptition Backend

## Requisitos previos

- Java 21+
- Maven 3.9+
- Docker corriendo (necesario para tests de integración con Testcontainers)
- Newman instalado globalmente (para tests Postman): `npm install -g newman newman-reporter-htmlextra`

---

## 1. Tests Unitarios

No necesitan base de datos ni Docker. Usan Mockito puro (`@Mock` + `@InjectMocks`).

**Ejecutar todos los unitarios (excluye *IT):**
```bash
cd backend/competiciones-api
mvn test -Dexclude="**/*IT.java"
```

**Ejecutar una clase concreta:**
```bash
mvn test -Dtest="CompeticionServiceTest"
mvn test -Dtest="EquipoServiceTest"
```

**Clases disponibles:**
- `service/` → `CompeticionServiceTest`, `AuthServiceTest`, `ClasificacionServiceTest`, `InvitacionServiceTest`, `EstadisticaServiceTest`, `EquipoServiceTest`, `UsuarioServiceTest`, `JugadorServiceTest`, `EventoServiceTest`
- `service/calendario/` → `GeneradorLigaTest`, `GeneradorPlayoffTest`, `GeneradorGruposPlayoffTest`
- `mapper/` → `CompeticionMapperTest`, `ClasificacionMapperTest`, `EquipoMapperTest`, `EquipoJugadorMapperTest`, `EventoMapperTest`, `EstadisticaMapperTest`

---

## 2. Tests de Integración (Testcontainers)

Requieren **Docker corriendo**. Levantan un contenedor MySQL 8.0 automáticamente (singleton, se reutiliza entre clases).

Hay dos tipos de tests de integración:

| Tipo | Base | Descripción |
|---|---|---|
| HTTP end-to-end | `BaseIntegrationTest` | Servidor Spring en puerto aleatorio + `RestTemplate` |
| Repositorio JPA | `BaseRepositoryIT` | Contexto Spring sin servidor, `@Transactional` con rollback |

**Ejecutar solo los tests de integración:**
```bash
cd backend/competiciones-api
mvn test -Dtest="**/*IT"
```

**Ejecutar una clase concreta:**
```bash
mvn test -Dtest="FlujoAuthIT"
mvn test -Dtest="FlujoCampeonatoIT"
mvn test -Dtest="CompeticionRepositoryIT"
```

**Clases disponibles:**
- `it/FlujoAuthIT.java` — registro, login, refresh, logout, recuperación de contraseña
- `it/FlujoCampeonatoIT.java` — ciclo completo de competición
- `it/FlujoInvitacionIT.java` — invitaciones a equipos
- `it/CompeticionRepositoryIT.java`, `ClasificacionRepositoryIT.java`, `EventoRepositoryIT.java`, `UsuarioRolCompeticionRepositoryIT.java`

> **Nota:** El perfil `test` se activa automáticamente vía `@ActiveProfiles("test")` en las clases base. No hace falta pasar `-P test` a Maven.

---

## 3. Todos los Tests (unitarios + integración)

```bash
cd backend/competiciones-api
mvn test
```

Requiere Docker corriendo (por los tests de integración).

---

## 4. Tests de Endpoints con Postman (Newman)

Requiere el **servidor Spring arrancado** en `localhost:8080`.

### Arrancar el servidor

```bash
cd backend/competiciones-api
mvn spring-boot:run
```

O con un perfil concreto:
```bash
mvn spring-boot:run -Dspring-boot.run.profiles=local
```

### Ejecutar la colección

```bash
cd backend/competiciones-api/postman

# Ejecución básica (salida en consola)
newman run compapptition-api.postman_collection.json \
  -e compapptition-local.postman_environment.json

# Con informe HTML (recomendado)
newman run compapptition-api.postman_collection.json \
  -e compapptition-local.postman_environment.json \
  -r htmlextra --reporter-htmlextra-export informe.html
```

El informe se genera en `postman/informe.html`. Abrir en el navegador para ver el detalle por carpeta y request.

**Colección:** 84 requests en 11 carpetas, 173 assertions.

> También puedes usar el comando `/run-tests` dentro de Claude Code para ejecutar Newman automáticamente.

---

## Referencia rápida

| Qué ejecutar | Comando |
|---|---|
| Solo unitarios | `mvn test -Dexclude="**/*IT.java"` |
| Solo integración | `mvn test -Dtest="**/*IT"` |
| Todos los tests JUnit | `mvn test` |
| Compilar sin tests | `mvn package -DskipTests` |
| Tests Postman | `newman run ...` (ver sección 4) |
