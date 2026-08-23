# 📋 Backlog refinado · Semana 3

Esquema de épicas o features para a Jira en la semana 3. Jerarquía **Épico → Historia de usuario**. El canal (web, móvil, API, núcleo, DevOps) va en **labels**.

Caso: [`files/MISW4501-202614-Proyecto.pdf`](files/MISW4501-202614-Proyecto.pdf) §§2.3, 2.4, 5.1–5.2. Inventario histórico (E1–E8 por canal): [Backlog Jira](Backlog-Jira).

El **MVP cubre los seis recorridos críticos** del PDF §5.1 (extremo a extremo; pueden ser delgados). Lo que no es un recorrido §5.1 (mapa, biometría, offline, tableros, SAST…) queda `post-mvp` (§5.2 u operación). La cola de implementación no es 1→6: el equipo decidió trabajar con los ASR de **latencia y escalabilidad**; la [priorización](#priorización) (olas 1–5) ordena por esos ASR y relaciona cada **HA** con las HU del slice.

**Terceros en stub:** Open Finance / Open Data, pasarela, firma, KYC, eventos paramétricos, mapas, push y reportes a regulador/reaseguradora se simulan detrás de un adaptador (PDF §4). Las HU describen el **contrato de Solventa** (qué hace el recorrido), no el JSON, los campos ni los códigos de respuesta del proveedor. Un stub con ok / fallo / lento basta para estimar y probar.

## Convención de nombres

| Dónde | Formato | Ejemplo |
| --- | --- | --- |
| Épico · ID estable | `E#-{Name}` | `E1-Cotizacion-embebida` |
| Épico · Summary en Jira | `E# · {Name}` | `E1 · Cotización embebida` |
| Historia · ID estable | `HU-#` | `HU-4` |
| Historia · Summary en Jira | `HU - #. {Name}` | `HU - 4. Calcular prima con reglas` |
| Historia de arquitectura · ID | `HA-##` | `HA-01` |
| Historia de arquitectura · Summary en Jira | `HA-## - {Name}` | `HA-01 - Presupuesto de latencia de la cotización embebida en operación normal` |
| Clave Jira (después del import) | `SOLV-#` / `SBA-#` | La asigna Jira; no se usa como ID de catálogo |

## Labels (historias, no épicos)

Un épico puede tener historias en varios canales. Cada historia lleva **al menos un label de plataforma** y **un label de alcance**.

| Grupo | Label | Uso |
| --- | --- | --- |
| Plataforma | `web` | Cliente escritorio (asesor, operaciones, socio) — PDF §5.2 |
| Plataforma | `mobile` | App del asegurado — PDF §5.2 |
| Plataforma | `api` | Contrato embebido / BFF / gateway — PDF §2.3 Distribución y socios; §5.2 implicación BFF |
| Plataforma | `core` | Motor de rating, suscripción, póliza, siniestro (sin UI) |
| Plataforma | `devops` | Repos, nube, evidencia de carga, harness y ambientes de prueba |
| Alcance | `mvp` | Los seis recorridos PDF §5.1 (y enablers que los sostienen) |
| Alcance | `post-mvp` | Fuera de §5.1: extras de canal §5.2, calidad posterior, panel de socios |

## Épicos (SOLV)

Siete épicos alineados a **recorridos** (§5.1) y **capacidades** (§2.3), no a canales. Los labels van en las **historias**; la columna Labels es el conjunto permitido en ese épico (plataforma + alcance).

| ID estable | Summary en Jira | Recorrido PDF §5.1 | Capacidades PDF §2.3 (y §2.4 si aplica) | Canal PDF §5.2 | Labels | Notas |
| --- | --- | --- | --- | --- | --- | --- |
| **E1-Cotizacion-embebida** | E1 · Cotización embebida | **1.** Cotización embebida: el socio pide precio desde su app; Solventa combina rating y señales y devuelve precio en tiempo real | Cotización y precio (rating); Distribución y socios (embedded) | API del socio + web (venta asistida) + móvil (ver precio) | `core` `api` `web` `mobile` · `mvp`; factor OF en **stub** | Un núcleo; UIs son adaptadores |
| **E2-Suscripcion-y-emision** | E2 · Suscripción y emisión | **2.** El cliente acepta; suscripción automática, cobro de prima, firma y emisión de póliza | Suscripción (underwriting); Emisión y gestión de pólizas (alta); Cobros, pagos y recaudo | Web (asesor) y móvil (cliente) sobre el mismo núcleo | `core` `web` `mobile` · `mvp` (cobro y firma **stub**); pasarela real `post-mvp` | No se exige payload PCI ni firma legal del prestador |
| **E3-Siniestro-asistido** | E3 · Siniestro asistido | **3.** El cliente reporta; se evalúa, se aprueba y se paga o se enruta a perito. **4.** Evento externo dispara el pago sin intervención humana | Siniestros (claims) | Móvil (aviso, evidencia, paramétrico); web (operador) | `mobile` `web` `core` · `mvp` (#3 y #4); evento, pago y aviso en **stub**; `post-mvp` (mapa stub, escaneo) | Recorridos **3 y 4** |
| **E4-Identidad-del-cliente** | E4 · Identidad del cliente | Enabler de los recorridos móviles; consulta de póliza en 2 y 6 | Identidad, consentimiento y KYC | Móvil (onboarding, wallet) | `mobile` `web` · `mvp` (alta mínima + consentimiento + ver póliza); `post-mvp` (biometría, offline) | |
| **E5-Perfilamiento-vida-hipotecario** | E5 · Perfilamiento vida hipotecario | **5.** Al originar un crédito de vivienda, perfil Open Data / Open Finance y oferta de vida hipotecario en el mismo flujo | Perfilamiento y personalización (Open Data); caso insignia **§2.4** | API / núcleo; UI originador | `api` `core` `web` `mobile` · `mvp` (consentimiento, **stubs**, perfil interno, degradación, UI) | No se usa el API real del banco |
| **E6-Ciclo-de-vida-de-poliza** | E6 · Ciclo de vida de póliza | **6.** Renovaciones, modificaciones, cancelaciones, reportes a regulador y reaseguradoras | Emisión y gestión de pólizas; Analítica y cumplimiento | Web (comandos); móvil (avisos) | `web` `mobile` `api` · `mvp` (una HU por verbo); reportes y avisos en **stub**; `post-mvp` (autoservicio, orquestador, tableros) | Extractos internos, no ACORD/SFC |
| **E7-Plataforma-y-fundaciones** | E7 · Plataforma y fundaciones | Enabler de 1–6 | Distribución y socios; autorización | BFF web y móvil — §5.2 | `api` `devops` `web` `core` `mobile` · `mvp` (repos, Docker, BFF, JWT, RBAC, nube, carga, harness PyTest/Karma/JUnit, dobles, ambiente de experimentos, framework E2E); `post-mvp` (panel, aislamiento, monitores, SAST) | |

## Historias de arquitectura (SBA)

Catálogo **HA-01–HA-31** importado a Jira como *Historia de Arquitectura*. Fuente: [`files/historias-arquitectura-solventa-jira-v2.csv`](files/historias-arquitectura-solventa-jira-v2.csv). La narrativa completa (COMO / CUANDO / DADO QUE / QUIERO QUE / PARA / ESTO DEBE SUCEDER + escenario `EC-*`) queda en ese CSV y en [Hoja de trabajo](Hoja-de-trabajo#requisitos-de-calidad). El p95 / caudal **no** se copia a las HU SOLV.

El equipo decidió trabajar con los ASR de **latencia y escalabilidad** (**HA-01–HA-13**). El resto del catálogo se conserva; no ordena el tablero SOLV ([priorización](#priorización)).

- [Latencia (HA-01–HA-08)](#latencia-ha-01ha-08)
- [Escalabilidad (HA-09–HA-13)](#escalabilidad-ha-09ha-13)
- [Disponibilidad (HA-14–HA-20)](#disponibilidad-ha-14ha-20)
- [Seguridad (HA-21–HA-24)](#seguridad-ha-21ha-24)
- [Modificabilidad (HA-25–HA-28)](#modificabilidad-ha-25ha-28)
- [Integrabilidad (HA-29–HA-31)](#integrabilidad-ha-29ha-31)

### Latencia (HA-01–HA-08)

Etiqueta Jira: `Latencia`. En alcance.

<div style="font-size: 85%">

| ID | Summary | Escenario | Medida (ESTO DEBE SUCEDER) |
| --- | --- | --- | --- |
| **HA-01** | HA-01 - Presupuesto de latencia de la cotización embebida en operación normal | EC-LAT-01 · Cotización embebida | p95 ≤ 250 ms extremo a extremo, carga nominal |
| **HA-02** | HA-02 - Control de la latencia de cola de la cotización en horario pico | EC-LAT-02 · Cotización embebida | p99 ≤ 500 ms extremo a extremo, horario pico |
| **HA-03** | HA-03 - Presupuesto de latencia del perfilamiento en línea de vida hipotecario | EC-LAT-03 · Perfilamiento en línea (vida hipotecario) | p95 ≤ 400 ms |
| **HA-04** | HA-04 - Preservación del presupuesto de perfilamiento en el pico de cierre de mes | EC-LAT-04 · Perfilamiento en línea (vida hipotecario) | p99 ≤ 800 ms, pico de cierre de mes |
| **HA-05** | HA-05 - Presupuesto de latencia del journey de suscripción y emisión automática | EC-LAT-05 · Suscripción y emisión automática | p95 ≤ 1,5 s desde la aceptación hasta la póliza emitida |
| **HA-06** | HA-06 - Sostenimiento de la emisión inmediata en horario pico de transacciones | EC-LAT-06 · Suscripción y emisión automática | p99 ≤ 3 s desde la aceptación hasta la póliza emitida |
| **HA-07** | HA-07 - Degradación controlada de la cotización ante dependencia externa lenta | EC-LAT-09 · Dependencia degradada | p95 ≤ 250 ms del journey de cotización con valor de respaldo |
| **HA-08** | HA-08 - Modelo de lectura de baja latencia para el estado de siniestro | EC-LAT-11 · Consulta de póliza y estado de siniestro | p95 ≤ 150 ms |

</div>

### Escalabilidad (HA-09–HA-13)

Etiqueta Jira: `Escalabilidad`. En alcance (**HA-13** ordena un spike SBA; el producto HU-81 queda ola 5).

<div style="font-size: 85%">

| ID | Summary | Escenario | Medida (ESTO DEBE SUCEDER) |
| --- | --- | --- | --- |
| **HA-09** | HA-09 - Sostenimiento del caudal de cotización ante campaña masiva de socio | EC-ESC-01 · Campaña masiva de socio | 500 → 50.000 cotizaciones/min durante 30 min consecutivos |
| **HA-10** | HA-10 - Tiempo de reacción del autoescalado de la capacidad de cotización | EC-ESC-02 · Campaña masiva de socio | Capacidad ampliada disponible ≤ 60 s desde el disparo |
| **HA-11** | HA-11 - Absorción con contrapresión de una ráfaga masiva de eventos paramétricos | EC-ESC-03 · Evento paramétrico masivo | ≥ 1.000.000 de eventos absorbidos en 10 min |
| **HA-12** | HA-12 - Procesamiento exactamente una vez del rezago de eventos paramétricos | EC-ESC-04 · Evento paramétrico masivo | 100 % de los eventos encolados procesados exactamente una vez |
| **HA-13** | HA-13 - Aislamiento de carga y cuotas entre socios de distribución | EC-ESC-05 · Crecimiento del ecosistema de socios | El 100 % de los socios no infractores conserva su p95 |

</div>

### Disponibilidad (HA-14–HA-20)

Etiqueta Jira: `Disponibilidad`. Fuera del alcance LAT/ESC: no suben una HU de ola.

<div style="font-size: 85%">

| ID | Summary | Escenario | Medida (ESTO DEBE SUCEDER) |
| --- | --- | --- | --- |
| **HA-14** | HA-14 - Redundancia del journey de venta con disponibilidad de 99,97 % | EC-DISP-01 · Journeys críticos (venta y siniestros) | Disponibilidad mensual ≥ 99,97 % |
| **HA-15** | HA-15 - Redundancia y aislamiento del journey de siniestros con 99,97 % | EC-DISP-02 · Journeys críticos (venta y siniestros) | Disponibilidad mensual ≥ 99,97 % |
| **HA-16** | HA-16 - Alta disponibilidad del recaudo de prima con conmutación de pasarela | EC-DISP-03 · Recaudo y pago de indemnizaciones | Disponibilidad mensual ≥ 99,99 % del recaudo |
| **HA-17** | HA-17 - Alta disponibilidad del pago de indemnizaciones | EC-DISP-04 · Recaudo y pago de indemnizaciones | Disponibilidad mensual ≥ 99,99 % del pago |
| **HA-18** | HA-18 - Idempotencia de los movimientos monetarios confirmados | EC-DISP-05 · Recaudo y pago de indemnizaciones | El 100 % de las transacciones confirmadas se aplica exactamente una vez |
| **HA-19** | HA-19 - Continuidad del servicio ante la caída de una zona de disponibilidad | EC-DISP-06 · Caída de una zona de nube | RTO ≤ 10 minutos |
| **HA-20** | HA-20 - Continuidad del estado con replicación multizona | EC-DISP-07 · Caída de una zona de nube | RPO ≤ 30 segundos |

</div>

### Seguridad (HA-21–HA-24)

Etiqueta Jira: `Seguridad`. Después del slice LAT/ESC del mismo recorrido.

<div style="font-size: 85%">

| ID | Summary | Escenario | Medida (ESTO DEBE SUCEDER) |
| --- | --- | --- | --- |
| **HA-21** | HA-21 - Propagación efectiva de la revocación del consentimiento Open Finance | EC-SEG-03 · Consentimiento Open Finance | Revocación efectiva en ≤ 5 minutos |
| **HA-22** | HA-22 - Trazabilidad y reconstrucción de las decisiones de suscripción | EC-SEG-04 · Explicabilidad y auditoría de decisiones | 100 % de las decisiones de suscripción reconstruibles |
| **HA-23** | HA-23 - Detección y bloqueo de patrones anómalos de tráfico sobre las APIs | EC-SEG-07 · Ataque o fraude en línea | Bloqueo en ≤ 1 segundo desde el inicio del patrón |
| **HA-24** | HA-24 - Retención con traza completa de los siniestros marcados por fraude | EC-SEG-08 · Ataque o fraude en línea | El 100 % de los casos marcados por el motor de fraude queda retenido con traza completa |

</div>

### Modificabilidad (HA-25–HA-28)

Etiqueta Jira: `Modificabilidad`.

<div style="font-size: 85%">

| ID | Summary | Escenario | Medida (ESTO DEBE SUCEDER) |
| --- | --- | --- | --- |
| **HA-25** | HA-25 - Puntos de extensión para la incorporación de un nuevo ramo de seguro | EC-MOD-01 · Nuevo ramo de seguro | El 100 % de los archivos modificados pertenece a los módulos de producto y rating |
| **HA-26** | HA-26 - Externalización y versionamiento de las reglas de precio del motor de rating | EC-MOD-03 · Cambio en reglas de rating/suscripción | El 100 % del cambio se despliega sin redesplegar componentes ajenos al motor de rating |
| **HA-27** | HA-27 - Contención del cambio de la política de aceptación de riesgo | EC-MOD-04 · Cambio en reglas de rating/suscripción | El 100 % del cambio se despliega sin redesplegar componentes ajenos al motor de suscripción |
| **HA-28** | HA-28 - Encapsulamiento de proveedores externos tras adaptadores sustituibles | EC-MOD-05 · Reemplazo de un proveedor | El 100 % del cambio queda contenido en el módulo de integración |

</div>

### Integrabilidad (HA-29–HA-31)

Etiqueta Jira: `Integrabilidad`.

<div style="font-size: 85%">

| ID | Summary | Escenario | Medida (ESTO DEBE SUCEDER) |
| --- | --- | --- | --- |
| **HA-29** | HA-29 - Alta de socios embebidos por configuración declarativa | EC-INT-01 · Alta de un nuevo socio embebido | El 100 % del alta se resuelve por configuración, sin modificar código |
| **HA-30** | HA-30 - Modelo canónico y adaptadores para nuevas fuentes de Open Data/Open Finance | EC-INT-03 · Nueva fuente de Open Data/Open Finance | El 100 % de los consumidores existentes continúa operando sin modificación |
| **HA-31** | HA-31 - Versionamiento compatible de los contratos de API multicanal | EC-INT-04 · Cliente web y móvil sobre la misma API | El 100 % de los clientes no modificados continúa operando sin requerir redespliegue |

</div>

## Priorización

### Criterios (en este orden)

1. **ASR en alcance: latencia y escalabilidad.** El equipo decidió trabajar con los escenarios ASR de [Hoja de trabajo](Hoja-de-trabajo#61-latencia) §§6.1–6.2 (`EC-LAT-*` ASR y `EC-ESC-*`). Esas medidas son **HA-01–HA-13**. Disponibilidad (**HA-14–HA-20**) queda fuera de ese alcance: no sube una HU de ola. Seguridad, modificación e integración (**HA-21–HA-31**) entran cuando el slice LAT/ESC del mismo recorrido ya está en el tablero.
2. **Recorridos críticos PDF §5.1.** El MVP sigue siendo un recorrido *delgado* de los seis. La cola de implementación no es 1→6: primero los recorridos donde hay ASR de latencia o escalabilidad (cotización, emisión, perfilamiento), después siniestros (#3 y #4) y al final ciclo de vida (#6, sin ASR LAT/ESC).
3. **Dependencias INVEST.** Lab (repos, Docker, nube, dobles, K6) antes del experimento; catálogo y prima antes de la oferta; oferta vigente antes de aceptar.

`post-mvp` = **ola 5** (Lowest), aunque el HA asociado sea ASR (p. ej. **HA-13** → HU-81).

En Jira: ola 1 = Highest, 2 = High, 3 = Medium, 4 = Low, 5 = Lowest.

### Olas de entrega

| Ola | Jira | Recorridos §5.1 | HA que ordenan la ola | HU |
| ---: | --- | --- | --- | --- |
| **1** | Highest | **#1** cotización embebida + lab para medir | **HA-01**, **HA-02**, **HA-07**, **HA-09**, **HA-10** (`EC-LAT-01/02/09`, `EC-ESC-01/02`) | HU-70, HU-71, HU-78, HU-85, HU-88, HU-89, HU-83, HU-1…HU-6, HU-79 |
| **2** | High | **#2** suscripción y emisión; **#5** perfilamiento vida hipotecario | **HA-05**, **HA-06**, **HA-03**, **HA-04** (`EC-LAT-05/06/03/04`) | HU-7, HU-12, HU-13, HU-15…HU-17, HU-53…HU-56, HU-72, HU-73, HU-86, HU-87 |
| **3** | Medium | **#3** siniestro asistido; **#4** paramétrico (slice, no el millón de eventos); canales e identidad que cierran el MVP | **HA-08**, **HA-11**, **HA-12** (`EC-LAT-11`, `EC-ESC-03/04`) | HU-8…HU-11, HU-14, HU-18…HU-20, HU-22…HU-37, HU-44…HU-47, HU-57, HU-58, HU-74…HU-77 |
| **4** | Low | **#6** ciclo de vida | Ningún ASR LAT/ESC | HU-59…HU-65 |
| **5** | Lowest | Fuera de §5.1 (`post-mvp`) | No ordenan el tablero; **HA-13** queda como spike SBA si hay cupo | HU-21, HU-38…HU-43, HU-48…HU-52, HU-66…HU-69, HU-80…HU-82, HU-84 |

Ola 1 y 2 son el corte con el que se evidencian los ASR de latencia y escalabilidad que el equipo tomó. Ola 3 completa los seis recorridos. Ola 4 cierra §5.1. Ola 5 queda fuera del corte de implementación actual.

### Relación HA → HU

Fuente: [Historias de arquitectura (SBA)](#historias-de-arquitectura-sba) y [`files/historias-arquitectura-solventa-jira-v2.csv`](files/historias-arquitectura-solventa-jira-v2.csv). Una HA no se “implementa” como HU de producto: el spike o el experimento de SBA mide el ASR sobre las HU listadas.

<div style="font-size: 85%">

| HA | Eje | Escenario | HUs que habilitan el slice | Cómo se evidencia |
| --- | --- | --- | --- | --- |
| **HA-01** | Latencia | EC-LAT-01 · p95 cotización ≤ 250 ms | HU-1…HU-6, HU-79, HU-89 | Experimento de carga a caudal nominal |
| **HA-02** | Latencia | EC-LAT-02 · p99 cotización ≤ 500 ms (pico) | HU-1…HU-6, HU-79, HU-89 | Mismo experimento en horario pico |
| **HA-03** | Latencia | EC-LAT-03 · p95 perfilamiento ≤ 400 ms | HU-53…HU-56, HU-57, HU-58 | Medición sobre el stub OF/OD |
| **HA-04** | Latencia | EC-LAT-04 · p99 perfilamiento ≤ 800 ms (cierre de mes) | HU-53…HU-56, HU-89 | Pico sobre el mismo slice, después de HA-03 |
| **HA-05** | Latencia | EC-LAT-05 · p95 aceptación→póliza ≤ 1,5 s | HU-12, HU-13, HU-15…HU-17 | Reloj de extremo a extremo del recorrido #2 |
| **HA-06** | Latencia | EC-LAT-06 · p99 emisión ≤ 3 s (pico) | HU-12, HU-13, HU-15…HU-17, HU-89 | Pico sobre el recorrido #2 |
| **HA-07** | Latencia | EC-LAT-09 · cotización con tercero lento, p95 ≤ 250 ms | HU-5, HU-88 | Stub lento / fallo; valor de respaldo |
| **HA-08** | Latencia | EC-LAT-11 · p95 estado de siniestro ≤ 150 ms | HU-26, HU-30, HU-31 | Modelo de lectura, no el comando de aviso |
| **HA-09** | Escalabilidad | EC-ESC-01 · 500 → 50.000 cot/min × 30 min | HU-3…HU-6, HU-79, HU-89 | SPIKE de campaña (PR-01) |
| **HA-10** | Escalabilidad | EC-ESC-02 · capacidad extra ≤ 60 s | HU-78, HU-79, HU-89 | Autoescalado en el ambiente de experimentos |
| **HA-11** | Escalabilidad | EC-ESC-03 · ≥ 1.000.000 eventos / 10 min | HU-32 | Slice = ingesta stub (ola 3); el millón es spike SBA, no otra HU |
| **HA-12** | Escalabilidad | EC-ESC-04 · rezago exactamente una vez | HU-32…HU-34 | Idempotencia en aceptación de HU-34 |
| **HA-13** | Escalabilidad | EC-ESC-05 · aislamiento de cuota entre socios | HU-81 | Producto **ola 5**; spike SBA si hay cupo |
| **HA-14** | Disponibilidad | EC-DISP-01 · venta ≥ 99,97 % | HU-78, HU-82 | No ordena SOLV (fuera del alcance LAT/ESC) |
| **HA-15** | Disponibilidad | EC-DISP-02 · siniestros ≥ 99,97 % | HU-22…HU-31, HU-82 | Idem |
| **HA-16** | Disponibilidad | EC-DISP-03 · recaudo ≥ 99,99 % | HU-15, HU-21 | Idempotencia del cobro es AC de HU-15 |
| **HA-17** | Disponibilidad | EC-DISP-04 · pago indemnización ≥ 99,99 % | HU-29, HU-34 | Stub de pago; pasarela real es HU-21 |
| **HA-18** | Disponibilidad | EC-DISP-05 · movimiento exactamente una vez | HU-15, HU-29, HU-34 | Aceptación, no HU extra |
| **HA-19** | Disponibilidad | EC-DISP-06 · RTO zona ≤ 10 min | HU-78 | Multi-zona fuera del alcance LAT/ESC |
| **HA-20** | Disponibilidad | EC-DISP-07 · RPO ≤ 30 s | HU-78 | Idem |
| **HA-21** | Seguridad | Revocación OF ≤ 5 min | HU-46, HU-53 | Después del slice #5 |
| **HA-22** | Seguridad | Reconstrucción de la decisión de suscripción | HU-14 | Ola 3 (no bloquea p95 de emisión) |
| **HA-23** | Seguridad | Bloqueo de patrón anómalo ≤ 1 s | HU-74…HU-77, HU-81 | Gateway; cuota es ola 5 |
| **HA-24** | Seguridad | Traza de siniestros marcados por fraude | HU-26…HU-30 | Auditoría en aceptación de HU-27 |
| **HA-25** | Modificación | Nuevo ramo sin tocar el núcleo ajeno | HU-1 | Un ramo en MVP; extensión después |
| **HA-26** | Modificación | Reglas de precio versionadas | HU-4 | Motor de rating |
| **HA-27** | Modificación | Política de aceptación contenida | HU-13 | Decisión automática |
| **HA-28** | Modificación | Proveedores tras adaptadores | HU-5, HU-54, HU-88 | Política de stubs |
| **HA-29** | Integración | Alta de socio por configuración | HU-2 | Catálogo embebido |
| **HA-30** | Integración | Nueva fuente OF/OD sin retocar consumidores | HU-54, HU-55 | Modelo interno, no el API del banco |
| **HA-31** | Integración | Versionado compatible BFF / API | HU-72, HU-73, HU-88 | Pact en aceptación de HU-88 |

</div>

## Historias de usuario (SOLV)

**INVEST:** una HU = un incremento que un actor puede terminar y el equipo estimar en un refinement. Independiente en lo posible (orden de dependencias abajo, no un “combo”). Valiosa para socio, cliente, operador o el propio recorrido §5.1. Testeable con un hecho cuando claro. No se parte en tabla/DTO/endpoint.

Texto *Como …, quiero …, para …* alineado al PDF. El p95 / caudal viven en SBA. Las HU **no** fijan el esquema que devolvería un banco, una pasarela o un proveedor de clima: eso queda en el stub.

ID = **`HU-#`**. Summary = **`HU - #. {Name}`**. Columna **Ola** = prioridad de entrega ([priorización](#priorización)).

- [📋 Backlog refinado · Semana 3](#-backlog-refinado--semana-3)
  - [Convención de nombres](#convención-de-nombres)
  - [Labels (historias, no épicos)](#labels-historias-no-épicos)
  - [Épicos (SOLV)](#épicos-solv)
  - [Historias de arquitectura (SBA)](#historias-de-arquitectura-sba)
    - [Latencia (HA-01–HA-08)](#latencia-ha-01ha-08)
    - [Escalabilidad (HA-09–HA-13)](#escalabilidad-ha-09ha-13)
    - [Disponibilidad (HA-14–HA-20)](#disponibilidad-ha-14ha-20)
    - [Seguridad (HA-21–HA-24)](#seguridad-ha-21ha-24)
    - [Modificabilidad (HA-25–HA-28)](#modificabilidad-ha-25ha-28)
    - [Integrabilidad (HA-29–HA-31)](#integrabilidad-ha-29ha-31)
  - [Priorización](#priorización)
    - [Criterios (en este orden)](#criterios-en-este-orden)
    - [Olas de entrega](#olas-de-entrega)
    - [Relación HA → HU](#relación-ha--hu)
  - [Historias de usuario (SOLV)](#historias-de-usuario-solv)
    - [E1 · Cotización embebida](#e1--cotización-embebida)
    - [E2 · Suscripción y emisión](#e2--suscripción-y-emisión)
    - [E3 · Siniestro asistido](#e3--siniestro-asistido)
    - [E4 · Identidad del cliente](#e4--identidad-del-cliente)
    - [E5 · Perfilamiento vida hipotecario](#e5--perfilamiento-vida-hipotecario)
    - [E6 · Ciclo de vida de póliza](#e6--ciclo-de-vida-de-póliza)
    - [E7 · Plataforma y fundaciones](#e7--plataforma-y-fundaciones)

### E1 · Cotización embebida

PDF §5.1 **#1** · §2.3 rating y distribución embebida. Orden: HU-1 → HU-2 → HU-3 → HU-4 → HU-5 → HU-6; UIs HU-10 / HU-11 consumen HU-6.

<div style="font-size: 85%">

| ID | Summary | Como, quiero, para | §5.1 | Ola | Labels |
| --- | --- | --- | ---: | ---: | --- |
| **HU-1** | HU - 1. Catálogo mínimo (1 ramo) | Como producto, quiero un ramo con coberturas fijas, para cotizar sin un modelo multi-ramo. | 1 | 1 | `core` `mvp` |
| **HU-2** | HU - 2. Publicar catálogo al socio | Como socio, quiero consultar el catálogo embebido, para elegir qué producto cotizar. | 1 | 1 | `api` `mvp` |
| **HU-3** | HU - 3. Recibir solicitud de cotización | Como socio, quiero enviar producto y datos mínimos del riesgo y obtener un `cotizacionId`, para seguir el flujo en mi canal. | 1 | 1 | `core` `api` `mvp` |
| **HU-4** | HU - 4. Calcular prima con reglas | Como motor de rating, quiero calcular una prima repetible con reglas simples, para obtener un precio base (mismos insumos → misma prima). | 1 | 1 | `core` `mvp` |
| **HU-5** | HU - 5. Combinar factor de riesgo (stub) | Como plataforma, quiero ajustar la prima con un factor simulado del adaptador (o un valor de respaldo si el stub falla o llega tarde), para devolver precio sin depender del esquema real de Open Finance. | 1 | 1 | `core` `api` `mvp` |
| **HU-6** | HU - 6. Devolver oferta en firme | Como socio o asesor, quiero una oferta (`prima`, `moneda`, `venceEn`) en el mismo flujo de compra, para decidir sin salir del recorrido. | 1 | 1 | `core` `api` `mvp` |
| **HU-7** | HU - 7. Reconsultar oferta por id | Como cliente o asesor, quiero recuperar la oferta por id sin recálculo, para aceptar el mismo precio. | 1 | 2 | `core` `api` `mvp` |
| **HU-8** | HU - 8. Shell UI Web | Como asesor o socio en escritorio, quiero navegar cotizar / emitir / consultar / siniestros, para operar desde un portal. | 1 | 3 | `web` `mvp` |
| **HU-9** | HU - 9. Mockup Web | Como stakeholder de negocio, quiero un mockup web conectado al BFF, para validar cotizar → emitir → siniestro antes del desarrollo completo. | 1 | 3 | `web` `mvp` |
| **HU-10** | HU - 10. UI web cotización | Como asesor, quiero pedir y ver la oferta en el portal, para vender en escritorio. | 1 | 3 | `web` `mvp` |
| **HU-11** | HU - 11. UI móvil cotización | Como cliente en la app del socio, quiero ver el precio en el flujo de compra, para decidir sin salir. | 1 | 3 | `mobile` `mvp` |

</div>

### E2 · Suscripción y emisión

PDF §5.1 **#2**. Orden: HU-7 → HU-12 → HU-13 → HU-15 → HU-16 → HU-17; HU-14 puede ir en paralelo a HU-13. UIs HU-19 / HU-20.

<div style="font-size: 85%">

| ID | Summary | Como, quiero, para | §5.1 | Ola | Labels |
| --- | --- | --- | ---: | ---: | --- |
| **HU-12** | HU - 12. Aceptar oferta vigente | Como cliente o asesor, quiero aceptar una oferta vigente y no usada, para disparar la suscripción. | 2 | 2 | `core` `mvp` |
| **HU-13** | HU - 13. Decisión automática de suscripción | Como plataforma, quiero aceptar o rechazar el riesgo en automático con motivo, para no depender de un underwriter en el MVP. | 2 | 2 | `core` `mvp` |
| **HU-14** | HU - 14. Reconstruir decisión de suscripción | Como actuaría, quiero reconstruir los insumos y reglas **que Solventa persistió**, para justificar un precio (sin exigir el extracto original del banco u otro tercero). | 2 | 3 | `core` `mvp` |
| **HU-15** | HU - 15. Cobro de prima (stub idempotente) | Como cliente, quiero un cobro simulado que no se duplique en un reintento, para seguir el recorrido §5.1 #2 sin una pasarela real ni su conciliación. | 2 | 2 | `core` `mvp` |
| **HU-16** | HU - 16. Emitir póliza | Como cliente, quiero una póliza con número, vigencia, coberturas y estado `vigente`, para quedar cubierto en el mismo flujo. | 2 | 2 | `core` `mvp` |
| **HU-17** | HU - 17. Firma electrónica (stub) | Como plataforma, quiero dejar constancia simulada de firma (ok / no), para emitir sin el protocolo ni el documento del prestador de firma. | 2 | 2 | `core` `mvp` |
| **HU-18** | HU - 18. Consultar póliza emitida | Como cliente, quiero ver coberturas y vigencia, para acreditar cobertura (mismo estado en web y móvil). | 2 | 3 | `core` `web` `mobile` `mvp` |
| **HU-19** | HU - 19. UI web suscripción y emisión | Como asesor, quiero aceptar, firmar y emitir en una pantalla con estados reales del núcleo, para no inventar el estado en la UI. | 2 | 3 | `web` `mvp` |
| **HU-20** | HU - 20. UI móvil aceptar y póliza | Como cliente en la app, quiero aceptar y ver la póliza emitida, para cerrar el recorrido en movilidad. | 2 | 3 | `mobile` `mvp` |
| **HU-21** | HU - 21. Pasarela de pago (adaptador) | Como cliente, quiero pagar vía adaptador de pasarela, para un débito real cuando se sustituya el stub. El contrato mínimo es cobro ok/fallo/idempotente; no se fija el payload PCI del proveedor. | 2 | 5 | `mobile` `post-mvp` |

</div>

### E3 · Siniestro asistido

PDF §5.1 **#3** (reportar, evaluar, aprobar, pagar o enrutar) y **#4** (evento → pago). §5.2 cámara, geo, push.

Recorrido **#3**:

<div style="font-size: 85%">

| ID | Summary | Como, quiero, para | §5.1 | Ola | Labels |
| --- | --- | --- | ---: | ---: | --- |
| **HU-22** | HU - 22. Aviso de siniestro guiado | Como cliente, quiero reportar con un formulario mínimo y póliza vigente, para iniciar la atención. | 3 | 3 | `mobile` `mvp` |
| **HU-23** | HU - 23. Una foto del siniestro | Como cliente, quiero adjuntar una foto al aviso, para evidenciar el hecho. | 3 | 3 | `mobile` `mvp` |
| **HU-24** | HU - 24. Geoetiquetar evidencia | Como cliente, quiero que la foto lleve ubicación si hay GPS, para que operaciones sepa dónde ocurrió. | 3 | 3 | `mobile` `mvp` |
| **HU-25** | HU - 25. Conservar evidencia sin red | Como cliente, quiero que la foto quede en cola si cae la red, para no recapturar. | 3 | 3 | `mobile` `mvp` |
| **HU-26** | HU - 26. Ver aviso en back-office | Como operador, quiero ver evidencia, póliza y estado en una pantalla, para evaluar el caso. | 3 | 3 | `web` `mvp` |
| **HU-27** | HU - 27. Aprobar o rechazar aviso | Como operador, quiero decidir con auditoría (quién, cuándo, por qué), para cerrar o continuar el caso. | 3 | 3 | `web` `mvp` |
| **HU-28** | HU - 28. Enrutar aviso a perito | Como operador, quiero marcar el caso `enrutado` a perito, para cumplir el recorrido §5.1 #3 (sin red de talleres). | 3 | 3 | `web` `mvp` |
| **HU-29** | HU - 29. Pagar siniestro de bajo monto (stub) | Como operador, quiero autorizar un desembolso simulado de bajo monto una sola vez, para cerrar el recorrido sin conciliar con una red de pagos real. | 3 | 3 | `core` `web` `mvp` |
| **HU-30** | HU - 30. Estados del siniestro | Como plataforma, quiero persistir recibido / en evaluación / decidido / enrutado / pagado, para que canales y avisos usen el mismo modelo. | 3 | 3 | `core` `mvp` |
| **HU-31** | HU - 31. Aviso in-app de cambio de estado | Como cliente, quiero ver que mi caso cambió de estado, para no llamar a soporte. | 3 | 3 | `mobile` `mvp` |

</div>

Recorrido **#4**:

<div style="font-size: 85%">

| ID | Summary | Como, quiero, para | §5.1 | Ola | Labels |
| --- | --- | --- | ---: | ---: | --- |
| **HU-32** | HU - 32. Recibir evento paramétrico (stub) | Como plataforma, quiero ingestir un evento simulado (id + un valor comparable), para disparar el recorrido #4 sin el feed real de vuelos o clima. | 4 | 3 | `core` `mvp` |
| **HU-33** | HU - 33. Evaluar umbral paramétrico | Como plataforma, quiero comparar el valor del stub con un umbral de la póliza, para decidir si corresponde pagar. | 4 | 3 | `core` `mvp` |
| **HU-34** | HU - 34. Disparar pago paramétrico (stub) | Como asegurado, quiero un pago simulado sin intervención humana cuando el umbral se cumple, para cerrar #4 sin la red de desembolsos. | 4 | 3 | `core` `mvp` |
| **HU-35** | HU - 35. Aviso de pago paramétrico | Como cliente, quiero enterarme cuando Solventa confirma el pago simulado, para ver la indemnización (in-app o canal stub; no FCM ni su payload). | 4 | 3 | `mobile` `mvp` |
| **HU-36** | HU - 36. Vista móvil paramétrico | Como cliente, quiero ver el resumen **que persistió Solventa** (póliza, umbral, monto), para entender el disparo sin el mensaje crudo del tercero. | 4 | 3 | `mobile` `mvp` |
| **HU-37** | HU - 37. Vista web paramétrico | Como cliente en escritorio, quiero la trazabilidad que Solventa guardó del disparo, para conservar evidencia interna. | 4 | 3 | `web` `mvp` |

</div>

Extras §5.2:

<div style="font-size: 85%">

| ID | Summary | Como, quiero, para | §5.1 | Ola | Labels |
| --- | --- | --- | ---: | ---: | --- |
| **HU-38** | HU - 38. Recibo / daño extra | Como cliente, quiero adjuntar recibo o daño además de la foto, para completar la evaluación. | — | 5 | `mobile` `post-mvp` |
| **HU-39** | HU - 39. Mapa de prestadores (stub) | Como cliente, quiero ver prestadores de un catálogo simulado en mapa, para elegir atención sin un proveedor cartográfico real. | — | 5 | `mobile` `post-mvp` |
| **HU-40** | HU - 40. Prestadores cercanos | Como cliente, quiero ordenar ese catálogo stub por distancia, para ir al más conveniente. | — | 5 | `mobile` `post-mvp` |
| **HU-41** | HU - 41. Asistencia en sitio (stub) | Como cliente, quiero registrar un pedido de asistencia con mi ubicación, para que operaciones lo vea (sin despacho real a un taller). | — | 5 | `mobile` `post-mvp` |
| **HU-42** | HU - 42. Escaneo de documentos | Como cliente, quiero digitalizar un soporte con la cámara, para el trámite. | — | 5 | `mobile` `post-mvp` |
| **HU-43** | HU - 43. Carga de soporte digitalizado | Como cliente, quiero adjuntar un archivo ya digitalizado, para completar documentación. | — | 5 | `mobile` `post-mvp` |

</div>

### E4 · Identidad del cliente

PDF §2.3 KYC · §5.2 onboarding / biometría / billetera.

<div style="font-size: 85%">

| ID | Summary | Como, quiero, para | §5.1 | Ola | Labels |
| --- | --- | --- | ---: | ---: | --- |
| **HU-44** | HU - 44. Mockup Móvil | Como producto, quiero un mockup de aviso, billetera y onboarding, para validar los momentos de verdad. | — | 3 | `mobile` `mvp` |
| **HU-45** | HU - 45. Onboarding con datos y documento | Como nuevo cliente, quiero registrarme con datos y documento, para asociar una póliza sin ir a una oficina. | — | 3 | `mobile` `mvp` |
| **HU-46** | HU - 46. Consentimiento de datos | Como cliente, quiero otorgar o revocar consentimiento de forma auditable, para cumplir habeas data. | — | 3 | `mobile` `mvp` |
| **HU-47** | HU - 47. Consulta de póliza (payload ligero) | Como cliente, quiero ver pólizas y coberturas con payload ligero, para acreditar cobertura en movilidad. | 2, 6 | 3 | `mobile` `mvp` |
| **HU-48** | HU - 48. Onboarding con prueba de vida (stub) | Como nuevo cliente, quiero un resultado simulado de verificación (ok / no) tras selfie, para un KYC más estricto sin el informe del proveedor de identidad. | — | 5 | `mobile` `post-mvp` |
| **HU-49** | HU - 49. Autenticación biométrica | Como cliente, quiero entrar con huella o rostro, para acceder rápido y seguro. | — | 5 | `mobile` `post-mvp` |
| **HU-50** | HU - 50. Fallback de biometría | Como cliente, quiero un acceso alterno si la biometría falla, para no quedar bloqueado. | — | 5 | `mobile` `post-mvp` |
| **HU-51** | HU - 51. Billetera offline | Como cliente, quiero ver coberturas sin red, para acreditar el seguro en el momento. | — | 5 | `mobile` `post-mvp` |
| **HU-52** | HU - 52. Sincronizar billetera al recuperar red | Como cliente, quiero que la app sincronice al volver la red, para no gestionar el conflicto a mano. | — | 5 | `mobile` `post-mvp` |

</div>

### E5 · Perfilamiento vida hipotecario

PDF §5.1 **#5** · §2.4. Orden: HU-53 → HU-54 → HU-55; HU-56 puede probarse con HU-54/55; UIs HU-57 / HU-58.

<div style="font-size: 85%">

| ID | Summary | Como, quiero, para | §5.1 | Ola | Labels |
| --- | --- | --- | ---: | ---: | --- |
| **HU-53** | HU - 53. Consentimiento de perfilamiento | Como cliente en originación, quiero registrar consentimiento para usar datos de perfil, para poder llamar al adaptador (sin el flujo real de Finanzas Abiertas). | 5 | 2 | `core` `api` `mvp` |
| **HU-54** | HU - 54. Adaptadores stub Open Finance / Open Data | Como plataforma, quiero fuentes simuladas detrás de adaptadores sustituibles, para perfilar sin banco ni catálogo Open Data reales (el stub define 2–3 atributos propios, no el API del tercero). | 5 | 2 | `core` `api` `mvp` |
| **HU-55** | HU - 55. Perfil y oferta explicable | Como cliente o asesor, quiero un perfil y una oferta armados por Solventa a partir del stub, para ver precio y unos factores **internos** en el mismo flujo. | 5 | 2 | `core` `mvp` |
| **HU-56** | HU - 56. Degradar perfilamiento lento | Como plataforma, quiero completar la oferta con valor de respaldo si el **stub** llega tarde o falla, para no perder la originación (simula el timeout de §4). | 5 | 2 | `core` `api` `mvp` |
| **HU-57** | HU - 57. UI móvil oferta vida hipotecario | Como cliente en el flujo de crédito, quiero ver la oferta que armó Solventa, para decidir en originación. | 5 | 3 | `mobile` `mvp` |
| **HU-58** | HU - 58. UI web perfil y oferta | Como asesor hipotecario, quiero ver esa misma oferta interna en el portal, para explicarla sin salir del flujo. | 5 | 3 | `web` `mvp` |

</div>

### E6 · Ciclo de vida de póliza

PDF §5.1 **#6**: un verbo = una HU.

<div style="font-size: 85%">

| ID | Summary | Como, quiero, para | §5.1 | Ola | Labels |
| --- | --- | --- | ---: | ---: | --- |
| **HU-59** | HU - 59. Renovar póliza | Como operador, quiero renovar una póliza vigente, para que el cliente no pierda cobertura. | 6 | 4 | `web` `core` `mvp` |
| **HU-60** | HU - 60. Modificar póliza | Como operador, quiero cambiar datos o coberturas, para ajustar la póliza sin reemitir desde cero. | 6 | 4 | `web` `core` `mvp` |
| **HU-61** | HU - 61. Cancelar póliza | Como operador, quiero cancelar y ver el estado en consulta, para cumplir el retiro de cobertura. | 6 | 4 | `web` `core` `mvp` |
| **HU-62** | HU - 62. Reporte al regulador (stub) | Como cumplimiento, quiero exportar un extracto interno de pólizas/siniestros, para demostrar el paso §5.1 #6 sin el formato real de la Superintendencia. | 6 | 4 | `web` `api` `mvp` |
| **HU-63** | HU - 63. Reporte a reaseguradora (stub) | Como operaciones, quiero generar un extracto de cartera/siniestralidad por adaptador, para no acoplar el núcleo a ACORD u otro esquema de la reaseguradora. | 6 | 4 | `web` `api` `mvp` |
| **HU-64** | HU - 64. Aviso de vencimiento | Como cliente, quiero enterarme antes del vencimiento (in-app o canal stub), para no perder cobertura por olvido. | 6 | 4 | `mobile` `mvp` |
| **HU-65** | HU - 65. Aviso de renovación efectiva | Como cliente, quiero confirmación cuando la renovación queda vigente, para saber que sigo cubierto (sin el payload de un proveedor de push). | 6 | 4 | `mobile` `mvp` |
| **HU-66** | HU - 66. Autoservicio web | Como cliente en escritorio, quiero consultar y gestionar lo básico sin asesor. | — | 5 | `web` `post-mvp` |
| **HU-67** | HU - 67. Orquestador maestro web | Como operador, quiero que cada capacidad en alcance tenga entrada de UI, para no dejar APIs huérfanas. | — | 5 | `web` `post-mvp` |
| **HU-68** | HU - 68. Eventos para analítica | Como analítica, quiero consumir eventos de negocio sin leer la BD transaccional, para no mover el p95 de venta. | — | 5 | `api` `post-mvp` |
| **HU-69** | HU - 69. Tableros y SLAs | Como operaciones, quiero volúmenes, SLAs y anomalías, para monitorear sin acoplarme al camino transaccional. | — | 5 | `web` `post-mvp` |

</div>

### E7 · Plataforma y fundaciones

PDF §5.2: dos clientes + socios → BFF versionado. Enabler de §5.1.

Harness y ambientes ([estrategia de pruebas](Estrategia-de-pruebas) §§2.2, 4.1–4.4): el **lab** es HU de E7 (`mvp` en S3). Una prueba que demuestra un recorrido §5.1 es **aceptación** de esa HU de journey, no otra historia. BackstopJS/VRT, exploratorias y los experimentos PR/PD/PS (salvo el ambiente que los sostiene) no son HU de producto.

Orden: HU-70 → HU-71; BFF HU-72/73 → JWT/RBAC HU-74…77; HU-78 → HU-89; harness HU-85 → HU-86 / HU-87 en paralelo; HU-88 (dobles + Pact) antes de integración; HU-83 usa HU-86/87; HU-79 corre sobre HU-89.

<div style="font-size: 85%">

| ID | Summary | Como, quiero, para | §5.1 | Ola | Labels |
| --- | --- | --- | ---: | ---: | --- |
| **HU-70** | HU - 70. Repositorios del equipo | Como equipo, quiero repos de web, móvil y backend, para trabajar con el mismo origen de código. | — | 1 | `devops` `mvp` |
| **HU-71** | HU - 71. Imágenes Docker base | Como equipo, quiero una imagen base documentada, para que local y CI arranquen igual. | — | 1 | `devops` `mvp` |
| **HU-72** | HU - 72. Contrato BFF Web | Como dev web, quiero un BFF versionado para cotizar, emitir, gestionar y siniestros, para no hablar con el núcleo a pelo. | — | 2 | `api` `mvp` |
| **HU-73** | HU - 73. Contrato BFF Móvil | Como dev móvil, quiero un BFF con payloads acotados, para aviso, billetera y cotización sin el contrato web. | — | 2 | `api` `mvp` |
| **HU-74** | HU - 74. Validar JWT Web | Como admin, quiero que el gateway web valide firma, expiración y alcances, para no confiar en el cliente. | — | 3 | `api` `mvp` |
| **HU-75** | HU - 75. Autorizar roles Web | Como admin, quiero denegar en servidor acciones fuera de rol (asesor, operador, socio), para evitar elevation of privilege. | — | 3 | `api` `mvp` |
| **HU-76** | HU - 76. Validar JWT Móvil | Como seguridad, quiero el mismo control de token en el BFF móvil, para no duplicar una autenticación débil. | — | 3 | `api` `mvp` |
| **HU-77** | HU - 77. Autorizar roles Móvil | Como seguridad, quiero ignorar roles mandados en el cuerpo de la app, para que solo el servidor autorice. | — | 3 | `api` `mvp` |
| **HU-78** | HU - 78. Red y clúster cloud (mínimo) | Como arquitectura, quiero un despliegue IaC destruible, para evidenciar ambientes iguales. | — | 1 | `devops` `mvp` |
| **HU-79** | HU - 79. Pruebas de carga de cotización | Como arquitectura, quiero un experimento de pico sobre §5.1 #1, para ver si se sostiene el presupuesto de latencia (la meta está en SBA; corre sobre HU-89). | 1 | 1 | `devops` `mvp` |
| **HU-80** | HU - 80. Panel de socios | Como socio, quiero ver ventas, consumo de API e integraciones, para operar sin pedir cada dato a Solventa. | — | 5 | `web` `post-mvp` |
| **HU-81** | HU - 81. Aislamiento de cuota por socio | Como plataforma, quiero limitar al socio a su cuota, para que uno no degrade a los demás. | — | 5 | `api` `post-mvp` |
| **HU-82** | HU - 82. Monitores en vivo | Como SRE, quiero alertas de latencia y error en venta y siniestros, para detectar fallas. | — | 5 | `devops` `post-mvp` |
| **HU-83** | HU - 83. Framework E2E | Como calidad, quiero el runner de un recorrido feliz §5.1 #1 o #3 (Cucumber/Gherkin en web, JUnit Compose en móvil), para instalar el framework en S3; ejecutar los seis recorridos es aceptación de las HU de journey. | — | 1 | `devops` `web` `mobile` `mvp` |
| **HU-84** | HU - 84. SAST en CI/CD | Como seguridad, quiero SAST que falle el pipeline en hallazgo bloqueante, para no promover vulnerabilidades base. | — | 5 | `devops` `post-mvp` |
| **HU-85** | HU - 85. Harness unitario del núcleo (PyTest) | Como equipo, quiero PyTest en CI sobre el dominio Python, para verificar reglas y cálculos una sola vez (estrategia §4.1). | — | 1 | `core` `devops` `mvp` |
| **HU-86** | HU - 86. Harness unitario web (Karma) | Como equipo, quiero Karma sobre AngularJS/TypeScript en CI, para cubrir presentación del canal web aislada del núcleo (estrategia §4.2). | — | 2 | `web` `devops` `mvp` |
| **HU-87** | HU - 87. Harness unitario móvil (JUnit) | Como equipo, quiero JUnit de Kotlin (sin emulador cuando no hay UI), para cubrir presentación, cola local e idempotencia del canal móvil (estrategia §4.3). | — | 2 | `mobile` `devops` `mvp` |
| **HU-88** | HU - 88. Ambiente de integración con dobles | Como calidad, quiero un ambiente donde OF, Open Data, KYC y pagos sean dobles detrás de adaptadores, y Pact (CDC) verifique contratos BFF/API socios, para ensamblar sin terceros reales (estrategia §§2.1, 4.1; PI-01). | — | 1 | `api` `devops` `mvp` |
| **HU-89** | HU - 89. Ambiente cloud de experimentos | Como arquitectura, quiero un ambiente de prueba en nube, distinto del despliegue mínimo de HU-78, con K6 o JMeter apuntando a cotización, para correr PR-01 (y luego PR-02/PR-03) y cerrar el pendiente de estrategia §4.4. | 1 | 1 | `devops` `mvp` |

</div>
