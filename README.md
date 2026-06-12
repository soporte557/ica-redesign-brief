# ICA IMPORTS — Redesign Brief

> Repositorio con el **brand brief, design system y assets visuales** para el rediseño de la landing pública de [importaconash.com](https://importaconash.com) — la mentoría de importación China → Latinoamérica de Importa con Ashley (entidad legal ICA IMPORTS LLC, Florida).

Este repo es **público y autocontenido** — está pensado para linkear desde [Claude Design](https://claude.ai/design), agencias de diseño, o cualquier herramienta que necesite el contexto completo del proyecto sin acceder al código del producto.

---

## 📚 Documentos principales

| Archivo | Para qué |
|---------|----------|
| **[BRAND_BRIEF.md](./BRAND_BRIEF.md)** | TL;DR del proyecto + identidad legal/comercial + paleta + tipografía + estructura actual + qué modernizar + restricciones Stripe + roadmap |
| **[DESIGN_SYSTEM.md](./DESIGN_SYSTEM.md)** | Tokens detallados (colores, sombras, tipografía, spacing) + componentes core + Souls entrenados |
| **[ASSETS_INVENTORY.md](./ASSETS_INVENTORY.md)** | Catálogo completo de assets visuales con URLs externas |
| **[public/brand-preview.html](./public/brand-preview.html)** | HTML standalone con todo el design system renderizado en vivo |

---

## 🎨 Assets visuales incluidos

### En `/public/`
- `brand-preview.html` — design system completo renderizado (Tailwind CDN + Sora/Inter)
- `clip_shots_1_3.mp4` — clip cinematográfico de 9s (barco Shanghai → camión → avión DHL)
- `ashley-soul-test.png` — imagen anchor de Ashley en oficina Miami (Soul Cinematic)
- `frame_at_*.jpg` (4 frames) — anchors extraídos para transiciones futuras

### En `/assets/team/`
- `ashley_real_01.png` — foto real HD de Ashley para sección Nosotros (Stripe-compliant)

---

## 🚀 Cómo usarlo desde Claude Design

1. Abrí [claude.ai/design](https://claude.ai/design)
2. **Create new Prototype** → modo **High fidelity**
3. **Connect repository** → pegá: `https://github.com/soporte557/ica-redesign-brief`
4. Claude Design auto-lee `BRAND_BRIEF.md` y tiene todo el contexto
5. Prompt sugerido:
   ```
   Rediseñá la landing pública siguiendo el BRAND_BRIEF.md.
   Stack target: React 19 + Tailwind 3.4 + react-i18next.
   Mantené Sora + Inter, paleta sky/blue océano, glass REAL
   (bg-white/[0.04] backdrop-blur-2xl, no el bg-white/60 actual),
   sombras profundas multi-capa. Animaciones scroll-driven estilo
   Apple/Stripe (Framer Motion). Hero scroll-driven con el video
   /public/clip_shots_1_3.mp4 (cada segundo = 11% de scroll).
   Mostrame 2 variantes del hero. NO toques copy ni i18n, solo
   lo visual.
   ```
6. Iterá hasta que esté
7. **Share → Send to Claude Code** → entregame el handoff bundle

---

## 🧊 TL;DR del proyecto

- **Negocio:** mentoría + servicios logísticos China → LATAM (NO productos físicos)
- **Marca legal:** ICA IMPORTS LLC (Miami, Florida) · **Marca comercial:** Importa con Ashley
- **Stack actual:** React 19 + Vite + Tailwind 3.4 + react-i18next (es/en/zh)
- **Lo que querés modernizar:** glass real, scroll-driven animations, gradient mesh, tipografía cargada de verdad, cards con hover 3D
- **Hero objetivo:** video cinematográfico de 15s (barco → camión → avión → Ashley en oficina → Ashley sonríe) reproducido como scroll-driven canvas estilo Apple iPhone

Ver detalle completo en [BRAND_BRIEF.md](./BRAND_BRIEF.md).

---

## 📦 Repo principal del producto (privado)

El código de la landing actual vive en: `soporte557/web-dev` (privado, branch `redesign-2026`). Este repo público es solo el brief para colaborar con herramientas externas.
