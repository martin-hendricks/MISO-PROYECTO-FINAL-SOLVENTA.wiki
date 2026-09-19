# Hoja de trabajo semana 7

| | |
| --- | --- |
| **Proyecto** | Solventa — Aseguradora digital |
| **Elaboración** | Juan Acevedo, John Guerrero, Mauricio Rodriguez, Martin Romero |
| **Versión** | 1.0 |
| **Atributos priorizados** | **Escalabilidad** y **Latencia** (desempeño) |
| **Insumos** | Enunciado `MISW4501-202614-Proyecto.pdf` · [Hoja de trabajo semana 6](Hoja-de-trabajo-semana-6) |

> Cierre del Proyecto Final 1: prototipo final, **experimentación completada** (HA-08 y HA-01 al 100 %), modelos de arquitectura ajustados conforme a la evidencia y versión inicial del plan de trabajo del Proyecto Final 2.

## Índice

- [Hoja de trabajo semana 7](#hoja-de-trabajo-semana-7)
  - [Índice](#índice)
  - [1. Versión final del prototipo](#1-versión-final-del-prototipo)
    - [1.1 Versión web que incluye navegación a la funcionalidad definida y condiciones de usabilidad](#11-versión-web-que-incluye-navegación-a-la-funcionalidad-definida-y-condiciones-de-usabilidad)
    - [1.2 Versión móvil que incluye navegación sobre la funcionalidad definida y condiciones de usabilidad](#12-versión-móvil-que-incluye-navegación-sobre-la-funcionalidad-definida-y-condiciones-de-usabilidad)
  - [2. Resultados finales de experimentación](#2-resultados-finales-de-experimentación)
    - [2.1 Evidencias de la experimentación](#21-evidencias-de-la-experimentación)
    - [2.2 Análisis de resultados: ¿se cumplieron las hipótesis de diseño?](#22-análisis-de-resultados-se-cumplieron-las-hipótesis-de-diseño)
  - [3. Documento de arquitectura ajustado](#3-documento-de-arquitectura-ajustado)
    - [3.1 Modelos de arquitectura y diseño ajustados conforme a los resultados de experimentación](#31-modelos-de-arquitectura-y-diseño-ajustados-conforme-a-los-resultados-de-experimentación)
  - [4. Versión inicial del plan de trabajo Proyecto Final 2](#4-versión-inicial-del-plan-de-trabajo-proyecto-final-2)
    - [4.1 Plan de trabajo para los sprints 1, 2 y 3](#41-plan-de-trabajo-para-los-sprints-1-2-y-3)
      - [Carga comprometida por sprint](#carga-comprometida-por-sprint)
    - [4.2 Detalle de historias de usuario refinadas para el Sprint 1](#42-detalle-de-historias-de-usuario-refinadas-para-el-sprint-1)
  - [5. Plan de trabajo y tablero](#5-plan-de-trabajo-y-tablero)
  - [6. Video con evidencias](#6-video-con-evidencias)

---

## 1. Versión final del prototipo

El prototipo navegable en Figma se cierra en esta semana. Frente al avance de la [semana 6](Hoja-de-trabajo-semana-6#2-avances-del-prototipo-versión-webmóvil), la versión final incorpora el **back-office de asesor y operador** —las 8 pantallas que en el avance figuraban como *Falta UI* y que bloqueaban los sprints 2 y 3 del PF2— y deja las condiciones de usabilidad especificadas en ambos canales.

> **Página completa del entregable:** [Prototipo web/móvil · Cliente y back-office](Prototipo-web-movil)

| Alcance del prototipo final | Cliente web | Cliente móvil | Back-office |
| --- | :---: | :---: | :---: |
| Design system compartido (tokens, Style Tile, Component Gallery, modos Light/Dark) | ✅ | ✅ | ✅ (hereda del de cliente) |
| Prototipo navegable de punta a punta, sin cuenta de Figma | ✅ | ✅ | ✅ |
| Los 6 recorridos críticos del enunciado §5.1 | ✅ | ✅ | ➖ (soporte a los recorridos 3 y 4) |
| Accesibilidad | ✅ | ✅ | ✅ |
| Internacionalización y localización (4 locales) | ✅ | ✅ | ✅ |
| Ubicación geográfica | ✅ (opcional del navegador) | ✅ (permiso nativo JIT) | ➖ |

### 1.1 Versión web que incluye navegación a la funcionalidad definida y condiciones de usabilidad

**Navegación a la funcionalidad definida**

- [**Abrir y recorrer el prototipo web**](https://www.figma.com/proto/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?page-id=1-5&node-id=4-15&starting-point-node-id=4-15&scaling=scale-down-width&content-scaling=fixed&hotspot-hints=1) — inicia en Login (1440 px), clickeable de punta a punta, sin cuenta de Figma ni instalación.
- [Detalle del prototipo web · pantallas y navegación](Prototipo-web-movil#2-prototipo-web) — recorridos, TopNav y trazabilidad pantalla ↔ HU.
- [Back-office · Asesor / Operador](Prototipo-web-movil#6-prototipo-back-office--asesor--operador) — cierra las 8 HU del grupo A pendientes de diseño.
- [Recorridos críticos cubiertos](Prototipo-web-movil#5-recorridos-críticos-cubiertos) — paridad con los seis recorridos del enunciado §5.1.

**Condiciones de usabilidad**

| Condición | Cómo se resuelve en el canal web | Evidencia |
| --- | --- | --- |
| **Accesibilidad** | Pares Light/Dark del design system con contraste garantizado (fill `primary` → texto `on-primary`); *hotspots* nombrados como los pronuncia el lector de pantalla (`Continuar`, `Volver`); orden de tabulación derivado del orden de capas; el estado seleccionado se marca con **borde + check + texto**, nunca solo con color. Verificable con *Adapt content for screen readers* y VoiceOver / NVDA / JAWS. | [Tablero Web · Prototype a11y](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=60-2) · [§4](Prototipo-web-movil#accesibilidad) |
| **Internacionalización** | Locales `es-CO`, `es-MX`, `es-CL` y `es-PE`. Selección en el primer arranque (`idioma-region`) y luego desde Perfil. El **núcleo solo entrega prima y código de moneda**; el formateo de monto y fecha es responsabilidad del canal. | [§4 · i18n](Prototipo-web-movil#internacionalización-y-localización) |
| **Localización** | Mismo monto con distinto formato según locale: es-CO `$48.900 COP` · `07/09/2026` frente a es-MX `$1,234.56 MXN` · `09/07/2026`. | Capturas comparadas en [§4](Prototipo-web-movil#internacionalización-y-localización) |
| **Ubicación geográfica** | Dirección escrita siempre disponible; geolocalización del navegador **opcional** al adjuntar archivo. Si el usuario la niega, el aviso se envía sin geoetiqueta. | [§4 · Ubicación](Prototipo-web-movil#ubicación-localización-geográfica) |
| **Responsividad** | Cuatro *breakpoints* diseñados como frames independientes: **390** (teléfono), **768** (tablet), **1024** y **1440** (escritorio), con cambio de gutters, columnas y TopNav ↔ hamburguesa. | [Design system · Web](Prototipo-web-movil#web) |

### 1.2 Versión móvil que incluye navegación sobre la funcionalidad definida y condiciones de usabilidad

**Navegación sobre la funcionalidad definida**

- [**Abrir y recorrer el prototipo móvil**](https://www.figma.com/proto/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?page-id=1-122&node-id=66-585&starting-point-node-id=66-585&scaling=scale-down&content-scaling=fixed&hotspot-hints=1) — canvas 390, navegación con BottomNav y *sheets*.
- [Detalle del prototipo móvil · pantallas y navegación](Prototipo-web-movil#3-prototipo-móvil) — recorridos y trazabilidad pantalla ↔ HU.

**Condiciones de usabilidad**

| Condición | Cómo se resuelve en el canal móvil | Evidencia |
| --- | --- | --- |
| **Accesibilidad** | Mismos tokens y pares Light/Dark que web; nombres de capa usados como especificación para el lector de pantalla; estado seleccionado con borde + check + texto. **Limitación declarada:** TalkBack y VoiceOver iOS no leen prototipos de Figma en el teléfono, así que la validación con lector real queda para el canal implementado (Compose). | [Tablero Android · Prototype a11y](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=126-2) |
| **Internacionalización** | Selección de locale en Splash → `idioma-region` y luego desde Perfil (*sheet*). Recursos previstos `values-es-rMX` / `rCL` / `rPE`. Se implementa en PF2 como **HU-94**, comprometida en el Sprint 2 del [plan](Plan-de-trabajo-PF2-Solventa#11-internacionalización-hu-94). | [§4 · i18n](Prototipo-web-movil#internacionalización-y-localización) |
| **Localización** | Misma prima con distinto formato de monto y fecha según el locale elegido. | Capturas comparadas en [§4](Prototipo-web-movil#internacionalización-y-localización) |
| **Ubicación geográfica** | Permiso nativo **JIT** (*just-in-time*): el sistema pregunta **en el momento** de geoetiquetar la foto del siniestro (HU-24, enunciado §5.2), no en el *splash* ni en la instalación. **No hay rastreo en segundo plano.** Si el usuario niega, la ruta `evidencia-geo-denegada` continúa el recorrido con UI distinta. | [§4 · Ubicación](Prototipo-web-movil#ubicación-localización-geográfica) |

> **Fuera del alcance del prototipo**, declarado explícitamente: portal de **socio** (aliados), back-office en 768/390 —es una herramienta de escritorio, solo se diseñó 1440— y el código Angular / Compose, que es objeto del Proyecto Final 2. Ver [Fuera de este avance](Prototipo-web-movil#fuera-de-este-avance).

---

## 2. Resultados finales de experimentación

Los **dos experimentos de arquitectura quedan ejecutados y cerrados**. En la semana 6, HA-01 estaba al 60 % —montaje implementado, sin corridas—; en esta semana se ejecutó la campaña completa y ambos experimentos llegan al **100 %**.

### 2.1 Evidencias de la experimentación

| Experimento | ASR que valida | Montaje y carga ejecutada | Métricas medidas | % de avance | Evidencias |
|---|---|---|---|---|---|
| **HA-08** — Modelo de lectura de baja latencia para el estado de siniestro (CQRS con proyección materializada y caché) | `EC-LAT-11` — Latencia, prioridad (A,A) | Docker Compose con API de consulta (tres brazos: **A** lectura directa normalizada, **B** proyección materializada, **C** proyección + caché), proyector, simulador de eventos, PostgreSQL, Redis, Redpanda, Prometheus y Grafana. Dataset de 1.000.000 de siniestros. **20 corridas ejecutadas**: 9 contrabalanceadas (cuadrado latino, rampa 10→80 req/s), 8 de sensibilidad al TTL (0 s / 300 s, n=3 cada una) y 3 de alta carga (pico de 600 req/s). | p95, p50 y p99 extremo a extremo (k6); latencia interna del servicio; *hit-rate* de caché; lag de proyección; CPU y memoria por contenedor en serie; tasa de error y `dropped_iterations`. | **100 %** | · [Diseño del experimento](Diseno-experimento-HA-08) <br> · [Informe del experimento](Informe-experimento-HA-08) <br> · [Informe detallado](Informe-resultados-HA-08-v2) <br> · [Implementación y datos crudos](https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/tree/main/experiments/ha-08-lectura-siniestro) |
| **HA-01** — Protección del presupuesto de latencia de la cotización embebida | `EC-LAT-01`, `EC-LAT-02` y `EC-LAT-09` — Latencia, prioridad (A,A); restricciones `EC-LAT-07` (≤ 120 ms por dependencia) y `EC-LAT-08` (timeout duro de 700 ms) | Docker Compose con `:MsCotización` (cuatro brazos: **A** invocación bloqueante sin caché, **B** *cache-aside* bloqueante en fallo, **C** actualización oportunista con valor de respaldo, **C′** C + coalescencia), `:AdaptadorOF` con circuit breaker y aislamiento por proveedor, doble del proveedor con latencia log-normal, Toxiproxy para inyección de fallas, Redis, PostgreSQL, Prometheus y Grafana. **56 corridas ejecutadas** sobre un protocolo de tres fases (120 s sana + 120 s degradada + 60 s de recuperación): seis estados del proveedor, cinco tasas de acierto (99/98/96/90/50 %), dos políticas de interruptor en dos niveles de tráfico, cuatro escalones de llegada (20/50/100/200 sol/s) y celdas de estampida para aislar la coalescencia. | p95 y p99 en el servicio; **fracción exacta de cotizaciones por encima de 475 ms** (conteo directo de buckets, métrica decisoria); proporción resuelta con valor de respaldo; latencia del adaptador cortada por fase; tiempo hasta la apertura del interruptor; invocaciones en vuelo y coalescidas; lag del bucle de eventos. | **100 %** | · [Diseño del experimento](Diseno-experimento-HA-01) <br> · [Informe del experimento](Informe-experimento-HA-01) <br> · [Informe detallado](Informe-resultados-HA-01) <br> · [Estado de las corridas](https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/blob/feature/experimento-h01/experimentos/ha01/ESTADO_EXPERIMENTO.md) <br> · [Implementación y datos crudos](https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/tree/feature/experimento-h01/experimentos/ha01) |

**Trazabilidad de la evidencia cruda.** En ambos experimentos cada cifra citada es recalculable sin reproducir las corridas: los datos crudos por corrida están versionados en el repositorio de código (métricas finales, configuración efectiva, verificaciones de sanidad, resumen de k6 y series temporales segundo a segundo), junto con el consolidado en CSV y las figuras del informe. En HA-01 se versiona además una **instantánea completa de la base de Prometheus** (raspado de 1 s, 20 MB comprimidos) que cubre toda la campaña, de modo que cualquier percentil puede recalcularse **por fase** sin volver a correr nada.

> [!NOTE]
> Los enlaces de HA-01 apuntan a la rama **`feature/experimento-h01`**, no a `main`: la carpeta `experimentos/ha01` sólo existe en esa rama mientras se resuelve su integración, porque `main` mantiene otra estructura de directorios (`experiments/ha-01-cotizacion-openfinance`, con la implementación previa a la campaña). Los enlaces a esa rama son estables; los mismos enlaces contra `main` devuelven 404.

### 2.2 Análisis de resultados: ¿se cumplieron las hipótesis de diseño?

**Dictamen global**

| Experimento | Hipótesis de diseño | ¿Se cumplió? | Lectura |
|---|---|:---:|---|
| **HA-08** | **HD-08** — La separación del modelo de lectura (CQRS) es **necesaria** para cumplir `EC-LAT-11` (p95 ≤ 150 ms) | ❌ **No se confirma** | La línea base sin CQRS ya satisface el ASR con **19× de margen**. El experimento no fracasó: su aportación es precisamente demostrar que la complejidad propuesta no hace falta al volumen ensayado. |
| **HA-01** | **HD-01** — Tratar la invocación de Open Finance como **actualización oportunista** permite cumplir `EC-LAT-01`/`EC-LAT-02` con el proveedor sano **y también degradado** (`EC-LAT-09`) | ✅ **Se confirma**, con un matiz que el diseño no anticipaba | El brazo C cumple en los **seis** estados del proveedor. El matiz: el desacople no hace falta frente a *cualquier* degradación, sino frente al proveedor que **falla a medias** —lento o intermitente—. Con el proveedor caído, el circuit breaker basta por sí solo. |

**Detalle por sub-hipótesis — HA-08** *(informe completo: [Informe HA-08](Informe-experimento-HA-08) · [detallado](Informe-resultados-HA-08-v2))*

| Sub-hipótesis | Veredicto | Evidencia |
|---|:---:|---|
| **HD-08.1** — La lectura directa sobre el modelo normalizado no alcanza el p95 objetivo | ❌ **Refutada** | Brazo A: **p95 = 7,86 ms** contra un umbral de 150 ms — 19× de margen, 0 % de error en las 9 corridas contrabalanceadas. Validado además con `shared_buffers` reducido 4× y el conjunto caliente dispersado: el p95 solo sube a 8,19 ms (+4,2 %). |
| **HD-08.2** — La proyección materializada reduce el p95 en ≥ 60 % | ❌ **Refutada en magnitud** | Brazo B: p95 = 6,19 ms. La reducción real frente a A es del **21 %**, no del 60 %, y representa **< 1,2 % del umbral**. |
| **HD-08.3** — El caché en memoria aporta una mejora adicional | ❌ **Refutada en la dirección contraria** | Brazo C: p95 = 6,72 ms — **9 % peor que B**. Con el *hit-rate* real (7,6 % a TTL 30 s) la mayoría de peticiones paga la serialización y escritura a Redis sin beneficiarse. Subir el TTL a 300 s eleva el *hit-rate* a 32-33 % pero **empeora** el p95. |
| **HD-08.4** — El lag de la proyección se mantiene ≤ 2 s | ✅ **Aceptada** | Lag p95 ≤ **50 ms** bajo carga concurrente de lectura y escritura (~5 eventos/s sostenidos). |

**Detalle por sub-hipótesis — HA-01** *(informe completo: [Informe HA-01](Informe-experimento-HA-01))*

| Sub-hipótesis | Veredicto | Evidencia |
|---|:---:|---|
| **HD-01.1** — Con el proveedor sano cumplen los tres brazos | ✅ **Confirmada** | p95: A 174,1 ms · B 64,9 ms · C 64,9 ms, contra un umbral de 225 ms. |
| **HD-01.2** — Con el proveedor degradado solo cumple el brazo C | ⚠️ **Confirmada solo en parte** | C cumple en los seis estados. **B también cumple** en `degradado`, `sin respuesta` y `caído`; solo incumple con el proveedor `lento` (1,28 % sobre 475 ms) e `intermitente` (1,10–1,25 %). |
| **HD-01.3** — El camino degradado es más rápido que el camino frío | ⚠️ **Depende del estado** | Solo se cumple con el interruptor abierto. Con el proveedor `lento` el interruptor **nunca abre**, y el camino degradado (189 ms) resulta **más lento** que el frío con proveedor sano (159 ms). |
| **HD-01.4** — C sostiene el umbral con tasa de acierto ≥ 96 % | ❌ **Refutada** | En C el acierto **no decide el percentil**: el peor caso es ~190 ms con cualquier acierto, incluso al 50 %. Quien depende del acierto es **B**, cuyo mínimo está alrededor del **97 %**. |
| **HD-01.5** — Las peticiones sacrificadas hasta abrir el interruptor son < 1 % con tráfico alto | ⚠️ **Se mide en B, no en C** | En C las cuatro celdas cumplen con holgura porque ninguna petición espera más que el presupuesto: el efecto es invisible. En C el interruptor **no protege la latencia**, protege el pool y al proveedor. |
| **HD-01.6** — Con tráfico bajo el umbral por conteo no mantiene las sacrificadas bajo el 1 %, y el de tasa sí | ✅ **Confirmada** | Política **por conteo** con tráfico bajo: **1,19 % sobre 475 ms y p99 de 716 ms** — rompe el ASR. Política **por tasa**: 0,24 % (alto) y 0,77 % (bajo), nunca incumple. |
| **HD-01.7** — Sin coalescencia, los fallos concurrentes sobre la misma clave saturan el pool | ✅ **Confirmada** | Celda de estampida (20 claves, TTL 2 s): C llega a **101 invocaciones en vuelo sobre un pool de 40**; C′ coalesce 577 y queda en **20**. La latencia apenas cambia (183 contra 184 ms). |
| **HD-01.8** — Al recuperarse el proveedor, el interruptor cierra sin estampida en ≤ 60 s | ✅ **Confirmada** | El interruptor cierra entre 5 y 14 s; el respaldo vuelve bajo el 5 % entre 0 y 26 s; el pico de invocaciones **no supera la línea base** (8,4 contra 10,3/s). |

**Restricciones de presupuesto evaluadas en HA-01**

| Restricción | Veredicto | Evidencia |
|---|:---:|---|
| `EC-LAT-08` — timeout duro de 700 ms en el adaptador | ✅ **Se cumple** | Aplicado de forma idéntica en los cuatro brazos; ninguna llamada lo excede. |
| `EC-LAT-07` — ≤ 120 ms por dependencia externa | ❌ **Se incumple** | Con el proveedor **lento**, el p95 del adaptador cortado por fase es de **495,6 ms y el 99,78 % de sus llamadas excede el presupuesto**. El único estado degradado en que se cumple es `caído` (19,7–85,1 ms), y se cumple **por el interruptor**, que al abrir corta las llamadas sin tocar al proveedor. Con el proveedor sano se cumple **al filo**: 114,9–121,8 ms. |

> **El incumplimiento de `EC-LAT-07` no debilita HD-01, la refuerza.** Si la dependencia cupiera en 120 ms cabría preguntar para qué hace falta la actualización oportunista. Lo que muestra la evidencia es lo contrario: con el proveedor degradado la dependencia **no cabe**, y por eso el desacople no es una optimización sino **la condición para cumplir el ASR de cotización**. El brazo C cumple justamente porque *abandona* al agotar el presupuesto, que es el mecanismo bajo prueba.

**El hallazgo principal de HA-01: el mérito del interruptor y el del desacople son separables**

Con fallos intermitentes del 30 %, **el circuit breaker no llega a abrir en ningún brazo** —no se alcanzan diez fallos consecutivos ni el 50 % de la ventana, `breaker_max = 0` en las ocho corridas— y aun así **B incumple (1,10–1,25 %) y C cumple (0,00 %)**. Como el interruptor no interviene en ninguno de los dos, la diferencia es atribuible **solo al desacople**. Es el argumento más fuerte del experimento porque elimina la explicación alternativa, y se verificó bajo los **dos modelos de fallo** posibles (fallo atado al cliente y fallo derivado de un contador por petición), con el resultado manteniéndose en ambos.

**Decisiones que merecen ser corregidas o revisadas** *(se materializan en [§3.1](#31-modelos-de-arquitectura-y-diseño-ajustados-conforme-a-los-resultados-de-experimentación))*

| # | Decisión | Estado |
|---|---|---|
| 1 | Atribuir la protección del presupuesto de latencia únicamente a la actualización oportunista ([§1.2.4 semana 5](Hoja-de-trabajo-semana-5#124-razonamiento-sobre-las-principales-decisiones-de-arquitectura-tomadas-en-este-modelo)) | 🔧 **Corregir** — separar qué hace el interruptor y qué hace el desacople |
| 2 | Modelo de fallas de cinco estados del proveedor | 🔧 **Corregir** — añadir `intermitente`; `lento` es el que materializa `EC-LAT-09`; `degradado` es en la práctica una caída |
| 3 | Política del interruptor sin definir | 🔧 **Decidir** — adoptar **por tasa sobre ventana deslizante**; la de conteo rompe el ASR con tráfico bajo |
| 4 | `EC-LAT-09` medido solo por latencia | 🔧 **Revisar** — añadir la **proporción con respaldo** como segunda medida de respuesta |
| 5 | `EC-LAT-07` como restricción de diseño (≤ 120 ms) | ⚠️ **Revisar** — se incumple con el proveedor degradado; el diseño lo absorbe por abandono, pero la restricción debe redactarse con esa salvedad |
| 6 | CQRS para el estado de siniestro | ✅ **Confirmada su no adopción** — HA-08 demuestra que no hace falta para `EC-LAT-11` |
| 7 | Umbral de respaldo aceptable para actuaría | ⏳ **Brecha abierta** — no se resuelve con más corridas; requiere decisión de negocio |

---

## 3. Documento de arquitectura ajustado

### 3.1 Modelos de arquitectura y diseño ajustados conforme a los resultados de experimentación

En la [semana 6](Hoja-de-trabajo-semana-6#31-modelos-de-arquitectura-y-diseño-ajustados-conforme-a-los-resultados-de-experimentación) solo se disponía del dictamen de HA-08, que **confirmó** la arquitectura vigente en vez de cambiarla: como las vistas publicadas nunca incorporaron el proyector, la proyección materializada ni el caché de estado, refutar la necesidad de CQRS no obligaba a modificar ningún diagrama.

**Con HA-01 cerrado la situación es distinta.** Su evidencia no contradice la topología publicada —el montaje no introdujo componentes nuevos: cada pieza corresponde a un `«component»` o `«datastore»` ya publicado—, pero **sí obliga a corregir el razonamiento, el modelo de fallas, la redacción de dos escenarios de calidad y la parametrización de tres tácticas**.

**Ninguna vista cambia: no se añade, quita ni mueve un solo componente, conector, nodo ni entidad.** Los modelos publicados se confirman tal como están y los ajustes se concentran íntegramente en el **diseño detallado** —parametrización de tácticas, razonamiento y redacción de escenarios—, que es donde la evidencia del experimento tiene efecto.

![Modelo de componentes — Solventa](files/componentes_semana5.svg)

**El brazo C validado es exactamente este modelo.** El montaje de HA-01 no introdujo ningún componente: `:MsCotización`, `:CacheOF`, `:AdaptadorOF` y `:MotorRaiting` son los `«component»` ya publicados, y Toxiproxy y el doble del proveedor se declararon instrumentación. Modelo vigente y fuente de verdad en [§1.2 de la semana 5](Hoja-de-trabajo-semana-5#12-vista-funcional--modelo-de-componentes); aquí se reproduce para poder seguir el razonamiento sin salir de la página.

> **Alcance de lo validado.** HA-01 ejercitó el **camino de cotización** (`:MsCotización` → `:CacheOF` → `:AdaptadorOF`). El **camino de perfilamiento** —el *fan-out* de `:MsPerfilamiento` hacia `:AdaptadorOF` **y** `:AdaptadorOD`, visible en el diagrama— comparte ese mismo adaptador y **no se ejercitó**. Hereda por tanto dos problemas abiertos que se detallan abajo: la aritmética que justifica su paralelismo descansa en `EC-LAT-07`, que el experimento refuta, y el *bulkhead* del adaptador está dimensionado por proveedor y no por consumidor. Esa distinción no está anotada sobre la figura: el diagrama no se modifica en esta entrega.

**Ajustes por vista y modelo**

| Vista / modelo | Ajuste realizado conforme a la experimentación | Modelo |
|---|---|---|
| **Vista funcional — componentes** | **Topología sin cambios; razonamiento corregido.** Los cuatro componentes del camino de cotización (`:MsCotización`, `:CacheOF`, `:AdaptadorOF`, `:MotorRaiting`) y sus conectores se confirman: el brazo C validado es exactamente el modelo publicado. Lo que cambia es **§1.2.4**, que atribuía toda la protección del presupuesto a la actualización oportunista. La redacción ajustada separa los dos mecanismos: el **circuit breaker** protege frente al proveedor **caído** (fallo limpio y detectable); el **desacople** es el único que protege frente al proveedor **lento o intermitente**, donde el interruptor nunca llega a abrir porque el proveedor responde dentro del timeout duro. <br><br>Para la consulta de estado de siniestro se mantiene `:MsSiniestros` sobre `:DBSiniestros` **sin proyector ni almacén de proyección** —el brazo A validado por HA-08— y la réplica de `:DBSiniestros` sigue **pasiva**, fuera del camino de lectura. | [Ver modelo](Hoja-de-trabajo-semana-5#12-vista-funcional--modelo-de-componentes) |
| **Vista de despliegue — AWS** | **Sin nodos nuevos, con una salvedad de alcance.** HA-01 valida el diseño desplegado **en el camino de cotización**: `ElastiCache Redis` se confirma como `:CacheOF` —es la pieza que sostiene el ~96 % de resoluciones con dato real— y el grupo de escalado de cotización se confirma dimensionado: la latencia es **plana de 20 a 200 sol/s** (p95 de 65 ms, p99 entre 138 y 149 ms). HA-08 descarta introducir un nodo de proyector o una instancia de Redis para el estado de siniestro.<br><br>**Lo que HA-01 no valida y obliga a corregir el razonamiento de [§1.3.4](Hoja-de-trabajo-semana-5#134-razonamiento-sobre-las-principales-decisiones-de-arquitectura-tomadas-en-este-modelo):** ese apartado justifica el *fan-out* paralelo de `:MsPerfilamiento` hacia `:AdaptadorOF` y `:AdaptadorOD` con la aritmética «120 ms por dependencia × 2 en paralelo = 120 ms de los 400 que da `EC-LAT-03`». Esa aritmética **descansa en `EC-LAT-07`, que el experimento acaba de refutar**: con proveedor lento el adaptador está en 495,6 ms y el 99,78 % de sus llamadas excede los 120 ms. El paralelo sigue siendo mejor que el serie, pero con dependencia degradada el fan-out cuesta hasta el timeout duro de 700 ms, que por sí solo excede los 400 ms del escenario. **`EC-LAT-03` y `EC-LAT-04` quedan sin evidencia frente a dependencia degradada** y son candidatos a experimento propio. | [Ver modelo](Hoja-de-trabajo-semana-5#13-vista-de-despliegue--aws) |
| **Vista de información** | **Sin cambios en el modelo.** Se conserva el esquema transaccional normalizado de siniestros —el desnormalizado `siniestros_r` existía solo en el montaje de HA-08 y **no se promueve**— y en el lado de cotización se confirma la política de valor de respaldo (§1.4.4): `:CacheOF` mantiene la copia local con último valor conocido, que es lo que el experimento validó.<br><br>El experimento hizo visible que **el origen y la edad del dato con que se tarifica son observables y medibles** —`origen ∈ {cache, open_finance, fallback, default}` y la antigüedad asociada, nula por diseño en el perfil por defecto, que no tiene marca de tiempo—. En esta iteración viven como **instrumentación**, que es el nivel en que la evidencia los respalda, y no se promueven a atributos persistidos de la entidad de cotización: hacerlo es una decisión de alcance que se evalúa en PF2 junto con el umbral de respaldo de actuaría. **Ninguna entidad, relación ni clave del modelo cambia.** | [Ver modelo](Hoja-de-trabajo-semana-5#14-vista-de-información) |
| **Diseño detallado — tácticas y patrones** | **Es donde se concentran los ajustes.** Cuatro cambios: **(a)** la táctica de *circuit breaker* se parametriza con política **por tasa sobre ventana deslizante**, no por conteo, con la evidencia de que la de conteo rompe el ASR con tráfico bajo (1,19 % sobre 475 ms, p99 de 716 ms); **(b)** el *aislamiento de recursos* se dimensiona **por proveedor y por consumidor** —hoy es solo por proveedor, y `:MsCotización` y `:MsPerfilamiento` comparten el pool de `:AdaptadorOF` pese a tener picos no correlacionados por diseño ([§1.2.4](Hoja-de-trabajo-semana-5#124-razonamiento-sobre-las-principales-decisiones-de-arquitectura-tomadas-en-este-modelo)); HA-01 midió **101 invocaciones en vuelo sobre un pool de 40**, y como `PoolTimeout` se excluye del cómputo de fallas del proveedor el interruptor no abriría: la cotización se degradaría con el tercero sano y sin señal que lo explicara. Se dimensiona además sobre las **tareas de refresco en segundo plano**, no solo sobre las conexiones; **(c)** la *coalescencia por clave* (brazo C′) queda como táctica **condicionada**: con el patrón de acceso ensayado hubo **0 coalescencias**, y donde sí aplica protege el pool y al proveedor, **no el percentil**; **(d)** se registra que `EC-LAT-11` se satisface **sin tácticas de separación del modelo de lectura**, y que la evidencia de aislamiento de carga de HA-08 (~2,5× de CPU sobre PostgreSQL en el brazo A) queda como insumo para un experimento futuro sobre ese atributo, no de latencia. | [Ver diseño detallado](Hoja-de-trabajo-semana-5#2-diseño-detallado-de-arquitectura) |
| **Escenarios de calidad** | **Dos escenarios se ajustan y uno se matiza.** `EC-LAT-09` incorpora la **proporción de cotizaciones resueltas con valor de respaldo** como **segunda medida de respuesta**, junto a la latencia: el experimento demostró que el brazo A cumple el umbral con el proveedor caído tarifando el **98,9 %** con perfil por defecto, es decir, cumpliendo la latencia por un camino que el propio diseño declara inaceptable. Además se declara que el estado que materializa su estímulo es **`lento`** (no responde dentro de su presupuesto), y se añade **`intermitente`** como sexto estado del modelo de fallas. `EC-LAT-07` se mantiene como presupuesto objetivo pero se **redacta con la salvedad medida**: no se cumple frente a un proveedor degradado, y el diseño lo absorbe abandonando la espera, no haciendo caber la dependencia. | [Ver escenarios](Hoja-de-trabajo#requisitos-de-calidad) |

**Documentos de diseño que se corrigen con los valores medidos**

| Documento | Corrección |
|---|---|
| [Diseño de experimento HA-01](Diseno-experimento-HA-01) · sub-hipótesis | **HD-01.4** se reescribe: *«Con el proveedor lento, el p99 de B cumple solo con acierto ≥ 97 %. El p99 de C cumple con cualquier acierto; lo que depende del acierto es la proporción resuelta con respaldo.»* **HD-01.5** y **HD-01.6** se reformulan para evaluarse sobre el brazo **B**, que es donde el interruptor tiene efecto medible sobre la latencia. |
| [Diseño de experimento HA-01](Diseno-experimento-HA-01) · Anexo A | Se añade el estado **`intermitente`** (30 % de fallos) como sexto estado y se declara que **`degradado`**, con 820 ± 120 ms, se comporta en la práctica como una caída: todas sus llamadas superan el timeout duro. |
| [Diseño de experimento HA-01](Diseno-experimento-HA-01) · Anexo G | Se rehace el reparto interno del brazo C con los valores medidos: el Anexo predecía 110 ms para el camino degradado y 210 ms para el frío; **el camino frío cuesta ~160 ms** y el degradado depende de si el interruptor abrió. |
| [Diseño de experimento HA-01](Diseno-experimento-HA-01) · Anexo B | Se unifican los estados del proveedor con el Anexo A y se declara el umbral de respaldo como segunda medida de respuesta de `EC-LAT-09`. |
| [Hoja de trabajo semana 5](Hoja-de-trabajo-semana-5#134-razonamiento-sobre-las-principales-decisiones-de-arquitectura-tomadas-en-este-modelo) · §1.3.4 | La aritmética que justifica el *fan-out* paralelo declaraba ser *«la única forma aritméticamente viable»* sobre la premisa de que `EC-LAT-07` se cumple. Se corrige: es condición necesaria **con los proveedores sanos**; con dependencia degradada el fan-out cuesta hasta 700 ms y excede los 400 ms de `EC-LAT-03`. |
| [Hoja de trabajo semana 5](Hoja-de-trabajo-semana-5#2-diseño-detallado-de-arquitectura) · táctica de *bulkhead* | El pool pasa a dimensionarse **por proveedor y por consumidor**, con la evidencia de saturación de HA-01 y la exclusión de `PoolTimeout` del cómputo de fallas del proveedor. |
| Escenario `EC-LAT-09` · segunda medida de respuesta | Se declara la proporción resuelta con valor de respaldo junto a la latencia. **Queda abierto para PF2** si esa medida debe persistirse por cotización —lo que sí obligaría a revisar el modelo de datos— o basta con observarla como métrica agregada; la decisión depende del umbral que fije actuaría. En esta iteración **no se modifica ninguna entidad**. |


---

## 4. Versión inicial del plan de trabajo Proyecto Final 2

### 4.1 Plan de trabajo para los sprints 1, 2 y 3

> **Documento completo:** [Plan de trabajo · Proyecto Final 2 — Solventa](Plan-de-trabajo-PF2-Solventa)

El plan reparte el alcance del PF2 en **tres sprints** (S1 y S2 de 2 semanas, S3 de 3 semanas), con la velocidad del equipo derivada de la estimación por desarrollador y no supuesta.

| | |
| --- | --- |
| Historias de usuario en SOLV (sin etiqueta `ha`) | **120 HU · 399 SP** |
| De ellas, MVP | **100 HU · 304 SP** |
| Capacidad de los tres sprints (velocidad calculada) | **137 SP** |
| Comprometido en el plan | **131 SP · 58 HU** |
| Holgura reservada | **6 SP** (colchón de arranque en S1) |

**Velocidad del equipo.** No hay histórico de sprints —este es el primer sprint del equipo junto—, así que la velocidad se deriva de la estimación por desarrollador sobre la historia de referencia: HU-6 (5 SP) se desglosó en actividades técnicas y el *planning poker* de los cuatro integrantes (3, 5, 3, 3) dio **12 h para 5 SP → 2,4 h por punto de historia**.

| | Sprint 1 | Sprint 2 | Sprint 3 | Total |
| --- | ---: | ---: | ---: | ---: |
| Semanas | 2 | 2 | 3 | 7 |
| Capacidad neta (h) | 94 | 94 | 142 | 330 |
| **Velocidad (SP)** | **39** | **39** | **59** | **137** |
| **Comprometido** | **33** | **39** | **59** | **131** |
| Holgura | 6 | 0 | 0 | 6 |
| % de la velocidad | 85 % | 100 % | 100 % | 96 % |

**Sprint 1 deliberadamente aliviado (85 %).** Se aplica la recomendación de clase: aunque S1 y S2 duren lo mismo, el primero se va en organización del equipo, infraestructura, *pipelines* y primer contacto con el stack. Las 6 SP de colchón **no se redistribuyen**: absorben el arranque.

| Sprint | Tema | Recorridos §5.1 cerrados al final |
| --- | --- | --- |
| **S1** | Fundación + motor de cotización + reconsulta + *harness* web y móvil | — (núcleo del #1 sin canal) |
| **S2** | Recorrido #1 completo con canal, BFF, carga e identidad; app móvil navegable e internacionalizada; núcleo del #2 | **#1** cotización embebida |
| **S3** | Cierre de los cinco recorridos restantes, login y estados de canal | **#2, #3, #4, #5, #6** |

**Criterio de asignación**, aplicado en este orden ([§4 del plan](Plan-de-trabajo-PF2-Solventa#4-criterio-de-asignación)):

1. **ASR de latencia y escalabilidad primero.** Las HU que sostienen `EC-LAT-*` y `EC-ESC-*` entran antes que las que no tienen ASR asociado. Por eso el ciclo de vida de póliza (recorrido #6, sin ASR de latencia ni escalabilidad) cierra en S3 y es el primero en adelgazarse.
2. **El lab antes del experimento.** Repos, imágenes, nube, dobles y ambiente de carga están en S1/S2 porque sin ellos no hay evidencia que mostrar de HA-01, HA-02, HA-07, HA-09 y HA-10.
3. **Móvil desde el Sprint 1.** S1 monta el *harness* JUnit, S2 entrega la app navegable (shell, idioma, onboarding, oferta) y S3 cierra los recorridos.
4. **Dependencias INVEST.** Catálogo → prima → oferta → aceptación → emisión. Consentimiento antes del adaptador de perfilamiento. BFF antes de las UIs que lo consumen. Shell e idioma antes de las pantallas que formatean moneda y fecha (HU-93/HU-94 junto a HU-11). Login junto al validador JWT móvil (HU-90 con HU-76).
5. **Recorrido recorrible, no solo demostrable.** Una HU de canal entra si sin ella el recorrido no se puede completar en la app (entrar, navegar, pedir permiso al sistema operativo, ver el resultado de negocio).

#### Carga comprometida por sprint

> `SP cat.` es la estimación del catálogo; `SP neg.` es la estimación tras la renegociación de alcance (ver más abajo). El compromiso se cuenta sobre `SP neg.`

**Sprint 1 — 33 SP · 14 HU** · *Fundación y motor de cotización*

| Jira | HU | Nombre | Épica | SP cat. | SP neg. |
| --- | --- | --- | --- | ---: | ---: |
| SOLV-94 | HU-1 | Catálogo mínimo (1 ramo) | E1 | 2 | **2** |
| SOLV-95 | HU-2 | Publicar catálogo al socio | E1 | 2 | **2** |
| SOLV-96 | HU-3 | Recibir solicitud de cotización | E1 | 3 | **2** |
| SOLV-97 | HU-4 | Calcular prima con reglas | E1 | 5 | **5** |
| SOLV-98 | HU-5 | Combinar factor de riesgo (stub) | E1 | 3 | **2** |
| SOLV-99 | HU-6 | Devolver oferta en firme | E1 | 2 | **2** |
| SOLV-100 | HU-7 | Reconsultar oferta por id | E1 | 2 | **2** |
| SOLV-163 | HU-70 | Repositorios del equipo | E7 | 2 | **2** |
| SOLV-164 | HU-71 | Imágenes Docker base | E7 | 3 | **2** |
| SOLV-171 | HU-78 | Red y clúster cloud (mínimo) | E7 | 5 | **3** |
| SOLV-178 | HU-85 | Harness unitario del núcleo (PyTest) | E7 | 2 | **2** |
| SOLV-179 | HU-86 | Harness unitario web (Karma) | E7 | 3 | **2** |
| SOLV-180 | HU-87 | Harness unitario móvil (JUnit) | E7 | 3 | **2** |
| SOLV-182 | HU-89 | Ambiente cloud de experimentos | E7 | 5 | **3** |
| | | | **Total** | 42 | **33** |

**Sprint 2 — 39 SP · 16 HU** · *Cierre del recorrido #1 con canal, identidad y app móvil navegable*

| Jira | HU | Nombre | Épica | SP cat. | SP neg. |
| --- | --- | --- | --- | ---: | ---: |
| SOLV-101 | HU-8 | Shell UI Web | E1 | 3 | **2** |
| SOLV-103 | HU-10 | UI web cotización | E1 | 3 | **2** |
| SOLV-104 | HU-11 | Ver oferta (Android) | E1 | 5 | **3** |
| SOLV-105 | HU-12 | Aceptar oferta vigente | E2 | 2 | **2** |
| SOLV-106 | HU-13 | Decisión automática de suscripción | E2 | 3 | **2** |
| SOLV-108 | HU-15 | Cobro de prima (stub idempotente) | E2 | 3 | **2** |
| SOLV-109 | HU-16 | Emitir póliza | E2 | 3 | **3** |
| SOLV-110 | HU-17 | Firma electrónica (stub) | E2 | 2 | **2** |
| SOLV-138 | HU-45 | Onboarding con datos y documento | E4 | 5 | **2** |
| SOLV-139 | HU-46 | Consentimiento de datos | E4 | 3 | **2** |
| SOLV-218 | HU-93 | Shell de navegación cliente (Android) | E4 | 3 | **2** |
| SOLV-219 | HU-94 | Idioma y región (Android) | E4 | 3 | **3** |
| SOLV-165 | HU-72 | Contrato BFF Web | E7 | 5 | **3** |
| SOLV-166 | HU-73 | Contrato BFF Móvil | E7 | 5 | **3** |
| SOLV-172 | HU-79 | Pruebas de carga de cotización | E7 | 5 | **3** |
| SOLV-181 | HU-88 | Ambiente de integración con dobles | E7 | 5 | **3** |
| | | | **Total** | 58 | **39** |

**Sprint 3 — 59 SP · 28 HU** · *Cierre de los cinco recorridos restantes, login y estados de canal*

| Jira | HU | Nombre | Épica | SP cat. | SP neg. |
| --- | --- | --- | --- | ---: | ---: |
| SOLV-111 | HU-18 | Consultar póliza emitida | E2 | 2 | **2** |
| SOLV-112 | HU-19 | UI web suscripción y emisión | E2 | 3 | **2** |
| SOLV-113 | HU-20 | UI móvil aceptar y póliza | E2 | 5 | **3** |
| SOLV-223 | HU-99 | UI de suscripción rechazada (Android) | E2 | 2 | **1** |
| SOLV-115 | HU-22 | Reportar siniestro | E3 | 5 | **3** |
| SOLV-224 | HU-101 | Permisos JIT de cámara y fotos | E3 | 3 | **2** |
| SOLV-221 | HU-97 | Confirmación de aviso de siniestro (Android) | E3 | 2 | **1** |
| SOLV-119 | HU-26 | Ver aviso en back-office | E3 | 3 | **2** |
| SOLV-120 | HU-27 | Aprobar o rechazar aviso | E3 | 2 | **2** |
| SOLV-122 | HU-29 | Pagar siniestro de bajo monto (stub) | E3 | 3 | **2** |
| SOLV-123 | HU-30 | Estados del siniestro | E3 | 3 | **3** |
| SOLV-124 | HU-31 | Lista de siniestros (Android) | E3 | 3 | **2** |
| SOLV-125 | HU-32 | Recibir evento paramétrico (stub) | E3 | 3 | **2** |
| SOLV-126 | HU-33 | Evaluar umbral paramétrico | E3 | 2 | **2** |
| SOLV-127 | HU-34 | Disparar pago paramétrico (stub) | E3 | 3 | **2** |
| SOLV-129 | HU-36 | Vista móvil paramétrico | E3 | 3 | **2** |
| SOLV-146 | HU-53 | Consentimiento de perfilamiento | E5 | 2 | **2** |
| SOLV-147 | HU-54 | Adaptadores stub Open Finance / Open Data | E5 | 3 | **2** |
| SOLV-148 | HU-55 | Perfil y oferta explicable | E5 | 5 | **3** |
| SOLV-149 | HU-56 | Degradar perfilamiento lento | E5 | 3 | **2** |
| SOLV-150 | HU-57 | UI móvil oferta vida hipotecario | E5 | 3 | **2** |
| SOLV-152 | HU-59 | Renovar póliza | E6 | 3 | **2** |
| SOLV-154 | HU-61 | Cancelar póliza | E6 | 2 | **2** |
| SOLV-215 | HU-90 | Login con correo y contraseña | E4 | 3 | **2** |
| SOLV-167 | HU-74 | Validar JWT Web | E7 | 3 | **2** |
| SOLV-168 | HU-75 | Autorizar roles Web | E7 | 3 | **2** |
| SOLV-169 | HU-76 | Validar JWT Móvil | E7 | 2 | **2** |
| SOLV-176 | HU-83 | Framework E2E | E7 | 8 | **3** |
| | | | **Total** | 87 | **59** |

**Alcance renegociado, no inflado.** El catálogo MVP (304 SP) no cabe en 137 SP de capacidad. El plan no infla la velocidad ni recorta recorridos: **renegocia el tamaño de las historias** hasta que los seis recorridos del enunciado §5.1 quepan en la capacidad real. Tres movimientos, detallados en [§5 del plan](Plan-de-trabajo-PF2-Solventa#5-renegociación-del-alcance):

- **(a) Historias ya resueltas en el Proyecto Final 1.** Los mockups navegables web y móvil ya se construyeron; la infraestructura y el ambiente de experimentos ya están montados y corriendo. Se reestiman a lo que falta: versionar, hacer destruible, documentar. *(HU-71, HU-78, HU-79, HU-88, HU-89)*
- **(b) Fusiones — una capacidad, una historia.** La foto entra dentro del aviso de siniestro (HU-23 → HU-22); un solo validador de JWT sirve a web y móvil (HU-77 → HU-76); un solo mecanismo de aviso in-app cubre estado de siniestro y pago paramétrico (HU-35 → HU-31).
- **(c) Canal delgado.** Una vista por paso del recorrido, sin estados vacíos ricos; errores solo donde el negocio, el sistema operativo o el ASR los imponen. Las UIs bajan de 3–5 SP a 1–3 SP.

**Efecto:** 304 SP de MVP → **131 SP comprometidos** (sobre 187 SP de catálogo) + **117 SP declarados explícitamente fuera** del compromiso. Los seis recorridos del enunciado §5.1 siguen cerrando. El detalle historia por historia de lo que queda fuera y por qué está en [§6 · Fuera del compromiso](Plan-de-trabajo-PF2-Solventa#fuera-del-compromiso--117-sp-del-catálogo).

**Historias de arquitectura.** Las 23 HA del catálogo (etiqueta `ha`) quedan **fuera del conteo de capacidad**: no se desarrollan como producto. Cada una se evidencia con un experimento o *spike* sobre las HU que ya están en el sprint correspondiente. Ver [§7 Evidencia de los ASR por sprint](Plan-de-trabajo-PF2-Solventa#7-evidencia-de-los-asr-por-sprint).

**Riesgos y restricciones del plan** están declarados en [§9](Plan-de-trabajo-PF2-Solventa#9-riesgos-del-plan) y [§12](Plan-de-trabajo-PF2-Solventa#12-restricciones-del-plan-versión-saneada).

### 4.2 Detalle de historias de usuario refinadas para el Sprint 1

> **Documento de seguimiento:** [HU pendientes de refinamiento · PF2](HU-pendientes-refinamiento-PF2) · **Backlog del Sprint 1:** [§10 Arranque del backlog del Sprint 1](Plan-de-trabajo-PF2-Solventa#10-arranque-del-backlog-del-sprint-1)

**Criterio de «historia refinada».** Una HU está refinada cuando su descripción en Jira trae **las 7 piezas** del modelo de referencia ([SOLV-215 · HU-90 Login](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-215)):

| # | Pieza | Qué contiene |
| --- | --- | --- |
| 1 | **Como / quiero / para** | Rol, capacidad y beneficio |
| 2 | **Figma** | Etiquetas `Ejecutar en Figma:` (prototipo navegable) y `Pantalla en Figma:` (frame) |
| 3 | **Imagen** | Captura del frame embebida en la historia |
| 4 | **Navegación** | De dónde llega, a dónde sale, qué barra se ve |
| 5 | **Criterios de aceptación** | Lista de viñetas verificables |
| 6 | **Gherkin** | Mínimo 2 escenarios: camino feliz + alterno o de error |
| 7 | **Paridad y Fuera** | Gemelo del otro canal y qué no incluye |

El detalle del refinamiento de las historias del Sprint 1 y su estado por pieza se lleva en [HU pendientes de refinamiento · PF2](HU-pendientes-refinamiento-PF2), y la evidencia viva está en el tablero de Jira.

---

## 5. Plan de trabajo y tablero

> Se evidencia actualización del plan de trabajo y tablero en la plataforma seleccionada por el equipo: **Jira**.

- [SA — entregables](https://uniandes-team-proyecto.atlassian.net/jira/software/projects/SA/boards/2?filter=&groupBy=none)
- [SOLV — producto](https://uniandes-team-proyecto.atlassian.net/jira/software/projects/SOLV/boards/1/backlog?epics=visible)
- [Historias de arquitectura (HA-01–HA-31)](https://uniandes-team-proyecto.atlassian.net/jira/software/projects/SOLV/list/VRpONxy?jql=project%20%3D%20SOLV%20ORDER%20BY%20cf%5B10019%5D%20ASC)
- [Velocidad del equipo](Velocidad-Equipo)

---

## 6. Video con evidencias

> Video de showcase con las evidencias de la semana 7: prototipo final navegable (web, móvil y back-office), resultados finales de los dos experimentos, ajustes al documento de arquitectura y plan de trabajo del Proyecto Final 2.
