# 📋 Propuesta · Backlog granular o refinado

Propuesta de reimportación a Jira **antes** de estimar y de empezar a implementar. Parte del inventario del [Backlog Jira (19 ago 2026)](Backlog-Jira) y lo parte en work items más pequeños, un paso del recorrido a la vez.

**No sustituye** el inventario histórico: esa página sigue siendo la foto de Jira al 19 ago. Esta página es el catálogo a importar en SOLV y SBA. **SA no se borra ni se reimporta** (entregas de las semanas 1–2 ya cerradas).

Priorización y corte MVP: [Recorridos críticos y priorización del MVP](Hoja-de-trabajo#recorridos-críticos-y-priorización-del-mvp). HA vigentes: [Backlog de arquitectura](Hoja-de-trabajo#backlog-de-arquitectura) (HA-01 a HA-68). Caso: [`files/MISW4501-202614-Proyecto.pdf`](files/MISW4501-202614-Proyecto.pdf) §§2.3, 5.1–5.2 y 6.

## Cómo se alinea con el caso

| Proyecto | Rol | Qué hacer al reimportar |
| --- | --- | --- |
| **SOLV** | Producto: épicos, features e historias por paso de recorrido | Borrar e importar este catálogo. IDs estables en el *Summary* (`E6-Q3`, `E1-Q`, `HA-01`), no depender de `SOLV-45`. |
| **SBA** | Arquitectura: HA-01 a HA-68 | Borrar e importar con la numeración de la hoja de trabajo. No reimportar tácticas HA-34–43 del 19 ago (chocan con HA-25+). |
| **SA** | Entrega semanal del curso | **No tocar.** Ver [Backlog Jira · SA](Backlog-Jira#sa--solventa--trabajo-equipo-entregables). |

Recorridos PDF §5.1: **cotización embebida**, **suscripción y emisión**, **siniestro asistido**, **siniestro paramétrico automático**, **perfilamiento y oferta de vida hipotecario**, **gestión del ciclo de vida**.

## Qué se parte y qué no

Una historia = **un paso** que el socio, el asesor o el cliente puede terminar. El p95 / el caudal viven en SBA, no en la US de producto.

| Origen (19 ago) | Problema | Destino propuesto |
| --- | --- | --- |
| **SOLV-45** Integración de motor de rating en UI Móvil | Motor + canal + HA-01/07/09 en una sola US | **E6-Q1 … E6-Q5** (núcleo) + **E4-Q** (UI móvil pide precio) |
| **SOLV-47** Integración de motor de suscripción en UI Móvil | Aceptar + cobro + emitir + p95 en una sola US | **E6-E1 … E6-E5** (núcleo) + **E4-E** (UI móvil acepta) |
| **SOLV-46 / SOLV-48** | Adaptadores web del mismo núcleo (bien); no duplicar el motor | Quedan como **E1-Q** y **E1-E**; dependen de E6-Q4 y E6-E4 |
| **SOLV-49** Flujo guiado de siniestro | Mezcla aviso + evidencia + estados | **E3-C1** aviso; **SOLV-23** una foto; estado = **SOLV-29** / HA-11 |
| **SOLV-25** Onboarding | KYC + biometría | **E4-O1** datos mínimos (MVP); **SOLV-26 / SOLV-40** post-MVP |
| HA antiguas SBA-20 … SBA-52 | IDs y ejes desfasados respecto a la hoja | **HA-01 … HA-68** de la hoja de trabajo |
| SBA-8 … SBA-17 (HA-34–43 tácticas) | Duplican Decide / spikes | No importar como historias; van al bloque Decide o a spikes |

No se parte en “crear tabla / DTO / endpoint”. Eso es tarea *dentro* de la historia.

Secuencia del núcleo (estimar en este orden):

```
E6-Q1 catálogo → E6-Q2 solicitud → E6-Q3 prima → E6-Q4 oferta → E6-Q5 reconsultar
  → E6-E1 aceptar → E6-E2 suscripción → E6-E3 cobro stub → E6-E4 emitir → E6-E5 consultar
```

## Inventario propuesto (SOLV + SBA)

SA no entra en el recuento (se conserva el proyecto actual).

| Proyecto | Épico | Feature | Historia | Task / spike | Notas |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| **SOLV** | 8 | 21 | ~56 | 0 | +10 núcleo E6; −2 (SOLV-45/47); +2 adaptadores móviles E4-Q/E; resto igual o etiquetado `post-mvp` |
| **SBA** | 0 | 0 | 68 | 2 | HA-01–HA-68; spikes de carga y de latencia Open Finance |

---

## SOLV — Solventa (propuesto)

Épicos E1–E8 se mantienen. El núcleo de negocio deja de ser “integrar el motor en la UI” y pasa a ser **pasos de recorridos 1 y 2**.

- [Épicos](#épicos-solv)
- [Features](#features-solv)
- [Historias del núcleo E6](#historias-del-núcleo-e6-nuevas)
- [Historias de canal y resto](#historias-de-canal-y-resto)
- [Fuera del MVP](#fuera-del-mvp-importar-con-prioridad-lowest)

### Épicos (SOLV)

| ID estable | Resumen | Prioridad | Recorridos PDF 5.1 | Éxito en las 7 semanas |
| --- | --- | --- | --- | --- |
| E1 | Cliente Web - Venta y Gestión | High | 1, 2, 6 (consulta) | Asesor cotiza, acepta y emite; consulta póliza/siniestro. |
| E2 | Cliente Web - Back-office | Medium | 3 (delgado) | Operador aprueba o rechaza un aviso. Sin red de peritos ni tableros. |
| E3 | Cliente Móvil - Siniestros | Medium | 3 (delgado) | Aviso + una foto + estado. Sin mapa ni offline. |
| E4 | Cliente Móvil - Identidad y consulta | High | Enabler; 2 (ver póliza); 6 (consulta) | Onboarding mínimo; ver póliza emitida. Sin biometría ni offline. |
| E5 | Plataforma de Integración | Highest | Enabler de 1–6 | BFF web/móvil + JWT; un socio por configuración. |
| E6 | Core cotización, suscripción y emisión | Highest | 1 y 2 | Catálogo → oferta → aceptar → póliza. p95 vive en HA-01 y HA-05. |
| E7 | Open Finance (stubs) | Medium | 5 (spike) | Adaptadores simulados; timeout y fallback (HA-07/08/09). |
| E8 | Fundaciones y DevOps | Highest | Enabler | Repos, nube mínima, evidencia de carga (HA-13). |

### Features (SOLV)

| ID estable | Resumen | Épico | Historias (propuestas) | MVP |
| --- | --- | --- | --- | --- |
| F1.1 | Venta asistida y cotización en escritorio | E1 | SOLV-37, SOLV-38, **E1-Q**, **E1-E** | Sí (mockup + adaptadores) |
| F1.2 | Ciclo de vida de pólizas | E1 | SOLV-56 | No |
| F1.3 | Autoservicio web | E1 | SOLV-52, SOLV-75 | Consulta sí si se reusa E6-E5; resto no |
| F1.4 | Cobertura total UI web | E1 | SOLV-76 | No |
| F2.1 | Back-office de socios | E2 | SOLV-77 | No |
| F2.2 | Tableros y reportería | E2 | SOLV-78 | No |
| F2.3 | Gestión operativa de siniestros | E2 | **E2-C1** (ex SOLV-50, solo aprobar/rechazar) | Delgado |
| F3.1 | Reporte de siniestro | E3 | **E3-C1**, SOLV-23 | Delgado (sin SOLV-24) |
| F3.2 | Notificaciones push | E3 | SOLV-27, SOLV-28, SOLV-29 | Solo estado (SOLV-29) en MVP |
| F3.3 | Geo y asistencia | E3 | SOLV-30, SOLV-31, SOLV-32 | No |
| F3.4 | Escaneo de documentos | E3 | SOLV-35, SOLV-36 | No |
| F4.1 | Onboarding | E4 | **E4-O1**, SOLV-26, SOLV-40, SOLV-41 | Solo E4-O1 + mockup |
| F4.2 | Billetera offline | E4 | SOLV-33, SOLV-34 | Online (SOLV-33) sí; offline no |
| F4.3 | Consulta rápida | E4 | SOLV-51, SOLV-55, SOLV-79 → unificar en **E4-P1** | Sí (una US) |
| F4.4 | Pago de primas | E4 | SOLV-80 | No (el MVP usa E6-E3 stub) |
| F5.1 | Gateway y BFF | E5 | SOLV-43, SOLV-44 | Sí |
| F5.2 | JWT / RBAC | E5 | SOLV-39, SOLV-42 | Sí |
| F6.1 | Motor rating y decisión | E6 | **E6-Q1 … E6-Q5**, **E6-E1 … E6-E5** | Sí (reemplaza SOLV-45 y SOLV-47) |
| F7.1 | Perfilamiento externo | E7 | SOLV-53, SOLV-54 (stubs) | Spike semana 4 |
| F8.1 | Infraestructura cloud | E8 | SOLV-81, SOLV-82 | Sí (mínimo); SOLV-83 no (disponibilidad) |
| F8.2 | Pruebas y calidad | E8 | SOLV-85 | Sí (carga); SOLV-84/86 después |

### Historias del núcleo E6 (nuevas)

Sustituyen **SOLV-45** y **SOLV-47**. Plantilla: *Como …, quiero …, para …*. Criterio de hecho = el paso del recorrido, no el p95.

<div style="font-size: 90%">

| ID estable | Resumen | Padre | Semana | Prioridad | Recorrido | Descripción | Hecho cuando | HA (aparte) |
| --- | --- | --- | ---: | --- | --- | --- | --- | --- |
| **E6-Q1** | Catálogo mínimo (1 ramo) | E6 | 2 | Highest | 1 | Como socio, quiero cotizar un producto con coberturas fijas, para no bloquear el precio en un modelo multi-ramo. | Hay 1 ramo (p. ej. viaje o microvida) con prima base. | — |
| **E6-Q2** | Recibir solicitud de cotización | E6 | 2 | Highest | 1 | Como socio, quiero enviar producto y datos mínimos del riesgo y obtener un `cotizacionId`, para seguir el flujo en mi canal. | La API (y el BFF) aceptan y persisten la solicitud. | HA-59 |
| **E6-Q3** | Calcular prima | E6 | 2 | Highest | 1 | Como motor de rating, quiero calcular una prima repetible a partir de reglas simples, para devolver un precio en firme. | Mismos insumos → misma prima; oferta con `prima`, `moneda`, `venceEn`. | HA-01 |
| **E6-Q4** | Devolver oferta en firme | E6 | 2 | Highest | 1 | Como socio o asesor, quiero ver el precio en el mismo flujo, para decidir sin salir del recorrido de compra. | Respuesta con oferta; API embebida y E1-Q la muestran. | HA-01 |
| **E6-Q5** | Reconsultar oferta por id | E6 | 2–3 | High | 1 | Como cliente o asesor, quiero recuperar la oferta antes de aceptar, para no recálcular el precio. | `GET` no recálcula; oferta vencida o usada se rechaza. | HA-11 |
| **E6-E1** | Aceptar oferta vigente | E6 | 3 | Highest | 2 | Como cliente o asesor, quiero aceptar una oferta vigente, para disparar la suscripción. | Oferta pasa a `aceptada`; vencida o ya usada → error. | HA-05 |
| **E6-E2** | Decisión automática de suscripción | E6 | 3 | Highest | 2 | Como plataforma, quiero aceptar o rechazar en automático, para no depender de un underwriter en el MVP. | Decisión persistida (`aceptar`/`rechazar` + motivo); si rechaza, no hay póliza. | HA-05 |
| **E6-E3** | Cobro de prima (stub idempotente) | E6 | 3 | High | 2 | Como cliente, quiero que el débito se intente una sola vez, para no pagar doble en un reintento. | Stub de pasarela + clave de idempotencia. | HA-05; HA-28 fuera del MVP |
| **E6-E4** | Emitir póliza | E6 | 3 | Highest | 2 | Como cliente, quiero quedar cubierto en el mismo flujo, para completar cotizar → emitir. | Póliza con número, vigencia, coberturas, estado `vigente`. Firma en stub. | HA-05 |
| **E6-E5** | Consultar póliza emitida | E6 | 3 / 5 | High | 2, 6 | Como cliente, quiero ver mi póliza, para acreditar cobertura. | Web y móvil leen el mismo estado. | HA-11 |

</div>

### Historias de canal y resto

Adaptadores: **no** contienen el motor. Consumen E6-Q4 / E6-E4 / E6-E5.

<div style="font-size: 85%">

| ID estable | Origen 19 ago | Resumen | Padre | Canal | Semana | Prioridad | Descripción |
| --- | --- | --- | --- | --- | ---: | --- | --- |
| SOLV-81 | SOLV-81 | Repos e imágenes Docker | E8 | DevOps | 1 | Highest | Como equipo, quiero repos e imágenes base, para arrancar ambientes iguales. |
| SOLV-43 | SOLV-43 | Contrato BFF Web | E5 | BFF | 1 | Highest | Como dev web, quiero un BFF versionado, para no hablar con el núcleo a pelo. |
| SOLV-44 | SOLV-44 | Contrato BFF Móvil | E5 | BFF | 1 | Highest | Como dev móvil, quiero un BFF propio, para no compartir contrato con web. |
| SOLV-39 | SOLV-39 | JWT / roles Web | E5 | BFF | 1 | Highest | Como admin, quiero validar JWT en el gateway web. |
| SOLV-42 | SOLV-42 | JWT / roles Móvil | E5 | BFF | 1 | Highest | Como seguridad, quiero JWT en el gateway móvil. |
| SOLV-82 | SOLV-82 | Red y clúster cloud (mínimo) | E8 | DevOps | 1 | High | Como arquitectura, quiero un despliegue reproducible, para medir HA-13 después. |
| SOLV-37 | SOLV-37 | Shell UI Web | E1 | Web | 1–2 | High | Como asesor, quiero un portal con navegación a cotizar / emitir / consultar. |
| SOLV-38 | SOLV-38 | Mockup Web | E1 | Web | 1 | High | Como negocio, quiero un mockup conectado al BFF. |
| SOLV-41 | SOLV-41 | Mockup Móvil | E4 | Móvil | 1 | High | Como producto, quiero un mockup de wallet y aviso. |
| **E1-Q** | SOLV-46 | UI web cotización | E1 | Web | 2 | Highest | Como asesor, quiero pedir precio al BFF (E6-Q2–Q4), para cotizar en escritorio. |
| **E4-Q** | SOLV-45 (canal) | UI móvil cotización | E4 | Móvil | 2 | High | Como cliente en app de socio, quiero ver el precio (E6-Q4), para decidir en el flujo. |
| **E1-E** | SOLV-48 | UI web suscripción y emisión | E1 | Web | 3 | Highest | Como asesor, quiero aceptar y ver estados reales del core (E6-E1–E4). |
| **E4-E** | SOLV-47 (canal) | UI móvil aceptar y póliza | E4 | Móvil | 3 | High | Como cliente, quiero aceptar y ver la póliza (E6-E1, E6-E5). |
| **E4-O1** | SOLV-25 (mínimo) | Onboarding sin biometría | E4 | Móvil | 3 | High | Como nuevo cliente, quiero registrarme con datos y documento, para asociar la póliza. |
| **E4-P1** | SOLV-33 / 55 / 79 | Consulta de póliza / siniestro | E4 | Móvil | 5 | High | Como cliente, quiero el estado vigente con payload ligero. |
| **E3-C1** | SOLV-49 | Aviso de siniestro guiado | E3 | Móvil | 5 | Medium | Como cliente, quiero reportar un siniestro con un formulario mínimo. |
| SOLV-23 | SOLV-23 | Una foto del siniestro | E3 | Móvil | 5 | Medium | Como cliente, quiero adjuntar una foto al aviso. |
| **E2-C1** | SOLV-50 | Aprobar o rechazar aviso | E2 | Web | 5 | Medium | Como operador, quiero decidir sobre el aviso. |
| SOLV-29 | SOLV-29 | Aviso de cambio de estado | E3 | Móvil | 5 | Medium | Como cliente, quiero saber si el siniestro cambió de estado (in-app basta; push opcional). |
| SOLV-85 | SOLV-85 | Pruebas de carga de cotización | E8 | DevOps | 6 | High | Como arquitectura, quiero evidencia de HA-13 / HA-01. |

</div>

### Fuera del MVP (importar con prioridad Lowest)

Se importan para no perder el alcance del caso; no se estiman en las 7 semanas.

| Origen | Resumen | Épico | Motivo para dejarlo fuera |
| --- | --- | --- | --- |
| SOLV-24, 35, 36 | Evidencia extra / escaneo | E3 | El MVP usa una foto. |
| SOLV-27, 28 | Push paramétrico y vencimiento | E3 | Recorridos 4 y 6 profundos. |
| SOLV-30, 31, 32 | Mapa y asistencia | E3 | No cierra cotizar → emitir. |
| SOLV-26, 40 | Biometría y fallback | E4 | E4-O1 basta. |
| SOLV-34 | Billetera offline | E4 | HA de canal / disponibilidad. |
| SOLV-51, 52 | Vistas paramétrico | E1 / E4 | Recorrido 4. |
| SOLV-56, 75, 76 | Ciclo de vida completo / orquestador maestro | E1 | Solo consulta (E6-E5). |
| SOLV-77, 78 | Back-office socio y tableros | E2 | Post-MVP. |
| SOLV-80 | Pasarela real | E4 | E6-E3 es stub. |
| SOLV-53, 54 | UI Open Finance real | E7 | Stubs en semana 4. |
| SOLV-83, 84, 86 | Monitores, E2E, SAST | E8 | Disponibilidad / calidad posterior. |

---

## SBA — Backlog de arquitectura (propuesto)

Fuente de verdad: [Hoja de trabajo · HA-01 a HA-68](Hoja-de-trabajo#backlog-de-arquitectura). Cada HA es una Story. El p95 no se copia a las US de E6.

Spikes a importar (tareas, no HA):

| ID | Resumen | Prioridad | Semana | Experimento |
| --- | --- | --- | ---: | --- |
| SPIKE-01 | Carga de cotización (campaña) | Highest | 6 | 500 → 50.000 cot/min; p95 HA-01; rampa HA-14 si da tiempo. |
| SPIKE-02 | Inyección de latencia en Open Finance (stub) | Highest | 4 | Proxy > 700 ms → HA-08 abre y HA-09 responde con respaldo. |

### Stories SBA · latencia y escalabilidad (implementación actual)

| ID | Resumen | Eje | Prioridad | Semana MVP | Medida |
| --- | --- | --- | --- | ---: | --- |
| HA-01 | Cotización embebida en operación normal | Latencia | Highest | 2 / 4 / 7 | p95 ≤ 250 ms |
| HA-02 | Cotización embebida en horario pico | Latencia | Medium | — | p99 ≤ 500 ms |
| HA-03 | Perfilamiento en línea (normal) | Latencia | Medium | 4 (spike) | p95 ≤ 400 ms |
| HA-04 | Perfilamiento en pico de originación | Latencia | Low | — | p99 ≤ 800 ms |
| HA-05 | Suscripción y emisión (normal) | Latencia | Highest | 3 / 7 | p95 ≤ 1,5 s |
| HA-06 | Suscripción y emisión (pico) | Latencia | Medium | — | p99 ≤ 3 s |
| HA-07 | Presupuesto por dependencia | Latencia | Highest | 1 (diseño) / 4 | p95 ≤ 120 ms |
| HA-08 | Corte duro a 700 ms | Latencia | Highest | 4 | 100% de llamadas cortadas a 700 ms |
| HA-09 | Cotización con fuente degradada | Latencia | Highest | 4 | p95 ≤ 250 ms del journey |
| HA-10 | Cortacircuitos ante degradación sostenida | Latencia | Medium | — | 100% con valor de respaldo |
| HA-11 | Consulta desde canal propio | Latencia | High | 5 / 7 | p95 ≤ 150 ms |
| HA-12 | Consulta desde canal de socios | Latencia | Medium | — | p99 ≤ 300 ms |
| HA-13 | Caudal de campaña de socio | Escalabilidad | Highest | 6 / 7 | 50.000 cot/min × 30 min |
| HA-14 | Aprovisionamiento ≤ 60 s | Escalabilidad | Medium | 6 si da tiempo | capacidad extra ≤ 60 s |
| HA-15 | Originación hipotecaria (caudal) | Escalabilidad | Low | — | 20.000/h × 4 h |
| HA-16 | Aislamiento online en cierre hipotecario | Escalabilidad | Low | — | p95 cotización ≤ 250 ms |
| HA-17 | Ingesta paramétrica | Escalabilidad | Low | — | 1.000.000 eventos / 10 min |
| HA-18 | Drenado de cola paramétrica | Escalabilidad | Low | — | 100% exactamente una vez |
| HA-19 | Reproceso de 10 M perfiles | Escalabilidad | Low | — | &lt; 2 h |
| HA-20 | Aislamiento online durante el lote | Escalabilidad | Low | — | p95 cotización ≤ 250 ms |
| HA-21 | 50 socios concurrentes | Escalabilidad | High | 6 | 50 socios con cuota |
| HA-22 | Contención del socio que excede cuota | Escalabilidad | Medium | 6 | cuota respetada 100% |
| HA-23 | Escalado por región | Escalabilidad | Low | — | 500 cot/min región nueva |
| HA-24 | Onboarding de país ≤ 4 semanas | Escalabilidad | Low | — | país operativo |
| HA-59 | Alta de socio embebido ≤ 1 semana | Integración | High | 2 | socio por configuración (excepción: entra al MVP) |

HA-59 es de integración (§6.6) pero **entra al MVP** porque el recorrido 1 necesita un socio configurable. El resto de HA-37–HA-68 queda fuera de las 7 semanas.

### Fuera de la implementación actual

| Rango | Eje | Prioridad | Nota |
| --- | --- | --- | --- |
| HA-25 a HA-36 | Disponibilidad | Lowest | Fuera de este curso; no estimar. |
| HA-37 a HA-48 | Seguridad | Low | Después de latencia y escalabilidad. |
| HA-49 a HA-58 | Modificación | Low | Igual. |
| HA-60 a HA-68 | Integración | Low | Salvo HA-59 (arriba). |

No reimportar las antiguas **HA-34 a HA-43** (hexagonal, EKS, CQRS, Kafka, BFF, mTLS) como Stories: son tácticas del bloque Decide o de los spikes.

---

## SA — sin cambios

Épicos SA-1 … SA-99 y sus tareas de evidencia permanecen en Jira. Inventario y responsables: [Backlog Jira · SA](Backlog-Jira#sa--solventa--trabajo-equipo-entregables).

---

## Orden de importación sugerido

1. Exportar respaldo de SOLV y SBA.
2. Importar épicos SOLV (E1–E8).
3. Importar features (F1.1–F8.2).
4. Importar historias E6-Q\* y E6-E\* (Highest).
5. Importar canal semana 1–3 (E5, E8, E1-Q, E1-E, E4-\*).
6. Importar el resto SOLV con label `post-mvp` y prioridad Lowest.
7. Importar SBA HA-01–HA-68 con las prioridades de esta página + SPIKE-01 y SPIKE-02.
8. Borrar el SOLV/SBA anterior (o importar en proyecto limpio).
9. Estimar **solo E6** en el primer refinement.

---

## Fuentes

| Fuente | Uso en esta página |
| --- | --- |
| [Backlog Jira](Backlog-Jira) | Inventario 19 ago (origen a partir) |
| [Hoja de trabajo · MVP](Hoja-de-trabajo#recorridos-críticos-y-priorización-del-mvp) | 7 semanas, épicos, corte MVP |
| [Hoja de trabajo · HA](Hoja-de-trabajo#backlog-de-arquitectura) | HA-01 a HA-68 |
| [`files/Historias-de-arquitectura-Solventa.csv`](files/Historias-de-arquitectura-Solventa.csv) | Narrativa de cada HA |
| [`files/MISW4501-202614-Proyecto.pdf`](files/MISW4501-202614-Proyecto.pdf) | Recorridos §5.1, canales §5.2, ASRs §6 |
