# 🏢 ICA IMPORTS — Brand Brief

> Quiénes somos, qué vendemos, a quién le hablamos y cómo sonamos.

---

## 1. Identidad

| Campo | Valor |
|-------|-------|
| **Nombre legal** | ICA IMPORTS LLC |
| **Jurisdicción** | Florida, Estados Unidos |
| **Tipo de entidad** | Limited Liability Company |
| **Dirección registrada** | 1000 Brickell Avenue, Suite #715 PMB 153, Miami, FL 33131, USA |
| **Dirección comercial Stripe** | 1000 Brickell Avenue, Miami, Florida, 33131 (sin Suite ni PMB) |
| **Marca comercial** | Importa con Ashley |
| **Dominio** | importaconash.com |
| **Email corporativo** | soporte@importaconash.com |
| **Teléfono oficial** | +502 4747-7834 |

---

## 2. Modelo de negocio — SERVICIOS, no productos

ICA IMPORTS LLC **NO vende productos físicos**. Ofrece **dos tipos de servicios**:

### 2.1 Servicios logísticos
- Gestión completa del proceso de importación desde China hacia LATAM/Centroamérica
- Coordinación de compra en origen, control de calidad, consolidación o contenedor completo
- Flete marítimo, gestión aduanera en destino, desconsolidación
- El cliente es el comprador directo de la mercadería al fabricante (importador oficial de registro)
- ICA actúa exclusivamente como proveedor de servicios logísticos
- El cliente debe contar con registro vigente de importador en su país

### 2.2 Servicios educativos
- Programa formativo "Importa con Ashley — Academia"
- Contenido digital grabado + clases en vivo + acompañamiento + comunidad privada
- 90 días desde aplicación hasta primera importación recibida
- Procesado por Stripe (cuando se apruebe)

**Por qué importa la distinción servicios vs productos:**
1. Stripe rechaza LLCs US que parecen revender productos físicos sin nexus doméstico
2. Hacienda GT y US-IRS tratan distinto venta vs servicio
3. La copy debe reflejarlo siempre

---

## 3. Mercado y audiencia

### 3.1 Mercado atendido
- **América Latina y Centroamérica:** clientes finales
- México · Guatemala · Colombia · Perú (principalmente)
- **NO se ofrecen servicios a residentes de Estados Unidos**
- La LLC está registrada en Florida únicamente como entidad legal para operaciones internacionales

### 3.2 Perfil del cliente ideal
- Emprendedores/comerciantes con interés en importar de China
- Pueden ser principiantes (sin registro de importador) o ya operando
- Tienen capital para una primera importación (rango variable, USD)
- Buscan acompañamiento + reducir riesgo, no solo el flete
- Edad 25-50, urbanos, digitales, ya operan algún negocio

### 3.3 Pain points que resolvemos
- Miedo de perder dinero en su primera importación
- Falta de conocimiento sobre aduanas, navieras, sourcing
- No saben verificar fábricas en China
- Compraron antes y "se quemaron" (estafas, mercadería mala, problemas aduaneros)
- Quieren importar pero no saben "por dónde empezar"

---

## 4. Equipo

### 4.1 Fundadores

**Gabriel** — Cofundador & CEO
- Lidera operación logística y estrategia comercial
- Más de 5 años conectando importadores LATAM con fabricantes en China
- Tom: pragmatic, números, foco en cierre operativo

**Ashley** — Cofundadora & Mentora principal
- Cara comercial de la marca (de ahí "Importa con Ashley")
- Mentora principal del programa formativo
- Acompaña a alumnos desde registro de importador hasta primer contenedor
- Tono: cercana, didáctica, motivacional

### 4.2 Equipo operativo
- Agente de compras en China (incluido en el programa)
- Departamento del Éxito (acompañamiento alumnos)
- Equipo de logística (consolidación, aduanas, tracking)

---

## 5. Voz y tono

### 5.1 Principios
- **Profesional pero cercano** — somos B2B premium, no corporativo frío
- **Confianza por evidencia** — números reales (200+ importaciones, 5+ años, 99% satisfacción, <24h respuesta), no claims vacíos
- **Bilingüe nativo** — español neutro LATAM como base, EN para internacional, ZH para sourcing China
- **Storytelling de la ruta** — China → tu puerta es el viaje narrativo central
- **NUNCA usar "closer"** — usar "asesor" siempre que se hable del rol comercial

### 5.2 Promesa central
> **"Tu primera importación en 90 días."**
> Aprende a importar desde China con acompañamiento real. Programa + logística en un solo lugar.

### 5.3 CTA principal
> **"Aplicar al programa"** → form de Tally (`tally.so/r/xXZdev`) → llamada con asesor en <24h

---

## 6. Stack visual

### 6.1 Paleta (azul océano + navy)
| Token | Hex | Uso |
|-------|-----|-----|
| `sky-400` | #38bdf8 | Highlights, accents brillantes |
| `sky-500` | #0ea5e9 | **PRIMARY** — CTAs, links, eyebrows |
| `sky-600` | #0284c7 | Primary hover |
| `blue-600` | #2563eb | Gradient end stop |
| `navy-deep` | #0a1628 | Hero / footer backgrounds |
| `navy-mid` | #0e2338 | Layered backgrounds |
| `slate-900` | #0f172a | Overlays / texto dark |
| `[#eef1f6]` | — | Section bg claro |

### 6.2 Glass real
```css
bg-white/[0.04]          /* MUY translúcida */
backdrop-blur-2xl        /* blur fuerte */
border border-white/[0.08]
shadow-[0_8px_32px_rgba(0,0,0,0.12),inset_0_1px_0_rgba(255,255,255,0.1)]
```

### 6.3 Tipografía
- **Heading:** Sora (Google Fonts) — geométrica, moderna, weights 400-900
- **Body:** Inter (Google Fonts) — versátil, legibilidad perfecta, weights 400-800
- **Cargar via:** `<link>` a Google Fonts en `index.html`

### 6.4 Aesthetic target
- Apple keynote × Stripe × Linear
- Glass morphism REAL (no `bg-white/60` plano)
- Gradient mesh animado de fondo
- Scroll-driven motion (Framer Motion + GSAP)
- Sora bold para headlines, Inter para body
- Premium B2B sin ser frío

---

## 7. Stripe compliance — qué cumplir

| Requisito Stripe | Cumplido por |
|------------------|--------------|
| Producto/servicio claro | Sección 3 T&C + landing "Programa" |
| Sección Nosotros con socio + nombre + **foto real** + descripción | Cards Gabriel + Ashley (pendiente foto real) |
| T&C, Privacidad, Reembolsos visibles | Footer → `/terminos` con anchors `#privacidad` y `#reembolsos` |
| Nombre LLC en footer | `© 2026 ICA IMPORTS. Todos los derechos reservados.` |
| Cláusula chargeback no restrictiva | Sección 7.11 T&C (ya suavizada) |
| Teléfono consistente | `+502 4747-7834` en footer + T&C sección 18 |

**Lo único pendiente para Stripe:** reemplazar avatares de iniciales por **fotos reales** de Gabriel y Ashley en la sección Nosotros. Ya tenemos las 6 fotos HD de Ashley (ver [`ASSETS_INVENTORY.md`](./ASSETS_INVENTORY.md)).

---

## 8. Diferenciador vs competencia

| Diferenciador | Cómo se nota |
|---------------|---------------|
| **Mentoría + logística en uno** | No solo te enseñamos, tu primera importación VIAJA con nuestro equipo detrás |
| **Agente de compras en China incluido** | No tenés que buscar fábrica solo, cotizamos por vos |
| **El cliente es el importador oficial** | Aprendés haciendo, no dependés de nosotros para siempre |
| **Acompañamiento 1:1 con Ashley** | Pasos clave del proceso son con ella personalmente |
| **Departamento del Éxito** | Equipo que te sigue desde el día 1 |
| **Comunidad privada** | Importadores que ya pasaron por el programa |

---

## 9. Mensajes clave para landing

### 9.1 Headline principal
> **"Tu primera importación en 90 días."**
> en gradient `sky-400 → blue-600`

### 9.2 Subtítulos por sección
- **Programa:** "Mentoría práctica: no terminás con un diploma, terminás con tu producto importado"
- **Acompañamiento:** "Nunca importás solo"
- **Logística:** "Tu carga, de China a tu puerta"
- **Mapa:** "La misma ruta que recorrerá tu primera importación"
- **Nosotros:** "Las personas detrás de ICA IMPORTS y del programa Importa con Ashley"

### 9.3 Social proof
- 200+ importaciones completadas
- 5+ años de experiencia
- 99% satisfacción
- <24h tiempo de respuesta

### 9.4 Navieras con las que trabajamos
Maersk · MSC · CMA CGM · COSCO · Evergreen · ONE · Hapag-Lloyd · Yang Ming · HMM · ZIM

---

## 10. Lo que NO queremos en la landing

- ❌ Imágenes stock genéricas (mostrar barcos genéricos)
- ❌ Fotos de "personas felices" estilo iStock
- ❌ Caras AI-generated que parezcan fake (riesgo Stripe)
- ❌ Lenguaje hyper-corporate o frío
- ❌ Botones planos sin profundidad
- ❌ Cards `bg-white/60` planas — necesitamos glass REAL
- ❌ Animaciones gimmicky que no aporten contenido
- ❌ Auto-play de música/sonido
- ❌ Pop-ups intrusivos

---

*Generado 2026-06-12 — versión 1.0*
