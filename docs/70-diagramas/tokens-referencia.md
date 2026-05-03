# Design Tokens — Referencia Compapptition
> Extraído de `frontend/competiciones-web/src/styles.scss` el 08 Mar 2026.
> Usar como referencia para aplicar el design system sobre NGX-Admin (D14).

---

## Paleta de colores

### Accent (naranja vivo)
| Token | Valor |
|---|---|
| `--compapptition-accent` | `#ff9d00` |
| `--compapptition-accent-strong` | `#ff6a00` |
| `--compapptition-accent-glow` | `rgba(255, 140, 0, 0.35)` |
| `--compapptition-gradient` | `linear-gradient(45deg, #ff9d00, #ff6a00)` |
| Gradient hover | `linear-gradient(45deg, #ffb020, #ff7a10)` |

### Fondos
| Token | Valor |
|---|---|
| `--compapptition-bg-base` | `#0d0d0d` |
| `--compapptition-bg-card` | `#1a1a1a` |
| `--compapptition-bg-elevated` | `#242424` |
| Body background | `#060606` |

### Texto
| Token | Valor |
|---|---|
| `--compapptition-text-primary` | `#ffffff` |
| `--compapptition-text-secondary` | `#a0a0a0` |
| `--color-text-disabled` | `#666666` |

### Semánticos
| Token | Valor |
|---|---|
| `--compapptition-success` | `#22c55e` |
| `--compapptition-warning` | `#ff9d00` |
| `--compapptition-danger` | `#ef4444` |
| `--compapptition-neutral` | `#6b7280` |
| `--color-info` | `#2196F3` |

### Bordes
| Token | Valor |
|---|---|
| `--compapptition-border` | `#333333` |
| `--compapptition-border-light` | `#444444` |

---

## Tipografía

- **Fuente:** Inter (Google Fonts)
- `font-family: 'Inter', sans-serif`
- Títulos de página: `font-size: 1.4rem`, `font-weight: 700`, color accent
- Títulos de sección: `font-size: 1.1rem`, `font-weight: 600`
- Texto pequeño / meta: `font-size: 0.85rem`

---

## Bordes redondeados

| Token | Valor |
|---|---|
| `--border-radius-sm` | `8px` |
| `--border-radius-md` | `14px` |
| `--border-radius-lg` | `20px` |
| `--border-radius-pill` | `50px` |

---

## Espaciado

| Token | Valor |
|---|---|
| `--spacing-xs` | `4px` |
| `--spacing-sm` | `8px` |
| `--spacing-md` | `16px` |
| `--spacing-lg` | `24px` |
| `--spacing-xl` | `32px` |

---

## Efectos y texturas

### Fondo body (dot-grid + radial)
```css
background-color: #060606;
background-image:
  radial-gradient(circle at 50% 0%, rgba(28, 28, 28, 0.95) 0%, transparent 65%),
  radial-gradient(circle, rgba(255, 255, 255, 0.055) 1px, transparent 1px);
background-size: 100% 100%, 28px 28px;
```

### Navbar (glass morphism)
```css
backdrop-filter: blur(24px);
background: rgba(6, 6, 6, 0.88);
border-bottom: 1px solid rgba(255, 140, 0, 0.18);
```
- Links: `font-weight: 700`, `letter-spacing: 0.1em`, `text-transform: uppercase`
- Botón "Acceder": pill naranja gradiente

### Sidebar
```css
background: linear-gradient(160deg, #141414 0%, #0a0a0a 100%);
border-right: 1px solid rgba(255, 140, 0, 0.12);
```

---

## Clases metálicas globales

### `.metal-card`
```css
background: linear-gradient(135deg, #141414 0%, #0d0d0d 100%);
border: 1px solid rgba(255, 140, 0, 0.18);
border-radius: 14px;
box-shadow: 0 2px 16px rgba(0,0,0,0.5), inset 0 1px 0 rgba(255,255,255,0.03);
/* ::before: línea superior sutil */
background: linear-gradient(90deg, transparent, rgba(255,200,100,0.12), transparent);
height: 1px;
```

### `.metal-list-item`
```css
background: linear-gradient(135deg, #141414 0%, #0d0d0d 100%);
border: 1px solid rgba(255, 140, 0, 0.15);
border-radius: 14px;
box-shadow: 0 2px 12px rgba(0,0,0,0.4);
transition: transform 0.18s, box-shadow 0.18s, border-color 0.18s;
/* ::before: barra izquierda naranja */
/* :hover: translateX(4px) + border-color rgba(255,140,0,0.35) */
```

### `.metal-form-container`
```css
background:
  radial-gradient(ellipse at 60% 0%, rgba(255,140,0,0.12) 0%, transparent 55%),
  linear-gradient(160deg, #161616 0%, #0d0d0d 100%);
border: 1px solid rgba(255, 140, 0, 0.25);
border-radius: 20px;
padding: 40px 36px;
box-shadow:
  0 0 0 1px rgba(255,140,0,0.06),
  0 8px 40px rgba(0,0,0,0.7),
  inset 0 1px 0 rgba(255,200,100,0.08);
/* ::before: línea superior naranja más visible (0.4 opacity) */
```

---

## Tablas

```css
background: linear-gradient(135deg, #111 0%, #0a0a0a 100%);
border: 1px solid rgba(255, 140, 0, 0.12);
border-radius: 14px;
/* Header: fondo #1a1a1a, texto accent, font-weight 800, uppercase, 0.72rem */
/* Row hover: background rgba(255,140,0,0.05) */
/* Cell border: rgba(255,255,255,0.04) */
```

---

## Dialogs

```css
background: linear-gradient(160deg, #181818 0%, #0e0e0e 100%);
border: 1px solid rgba(255, 140, 0, 0.2);
border-radius: 18px;
box-shadow: 0 8px 48px rgba(0,0,0,0.8), 0 0 0 1px rgba(255,140,0,0.08);
/* Título: accent, font-weight 800, letter-spacing 0.02em */
```

---

## Scrollbar personalizado

```css
::-webkit-scrollbar { width: 8px; }
::-webkit-scrollbar-track { background: #0d0d0d; }
::-webkit-scrollbar-thumb { background: #242424; border-radius: 4px; }
::-webkit-scrollbar-thumb:hover { background: #444444; }
```
