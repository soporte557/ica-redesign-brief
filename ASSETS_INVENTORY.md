# 🎬 ICA IMPORTS — Inventario de Assets Visuales

> Assets generados con Higgsfield AI listos para reutilizar en el rediseño. Todos están alojados públicamente en CloudFront de Higgsfield.

**Última actualización:** 2026-06-12
**Plan Higgsfield:** Ultimate
**Créditos consumidos hasta ahora:** ~403 de 1200

---

## 1. 🎥 Videos hero generados (3 variantes)

Todos generados con **Seedance 2.0**, 6 segundos, 1080p, 16:9, golden hour cinematic palette.

### Hero A — Cinematográfico Golden Hour 🌅
> *Drone aéreo de portacontenedores en Shanghai a la hora dorada, contenedores siendo izados, niebla volumétrica.*
> **Vibe:** documental National Geographic / Maersk corporate spot

▶️ https://d8j0ntlcm91z4.cloudfront.net/user_39Lk9t0nfRfUGvwPZorO79xTA3q/hf_20260612_211336_232645f3-ff68-4d98-bc8f-66c32e47534a.mp4

### Hero B — Tech Futurista Cyan 💎
> *Macro de contenedores transformándose en río de luz cruzando un globo 3D, China→LATAM en cyan eléctrico.*
> **Vibe:** Apple keynote / Stripe homepage

▶️ https://d8j0ntlcm91z4.cloudfront.net/user_39Lk9t0nfRfUGvwPZorO79xTA3q/hf_20260612_211341_4eb44606-f055-4d6e-9919-d98906cce846.mp4

### Hero C — Mapa Marítimo Animado 🗺️
> *Mapa 3D mundial estilo data-viz, rutas Shanghai/Ningbo/Shenzhen → puertos LATAM iluminándose progresivamente en cyan, container dots viajando con light trails.*
> **Vibe:** Bloomberg / FT documentary

▶️ https://d8j0ntlcm91z4.cloudfront.net/user_39Lk9t0nfRfUGvwPZorO79xTA3q/hf_20260612_211345_d1865090-dc85-49a0-882f-6fa803fa73bf.mp4

---

## 2. 🎬 Video multi-shot secuencia logística (15s)

Generado con **Cinematic Studio Video 3.5**, 5 shots de 3s, multi-shot mode.

**Shots:**
1. Aerial drone barco container saliendo de Shanghai (golden hour)
2. Match cut a aerial top-down camión logística blanco en highway
3. Match cut a aerial top-down avión DHL en vuelo
4. Rotación 90° a interior, mujer en oficina Miami mirando avión por ventana
5. Mujer se gira a cámara con sonrisa confident

> ⚠️ Mujer en shots 4-5 es genérica (NO Ashley). Pendiente reemplazar esos 6 segundos con clip generado usando Soul ID de Ashley + frame anchor para transición fluida.

▶️ https://d8j0ntlcm91z4.cloudfront.net/user_39Lk9t0nfRfUGvwPZorO79xTA3q/hf_20260612_224837_8d4d33ee-47f5-467c-84bb-da9ae6712184.mp4

---

## 3. 📸 Imagen "anchor" de Ashley (Soul ID)

Generada con **soul_cinematic** usando el Soul ID entrenado de Ashley.

> Ashley en oficina Miami high-rise con skyline Brickell detrás, sonrisa cálida confident, blusa cream, golden hour rim light. Cinematic 8K magazine portrait quality.

🖼️ https://d8j0ntlcm91z4.cloudfront.net/user_39Lk9t0nfRfUGvwPZorO79xTA3q/hf_20260612_221648_5ebad145-898b-439d-87a2-654161e6435d.png

*Local: `public/ashley-soul-test.png`*

---

## 4. 👤 Soul ID de Ashley — para reuso

| Campo | Valor |
|-------|-------|
| **Nombre** | Ashley |
| **Modelo** | soul-cinematic |
| **Reference ID** | `8fb58e0b-a5fa-415f-8d08-14b57c0b8600` |
| **Fotos usadas** | 6 fotos HD (2160×3216) |
| **Estado** | ✅ Entrenado y listo |

**Para usar en futuras generaciones:**
```bash
higgsfield generate create soul_cinematic \
  --soul-id 8fb58e0b-a5fa-415f-8d08-14b57c0b8600 \
  --aspect_ratio 16:9 \
  --quality 2k \
  --prompt "Ashley [describir escena]"
```

---

## 5. 📷 Fotos HD originales de Ashley (upscaled a 2K)

6 fotos en 2160×3216, listas para usar como:
- Source para entrenar nuevos Souls
- Referencia visual (`--start-image` o `--image`) en generaciones de video
- Card de equipo en sección Nosotros (foto real, Stripe-friendly)

*Ubicación local:* `C:/Users/Victus i7/Pictures/SOUL ID ASHLEY HD/`

| # | Archivo | Tamaño |
|---|---------|--------|
| 01 | ashley_01_HD.png | 7.3 MB |
| 02 | ashley_02_HD.png | 7.5 MB |
| 03 | ashley_03_HD.png | 7.8 MB |
| 04 | ashley_04_HD.png | 14 MB |
| 05 | ashley_05_HD.png | 14 MB |
| 06 | ashley_06_HD.png | 13 MB |

> Las fotos NO están versionadas en el repo (pesan demasiado para git). Si Claude Design necesita verlas, abrir archivos locales o consultar a Oscar para subir a un bucket público.

---

## 6. 🎞️ Pipeline de video pendiente

**Carpeta:** `video-pipeline/` (NO versionada, solo local)

### Archivos generados:
| Archivo | Tamaño | Descripción |
|---------|--------|-------------|
| `01_video_sin_ashley.mp4` | 15 MB | Video multi-shot completo (15s, mujer genérica) |
| `02_clip_shots_1_3.mp4` | 8.5 MB | Solo primeros 9s (barco → camión → avión) |
| `frame_at_9.0s.jpg` | 122 KB | Frame anchor del último segundo del avión |

**Plan pendiente:**
1. Generar Seedance 2.0 6s con `--start-image=frame_at_9.0s` + `--image=ashley_01_HD` (54 créditos)
2. Concatenar `02_clip_shots_1_3.mp4` + nuevo clip con crossfade 0.3s usando ffmpeg
3. Resultado: video final 15s con Ashley REAL en shots 4-5

> ⚠️ El intento anterior falló con HTTP 502 de Higgsfield (54 créditos perdidos sin video). Pausado hasta replantear.

---

## 7. 🎨 Modelos Higgsfield más útiles para este proyecto

| Modelo | Para qué |
|--------|----------|
| `seedance_2_0` | Video cinematográfico 4-15s, soporta `--start-image` + `--image`, multi-shot capable |
| `cinematic_studio_video_3_5` | Cinema-grade, soporta multi_shots + multi_prompt explícito |
| `soul_cinematic` | Imagen estática con Soul ID (cara real de Ashley) |
| `bytedance_image_upscale` | Upscale fotos a 2K/4K (2 créditos cada una) |
| `gpt_image_2` | Imagen general high-fidelity, banners, texto sobre imagen |

---

## 8. 🌐 URLs públicas en producción (futuras)

Cuando hagamos deploy del rediseño, vamos a subir assets propios a MinIO del VPS bajo:
- Path: `files.importaconash.com/landing-assets/`
- Estos serán URLs canónicas que no dependen de CloudFront de Higgsfield

Por ahora, **usar las URLs de Higgsfield directamente** que están vivas y accesibles.

---

*Generado 2026-06-12 — versión 1.0*
