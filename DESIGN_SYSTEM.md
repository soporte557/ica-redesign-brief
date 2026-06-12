# 🎨 ICA IMPORTS — Design System

> Sistema de diseño centralizado. Cualquier landing nueva del ecosistema ICA debe consumir desde acá para mantener coherencia.

**Última actualización:** 2026-06-12
**Branch:** `redesign-2026`

---

## 1. Brand Identity

### Voz y tono
- **Profesional pero cercano** — somos B2B premium, no corporativo frío
- **Confianza por evidencia** — números reales, no claims vacíos
- **Bilingüe nativo** — español neutro LATAM como base, EN para internacional, ZH para sourcing China

### Marca legal vs comercial
- **Entidad legal:** `ICA IMPORTS LLC` (Florida, Brickell)
- **Marca comercial:** `Importa con Ashley`
- **Footer copyright:** siempre `ICA IMPORTS`
- **Branding visual del producto:** puede usar `Importa con Ashley` o `ICA IMPORTS`

---

## 2. Color Tokens

### Paleta principal — Azul océano

| Token | Valor | Uso |
|-------|-------|-----|
| `sky-400` | `#38bdf8` | Acentos brillantes, highlights, gradient stops |
| `sky-500` | `#0ea5e9` | **Primary** — CTAs, links, eyebrows |
| `sky-600` | `#0284c7` | Hover de primary |
| `blue-600` | `#2563eb` | Gradient stop (con sky-500) |
| `blue-900` | `#1e3a8a` | Texto sobre fondos claros premium |

### Neutros — Glass real

| Token | Valor | Uso |
|-------|-------|-----|
| `slate-900` | `#0f172a` | Footer, dark sections, hero overlays |
| `[#0a1628]` | navy custom | Hero backgrounds, CTA final |
| `[#0e2338]` | navy custom | Layered backgrounds |
| `[#eef1f6]` | gris azulado | Background de secciones |
| `gray-900` | `#111827` | Texto principal sobre claro |
| `gray-600` | `#4b5563` | Texto secundario |
| `gray-400` | `#9ca3af` | Texto terciario / placeholders |

### Glass — Translucencia real (el corazón del rediseño)

| Token | Valor | Uso |
|-------|-------|-----|
| `bg-white/[0.04]` | rgba(255,255,255,0.04) | Cards sobre fondo oscuro — glass profundo |
| `bg-white/[0.08]` | rgba(255,255,255,0.08) | Cards hover |
| `bg-white/60` | actual — demasiado opaco | **REEMPLAZAR** en rediseño |
| `border-white/[0.08]` | rgba(255,255,255,0.08) | Bordes glass sutil |
| `border-white/[0.12]` | rgba(255,255,255,0.12) | Bordes glass marcado |

### Sombras — Profundidad real

```css
/* Glass card moderna */
shadow-[0_8px_32px_rgba(0,0,0,0.12),inset_0_1px_0_rgba(255,255,255,0.1)]

/* Glass card sobre dark */
shadow-[0_24px_48px_-12px_rgba(0,0,0,0.6),inset_0_1px_0_rgba(255,255,255,0.06)]

/* Lift on hover */
shadow-[0_32px_64px_-16px_rgba(14,165,233,0.3),inset_0_1px_0_rgba(255,255,255,0.12)]

/* Botón primary glow */
shadow-lg shadow-sky-500/30 hover:shadow-sky-500/45
```

---

## 3. Tipografía

### Familias
- **Heading:** `font-heading` (Inter o similar, ya configurada en Tailwind)
- **Body:** sistema default (sans-serif)
- **Monospace:** solo para números técnicos (códigos rastreo, IDs)

### Escalas

| Token | Mobile | Desktop | Uso |
|-------|--------|---------|-----|
| Hero H1 | `text-5xl` | `text-7xl/8xl` | Título principal del hero |
| Section H2 | `text-3xl` | `text-5xl` | Títulos de sección |
| Card H3 | `text-xl` | `text-2xl` | Títulos de cards |
| Body | `text-sm/base` | `text-base/lg` | Párrafos |
| Eyebrow | `text-sm` | `text-sm` | Pre-título, uppercase, `tracking-[0.15em]` |

### Pesos
- `font-extrabold` (800) — Hero H1, H2 principales
- `font-bold` (700) — Cards, énfasis
- `font-semibold` (600) — Subtítulos, CTAs
- `font-medium` (500) — Body con énfasis
- `font-normal` (400) — Body default

---

## 4. Spacing y Layout

### Containers
- `max-w-5xl` — secciones estándar
- `max-w-6xl` — footer, secciones amplias
- `max-w-2xl` — FAQ, contenido legal
- Padding horizontal: `px-4 md:px-6`

### Vertical rhythm
- Padding section: `py-14 md:py-24` (estándar) / `py-14 md:py-32` (hero)
- Gap entre secciones: implícito por el padding
- Gap entre cards: `gap-5 md:gap-6`

### Border radius
- Cards principales: `rounded-2xl`
- Cards prominentes: `rounded-3xl`
- Botones: `rounded-2xl`
- Avatars: `rounded-full`

---

## 5. Componentes core

Documentar el código real una vez refactorizado en el rediseño. Lista esperada:

- `<GlassCard variant="light|dark" />` — wrapper con glass real
- `<Hero />` — con asset de fondo (Higgsfield)
- `<FeatureCard />` — para sección programa
- `<MemberCard />` — para sección Nosotros
- `<StatCounter />` — números animados
- `<FAQAccordion />`
- `<NavBar variant="floating|sticky" />`

---

## 6. Animaciones y motion

### Principios
- **Sutiles, no distracción** — entran cuando importan, no permanentes
- **60fps siempre** — solo `transform` y `opacity`, no layout-thrashing
- **Honran `prefers-reduced-motion`** — si el usuario lo pide, off

### Inventario actual
- `AnimatedCounter` — números 0→target on viewport
- Hover lift en cards (`hover:-translate-y-1`)

### Por agregar (rediseño)
- Scroll-driven reveal (Framer Motion o CSS scroll-timeline)
- Gradient mesh animado en hero (lento, 15-20s loop)
- Cursor follow en hero (gradient sigue al mouse)
- Hero video loop (asset Higgsfield)
- Parallax sutil en background sections

---

## 7. Assets visuales — Higgsfield brand kit

### Estilo visual de referencia
- **Aesthetic:** Apple keynote × Stripe × Linear
- **Lighting:** golden hour OR cool blue cinema
- **Color grading:** teal-and-orange shifted to cyan-dominant
- **Realism:** hyper-realistic 8K, no AI-obvious tells
- **Composition:** geometric, premium, lots of negative space

### Catálogo de assets necesarios
Ver `/proyectos/cotizaciones-app/ASSETS_INVENTORY.md` (a crear).

### Prompt base reutilizable
```
[ESCENA ESPECÍFICA]. Cinematic 8K, hyper-realistic, cool cyan-blue dominant
color grading with subtle teal-orange contrast. Volumetric atmosphere,
soft golden-hour rim lighting from the side. Premium tech aesthetic —
Apple keynote × Stripe × Linear. Lots of negative space. 16:9.
```

### Modelos preferidos
- **Imagen estática:** GPT Image 2 (default) o Nano Banana Pro (character work)
- **Hero animado:** Seedance 2.0 (4-12s loops cinematográficos)
- **Hero multi-shot:** Cinematic Studio Video 3.5 (con multi_shots para secuencias)
- **Soul training:** Bytedance Image Upscale primero (2 créditos cada foto) → Soul Cinematic

### Souls entrenados
| Nombre | Reference ID | Modelo | Fecha | Uso |
|--------|--------------|--------|-------|-----|
| Ashley | `8fb58e0b-a5fa-415f-8d08-14b57c0b8600` | soul-cinematic | 2026-06-12 | Hero video + secciones con su cara |

> Para usar en generaciones: `higgsfield generate create soul_cinematic --soul-id <ref_id> --prompt "..."` o `cinematic_studio_video_3_5 --soul-id <ref_id> ...`

---

## 8. i18n — multidioma

- 3 idiomas: `es` (default), `en`, `zh`
- Stack: `react-i18next` con archivos en `src/i18n/locales/{lang}.json`
- **Regla absoluta:** ninguna copy hardcodeada en JSX. Todo va por `t('key')`.
- Estructura: `landing.<section>.<element>` para landing pública.

---

## 9. Stripe compliance — qué NO romper

| Requisito | Cumplido por | NO modificar |
|-----------|-------------|--------------|
| Producto/servicio claro | Sección 3 T&C + landing "Programa" | Mantener wording de "servicios", no "productos" |
| Sección Nosotros con socio + foto | `#nosotros` Landing4.jsx + Stripe-pending fotos reales | NO usar avatares iniciales en el deploy final |
| T&C, Privacidad, Reembolsos | `/terminos` con anchors `#privacidad` y `#reembolsos` | NO eliminar secciones del documento legal |
| Nombre LLC en footer | `© 2026 ICA IMPORTS` en Landing4.jsx | NO cambiar a marca comercial |
| Cláusula chargeback no restrictiva | Sección 7.11 suavizada | NO restaurar redacción obligatoria |
| Teléfono consistente | `+502 4747-7834` en footer + sección 18 T&C | NO usar otros números |

---

## 10. Roadmap del rediseño

### Fase 1 — Foundation (rama actual)
- [x] Branch `redesign-2026` creado
- [x] DESIGN_SYSTEM.md (este archivo)
- [ ] ASSETS_INVENTORY.md con lista exhaustiva de assets a generar
- [ ] Auth Higgsfield CLI

### Fase 2 — Asset generation
- [ ] Hero principal (3 variantes con Seedance 2.0)
- [ ] Backgrounds secciones (5-8 imágenes con GPT Image 2)
- [ ] Mapa marítimo cinematográfico
- [ ] Detalles producto/logística
- [ ] Soul-IDs Gabriel + Ashley (opcional, requiere fotos)

### Fase 3 — Layout en Claude Design
- [ ] Onboarding del design system en Claude Design (linkear repo)
- [ ] Prototipo nuevo de Landing en canvas
- [ ] Variantes A/B del hero
- [ ] Handoff bundle a Claude Code

### Fase 4 — Integración
- [ ] Implementar nuevo Landing4.jsx en rama
- [ ] Migrar todos los strings nuevos a i18n es/en/zh
- [ ] Preview server + screenshots de control
- [ ] Tests visuales: mobile + desktop + dark mode

### Fase 5 — Deploy
- [ ] Merge `redesign-2026` → `master`
- [ ] Build + deploy al VPS
- [ ] Verificación externa
- [ ] Rollback ready

---

## 11. Cómo usar este design system

### Para una landing nueva del ecosistema ICA (futura)
1. Linkear el repo `soporte557/web-dev` en Claude Design
2. Claude Design auto-importa este DESIGN_SYSTEM.md
3. Usar componentes core (sección 6) como bloques
4. Generar assets nuevos con Higgsfield usando el prompt base (sección 7)
5. Handoff a Claude Code para integración

### Para iterar sobre la landing actual
1. Trabajar siempre en una rama feature (`feat/<descripción>`)
2. Cualquier cambio de token (color, sombra) actualiza ESTE archivo + Tailwind config
3. Cualquier componente nuevo se agrega a la sección 6
4. Cualquier asset nuevo se agrega a ASSETS_INVENTORY.md
