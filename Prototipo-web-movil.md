# Prototipo web/móvil · Cliente

## Índice

1. [Design system](#design-system)
2. [Present · Figma Play](#present--figma-play)
3. [Prototipo web](#2-prototipo-web)
4. [Prototipo móvil](#3-prototipo-móvil)
5. [Usabilidad · accesibilidad, localización e i18n](#4-usabilidad--accesibilidad-localización-e-i18n)
6. [Recorridos críticos cubiertos](#5-recorridos-críticos-cubiertos)

---

## Design system

Mismos tokens en web y Android. Los PNG salen de Figma (Style Tile, modos de color, Component Gallery). Abrir el archivo para Play y capas.

**Breakpoint.** Ancho de canvas (en px) en el que el **layout web** cambia: gutters, columnas, TopNav vs hamburger. No es la app Android. Solventa usa **390** (teléfono), **768** (tablet), **1024** y **1440** (desktop). Cada Play «L1 · 390 / 768 / Desktop» es un frame a ese ancho, no un único prototipo fluido.

**JIT (just-in-time).** El diálogo de permiso del sistema aparece **en el momento** en que el usuario usa la función (cámara, galería, GPS al geoetiquetar), no en splash ni al instalar. En las tablas, «Ubicación JIT» es ese prompt nativo mockeado.

### Web

[Solventa — Web Customer Experience](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience) · páginas Style Tile y Component Gallery.

**Style Tile** — color, tipo, Base-4, radio, breakpoints (390 / 768 / 1024 / 1440), elevación.

![Style Tile — Web](images/design-system/ds-web-style-tile.png)

**Color modes** — pares Light / Dark y ejemplo de Inicio 1440.

![Color modes — Light / Dark · Web](images/design-system/ds-web-color-modes.png)

**Component Gallery** — botones, inputs, badges, TopNav, stepper de emisión, patrones login y póliza emitida.

![Component Gallery — Web](images/design-system/ds-web-component-gallery.png)

### Android

[Solventa — Design System](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System) · páginas Style Tile y Component Gallery.

**Style Tile** — canvas 390, misma paleta y tipo que web.

![Style Tile — Android](images/design-system/ds-android-style-tile.png)

**Color modes** — pares Light / Dark y ejemplo de Inicio 390 con BottomNav.

![Color modes — Light / Dark · Android](images/design-system/ds-android-color-modes.png)

**Component Gallery** — instancias Button, TextField, BottomNav, sheets.

![Component Gallery — Android](images/design-system/ds-android-component-gallery.png)

---

## Present · Figma Play

Los enlaces **Play (solo lectura)** son `figma.com/proto/…`: el evaluador recorre el flujo, no ve capas ni puede editar.

Eso **no alcanza** si Figma pide login. Hay que publicar el prototipo desde **Present**, no desde Share del editor:

1. Abre el archivo → **Present** (▶).
2. Arriba a la derecha: **Share prototype** (no el Share del canvas).
3. **Who has access** → **Anyone with the link**.
4. Permiso **can view**.
5. Copia el link y úsalo aquí.

Hazlo **una vez por archivo**:

- [Web Customer Experience](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience) → Present → Share prototype → Anyone with the link → can view  
- [Design System (Android)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System) → igual  

Si **Anyone with the link** no aparece o está gris: la org **UniAndes** tiene desactivado el public link sharing. Entonces no hay URL pública. Opciones: invitar el correo del evaluador como **can view** en ese mismo diálogo *Share prototype*, o **Move file** a Drafts personales (fuera del team UniAndes) y repetir el paso 3.

Los `figma.com/design/…` son solo para el equipo. No los envíes al jurado.

En el visor Play: **Options → Accessibility settings → Adapt content for screen readers** (escritorio).

### Web — cliente

Play de evaluación (solo lectura):

| Flujo | Play (solo lectura) |
| --- | --- |
| **Web customer L1 · Desktop** (login 1440) | [▶ Play · solo lectura](https://www.figma.com/proto/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?page-id=1-5&node-id=4-15&starting-point-node-id=4-15&scaling=scale-down-width&content-scaling=fixed&hotspot-hints=1) |
| **Web customer L1 · 768** | [▶ Play · solo lectura](https://www.figma.com/proto/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?page-id=28-48&node-id=30-117&starting-point-node-id=30-117&scaling=scale-down-width&content-scaling=fixed&hotspot-hints=1) |
| **Web customer L1 · 390** | [▶ Play · solo lectura](https://www.figma.com/proto/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?page-id=28-48&node-id=28-49&starting-point-node-id=28-49&scaling=scale-down&content-scaling=fixed&hotspot-hints=1) |
| **i18n · primer arranque** | [▶ Play · solo lectura](https://www.figma.com/proto/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?page-id=1-5&node-id=4-32&starting-point-node-id=4-32&scaling=scale-down-width&content-scaling=fixed&hotspot-hints=1) |
| **Ubicación · evidencia** | [▶ Play · solo lectura](https://www.figma.com/proto/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?page-id=1-5&node-id=7-216&starting-point-node-id=7-216&scaling=scale-down-width&content-scaling=fixed&hotspot-hints=1) |

### Android — cliente

Play de evaluación (solo lectura):

| Flujo | Play (solo lectura) |
| --- | --- |
| **Solventa app** (splash) | [▶ Play · solo lectura](https://www.figma.com/proto/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?page-id=1-122&node-id=4-3&starting-point-node-id=4-3&scaling=scale-down&content-scaling=fixed&hotspot-hints=1) |
| **i18n · primer arranque** | [▶ Play · solo lectura](https://www.figma.com/proto/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?page-id=1-122&node-id=66-585&starting-point-node-id=66-585&scaling=scale-down&content-scaling=fixed&hotspot-hints=1) |
| **Ubicación JIT** | [▶ Play · solo lectura](https://www.figma.com/proto/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?page-id=1-122&node-id=66-592&starting-point-node-id=66-592&scaling=scale-down&content-scaling=fixed&hotspot-hints=1) |

---

## 2. Prototipo web

**Archivo (equipo):** [Solventa — Web Customer Experience](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience) · **Evaluador:** [▶ Play · solo lectura](https://www.figma.com/proto/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?page-id=1-5&node-id=4-15&starting-point-node-id=4-15&scaling=scale-down-width&content-scaling=fixed&hotspot-hints=1)

### Cómo reproducir (Play)

| Flujo | Play (solo lectura) | Qué demuestra |
| --- | --- | --- |
| **Web customer L1 · Desktop** | [▶ Play · solo lectura](https://www.figma.com/proto/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?page-id=1-5&node-id=4-15&starting-point-node-id=4-15&scaling=scale-down-width&content-scaling=fixed&hotspot-hints=1) | Auth → Inicio. TopNav cambia destinos. Perfil abre **diálogos** (Close). Emisión hace timeout a póliza emitida. |
| **Web customer L1 · 768** | [▶ Play · solo lectura](https://www.figma.com/proto/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?page-id=28-48&node-id=30-117&starting-point-node-id=30-117&scaling=scale-down-width&content-scaling=fixed&hotspot-hints=1) | Misma IA, gutters condensados. |
| **Web customer L1 · 390** | [▶ Play · solo lectura](https://www.figma.com/proto/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?page-id=28-48&node-id=28-49&starting-point-node-id=28-49&scaling=scale-down&content-scaling=fixed&hotspot-hints=1) | Hamburger → `nav-menu / 390`. Una columna. |
| **i18n · primer arranque** | [▶ Play · solo lectura](https://www.figma.com/proto/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?page-id=1-5&node-id=4-32&starting-point-node-id=4-32&scaling=scale-down-width&content-scaling=fixed&hotspot-hints=1) | México → `idioma-region-mx` (`$1,234.56 MXN` · `09/07/2026`). Continuar → registro. |
| **Ubicación · evidencia** | [▶ Play · solo lectura](https://www.figma.com/proto/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?page-id=1-5&node-id=7-216&starting-point-node-id=7-216&scaling=scale-down-width&content-scaling=fixed&hotspot-hints=1) | Dropzone de archivo. **Usar ubicación del navegador** (prompt del browser, no Android). Permitir → coordenadas; Bloquear = el aviso sigue. |

### Navegación (cliente web)

```
Pre-login   login · idioma-region · registro · consentimiento-datos
Post-login  Inicio | Pólizas | Siniestros | Perfil
            CTA Nueva cotización (no es un quinto destino)
```

| Shell | Pantallas | Chrome |
| --- | --- | --- |
| A Auth | login, idioma-region, registro, consentimiento (alta) | Split brand (1440) / stacked (390). Sin TopNav de destinos. |
| B Destino raíz | Inicio, lista pólizas, lista siniestros, Perfil | TopNav; este destino subrayado. |
| C Anidada | cotización, oferta, detalle, avisos, reportar, evidencia, paramétrico, hipotecario | TopNav del **padre**. ← Volver. |
| D / E | emisión en progreso · póliza emitida | Sin nav. CTAs Ver mi póliza / Ir al inicio. |

**Web ≠ Android:** evidencia es archivo, no cámara del sistema. Perfil son diálogos, no onboarding. No hay campana de notificaciones ni destinos Open Finance / Risk Analysis.

Docs de tokens: [Style Tile](#web) y [Component Gallery](#web) (exportaciones en [Design system](#design-system)).

---

## 3. Prototipo móvil

**Archivo (equipo):** [Solventa — Design System](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System) · **Evaluador:** [▶ Play · solo lectura](https://www.figma.com/proto/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?page-id=1-122&node-id=4-3&starting-point-node-id=4-3&scaling=scale-down&content-scaling=fixed&hotspot-hints=1)

App Android (Compose / M3) a 390. Bottom **NavigationBar** de cuatro tabs. Permisos de cámara / fotos / GPS **JIT** (just-in-time: al usar la función), nunca en splash.

### Cómo reproducir (Play)

| Flujo | Play (solo lectura) | Qué demuestra |
| --- | --- | --- |
| **Solventa app** | [▶ Play · solo lectura](https://www.figma.com/proto/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?page-id=1-122&node-id=4-3&starting-point-node-id=4-3&scaling=scale-down&content-scaling=fixed&hotspot-hints=1) | Splash → idioma-region → onboarding \| login → Inicio. Tabs Inicio · Pólizas · Siniestros · Perfil. |
| **i18n · primer arranque** | [▶ Play · solo lectura](https://www.figma.com/proto/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?page-id=1-122&node-id=66-585&starting-point-node-id=66-585&scaling=scale-down&content-scaling=fixed&hotspot-hints=1) | México → `idioma-region-mx`. Continuar → onboarding. Perfil sheet = Close. |
| **Ubicación JIT** | [▶ Play · solo lectura](https://www.figma.com/proto/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?page-id=1-122&node-id=66-592&starting-point-node-id=66-592&scaling=scale-down&content-scaling=fixed&hotspot-hints=1) | Diálogo de sistema mock. Permitir → evidencia con GPS. No permitir → `evidencia-geo-denegada` (misma ruta, otra UI). |

Mapa de navegación: [Solventa — Mobile Navigation Map](https://www.figma.com/design/8nbXOjX41qyJsbxfmn5rsG/Solventa-%E2%80%94-Mobile-Navigation-Map--L1---gaps-?node-id=0-1).

### Navegación (cliente Android)

```
Pre-login   Splash → Idioma y región → Onboarding | Login → Consentimiento → Inicio
Post-login  Inicio | Pólizas | Siniestros | Perfil
            Siniestros → aviso → [cámara|fotos] → evidencia → [ubicación si GPS] → confirmación
            Perfil → bottom sheets (Close; no empujan NavHost)
```

| Shell | Pantallas | NavigationBar |
| --- | --- | --- |
| A Pre-login | Splash, idioma, onboarding, login, consentimiento (alta) | Oculta |
| B Tab raíz | Inicio, Pólizas, Siniestros, Perfil | Visible, este tab seleccionado (secondary-container, no fill primary) |
| C Nested | oferta, cotización, detalle, reportar, evidencia, avisos, hipotecario | Visible, **tab padre** |
| D / E | emisión · póliza emitida | Oculta |

Docs de tokens: [Style Tile](#android) y [Component Gallery](#android) (exportaciones en [Design system](#design-system)).

---

## 4. Usabilidad · accesibilidad, localización e i18n

Rúbrica S6.2.3 (10 puntos). El prototipo **especifica** las condiciones; la validación en código (axe / TalkBack) queda para el canal implementado.

### Accesibilidad

| Superficie | Qué se puede probar en Figma | Qué no |
| --- | --- | --- |
| Play **escritorio** (web y el archivo móvil abierto en browser/app) | Options → Accessibility settings → **Adapt content for screen readers**. VoiceOver / NVDA / JAWS. Tab = orden de capas. Navigate to = enlace; otro On click = botón. | — |
| Play **móvil / Mirror** | Contraste y nombres de capa como spec | TalkBack / VoiceOver iOS **no** leen prototipos Figma en el teléfono |

Pares Light/Dark del DS (fill `primary` → texto `on-primary`; nunca texto primary sobre fill primary). Hotspots nombrados como los pronuncia el lector (`Continuar`, `Volver`). Locale seleccionado = borde + check + texto, no solo color.

Tableros: [Web · Prototype a11y](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=60-2) · [Android · Prototype a11y](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=126-2).

### Internacionalización y localización

Objetivo 3 + PL-01. Locales `es-CO`, `es-MX`, `es-CL`, `es-PE`. El **núcleo** solo recibe prima y código de moneda; el **canal** formatea monto y fecha.

| Canal | Dónde se elige | Ejemplo en Play |
| --- | --- | --- |
| Web | Primer arranque `idioma-region`. Luego Perfil (diálogo Close). | es-CO `$48.900 COP` · `07/09/2026` vs es-MX `$1,234.56 MXN` · `09/07/2026` |
| Android | Splash → `idioma-region`. Luego Perfil (sheet Close). Recursos `values-es-rMX` / `rCL` / `rPE`. | Misma prima, distinto formato |

**Web** — [▶ Play · solo lectura](https://www.figma.com/proto/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?page-id=1-5&node-id=4-32&starting-point-node-id=4-32&scaling=scale-down-width&content-scaling=fixed&hotspot-hints=1)

| es-CO (Colombia · COP) | es-MX (México · MXN) |
| --- | --- |
| ![Idioma y región web · es-CO](images/design-system/i18n-web-es-CO.png) | ![Idioma y región web · es-MX](images/design-system/i18n-web-es-MX.png) |

**Android** — [▶ Play · solo lectura](https://www.figma.com/proto/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?page-id=1-122&node-id=66-585&starting-point-node-id=66-585&scaling=scale-down&content-scaling=fixed&hotspot-hints=1)

| es-CO (Colombia · COP) | es-MX (México · MXN) |
| --- | --- |
| ![Idioma y región Android · es-CO](images/design-system/i18n-android-es-CO.png) | ![Idioma y región Android · es-MX](images/design-system/i18n-android-es-MX.png) |

Seleccionado = borde primary + check + texto (no solo color). Tocar México cambia fecha y monto; Continuar sigue al registro / onboarding.

### Ubicación (localización geográfica)

| Canal | Cómo se usa | Si el usuario niega |
| --- | --- | --- |
| Web | Dirección escrita siempre. Geolocalización **opcional** del navegador al adjuntar archivo. | El aviso se envía sin geoetiqueta. |
| Android | Permiso nativo **JIT** (just-in-time) al geoetiquetar la foto (HU-24, PDF §5.2): el SO pregunta entonces, no antes. No hay rastreo en segundo plano. | `evidencia-geo-denegada`: misma ruta, UI distinta. |

---

## 5. Recorridos críticos cubiertos

Paridad de producto cliente (§5.1). Chrome distinto por canal.

| §5.1 | Entrada web | Entrada móvil | HUs |
| --- | --- | --- | --- |
| 1 Cotización | CTA header o Inicio | Inicio → Ver oferta / Nueva cotización | HU-11, HU-6, HU-7, HU-92 |
| 2 Emisión | Oferta → Aceptar | Igual | HU-20, HU-12–17 |
| 3 Siniestro | Nav Siniestros · dropzone | Nav / FAB · cámara + GPS JIT | HU-22–25, HU-31 |
| 4 Paramétrico | Lista siniestros | Aviso / lista | HU-35, HU-36 |
| 5 Hipotecario | Card en Inicio | Card / flujo crédito | HU-53, HU-56, HU-57 |
| 6 Ciclo de vida | Pólizas + avisos (leer) | Wallet + vencimiento/renovación | HU-47, HU-64, HU-65 |

---

## Fuera de este avance

- Prototipos de **asesor / operador / socio** (web back-office).
- Código Angular / Compose (este entregable es Figma Play).
- Semana 7: versión final del prototipo con las mismas condiciones de usabilidad ya cerradas en producto.
