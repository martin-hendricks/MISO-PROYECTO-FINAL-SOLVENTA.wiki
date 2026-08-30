# 🎯 Tácticas y patrones — Escalabilidad y Latencia (v2)

| | |
| --- | --- |
| **Proyecto** | Solventa — Aseguradora digital |
| **ID** | VC-007 |
| **Versión** | 2.0 — *reemplaza a `Tacticas-y-patrones.md`* |
| **Atributos priorizados** | **Escalabilidad** y **Latencia** (desempeño) |
| **Diagrama de referencia** | `proyecto final solventa-despliegue - Page 1.png` — **modelo de componentes final adoptado por el equipo** |
| **Insumos** | Enunciado `MISW4501-202614-Proyecto.pdf` · `Hoja-de-trabajo.md` (objetivos y escenarios `EC-*`) · notebook **Arquitectura** · análisis de revisión del compañero |

> **Nota de versión.** La v1 de este documento se construyó sobre un modelo de componentes distinto. Este documento se ancla **exclusivamente** en el diagrama final adoptado.

---

## 1. Marco conceptual (notebook Arquitectura)

| Nivel | Qué es | Qué gobierna |
| --- | --- | --- |
| **Estilo arquitectónico** | Decisión de primer nivel y alto grado de abstracción. Establece vocabulario, reglas y lineamientos sobre la **topología** del modelo y su **semántica**. | Determina qué atributos de calidad quedan intrínsecamente favorecidos o desfavorecidos. |
| **Táctica arquitectónica** | Técnica que **modifica, refina y especializa** un estilo en puntos y componentes específicos. | Asegura la **respuesta y la medida de respuesta** estipuladas en un escenario de calidad. |
| **Patrón de diseño** | Solución conocida a un problema recurrente de estructuración y asignación de responsabilidades entre clases y objetos. | Conecta la táctica con el código. |

| Familia de modelos | Qué hace evidente | Elementos |
| --- | --- | --- |
| **Módulo** | Unidades de implementación (tiempo de desarrollo). | Clases, paquetes, capas; relaciones *usa a* / *depende de*. |
| **Componente y Conector (C&C)** | Ejecución en tiempo de corrida. | Componentes y **conectores** — el conector es el elemento determinante para el cumplimiento del atributo de calidad. |
| **Asignación** | Asignación de software a entidades del mundo real. | Despliegue (nodos), **concurrencia** (procesos/hilos), asignación de trabajo. |

**Catálogo de desempeño del curso.** *Desempeño* = habilidad de cumplir requerimientos de tiempo; se subdivide en **latencia** (tiempo entre evento y respuesta) y **escalabilidad** (incrementar la carga sin perjudicar los tiempos de respuesta).

| Familia I — control del acceso a recursos compartidos | Familia II — incremento y manejo de recursos disponibles |
| --- | --- |
| Manejo de la **prioridad de los eventos** | **Introducción de concurrencia** |
| **Limitar la respuesta a los eventos** | **Múltiples copias de computación** (horizontal) |
| **Incrementar la latencia de los recursos** | **Incrementar los recursos de computación** (vertical) |
| | **Múltiples copias de datos** |

Complementos citados por el material: **CQRS** (separación de responsabilidades entre comandos y consultas) y **utilización de un API gateway** — esta última catalogada como táctica de **disponibilidad** (ocultar localización e instancias, enmascarar fallas) con uso complementario en **seguridad**.

---

## 2. Inventario del diagrama final

| Bloque | Componentes tal como aparecen |
| --- | --- |
| Canales | `CanalSocios` · `ClienteWEB` · `ClienteMovil` · `OrigenTelemetria` |
| `:ApiGateway` | `APISocios` · `BFFWeb` · `BFFMovil` · `ApiTelemetria` · `:IDP` (colgando por debajo) |
| Backend — suelto | `:Consentimiento [db-consentimientos]` |
| **Dominio · Venta** | `:Cotizacion [db-cotizaciones]` · `:MotorRating` · `:Perfilamiento [db-perfilamiento]` · `:MotorRiesgo` · `:Suscripcion [db-suscripcion]` · `:Polizas [db-polizas]` · `:Pagos [db-pagos]` |
| **Dominio · Operación** | `:Siniestros [db-siniestros]` · `:Parametrico [reglas paramétricas]` · `:TopicTelemetria` · `:AdaptadorTelemetria` · `:AdaptadorKYC` |
| Integración | `CacheOF` · `AdaptadorOF` · `AdaptadorOD` · `CacheOD` · `:AdaptadorPasarela` |
| Asincronía | `:ColaPagos` · `:BusEventos` → `:Analitica` · `:Notificaciones` |
| Sistemas externos | `OpenFinance` · `OpenData` · `PasarelaDePago` · `FirmaElectronica` · `KycAmIdentidad` |

---

## 3. Revisión del análisis del compañero

### 3.1 Su tabla de tácticas (§2) contrastada con el catálogo del notebook

| # | Lo que propuso | Veredicto | Corrección / enriquecimiento |
| --- | --- | --- | --- |
| 1 | **Múltiples copias de datos** — `CacheOF`, `CacheOD` → Latencia | ✅ **Correcto.** Nombre exacto del catálogo, evidencia real en el diagrama. | Ampliar el atributo: además de latencia, **reduce la contienda sobre la persistencia**, así que también sostiene escalabilidad. Y es la táctica que resuelve `EC-LAT-09` (cotización con dependencia degradada, p95 ≤ 250 ms con valor de respaldo). *(Nota menor: escribe `CacheDD`/`AdaptadorDD`; en el diagrama son `CacheOD`/`AdaptadorOD`.)* |
| 2 | **Introducción de concurrencia (implícita)** — `BusEventos` desacoplando Pagos↔ColaPagos↔Siniestros↔Analitica/Notificaciones | ❌ **Nombre equivocado.** *Introducción de concurrencia* es habilitar ejecución paralela **dentro de un componente** (múltiples procesos o hilos). Un bus no hace eso. | Lo que describe es el **estilo publicador-suscriptor** (conector de mensajería asincrónica) ejerciendo la táctica **«limitar la respuesta a los eventos»**: responder de inmediato a la fuente y desacoplar el procesamiento pesado. La concurrencia real del diagrama está en otro lado: el **fan-out paralelo** de `:Perfilamiento` hacia `AdaptadorOF` y `AdaptadorOD`, y el grupo de consumidores de `:TopicTelemetria`. |
| 3 | **Múltiples copias de procesamiento (implícita)** — «cada ms-\* es un microservicio … el diagrama no lo muestra, no hay réplicas ni balanceador» | ✅ **Observación correcta**, ❌ **reproche mal dirigido**. | Las réplicas y el balanceador **no pertenecen al modelo C&C**: pertenecen al **modelo de asignación (despliegue)**. Que no aparezcan en un diagrama de componentes no es un defecto del diagrama, es la vista equivocada. La redacción correcta es: *"esta táctica debe evidenciarse en el modelo de despliegue; verificar que allí estén las réplicas y el balanceo"*. |
| 4 | **BFF (Backend for Frontend)** como táctica | ❌ **Nivel equivocado.** BFF es un **patrón** (tercera fila de la jerarquía estilo → táctica → patrón), no una táctica del catálogo de Bass. | Conservar el hallazgo, moverlo a la tabla de patrones. Y añadir el beneficio de **latencia** que omite: el BFF **agrega en el borde**, evitando que el cliente haga varios round-trips — eso sí entra en el presupuesto de `EC-LAT-05`. |
| 5 | **Retiro/aislamiento vía adaptador** — `AdaptadorOF`, `AdaptadorOD`, `AdaptadorPasarela`, `AdaptadorKYC`, `AdaptadorTelemetria` | ❌ **Nombre inventado que colisiona con una táctica real.** *«Retiro de la operación»* es táctica de **disponibilidad** (enmascaramiento de fallas: sacar de servicio el componente defectuoso) y no tiene relación con adaptadores. | La lectura de propósito es correcta (modificabilidad + integrabilidad + prepara degradación). Solo hay que renombrar: el **patrón** es **Adaptador / capa anticorrupción**, y la **táctica** del catálogo que ejerce es **«reducir el acoplamiento»**. Escenarios: `EC-MOD-05` y `EC-INT-03`. |
| 6 | **Cola como amortiguador (buffer)** — `:ColaPagos` → Disponibilidad | 🟡 **Mecanismo bien identificado, vocabulario ajeno al catálogo.** | «Buffer» no es vocabulario de Bass. En el catálogo: por el lado de latencia es **«limitar la respuesta a los eventos»**; por el lado de escalabilidad es **contrapresión** (`EC-ESC-03`). Su atribución a disponibilidad también se sostiene, pero por otra vía: la cola es lo que habilita **reintento idempotente** (`EC-DISP-05`, *exactamente una vez*). |

### 3.2 Tácticas del catálogo que su tabla omite

| Táctica omitida | Dónde está o dónde debería estar | Escenario que la exige |
| --- | --- | --- |
| **Utilización de un API Gateway** (disponibilidad + seguridad) | `:ApiGateway` — está en el diagrama y no aparece en su tabla | Enmascaramiento de fallas; reducción de superficie de ataque (`EC-SEG-07`) |
| **Manejo de la prioridad de los eventos** | `APISocios` (cuotas por socio) y `:BusEventos` (prioridad de pago paramétrico sobre analítica) | `EC-ESC-05` — el 100 % de los socios no infractores conserva su p95 |
| **Incrementar los recursos de computación** (vertical) | Nodos de `:MotorRating` y `:MotorRiesgo` | `EC-ESC-02` — capacidad ampliada ≤ 60 s |
| **Incrementar la latencia de los recursos** | Separación de pools online / batch para el reproceso de perfiles | *"Reprocesar ≥ 10 M de perfiles en < 2 h sin afectar la latencia del tráfico en línea"* (§6.2 del enunciado) |
| **CQRS** | Ausente — coincide con su hallazgo §3(a) | `EC-LAT-11` — p95 ≤ 150 ms de estado de siniestro |

### 3.3 Sus hallazgos sobre lo que el diagrama NO muestra (§3)

| | Hallazgo | Veredicto | Matiz / acción |
| --- | --- | --- | --- |
| **a** | **CQRS no es visible.** `:Siniestros` es una sola caja, sin `siniestros_w` / `siniestros_r`, sin proyector ni caché de lectura. | ✅ **Correcto y es el hallazgo más accionable.** | El diagrama efectivamente no representa la arquitectura que HA-08 quiere validar. Actualizarlo a: `:Siniestros`(comando) → `:BusEventos` → `:Proyector` → `:ProyeccionSiniestros` + `:CacheSiniestro`, con la API de consulta leyendo del lado derecho. Sin eso, `EC-LAT-11` (p95 ≤ 150 ms) no tiene sustento en la vista funcional. |
| **b** | **Ninguna táctica de disponibilidad está representada.** Cero heartbeat/ping-echo, cero redundancia, cero circuit breaker explícito. | ✅ **Correcto en lo esencial**, con una imprecisión. | «Cero» es exagerado: según el notebook, **el propio `:ApiGateway` es una táctica de disponibilidad** (oculta instancias y enmascara fallas) — está dibujado, solo que no anotado como tal. Lo que sí falta por completo: **componente de monitoreo** (ping-echo / heartbeat), **replicar el procesamiento** (redundancia activa/pasiva) y el **breaker anotado sobre `AdaptadorOF` / `AdaptadorOD` / `AdaptadorPasarela`**, que es exactamente donde el enunciado los exige. |
| **c** | **Priorización de eventos no aparece** (pago paramétrico vs. analítica no deberían tener la misma prioridad en `:BusEventos`). | ✅ **Correcto.** | Ampliar: el escenario que la exige con medida dura no es solo el bus, es `EC-ESC-05` — cuotas y aislamiento de carga **por socio** en `APISocios`. Hoy el gateway no tiene esa política dibujada. |
| **d** | **`:Consentimiento` está desconectado** de `:Cotizacion` / `:Suscripcion` / `:Perfilamiento`. | ✅ **Correcto — es una inconsistencia funcional, no estética.** | El componente aparece suelto en la parte superior del backend, sin conectores. `EC-LAT-03` es explícito: *"solicita el perfilamiento de un cliente **con consentimiento vigente**"*, y `EC-SEG-03` exige revocación efectiva ≤ 5 min, lo que obliga a que `:Perfilamiento` consulte consentimiento **en el camino crítico**. Eso tiene consecuencia de latencia: es un salto más dentro del presupuesto de 400 ms, y debe resolverse con caché de consentimiento o con verificación en el borde. |
| **e** | **`:IDP` cuelga del `:ApiGateway` sin interfaz etiquetada**, sin conector hacia los dominios para validar JWT. | ✅ **Correcto.** | El JWT se emite en `:IDP` y debe validarse en `BFFWeb` / `BFFMovil` / `APISocios`. Hoy esa relación es un conector sin nombre. Etiquetar `IAuth` / `IToken` y dibujar la validación en cada punto de entrada. |

### 3.4 Sus mejoras al experimento HA-08 (§4)

| | Propuesta | Veredicto |
| --- | --- | --- |
| **1** | Amenaza a la validez: el contrato de evento *event-carried state transfer* no está modelado; anexar al HA-08 un fragmento del modelo de componentes post-CQRS. | ✅ **Válido y de proceso.** La ficha promete una "vista funcional" que hoy no existe como artefacto. Es la misma acción que sale de §3(a): un solo cambio cierra ambos. |
| **2** | Vincular el punto de sensibilidad 1 al `:ColaPagos`: *¿por qué `:Pagos` sí tiene cola de amortiguación y `:Siniestros` no?* | ✅ **La mejor pregunta de su documento.** La asimetría es defendible —`:Pagos` mueve dinero y necesita durabilidad y reintento idempotente (`EC-DISP-05`); `:Siniestros` necesita **lectura** rápida (`EC-LAT-11`), que se resuelve con CQRS, no con cola— pero **hoy esa justificación no está escrita en ninguna parte**, y una asimetría no justificada es exactamente lo que un evaluador cuestiona. Redactarla como decisión con trade-off. |
| **3** | Añadir un cuarto punto de sensibilidad sobre throttling en `:ApiGateway`; contrasta *"incrementar la eficiencia de los recursos"* vs. *"limitar la respuesta a los eventos" (rate limiting)*. | 🟡 **Idea válida, dos nombres mal usados.** (i) *"Incrementar la eficiencia de los recursos"* **no está en el catálogo**; la que existe es *"incrementar los recursos de computación"*. (ii) ***"Limitar la respuesta a los eventos" no es rate limiting**: es responder de inmediato a la fuente y desacoplar el procesamiento pesado. El throttling en el gateway es **"manejo de la prioridad de los eventos"**. Con los nombres corregidos, el cuarto punto de sensibilidad sí vale la pena. |

### 3.5 Resumen del veredicto

**Se conserva:** las seis evidencias que señala existen realmente en el diagrama; los cinco hallazgos de §3 son todos correctos; los tres puntos de §4 son accionables.
**Se corrige:** cuatro de sus seis filas usan nombres que no pertenecen al catálogo del curso (filas 2, 4, 5 y 6), y una atribuye a la vista equivocada (fila 3). Ninguno es un error de fondo — son errores de vocabulario, que en esta materia son precisamente los que se califican.

---

## 4. Estilos arquitectónicos del diagrama final

| Estilo | Familia | Dónde vive | Favorece | Sacrifica |
| --- | --- | --- | --- | --- |
| **Microservicios** | C&C | `Dominio · Venta` y `Dominio · Operación` como unidades desplegables con almacén propio | Escalabilidad selectiva, modificabilidad | Latencia de red interna, consistencia distribuida |
| **Llamada-retorno sincrónico (N-niveles)** | C&C | `APISocios → :Cotizacion → :MotorRating` | **Baja latencia** y consistencia inmediata en el journey de venta | Acoplamiento temporal |
| **Publicador-suscriptor (EDA)** | C&C | `:BusEventos` → `:Analitica`, `:Notificaciones`; `:TopicTelemetria` → `:Parametrico` | **Escalabilidad**: absorbe picos con contrapresión, admite consumidores nuevos sin tocar productores | Consistencia eventual, idempotencia |
| **Capas + adaptadores** (anticorrupción) | Módulo | `AdaptadorOF`, `AdaptadorOD`, `:AdaptadorPasarela`, `:AdaptadorKYC`, `:AdaptadorTelemetria` | Modificabilidad e integrabilidad (`EC-MOD-05`, `EC-INT-03`) | Una indirección más por llamada |

> **Regla de reparto.** Es síncrono lo que el usuario espera mirando la pantalla (cotizar, perfilar, suscribir, emitir). Es asíncrono lo que puede converger después (notificar, analizar, conciliar, telemetría paramétrica). Esa frontera es la decisión que más pesa sobre latencia y escalabilidad a la vez.

---

## 5. Tácticas de LATENCIA sobre el diagrama final

| Táctica (nombre del catálogo) | Familia | Componente del diagrama | Escenario | Estado |
| --- | --- | --- | --- | --- |
| **Múltiples copias de datos** | II | `CacheOF`, `CacheOD` delante de `AdaptadorOF` / `AdaptadorOD` | `EC-LAT-09` — p95 ≤ 250 ms resolviendo con valor de respaldo | ✅ **Presente** |
| **Limitar la respuesta a los eventos** | I | `:Polizas` confirma y publica en `:BusEventos`; firma y notificación salen del camino crítico. `:ColaPagos` entre `:Pagos` y el flujo asíncrono | `EC-LAT-05` / `EC-LAT-06` — p95 ≤ 1,5 s · p99 ≤ 3 s | ✅ **Presente** |
| **Introducción de concurrencia** | II | Fan-out paralelo de `:Perfilamiento` hacia `AdaptadorOF` **y** `AdaptadorOD` | `EC-LAT-03` / `EC-LAT-04` — p95 ≤ 400 ms | 🟡 **Implícita** — el diagrama muestra ambos conectores pero no declara el paralelismo |
| **Manejo de la prioridad de los eventos** | I | `APISocios` (prelación de venta y siniestros); `:BusEventos` (paramétrico sobre analítica) | Protege `EC-LAT-01` durante `EC-ESC-01` | ❌ **Ausente** — coincide con §3(c) del compañero |
| **Incrementar la latencia de los recursos** | I | Pools separados online / batch para el reproceso de perfiles | *"sin afectar la latencia del tráfico en línea"* | ❌ **Ausente** |
| **CQRS** | — | Modelo de lectura de `:Siniestros` y `:Polizas` | `EC-LAT-11` — p95 ≤ 150 ms | ❌ **Ausente** — coincide con §3(a) |

**Aritmética que justifica la concurrencia.** `EC-LAT-07` fija ≤ 120 ms por dependencia externa y `EC-LAT-03` fija 400 ms para todo el perfilamiento. Invocar `AdaptadorOF` y `AdaptadorOD` en serie consume 240 ms de los 400; en paralelo, 120 ms. Es la única forma aritméticamente viable de cumplir el escenario, y por eso el paralelismo debe quedar **declarado**, no implícito.

**Respuesta a la pregunta 3 del enunciado** *(¿cómo se protege el presupuesto de latencia de la cotización cuando depende de Open Finance?)*: no con el `:ApiGateway` —que añade un salto—, sino porque `CacheOF` ya tiene el perfil y la llamada a `AdaptadorOF` es una **actualización oportunista**, no una dependencia bloqueante. `EC-LAT-08` corta a 700 ms y `:Cotizacion` resuelve con el respaldo.

---

## 6. Tácticas de ESCALABILIDAD sobre el diagrama final

| Táctica (nombre del catálogo) | Familia | Componente del diagrama | Escenario | Estado |
| --- | --- | --- | --- | --- |
| **Múltiples copias de computación** | II | Réplicas de `:Cotizacion` + `:MotorRating` como grupo, separadas de `:Perfilamiento` + `:MotorRiesgo` | `EC-ESC-01` — 500 → 50.000 cot/min sostenidas 30 min | 🟡 **Implícita** — pertenece al modelo de **asignación**, no al C&C (ver §3.1 fila 3) |
| **Incrementar los recursos de computación** | II | Nodos de `:MotorRating` / `:MotorRiesgo` (cómputo intensivo, poco estado) | `EC-ESC-02` — capacidad ampliada ≤ 60 s | 🟡 **Implícita** |
| **Múltiples copias de datos** | II | Réplicas de lectura de `db-polizas`, `db-siniestros`, `db-consentimientos` | Sostiene el p95 de lectura durante `EC-ESC-01` | ❌ **Ausente en el diagrama** (solo hay caché de terceros) |
| **Introducción de concurrencia + contrapresión** | II | `:AdaptadorTelemetria` → `:TopicTelemetria` → `:Parametrico` con grupo de consumidores | `EC-ESC-03` — ≥ 1.000.000 eventos en 10 min; `EC-ESC-04` — 100 % exactamente una vez | ✅ **Presente** (el topic absorbe; falta declarar el grupo de consumidores y la clave de idempotencia) |
| **Manejo de la prioridad de los eventos** (cuotas por socio) | I | `APISocios` con cuota y *rate limit* declarativos por socio | `EC-ESC-05` — el 100 % de los socios no infractores conserva su p95 | ❌ **Ausente** |
| **Incrementar la latencia de los recursos** (online/batch) | I | Pools dedicados para el reproceso de ≥ 10 M perfiles | §6.2 del enunciado | ❌ **Ausente** |

> **Por qué `:Cotizacion` y `:Perfilamiento` son componentes separados.** No es modularidad estética: sus curvas de carga no coinciden. `:Cotizacion` escala con la campaña de un socio (`EC-ESC-01`, pico inducido y previsible); `:Perfilamiento` escala con el cierre de mes de los bancos aliados (`EC-ESC-04` de latencia, pico de originación). Escalarlos juntos obliga a dimensionar por el máximo de ambos. **Esta es la justificación de fondo del estilo de microservicios en este caso**, y conviene que quede escrita.

---

## 7. Patrones de diseño que aterrizan las tácticas

| Patrón / principio | Componente del diagrama | Para qué |
| --- | --- | --- |
| **Fachada** (GoF) | `:ApiGateway` con `APISocios`, `BFFWeb`, `BFFMovil`, `ApiTelemetria` | Ocultar el subsistema de microservicios tras un punto de entrada simplificado (`EC-INT-04`) |
| **BFF** (patrón de canal) | `BFFWeb` y `BFFMovil` separados de `APISocios` | Contrato por canal; además **agrega en el borde**, evitando round-trips del cliente dentro del presupuesto de `EC-LAT-05` |
| **Adaptador / capa anticorrupción** (GoF + DIP) | `AdaptadorOF`, `AdaptadorOD`, `:AdaptadorPasarela`, `:AdaptadorKYC`, `:AdaptadorTelemetria` | Traducir cada proveedor al modelo canónico y contener su sustitución (`EC-MOD-05`, `EC-INT-03`) |
| **Mediador** (GoF) | `:BusEventos` | Concentrar la coordinación entre `Venta`, `Operación`, `:Analitica` y `:Notificaciones` sin dependencias directas |
| **Singleton** (GoF) | Pool de conexiones dentro de cada réplica de `:MotorRating` | Una sola instancia por proceso; evita que la concurrencia multiplique conexiones y reintroduzca la contienda que la táctica quería eliminar |
| **Experto** (GRASP) | `:MotorRiesgo` decide sobre el perfil; `:Parametrico` sobre el umbral | La decisión vive donde está la información: un salto de red menos en el camino crítico |
| **Alta Cohesión** (GRASP) | `:MotorRating` como única razón de cambio del precio | `EC-MOD-03` — desplegar el cambio sin tocar otros componentes |
| **Bajo Acoplamiento** (GRASP) | Interfaces provided/required entre componentes | Escalar un componente sin arrastrar a sus vecinos |
| **Creador** (GRASP) | `:Cotizacion` crea la oferta; `:Siniestros` crea la evidencia | Ciclo de vida coherente con el modelo de dominio |
| **SRP / OCP** (SOLID) | Un motor por decisión (`:MotorRating` ≠ `:MotorRiesgo`); puntos de extensión de ramo | `EC-MOD-01`, `EC-MOD-04` |
| **MVVM** | Clientes web y móvil | Desacoplar vista y modelo; reduce el trabajo en el hilo de UI y la latencia percibida |

---

## 8. Brechas del modelo — acciones sobre el diagrama

Ordenadas por impacto sobre los ASR de latencia y escalabilidad.

| # | Brecha | Acción sobre el diagrama | Escenario en riesgo |
| --- | --- | --- | --- |
| 1 | **CQRS ausente** | Añadir `:Proyector`, `:ProyeccionSiniestros` y `:CacheSiniestro`; la API de consulta lee del lado derecho | `EC-LAT-11` |
| 2 | **`:Consentimiento` sin conectores** | Conectar a `:Perfilamiento`, `:Cotizacion` y `:Suscripcion`, y decidir si la verificación va en el borde o con caché | `EC-LAT-03` (salto extra en 400 ms) y `EC-SEG-03` |
| 3 | **Cuotas por socio ausentes** | Anotar política de cuota y aislamiento en `APISocios` | `EC-ESC-05` |
| 4 | **Prioridad de eventos ausente** | Anotar prioridad en `:BusEventos`: paramétrico > notificación > analítica | `EC-ESC-03`, `EC-LAT-01` bajo pico |
| 5 | **Sin tácticas de disponibilidad anotadas** | Timeout + breaker sobre cada `Adaptador*`; componente de monitoreo; redundancia en el modelo de despliegue | `EC-LAT-08`, `EC-DISP-01`…`EC-DISP-07` |
| 6 | **`:IDP` sin interfaces** | Etiquetar `IAuth` / `IToken` y dibujar la validación de JWT en cada BFF | Coherencia con la sección de identidad |
| 7 | **Paralelismo de `:Perfilamiento` implícito** | Declarar el fan-out concurrente hacia `AdaptadorOF` / `AdaptadorOD` | `EC-LAT-03` / `EC-LAT-04` |
| 8 | **Réplicas y balanceo no evidenciados** | No corresponde al C&C: verificar y referenciar el **modelo de despliegue** | `EC-ESC-01`, `EC-ESC-02` |

---

## 9. Trade-offs asumidos

| Decisión | Se gana | Se sacrifica | Mitigación |
| --- | --- | --- | --- |
| Microservicios sobre monolito modular | Escalamiento selectivo por curva de carga | Latencia de red interna, complejidad operativa | Presupuesto de latencia por salto; evitar el *monolito distribuido* |
| `:BusEventos` para el flujo paramétrico | Absorción de picos; consumidores nuevos sin tocar productores | Consistencia eventual | Idempotencia por clave de evento (`EC-ESC-04`, `EC-DISP-05`) |
| `CacheOF` / `CacheOD` en el camino crítico | Presupuesto protegido ante terceros degradados | Decidir con datos vencidos | TTL por fuente + linaje de toda cotización degradada (`EC-SEG-06`) |
| `:ColaPagos` solo en `:Pagos`, no en `:Siniestros` | Durabilidad y reintento idempotente donde se mueve dinero | Asimetría que hoy no está justificada por escrito | Redactar la decisión: `:Pagos` necesita durabilidad; `:Siniestros` necesita **lectura** rápida, que se resuelve con CQRS (brecha 1), no con cola |
| `:ApiGateway` como punto único | Enmascaramiento de fallas, superficie de ataque reducida, cuotas por socio | Un salto extra en el camino crítico y un punto de congestión | Replicado y multi-zona; sin lógica de negocio en el gateway |

---

## 10. Cuadro resumen — Estilo / Táctica / Patrón

> **Cómo leer la columna Estado.** ✅ **Actual** = está en el diagrama de componentes tal como se adoptó. 🟡 **Implícita / diseño detallado** = la decisión existe pero su evidencia vive en otra vista (asignación/despliegue) o por debajo del nivel del modelo C&C; no es una brecha, es la vista equivocada para buscarla. ➕ **Propuesta** = **no está**; es una recomendación de este documento, trazada a la brecha correspondiente de §8.

| Estilo / Táctica / Patrón | Modelo donde está presente | Propósito | Estado en el diagrama |
| --- | --- | --- | --- |
| **Microservicios** (Estilo C&C) | Modelo C&C (`Dominio · Venta`, `Dominio · Operación`) y Modelo de Asignación (despliegue) | Permitir que cotización y perfilamiento escalen de forma independiente, cada uno con su propia curva de carga. | ✅ Actual |
| **Llamada-retorno sincrónico / N-niveles** (Estilo C&C) | Modelo C&C (`APISocios → :Cotizacion → :MotorRating`) | Sostener la baja latencia y la consistencia inmediata del journey de venta. | ✅ Actual |
| **Publicador-Suscriptor / EDA** (Estilo C&C) | Modelo C&C (`:BusEventos`, `:TopicTelemetria`, `:ColaPagos`) | Permitir el procesamiento asíncrono de eventos sin dependencias rígidas y admitir consumidores nuevos sin tocar productores. | ✅ Actual |
| **Capas + Adaptadores / Anticorrupción** (Estilo de Módulo) | Modelo de Módulo (`AdaptadorOF`, `AdaptadorOD`, `:AdaptadorPasarela`, `:AdaptadorKYC`, `:AdaptadorTelemetria`) | Organizar los módulos en niveles y contener el cambio de proveedor externo dentro de un solo módulo. | ✅ Actual |
| **Descomposición en Módulos** (Estilo de Módulo) | Modelo de Módulo (submódulos de `Dominio · Venta` y `Dominio · Operación`) | Dividir el sistema en módulos bien definidos, facilitando la mantenibilidad y la escalabilidad. | ✅ Actual |
| **Múltiples copias de datos** (Táctica de desempeño) | Modelo C&C (`CacheOF`, `CacheOD`) y Modelo de Asignación (réplicas de lectura) | Evitar la contienda sobre la persistencia y resolver la cotización con valor de respaldo cuando el tercero se degrada. | 🟡 Parcial — cachés sí; réplicas de lectura internas ➕ |
| **Múltiples copias de computación** (Táctica de escalabilidad) | Modelo de Asignación (réplicas de `:Cotizacion` y `:MotorRating`) | Distribuir la carga en nodos independientes para sostener el caudal de 50.000 cotizaciones/min. | 🟡 Implícita — evidenciar en despliegue |
| **Incrementar los recursos de computación** (Táctica de escalabilidad) | Modelo de Asignación (nodos de `:MotorRating` / `:MotorRiesgo`) | Ganar rendimiento por nodo y acortar la rampa de autoescalado a 60 s. | 🟡 Implícita — evidenciar en despliegue |
| **Introducción de concurrencia** (Táctica de desempeño) | Modelo de Asignación (concurrencia): fan-out de `:Perfilamiento`, consumidores de `:TopicTelemetria` | Invocar las fuentes externas en paralelo y drenar el rezago de eventos con múltiples consumidores. | 🟡 Implícita — declarar el fan-out |
| **Limitar la respuesta a los eventos** (Táctica de latencia) | Modelo C&C (`:BusEventos` tras `:Polizas`; `:ColaPagos` tras `:Pagos`) | Confirmar de inmediato a la fuente y sacar firma, notificación y conciliación del camino crítico. | ✅ Actual |
| **Manejo de la prioridad de los eventos** (Táctica de latencia) | Modelo C&C (políticas de `APISocios` y `:BusEventos`) | Dar prelación a venta y siniestros sobre analítica, y contener al socio que excede su cuota. | ➕ Propuesta (brecha 3 y 4) |
| **Incrementar la latencia de los recursos** (Táctica de latencia) | Modelo de Asignación (pools online vs. batch) | Dilatar el reproceso masivo de perfiles para no consumir el presupuesto del tráfico en línea. | ➕ Propuesta |
| **Utilización de un API Gateway** (Táctica de disponibilidad y seguridad) | Modelo C&C (`:ApiGateway`) | Ocultar la localización y disponibilidad de los microservicios, enmascarar fallas y concentrar el control de acceso. | ✅ Actual — falta anotarla como táctica |
| **Reducción del acoplamiento** (Táctica de modificabilidad) | Modelo de Módulo (interfaces provided/required; capa de adaptadores) | Contener el cambio de proveedor o de regla dentro de su propio módulo. | ✅ Actual |
| **Alta cohesión** (Táctica de modificabilidad · GRASP) | Modelo de Módulo (submódulos de cada dominio) | Mantener cada componente atado a un único propósito, evitando que asuma responsabilidades ajenas. | ✅ Actual |
| **Patrón: CQRS** (Táctica/patrón de desempeño) | Modelo C&C (modelo de lectura de siniestros — **por incorporar**) | Paralelizar las consultas e impedir que degraden el procesamiento de comandos. | ➕ Propuesta (brecha 1) |
| **Patrón: Fachada** (GoF) | Modelo C&C (`:ApiGateway`) | Ocultar el subsistema de microservicios tras un punto de entrada único y estable. | ✅ Actual |
| **Patrón: BFF** (patrón de canal) | Modelo C&C (`BFFWeb`, `BFFMovil` separados de `APISocios`) | Aislar el contrato de cada canal y agregar en el borde para evitar round-trips del cliente. | ✅ Actual |
| **Patrón: Adaptador + Inversión de dependencias** (GoF / SOLID) | Modelo de Módulo (capa `Adaptador*`) | Traducir cada proveedor externo al modelo canónico y permitir su sustitución sin tocar el dominio. | ✅ Actual |
| **Patrón: Mediador** (GoF) | Modelo C&C (`:BusEventos`) | Concentrar la coordinación entre dominios y consumidores, evitando dependencias directas entre ellos. | ✅ Actual |
| **Patrón: Experto** (GRASP) | Modelo de Módulo (`:MotorRiesgo`, `:Parametrico`) | Asignar la decisión al componente que posee el conocimiento, evitando saltos adicionales en el camino crítico. | 🟡 Diseño detallado — no observable en el C&C |
| **Patrón: Alta Cohesión** (GRASP) | Modelo de Módulo (`:MotorRating` como única razón de cambio del precio) | Que las responsabilidades de cada componente estén ligadas a un solo propósito. | 🟡 Diseño detallado — no observable en el C&C |
| **Patrón: Bajo Acoplamiento** (GRASP) | Modelo de Módulo (interfaces entre componentes) | Que escalar o cambiar un componente no obligue a redesplegar a sus vecinos. | ✅ Actual (interfaces del diagrama) |
| **Patrón: Singleton** (GoF) | Modelo de Asignación (pool de conexiones por réplica de `:MotorRating`) | Garantizar una única instancia del recurso compartido por proceso en ejecución. | 🟡 Diseño detallado — no observable en el C&C |
| **Patrón: MVVM** (Presentación) | Modelo de Módulo (clientes web y móvil) | Desacoplar la vista del modelo mediante *data binding*, reduciendo el trabajo en el hilo de UI. | 🟡 Diseño detallado — vista de los clientes |

---

### Fuentes

- Enunciado del caso: `files/MISW4501-202614-Proyecto.pdf` — §4 Ecosistema de integraciones, §6.1 Latencia, §6.2 Escalabilidad, §8 Decisiones de arquitectura, §9 Preguntas de discusión.
- [Hoja de trabajo](Hoja-de-trabajo) — objetivos 1 a 4 y escenarios de calidad `EC-*`.
- Modelo de componentes final: `proyecto final solventa-despliegue - Page 1.png`.
- Notebook **Arquitectura** (`resumen_arqui.txt`, `resumen_principios.txt`) — catálogo de estilos, tácticas y patrones.
- Análisis de revisión del compañero sobre el modelo de componentes y el experimento HA-08.
