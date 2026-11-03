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
| T9 | Las HA de Jira (etiqueta `ha`) son 24: HA-01..11, HA-13 y HA-21..31. **HA-12 y HA-14..20 no existen en Jira** (claves SOLV-194 y SOLV-196..202 no aparecen). Cada recorrido trae su bloque *Atributos de calidad (HA) vinculados*, armado con los vínculos HA → HU de Jira. | Jira `issuelinks` |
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

**Flujo (según el análisis):**

```mermaid
flowchart TD
    subgraph S["👤 Socio / Cliente"]
        A1["Consulta catálogo"]
        A2["Envía datos de riesgo"]
        A9["Ve la oferta web y Android<br/>HU-7, 10, 11, 113"]
    end
    subgraph G["🔌 api-socios / BFF"]
        B1["Publica catálogo<br/>HU-1, HU-2"]
        B2["Autentica socio y aplica cuota<br/>N1, HU-81"]
        B3["Reenvía solicitud con Idempotency-Key<br/>portal/app ✅ · vía api-socios ❌ N2"]
    end
    subgraph C["⚙️ ms-cotizacion"]
        C1["Recibe la solicitud<br/>HU-3"]
        C2["Busca perfil en CacheOF<br/>N9 · HA-07"]
        C3["Adaptador Open Finance stub<br/>timeout + valor de respaldo · HU-5"]
        C4["Calcula prima con regla versionada<br/>HU-4 · HA-26"]
        C5["Devuelve oferta en firme<br/>HU-6"]
    end
    A1 --> B1 --> A2 --> B2 --> B3 --> C1 --> C2 --> C3 --> C4 --> C5 --> A9
    class A1,A2 neutral
    class B1,C1,C3,C4,C5,A9 ok
    class B3 part
    class B2,C2 miss
    classDef ok fill:#C8E6C9,stroke:#2E7D32,color:#1B1B1B
    classDef part fill:#FFF9C4,stroke:#F9A825,color:#1B1B1B
    classDef miss fill:#FFCDD2,stroke:#C62828,color:#1B1B1B
    classDef neutral fill:#ECEFF1,stroke:#607D8B,color:#1B1B1B
```

<sub>🟩 hecho · 🟨 parcial o mock · 🟥 falta · ⬜ paso neutro</sub>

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

**Atributos de calidad (HA) vinculados (R1):** la HA define la táctica; si no está en el código y ninguna HU la cubre, se marca [crear HU].

| HA (Jira) | HU vinculadas | Táctica que exige la HA | Evidencia en `develop` / `infra` | Veredicto | Cubre |
| --- | --- | --- | --- | --- | --- |
| HA-01 SOLV-183 / HA-02 SOLV-184 | HU-1..6, 79, 89 | p95 ≤ 250 ms / p99 ≤ 500 ms; aislamiento, límites de concurrencia y elasticidad | HPA `infra/k8s/values/ms-cotizacion.yaml:72-74` (1–20 réplicas, CPU 55 %). Sin prueba de carga de producto (solo k6 de `experiments/ha-01-*`) | 🟡 sin medición | HU-79 (Por hacer, sin sprint) |
| HA-07 SOLV-189 | HU-5, 88 | Completar la cotización con valor de respaldo **tomado del caché de perfil** (`:CacheOF`) | ElastiCache creado (`infra/terraform/environments/minimo/main.tf:190`; `REDIS_CACHE_OF_HOST` en `infra/k8s/values/ms-cotizacion.yaml:129` con TODO); **ningún servicio lee `REDIS_*`**. HU-5 excluyó la caché a propósito ("eso es HA-07", hoja línea 3479) | ❌ | **[crear HU] N9** |
| HA-09 SOLV-191 / HA-10 SOLV-192 | HU-3..6, 78, 79, 89 | 500 → 50.000 cot/min; capacidad ampliada ≤ 60 s | HPA presente (ver fila anterior); sin evidencia medida | 🟡 sin medición | HU-79 |
| HA-25 SOLV-207 | HU-1 | Puntos de extensión por ramo (producto, rating, suscripción) | No se encontró en `ms-cotizacion/app/domain` un mecanismo de extensión por ramo. Existe la rama sin mergear `feature/bff-cotizacion-multiramo` (no revisada) | ❌ | **[crear HU] N10** |
| HA-26 SOLV-208 | HU-4 | Reglas de precio externalizadas y versionadas | Regla de rating persistida con `version` (`ms-cotizacion/app/infrastructure/sql.py:59`); la oferta guarda `version_regla` (`domain/oferta.py:18,46`) | ✅ | HU-4 |
| HA-29 SOLV-211 | HU-2 | Alta de socio por configuración declarativa, sin tocar código | `api-socios` no tiene catálogo ni configuración por socio (`api-socios/app/config.py` solo URLs y timeouts) | ❌ | **[crear HU] N11** |
| HA-13 SOLV-195 | HU-81 | Cuota y bulkhead por socio | Sin control de cuota en `api-socios` (`odd/plan-trabajo-socios.md`: el rate limit no se lee) | ❌ | HU-81 (post-MVP) |

---

### R2 · Suscripción y emisión (PDF §5.1-2)

**Flujo (según el análisis):**

```mermaid
flowchart TD
    subgraph CL["👤 Cliente"]
        A1["Acepta la oferta<br/>web ✅ HU-19, 114, 149 · Android ❌ HU-20, 158"]
        A8["Ve la póliza<br/>web /emision ✅ · emision/:id placeholder · Android ❌"]
        AR["Ve el rechazo<br/>web ✅ HU-112 · Android 🟡 HU-99"]
    end
    subgraph CO["⚙️ ms-cotizacion"]
        B1["Registra la aceptación<br/>HU-12"]
    end
    subgraph SU["⚙️ ms-suscripcion"]
        C1["Decisión automática con regla vigente<br/>HU-13"]
        C2["Guarda la regla aplicada<br/>sin score de entrada · HU-14, HA-22"]
        C3{"¿Aceptada?"}
    end
    subgraph PA["💳 ms-pagos"]
        D1["Cobra la prima, idempotente<br/>HU-15"]
        D2["Pasa por ColaPagos<br/>N14"]
    end
    subgraph PO["📄 ms-polizas"]
        E1["Verifica el cobro contra ms-pagos"]
        E2["Firma stub síncrona<br/>HU-17 · debería ser asíncrona N13"]
        E3["Emite la póliza<br/>HU-16"]
        E4["Publica 'póliza emitida' en BusEventos<br/>N12"]
    end
    A1 --> B1 --> C1 --> C2 --> C3
    C3 -- no --> AR
    C3 -- sí --> D1 --> D2 --> E1 --> E2 --> E3 --> E4 --> A8
    class B1,C1,D1,E1,E3 ok
    class A1,A8,AR,C2,E2 part
    class D2,E4 miss
    class C3 neutral
    classDef ok fill:#C8E6C9,stroke:#2E7D32,color:#1B1B1B
    classDef part fill:#FFF9C4,stroke:#F9A825,color:#1B1B1B
    classDef miss fill:#FFCDD2,stroke:#C62828,color:#1B1B1B
    classDef neutral fill:#ECEFF1,stroke:#607D8B,color:#1B1B1B
```

<sub>🟩 hecho · 🟨 parcial o mock · 🟥 falta · ⬜ paso neutro</sub>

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

**Atributos de calidad (HA) vinculados (R2):** la HA define la táctica; si no está en el código y ninguna HU la cubre, se marca [crear HU].

| HA (Jira) | HU vinculadas | Táctica que exige la HA | Evidencia en `develop` / `infra` | Veredicto | Cubre |
| --- | --- | --- | --- | --- | --- |
| HA-05 SOLV-187 / HA-06 SOLV-188 | HU-12, 13, 15, 16, 17, 89 | p95 ≤ 1,5 s / p99 ≤ 3 s aceptación → póliza **sin pasos síncronos innecesarios**. La arquitectura aprobada (hoja §1.1.2.1) saca firma y notificación del camino crítico vía `:BusEventos` y pone `:ColaPagos` entre pagos y el flujo asíncrono | Firma síncrona dentro de la emisión (`ms-polizas/app/application/casos_uso.py:65`). Seis servicios escriben en su tabla `outbox` pero **no hay publicador a Kafka** (no aparece `kafka` ni `producer`); MSK sí existe (`infra/terraform/modules/msk`). No existe `:ColaPagos` | ❌ | **[crear HU] N12** (publicador del outbox, transversal), **N13** (firma y notificación asíncronas), **N14** (`:ColaPagos`) |
| HA-22 SOLV-204 | HU-14 | 100 % de decisiones reconstruibles con versión de regla, **señales de entrada** y resultado, de forma inmutable | `Suscripcion` guarda copia textual de la regla (`ms-suscripcion/app/domain/modelos.py:46-48`), pero **no persiste el `score` de entrada** ni la versión de la regla | 🟡 | HU-14 (Por hacer): completar su alcance |
| HA-27 SOLV-209 | HU-13 | Política de aceptación externalizada y versionada | Regla vigente leída de BD (`ms-suscripcion/app/application/casos_uso.py:28`); versionado sin verificar | 🟡 | HU-13 |

---

### R3a · Siniestro asistido (PDF §5.1-3 + §5.2 cámara/geo/escaneo)

**Flujo (según el análisis):**

```mermaid
flowchart TD
    subgraph CL["📱 Cliente (app / portal)"]
        A1["Reporta el siniestro<br/>HU-22, 116, 150, 157"]
        A2["Foto con permiso JIT y geoetiqueta<br/>HU-23, 24, 101 · web HU-100"]
        A3["Conserva evidencia sin red<br/>HU-25"]
        A8["Recibe push del estado<br/>N7, N20"]
        A9["Lista y detalle de siniestros<br/>Android mock HU-31, 97, 98 · web placeholder"]
    end
    subgraph BF["🔌 BFF"]
        B1["bff-movil responde fijo SIN-441<br/>mock"]
    end
    subgraph SI["⚙️ ms-siniestros"]
        C1["Registra el siniestro<br/>N5"]
        C2["Guarda evidencia en S3<br/>N6"]
        C3["Motor de fraude retiene antes de pagar<br/>N15 · HA-24"]
        C9["Cambia el estado del siniestro<br/>HU-30"]
    end
    subgraph BO["🧑‍💼 Back-office (operador)"]
        D1["Cola de avisos<br/>HU-26 · sección avisos placeholder"]
        D2{"Decisión"}
        D3["Envía a perito<br/>HU-28"]
        D4["Rechaza con motivo<br/>HU-27 · hoy queda igual que aprobar"]
        D5["Paga desembolso stub idempotente<br/>HU-29"]
    end
    A1 --> A2 --> A3 --> B1 --> C1 --> C2 --> C3 --> D1 --> D2
    D2 -- enrutar --> D3
    D2 -- rechazar --> D4 --> C9
    D2 -- aprobar bajo monto --> D5 --> C9
    C9 --> A8 --> A9
    class C9 ok
    class B1,D1,D4,A9 part
    class A1,A2,A3,C1,C2,C3,D3,D5,A8 miss
    class D2 neutral
    classDef ok fill:#C8E6C9,stroke:#2E7D32,color:#1B1B1B
    classDef part fill:#FFF9C4,stroke:#F9A825,color:#1B1B1B
    classDef miss fill:#FFCDD2,stroke:#C62828,color:#1B1B1B
    classDef neutral fill:#ECEFF1,stroke:#607D8B,color:#1B1B1B
```

<sub>🟩 hecho · 🟨 parcial o mock · 🟥 falta · ⬜ paso neutro</sub>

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

**Atributos de calidad (HA) vinculados (R3a):** la HA define la táctica; si no está en el código y ninguna HU la cubre, se marca [crear HU].

| HA (Jira) | HU vinculadas | Táctica que exige la HA | Evidencia en `develop` / `infra` | Veredicto | Cubre |
| --- | --- | --- | --- | --- | --- |
| HA-08 SOLV-190 | HU-30 | Modelo de lectura de siniestros (CQRS), p95 ≤ 150 ms | No implementado. El experimento **no confirmó** que CQRS sea necesario y refutó la caché (HD-08.3; hoja líneas 698 y 2664) | ➖ descartado por evidencia | — |
| HA-24 SOLV-206 | HU-28, 30 | Motor de fraude que **retiene** el caso antes de pagar y conserva la traza | Sin código de fraude (`fraud` no aparece en `apps/backend`) | ❌ | **[crear HU] N15** |
| Redundancia pasiva (arquitectura §1.1.3.3, `EC-DISP-06/07`; sin HA en Jira) | — | Standby Multi-AZ de `:DBSiniestros` | `infra/terraform/modules/rds_siniestros/main.tf:83` `multi_az = true` | ✅ infra | — |

---

### R3b · Siniestro paramétrico automático (PDF §5.1-4 + §5.2 push)

**Flujo (según el análisis):**

```mermaid
flowchart TD
    subgraph PR["🌦️ Proveedor de telemetría"]
        A1["Evento externo<br/>retraso de vuelo, clima"]
    end
    subgraph EV["📨 Canal de eventos"]
        B1["AdaptadorTelemetria → TopicoTelemetria<br/>con contrapresión · N16, HA-11"]
    end
    subgraph SI["⚙️ ms-siniestros (hoy) · ms-parametrico (vacío)"]
        C1["Recibe el evento por POST HTTP<br/>HU-32"]
        C2["Evalúa el umbral; la vigencia llega en el body<br/>HU-33"]
        C3{"¿Umbral cumplido?"}
        C4["Descarta el evento"]
        C5["Desembolso stub idempotente por evento<br/>HU-34"]
    end
    subgraph NO["🔔 Notificaciones"]
        D1["Push de pago automático<br/>HU-35, N20"]
    end
    subgraph CL["👤 Cliente"]
        E1["Ve el pago en app y portal<br/>HU-36, 37, 152, 161"]
    end
    A1 --> B1 --> C1 --> C2 --> C3
    C3 -- no --> C4
    C3 -- sí --> C5 --> D1 --> E1
    class C5 ok
    class C1,C2 part
    class B1,D1,E1 miss
    class A1,C3,C4 neutral
    classDef ok fill:#C8E6C9,stroke:#2E7D32,color:#1B1B1B
    classDef part fill:#FFF9C4,stroke:#F9A825,color:#1B1B1B
    classDef miss fill:#FFCDD2,stroke:#C62828,color:#1B1B1B
    classDef neutral fill:#ECEFF1,stroke:#607D8B,color:#1B1B1B
```

<sub>🟩 hecho · 🟨 parcial o mock · 🟥 falta · ⬜ paso neutro</sub>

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

**Atributos de calidad (HA) vinculados (R3b):** la HA define la táctica; si no está en el código y ninguna HU la cubre, se marca [crear HU].

| HA (Jira) | HU vinculadas | Táctica que exige la HA | Evidencia en `develop` / `infra` | Veredicto | Cubre |
| --- | --- | --- | --- | --- | --- |
| HA-11 SOLV-193 | HU-32 | `:AdaptadorTelemetria` → `:TopicoTelemetria` → `:MotorParametrico` con contrapresión: ≥ 1.000.000 eventos en 10 min sin pérdida | El evento entra por `POST` HTTP síncrono (`ms-siniestros rutas.py:25`); no hay tópico ni consumidor; `ms-parametrico` vacío. MSK existe en infra | ❌ | **[crear HU] N16** |

---

### R4 · Identidad y acceso (transversal, PDF §5.2 onboarding/biometría/offline)

**Flujo (según el análisis):**

```mermaid
flowchart TD
    subgraph CL["👤 Cliente"]
        A1["Splash e idioma/región<br/>Android HU-95, 94 ✅ · web HU-108 🟡"]
        A2{"¿Tiene cuenta?"}
        A3["Registro con datos y documento<br/>Android HU-45 · web HU-102"]
        A4["Consentimiento de datos<br/>HU-46, 115"]
        A5["Prueba de vida stub sin backend<br/>HU-48"]
        A6["Login<br/>Android HU-90 🟡 · web HU-103 ✅"]
        A7["Biometría y fallback<br/>HU-49, 50"]
        A8["Inicio<br/>web HU-109 ✅ · Android mock HU-96"]
        A9["Perfil y cierre de sesión<br/>Android HU-91 · web placeholder HU-106"]
        A10["Billetera de pólizas offline<br/>HU-51, 52"]
    end
    subgraph BF["🔌 BFF"]
        B1["Sesión: ingreso, refresh, salida"]
    end
    subgraph ID["⚙️ ms-identidad"]
        C1["Autentica al usuario"]
    end
    A1 --> A2
    A2 -- no --> A3 --> A4 --> A5 --> A6
    A2 -- sí --> A6
    A6 --> B1 --> C1 --> A7 --> A8 --> A9 --> A10
    class A1,A3,A4,B1,C1 ok
    class A5,A6,A7,A8,A9 part
    class A10 miss
    class A2 neutral
    classDef ok fill:#C8E6C9,stroke:#2E7D32,color:#1B1B1B
    classDef part fill:#FFF9C4,stroke:#F9A825,color:#1B1B1B
    classDef miss fill:#FFCDD2,stroke:#C62828,color:#1B1B1B
    classDef neutral fill:#ECEFF1,stroke:#607D8B,color:#1B1B1B
```

<sub>🟩 hecho · 🟨 parcial o mock · 🟥 falta · ⬜ paso neutro</sub>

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

**Atributos de calidad (HA) vinculados (R4):** ninguna HA de Jira está vinculada a las HU de este recorrido.

---

### R5 · Perfilamiento y oferta de vida hipotecario (PDF §5.1-5)

**Flujo (según el análisis):**

```mermaid
flowchart TD
    subgraph BA["🏦 Banco aliado / Cliente"]
        A1["Origina un crédito de vivienda"]
    end
    subgraph PE["⚙️ ms-perfilamiento"]
        B1["Verifica consentimiento vigente<br/>HU-53"]
        B2{"¿Vigente?"}
        B3["Rechaza el perfilamiento"]
        B4["Busca en CacheOD / CacheOF<br/>N17"]
        B5["Adaptador Open Finance stub<br/>HU-54"]
        B6["Adaptador Open Data stub<br/>HU-54"]
        B7["Degrada si un proveedor excede el timeout<br/>HU-56"]
        B8["Calcula riesgo y oferta explicable<br/>HU-55 · factores fijos en bff-movil"]
    end
    subgraph CO["⚙️ ms-cotizacion"]
        C1["Respeta la revocación del consentimiento<br/>N18 · HA-21"]
    end
    subgraph CA["📱 Canal"]
        D1["Muestra la oferta<br/>web placeholder HU-58, 105, 162 · Android HU-57, 153"]
    end
    A1 --> B1 --> B2
    B2 -- no --> B3
    B2 -- sí --> B4
    B4 --> B5 & B6
    B5 & B6 --> B7 --> B8 --> D1
    B1 -. "revocación no propagada" .-> C1
    class B1,B5,B6,B7 ok
    class B8 part
    class B4,C1,D1 miss
    class A1,B2,B3 neutral
    classDef ok fill:#C8E6C9,stroke:#2E7D32,color:#1B1B1B
    classDef part fill:#FFF9C4,stroke:#F9A825,color:#1B1B1B
    classDef miss fill:#FFCDD2,stroke:#C62828,color:#1B1B1B
    classDef neutral fill:#ECEFF1,stroke:#607D8B,color:#1B1B1B
```

<sub>🟩 hecho · 🟨 parcial o mock · 🟥 falta · ⬜ paso neutro</sub>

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

**Atributos de calidad (HA) vinculados (R5):** la HA define la táctica; si no está en el código y ninguna HU la cubre, se marca [crear HU].

| HA (Jira) | HU vinculadas | Táctica que exige la HA | Evidencia en `develop` / `infra` | Veredicto | Cubre |
| --- | --- | --- | --- | --- | --- |
| HA-03 SOLV-185 / HA-04 SOLV-186 | HU-53..56, 89 | p95 ≤ 400 ms / p99 ≤ 800 ms con fan-out paralelo y `:CacheOD`/`:CacheOF` | Fan-out paralelo ✅ (`ms-perfilamiento/app/application/casos_uso.py:163`); timeout + `degradado=True` ✅ (`:73-112`); **caché ❌** (`REDIS_CACHE_OD_HOST` en `infra/k8s/values/ms-perfilamiento.yaml:121` sin uso) | 🟡 | **[crear HU] N17** |
| HA-21 SOLV-203 | HU-53 | Revocación efectiva **en todas las capacidades consumidoras** en ≤ 5 min | En `ms-perfilamiento` es inmediata (lectura sin caché, `casos_uso.py:47-60`). `ms-cotizacion` recibe y guarda `consentimiento_id` (`casos_uso_cotizaciones.py:34`; `infrastructure/sql.py:42`) **sin verificar si sigue vigente**, y el evento `consentimiento_revocado` queda en el outbox sin publicarse | 🟡 | **[crear HU] N18** (depende de N12) |
| HA-28 SOLV-210 | HU-5, 54, 88 | Proveedores tras adaptadores sustituibles | Puertos y adaptadores: `ms-perfilamiento/app/infrastructure/adaptadores.py:18,32`, `ms-cotizacion/app/infrastructure/adaptador_perfil_stub.py:8`, `ms-pagos/app/ports/externos.py:17` | ✅ | HU-5 / HU-54 |
| HA-30 SOLV-212 | HU-54, 55 | Modelo canónico detrás de los adaptadores | Los adaptadores devuelven atributos al caso de uso; no se verificó si hay un modelo canónico explícito | sin verificar | HU-54 / HU-55 |

---

### R6 · Gestión del ciclo de vida (PDF §5.1-6 + §5.2 push vencimiento)

**Flujo (según el análisis):**

```mermaid
flowchart TD
    subgraph BO["🧑‍💼 Back-office (operador)"]
        A1["Selecciona la póliza<br/>sección polizas placeholder · N4"]
        A2{"Operación"}
        A3["Renovar<br/>HU-59 · 501 sin polizaId, ramo fijo"]
        A4["Modificar coberturas<br/>HU-60"]
        A5["Cancelar<br/>HU-61"]
        A6["Reporte al regulador y reaseguradora<br/>HU-62, 63"]
    end
    subgraph PO["📄 ms-polizas"]
        B1["Aplica renovación / coberturas / cancelación"]
        B2["Publica el evento de la póliza<br/>N12"]
    end
    subgraph NO["🔔 Notificaciones"]
        C1["Aviso de vencimiento o renovación<br/>HU-64, 65, 119, 120, 159 · N20"]
    end
    subgraph CL["👤 Cliente"]
        D1["Ve el aviso en app y portal"]
    end
    A1 --> A2
    A2 -- renovar --> A3 --> B1
    A2 -- modificar --> A4 --> B1
    A2 -- cancelar --> A5 --> B1
    A2 -- reportar --> A6
    B1 --> B2 --> C1 --> D1
    class B1 ok
    class A1,A3,A4,A5 part
    class A6,B2,C1,D1 miss
    class A2 neutral
    classDef ok fill:#C8E6C9,stroke:#2E7D32,color:#1B1B1B
    classDef part fill:#FFF9C4,stroke:#F9A825,color:#1B1B1B
    classDef miss fill:#FFCDD2,stroke:#C62828,color:#1B1B1B
    classDef neutral fill:#ECEFF1,stroke:#607D8B,color:#1B1B1B
```

<sub>🟩 hecho · 🟨 parcial o mock · 🟥 falta · ⬜ paso neutro</sub>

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

**Atributos de calidad (HA) vinculados (R6):** ninguna HA de Jira está vinculada a las HU de este recorrido.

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

**Atributos de calidad (HA) vinculados (Plataforma):** la HA define la táctica; si no está en el código y ninguna HU la cubre, se marca [crear HU].

| HA (Jira) | HU vinculadas | Táctica que exige la HA | Evidencia en `develop` / `infra` | Veredicto | Cubre |
| --- | --- | --- | --- | --- | --- |
| HA-23 SOLV-205 | HU-74..77, 81 | Detectar y bloquear tráfico anómalo en ≤ 1 s | WAF con límite de tasa (`infra/terraform/environments/minimo/main.tf:343,362`); JWT y roles en los BFF (`bff-web/app/dependencies.py:56`, `bff-movil/app/dependencies.py:48`). Sin medición del bloqueo | 🟡 | HU-74..77, HU-81 |
| HA-31 SOLV-213 | HU-72, 73, 88 | Versionamiento compatible de contratos | Prefijo `/v1/` en servicios y BFF; bff-movil sirve rutas con y sin `/v1/` (`cliente.py:100`) | 🟡 | HU-72 / HU-73 |
| PDF §4 (sin HA propia; relacionado con HA-07 y HA-28) | — | Timeouts, **reintentos con backoff, circuit breaker** y degradación elegante: "no son opcionales" | Solo timeouts (`api-socios/app/aggregators/componer.py:18-21`) y la degradación de `ms-perfilamiento`; sin reintentos con backoff ni circuit breaker en ningún servicio | 🟡 | **[crear HU] N19** |
| Arquitectura §1.1.2 `Dominio · Transversal` → Notificaciones (sin HA) | — | Servicio de notificaciones | No existe; el push del bff-movil es mock (`cliente.py:412-418`). Lo necesitan HU-35 (R3b), HU-64/65 (R6) y N7 (R3a) | ❌ | **[crear HU] N20** |
| Arquitectura §1.1.2.1 `:BusEventos` (sin HA propia; lo exigen HA-05, HA-06 y HA-21) | — | Publicación de eventos de negocio | Outbox escrito en 6 servicios sin publicador (detalle en R2) | ❌ | **[crear HU] N12** |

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
| B0 | R1 Cotización embebida | [crear HU] N1, N2, N3, N9 (`:CacheOF`), N10 (extensión por ramo), N11 (alta declarativa de socios); medir HA-01/02/09/10 con HU-79; regularizar tarjetas [C] | HU-80 Panel de socios, HU-81 Aislamiento de cuota por socio (hoy en E7; flujo socio embebido = R1) | Pequeño |
| B1 | R2 Suscripción y emisión | UI Android aceptar/póliza (HU-20, 158, 99, 47), `emision/:id` web, sección `polizas` back-office (N4), cerrar HU-14 con el linaje completo de HA-22, [crear HU] N13 (firma/notificación asíncronas) y N14 (`:ColaPagos`) | HU-21 Pasarela de pago (adaptador real tras el puerto existente) | Medio |
| B2 | R3a Siniestro asistido | Alta de siniestro en núcleo, evidencia foto/geo/web (HU-22..24, 100, 101), HU-25 sin red, aprobar ≠ rechazar, pago bajo monto (HU-29), perito (HU-28), quitar mocks bff-movil, vistas web, sección `avisos`, [crear HU] N5, N6, N7, N15 (fraude) | HU-38 Recibo/daño extra, HU-39 Mapa de prestadores, HU-40 Prestadores cercanos, HU-41 Asistencia en sitio, HU-42 Escaneo de documentos, HU-43 Carga de soporte digitalizado | **Grande** |
| B3 | R3b Paramétrico | Consultar póliza/umbral real, avisos push (HU-35), vistas web y móvil (HU-36, 37, 152, 161), mergear `android-hu-152`, [crear HU] N16 (canal de telemetría) | — (no tiene HU post-MVP) | Medio |
| B4 | R5 Vida hipotecario | UI web y Android (HU-57, 58, 105, 153, 162), factores explicables reales, mergear ramas HU-162 y `android-hu-153`, cerrar HU-53..56, [crear HU] N17 (`:CacheOD`) y N18 (propagar revocación) | — (no tiene HU post-MVP) | Medio |
| B5 | R6 Ciclo de vida | Terminar renovar/cancelar (501 + ramo fijo), modificar (HU-60), reportes regulador/reaseguradora (HU-62, 63), avisos web/móvil (HU-64, 65, 119, 120, 159) | HU-66 Autoservicio web, HU-67 Orquestador maestro web, HU-68 Eventos para analítica, HU-69 Tableros y SLAs | Grande |
| B6 | R4 Identidad + plataforma | Login real, inicio sin mock, perfil web (HU-106), consulta de póliza móvil (HU-47), JWT/roles móvil (HU-76, 77), E2E Android (HU-83), carga (HU-79), N8, [crear HU] **N12 publicador del outbox (primero: lo necesitan B1, B4, B5)**, N19 (reintentos/circuit breaker), N20 (notificaciones) | HU-49 Biometría, HU-50 Fallback de biometría, HU-51 Billetera offline, HU-52 Sincronizar billetera, HU-48 backend de prueba de vida (Jira Finalizada como stub), HU-82 Monitores en vivo, HU-84 SAST en CI/CD | Medio |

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
| N9 | B0 | E1 SOLV-87 | Caché de perfil Open Finance (`:CacheOF`, Redis) con valor de respaldo en `ms-cotizacion` | HA-07 SOLV-189 (`EC-LAT-09`) |
| N10 | B0 | E1 SOLV-87 | Puntos de extensión por ramo (producto, rating, suscripción); revisar antes la rama `feature/bff-cotizacion-multiramo` (N3) | HA-25 SOLV-207 (`EC-MOD-01`) |
| N11 | B0 | E1 SOLV-87 | Alta de socios por configuración declarativa en `api-socios` | HA-29 SOLV-211 (`EC-INT-01`) |
| N12 | B6 | E7 SOLV-93 | Publicador del outbox hacia `:BusEventos` (MSK/Kafka) | HA-05, HA-06, HA-21; arquitectura §1.1.2.1 |
| N13 | B1 | E2 SOLV-88 | Firma y notificación fuera del camino crítico de la emisión (asíncronas, por evento) | HA-05 SOLV-187 / HA-06 SOLV-188 (`EC-LAT-05/06`) |
| N14 | B1 | E2 SOLV-88 | `:ColaPagos` entre `ms-pagos` y el flujo asíncrono | HA-06 SOLV-188; arquitectura §1.1.2.1 |
| N15 | B2 | E3 SOLV-89 | Motor de fraude: retener el caso antes de pagar y conservar la traza | HA-24 SOLV-206 (`EC-SEG-08`) |
| N16 | B3 | E3 SOLV-89 | Canal de telemetría con contrapresión: `:AdaptadorTelemetria` → `:TopicoTelemetria` → `:MotorParametrico` | HA-11 SOLV-193 (`EC-ESC-03`) |
| N17 | B4 | E5 SOLV-91 | Caché `:CacheOD` / `:CacheOF` en `ms-perfilamiento` sin retrasar la revocación del consentimiento | HA-03 SOLV-185 / HA-04 SOLV-186 (`EC-LAT-03/04`); restricción HA-21 |
| N18 | B4 | E5 SOLV-91 | Propagar la revocación del consentimiento a `ms-cotizacion` (verificar vigencia o consumir `consentimiento_revocado`) | HA-21 SOLV-203 (`EC-SEG-03`) |
| N19 | B6 | E7 SOLV-93 | Reintentos con backoff y circuit breaker frente a terceros | PDF §4 "no son opcionales"; relacionado HA-07, HA-28 |
| N20 | B6 | E7 SOLV-93 | Servicio de notificaciones (`Dominio · Transversal`) que consumen R3a, R3b y R6 | Arquitectura §1.1.2; PDF §5.2 notificaciones push |

Orden de dependencia: **N12 va primero** (habilita N13, N18 y N20); N20 habilita N7, HU-35 y HU-64/65.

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
