# 8. Despliegue

Runbook para llevar Compapptition desde un repo limpio hasta una beta privada accesible. Pensado para volver a hacerlo en seis meses sin recordar los detalles.

## Topología

```
┌───────────────────────────┐
│  Hosting compartido       │
│ ┌───────────────────────┐ │
│ │  Java 21 (JAR)        │ │  ← compapptition-api
│ │  Puerto interno       │ │
│ └─────────┬─────────────┘ │
│           │ JDBC          │
│ ┌─────────▼─────────────┐ │
│ │  MySQL 8 gestionada   │ │
│ └───────────────────────┘ │
│                           │
│ ┌───────────────────────┐ │
│ │  /  (estático)        │ │  ← compapptition-front-web (build dist)
│ └───────────────────────┘ │
│                           │
│  SMTP del hosting         │
└───────────────────────────┘

       External:
       Cloudinary  (signed upload directo cliente → CDN)
       GitHub Pages (Javadoc + Compodoc por release)
```

Beta privada en hosting compartido con Java 21 disponible y MySQL gestionada. Sin Docker en producción (no hay shell privilegiado).

## Variables de entorno requeridas

Backend (`compapptition-api`):

```bash
DB_URL=jdbc:mysql://<host>:<port>/<schema>?useSSL=true&serverTimezone=UTC
DB_USER=<usuario_app>
DB_PASS=<password_app>

JWT_SECRET=<≥256 bits aleatorios, distinto a dev>

CLOUDINARY_CLOUD_NAME=<…>
CLOUDINARY_API_KEY=<…>
CLOUDINARY_API_SECRET=<…>

SPRING_MAIL_HOST=<smtp.host>
SPRING_MAIL_PORT=587
SPRING_MAIL_USERNAME=no-reply@compapptition.com
SPRING_MAIL_PASSWORD=<…>

CORS_ALLOWED_ORIGINS=https://compapptition.com

SPRING_PROFILES_ACTIVE=prod
```

Email de contacto legal (`contacto@marionaya.com`) se gestiona aparte: alias en hosting personal, no requiere variable.

Frontend (`compapptition-front-web`): el build se parametriza con `environment.prod.ts` y no necesita variables en runtime.

## Esquema de base de datos

> El historial de migraciones (`002-…`, `003-…`, …) que evolucionó el esquema durante desarrollo es **transicional**: una vez consolidado en `schema-prod.sql`, no aporta valor operativo.

### Crear el esquema desde cero (primera vez)

1. Crear la base de datos vacía en el panel del hosting (`CREATE SCHEMA compapptition CHARACTER SET utf8mb4`).
2. Aplicar el script consolidado:

```bash
mysql -h <host> -u <usuario> -p compapptition < schema-prod.sql
```

3. Verificar:

```sql
SHOW TABLES;            -- 24 tablas
DESCRIBE usuario;       -- columnas en orden esperado
DESCRIBE competicion;
```

### Actualizar el esquema en una release posterior

Para `v0.0.2+`, la práctica es:

1. Generar `schema-prod-vX.Y.sql` consolidado (`mysqldump --no-data --routines`).
2. Comparar con la versión anterior, escribir las sentencias `ALTER` necesarias en un script `upgrade-vX.Y.sql`.
3. Ejecutar el `upgrade` en la ventana de mantenimiento.
4. Verificar con `DESCRIBE` y con un *smoke test* del backend.

## Despliegue del backend

1. Construir JAR ejecutable:

```bash
cd compapptition-api
mvn clean package -DskipTests=false
# resultado: target/compapptition-api-<version>.jar
```

2. Subir al hosting (FTP/SFTP) en la ruta de aplicaciones Java.
3. Configurar las variables de entorno en el panel del hosting.
4. Ajustar la entrada del panel de "aplicaciones Java" para apuntar al JAR.
5. Reiniciar la aplicación.
6. Comprobar log de arranque: el perfil debe ser `prod`, todas las variables presentes (si falta una, falla rápido).
7. *Smoke test*: `curl https://api.compapptition.com/actuator/health` → `{"status":"UP"}`.

## Despliegue del frontend

1. Construir el bundle:

```bash
cd compapptition-front-web
npm ci
npm run build -- --configuration=production
# resultado: dist/compapptition-front-web/
```

2. Subir el contenido de `dist/compapptition-front-web/` a la raíz del dominio.
3. Asegurar que el hosting reenvía cualquier ruta no-archivo a `index.html` (Angular hace routing en cliente).
4. *Smoke test*: abrir `https://compapptition.com` en incógnito, ver el splash, llegar al login.

## Documentación auto-generada (Javadoc + Compodoc)

Ambas se publican como **GitHub Pages** desde sus respectivos repos de código:

- `compapptition/api`: workflow `mvn javadoc:javadoc` + push a la rama `gh-pages` por cada tag `v*`.
- `compapptition/front-web`: workflow `npm run compodoc` + push a la rama `gh-pages` por cada tag `v*`.

Ambas URLs se enlazan desde [`STATUS.md`](../../STATUS.md) cuando están publicadas.

## DNS y email

- `A` / `CNAME` del dominio público apuntan al hosting.
- Registros `MX` para el correo gestionado.
- `SPF` (`v=spf1 include:<hosting> -all`) y `DKIM` configurados desde el panel.
- (Opcional, recomendado) `DMARC` con política `quarantine`.

## Verificación pre-go-live

Checklist que se ejecuta una sola vez antes de abrir la beta a usuarios:

- [ ] Variables de entorno configuradas y app arrancada en `prod`.
- [ ] `mvn test` y `npm run test:ci` verdes en el último build.
- [ ] Suite E2E ejecutada al menos una vez contra el stack pre-prod.
- [ ] `gitleaks` / `trufflehog` ejecutados sobre los repos de código.
- [ ] `JWT_SECRET` rotado a la versión de producción.
- [ ] Cloudinary con cuenta de producción (no la de dev).
- [ ] Email `no-reply@compapptition.com` enviando correctamente; `contacto@marionaya.com` recibiendo correctamente.
- [ ] Páginas legales (Privacidad, Aviso, Términos) revisadas.
- [ ] Manual de usuario público accesible.
- [ ] Backup automático activado en MySQL gestionada.
- [ ] Plan de rollback escrito (al menos: cómo restaurar el JAR anterior y cómo restaurar BD desde backup).

## Plan de rollback

- Backend: conservar el JAR de la versión anterior. Para revertir, sustituirlo y reiniciar.
- Frontend: conservar la build anterior. Para revertir, sustituir `dist/` y purgar caché.
- BD: restaurar desde el último backup. Si el cambio que rompió fue puramente de aplicación (no de schema), no hace falta tocar BD.

## Mantenimiento operativo

- Monitorización mínima: log del hosting + alerta de error al email `contacto@marionaya.com`.
- Backups diarios de MySQL (políticas del hosting).
- Renovación TLS automática (gestionada por el hosting).
- Rotación periódica de `JWT_SECRET` (cada 6 meses): re-deploy con nuevo secreto, todos los clientes hacen re-login.
