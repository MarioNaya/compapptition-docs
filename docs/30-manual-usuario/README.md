# 30 — Manual de usuario

El manual de usuario de Compapptition se distribuye como **HTML estático** servido junto a la aplicación, no como Markdown en este repo. Esto se decidió por dos razones:

1. **Audiencia distinta.** El manual de usuario va dirigido a personas que utilizan la app (organizadores, jugadores, árbitros). No es lectura de auditoría ni de tribunal: es onboarding y referencia operativa. El formato HTML con capturas y navegación lateral encaja mejor con esa audiencia.
2. **Sincronización con la app.** Cuando una pantalla cambia, el manual cambia. Tener el manual junto al código del frontend (`front-web/public/manual-usuario.html`) facilita esa sincronía.

## Dónde se sirve

Una vez desplegada la beta pública, el manual estará accesible en:

- `https://compapptition.com/manual-usuario.html` (servido como estático).
- También enlazado desde el footer y el dropdown "Soporte" de la app.

## Capturas

Las capturas de la beta se incluyen en el HTML mismo. Aquí no se publican porque dependen del despliegue.

## Histórico

Una **versión anterior** del manual de usuario existió en febrero 2026 antes del *reset* del frontend (D16). Se conserva en [`archive/manuales-legacy/MANUAL_USUARIO.legacy-feb2026.md`](../../archive/manuales-legacy/MANUAL_USUARIO.legacy-feb2026.md) como evidencia de evolución, **no como referencia de uso**.
