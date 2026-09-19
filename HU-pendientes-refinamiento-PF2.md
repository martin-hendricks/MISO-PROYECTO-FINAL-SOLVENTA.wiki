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
| ~~**B. Historias técnicas (harness / E2E)**~~ | ~~3~~ | ✅ **Cerrado.** Criterios de aceptación y Gherkin escritos en Jira |
| ~~**C. Pantallas móviles/web con Figma pero incompletas**~~ | ~~14~~ | ✅ **Cerrado.** Navegación, aceptación, 2º escenario, Fuera y ajuste al plan v2 escritos en Jira |
| **Ya refinadas** | 25 | Los tres grupos + HU-90 (SOLV-215) |
| **Total pendientes** | **0** | — |

### Alcance ampliado: las 58 HU del plan

La lista original solo auditaba HU con etiqueta `web` o `mobile`. Una revisión posterior contra el [Plan de trabajo PF2](Plan-de-trabajo-PF2-Solventa.md) encontró que las **33 historias técnicas** comprometidas en S1–S3 (núcleo, API, BFF, infraestructura) también tenían descripción de una sola línea, sin criterios de aceptación ni Gherkin — y el **Sprint 1 completo** estaba en esa situación.

Se refinaron **las 58 HU comprometidas** en los tres sprints. Estado actual:

| Sprint | HU | Con aceptación, Gherkin y Fuera |
| --- | ---: | ---: |
| **S1** | 14 | 14 |
| **S2** | 16 | 16 |
| **S3** | 28 | 28 |
| **Total** | **58** | **58** |

Las historias técnicas no llevan Figma ni imagen: su evidencia es el pipeline, el contrato Pact o la corrida del experimento. Sus criterios se derivan de la [Estrategia de pruebas](Estrategia-de-pruebas) y de los [escenarios de calidad](Escenarios-de-calidad-ajustados-hoja-de-trabajo) — presupuestos reales (p95 ≤ 250 ms en cotización, ≤ 1,5 s en emisión, 50.000 cot/min, autoescalado ≤ 60 s), no cifras inventadas.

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

## B. Historias técnicas — ✅ cerrado

~~No llevan Figma ni imagen. Deben tener aceptación y Gherkin para poder cerrarse.~~

**Resuelto.** Las tres tienen criterios verificables y dos escenarios Gherkin. Se refinaron junto con las otras 30 historias técnicas del plan (ver *Alcance ampliado* arriba).

| Sprint | Jira | HU | Nombre | Canal | Figma | Imagen | Navegación | Aceptación | Gherkin | Paridad / Fuera | Qué falta |
| :---: | --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| **S1** | [SOLV-179](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-179) | HU-86 | Harness unitario web (Karma) | web | ➖ | ➖ | ➖ | ✅ | ✅ 2 esc. | ✅ | Karma en CI, test semilla, cobertura e i18n del canal |
| **S1** | [SOLV-180](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-180) | HU-87 | Harness unitario móvil (JUnit) | mobile | ➖ | ➖ | ➖ | ✅ | ✅ 2 esc. | ✅ | JUnit sin emulador, por capa, cola local e idempotencia |
| **S3** | [SOLV-176](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-176) | HU-83 | Framework E2E | web + mobile | ➖ | ➖ | ➖ | ✅ | ✅ 2 esc. | ✅ | Runner Cucumber + 1 recorrido feliz; E2E móvil declarado fuera |

---

## C. Pantallas con Figma e imagen — ✅ cerrado

~~Ya tienen Figma, imagen y Gherkin. Les falta la parte escrita y, en varias, alinear el texto al alcance negociado en el plan v2.~~

**Resuelto.** Las 14 tienen navegación por shell, criterios de aceptación, segundo escenario Gherkin y bloque Fuera. Las que el plan v2 renegoció llevan además una nota explícita del ajuste (HU-93 Inicio mínimo y Perfil solo con idioma; HU-99 y HU-97 como estados de su flujo padre; HU-22 absorbe la foto de HU-23; HU-31 absorbe el aviso in-app de HU-35; HU-36 absorbe la traza de HU-37; HU-18 absorbe HU-47).

También se refinó **HU-53** (SOLV-146), que la lista original no incluía por tener labels `api`/`core` pese a traer Figma del flujo hipotecario.

| Sprint | Jira | HU | Nombre | Canal | Figma | Imagen | Navegación | Aceptación | Gherkin | Paridad / Fuera | Qué falta |
| :---: | --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| **S2** | [SOLV-104](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-104) | HU-11 | Ver oferta (Android) | mobile | ✅ | ✅ | ✅ | ✅ | ✅ 2+ esc. | ✅ | Refinada |
| **S2** | [SOLV-138](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-138) | HU-45 | Onboarding con datos y documento | mobile | ✅ | ✅ | ✅ | ✅ | ✅ 2+ esc. | ✅ | Refinada |
| **S2** | [SOLV-139](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-139) | HU-46 | Consentimiento de datos | mobile | ✅ | ✅ | ✅ | ✅ | ✅ 2+ esc. | ✅ | Refinada |
| **S2** | [SOLV-218](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-218) | HU-93 | Shell de navegación cliente (Android) | mobile | ✅ | ✅ | ✅ | ✅ | ✅ 2+ esc. | ✅ | Refinada |
| **S2** | [SOLV-219](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-219) | HU-94 | Idioma y región (Android) | mobile | ✅ | ✅ | ✅ | ✅ | ✅ 2+ esc. | ✅ | Refinada |
| **S3** | [SOLV-111](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-111) | HU-18 | Consultar póliza emitida | web | ✅ | ✅ | ✅ | ✅ | ✅ 2+ esc. | ✅ | Refinada |
| **S3** | [SOLV-113](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-113) | HU-20 | UI móvil aceptar y póliza | mobile | ✅ | ✅ | ✅ | ✅ | ✅ 2+ esc. | ✅ | Refinada |
| **S3** | [SOLV-223](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-223) | HU-99 | UI de suscripción rechazada (Android) | mobile | ✅ | ✅ | ✅ | ✅ | ✅ 2+ esc. | ✅ | Refinada |
| **S3** | [SOLV-115](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-115) | HU-22 | Reportar siniestro | mobile | ✅ | ✅ | ✅ | ✅ | ✅ 2+ esc. | ✅ | Refinada |
| **S3** | [SOLV-224](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-224) | HU-101 | Permisos JIT de cámara y fotos | mobile | ✅ | ✅ | ✅ | ✅ | ✅ 2+ esc. | ✅ | Refinada |
| **S3** | [SOLV-221](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-221) | HU-97 | Confirmación de aviso de siniestro (Android) | mobile | ✅ | ✅ | ✅ | ✅ | ✅ 2+ esc. | ✅ | Refinada |
| **S3** | [SOLV-124](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-124) | HU-31 | Lista de siniestros (Android) | mobile | ✅ | ✅ | ✅ | ✅ | ✅ 2+ esc. | ✅ | Refinada |
| **S3** | [SOLV-129](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-129) | HU-36 | Vista móvil paramétrico | mobile | ✅ | ✅ | ✅ | ✅ | ✅ 2+ esc. | ✅ | Refinada |
| **S3** | [SOLV-150](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-150) | HU-57 | UI móvil oferta vida hipotecario | mobile | ✅ | ✅ | ✅ | ✅ | ✅ 2+ esc. | ✅ | Refinada |

---

## Ya refinada (modelo de referencia)

| Sprint | Jira | HU | Nombre | Canal | Figma | Imagen | Navegación | Aceptación | Gherkin | Paridad / Fuera |
| :---: | --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **S3** | [SOLV-215](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-215) | HU-90 | Login con correo y contraseña | mobile | ✅ | ✅ | ✅ | ✅ | ✅ 2 esc. | ✅ |

---

**Nota sobre el alcance original:** esta lista se escribió filtrando por etiqueta `web` / `mobile`, así que dejaba fuera las HU de núcleo, API, BFF e infraestructura (HU-1–HU-7, HU-12–HU-17, HU-30, HU-32–HU-34, HU-54–HU-56, HU-70–HU-79, HU-85, HU-88, HU-89). Esas **33 historias también estaban comprometidas** en los tres sprints y también carecían de criterios. Ya fueron refinadas; ver *Alcance ampliado* en el resumen.
