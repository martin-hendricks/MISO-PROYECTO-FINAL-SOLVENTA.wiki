# Hoja de trabajo semana 6

| | |
| --- | --- |
| **Proyecto** | Solventa — Aseguradora digital |
| **Elaboración** | Juan Acevedo, John Guerrero, Mauricio Rodriguez, Martin Romero |
| **Versión** | 1.0 |
| **Atributos priorizados** | **Escalabilidad** y **Latencia** (desempeño) |
| **Insumos** | Enunciado `MISW4501-202614-Proyecto.pdf` · [Hoja de trabajo semana 5](Hoja-de-trabajo-semana-5) |

> Consolidado de la semana 6.

## Índice

1. [Avance de la ejecución de los experimentos de arquitectura sobre validación de ASR](#1-avance-de-la-ejecución-de-los-experimentos-de-arquitectura-sobre-validación-de-asr)
   - [1.1 Avance en la ejecución de los experimentos que se realizaron para la validación de los ASR](#11-avance-en-la-ejecución-de-los-experimentos-que-se-realizaron-para-la-validación-de-los-asr)
   - [1.2 Avance del análisis de resultados y justificación de las decisiones de diseño frente a los ASR](#12-avance-del-análisis-de-resultados-y-justificación-de-las-decisiones-de-diseño-frente-a-los-asr)
2. [Avances del prototipo versión web/móvil](#2-avances-del-prototipo-versión-webmóvil)
   - [2.1 Avance de la versión web que incluye navegación a la funcionalidad definida](#21-avance-de-la-versión-web-que-incluye-navegación-a-la-funcionalidad-definida)
   - [2.2 Avance de la versión móvil que incluye navegación sobre la funcionalidad definida](#22-avance-de-la-versión-móvil-que-incluye-navegación-sobre-la-funcionalidad-definida)
   - [2.3 Implementación de condiciones de usabilidad (Accesibilidad, Localización, Internacionalización)](#23-implementación-de-condiciones-de-usabilidad-accesibilidad-localización-internacionalización)
3. [Documento de arquitectura ajustado](#3-documento-de-arquitectura-ajustado)
   - [3.1 Modelos de arquitectura y diseño ajustados conforme a los resultados de experimentación](#31-modelos-de-arquitectura-y-diseño-ajustados-conforme-a-los-resultados-de-experimentación)
4. [Plan de trabajo y tablero](#4-plan-de-trabajo-y-tablero)
5. [Video con evidencias](#5-video-con-evidencias)

---

## 1. Avance de la ejecución de los experimentos de arquitectura sobre validación de ASR

### 1.1 Avance en la ejecución de los experimentos que se realizaron para la validación de los ASR

> Experimentos diseñados en la [semana 5](Hoja-de-trabajo-semana-5#3-diseño-del-experimento-de-arquitectura).

| Experimento | ASR que valida | Montaje y carga ejecutada | Métricas medidas | % de avance | Evidencias |
|---|---|---|---|---|---|
| **HA-08** — Modelo de lectura de baja latencia para el estado de siniestro (CQRS con proyección materializada y caché) | `EC-LAT-11` — Latencia, prioridad (A,A) | Docker Compose con API de consulta (tres brazos: **A** lectura directa normalizada, **B** proyección materializada, **C** proyección + caché), proyector, simulador de eventos, PostgreSQL, Redis, Redpanda, Prometheus y Grafana. Dataset de 1.000.000 de siniestros. **20 corridas ejecutadas**: 9 contrabalanceadas (cuadrado latino, rampa 10→80 req/s), 8 de sensibilidad al TTL (0 s / 300 s, n=3 cada una), y 3 de alta carga (pico de 600 req/s). | p95, p50 y p99 extremo a extremo (k6); latencia interna del servicio; *hit-rate* de caché; lag de proyección; CPU y memoria por contenedor en serie; tasa de error y `dropped_iterations`. | **100 %** |  · [Diseño del experimento](Diseno-experimento-HA-08) <br> · [Informe del experimento](Informe-experimento-HA-08) <br> · [Informe detallado v2](Informe-resultados-HA-08-v2) <br> · [Implementación y datos crudos](https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/tree/main/experiments/ha-08-lectura-siniestro) |
| **HA-01** — Protección del presupuesto de latencia de la cotización embebida | `EC-LAT-01`, `EC-LAT-02` y `EC-LAT-09` — Latencia, prioridad (A,A); restricciones `EC-LAT-07` (≤ 120 ms por dependencia) y `EC-LAT-08` (timeout duro de 700 ms) | Montaje implementado y validado sintácticamente: `:MsCotización` con actualización oportunista de Open Finance, `:AdaptadorOF` con interruptor de circuito y aislamiento por proveedor, doble del proveedor con latencia log-normal, Toxiproxy para inyección de fallas y escenarios k6 de tráfico alto y bajo. **Sin corridas ejecutadas.** | _(diseñadas, no medidas)_ p95/p99 en el servicio, tasa de resolución con valor de respaldo, comportamiento del interruptor y *hit-rate* de `:CacheOF`. | **60 %** — implementación completa, ejecución pendiente |  · [Diseño del experimento](Diseno-experimento-HA-01) <br> · [Implementación](https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/tree/main/experiments/ha-01-cotizacion-openfinance) |

### 1.2 Avance del análisis de resultados y justificación de las decisiones de diseño frente a los ASR

**Análisis de resultados y justificación**

> Análisis completo del experimento HA-08 en el [**informe de resultados**](Informe-experimento-HA-08) (ficha, hipótesis, análisis y evidencias) y en el [informe detallado v2](Informe-resultados-HA-08-v2) (resultados por corrida, sensibilidad al TTL, sensibilidad a la carga y amenazas a la validez).

| Experimento | Resultado obtenido | Valor objetivo del ASR | ¿Cumple? | Justificación de la decisión de diseño |
|---|---|---|---|---|
| **HA-08** · brazo **A** (lectura directa, sin CQRS) | p95 = **7,86 ms** · 0 % de error | `EC-LAT-11`: p95 ≤ 150 ms | ✅ **Sí** — 19× de margen | La línea base **ya satisface el ASR**. La hipótesis HD-08.1 (que la lectura directa no alcanzaría el umbral) queda **refutada**. El dictamen se validó además con `shared_buffers` reducido 4× y el conjunto caliente dispersado físicamente: el p95 solo sube a 8,19 ms (+4,2 %), manteniendo 18× de margen. |
| **HA-08** · brazo **B** (proyección materializada) | p95 = **6,19 ms** · 0 % de error | `EC-LAT-11`: p95 ≤ 150 ms | ✅ **Sí** — 24× de margen | Es el brazo más rápido, pero la mejora sobre A (21 %) representa **< 1,2 % del umbral**: no es un argumento de *necesidad* frente a un ASR que A ya cumple. Su justificación válida es otra (ver §3.1): durante la corrida de alta carga, A impuso **~2,5× la carga de CPU sobre PostgreSQL** frente a B — es decir, B se justifica por **aislamiento de carga sobre el almacén transaccional**, no por latencia. |
| **HA-08** · brazo **C** (proyección + caché) | p95 = **6,72 ms** · *hit-rate* 7,6 % · 0 % de error | `EC-LAT-11`: p95 ≤ 150 ms | ✅ Cumple, pero **es 9 % peor que B** | HD-08.3 (el caché aporta mejora adicional) queda **refutada en la dirección contraria**. Con el *hit-rate* real, la mayoría de las peticiones pagan la serialización y escritura a Redis sin beneficiarse de un acierto. Subir el TTL a 300 s eleva el *hit-rate* a 32-33 % pero **empeora** el p95 (6,50 ms vs. 6,27 ms sin caché). **Se descarta C.** |
| **HA-08** · lag de proyección | p95 ≤ **50 ms** | HD-08.4: lag ≤ 2 s | ✅ **Sí** | La proyección asíncrona se mantiene acotada bajo carga concurrente de lectura y escritura (~5 eventos/s sostenidos durante toda la medición). |
| **HA-01** | _(sin corridas ejecutadas)_ | `EC-LAT-01`/`EC-LAT-02`: p95 ≤ 225 ms, p99 ≤ 475 ms en el servicio | ⏳ **Pendiente** | Montaje implementado y listo para ejecutar. El análisis de resultados se completará en la siguiente iteración. |

**Decisiones que merecen ser corregidas y/o revisadas**

| Decisión | Motivo | Acción (corregir / revisar) | Responsable |
|---|---|---|---|
| Adoptar CQRS con proyección materializada para `EC-LAT-11` | El experimento refuta que la separación del modelo de lectura sea **necesaria por latencia**: la línea base cumple con 19× de margen. La justificación válida que sí emerge de los datos es el **aislamiento de carga** sobre el almacén transaccional (~2,5× de CPU en PostgreSQL con el brazo A), un atributo que este experimento no midió directamente. | **Revisar** — mantener la proyección (brazo B) pero **re-justificarla por aislamiento de carga y margen de crecimiento**, no por latencia. Actualizar la tabla de tácticas y la vista funcional en consecuencia (§3.1). | Equipo de arquitectura |
| Incluir caché en memoria (Redis) en el camino de lectura del estado de siniestro | C resulta **9 % más lento que B** con el patrón de acceso ensayado. El costo está en la serialización y el `SET` tras cada fallo de caché, que supera el ahorro de los aciertos. Además introduce una ventana de carrera entre la invalidación del proyector y la escritura del brazo C que puede servir datos obsoletos hasta que expire el TTL. | **Corregir** — **descartar el caché** para este camino de lectura. Si se reintrodujera, sería obligatorio escribir de forma asíncrona y cerrar la carrera de invalidación. | Equipo de arquitectura |
| Escenario `EC-LAT-11` sin volumetría de negocio | El umbral de 150 ms está fijado, pero la **carga de operación regular** no está anclada a ninguna cifra de negocio (siniestros activos × consultas/siniestro/día × factor de pico). Sin ella, la conclusión «A es suficiente» no es falsable ni extrapolable a producción. | **Corregir** — definir la volumetría en el escenario de calidad antes de trasladar esta conclusión a la implementación. | Equipo de producto + arquitectura |
| Componentes de CQRS ausentes en las vistas publicadas | El proyector, la proyección y el caché de estado de siniestro **no aparecen** en la vista funcional ni en la de información de la semana 5, y `EC-LAT-11` no tiene tácticas asignadas en el catálogo de latencia. El resultado del experimento debe reflejarse en los modelos. | **Revisar** — ajustar las vistas conforme al dictamen (§3.1) y resolver la tensión sobre *staleness* del estado de siniestro entre §1.2.4 de la semana 5 y la hipótesis HD-08. | Equipo de arquitectura |
| Ejecución del experimento HA-01 | Implementación completa pero sin corridas. Los ASR `EC-LAT-01`, `EC-LAT-02` y `EC-LAT-09` siguen sin validación empírica. | **Revisar** — ejecutar el protocolo en la siguiente iteración. | Equipo de arquitectura |

---

## 2. Avances del prototipo versión web/móvil

### 2.1 Avance de la versión web que incluye navegación a la funcionalidad definida

- [Prototipo web](Prototipo-web-movil#2-prototipo-web)

### 2.2 Avance de la versión móvil que incluye navegación sobre la funcionalidad definida

- [Prototipo móvil](Prototipo-web-movil#3-prototipo-móvil)

### 2.3 Implementación de condiciones de usabilidad (Accesibilidad, Localización, Internacionalización)

- [Usabilidad · accesibilidad, localización e i18n](Prototipo-web-movil#4-usabilidad--accesibilidad-localización-e-i18n)

---

## 3. Documento de arquitectura ajustado

### 3.1 Modelos de arquitectura y diseño ajustados conforme a los resultados de experimentación

> **Los modelos se mantienen sin cambios respecto a la semana 5.** El experimento HA-08 refutó que CQRS fuera necesario para cumplir `EC-LAT-11` (la línea base sin separación de modelos ya alcanza el umbral con 19× de margen, ver [§1.2](#12-avance-del-análisis-de-resultados-y-justificación-de-las-decisiones-de-diseño-frente-a-los-asr)). Como las vistas publicadas **nunca incorporaron** el proyector, la proyección materializada ni el caché de estado —CQRS aparecía únicamente como hipótesis dentro del diseño del experimento, no como decisión adoptada en los modelos—, el resultado **no obliga a modificar ningún diagrama**: confirma la arquitectura vigente en lugar de cambiarla. Lo que sí queda pendiente es cerrar el hueco de trazabilidad que el experimento dejó al descubierto (última fila).

| Vista / modelo | Ajuste realizado conforme a la experimentación | Modelo actualizado |
|---|---|---|
| Vista funcional — componentes | **Sin cambios.** El modelo publicado resuelve la consulta de estado de siniestro con `:MsSiniestros` sobre `:DBSiniestros`, sin proyector ni almacén de proyección — que es exactamente el brazo **A** validado por el experimento. La réplica de `:DBSiniestros` se mantiene **pasiva** (fuera del camino de lectura), decisión que el resultado refuerza: no hace falta poner una copia a servir lecturas para cumplir la latencia. | [Ver modelo](Hoja-de-trabajo-semana-5#12-vista-funcional--modelo-de-componentes) |
| Vista de despliegue — AWS | **Sin cambios.** No se introducen nodos nuevos: el experimento descarta el caché en memoria para este camino de lectura (brazo C es 9 % más lento que B), por lo que no se agrega una instancia de Redis para el estado de siniestro ni un nodo para el proyector. | [Ver modelo](Hoja-de-trabajo-semana-5#13-vista-de-despliegue--aws) |
| Vista de información | **Sin cambios.** El modelo de datos conserva únicamente el esquema transaccional normalizado de siniestros. El esquema de lectura desnormalizado (`siniestros_r`) existía solo en el montaje del experimento y **no se promueve** al modelo, al no justificarse por latencia. | [Ver modelo](Hoja-de-trabajo-semana-5#14-vista-de-información) |
| Diseño detallado (tácticas y patrones) | **Ajuste pendiente de trazabilidad.** El catálogo de tácticas de latencia cubre hoy `EC-LAT-03` y `EC-LAT-05`, pero **no asigna tácticas a `EC-LAT-11`** pese a ser un ASR (A,A): el escenario se remitía al experimento como promesa a futuro. Con el dictamen ya disponible, corresponde registrar explícitamente que `EC-LAT-11` se satisface **sin tácticas de separación de modelo de lectura**, y dejar constancia de que la evidencia de aislamiento de carga (~2,5× de CPU sobre PostgreSQL en el brazo A) queda como insumo para un experimento futuro sobre ese atributo, no de latencia. | [Ver diseño detallado](Hoja-de-trabajo-semana-5#2-diseño-detallado-de-arquitectura) |

---

## 4. Plan de trabajo y tablero

> Se evidencia actualización del plan de trabajo y tablero en la plataforma seleccionada por el equipo: **Jira**.

- [SA — entregables](https://uniandes-team-proyecto.atlassian.net/jira/software/projects/SA/boards/2?filter=&groupBy=none)
- [SOLV — producto](https://uniandes-team-proyecto.atlassian.net/jira/software/projects/SOLV/boards/1/backlog?epics=visible)


