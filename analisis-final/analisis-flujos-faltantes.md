# Análisis de flujos: alcance requerido vs. Jira vs. código

> Fecha de corte: 2026-11-02 · Rama analizada: `develop` (último commit `22a785d`, PR #151).
> Fuentes: enunciado `MISW4501-202614-Proyecto.pdf` §5.1 y §5.2, `Hoja-de-trabajo-semana-8.md` §2 y §3.2.3.4, tablero Jira `SOLV`, repositorio `MISO-PROYECTO-FINAL-SOLVENTA`.

## 0. Cómo leer este documento

- **Rama principal = los 6 recorridos de §5.1** + las capacidades móviles de §5.2. Cada recorrido es una unidad asignable a un miembro del equipo.
- Por recorrido se cruzan tres fuentes: **qué exige el PDF**, **qué dice Jira**, **qué existe en `develop`** (con ruta de archivo como evidencia).
- Estados usados:
  - ✅ **Hecho**: existe en `develop` con lógica real y pruebas.
  - 🟡 **Parcial**: existe pero con mock fijo, placeholder de UI, TODO o sin una capa.
  - ❌ **Falta**: no hay código en `develop`.
  - 🔀 **En rama sin mergear**: existe una rama remota no integrada a `origin/develop` (no se revisó su contenido).
- Regla de evidencia: si algo no se pudo verificar se marca **"sin verificar"**, no se asume.

### Hallazgos transversales (aplican a todos los recorridos)

| # | Hallazgo | Evidencia |
| --- | --- | --- |
| T1 | `bff-movil` devuelve **datos fijos (mock)** en varias rutas cuando la ruta no empieza por `/v1/`, y algunas rutas son siempre mock. | `apps/backend/bff-movil/.../cliente.py:100` (`es_v1`), `:335`, `:340`, `:354`, `:384`, `:394`, `:412`, `:417` |
| T2 | El portal web tiene 5 destinos **placeholder** ("pendiente"). | `apps/web/src/app/app.routes.ts:136-140` → `emision/:id`, `siniestros/:id`, `siniestros`, `perfil`, `vida-crediticia` |
| T3 | El back-office (`/cms`) tiene secciones placeholder: `polizas`, `avisos`. | `section('polizas')`, `section('avisos')` → `section.view.html` `section-pending` |
| T4 | Servicios vacíos (solo README "Pendiente de implementación"): `ms-parametrico`, `ms-consentimiento`. | `apps/backend/ms-parametrico/`, `apps/backend/ms-consentimiento/` |
| T5 | 20 archivos E2E (`apps/web/e2e/features/**`) están marcados `@pendiente`. | ver lista en cada recorrido |
| T6 | Varias tarjetas de Jira están **Finalizada** pero su UI en `develop` es mock o placeholder. Detalle en el bloque *Inconsistencias Jira ↔ código* de cada recorrido. | — |
| T7 | Tarjetas de canal colgadas de una épica distinta a su recorrido: HU-144 (SOLV-245), HU-149 (SOLV-248), HU-155 (SOLV-254), HU-158 (SOLV-257), HU-161 (SOLV-260), HU-163 (SOLV-262) están en **E6** y HU-152 (SOLV-251) está en **E2**. Detalle por recorrido abajo. | Jira `parent` |

Leyenda de los bloques *Inconsistencias Jira ↔ código*:
- **[A] Jira cerrada, código incompleto**: Finalizada pero mock, placeholder o capa faltante.
- **[B] Jira abierta, código existe**: Por hacer/En curso pero ya hay implementación en `develop`.
- **[C] Épica equivocada**: la tarjeta pertenece a otro recorrido.
- **[D] Rama sin mergear**: trabajo fuera de `develop`.
- **[E] Arquitectura vs. código**: difiere de la vista de componentes aprobada.
- **[F] E2E vs. código**: escenario E2E `@pendiente` frente a una tarjeta cerrada, o escenario sin código detrás.
- **[crear HU]**: falta en el código y **ninguna tarjeta de Jira lo cubre**. Hay que crear la HU en la épica del flujo. Consolidado en la sección 4.1.
| T8 | 15 ramas remotas **no mergeadas** a `develop`. | `git branch -r --no-merged origin/develop` |

Ramas remotas sin mergear: `feature/HU-162-oferta-vida-hipotecario-portal-SOLV-261`, `feature/android-hu-150-aviso-siniestro-app`, `feature/android-hu-152-pago-parametrico-app`, `feature/android-hu-153-oferta-vida-hipotecario`, `feature/android-hu-159-avisos-vigencia-app`, `feature/android-hu-76-validar-jwt-movil`, `feature/backend-hu-88-dobles-integracion`, `feature/bff-cotizacion-multiramo`, `feature/inicio-cliente-sin-mock`, `feature/ms-identidad-login-real`, `feature/sesion-valida-rol-contra-dominio-correo`, `feature/codecov-empty-upload-backend-docs`, `feature/fix-urls-entre-microservicios`, `docs/odd-despliegue-urls`, `release/0.2.0`.

---

## 1. Resumen ejecutivo por recorrido

| Recorrido (PDF §5.1) | Épica Jira | Núcleo | BFF web | BFF móvil | Web cliente | Back-office | Android | Estado global |
| --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| R1 Cotización embebida | SOLV-87 E1 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (falta canal socio con auth) |
| R2 Suscripción y emisión | SOLV-88 E2 | ✅ | ✅ | ✅ | ✅ | 🟡 | ❌ | 🟡 |
| R3a Siniestro asistido | SOLV-89 E3 | 🟡 | 🟡 | 🟡 mock | ❌ | 🟡 | 🟡 mock | ❌ / 🟡 |
| R3b Siniestro paramétrico (PDF R4) | SOLV-89 E3 | 🟡 | ❌ | 🟡 mock | ❌ | ❌ | ❌ 🔀 | 🟡 |
| R4 Identidad (transversal, §5.2) | SOLV-90 E4 | 🟡 | ✅ | 🟡 | 🟡 | ✅ | 🟡 | 🟡 |
| R5 Vida hipotecario | SOLV-91 E5 | ✅ | ✅ | 🟡 | ❌ 🔀 | sin verificar | ❌ 🔀 | 🟡 |
| R6 Ciclo de vida | SOLV-92 E6 | 🟡 | 🟡 | 🟡 mock | ❌ | 🟡 | ❌ 🔀 | 🟡 |
| Plataforma | SOLV-93 E7 | — | ✅ | ✅ | ✅ | ✅ | 🔀 | 🟡 |

> Nota de numeración: el PDF numera **4 = Siniestro paramétrico**, **5 = Vida hipotecario**, **6 = Ciclo de vida**. En Jira el paramétrico está dentro de E3 y la épica E4 es Identidad. Este documento sigue al PDF para los recorridos y usa "Identidad" como bloque transversal.

---

## 2. Detalle por recorrido

### R1 · Cotización embebida (PDF §5.1-1)

**Exige el PDF:** "un socio solicita una cotización desde su app; Solventa combina reglas de rating y señales de Open Finance y devuelve un precio en tiempo real."

| HU Jira | Título | Jira | Código en `develop` | Veredicto |
| --- | --- | --- | --- | --- |
| HU-1 SOLV-94 | Catálogo mínimo | Finalizada | `ms-cotizacion/app/api/v1/rutas.py:15,20` | ✅ |
| HU-2 SOLV-95 | Publicar catálogo al socio | Finalizada | `api-socios/app/api/v1/rutas.py:15,26`; **sin autenticación de socio** (`odd/plan-trabajo-socios.md`) | 🟡 |
| HU-3 SOLV-96 | Recibir solicitud de cotización | Finalizada | `rutas_cotizaciones.py:40` (Idempotency-Key) | ✅ |
| HU-4 SOLV-97 | Calcular prima con reglas | Finalizada | `ms-cotizacion/app/domain/oferta.py:23-52` | ✅ |
| HU-5 SOLV-98 | Combinar factor de riesgo (stub) | Finalizada | `infrastructure/adaptador_perfil_stub.py:8` | ✅ |
| HU-6 / HU-7 SOLV-99/100 | Oferta en firme / reconsultar | Finalizada | `rutas_cotizaciones.py:94,104` | ✅ |
| HU-8 SOLV-101 | Shell UI web | Finalizada | `apps/web` | ✅ |
| HU-9 SOLV-102 | Mockup web | Por hacer | — (entregable de diseño) | sin verificar |
| HU-10/104/113 | UI web cotización / ver oferta | Finalizada | `app.routes.ts:125,132` | ✅ |
| HU-11/92 | Ver oferta / cotización Android | Finalizada | `CotizacionScreen.kt`, `VerOfertaScreen.kt` | ✅ |
| HU-144, 155, 163 | Canal portal / app / back-office | Finalizada | bff-web `cliente.py:194`, `asesor.py:93,144`; bff-movil `cliente.py:208` | ✅ |

**Falta:**
- Canal **socio embebido real**: `api-socios` solo publica catálogo, no cotiza en nombre del socio ni autentica socio. Las HU relacionadas (HU-80 Panel de socios, HU-81 Cuota por socio) están **post-MVP sin sprint**.
- Rama `feature/bff-cotizacion-multiramo` sin mergear (no revisada).
- E2E: `quote.feature`, `view-offer.feature`, `advisor-quote.feature` **no** están `@pendiente`.

**Inconsistencias Jira ↔ código (R1):**

| Tipo | Tarjeta | Inconsistencia |
| --- | --- | --- |
| [A] | HU-2 SOLV-95 | Finalizada, pero `api-socios` no autentica al socio ni cotiza; solo publica el catálogo. |
| [C] | HU-144 SOLV-245 | *Cotización en el portal* está en E6 (ciclo de vida); corresponde a E1. |
| [C] | HU-155 SOLV-254 | *Cotización en la app* está en E6; corresponde a E1. |
| [C] | HU-163 SOLV-262 | *Cotizaciones pendientes por emitir en el back-office* está en E6; corresponde a E1/E2 (cola previa a la emisión). |
| [D] | — | `feature/bff-cotizacion-multiramo` sin mergear y sin tarjeta Jira identificada. |
| [crear HU] | — | **Autenticación del socio en `api-socios`**: hoy no autentica (`odd/plan-trabajo-socios.md`). HU-81 cubre cuota por socio, no autenticación. |
| [crear HU] | — | **Cotización del socio a través de `api-socios`**: el PDF exige que "un socio solicita una cotización desde su app"; `api-socios` solo publica catálogo. HU-3 cubre la recepción en el núcleo (`ms-cotizacion`), no el canal del socio. |
| [crear HU] | — | Tarjeta para la rama `feature/bff-cotizacion-multiramo` (trabajo sin HU asociada). |

---

### R2 · Suscripción y emisión (PDF §5.1-2)

**Exige el PDF:** "el cliente acepta; se ejecuta la suscripción automática, se cobra la prima, se firma y se emite la póliza."

| HU Jira | Título | Jira | Código en `develop` | Veredicto |
| --- | --- | --- | --- | --- |
| HU-12 SOLV-105 | Aceptar oferta vigente | Finalizada | `rutas_cotizaciones.py:116` | ✅ |
| HU-13 SOLV-106 | Decisión automática | Finalizada | `ms-suscripcion/app/domain/modelos.py:51` | ✅ |
| HU-14 SOLV-107 | Reconstruir decisión | **Por hacer** | `modelos.py:46-48` guarda la regla aplicada; `GET /v1/suscripciones/{id}` `rutas.py:26` | 🟡 (código base existe, HU sin cerrar) |
| HU-15 SOLV-108 | Cobro de prima idempotente | Finalizada | `ms-pagos/app/api/v1/rutas.py:20,37`; `externos.py:33-40` | ✅ |
| HU-16 SOLV-109 | Emitir póliza | Finalizada | `ms-polizas rutas.py:43` | ✅ |
| HU-17 SOLV-110 | Firma electrónica (stub) | Finalizada | `ms-polizas/app/infrastructure/firma.py:11` | ✅ |
| HU-18 SOLV-111 | Consultar póliza | Finalizada | `ms-polizas rutas.py:65,76,104` | ✅ |
| HU-19/114/149 | UI web aceptar y emitir | Finalizada | `app.routes.ts:93` `/emision`; **`emision/:id` es placeholder** (`:136`) | 🟡 |
| HU-112 SOLV-236 | Suscripción rechazada web | Finalizada | `app.routes.ts:118` | ✅ |
| HU-20 SOLV-113 / HU-158 SOLV-257 | UI móvil aceptar y póliza | Por hacer | sin pantalla de aceptación/póliza en Android | ❌ |
| HU-99 SOLV-223 | Suscripción rechazada Android | Por hacer | existe `SuscripcionRechazadaRoute` en `SolventaRoute.kt` | 🟡 (código existe, Jira abierta) |
| HU-21 SOLV-114 | Pasarela de pago (adaptador) | Por hacer, post-MVP | puerto `ports/externos.py:17` + `PasarelaStub` | 🟡 |
| HU-118 SOLV-242 | Lista de pólizas web | Finalizada | — | sin verificar |

**Falta:** UI Android de aceptar → emitir → ver póliza; destino web `emision/:id`; sección `polizas` del back-office; cerrar HU-14.
**E2E `@pendiente`:** `accept-and-issue`, `advisor-issuance`, `policies`, `rejected`.

**Inconsistencias Jira ↔ código (R2):**

| Tipo | Tarjeta | Inconsistencia |
| --- | --- | --- |
| [A] | HU-19 SOLV-112, HU-114 SOLV-238, HU-149 SOLV-248 | Finalizadas, pero el destino web `emision/:id` es placeholder (`app.routes.ts:136`) y la sección `polizas` del back-office también. |
| [B] | HU-14 SOLV-107 | Por hacer, pero ya existe el guardado de la regla aplicada y `GET /v1/suscripciones/{id}`. |
| [B] | HU-99 SOLV-223 | Por hacer, pero `SuscripcionRechazadaRoute` ya existe en Android. |
| [B] | HU-21 SOLV-114 | Por hacer (post-MVP), pero el puerto de pasarela y `PasarelaStub` ya existen en `ms-pagos`. |
| [C] | HU-149 SOLV-248 | *Aceptar, emitir y consultar en el portal* está en E6; corresponde a E2. |
| [C] | HU-158 SOLV-257 | *Aceptar, emitir y consultar en la app* está en E6; corresponde a E2. |
| [F] | HU-19, 114, 149, 112 | Cerradas, pero `accept-and-issue`, `advisor-issuance`, `policies` y `rejected` siguen `@pendiente`. |
| [crear HU] | — | **Sección `polizas` del back-office** (administración de pólizas, PDF §5.2 web): es placeholder y ninguna HU la cubre (HU-118 es la lista del cliente). |

---

### R3a · Siniestro asistido (PDF §5.1-3 + §5.2 cámara/geo/escaneo)

**Exige el PDF:** "el cliente reporta un siniestro; se evalúa, se aprueba y se paga o se enruta a un perito." §5.2 móvil: "captura de fotos/video … con geoetiquetado", "escaneo de documentos".

| HU Jira | Título | Jira | Código en `develop` | Veredicto |
| --- | --- | --- | --- | --- |
| HU-22 / 116 / 150 / 157 | Reportar siniestro (móvil/web/canal) | Por hacer | **No hay endpoint de alta en `ms-siniestros`**. bff-movil `cliente.py:335` devuelve fijo `SIN-441` | ❌ |
| HU-23 / 101 | Foto + permisos JIT | Por hacer | sin código de evidencia en núcleo | ❌ |
| HU-24 | Geoetiquetar | Por hacer | — | ❌ |
| HU-25 | Evidencia sin red | Por hacer, sin sprint | — | ❌ |
| HU-100 SOLV-225 | Evidencia web | Por hacer | — | ❌ |
| HU-26 / 27 | Ver / aprobar-rechazar aviso (back-office) | Por hacer | bff-web `operador.py:64` (real, póliza/ramo vacíos con TODO), `:97` aprobar y rechazar ambos → `decidido`; sección `avisos` placeholder | 🟡 |
| HU-28 | Enrutar a perito | Por hacer, sin sprint | — | ❌ |
| HU-29 | Pagar siniestro bajo monto | Por hacer | — | ❌ |
| HU-30 | Estados del siniestro | Por hacer | `ms-siniestros rutas.py:62` (409 en transición inválida), `:50,55` | ✅ (código existe, Jira abierta) |
| HU-31 / 117 / 151 / 160 | Lista de siniestros | Por hacer | Android `SiniestrosScreen` sobre BFF mock (`cliente.py:340`); web `siniestros` placeholder | 🟡 / ❌ |
| HU-97 / 98 / 110 / 111 | Confirmación y detalle | Por hacer | Android `SiniestroDetalleScreen` (mock); web placeholder | 🟡 / ❌ |
| HU-38..43 | Recibo, prestadores, asistencia, escaneo | Por hacer, post-MVP | bff-movil `/prestadores` `:428`, `/asistencias` `:438` mock | ❌ |

**Ramas sin mergear:** `android-hu-150-aviso-siniestro-app`.
**E2E `@pendiente`:** `report-claim`, `evidence`, `claims-list`, `backoffice/claim-review`, `backoffice/claim-payment`.
**Es el recorrido con mayor brecha:** falta el alta del siniestro en el núcleo, evidencia, decisión diferenciada aprobar/rechazar, pago y perito.

**Inconsistencias Jira ↔ código (R3a):**

| Tipo | Tarjeta | Inconsistencia |
| --- | --- | --- |
| [B] | HU-30 SOLV-123 | Por hacer, pero las transiciones de estado ya existen (`ms-siniestros rutas.py:62`). |
| [B] | HU-26 / 27 SOLV-119/120 | Por hacer, pero bff-web ya expone `GET /operador/avisos` y `POST /avisos/decision`. |
| [A]* | HU-27 SOLV-120 | Lo que existe es incorrecto frente al criterio: aprobar y rechazar terminan ambos en `decidido` (`operador.py:97`). *Tarjeta abierta, pero se debe corregir.* |
| [A]* | HU-31, 97, 98 (Android) | Las pantallas existen pero consumen datos fijos del BFF (`cliente.py:335,340`); no es flujo real. |
| [D] | HU-150 SOLV-247 | `feature/android-hu-150-aviso-siniestro-app` sin mergear. |
| [F] | — | E2E `report-claim`, `evidence`, `claims-list`, `claim-review`, `claim-payment` escritos y `@pendiente` sin endpoint de alta en el núcleo. |
| [crear HU] | — | **Alta de siniestro en el núcleo (`ms-siniestros`)**: HU-22/116 son de canal (mobile/web) y HU-150/157 son slices BFF; ninguna es de núcleo. |
| [crear HU] | — | **Recepción y almacenamiento de evidencia en el núcleo**: HU-23/24/100/101 son de canal; no hay HU de núcleo. |
| [crear HU] | — | **Notificación push del estado del siniestro** (PDF §5.2: "estado del siniestro"): HU-35 es paramétrico y HU-64/65 son vigencia. |

---

### R3b · Siniestro paramétrico automático (PDF §5.1-4 + §5.2 push)

**Exige el PDF:** "un evento externo (retraso de vuelo, evento climático) dispara el pago sin intervención humana." §5.2: "aviso de pago paramétrico automático".

| HU Jira | Título | Jira | Código en `develop` | Veredicto |
| --- | --- | --- | --- | --- |
| HU-32 / 33 / 34 | Recibir evento / umbral / disparar pago | Por hacer | `ms-siniestros rutas.py:25` `POST /v1/eventos-parametricos`; `casos_uso.py:133`; `infrastructure/pagos.py:8`. **Umbral y vigencia de póliza llegan en el body, no se consulta la póliza.** `ms-parametrico` vacío | 🟡 |
| HU-35 / 152 | Aviso pago paramétrico (móvil) | Por hacer | bff-movil `/pagos-automaticos` `cliente.py:354` constante | ❌ 🔀 |
| HU-36 | Vista móvil | Por hacer | — | ❌ 🔀 |
| HU-37 / 161 | Vista web | Por hacer | — | ❌ |

**Ramas sin mergear:** `android-hu-152-pago-parametrico-app`.
**E2E `@pendiente`:** `claims/parametric`.

**Inconsistencias Jira ↔ código (R3b):**

| Tipo | Tarjeta | Inconsistencia |
| --- | --- | --- |
| [B] | HU-32 / 33 / 34 SOLV-125..127 | Por hacer, pero `POST /v1/eventos-parametricos` ya cubre los tres pasos en una llamada. |
| [E] | HU-32 / 33 / 34 | La lógica vive en `ms-siniestros`; `ms-parametrico` (previsto como servicio propio) está vacío. |
| [C] | HU-152 SOLV-251 | *Pago paramétrico en la app* está en E2 (suscripción); corresponde a E3. |
| [C] | HU-161 SOLV-260 | *Pago paramétrico en el portal* está en E6; corresponde a E3. |
| [D] | HU-152 SOLV-251 | `feature/android-hu-152-pago-parametrico-app` sin mergear. |

---

### R4 · Identidad y acceso (transversal, PDF §5.2 onboarding/biometría/offline)

**Exige el PDF §5.2 (móvil):** "verificación de identidad (selfie/prueba de vida) y acceso con huella o rostro", "Billetera de pólizas y modo offline".

| HU Jira | Título | Jira | Código en `develop` | Veredicto |
| --- | --- | --- | --- | --- |
| HU-95 / 93 / 94 | Splash, shell, idioma Android | Finalizada | `SplashScreen`, `IdiomaRegionScreen` | ✅ |
| HU-45 / 46 / 145 | Onboarding + consentimiento Android | Finalizada | `OnboardingScreen`, `ConsentScreen`; bff-movil `registro.py:29` | ✅ |
| HU-48 | Prueba de vida (stub) | Finalizada | `LivenessScreen` con view model stub; **sin backend** | 🟡 |
| HU-49 / 50 | Biometría + fallback | Por hacer | `DeviceBiometricPrompt.kt` existe | 🟡 (código existe, Jira abierta) |
| HU-90 / 91 / 148 | Login, perfil, sesión Android | Por hacer | `LoginScreen`, `PerfilScreen`; bff-movil `sesion.py:22,35,40` | 🟡 🔀 (`ms-identidad-login-real`) |
| HU-96 | Inicio Android | Por hacer | bff-movil `/inicio` `cliente.py:394` fijo | 🟡 🔀 (`inicio-cliente-sin-mock`) |
| HU-47 | Consulta de póliza Android | Por hacer | — | ❌ |
| HU-51 / 52 | Billetera offline + sync | Por hacer | solo `SharedPrefsRegistrationRepository` | ❌ |
| HU-102 / 103 / 115 / 156 | Registro, login, consentimiento web | Finalizada | `app.routes.ts:29-40`; `ms-identidad rutas.py:16,29` | ✅ |
| HU-107 / 109 | Shell e inicio web | Finalizada | `apps/web` | ✅ |
| HU-108 SOLV-232 | Idioma y región web | En curso | rama `SOLV-232-idioma-region-web` ya mergeada; E2E `@pendiente` | 🟡 |
| HU-106 SOLV-230 | Hub perfil web | Por hacer, sin sprint | `perfil` placeholder `app.routes.ts:139` | ❌ |
| HU-44 SOLV-137 | Mockup móvil | Por hacer | entregable de diseño | sin verificar |

**E2E `@pendiente`:** `language-region`, `profile`, `self-service`.

**Inconsistencias Jira ↔ código (R4):**

| Tipo | Tarjeta | Inconsistencia |
| --- | --- | --- |
| [A] | HU-48 SOLV-141 | Finalizada, pero la prueba de vida es solo un view model stub, sin backend. |
| [B] | HU-49 / 50 SOLV-142/143 | Por hacer, pero `DeviceBiometricPrompt.kt` ya existe. |
| [B] | HU-90 / 91 / 148 | Por hacer, pero `LoginScreen`, `PerfilScreen` y `sesion.py` del bff-movil ya existen. |
| [A]* | HU-96 SOLV-220 | `/inicio` del bff-movil devuelve datos fijos (`cliente.py:394`). |
| [D] | HU-90 / 96 / 148 | `feature/ms-identidad-login-real`, `feature/inicio-cliente-sin-mock`, `feature/sesion-valida-rol-contra-dominio-correo` sin mergear y sin tarjeta Jira explícita. |
| [crear HU] | — | Tarjeta para `feature/sesion-valida-rol-contra-dominio-correo` (validación de rol por dominio de correo): no corresponde a ninguna HU existente. |
| [B] | HU-108 SOLV-232 | En curso, pero la rama `SOLV-232-idioma-region-web` ya está mergeada a `develop` (no figura en `--no-merged`); el E2E `language-region` sigue `@pendiente`. |

---

### R5 · Perfilamiento y oferta de vida hipotecario (PDF §5.1-5)

**Exige el PDF:** "enriquece el perfil del cliente con Open Data y Open Finance, calcula un riesgo individualizado y genera —en el mismo flujo— una oferta … personalizada, competitiva y explicable."

| HU Jira | Título | Jira | Código en `develop` | Veredicto |
| --- | --- | --- | --- | --- |
| HU-53 | Consentimiento de perfilamiento | Por hacer | `ms-perfilamiento rutas.py:28,42,50` (otorgar/consultar/revocar); `ms-consentimiento` vacío | ✅ núcleo (Jira abierta) |
| HU-54 | Adaptadores stub OF / OD | Por hacer | `infrastructure/adaptadores.py:18,32` | ✅ (Jira abierta) |
| HU-55 | Perfil y oferta explicable | Por hacer | `rutas.py:57` `POST /ofertas-hipotecario`; **los factores "explicables" que ve el móvil están fijos en bff-movil** | 🟡 |
| HU-56 | Degradar perfilamiento lento | Por hacer | `casos_uso.py:73-112` (timeout + `degradado=True`) | ✅ (Jira abierta) |
| HU-57 / 153 | UI móvil | Por hacer | sin pantalla en `ui/`; solo capa de datos | ❌ 🔀 (`android-hu-153`) |
| HU-58 / 105 / 162 | UI web | Por hacer | `vida-crediticia` placeholder `app.routes.ts:140`; bff-web `cliente.py:444` real | ❌ 🔀 (`HU-162-...-SOLV-261`) |

**E2E `@pendiente`:** `mortgage-life-offer`, `advisor-mortgage-offer`.
**Observación:** el núcleo está más avanzado que lo que dice Jira; falta cerrar las HU y llevar la UI.

**Inconsistencias Jira ↔ código (R5):**

| Tipo | Tarjeta | Inconsistencia |
| --- | --- | --- |
| [B] | HU-53, 54, 56 SOLV-146/147/149 | Por hacer, pero consentimiento, adaptadores stub y degradación ya existen en `ms-perfilamiento`. |
| [A]* | HU-55 SOLV-148 | El núcleo calcula la oferta, pero los factores "explicables" que llegan al móvil están fijos en bff-movil. |
| [E] | HU-53 | El consentimiento vive en `ms-perfilamiento`; `ms-consentimiento` está vacío. |
| [D] | HU-162 SOLV-261, HU-153 SOLV-252 | `feature/HU-162-oferta-vida-hipotecario-portal-SOLV-261` y `feature/android-hu-153-oferta-vida-hipotecario` sin mergear. |

---

### R6 · Gestión del ciclo de vida (PDF §5.1-6 + §5.2 push vencimiento)

**Exige el PDF:** "renovaciones, modificaciones, cancelaciones, reportes al regulador y a reaseguradoras."

| HU Jira | Título | Jira | Código en `develop` | Veredicto |
| --- | --- | --- | --- | --- |
| HU-59 / 61 / 154 | Renovar / cancelar (back-office) | En curso | `ms-polizas rutas.py:109,121`; bff-web `operador.py:151` → **501 sin `polizaId`, `ramo` fijo** (`:139-145`) | 🟡 (rama `SOLV-152-154-...` ya mergeada) |
| HU-60 | Modificar póliza | Por hacer, sin sprint | `ms-polizas rutas.py:115` (coberturas) | 🟡 |
| HU-62 | Reporte al regulador | Por hacer, sin sprint | — | ❌ |
| HU-63 | Reporte a reaseguradora | Por hacer, sin sprint | — | ❌ |
| HU-64 / 65 / 159 | Avisos vencimiento/renovación móvil | Por hacer | bff-movil `/avisos`, `/avisos/push`, `/avisos/token` fijos | ❌ 🔀 (`android-hu-159`) |
| HU-119 / 120 | Avisos web | Por hacer | — | ❌ |
| HU-66..69 | Autoservicio, orquestador, analítica, tableros | Por hacer, post-MVP | — | ❌ |

**E2E `@pendiente`:** `renewal`, `modification`, `cancellation`, `notices`, `backoffice/reports`.

**Inconsistencias Jira ↔ código (R6):**

| Tipo | Tarjeta | Inconsistencia |
| --- | --- | --- |
| [B] | HU-60 SOLV-153 | Por hacer y sin sprint, pero `ms-polizas` ya expone coberturas (`rutas.py:115`). |
| [A]* | HU-64 / 65 | Los endpoints de avisos y push del bff-movil existen pero devuelven datos fijos. |
| [C] | HU-144, 149, 155, 158, 161, 163 | Están en E6 pero pertenecen a R1/R2/R3b (ver esos recorridos). E6 aparece inflada. |
| [B] | HU-59 / 61 / 154 | En curso, pero la rama `SOLV-152-154-renovar-cancelar-poliza` ya está mergeada a `develop`; lo pendiente es el 501 sin `polizaId` y el `ramo` fijo en `operador.py`. |
| [D] | HU-159 SOLV-258 | `feature/android-hu-159-avisos-vigencia-app` sin mergear. |
| [F] | HU-62 / 63 | Existe `backoffice/reports.feature` sin ningún código de reportes detrás. |

---

### Plataforma (SOLV-93 E7)

| HU | Título | Jira | Código | Veredicto |
| --- | --- | --- | --- | --- |
| HU-70, 71, 72, 73, 78, 85, 86, 87, 88 | Repos, Docker, contratos BFF, red, harness | Finalizada | — | ✅ (no se auditó en detalle) |
| HU-74 / 75 | JWT + roles web | Por hacer | bff-web `dependencies.py:56` `require_roles`; guard web `session.guard` | ✅ código (Jira abierta) |
| HU-76 / 77 | JWT + roles móvil | Por hacer | bff-movil `dependencies.py:48` `require_customer` | 🟡 🔀 (`android-hu-76`) |
| HU-79 | Pruebas de carga cotización | Por hacer | solo k6 de experimentos `experiments/ha-01-*`, `ha-08-*` | 🟡 |
| HU-83 | Framework E2E | Por hacer | Cucumber web en `apps/web/e2e`; **sin E2E Android** | 🟡 |
| HU-80, 81, 82, 84, 89 | Socios, cuotas, monitores, SAST, cloud experimentos | Por hacer | — | ❌ |

**Inconsistencias Jira ↔ código (Plataforma):**

| Tipo | Tarjeta | Inconsistencia |
| --- | --- | --- |
| [B] | HU-74 / 75 SOLV-167/168 | Por hacer, pero `require_roles` y el guard web ya existen. |
| [B] | HU-83 SOLV-176 | Por hacer, pero el framework Cucumber web ya existe; falta la parte móvil. |
| [D] | HU-76 SOLV-169 | `feature/android-hu-76-validar-jwt-movil` sin mergear. |
| [D] | HU-88 SOLV-181 | Finalizada, pero `feature/backend-hu-88-dobles-integracion` sigue sin mergear (sin verificar si su contenido ya entró por otro PR). |

---

## 3. Cobertura de §5.2 (capacidades móviles)

| Capacidad §5.2 | HU | Estado |
| --- | --- | --- |
| Reporte de siniestro con cámara + geoetiquetado | HU-22, 23, 24, 101 | ❌ |
| Onboarding y biometría (selfie/prueba de vida, huella/rostro) | HU-45, 48, 49, 50 | 🟡 |
| Notificaciones push (paramétrico, vencimiento, estado siniestro) | HU-35, 64, 65 | ❌ (endpoints mock) |
| Geolocalización y asistencia (prestadores) | HU-39, 40, 41 | ❌ (post-MVP, mock) |
| Billetera de pólizas y modo offline | HU-51, 52 | ❌ |
| Escaneo de documentos | HU-42, 43 | ❌ (post-MVP) |

§5.2 web: "venta asistida, administración de pólizas, back-office de socios, tableros" → venta asistida ✅ (cotizaciones del asesor), administración de pólizas 🟡 (placeholder `polizas`), back-office de socios ❌ (HU-80), tableros ❌ (HU-69).

---

## 4. Propuesta de agrupación para redistribuir

Cada bloque es un flujo de punta a punta (núcleo → BFF → UI web/back-office → Android → E2E). La asignación de personas queda para el equipo.

**Regla de orden (decisión del equipo, 2026-11-02):** las HU post-MVP **sí entran al alcance**, pero se ejecutan **al final**, después de cerrar la fase MVP de **todos** los bloques. Cada HU post-MVP se queda en el bloque del flujo al que pertenece; no se crea un bloque aparte.

| Bloque | Recorrido | Fase 1 · MVP (primero) | Fase 2 · Post-MVP (al final, mismo flujo) | Tamaño relativo |
| --- | --- | --- | --- | --- |
| B0 | R1 Cotización embebida | [crear HU] autenticación del socio y cotización vía `api-socios`; regularizar tarjetas [C] | HU-80 Panel de socios, HU-81 Aislamiento de cuota por socio (hoy en E7; flujo socio embebido = R1) | Pequeño |
| B1 | R2 Suscripción y emisión | UI Android aceptar/póliza (HU-20, 158, 99, 47), `emision/:id` web, sección `polizas` back-office, cerrar HU-14 | HU-21 Pasarela de pago (adaptador real tras el puerto existente) | Medio |
| B2 | R3a Siniestro asistido | Alta de siniestro en núcleo, evidencia foto/geo/web (HU-22..24, 100, 101), HU-25 sin red, aprobar ≠ rechazar, pago bajo monto (HU-29), perito (HU-28), quitar mocks bff-movil, vistas web, sección `avisos` | HU-38 Recibo/daño extra, HU-39 Mapa de prestadores, HU-40 Prestadores cercanos, HU-41 Asistencia en sitio, HU-42 Escaneo de documentos, HU-43 Carga de soporte digitalizado | **Grande** |
| B3 | R3b Paramétrico | Consultar póliza/umbral real, avisos push (HU-35), vistas web y móvil (HU-36, 37, 152, 161), mergear `android-hu-152` | — (no tiene HU post-MVP) | Medio |
| B4 | R5 Vida hipotecario | UI web y Android (HU-57, 58, 105, 153, 162), factores explicables reales, mergear ramas HU-162 y `android-hu-153`, cerrar HU-53..56 | — (no tiene HU post-MVP) | Medio |
| B5 | R6 Ciclo de vida | Terminar renovar/cancelar (501 + ramo fijo), modificar (HU-60), reportes regulador/reaseguradora (HU-62, 63), avisos web/móvil (HU-64, 65, 119, 120, 159) | HU-66 Autoservicio web, HU-67 Orquestador maestro web, HU-68 Eventos para analítica, HU-69 Tableros y SLAs | Grande |
| B6 | R4 Identidad + plataforma | Login real, inicio sin mock, perfil web (HU-106), consulta de póliza móvil (HU-47), JWT/roles móvil (HU-76, 77), E2E Android (HU-83), carga (HU-79) | HU-49 Biometría, HU-50 Fallback de biometría, HU-51 Billetera offline, HU-52 Sincronizar billetera, HU-48 backend de prueba de vida (Jira Finalizada como stub), HU-82 Monitores en vivo, HU-84 SAST en CI/CD | Medio |

Notas:
- HU-25 *Conservar evidencia sin red* está etiquetada **mvp** aunque no tiene sprint; por eso queda en Fase 1 de B2.
- HU-60, 62, 63 son **mvp** sin sprint; quedan en Fase 1 de B5.
- HU-80, 81, 82, 84 están en la épica E7 (Plataforma) en Jira; se ubican por flujo funcional, no por épica.

### 4.1 HU por crear en Jira

Todo esto falta en el código y **no tiene tarjeta**. Fase 1 (MVP) salvo que se indique.

| # | Bloque | Épica destino | HU a crear | Origen del requisito |
| --- | --- | --- | --- | --- |
| N1 | B0 | E1 SOLV-87 | Autenticación del socio en `api-socios` | PDF §4 "Socios de distribución: aislamiento por socio, seguridad de API"; `odd/plan-trabajo-socios.md` |
| N2 | B0 | E1 SOLV-87 | Cotización del socio a través de `api-socios` | PDF §5.1-1 |
| N3 | B0 | E1 SOLV-87 | Formalizar rama `feature/bff-cotizacion-multiramo` | Rama sin tarjeta |
| N4 | B1 | E2 SOLV-88 | Administración de pólizas en back-office (sección `polizas`) | PDF §5.2 web "administración de pólizas" |
| N5 | B2 | E3 SOLV-89 | Alta de siniestro en `ms-siniestros` | PDF §5.1-3 |
| N6 | B2 | E3 SOLV-89 | Recepción y almacenamiento de evidencia en el núcleo | PDF §5.2 "captura de fotos/video … como evidencia, con geoetiquetado" |
| N7 | B2 | E3 SOLV-89 | Push de estado del siniestro | PDF §5.2 "Notificaciones push: … estado del siniestro" |
| N8 | B6 | E4 SOLV-90 | Formalizar rama `feature/sesion-valida-rol-contra-dominio-correo` | Rama sin tarjeta |

No se proponen HU nuevas para lo que ya tiene tarjeta aunque esté incompleto (por ejemplo, el umbral paramétrico sin consultar la póliza es un ajuste de HU-33, y el backend de la prueba de vida es reabrir HU-48).

---

## 5. Dudas abiertas (requieren decisión del equipo)

| # | Duda | Por qué importa |
| --- | --- | --- |
| D1 | ✅ **Resuelta (2026-11-02):** las HU post-MVP entran al alcance, se ejecutan al final y se mantienen en su flujo. Ver sección 4. | — |
| D2 | ¿Los reportes al regulador y reaseguradora (HU-62, 63) se aceptan como **stub**? | El PDF los nombra explícitamente en R6 y hoy no existen. |
| D3 | Las ramas remotas sin mergear (listadas en T8) ¿están vigentes o abandonadas? | Varias cubren justo lo que falta; no se revisó su contenido. |
| D4 | ¿Se espera **E2E en Android**? | HU-83 dice `devops,mobile,web` pero solo hay Cucumber web. |
| D5 | ¿`ms-parametrico` y `ms-consentimiento` se implementan o se eliminan (la lógica vive hoy en `ms-siniestros` y `ms-perfilamiento`)? | Coherencia con la vista de componentes aprobada. |
| D6 | Tarjetas **Finalizada** con UI mock/placeholder (T6) ¿se reabren o se crean tareas nuevas? | Trazabilidad del tablero frente al código. |
