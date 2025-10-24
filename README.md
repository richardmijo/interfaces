# GUÍA DE REFERENCIA RÁPIDA
## UX/UI y Optimización de Imágenes Digitales

**Documento de Consulta Profesional**  
Ingeniería en Tecnologías de la Información  
Versión 1.0 - 2024

---

## 📚 CÓMO USAR ESTA GUÍA

Esta guía es tu herramienta de consulta rápida cuando diseñes interfaces o trabajes con imágenes digitales. Está organizada en secciones independientes - ve directamente a lo que necesites.

**Símbolos usados:**
- ✅ Buena práctica
- ❌ Error común
- ⚠️ Precaución importante
- 💡 Tip profesional
- 🔧 Herramienta recomendada
- 📐 Especificación técnica

---

## SECCIÓN 1: PRINCIPIOS UX/UI ESENCIALES

### 1.1 Las 10 Heurísticas de Nielsen (Versión Acción)

| # | Heurística | En la Práctica | Ejemplo Concreto |
|---|------------|----------------|------------------|
| **1** | **Visibilidad del estado** | Siempre muestra qué está pasando | Barra de progreso al subir archivo |
| **2** | **Lenguaje del usuario** | Habla como humano, no como robot | "Enviar mensaje" no "Ejecutar transmisión" |
| **3** | **Control del usuario** | Permite deshacer fácilmente | Botón "Deshacer" visible, Ctrl+Z funcional |
| **4** | **Consistencia** | Mismo patrón = misma función | Botón "X" siempre cierra en esquina superior derecha |
| **5** | **Prevención de errores** | Diseña para evitar problemas | Confirmación antes de eliminar permanentemente |
| **6** | **Reconocer > Recordar** | Muestra opciones, no las ocultes | Dropdown con opciones vs campo de texto libre |
| **7** | **Flexibilidad** | Atajos para expertos | Ctrl+S para guardar además del botón |
| **8** | **Diseño minimalista** | Solo lo necesario | Sin decoración que no comunica nada |
| **9** | **Buenos mensajes de error** | Claro, específico, con solución | "Email inválido. Debe contener @" |
| **10** | **Ayuda accesible** | Disponible pero no intrusiva | Ícono "?" discreto pero fácil de encontrar |

💡 **Tip:** Imprime esta tabla y tenla en tu escritorio al diseñar interfaces.

---

### 1.2 Jerarquía Visual: La Regla del Orden

**Principio:** El ojo sigue este orden de prioridad visual:

```
1. TAMAÑO        ████████████  (Grande primero)
2. CONTRASTE     ████░░░░░░░░  (Alto contraste destaca)
3. COLOR         🔴 > 🔵 > ⚪  (Cálidos antes que fríos)
4. POSICIÓN      ↖ → ↘        (Superior izquierda primero)
5. ESPACIADO     [ espacio ]   (Aislamiento = importancia)
```

**[IMAGEN SUGERIDA: Mockup mostrando jerarquía visual con anotaciones]**

**Aplicación práctica:**

✅ **Título:** 32-48px, negrita, color primario
✅ **Subtítulo:** 18-24px, peso normal, gris oscuro
✅ **Cuerpo:** 16px, peso normal, gris medio
✅ **Botón primario:** Color vibrante, elevación/sombra
✅ **Botón secundario:** Outline o color neutral

---

### 1.3 Ley de Fitts: Diseño de Botones

**Fórmula:** Tiempo de clic = a + b × log₂(Distancia/Tamaño + 1)

**En español:** Botones grandes y cercanos = más rápidos de usar

**Tamaños mínimos recomendados:**

| Dispositivo | Tamaño Mínimo | Ideal |
|-------------|---------------|-------|
| **Desktop** | 32×32px | 44×44px |
| **Tablet** | 44×44px | 48×48px |
| **Móvil** | 44×44px | 56×56px |

📐 **Regla de oro:** 48×48px funciona universal en todos los dispositivos

⚠️ **Zonas críticas en móvil:**

```
┌─────────────────┐
│  [difícil]      │ ← Esquinas superiores
│                 │
│   [fácil]       │ ← Centro y tercio inferior
│                 │
│  [óptimo]       │ ← Zona del pulgar (tercio inferior)
└─────────────────┘
```

**[IMAGEN SUGERIDA: Mapa de calor de zonas de alcance del pulgar en smartphone]**

---

### 1.4 Contraste de Color: Cumplir WCAG

**Estándar WCAG 2.2 - Ratios mínimos:**

| Tipo de Contenido | Nivel AA | Nivel AAA |
|-------------------|----------|-----------|
| **Texto normal** (<18pt) | 4.5:1 | 7:1 |
| **Texto grande** (≥18pt o ≥14pt bold) | 3:1 | 4.5:1 |
| **Componentes UI** (botones, íconos) | 3:1 | - |

🔧 **Herramientas para verificar:**
- WebAIM Contrast Checker (online)
- Stark Plugin (Figma/Sketch)
- Chrome DevTools > Accessibility

**Ejemplos prácticos:**

✅ **Pasa:** #333333 sobre #FFFFFF = 12.6:1
✅ **Pasa:** #767676 sobre #FFFFFF = 4.5:1
❌ **Falla:** #AAAAAA sobre #FFFFFF = 2.3:1

💡 **Truco rápido:** Si entrecierras los ojos y no puedes leer el texto, el contraste es insuficiente.

---

### 1.5 Espaciado: El Sistema de 8px

**Principio:** Usa múltiplos de 8px para todo espaciado e dimensiones.

**Escala recomendada:**

```
4px   → Espaciado mínimo (entre ícono y texto)
8px   → Espaciado pequeño (padding interno de botones)
16px  → Espaciado estándar (entre elementos relacionados)
24px  → Espaciado medio (entre secciones relacionadas)
32px  → Espaciado grande (entre secciones diferentes)
48px  → Espaciado extra grande (separación mayor)
64px+ → Espaciado de layout (márgenes de página)
```

**¿Por qué 8px?** Es divisible por 2, 4, y 8 - funciona perfectamente en pantallas 1×, 2× (Retina), y 4× sin subpíxeles.

---

## SECCIÓN 2: RASTER vs VECTOR - ÁRBOL DE DECISIÓN

### 2.1 Diagrama de Decisión Rápida

```
¿Qué tipo de imagen necesitas?
│
├─→ ¿Es fotografía o imagen compleja con gradientes?
│   └─→ SÍ → RASTER (JPEG/WebP)
│
├─→ ¿Necesitas transparencia + colores planos?
│   └─→ SÍ → RASTER (PNG/WebP)
│
├─→ ¿Es logo, ícono o ilustración simple?
│   └─→ SÍ → VECTOR (SVG)
│
├─→ ¿Necesitas escalar a múltiples tamaños?
│   └─→ SÍ → VECTOR (SVG, AI, EPS)
│
└─→ ¿Necesitas editar píxeles individualmente?
    └─→ SÍ → RASTER (PSD, TIFF)
```

---

### 2.2 Tabla Comparativa: Raster vs Vector

| Característica | RASTER | VECTOR |
|----------------|--------|--------|
| **Composición** | Matriz de píxeles | Fórmulas matemáticas |
| **Escalabilidad** | ❌ Pixelación al ampliar | ✅ Infinita sin pérdida |
| **Tamaño archivo** | Grande (especialmente alta res) | Pequeño |
| **Mejor para** | Fotografías, texturas complejas | Logos, iconos, ilustraciones |
| **Edición** | Pixel a pixel | Formas y trayectorias |
| **Impresión** | Necesita alta resolución (300 DPI) | Perfecto a cualquier tamaño |
| **Web** | Predominante | Ideal para gráficos |
| **Detalle de color** | Millones de colores, gradientes sutiles | Colores planos, límites definidos |

**[IMAGEN SUGERIDA: Comparación visual de un logo raster vs vector al ampliar 400%]**

---

### 2.3 Formatos Raster: ¿Cuál Usar?

| Formato | Cuándo Usarlo | Características | Tamaño Típico |
|---------|---------------|-----------------|---------------|
| **JPEG** | Fotografías para web | Lossy, sin transparencia, millones de colores | Pequeño-Medio |
| **PNG-8** | Gráficos simples, GIF replacement | Lossless, 256 colores, transparencia binaria | Pequeño |
| **PNG-24** | Gráficos con transparencia gradual | Lossless, millones de colores, canal alfa | Grande |
| **WebP** | TODO (fotografías + gráficos) | Lossy/Lossless, transparencia, mejor compresión | Más pequeño que JPEG/PNG |
| **AVIF** | Fotografías de nueva generación | Mejor compresión que WebP, soporte creciente | Muy pequeño |
| **GIF** | Animaciones simples (legado) | 256 colores, animación, transparencia binaria | Variable |
| **TIFF** | Archivos maestros, impresión | Sin compresión o lossless, máxima calidad | Muy grande |

**Decisión simplificada para web 2024:**

```
FOTOGRAFÍAS → WebP (con fallback JPEG)
GRÁFICOS CON TRANSPARENCIA → WebP o PNG-24
ICONOS SIMPLES → SVG (vector) preferible
ANIMACIONES → WebP animado o video MP4
```

💡 **Implementación con fallback:**

```html
<picture>
  <source srcset="imagen.avif" type="image/avif">
  <source srcset="imagen.webp" type="image/webp">
  <img src="imagen.jpg" alt="Descripción">
</picture>
```

---

### 2.4 Formatos Vector: ¿Cuál Usar?

| Formato | Cuándo Usarlo | Ventajas | Limitaciones |
|---------|---------------|----------|--------------|
| **SVG** | Web, iconos, logos, ilustraciones | Nativo en browsers, editable con código, animable con CSS/JS | No para fotos |
| **AI** | Trabajo profesional en Illustrator | Estándar industria diseño, todas las funciones | Propietario Adobe |
| **EPS** | Impresión profesional | Universal en imprentas | Formato antiguo |
| **PDF** | Documentos con vectores + texto | Multiplataforma, puede incluir raster | Puede ser pesado |

**Para proyectos web:** SVG es la respuesta el 99% del tiempo.

---

## SECCIÓN 3: RESOLUCIÓN Y OPTIMIZACIÓN

### 3.1 El Mito del 72 DPI (PPI)

⚠️ **MITO:** "Las imágenes web deben ser 72 DPI"

✅ **REALIDAD:** Para pantallas, **solo importan las dimensiones en píxeles** (ancho × alto).

**PPI/DPI solo importa para impresión:**

| Uso | PPI/DPI Necesario |
|-----|-------------------|
| **Pantalla (web/apps)** | Irrelevante - solo píxeles absolutos importan |
| **Impresión calidad estándar** | 150-200 DPI |
| **Impresión calidad profesional** | 300 DPI |
| **Impresión gran formato (valla)** | 72-150 DPI (se ve desde lejos) |

**Ejemplo práctico:**

Una imagen de 1000×1000px ocupa **exactamente el mismo espacio** en pantalla si sus metadatos dicen:
- 72 PPI
- 300 PPI
- 600 PPI

El navegador **ignora** ese valor. Solo lee las dimensiones en píxeles.

---

### 3.2 Dimensiones Recomendadas 2024-2025

**Para sitios web responsive:**

| Tipo de Imagen | Dimensión Base | Dimensión @2x (Retina) | Peso Máximo |
|----------------|----------------|------------------------|-------------|
| **Hero/Banner full-width** | 1920×1080px | 2880×1620px | 200-300 KB |
| **Imagen de contenido** | 1200×630px | 1800×945px | 100-150 KB |
| **Thumbnail producto** | 600×600px | 1000×1000px | 50-80 KB |
| **Avatar usuario** | 200×200px | 400×400px | 20-30 KB |
| **Logo (preferir SVG)** | 200×80px | 400×160px | 10-20 KB |
| **Ícono** | 32×32px | 64×64px | <5 KB (o SVG) |
| **Open Graph (redes sociales)** | 1200×630px | - | <300 KB |

📐 **Regla práctica:** Exporta 1.5× a 2× el tamaño de visualización más grande para cubrir pantallas Retina.

**[IMAGEN SUGERIDA: Comparación visual de imagen en pantalla estándar vs Retina]**

---

### 3.3 Responsive Images: Código Esencial

**HTML básico con srcset:**

```html
<img 
  src="imagen-800w.jpg"
  srcset="imagen-400w.jpg 400w,
          imagen-800w.jpg 800w,
          imagen-1200w.jpg 1200w,
          imagen-1600w.jpg 1600w"
  sizes="(max-width: 400px) 100vw,
         (max-width: 800px) 80vw,
         1200px"
  alt="Descripción significativa"
  loading="lazy"
>
```

**¿Qué hace cada parte?**

- `src`: Imagen por defecto (navegadores antiguos)
- `srcset`: Lista de variantes con su ancho real en píxeles
- `sizes`: Indica al navegador qué espacio ocupará la imagen en diferentes breakpoints
- `loading="lazy"`: Carga diferida automática (nativo en navegadores modernos)

💡 **El navegador elige automáticamente** la mejor variante según:
- Ancho de viewport
- Densidad de píxeles (1×, 2×, 3×)
- Condiciones de red

---

### 3.4 Breakpoints Estándar 2024

```
Mobile Pequeño:   320px  - 480px   (iPhone SE, Android básico)
Mobile Grande:    481px  - 767px   (iPhone 14, Android estándar)
Tablet Portrait:  768px  - 1023px  (iPad, tablets Android)
Tablet Landscape: 1024px - 1279px  (iPad horizontal)
Desktop:          1280px - 1919px  (Laptops, monitores estándar)
Large Desktop:    1920px+           (Monitores 1080p y superiores)
```

**Media queries recomendadas:**

```css
/* Mobile first approach */
/* Mobile: estilos base, sin media query */

@media (min-width: 768px) {
  /* Tablet */
}

@media (min-width: 1024px) {
  /* Desktop */
}

@media (min-width: 1920px) {
  /* Large desktop */
}
```

---

## SECCIÓN 4: COMPRESIÓN DE IMÁGENES

### 4.1 Lossy vs Lossless: Decisión Rápida

**LOSSLESS (Sin pérdida)**
- ✅ Imagen descomprimida = 100% idéntica al original
- ❌ Archivos más grandes
- 📦 Formatos: PNG, GIF, WebP lossless, TIFF
- 🎯 Usar cuando: Gráficos con texto, logos, imágenes que se editarán después

**LOSSY (Con pérdida)**
- ✅ Archivos mucho más pequeños (50-90% reducción)
- ❌ Pérdida permanente de calidad (pero puede ser imperceptible)
- 📦 Formatos: JPEG, WebP lossy, AVIF
- 🎯 Usar cuando: Fotografías, imágenes donde leve pérdida es aceptable

**Comparación de tamaño (misma imagen):**

```
TIFF (sin compresión):     5.2 MB  ████████████████████
PNG (lossless):            2.8 MB  ███████████
JPEG (calidad 90):         450 KB  ██
WebP (lossy, calidad 80):  280 KB  █
AVIF (calidad 80):         180 KB  █
```

---

### 4.2 Configuraciones Recomendadas por Formato

#### **JPEG**

| Calidad | Uso Recomendado | Tamaño vs Original | Calidad Visual |
|---------|-----------------|-------------------|----------------|
| **95-100** | Archivos maestros, fotografía profesional | 90-100% | Indistinguible |
| **85-90** | Fotografías importantes en web | 40-60% | Excelente |
| **75-80** | **ÓPTIMO para web** | 20-30% | Muy buena |
| **60-70** | Thumbnails, imágenes pequeñas | 10-15% | Aceptable |
| **<60** | Emergencias de bandwidth | <10% | Visible degradación |

✅ **Recomendación estándar:** **Calidad 80** para mayoría de fotos web

**Configuración Photoshop/exportación:**
- Formato: JPEG
- Calidad: 80 (o "High" en escala 0-12: nivel 9)
- Optimizado: ☑ Activado
- Progresivo: ☑ Activado (mejor experiencia de carga)

---

#### **PNG**

**PNG-8:**
- Hasta 256 colores
- Transparencia binaria (sí/no, sin gradientes)
- Reemplazo de GIF
- ✅ Usar para: Iconos simples, gráficos de colores planos

**PNG-24:**
- Millones de colores
- Transparencia alfa (gradual)
- ✅ Usar para: Logos con degradados, imágenes con sombras suaves
- ⚠️ Archivos grandes - considera WebP como alternativa

🔧 **Herramienta de optimización:** `pngquant` reduce PNGs hasta 70% con pérdida mínima de calidad

```bash
pngquant --quality=65-80 imagen.png
```

---

#### **WebP (Recomendado 2024)**

**Configuración óptima:**

```
Lossy (fotografías):
  Calidad: 75-80
  Reducción vs JPEG: ~25-35%

Lossless (gráficos):
  Mejor compresión que PNG: ~25%
```

**Exportar desde herramientas:**

- **Photoshop:** Usa plugin WebPShop
- **Squoosh.app:** Interfaz visual online
- **CLI:** `cwebp -q 80 input.jpg -o output.webp`

💡 **Ventaja adicional:** WebP soporta transparencia Y compresión lossy simultáneamente (PNG no puede).

---

### 4.3 Pipeline de Optimización Paso a Paso

**Workflow profesional:**

```
1. CREAR/OBTENER
   └─→ RAW, PSD, AI (archivo maestro)

2. DIMENSIONAR
   └─→ Redimensionar a tamaños necesarios
       (hero: 1920px, content: 1200px, thumb: 600px)

3. EXPORTAR
   └─→ Formato apropiado con configuración inicial
       JPEG 85, PNG-24, o WebP 80

4. OPTIMIZAR
   └─→ Herramienta de compresión adicional
       • ImageOptim (Mac)
       • TinyPNG (Web/API)
       • Squoosh (Web)
       • Sharp (Node.js/automatización)

5. VALIDAR
   └─→ Verificar visualmente calidad
   └─→ Confirmar tamaño objetivo alcanzado

6. IMPLEMENTAR
   └─→ Subir a CDN
   └─→ Implementar responsive images
   └─→ Agregar lazy loading
```

---

### 4.4 Herramientas Esenciales

| Herramienta | Tipo | Mejor Para | Costo |
|-------------|------|------------|-------|
| **Squoosh** | Web app | Optimización manual con comparación visual | Gratis |
| **TinyPNG/TinyJPG** | Web/API | Batch compression PNG y JPEG | Gratis (límite) / Paid API |
| **ImageOptim** | macOS app | Optimización lossless batch local | Gratis |
| **XnConvert** | Win/Mac/Linux | Conversión y optimización batch | Gratis |
| **Sharp** | Node.js library | Automatización en pipelines de build | Gratis (open source) |
| **Cloudinary** | CDN + Procesamiento | Transformación dinámica, múltiples formatos | Freemium / Paid |
| **imgix** | CDN + Procesamiento | Optimización automática, responsive | Paid |

🔧 **Recomendación para empezar:** Squoosh.app (inmediato, visual, educativo)

**[IMAGEN SUGERIDA: Screenshot de Squoosh mostrando comparación lado a lado]**

---

### 4.5 Artefactos de Compresión: Identificación y Solución

**Problemas visuales comunes:**

| Artefacto | Causa | Visual | Solución |
|-----------|-------|--------|----------|
| **Blocking** | JPEG, compresión muy alta | Cuadrados 8×8 visibles | Reducir compresión, usar WebP |
| **Banding** | Paleta reducida, gradientes | Bandas en lugar de transición suave | Más bits de color, dithering, lossless |
| **Ringing/Halos** | Compresión lossy agresiva en bordes | Aureolas alrededor de objetos | Menos compresión, formatos modernos |
| **Pixelación** | Raster escalado más allá de resolución | Píxeles visibles, bordes dentados | Usar imagen de mayor resolución o vector |
| **Color shift** | Espacio de color incorrecto | Colores apagados o saturados | Convertir a sRGB antes de exportar |

**[IMAGEN SUGERIDA: Ejemplos visuales de cada tipo de artefacto]**

---

## SECCIÓN 5: CHECKLIST DE LANZAMIENTO

### 5.1 Checklist Pre-Publicación de Imágenes

**Antes de subir CUALQUIER imagen a producción:**

**□ DIMENSIONES**
- [ ] Redimensionada a tamaño(s) necesario(s)
- [ ] No más grande de lo que se mostrará
- [ ] Variantes para responsive (mobile, tablet, desktop) si aplica

**□ FORMATO**
- [ ] Formato óptimo elegido (JPEG/WebP para fotos, PNG/SVG para gráficos)
- [ ] Fallback considerado para navegadores antiguos

**□ COMPRESIÓN**
- [ ] Optimizada con herramienta apropiada
- [ ] Calidad visual verificada (zoom al 100%)
- [ ] Tamaño archivo dentro de targets:
  - [ ] Hero: <300 KB
  - [ ] Contenido: <150 KB
  - [ ] Thumbnail: <80 KB

**□ METADATA**
- [ ] Nombre de archivo descriptivo (producto-azul-frente.jpg, no IMG_1234.jpg)
- [ ] EXIF data removido (privacidad y tamaño)
- [ ] Alt text preparado (descriptivo, <125 caracteres)

**□ ESPACIO DE COLOR**
- [ ] Convertido a sRGB (no Adobe RGB, ProPhoto)
- [ ] Perfil de color embebido si es crítico

**□ IMPLEMENTACIÓN**
- [ ] Lazy loading habilitado (loading="lazy")
- [ ] srcset implementado para múltiples resoluciones
- [ ] CDN configurado si aplica
- [ ] Cache headers apropiados

**□ ACCESIBILIDAD**
- [ ] Alt text significativo (no "imagen" o "foto")
- [ ] Imágenes decorativas con alt=""
- [ ] Contraste suficiente si tiene texto superpuesto

**□ VALIDACIÓN**
- [ ] Testeado en mobile, tablet, desktop
- [ ] Verificado en Chrome, Firefox, Safari
- [ ] Lighthouse score de performance revisado
- [ ] Tiempo de carga LCP <2.5s

---

### 5.2 Targets de Optimización por Tipo de Sitio

| Tipo de Sitio | Total Page Weight | LCP Target | Imágenes % del Total |
|---------------|-------------------|------------|---------------------|
| **Blog/Contenido** | <1 MB | <2s | 40-60% |
| **E-commerce** | <1.5 MB | <2.5s | 60-70% |
| **Portfolio/Agencia** | <2 MB | <3s | 70-80% |
| **Landing page** | <800 KB | <1.5s | 30-50% |
| **Aplicación web** | <500 KB (inicial) | <1.5s | 10-30% |

💡 **Regla de oro:** Si imágenes representan >70% del peso de página, hay oportunidad de optimización.

---

## SECCIÓN 6: TROUBLESHOOTING COMÚN

### 6.1 Problemas y Soluciones Rápidas

#### **Problema: "Mis imágenes se ven pixeladas en pantallas Retina"**

✅ **Solución:**
```html
<!-- Sirve imágenes @2x -->
<img 
  src="imagen-800w.jpg"
  srcset="imagen-800w.jpg 1x,
          imagen-1600w.jpg 2x"
  alt="Descripción"
>
```

O usa `srcset` con descriptores de ancho para solución más flexible.

---

#### **Problema: "Página carga lento por imágenes pesadas"**

✅ **Diagnóstico:**
1. Abre Chrome DevTools > Network
2. Filtra por "Img"
3. Ordena por "Size" descendente
4. Identifica imágenes >200 KB

✅ **Solución:**
1. Redimensiona a tamaño real de visualización
2. Comprime con Squoosh o TinyJPG
3. Convierte a WebP
4. Implementa lazy loading

---

#### **Problema: "Colores se ven diferentes en web vs Photoshop"**

✅ **Causa:** Espacio de color incorrecto (probablemente Adobe RGB o ProPhoto en vez de sRGB)

✅ **Solución:**
```
Photoshop:
Edit > Convert to Profile
Profile: sRGB IEC61966-2.1
Intent: Perceptual

Luego: File > Save for Web
```

---

#### **Problema: "Logo SVG no se ve en algunos navegadores"**

✅ **Diagnóstico:**
- IE11 y navegadores muy antiguos tienen soporte limitado

✅ **Solución:**
```html
<picture>
  <source srcset="logo.svg" type="image/svg+xml">
  <img src="logo.png" alt="Logo empresa">
</picture>
```

O usa herramienta como SVGOMG para optimizar y asegurar compatibilidad.

---

#### **Problema: "No sé si usar JPEG o PNG"**

✅ **Decisión rápida:**

```
¿Tiene transparencia?
├─→ SÍ: PNG o WebP
└─→ NO:
    ├─→ ¿Es fotografía? → JPEG o WebP
    └─→ ¿Texto/gráfico nítido? → PNG o WebP
```

💡 **Cuando dudes:** Prueba ambos formatos con Squoosh y compara tamaño/calidad.

---

### 6.2 Errores Fatales a Evitar

❌ **NUNCA HAGAS ESTO:**

1. **Escalar raster con CSS/HTML en vez de redimensionar archivo**
   ```html
   <!-- MAL: Imagen 3000px forzada a 300px -->
   <img src="enorme.jpg" width="300">
   
   <!-- BIEN: Imagen ya redimensionada a 600px (2x para Retina) -->
   <img src="optimizada-600w.jpg" width="300">
   ```

2. **Usar PNG para todas las fotografías**
   - Resultado: Archivos 5-10× más grandes que JPEG equivalente
   - Solución: JPEG o WebP para fotos

3. **Ignorar alt text**
   - Resultado: Sitio inaccesible, penalización SEO
   - Solución: Alt descriptivo siempre (o alt="" si decorativo)

4. **Subir imágenes directas de cámara**
   - Resultado: Archivos de 8-15 MB destruyen performance
   - Solución: Pipeline de optimización SIEMPRE

5. **No testear en dispositivos reales**
   - Resultado: Imágenes que se ven bien en desktop fallen en móvil
   - Solución: Testeo en Chrome DevTools + dispositivos físicos

6. **Usar solo src sin srcset**
   - Resultado: Desperdicio de bandwidth en móvil
   - Solución: Implementar responsive images

7. **Texto importante como imagen**
   - Resultado: Inaccesible, no indexable, no traducible
   - Solución: HTML + CSS para texto; SVG si necesitas diseño específico

---

## SECCIÓN 7: RECURSOS Y REFERENCIAS RÁPIDAS

### 7.1 Herramientas Online Esenciales

**OPTIMIZACIÓN:**
- 🔧 **Squoosh.app** - https://squoosh.app - Optimización visual comparativa
- 🔧 **TinyPNG** - https://tinypng.com - Compresión batch PNG/JPEG
- 🔧 **Compressor.io** - https://compressor.io - Múltiples formatos
- 🔧 **SVGOMG** - https://jakearchibald.github.io/svgomg - Optimización SVG

**TESTING:**
- 🔧 **WebAIM Contrast Checker** - https://webaim.org/resources/contrastchecker
- 🔧 **Google PageSpeed Insights** - https://pagespeed.web.dev
- 🔧 **WebPageTest** - https://www.webpagetest.org
- 🔧 **Lighthouse** (Chrome DevTools) - Built-in

**INSPIRACIÓN/APRENDIZAJE:**
- 📚 **Nielsen Norman Group** - https://www.nngroup.com/articles
- 📚 **Laws of UX** - https://lawsofux.com
- 📚 **Can I Use** - https://caniuse.com (compatibilidad de formatos)

### 7.2 Atajos de Teclado Esenciales

**Figma:**
```
V = Mover                A = Frame/artboard
R = Rectangle            T = Texto
O = Oval                 L = Línea
Ctrl/Cmd + D = Duplicar  Ctrl/Cmd + G = Agrupar
Alt + Drag = Duplicar    Ctrl/Cmd + Shift + K = Imagen
```

**Photoshop (Exportación web):**
```
Ctrl/Cmd + Shift + Alt + S = Save for Web (Legacy)
Ctrl/Cmd + Shift + E = Exportar como...
Ctrl/Cmd + Alt + I = Tamaño de imagen
```

### 7.3 Conversiones Rápidas

**Tamaños comunes en diferentes unidades:**

| Píxeles | Puntos (pt) | REM (16px base) | Uso Común |
|---------|-------------|-----------------|-----------|
| 12px | 9pt | 0.75rem | Texto muy pequeño |
| 14px | 10.5pt | 0.875rem | Texto secundario |
| 16px | 12pt | 1rem | **Cuerpo base** |
| 18px | 13.5pt | 1.125rem | Texto grande |
| 24px | 18pt | 1.5rem | H3/Subtítulos |
| 32px | 24pt | 2rem | H2 |
| 48px | 36pt | 3rem | H1 |

**Ratios de aspecto comunes:**

```
16:9  = 1920×1080, 1280×720 (video, hero images)
4:3   = 1024×768 (tablets, presentaciones)
3:2   = 1500×1000 (fotografía DSLR)
1:1   = 1000×1000 (Instagram, avatares)
21:9  = 2560×1080 (ultrawide)
9:16  = 1080×1920 (Stories, móvil vertical)
```

---

## SECCIÓN 8: GLOSARIO VISUAL RÁPIDO

### 8.1 Anatomía de una Interfaz

```
┌─────────────────────────────────────────┐
│ HEADER/NAVIGATION                       │ ← Navegación principal
├─────────────────────────────────────────┤
│                                         │
│  HERO SECTION                           │ ← Imagen grande, CTA principal
│  [Imagen 1920×600px]                    │
│  [Call to Action Button]                │
│                                         │
├─────────────────────────────────────────┤
│                                         │
│  CONTENIDO PRINCIPAL                    │
│  ┌──────┐ ┌──────┐ ┌──────┐           │
│  │ Card │ │ Card │ │ Card │           │ ← Cards/Módulos
│  │ 400× │ │ 400× │ │ 400× │           │
│  │ 300  │ │ 300  │ │ 300  │           │
│  └──────┘ └──────┘ └──────┘           │
│                                         │
├─────────────────────────────────────────┤
│ FOOTER                                  │ ← Links, info legal
└─────────────────────────────────────────┘
```

### 8.2 Espaciado Visual

```
┌─────────────────────────────────────┐
│  32px (Margin exterior)             │
│  ┌───────────────────────────────┐  │
│  │  16px (Padding interno)       │  │
│  │  ┌─────────────────────────┐  │  │
│  │  │  CONTENIDO              │  │  │
│  │  │  8px entre elementos    │  │  │
│  │  │  relacionados           │  │  │
│  │  └─────────────────────────┘  │  │
│  │  24px (Entre secciones)       │  │
│  │  ┌─────────────────────────┐  │  │
│  │  │  CONTENIDO              │  │  │
│  │  └─────────────────────────┘  │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

### 8.3 Jerarquía Tipográfica Estándar

```
H1: 48px / 3rem     ══════════════
    Bold, Color primario
    Espaciado: 1.2 line-height

H2: 32px / 2rem     ═══════════
    Semibold, Color primario
    Espaciado: 1.3 line-height

H3: 24px / 1.5rem   ════════
    Semibold, Color secundario
    Espaciado: 1.4 line-height

Body: 16px / 1rem   ══════
      Regular, Color texto
      Espaciado: 1.6 line-height

Small: 14px / 0.875rem  ════
       Regular, Color texto secundario
       Espaciado: 1.5 line-height
```

---

## SECCIÓN 9: CASOS DE USO ESPECÍFICOS

### 9.1 E-commerce: Imágenes de Producto

**Especificaciones optimizadas:**

| Vista | Dimensiones | Formato | Peso Max | Notas |
|-------|-------------|---------|----------|-------|
| **Thumbnail lista** | 400×400px | WebP/JPEG | 30 KB | Mostrar múltiples productos |
| **Vista principal** | 1000×1000px | WebP/JPEG | 80 KB | Zoom habilitado |
| **Zoom detalle** | 2000×2000px | WebP/JPEG | 200 KB | Lazy load, solo si usuario hace zoom |
| **Galería lateral** | 200×200px | WebP/JPEG | 15 KB | Previews rápidas |

**Mejores prácticas e-commerce:**

✅ Fondo blanco puro (#FFFFFF) para consistencia
✅ Múltiples ángulos (frente, reverso, lateral, detalle)
✅ Vista en contexto/uso cuando sea posible
✅ Zoom suave sin pixelación (imagen @2x el tamaño visible)
✅ Lazy loading para galerías grandes
✅ Formato uniforme (todas cuadradas o todas mismo ratio)

```html
<!-- Implementación optimizada producto -->
<div class="product-gallery">
  <img 
    src="producto-main-1000w.webp"
    srcset="producto-main-1000w.webp 1000w,
            producto-main-2000w.webp 2000w"
    sizes="(max-width: 768px) 100vw, 50vw"
    alt="Zapato deportivo Nike Air Max, vista frontal, color negro"
    loading="eager"
  >
  
  <!-- Thumbnails con lazy loading -->
  <img src="producto-thumb1-200w.webp" loading="lazy" alt="Vista lateral">
  <img src="producto-thumb2-200w.webp" loading="lazy" alt="Vista superior">
  <img src="producto-thumb3-200w.webp" loading="lazy" alt="Detalle suela">
</div>
```

---

### 9.2 Blog/Contenido: Imágenes Editoriales

**Especificaciones optimizadas:**

| Ubicación | Dimensiones | Formato | Peso Max |
|-----------|-------------|---------|----------|
| **Featured/Hero** | 1200×630px | WebP/JPEG | 120 KB |
| **Inline content** | 800×600px | WebP/JPEG | 80 KB |
| **Thumbnail** | 400×300px | WebP/JPEG | 40 KB |

**Mejores prácticas blog:**

✅ Ratio 16:9 o 3:2 para mejor visualización cross-platform
✅ Alt text descriptivo y contextual
✅ Imágenes que añaden valor, no solo decoración
✅ Captions/créditos cuando corresponda
✅ Open Graph optimizado para social sharing

**Open Graph meta tags:**

```html
<meta property="og:image" content="https://sitio.com/articulo-imagen.jpg">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta property="og:image:alt" content="Descripción de imagen">
<meta name="twitter:card" content="summary_large_image">
```

**Dimensión ideal social media:** 1200×630px (ratio 1.91:1)

---

### 9.3 Portfolio/Agencia: Imágenes de Proyectos

**Especificaciones optimizadas:**

| Vista | Dimensiones | Formato | Peso Max | Calidad |
|-------|-------------|---------|----------|---------|
| **Hero portfolio** | 1920×1080px | WebP/JPEG | 250 KB | Alta (85-90) |
| **Grid thumbnails** | 600×400px | WebP/JPEG | 60 KB | Media (75-80) |
| **Lightbox/Modal** | 2000×1333px | WebP/JPEG | 300 KB | Alta (85-90) |

**Mejores prácticas portfolio:**

✅ Calidad ligeramente superior (mostrar tu trabajo)
✅ Lazy loading agresivo (muchas imágenes por página)
✅ Lightbox/modal para vista detallada
✅ Descripciones contextuales (proyecto, cliente, año)
✅ Preload solo imagen hero
✅ Consider progressive loading (blur-up)

**Técnica blur-up placeholder:**

```html
<div class="image-container">
  <!-- Placeholder borroso tiny (2-5 KB) -->
  <img 
    src="proyecto-placeholder-20w.jpg" 
    class="blur-placeholder"
    alt="Proyecto diseño web"
  >
  <!-- Imagen real carga sobre placeholder -->
  <img 
    src="proyecto-1920w.webp"
    class="real-image"
    loading="lazy"
    onload="this.previousElementSibling.style.opacity='0'"
    alt="Proyecto diseño web para empresa tecnología"
  >
</div>

<style>
.image-container { position: relative; }
.blur-placeholder {
  filter: blur(20px);
  transform: scale(1.1);
  transition: opacity 0.3s;
}
.real-image {
  position: absolute;
  top: 0; left: 0;
}
</style>
```

---

### 9.4 Landing Page: Optimización Extrema

**Objetivo:** Carga ultra-rápida, conversión máxima

**Presupuesto total de página:** <500 KB inicial, <1 MB total

**Estrategia de imágenes:**

| Elemento | Especificación | Técnica |
|----------|----------------|---------|
| **Hero background** | 1920×1080, WebP, <150 KB | Preload, compresión agresiva |
| **Logo** | SVG | Inline en HTML |
| **Iconos** | SVG o icon font | Inline o sprite sheet |
| **CTA button** | CSS puro | Sin imágenes |
| **Social proof** | 200×200, WebP, <20 KB | Lazy load |
| **Below fold** | Todo lazy load | Priorizar above-fold |

**Critical rendering path:**

```html
<!-- Above the fold: preload crítico -->
<link rel="preload" as="image" href="hero.webp">

<!-- Hero: carga inmediata -->
<img src="hero.webp" alt="..." fetchpriority="high">

<!-- Todo lo demás: lazy -->
<img src="feature1.webp" loading="lazy" alt="...">
<img src="feature2.webp" loading="lazy" alt="...">
```

💡 **Meta:** LCP <1.5s, total page weight <800 KB

---

## SECCIÓN 10: AUTOMATIZACIÓN Y WORKFLOWS

### 10.1 NPM Scripts para Optimización

**package.json:**

```json
{
  "scripts": {
    "optimize:images": "node scripts/optimize-images.js",
    "webp:convert": "cwebp -q 80 src/images/*.{jpg,png} -o dist/images/",
    "resize:thumbs": "sharp-cli resize 400 400 --input 'src/*.jpg' --output 'dist/thumbs/'"
  },
  "devDependencies": {
    "sharp": "^0.32.0",
    "imagemin": "^8.0.1",
    "imagemin-webp": "^7.0.0"
  }
}
```

**Script básico de optimización (Node.js + Sharp):**

```javascript
// scripts/optimize-images.js
const sharp = require('sharp');
const fs = require('fs');
const path = require('path');

const inputDir = './src/images';
const outputDir = './dist/images';

const sizes = [400, 800, 1200, 1600];

fs.readdirSync(inputDir).forEach(file => {
  if (file.match(/\.(jpg|jpeg|png)$/i)) {
    sizes.forEach(width => {
      sharp(path.join(inputDir, file))
        .resize(width, null, { withoutEnlargement: true })
        .webp({ quality: 80 })
        .toFile(path.join(outputDir, `${path.parse(file).name}-${width}w.webp`))
        .then(() => console.log(`✓ ${file} → ${width}w.webp`))
        .catch(err => console.error(`✗ Error: ${err}`));
    });
  }
});
```

**Ejecutar:** `npm run optimize:images`

---

### 10.2 Git Hooks: Prevenir Imágenes No Optimizadas

**Usando Husky + script personalizado:**

**.husky/pre-commit:**

```bash
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

# Check image sizes
node scripts/check-image-sizes.js

# Si falla, impide commit
```

**scripts/check-image-sizes.js:**

```javascript
const fs = require('fs');
const path = require('path');

const maxSizes = {
  '.jpg': 200 * 1024,   // 200 KB
  '.jpeg': 200 * 1024,
  '.png': 300 * 1024,   // 300 KB
  '.webp': 150 * 1024   // 150 KB
};

let hasErrors = false;

function checkDirectory(dir) {
  fs.readdirSync(dir, { withFileTypes: true }).forEach(entry => {
    const fullPath = path.join(dir, entry.name);
    
    if (entry.isDirectory()) {
      checkDirectory(fullPath);
    } else if (entry.isFile()) {
      const ext = path.extname(entry.name).toLowerCase();
      const maxSize = maxSizes[ext];
      
      if (maxSize) {
        const stats = fs.statSync(fullPath);
        if (stats.size > maxSize) {
          console.error(`❌ ${fullPath}: ${(stats.size/1024).toFixed(0)} KB (max: ${(maxSize/1024).toFixed(0)} KB)`);
          hasErrors = true;
        }
      }
    }
  });
}

checkDirectory('./src/images');

if (hasErrors) {
  console.error('\n⚠️  Algunas imágenes exceden tamaño máximo. Optimiza antes de commit.');
  process.exit(1);
} else {
  console.log('✓ Todas las imágenes dentro de límites de tamaño');
}
```

---

### 10.3 CDN Configuration: Cloudinary Ejemplo

**Transformación dinámica en URLs:**

```html
<!-- Original -->
<img src="https://res.cloudinary.com/demo/image/upload/sample.jpg">

<!-- Redimensionado + WebP automático -->
<img src="https://res.cloudinary.com/demo/image/upload/w_800,f_auto,q_auto/sample.jpg">

<!-- Responsive con srcset automático -->
<img src="https://res.cloudinary.com/demo/image/upload/w_auto,f_auto,q_auto/sample.jpg"
     sizes="(max-width: 768px) 100vw, 50vw">
```

**Parámetros útiles:**

- `w_800` - Ancho 800px
- `h_600` - Alto 600px
- `c_fill` - Crop para rellenar dimensiones
- `f_auto` - Formato automático (WebP si soportado)
- `q_auto` - Calidad automática optimizada
- `dpr_2.0` - Device Pixel Ratio (Retina)

---

## CONCLUSIÓN: TU HOJA DE RUTA

### Principios que Nunca Olvides

1. **El usuario primero** - Optimiza pensando en su experiencia, dispositivo y conexión
2. **Mide todo** - No adivines, testea y valida con datos reales
3. **Automatiza lo repetitivo** - Invierte tiempo en setup, ahorra horas después
4. **Mantén estándares** - Consistencia > perfección en casos aislados
5. **Aprende continuamente** - Formatos, técnicas y mejores prácticas evolucionan

---

### Recursos para Profundizar

**Libros recomendados:**
- "Designing with Web Standards" - Jeffrey Zeldman
- "High Performance Images" - Colin Bendell
- "Refactoring UI" - Adam Wathan & Steve Schoger

**Sitios para seguir:**
- web.dev (Google) - Performance y mejores prácticas
- Smashing Magazine - Artículos sobre diseño y optimización
- CSS-Tricks - Tutoriales técnicos

**Newsletters:**
- Web Performance Calendar
- Frontend Focus
- UX Design Weekly

---

### Contacto y Feedback

Esta guía es un documento vivo. Si encuentras errores, tienes sugerencias o quieres contribuir con casos de uso adicionales, tu feedback es bienvenido.

**Versión:** 1.0  
**Última actualización:** Octubre 2024  
**Próxima revisión:** Abril 2025

---

## ÍNDICE RÁPIDO DE BÚSQUEDA

**Necesito...**

| Buscar... | Ir a sección |
|-----------|--------------|
| Verificar contraste de color | 1.4 |
| Decidir entre raster y vector | 2.1, 2.2 |
| Saber qué formato usar | 2.3, 2.4 |
| Dimensiones para web | 3.2 |
| Configurar compresión JPEG | 4.2 |
| Implementar responsive images | 3.3 |
| Checklist antes de publicar | 5.1 |
| Solucionar problema específico | 6.1, 6.2 |
| Optimizar para e-commerce | 9.1 |
| Automatizar optimización | 10.1, 10.2 |

---

**FIN DE LA GUÍA DE REFERENCIA RÁPIDA**

---

## NOTAS PARA AÑADIR IMÁGENES/GRÁFICOS

Esta guía ha sido diseñada para ser funcional incluso sin imágenes, pero su valor se multiplicará al agregar los siguientes elementos visuales en las secciones indicadas:

**IMÁGENES PRIORITARIAS A AGREGAR:**

1. **Sección 1.2** - Mockup mostrando jerarquía visual con anotaciones de tamaños
2. **Sección 1.4** - Ejemplos de pares de colores con ratios de contraste
3. **Sección 1.5** - Mapa de calor de zonas de alcance en smartphone
4. **Sección 2.2** - Logo raster vs vector al ampliar 400% (pixelación vs nitidez)
5. **Sección 3.1** - Comparación visual misma imagen en pantalla estándar vs Retina
6. **Sección 4.2** - Comparación de misma foto en diferentes niveles de compresión
7. **Sección 4.5** - Ejemplos visuales de artefactos (blocking, banding, ringing)
8. **Sección 6.1** - Screenshot de Squoosh mostrando comparación lado a lado

**DIAGRAMAS ASCII INCLUIDOS:**
- Árbol de decisión raster vs vector (Sección 2.1)
- Escala de espaciado 8px (Sección 1.5)
- Zonas de alcance móvil (Sección 1.3)
- Anatomía de interfaz (Sección 8.1)
- Espaciado visual (Sección 8.2)
- Jerarquía tipográfica (Sección 8.3)

**TABLAS VISUALES INCLUIDAS:**
- 10 Heurísticas de Nielsen con ejemplos
- Comparativa Raster vs Vector
- Formatos de imagen y cuándo usarlos
- Configuraciones de compresión recomendadas
- Dimensiones para diferentes tipos de sitio
- Checklist completo pre-publicación

Esta guía puede imprimirse o usarse digitalmente como referencia constante en tu flujo de trabajo.
