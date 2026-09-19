# HU pendientes de refinamiento · Plan PF2 v2

Historias **web** o **mobile** comprometidas en los Sprints 1, 2 y 3 del [Plan de trabajo PF2](Plan-de-trabajo-PF2-Solventa.md) que todavía **no** están completas en Jira. Revisado contra la descripción actual de cada issue en SOLV.

## Qué significa "refinada"

Una HU está refinada cuando su descripción en Jira trae **las 7 piezas** (modelo: [SOLV-215 · HU-90 Login](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-215)):

| # | Pieza | Ejemplo en HU-90 |
| --- | --- | --- |
| 1 | **Como / quiero / para** | Como cliente con cuenta, quiero ingresar… |
| 2 | **Figma** con etiqueta | `Ejecutar en Figma:` (prototipo) y `Pantalla en Figma:` (frame) |
| 3 | **Imagen** de referencia | Captura del frame embebida |
| 4 | **Navegación** | De dónde llega, a dónde sale, qué barra se ve |
| 5 | **Criterios de aceptación** | Lista de viñetas verificables |
| 6 | **Gherkin** | Mínimo 2 escenarios: camino feliz + alterno/error |
| 7 | **Paridad y Fuera** | Gemelo del otro canal y qué no incluye |

Leyenda: ✅ tiene · ❌ falta · ⚠️ incompleto (p. ej. un solo escenario) · ➖ no aplica (historia técnica sin pantalla)

---

## Resumen

| Grupo | HU | Qué hacer |
| --- | ---: | --- |
| ~~**A. Pantallas web de asesor / operador sin diseño**~~ | ~~8~~ | ✅ **Cerrado.** Frames diseñados, imágenes y Figma enlazados, navegación, aceptación, 2º escenario y Fuera escritos en Jira |
| **B. Historias técnicas (harness / E2E)** | 3 | Escribir criterios de aceptación y Gherkin (no llevan Figma) |
| **C. Pantallas móviles/web con Figma pero incompletas** | 14 | Agregar navegación, criterios de aceptación, 2º escenario, Fuera y ajustar al alcance negociado del plan v2 |
| **Ya refinadas** | 9 | HU-90 (SOLV-215) + las 8 del grupo A |
| **Total pendientes** | **17** | Grupos B y C |

---

## A. Pantallas web de asesor / operador — ✅ cerrado

~~No existe frame en Figma (Lucid: *Falta UI*). Bloquean S2 y S3 si no se diseñan en el refinamiento previo.~~

**Resuelto.** Las 8 pantallas se diseñaron en la página **Back-office · Asesor / Operador** del archivo web, cada una con su camino feliz y su estado alterno (el 2º escenario que faltaba). Las descripciones de Jira ya traen las 7 piezas: Figma, imagen, navegación, aceptación, dos escenarios Gherkin, y paridad / fuera.

Detalle del diseño: [Prototipo web/móvil · sección 6](Prototipo-web-movil#6-prototipo-back-office--asesor--operador) · [Abrir prototipo](https://www.figma.com/proto/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?page-id=127-2&node-id=131-2&starting-point-node-id=131-2&scaling=scale-down-width&content-scaling=fixed&hotspot-hints=1)

| Sprint | Jira | HU | Nombre | Canal | Figma | Imagen | Navegación | Aceptación | Gherkin | Paridad / Fuera | Pantalla · estado alterno |
| :---: | --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| **S2** | [SOLV-101](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-101) | HU-8 | Shell UI Web (asesor) | web | ✅ | ✅ | ✅ | ✅ | ✅ 2 esc. | ✅ | `shell-asesor` · rol sin permiso |
| **S2** | [SOLV-103](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-103) | HU-10 | UI web cotización (asesor) | web | ✅ | ✅ | ✅ | ✅ | ✅ 2 esc. | ✅ | `asesor-cotizacion` · entrada inválida |
| **S3** | [SOLV-112](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-112) | HU-19 | UI web suscripción y emisión (asesor) | web | ✅ | ✅ | ✅ | ✅ | ✅ 2 esc. | ✅ | `asesor-emision` · suscripción rechazada |
| **S3** | [SOLV-119](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-119) | HU-26 | Ver aviso en back-office | web | ✅ | ✅ | ✅ | ✅ | ✅ 2 esc. | ✅ | `bo-cola-avisos` · cola vacía |
| **S3** | [SOLV-120](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-120) | HU-27 | Aprobar o rechazar aviso | web | ✅ | ✅ | ✅ | ✅ | ✅ 2 esc. | ✅ | `bo-aviso-decision` · rechazo sin motivo |
| **S3** | [SOLV-122](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-122) | HU-29 | Pagar siniestro de bajo monto (stub) | web | ✅ | ✅ | ✅ | ✅ | ✅ 2 esc. | ✅ | `bo-pago-parametrico` · reintento idempotente |
| **S3** | [SOLV-152](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-152) | HU-59 | Renovar póliza (operador) | web | ✅ | ✅ | ✅ | ✅ | ✅ 2 esc. | ✅ | `bo-renovar-poliza` · póliza no vigente |
| **S3** | [SOLV-154](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-154) | HU-61 | Cancelar póliza (operador) | web | ✅ | ✅ | ✅ | ✅ | ✅ 2 esc. | ✅ | `bo-cancelar-poliza` · póliza ya cancelada |

---

## B. Historias técnicas sin criterios ni Gherkin

No llevan Figma ni imagen. Deben tener aceptación y Gherkin para poder cerrarse.

| Sprint | Jira | HU | Nombre | Canal | Figma | Imagen | Navegación | Aceptación | Gherkin | Paridad / Fuera | Qué falta |
| :---: | --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| **S1** | [SOLV-179](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-179) | HU-86 | Harness unitario web (Karma) | web | ➖ | ➖ | ➖ | ❌ | ❌ | ❌ | Aceptación: Karma corre en CI y falla el pipeline ante test rojo; Gherkin + test semilla; Fuera |
| **S1** | [SOLV-180](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-180) | HU-87 | Harness unitario móvil (JUnit) | mobile | ➖ | ➖ | ➖ | ❌ | ❌ | ❌ | Aceptación: JUnit Kotlin en CI sin emulador; Gherkin + test semilla; Fuera |
| **S3** | [SOLV-176](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-176) | HU-83 | Framework E2E | web + mobile | ➖ | ➖ | ➖ | ⚠️ solo en texto | ❌ | ❌ | Lista de aceptación (runner + 1 recorrido feliz web), Gherkin, Fuera: E2E móvil (plan v2 §5) |

---

## C. Pantallas con Figma e imagen, pero incompletas

Ya tienen Figma, imagen y Gherkin. Les falta la parte escrita y, en varias, **alinear el texto al alcance negociado en el plan v2**.

| Sprint | Jira | HU | Nombre | Canal | Figma | Imagen | Navegación | Aceptación | Gherkin | Paridad / Fuera | Qué falta |
| :---: | --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| **S2** | [SOLV-104](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-104) | HU-11 | Ver oferta (Android) | mobile | ✅ | ✅ | ❌ | ❌ | ⚠️ 1 esc. | ⚠️ sin Fuera | Navegación, aceptación, escenario oferta vencida; formato de moneda por HU-94 |
| **S2** | [SOLV-138](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-138) | HU-45 | Onboarding con datos y documento | mobile | ✅ | ✅ | ❌ | ❌ | ⚠️ 1 esc. | ⚠️ sin Fuera | Navegación, aceptación, escenario de dato inválido; Fuera: OCR y validación externa |
| **S2** | [SOLV-139](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-139) | HU-46 | Consentimiento de datos | mobile | ✅ | ✅ | ❌ | ❌ | ✅ 2 esc. | ⚠️ sin Fuera | Navegación, aceptación; Fuera: propagación (HA-21) |
| **S2** | [SOLV-218](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-218) | HU-93 | Shell de navegación cliente (Android) | mobile | ✅ | ✅ | ✅ | ❌ | ✅ 3 esc. | ✅ | Aceptación; **ajustar a plan v2**: Inicio mínimo con CTA (sin HU-96) y Perfil solo con Idioma y región (sin HU-91) |
| **S2** | [SOLV-219](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-219) | HU-94 | Idioma y región (Android) | mobile | ✅ | ✅ | ❌ | ❌ | ✅ 3 esc. | ✅ | Navegación y aceptación (4 locales, formateador obligatorio para todas las pantallas móviles, plan v2 §11) |
| **S3** | [SOLV-111](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-111) | HU-18 | Consultar póliza emitida | web | ✅ | ✅ | ❌ | ❌ | ⚠️ 1 esc. | ⚠️ sin Fuera | Navegación, aceptación, escenario póliza inexistente; absorbe HU-47 |
| **S3** | [SOLV-113](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-113) | HU-20 | UI móvil aceptar y póliza | mobile | ✅ | ✅ | ❌ | ❌ | ⚠️ 1 esc. | ⚠️ sin Fuera | Navegación (nav oculta en emisión), aceptación, escenario de fallo de emisión |
| **S3** | [SOLV-223](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-223) | HU-99 | UI de suscripción rechazada (Android) | mobile | ✅ | ✅ | ❌ | ❌ | ⚠️ 1 esc. | ⚠️ sin Fuera | Aceptación; **ajustar a plan v2**: estado dentro del flujo de HU-20 (1 SP) |
| **S3** | [SOLV-115](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-115) | HU-22 | Reportar siniestro | mobile | ✅ | ✅ | ❌ | ❌ | ⚠️ 1 esc. | ⚠️ sin Fuera | Navegación, aceptación, escenario campo obligatorio vacío; **ajustar a plan v2**: formulario único con foto (absorbe HU-23) |
| **S3** | [SOLV-224](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-224) | HU-101 | Permisos JIT de cámara y fotos | mobile | ✅ | ✅ | ❌ | ❌ | ✅ 3 esc. | ⚠️ sin Paridad/Fuera | Navegación y aceptación (rationale + diálogo SO + estado denegado) |
| **S3** | [SOLV-221](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-221) | HU-97 | Confirmación de aviso de siniestro (Android) | mobile | ✅ | ✅ | ❌ | ❌ | ⚠️ 1 esc. | ✅ | Navegación y aceptación; **ajustar a plan v2**: estado final de HU-22 (1 SP) |
| **S3** | [SOLV-124](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-124) | HU-31 | Lista de siniestros (Android) | mobile | ✅ | ✅ | ❌ | ❌ | ⚠️ 1 esc. | ⚠️ sin Fuera | Navegación, aceptación, escenario lista vacía; **ajustar a plan v2**: absorbe aviso in-app de HU-35 |
| **S3** | [SOLV-129](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-129) | HU-36 | Vista móvil paramétrico | mobile | ✅ | ✅ | ❌ | ❌ | ⚠️ 1 esc. | ⚠️ sin Fuera | Navegación, aceptación, 2º escenario; absorbe la traza de HU-37 |
| **S3** | [SOLV-150](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-150) | HU-57 | UI móvil oferta vida hipotecario | mobile | ✅ | ✅ | ❌ | ❌ | ⚠️ 1 esc. | ⚠️ sin Fuera | Navegación, aceptación, escenario perfilamiento degradado (HU-56) |

---

## Ya refinada (modelo de referencia)

| Sprint | Jira | HU | Nombre | Canal | Figma | Imagen | Navegación | Aceptación | Gherkin | Paridad / Fuera |
| :---: | --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **S3** | [SOLV-215](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-215) | HU-90 | Login con correo y contraseña | mobile | ✅ | ✅ | ✅ | ✅ | ✅ 2 esc. | ✅ |

---

**Fuera de esta lista:** las HU del plan sin etiqueta `web` ni `mobile` (núcleo, API, BFF, infraestructura: HU-1–HU-7, HU-12–HU-17, HU-30, HU-32–HU-34, HU-53–HU-56, HU-70–HU-79, HU-85, HU-88, HU-89).
