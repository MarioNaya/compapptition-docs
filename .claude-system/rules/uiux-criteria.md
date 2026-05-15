# Criterios de UX/UI — Compapptition

> Reglas globales de diseño visual y comportamiento UX que aplican a toda la app. Cualquier nueva pantalla debe respetarlas; cualquier excepción se justifica.

## Identidad visual

- **Paleta principal:** naranja vivo `#ff7a1a` como color corporativo. Gradientes 45° y fondos radiales en zonas hero.
- **Fondo oscuro de aplicación:** `#0a0808` para zonas inmersivas; blanco crema para zonas de lectura.
- **Tipografía:** Barlow Condensed para títulos, Inter para body, JetBrains Mono para código y datos tabulares.
- **Componentes con identidad propia:** botones, tarjetas, inputs, modales, toasts. No usar librerías de componentes externas (Material, PrimeNG); el design system es propio.

## Espaciado y tipografía

- **Tokens de spacing** consistentes (no valores mágicos). `gap-2`, `gap-4`, `gap-8` siguen escala `4 / 8 / 12 / 16 / 24 / 32`.
- **Type scale:** títulos H1 32px, H2 24px, H3 20px, body 16px, small 14px. Altura de línea ≥ 1.4.

## Estados interactivos

- **Hover, active, focus** siempre visibles.
- **Focus ring** no se oculta bajo ninguna circunstancia (a11y).
- **Disabled** con opacidad reducida + `cursor: not-allowed`.

## Errores y empty states

- **Errores críticos**: nunca toast aislado. Siempre con contexto en el formulario o página relevante.
- **Errores de campo**: rojo, mensaje específico, ícono de alerta.
- **Empty states**: mensaje + ícono + CTA. Nunca pantalla vacía.

## Feedback al usuario

- **Toasts**: success (3 s), info (4 s), warning (6 s), error (7 s). *Auto-dismiss* configurable. Cola si hay varios simultáneos.
- **Loading states**: skeleton para listas, spinner para acciones puntuales.
- **Confirmaciones destructivas**: modal explícito con doble confirmación (texto + botón rojo).

## Accesibilidad

- **Contraste WCAG AA** mínimo (4.5:1 texto normal, 3:1 texto grande).
- **Navegable por teclado**: `Tab` recorre todos los controles interactivos en orden lógico.
- **Labels asociados** a inputs vía `for` o `aria-labelledby`.
- **Roles ARIA** correctos en componentes custom (`role="dialog"`, `role="alert"`).
- **Imágenes decorativas** con `alt=""` + `aria-hidden="true"`. Imágenes informativas con `alt` descriptivo.

## Motion

- Transiciones **suaves pero cortas** (≤ 200 ms).
- Sin animaciones largas que distraigan o impidan acción.
- **Respeta `prefers-reduced-motion`**: animaciones críticas mantienen su comunicación, las decorativas se anulan.

## Responsive

- **Mobile-first**: breakpoints Tailwind `sm` (640), `md` (768), `lg` (1024), `xl` (1280).
- **No menos de 44×44 px** para targets táctiles.
- **No requerir scroll horizontal** en ningún viewport ≥ 360 px.
- **Layouts críticos** funcionan a 375 px (iPhone SE) sin scrollbar horizontal.

## Catálogo de componentes y tokens

Detalle en [`docs/70-diagramas/tokens-referencia.md`](../../docs/70-diagramas/tokens-referencia.md). Cualquier nueva primitiva (botón, badge, chip) se documenta allí antes de usarse en otra pantalla.

## Ejemplos de errores comunes a evitar

- **Texto naranja sobre fondo claro** sin verificar contraste (suele fallar AA).
- **Botón disabled** sin indicación visual clara (opacidad sola no basta).
- **Toast** mostrando mensaje técnico crudo (`HTTP 500: …`). Debe traducirse a lenguaje natural.
- **Spinner indefinido** que no aporta progreso ni cancelación: usar skeleton si es lista, indicador con timeout si es puntual.
- **Empty state** que sólo dice "Sin resultados" sin sugerir acción.
