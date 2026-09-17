# Hoja de trabajo semana 7

| | |
| --- | --- |
| **Proyecto** | Solventa — Aseguradora digital |
| **Elaboración** | Juan Acevedo, John Guerrero, Mauricio Rodriguez, Martin Romero |
| **Versión** | 1.0 |
| **Atributos priorizados** | **Escalabilidad** y **Latencia** (desempeño) |
| **Insumos** | Enunciado `MISW4501-202614-Proyecto.pdf` · [Hoja de trabajo semana 6](Hoja-de-trabajo-semana-6) |

> Consolidado de la semana 7. Cierra la ejecución de los experimentos de arquitectura
> —HA-01 quedaba pendiente en la semana 6— y abre el Proyecto Final 2 con el reparto del
> alcance en tres sprints.

## Índice

1. [Cierre de la ejecución de los experimentos de arquitectura sobre validación de ASR](#1-cierre-de-la-ejecución-de-los-experimentos-de-arquitectura-sobre-validación-de-asr)
   - [1.1 Ejecución de los experimentos](#11-ejecución-de-los-experimentos)
   - [1.2 Análisis de resultados y justificación de las decisiones de diseño frente a los ASR](#12-análisis-de-resultados-y-justificación-de-las-decisiones-de-diseño-frente-a-los-asr)
2. [Plan de trabajo del Proyecto Final 2](#2-plan-de-trabajo-del-proyecto-final-2)
3. [Documento de arquitectura ajustado](#3-documento-de-arquitectura-ajustado)
   - [3.1 Modelos ajustados conforme a los resultados de experimentación](#31-modelos-ajustados-conforme-a-los-resultados-de-experimentación)
4. [Plan de trabajo y tablero](#4-plan-de-trabajo-y-tablero)
5. [Video con evidencias](#5-video-con-evidencias)

---

## 1. Cierre de la ejecución de los experimentos de arquitectura sobre validación de ASR

### 1.1 Ejecución de los experimentos

> Experimentos diseñados en la [semana 5](Hoja-de-trabajo-semana-5#3-diseño-del-experimento-de-arquitectura).

| Experimento | ASR que valida | Montaje y carga ejecutada | Métricas medidas | % de avance | Evidencias |
|---|---|---|---|---|---|
| **HA-08** — Modelo de lectura de baja latencia para el estado de siniestro (CQRS con proyección materializada y caché) | `EC-LAT-11` — Latencia, prioridad (A,A) | Docker Compose con API de consulta (tres brazos: **A** lectura directa normalizada, **B** proyección materializada, **C** proyección + caché), proyector, simulador de eventos, PostgreSQL, Redis, Redpanda, Prometheus y Grafana. Dataset de 1.000.000 de siniestros. **20 corridas ejecutadas**: 9 contrabalanceadas (cuadrado latino, rampa 10→80 req/s), 8 de sensibilidad al TTL (0 s / 300 s, n=3 cada una) y 3 de alta carga (pico de 600 req/s). | p95, p50 y p99 extremo a extremo (k6); latencia interna del servicio; *hit-rate* de caché; lag de proyección; CPU y memoria por contenedor en serie; tasa de error y `dropped_iterations`. | **100 %** | · [Diseño del experimento](Diseno-experimento-HA-08) <br> · [Informe del experimento](Informe-experimento-HA-08) <br> · [Informe detallado](Informe-resultados-HA-08-v2) <br> · [Implementación y datos crudos](https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/tree/main/experiments/ha-08-lectura-siniestro) |
| **HA-01** — Protección del presupuesto de latencia de la cotización embebida | `EC-LAT-01`, `EC-LAT-02` y `EC-LAT-09` — Latencia, prioridad (A,A); restricciones `EC-LAT-07` (≤ 120 ms por dependencia) y `EC-LAT-08` (timeout duro de 700 ms) | Docker Compose con `:MsCotización` en **cuatro brazos** seleccionables por `QUOTE_STRATEGY` (**A** invocación síncrona bloqueante sin caché, **B** caché con lectura bloqueante en fallo, **C** caché con actualización oportunista y valor de respaldo, **C′** C + coalescencia), `:AdaptadorOF` con interruptor de circuito y aislamiento por proveedor, `:CacheOF` sobre Redis, doble del proveedor con latencia log-normal, Toxiproxy para inyección de fallas, PostgreSQL, Prometheus y Grafana. **56 corridas ejecutadas** sobre un protocolo de tres fases (120 s sana + 120 s degradada + 60 s de recuperación): seis estados del proveedor, cinco tasas de acierto (99/98/96/90/50 %), dos políticas de interruptor en dos niveles de tráfico, cuatro escalones de llegada (20/50/100/200 sol/s) y celdas de estampida para aislar la coalescencia. | p95/p99 en el servicio y fracción por encima de 475 ms **por fase**; proporción resuelta con valor de respaldo; p95 **por camino** (caché, frío, respaldo); p95 del adaptador y fracción sobre 120 ms (`EC-LAT-07`); estado y tiempos de transición del interruptor; invocaciones al proveedor, coalescidas e invocaciones en vuelo; edad del perfil; retraso del bucle de eventos; `dropped_iterations`. | **100 %** | · [Diseño del experimento](Diseno-experimento-HA-01) <br> · [Informe del experimento](Informe-experimento-HA-01) <br> · [Informe detallado](Informe-resultados-HA-01) <br> · [Implementación y datos crudos](https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/tree/feature/experimento-h01/experimentos/ha01) |

> [!NOTE]
> La evidencia de HA-01 vive en la rama `feature/experimento-h01` mientras se resuelve su
> integración con `main`, que hoy tiene una estructura de carpetas distinta. Los enlaces
> apuntan a esa rama y son estables.

### 1.2 Análisis de resultados y justificación de las decisiones de diseño frente a los ASR

> [!IMPORTANT]
> El análisis completo de **HA-08** está en su [informe de resultados](Informe-experimento-HA-08) y su [informe detallado](Informe-resultados-HA-08-v2).
> El análisis completo de **HA-01** está en su [informe de resultados](Informe-experimento-HA-01) y su [informe detallado](Informe-resultados-HA-01).

**La siguiente tabla resume el resultado y las justificaciones que se reflejan en el diseño de arquitectura:**

| Experimento | Resultado obtenido | Valor objetivo del ASR | ¿Cumple? | Justificación de la decisión de diseño |
|---|---|---|---|---|
| **HA-08** · brazo **A** (lectura directa, sin CQRS) | p95 = **7,86 ms** · 0 % de error | `EC-LAT-11`: p95 ≤ 150 ms | ✅ **Sí** — 19× de margen | La línea base **ya satisface el ASR**. La hipótesis HD-08.1 queda **refutada**. El dictamen se validó con `shared_buffers` reducido 4× y el conjunto caliente dispersado: el p95 sólo sube a 8,19 ms. |
| **HA-08** · brazo **B** (proyección materializada) | p95 = **6,19 ms** · 0 % de error | `EC-LAT-11`: p95 ≤ 150 ms | ✅ **Sí** — 24× de margen | Es el más rápido, pero la mejora sobre A (21 %) representa < 1,2 % del umbral: no es argumento de *necesidad*. Su justificación válida es el **aislamiento de carga** sobre el almacén transaccional (~2,5× de CPU en A frente a B), no la latencia. |
| **HA-08** · brazo **C** (proyección + caché) | p95 = **6,72 ms** · *hit-rate* 7,6 % | `EC-LAT-11`: p95 ≤ 150 ms | ✅ Cumple, pero **9 % peor que B** | HD-08.3 queda **refutada en la dirección contraria**. **Se descarta C.** |
| **HA-01** · brazo **A** (síncrono bloqueante, sin caché) | **34,10 %** de cotizaciones > 475 ms con proveedor lento · **98,9 %** resueltas con perfil por defecto con proveedor caído | `EC-LAT-01`/`EC-LAT-02`: p95 ≤ 225 ms y p99 ≤ 475 ms en el servicio, con ≤ 1 % de exceso; `EC-LAT-09`: también con la dependencia degradada | ❌ **No** | La dependencia síncrona traslada íntegramente la degradación del tercero al *journey* de cotización. Donde A «cumple» la latencia —proveedor caído— lo hace **tarifando a ciegas**: es el ejemplo canónico de cumplir el umbral por un camino que el propio diseño declara inaceptable. **Se descarta.** |
| **HA-01** · brazo **B** (caché con lectura bloqueante en fallo) | **1,28 %** > 475 ms con proveedor lento · **1,22–1,25 %** con proveedor intermitente · p99 hasta **719,8 ms** | ídem | ❌ **No** — incumple en `lento` e `intermitente` | La caché *cache-aside* clásica cumple **sólo cuando el interruptor llega a abrir**. Frente a un proveedor **lento** —que responde dentro del timeout duro— el interruptor nunca abre y cada fallo de caché paga el camino frío. Su punto de quiebre está en un acierto de ~97 %, que no es sostenible como garantía. **Se descarta.** |
| **HA-01** · brazo **C** (caché con actualización oportunista y valor de respaldo) | **0,00 %** > 475 ms en los **seis** estados del proveedor · p99 acotado en **178–190 ms** · respaldo del 3,7–4,0 % con el proveedor degradado | ídem | ✅ **Sí** | **Se adopta.** Es el único brazo que cumple con la dependencia degradada, y su p99 es independiente de la tasa de acierto porque el peor caso es presupuesto + tarifa. La táctica decisiva es **separar dos relojes en dos componentes**: `:MsCotización` abandona a los 120 ms y resuelve con el último valor conocido, mientras `:AdaptadorOF` conserva su timeout de 700 ms y repuebla la caché en segundo plano. |
| **HA-01** · política del interruptor | Conteo + tráfico bajo: **1,19 %** > 475 ms y p99 de **716 ms**. Tasa: nunca incumple | `EC-LAT-01`/`EC-LAT-02` | ⚠️ Depende de la política | **Se adopta la política por tasa sobre ventana deslizante.** Con tráfico alto el conteo es mejor (abre en 5 s); con tráfico bajo abre en 15 s y rompe el ASR. La robustez frente a la variación de tráfico es lo que un ASR de latencia no puede dejar al azar. |
| **HA-01** · coalescencia (C′) | 101 invocaciones en vuelo sobre un pool de 40 sin coalescencia, **20** con ella · p99 183 vs. 184 ms | — | ✅ | **Se adopta**, justificada por **protección de recursos**, no por latencia: el percentil no cambia, pero sin ella un patrón de acceso concentrado satura el pool del adaptador. |
| **HA-01** · `EC-LAT-02` (horario pico) | p95 plano de **65 ms** y p99 de 138–149 ms de 20 a 200 sol/s | `EC-LAT-02` | ✅ **Sí** | Multiplicar la carga por diez no mueve el percentil. |
| **HA-01** · `EC-LAT-07` (≤ 120 ms por dependencia) | p95 del adaptador de **495,6 ms** y **99,78 %** de llamadas > 120 ms con proveedor lento; **121,8 ms** con proveedor sano | `EC-LAT-07`: ≤ 120 ms por dependencia | ❌ **No** con el proveedor degradado · ⚠️ al filo con el sano | **Es un resultado, no un defecto.** La restricción es inalcanzable frente a un tercero que se degrada, y el diseño responde **abandonando** la espera en vez de intentar cumplirla. Refuerza la adopción de C: si la dependencia cupiera en su presupuesto, el desacople sería opcional. |

> [!WARNING]
> **Brecha abierta que no se cierra con más corridas.** El criterio de refutación del
> Anexo B del diseño de HA-01 está escrito en función de *«un nivel de valor de respaldo
> que actuaría considere inaceptable»*, y ese número **no existe**. Sin él, el brazo C
> gana por definición y el criterio es inaplicable. Se requiere una decisión de negocio,
> no más experimentación.

---

## 2. Plan de trabajo del Proyecto Final 2

> Reparto del alcance en los **tres sprints** del PF2 (S1 de 2 semanas, S2 de 2 semanas,
> S3 de 3 semanas), con la velocidad del equipo detrás de cada cifra.

- [Plan de trabajo · Proyecto Final 2 — Solventa](Plan-de-trabajo-PF2-Solventa)
  - [Velocidad del equipo](Plan-de-trabajo-PF2-Solventa#2-velocidad-del-equipo)
  - [Distribución de los tres sprints](Plan-de-trabajo-PF2-Solventa#3-distribución-de-los-tres-sprints)
  - [Renegociación del alcance](Plan-de-trabajo-PF2-Solventa#5-renegociación-del-alcance)
  - [Evidencia de los ASR por sprint](Plan-de-trabajo-PF2-Solventa#7-evidencia-de-los-asr-por-sprint)
  - [Arranque del backlog del Sprint 1](Plan-de-trabajo-PF2-Solventa#10-arranque-del-backlog-del-sprint-1)

---

## 3. Documento de arquitectura ajustado

### 3.1 Modelos ajustados conforme a los resultados de experimentación

HA-08 **confirmó** la arquitectura vigente sin obligar a cambiar ningún diagrama (ver [semana 6, §3.1](Hoja-de-trabajo-semana-6#31-modelos-de-arquitectura-y-diseño-ajustados-conforme-a-los-resultados-de-experimentación)). HA-01 **sí obliga a ajustes**, todos en el diseño detallado y ninguno en la topología de componentes o nodos.

| Vista / modelo | Ajuste realizado conforme a la experimentación | Modelo |
|---|---|---|
| Vista funcional — componentes | **Sin cambios en la topología.** Los cuatro componentes del camino de cotización (`:MsCotización`, `:CacheOF`, `:AdaptadorOF`, `:MotorRaiting`) ya estaban publicados y el experimento no introduce ninguno nuevo. Lo que cambia es la **responsabilidad del conector**: la invocación de `:MsCotización` a `:AdaptadorOF` queda documentada como **no bloqueante con presupuesto de 120 ms**, y el adaptador **desconoce** ese presupuesto por diseño. Esa ignorancia deliberada es lo que hace independientes los dos relojes. | [Ver modelo](Hoja-de-trabajo-semana-5#12-vista-funcional--modelo-de-componentes) |
| Diseño detallado — §1.2.4 | **Corrección sustantiva.** El texto vigente atribuye a la actualización oportunista el mérito completo de sostener el ASR con la dependencia degradada. La evidencia **separa los dos mecanismos**: frente a un proveedor **caído** basta el interruptor —y rescata también a la caché simple—; frente a un proveedor **lento** o **intermitente** el interruptor nunca abre y sólo el desacople cumple. Debe redactarse esa distinción. | [Ver diseño detallado](Hoja-de-trabajo-semana-5#2-diseño-detallado-de-arquitectura) |
| Diseño detallado — interruptor de circuito | Se fija la **política por tasa sobre ventana deslizante** como decisión de diseño, con la evidencia del punto de sensibilidad 4. Se documenta que en el brazo adoptado el interruptor **no protege la latencia** sino el pool de conexiones y al proveedor. | ídem |
| Diseño detallado — coalescencia | Se incorpora `single-flight` al diseño de `:AdaptadorOF`, justificado por **saturación del pool** (101 invocaciones en vuelo sobre 40 sin ella). | ídem |
| Escenarios de calidad — `EC-LAT-09` | Se añade la **proporción de cotizaciones resueltas con valor de respaldo** como **segunda medida de respuesta**, junto al percentil. El experimento demuestra que el veredicto no se puede leer sólo sobre el eje de latencia. | [Ver escenarios](Escenarios-de-calidad-ajustados-hoja-de-trabajo) |
| Restricciones — `EC-LAT-07` | Se registra como **cumplida con el proveedor sano (al filo) e incumplida con el proveedor degradado**, y se documenta que esa es la razón de ser del desacople. | [Ver diseño del experimento](Diseno-experimento-HA-01) |
| Modelo de fallas del proveedor | Se añade **`intermitente`** como sexto estado y se declara que **`lento`** es el que materializa el estímulo de `EC-LAT-09` — `degradado`, con 820 ± 120 ms, es en la práctica una caída. | [Ver Anexo A](Diseno-experimento-HA-01) |

---

## 4. Plan de trabajo y tablero

> Se evidencia actualización del plan de trabajo y tablero en la plataforma seleccionada por el equipo: **Jira**.

- [SA — entregables](https://uniandes-team-proyecto.atlassian.net/jira/software/projects/SA/boards/2?filter=&groupBy=none)
- [SOLV — producto](https://uniandes-team-proyecto.atlassian.net/jira/software/projects/SOLV/boards/1/backlog?epics=visible)

> [!NOTE]
> **Trazabilidad pendiente de reconciliar en Jira:** `Estrategia-de-pruebas.md` asocia
> `EC-LAT-09` a **HA-07** mientras que el diseño del experimento lo asocia a **HA-01**.

---

## 5. Video con evidencias
