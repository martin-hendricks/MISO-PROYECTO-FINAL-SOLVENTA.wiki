# Plan de trabajo · Proyecto Final 2 — Solventa (MISW4501)

Semana 7 · equipo Mauricio, Juan, Martin, John · tablero Jira **SOLV**

Este documento responde a lo que se pidió en la sesión de la semana 7: repartir el alcance en los **tres sprints** del Proyecto Final 2 (S1 de 2 semanas, S2 de 2 semanas, S3 de 3 semanas), con la velocidad del equipo detrás de cada cifra y con el Sprint 1 aliviado.

---

## 1. Resumen

| | |
| --- | --- |
| Historias de usuario en SOLV (sin etiqueta `ha`) | **89 HU · 313 SP** |
| De ellas, MVP (`mvp`, olas 1–4) | **69 HU · 218 SP** |
| Capacidad de los tres sprints (velocidad calculada) | **137 SP** |
| Comprometido en el plan | **126 SP · 55 HU** |
| Holgura reservada | **11 SP** (colchón de arranque en S1 y de cierre en S3) |

Las **historias de arquitectura (etiqueta `ha`, 23 en SOLV del catálogo HA-01–HA-31)** quedan fuera de este conteo: no se desarrollan como producto. Cada una se evidencia con un experimento o spike sobre las HU que ya están en el sprint correspondiente (§7).

El catálogo MVP (218 SP) **no cabe** en 137 SP de capacidad. El plan no infla la velocidad ni recorta recorridos: **renegocia el tamaño de las historias** hasta que los seis recorridos del PDF §5.1 quepan en la capacidad real, y declara explícitamente qué queda fuera (§5).

---

## 2. Velocidad del equipo

Fuente: plantilla `EstimaciónHUBase` + `VelocidadEquipo`. No hay histórico de sprints — este es el primer sprint del equipo junto —, así que la velocidad se deriva de la estimación por desarrollador sobre la historia de referencia.

**Conversión horas ↔ puntos.** HU-6 (historia base, 5 SP) se desglosó en actividades técnicas y el planning poker de los cuatro integrantes (3, 5, 3, 3) dio **12 h para 5 SP** → **2,4 h por punto de historia**.

**Capacidad por sprint.**

| | Sprint 1 | Sprint 2 | Sprint 3 |
| --- | ---: | ---: | ---: |
| Semanas | 2 | 2 | 3 |
| Horas/semana por desarrollador | 12 | 12 | 12 |
| Desarrolladores | 4 | 4 | 4 |
| Capacidad bruta (h) | 96 | 96 | 144 |
| Horas transversales (refinamiento, daily, retro, planeación, revisión) | 2 | 2 | 2 |
| Capacidad neta (h) | 94 | 94 | 142 |
| ÷ 2,4 h/SP → **velocidad (SP)** | **39** | **39** | **59** |

**Capacidad total de los tres sprints: 137 SP.**

---

## 3. Distribución de los tres sprints

Se aplica la recomendación de la clase: el Sprint 1 no se carga igual que el Sprint 2 aunque ambos duren dos semanas, porque se va en organización del equipo, infraestructura, pipelines y primer contacto con el stack. **Colchón de −25 % en S1.**

| Sprint | Semanas | Velocidad | Comprometido | Holgura | % de la velocidad |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Sprint 1** | 2 | 39 | **29** | 10 | 74 % |
| **Sprint 2** | 2 | 39 | **38** | 1 | 97 % |
| **Sprint 3** | 3 | 59 | **59** | 0 | 100 % |
| **Total** | 7 | **137** | **126** | 11 | 92 % |

El colchón de S1 es deliberado y no se redistribuye a S2/S3: es lo que absorbe el arranque en vez de convertirse en overflow del Sprint 2, que fue exactamente el riesgo señalado en clase. La semana de receso se usa para dejar instalado el tutorial, las imágenes base y una corrida de prueba de los GitHub Actions; si eso se cumple, el colchón de S1 se libera para adelantar historias del S2.

**Tema de cada sprint**

| Sprint | Tema | Recorridos §5.1 que quedan cerrados al final |
| --- | --- | --- |
| **S1** | Fundación + motor de cotización + arranque móvil | — (núcleo del #1 sin canal) |
| **S2** | Recorrido #1 completo con canal, BFF, carga e identidad; núcleo del #2 | **#1** cotización embebida |
| **S3** | Cierre de los cinco recorridos restantes | **#2, #3, #4, #5, #6** |

---

## 4. Criterio de asignación

En este orden:

1. **ASR de latencia y escalabilidad primero.** El equipo tomó `EC-LAT-*` y `EC-ESC-*` (HA-01–HA-13). Las HU que sostienen esos escenarios (cotización, emisión, perfilamiento, paramétrico) entran antes que las que no tienen ASR asociado. Por eso el ciclo de vida de póliza (#6, sin ASR LAT/ESC) cierra en S3 y no antes.
2. **El lab antes del experimento.** Repos, imágenes, nube, dobles y ambiente de carga están en S1/S2 porque sin ellos no hay evidencia que mostrar de HA-01, HA-02, HA-07, HA-09 y HA-10.
3. **Móvil desde el Sprint 1.** No se deja para el final: S1 monta el harness JUnit del canal móvil y S2 entrega la primera pantalla real (HU-11). Detalle y justificación en §8.
4. **Dependencias INVEST.** Catálogo → prima → oferta → aceptación → emisión. Consentimiento antes del adaptador de perfilamiento. BFF antes de las UIs que lo consumen.

---

## 5. Renegociación del alcance

218 SP de MVP contra 137 SP de capacidad. La diferencia se cierra **adelgazando historias**, no eliminando recorridos. Tres movimientos:

**a) Historias ya resueltas en Proyecto Final 1.** Los mockups navegables web y móvil ya se construyeron y se validaron con usuarios en las semanas 6–7; la infraestructura IaC y el ambiente de experimentos ya están montados y corriendo. Esas historias se cierran con la evidencia existente o se reestiman a lo que falta (versionar, hacer destruible, documentar).

**b) Fusiones.** Una capacidad, una historia: la foto entra dentro del aviso de siniestro; la consulta ligera de póliza es la misma consulta de póliza; un solo validador de JWT sirve a web y móvil; un solo extracto configurable cubre regulador y reaseguradora; un solo mecanismo de aviso in-app cubre estado de siniestro y pago paramétrico.

**c) Canal delgado.** Cada recorrido lleva **una** pantalla por canal, sin estados vacíos ricos, sin internacionalización y sin variantes de error más allá de la degradación que exige el ASR. Las UIs bajan de 3–5 SP a 2–3 SP.

### Renegociaciones aplicadas

| HU | Cat. | Neg. | Razón |
| --- | ---: | ---: | --- |
| HU-3 Recibir solicitud de cotización | 3 | 2 | Contrato mínimo; el `cotizacionId` no persiste histórico en MVP |
| HU-5 Combinar factor de riesgo (stub) | 3 | 2 | Stub de 2 atributos + valor de respaldo; sin caché de perfil (eso es HA-07) |
| HU-11 UI móvil cotización | 5 | 3 | Una pantalla, sin estados de error ricos |
| HU-13 Decisión automática de suscripción | 3 | 2 | Regla única aceptar/rechazar con motivo |
| HU-15 Cobro de prima (stub) | 3 | 2 | Solo clave de idempotencia; sin conciliación |
| HU-19 UI web suscripción y emisión | 3 | 2 | Canal delgado |
| HU-20 UI móvil aceptar y póliza | 5 | 3 | Canal delgado |
| HU-22 Aviso de siniestro guiado | 5 | 3 | Absorbe HU-23 (foto) y pierde el flujo guiado multipaso |
| HU-26 Ver aviso en back-office | 3 | 2 | Una pantalla de lectura |
| HU-29 Pagar siniestro de bajo monto | 3 | 2 | Stub idempotente, sin autorización por montos |
| HU-31 Aviso in-app de cambio de estado | 3 | 2 | Absorbe HU-35 (aviso de pago paramétrico) |
| HU-32 / HU-34 Evento y pago paramétrico | 3 / 3 | 2 / 2 | Stub con un valor comparable; sin reintentos ni DLQ (eso es HA-11/HA-12) |
| HU-36 Vista móvil paramétrico | 3 | 2 | Canal delgado; absorbe la traza de HU-37 |
| HU-45 Onboarding con datos y documento | 5 | 2 | Sin OCR ni validación externa del documento |
| HU-46 Consentimiento de datos | 3 | 2 | Otorgar/revocar con auditoría; la propagación es HA-21 |
| HU-54 Adaptadores stub OF/OD | 3 | 2 | Dos atributos propios detrás del adaptador |
| HU-55 Perfil y oferta explicable | 5 | 3 | Factores internos en lista, sin visualización |
| HU-56 Degradar perfilamiento lento | 3 | 2 | Timeout + valor de respaldo |
| HU-59 / HU-60 Renovar y modificar póliza | 3 / 3 | 2 / 2 | Un verbo, un comando, sin recálculo de prima |
| HU-62 Reporte al regulador (stub) | 3 | 2 | Extracto configurable que absorbe HU-63 |
| HU-71 Imágenes Docker base | 3 | 2 | Base ya construida en PF1; se documenta y se versiona |
| HU-72 / HU-73 Contratos BFF web y móvil | 5 / 5 | 3 / 3 | Solo los endpoints de los recorridos comprometidos |
| HU-74 / HU-75 JWT y roles web | 3 / 3 | 2 / 2 | Validación y RBAC sobre el gateway existente |
| HU-76 Validar JWT Móvil | 2 | 2 | Absorbe HU-77 (mismo validador, misma política de roles) |
| HU-78 Red y clúster cloud | 5 | 3 | IaC de PF1; falta versionarlo y hacerlo destruible |
| HU-79 Pruebas de carga de cotización | 5 | 3 | Script K6 del experimento PR-01 reutilizado |
| HU-83 Framework E2E | 8 | 3 | Runner + un recorrido feliz web; el E2E móvil pasa a operación |
| HU-86 / HU-87 Harness Karma y JUnit | 3 / 3 | 2 / 2 | CI ya existe; se agrega el runner y un caso semilla |
| HU-88 Ambiente de integración con dobles | 5 | 3 | Los dobles ya existen del experimento PI-01; falta Pact |
| HU-89 Ambiente cloud de experimentos | 5 | 3 | Ya montado en PF1; se versiona y se documenta |
| HU-8 / HU-10 / HU-57 UIs web y móvil | 3 c/u | 2 c/u | Canal delgado |

**Efecto:** 218 SP → 126 SP comprometidos + 39 SP del catálogo declarados fuera. Los seis recorridos §5.1 siguen cerrando.

---

## 6. Plan por sprint

### Sprint 1 — 29 SP · 12 HU

| Jira | HU | Nombre | Épica | Ola | SP cat. | SP neg. |
| --- | --- | --- | --- | ---: | ---: | ---: |
| SOLV-94 | HU-1 | Catálogo mínimo (1 ramo) | E1 | 1 | 2 | **2** |
| SOLV-95 | HU-2 | Publicar catálogo al socio | E1 | 1 | 2 | **2** |
| SOLV-96 | HU-3 | Recibir solicitud de cotización | E1 | 1 | 3 | **2** |
| SOLV-97 | HU-4 | Calcular prima con reglas | E1 | 1 | 5 | **5** |
| SOLV-98 | HU-5 | Combinar factor de riesgo (stub) | E1 | 1 | 3 | **2** |
| SOLV-99 | HU-6 | Devolver oferta en firme | E1 | 1 | 2 | **2** |
| SOLV-163 | HU-70 | Repositorios del equipo | E7 | 1 | 2 | **2** |
| SOLV-164 | HU-71 | Imágenes Docker base | E7 | 1 | 3 | **2** |
| SOLV-171 | HU-78 | Red y clúster cloud (mínimo) | E7 | 1 | 5 | **3** |
| SOLV-178 | HU-85 | Harness unitario del núcleo (PyTest) | E7 | 1 | 2 | **2** |
| SOLV-180 | HU-87 | Harness unitario móvil (JUnit) | E7 | 2 | 3 | **2** |
| SOLV-182 | HU-89 | Ambiente cloud de experimentos | E7 | 1 | 5 | **3** |

### Sprint 2 — 38 SP · 16 HU

| Jira | HU | Nombre | Épica | Ola | SP cat. | SP neg. |
| --- | --- | --- | --- | ---: | ---: | ---: |
| SOLV-100 | HU-7 | Reconsultar oferta por id | E1 | 2 | 2 | **2** |
| SOLV-101 | HU-8 | Shell UI Web | E1 | 3 | 3 | **2** |
| SOLV-103 | HU-10 | UI web cotización | E1 | 3 | 3 | **2** |
| SOLV-104 | HU-11 | UI móvil cotización | E1 | 3 | 5 | **3** |
| SOLV-105 | HU-12 | Aceptar oferta vigente | E2 | 2 | 2 | **2** |
| SOLV-106 | HU-13 | Decisión automática de suscripción | E2 | 2 | 3 | **2** |
| SOLV-108 | HU-15 | Cobro de prima (stub idempotente) | E2 | 2 | 3 | **2** |
| SOLV-109 | HU-16 | Emitir póliza | E2 | 2 | 3 | **3** |
| SOLV-110 | HU-17 | Firma electrónica (stub) | E2 | 2 | 2 | **2** |
| SOLV-138 | HU-45 | Onboarding con datos y documento | E4 | 3 | 5 | **2** |
| SOLV-139 | HU-46 | Consentimiento de datos | E4 | 3 | 3 | **2** |
| SOLV-165 | HU-72 | Contrato BFF Web | E7 | 2 | 5 | **3** |
| SOLV-166 | HU-73 | Contrato BFF Móvil | E7 | 2 | 5 | **3** |
| SOLV-172 | HU-79 | Pruebas de carga de cotización | E7 | 1 | 5 | **3** |
| SOLV-179 | HU-86 | Harness unitario web (Karma) | E7 | 2 | 3 | **2** |
| SOLV-181 | HU-88 | Ambiente de integración con dobles | E7 | 1 | 5 | **3** |

### Sprint 3 — 59 SP · 27 HU

| Jira | HU | Nombre | Épica | Ola | SP cat. | SP neg. |
| --- | --- | --- | --- | ---: | ---: | ---: |
| SOLV-111 | HU-18 | Consultar póliza emitida | E2 | 3 | 2 | **2** |
| SOLV-112 | HU-19 | UI web suscripción y emisión | E2 | 3 | 3 | **2** |
| SOLV-113 | HU-20 | UI móvil aceptar y póliza | E2 | 3 | 5 | **3** |
| SOLV-115 | HU-22 | Aviso de siniestro guiado | E3 | 3 | 5 | **3** |
| SOLV-119 | HU-26 | Ver aviso en back-office | E3 | 3 | 3 | **2** |
| SOLV-120 | HU-27 | Aprobar o rechazar aviso | E3 | 3 | 2 | **2** |
| SOLV-121 | HU-28 | Enrutar aviso a perito | E3 | 3 | 2 | **2** |
| SOLV-122 | HU-29 | Pagar siniestro de bajo monto (stub) | E3 | 3 | 3 | **2** |
| SOLV-123 | HU-30 | Estados del siniestro | E3 | 3 | 3 | **3** |
| SOLV-124 | HU-31 | Aviso in-app de cambio de estado | E3 | 3 | 3 | **2** |
| SOLV-125 | HU-32 | Recibir evento paramétrico (stub) | E3 | 3 | 3 | **2** |
| SOLV-126 | HU-33 | Evaluar umbral paramétrico | E3 | 3 | 2 | **2** |
| SOLV-127 | HU-34 | Disparar pago paramétrico (stub) | E3 | 3 | 3 | **2** |
| SOLV-129 | HU-36 | Vista móvil paramétrico | E3 | 3 | 3 | **2** |
| SOLV-146 | HU-53 | Consentimiento de perfilamiento | E5 | 2 | 2 | **2** |
| SOLV-147 | HU-54 | Adaptadores stub Open Finance / Open Data | E5 | 2 | 3 | **2** |
| SOLV-148 | HU-55 | Perfil y oferta explicable | E5 | 2 | 5 | **3** |
| SOLV-149 | HU-56 | Degradar perfilamiento lento | E5 | 2 | 3 | **2** |
| SOLV-150 | HU-57 | UI móvil oferta vida hipotecario | E5 | 3 | 3 | **2** |
| SOLV-152 | HU-59 | Renovar póliza | E6 | 4 | 3 | **2** |
| SOLV-153 | HU-60 | Modificar póliza | E6 | 4 | 3 | **2** |
| SOLV-154 | HU-61 | Cancelar póliza | E6 | 4 | 2 | **2** |
| SOLV-155 | HU-62 | Reporte al regulador (stub) | E6 | 4 | 3 | **2** |
| SOLV-167 | HU-74 | Validar JWT Web | E7 | 3 | 3 | **2** |
| SOLV-168 | HU-75 | Autorizar roles Web | E7 | 3 | 3 | **2** |
| SOLV-169 | HU-76 | Validar JWT Móvil | E7 | 3 | 2 | **2** |
| SOLV-176 | HU-83 | Framework E2E | E7 | 1 | 8 | **3** |

### Fuera del compromiso — 39 SP del catálogo

| Jira | HU | Nombre | SP cat. |
| --- | --- | --- | ---: |
| SOLV-102 | HU-9 | Mockup Web | 3 |
| SOLV-107 | HU-14 | Reconstruir decisión de suscripción | 3 |
| SOLV-116 | HU-23 | Una foto del siniestro | 3 |
| SOLV-117 | HU-24 | Geoetiquetar evidencia | 3 |
| SOLV-118 | HU-25 | Conservar evidencia sin red | 5 |
| SOLV-128 | HU-35 | Aviso de pago paramétrico | 2 |
| SOLV-130 | HU-37 | Vista web paramétrico | 2 |
| SOLV-137 | HU-44 | Mockup Móvil | 3 |
| SOLV-140 | HU-47 | Consulta de póliza (payload ligero) | 3 |
| SOLV-151 | HU-58 | UI web perfil y oferta | 3 |
| SOLV-156 | HU-63 | Reporte a reaseguradora (stub) | 3 |
| SOLV-157 | HU-64 | Aviso de vencimiento | 2 |
| SOLV-158 | HU-65 | Aviso de renovación efectiva | 2 |
| SOLV-170 | HU-77 | Autorizar roles Móvil | 2 |

Las 39 SP de la última tabla no son deuda oculta: son historias `mvp` que el equipo **decide no comprometer** en el Proyecto Final 2 y que quedan en el tablero con su prioridad original. Diez de ellas (HU-9, HU-23, HU-35, HU-37, HU-44, HU-47, HU-58, HU-63, HU-65, HU-77) desaparecen por fusión o porque ya están resueltas; las cuatro restantes (HU-14, HU-24, HU-25, HU-64) son diferimientos reales que no rompen ningún recorrido §5.1.

---

## 7. Evidencia de los ASR por sprint

Las HA no consumen velocidad de producto. Cada una se ejecuta como experimento sobre las HU que ya están en el sprint; el esfuerzo (50 SP de HA-01–HA-12) es diseño, corrida, análisis y nota de arquitectura, y se reparte entre los cuatro integrantes fuera del compromiso de producto.

| Sprint | HA que se evidencian | HU habilitadoras ya en el sprint | Qué se corre |
| --- | --- | --- | --- |
| **S1** | — | HU-1…HU-6, HU-78, HU-89 | Línea base de latencia en local y en el ambiente de experimentos (no es aún evidencia formal) |
| **S2** | **HA-01** p95 ≤ 250 ms · **HA-02** p99 ≤ 500 ms · **HA-07** degradación · **HA-09** 50k cot/min · **HA-10** autoescalado ≤ 60 s | HU-1…HU-6, HU-79, HU-88, HU-89 | Campaña K6 sobre cotización en el ambiente de experimentos; stub lento para HA-07 |
| **S3** | **HA-05** p95 aceptación→póliza ≤ 1,5 s · **HA-06** p99 ≤ 3 s · **HA-03** p95 perfilamiento ≤ 400 ms · **HA-04** p99 ≤ 800 ms · **HA-08** p95 estado de siniestro ≤ 150 ms · **HA-11** 1M eventos/10 min · **HA-12** exactamente una vez | HU-12…HU-17, HU-53…HU-56, HU-26, HU-30, HU-31, HU-32…HU-34 | Reloj extremo a extremo del recorrido #2; medición sobre el stub OF/OD; ráfaga de eventos contra el canal paramétrico |

**HA-13** (aislamiento de cuota entre socios) queda como spike de SBA solo si sobra cupo en S3: su producto, HU-81, es ola 5 y está fuera del MVP. **HA-14–HA-31** (disponibilidad, seguridad, modificabilidad, integrabilidad) no ordenan el tablero SOLV en este corte.

---

## 8. Estrategia de canal móvil

El canal móvil tiene **bus factor 1** (John es el único con Kotlin/Jetpack y Swift). Dejarlo para el final es el patrón que hace que los equipos no cierren el Proyecto Final 2, así que el plan lo ataca desde el Sprint 1:

| Sprint | Entregable móvil | SP |
| --- | --- | ---: |
| **S1** | HU-87 — harness JUnit de Kotlin en CI, sin emulador | 2 |
| **S2** | HU-73 BFF móvil (3) + HU-11 primera pantalla real de cotización (3) + HU-45 onboarding (2) + HU-46 consentimiento (2) | 10 |
| **S3** | HU-20 aceptar y ver póliza (3) + HU-31 aviso in-app (2) + HU-36 vista paramétrico (2) + HU-57 oferta vida hipotecario (2) + HU-76 JWT móvil (2) | 11 |

**23 SP de los 126** son móvil, y el primero entra en la semana 1. Mitigación del bus factor: cada HU móvil se trabaja en pareja (John + uno de Python/React), y el harness JUnit de S1 existe precisamente para que un segundo integrante pueda tocar el módulo con red de seguridad. El E2E móvil (parte de HU-83 original) se sacrifica conscientemente antes que el producto móvil.

---

## 9. Riesgos del plan

| Riesgo | Señal temprana | Respuesta |
| --- | --- | --- |
| El colchón de S1 no alcanza y hay overflow al S2 | Al cierre de la semana 1 de S1 hay menos de 14 SP en *Done* | Se difiere HU-89 (3 SP) al S2 y se protege el motor de cotización |
| El Sprint 3 va al 100 % de la velocidad, sin holgura | Al cierre de la semana 1 de S3 hay menos de 18 SP en *Done* | Se sueltan, en este orden: HU-62 (2), HU-60 (2), HU-36 (2), HU-57 (2) |
| Bus factor 1 en móvil | Una HU móvil pasa dos dailies sin avance | El trabajo en pareja pasa de recomendado a obligatorio y se corta alcance de la pantalla, no la pantalla |
| Los ASR de S2 no se cumplen y obligan a rediseñar | p95 de cotización por encima de 250 ms en la primera corrida | El rediseño se trata como HA, no como HU nueva; el presupuesto sale de la holgura de S2 y del colchón de S1 |
| La renegociación de SP resulta optimista | Dos sprints seguidos cerrando por debajo de la velocidad | Se recalcula la velocidad con el dato real (ya habrá histórico) y se recorta el alcance de S3, no la calidad |

---

## 10. Arranque del backlog del Sprint 1

Primera versión, según lo pedido para la semana 7; la versión definitiva se cierra en la semana 8 con criterios de aceptación y esquema de pruebas completos por historia.

**Orden de ejecución dentro del S1**

```
HU-70 ──▶ HU-71 ──┬──▶ HU-78 ──▶ HU-89
                  └──▶ HU-85 ──▶ HU-1 ──▶ HU-2
                                   └────▶ HU-3 ──▶ HU-4 ──▶ HU-5 ──▶ HU-6
                  └──▶ HU-87  (paralelo, canal móvil)
```

**Detalle inicial**

| HU | Criterio de aceptación (borrador) | Esquema de pruebas |
| --- | --- | --- |
| **HU-70** Repositorios | Tres repos (web, móvil, backend) con protección de rama, plantilla de PR y CODEOWNERS; el equipo completo tiene acceso | Verificación manual + un PR de humo por repo |
| **HU-71** Imágenes Docker base | Una imagen base documentada que arranca igual en local y en CI; `docker build` reproducible | Job de CI que construye la imagen y corre `--version` de las herramientas |
| **HU-78** Red y clúster cloud | IaC versionado que levanta y destruye el ambiente mínimo; `terraform destroy` deja la cuenta limpia | `terraform plan` en CI + corrida completa apply/destroy documentada |
| **HU-89** Ambiente de experimentos | Ambiente separado del de HU-78, con K6 instalado y apuntando al servicio de cotización | Corrida de humo de K6 con 10 usuarios virtuales |
| **HU-85** Harness PyTest | PyTest corre en CI sobre el dominio Python y falla el pipeline ante un test rojo | Un test semilla del cálculo de prima |
| **HU-87** Harness JUnit móvil | JUnit de Kotlin corre en CI sin emulador y falla el pipeline ante un test rojo | Un test semilla de la capa de presentación |
| **HU-1** Catálogo mínimo | Un ramo con coberturas fijas persistido; misma definición para todos los canales | Unitaria de dominio |
| **HU-2** Publicar catálogo | `GET` del catálogo devuelve el ramo y sus coberturas | Unitaria + contrato |
| **HU-3** Recibir solicitud | `POST` con producto y datos mínimos devuelve `cotizacionId`; entrada inválida devuelve error de validación | Unitaria + contrato |
| **HU-4** Calcular prima | Mismos insumos → misma prima; las reglas viven fuera del código compilado | Unitaria con tabla de casos (es la historia base de la estimación) |
| **HU-5** Combinar factor (stub) | El adaptador ajusta la prima; si el stub falla o tarda, se usa el valor de respaldo y la cotización se completa | Unitaria + doble con modos ok/fallo/lento |
| **HU-6** Devolver oferta | La oferta trae `prima`, `moneda` y `venceEn`; se puede recuperar dentro de la vigencia | Unitaria + contrato |

**Definición de terminado (S1)**

Código en `main` vía PR revisado · pruebas unitarias verdes en CI · imagen construida por el pipeline · IaC aplicable y destruible · historia demostrable en la revisión de sprint.

---

## Fuentes

- Tablero Jira **SOLV** — [uniandes-team-proyecto.atlassian.net](https://uniandes-team-proyecto.atlassian.net/browse/SOLV) · 119 issues: 7 épicos, 89 HU sin etiqueta `ha` (313 SP) y 23 HA con etiqueta `ha`. Campo *Story point estimate* leído de cada issue.
- `Backlog-refinado-semana-3.md` — épicos, olas de priorización, relación HA → HU, escala de SP.
- `Velocidad-Equipo.md` — plantillas `EstimaciónHUBase` (12 h / 5 SP) y `VelocidadEquipo` (12 h/semana, 4 desarrolladores).
- Transcripción MISW4501-202614-S7C1 — duración de los sprints, recomendación de aliviar el Sprint 1, advertencia sobre el canal móvil.
