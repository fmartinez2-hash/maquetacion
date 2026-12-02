# Especificación de Diseño Estético (`design.md`) — Aether Studio Boilerplate

## 1. Propósito del Documento
Este archivo define las reglas visuales, tipográficas, cromáticas y estructurales del proyecto para que cualquier agente de IA o desarrollador pueda generar nuevas secciones, páginas o componentes manteniendo una coherencia estética absoluta.

---

## 2. Referente Estético y Filosofía Visual
- **Inspiración principal:** [Apple.com](https://www.apple.com) y estudios de diseño industrial minimalista contemporáneo.
- **Principios rectores:**
  1. **Claridad y espacio negativo:** Uso generoso de márgenes (`72px`–`96px` verticales entre secciones) y fondos neutros claros (`#F5F5F7`) para que la fotografía de producto sea protagonista.
  2. **Contraste editorial:** Alternancia entre bloques luminosos (`#FFFFFF` / `#F5F5F7`) y secciones de alto impacto en negro puro (`#000000`).
  3. **Geometría orgánica:** Bordes redondeados pronunciados en tarjetas (`20px`–`28px`) y botones en forma de píldora (`border-radius: 980px`).
  4. **Glassmorphism sutil:** Cabecera fija con desenfoque translúcido (`backdrop-filter: blur(20px)`).

---

## 3. Sistema de Color (`:root`)
| Token CSS | Valor Hex | Uso recomendado |
| :--- | :--- | :--- |
| `--color-bg-primary` | `#F5F5F7` | Fondo base de página y superficies secundarias |
| `--color-bg-surface` | `#FFFFFF` | Tarjetas de artículos, submenús y barra de navegación |
| `--color-bg-dark` | `#000000` | Secciones de contraste destacado (Showcase técnico) |
| `--color-text-primary` | `#1D1D1F` | Títulos principales, navegación y cuerpo destacado |
| `--color-text-secondary` | `#6E6E73` | Subtítulos, descripciones, precios y metadatos |
| `--color-accent` | `#0071E3` | Enlaces interactivos, etiquetas superiores y botones primarios |
| `--color-accent-hover` | `#0077ED` | Estado `:hover` en botones primarios |
| `--color-border-subtle` | `#D2D2D7` | Líneas divisorias sutiles en cabecera, listas y footer |

---

## 4. Tipografía y Escala
- **Fuentes cargadas desde Google Fonts CDN:**
  - **Display / Títulos:** `'Plus Jakarta Sans'` (pesos `600`, `700`, `800`), con `letter-spacing` negativo (`-0.02em` a `-0.03em`).
  - **Cuerpo / UI:** `'Inter'` (pesos `400`, `500`, `600`).
- **Unidades:**
  - **Unidades absolutas (`px`):** Reservadas para contenedores estructurales (`1000px`–`2000px`), alturas de cabecera (`64px`), radios de borde (`20px`) y separaciones macro.
  - **Unidades relativas (`rem`, `em`, `%`):** Obligatorias para tamaños de fuente, paddings internos de botones/tarjetas e iconos.

---

## 5. Arquitectura Flexbox y Ancho Variable
- **Contenedor maestro (`.container-fluid-wide`):** Diseñado para escalar fluidamente en pantallas panorámicas de escritorio entre `1000px` y `2000px` (`max-width: 1680px` estándar y `2000px` en monitores ultra-wide `>= 1800px`).
- **Maquetación 100% Flexbox:**
  - `.header-flex`: Distribución horizontal con `justify-content: space-between`.
  - `.content-with-aside-flex`: Disposición lateral de catálogo (`flex: 1 1 70%`) y barra `<aside>` (`flex: 0 0 360px`).
  - `.articles-grid-flex`: Rejilla flexible (`flex-wrap: wrap`) de tarjetas `<article>` repetidas.

---

## 6. Iconografía y Componentes Interactivos
- **Google Material Symbols Outlined:** Iconos de interfaz, flechas de submenús, especificaciones y botón fijo inferior derecho (`position: fixed`).
- **Font Awesome 6:** Iconos vectoriales de redes sociales en el `<footer>`.
- **Menú CSS3 puro (`.css3-menu`):** Desplegables activados mediante `:hover` y `:focus-within` sin dependencias de JavaScript.
