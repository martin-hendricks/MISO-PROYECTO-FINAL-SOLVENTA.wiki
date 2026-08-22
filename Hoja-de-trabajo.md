# 📋 Hoja de trabajo

Hoja de trabajo con objetivos, restricciones y requisitos de calidad. Épicas e historias de usuario en la plataforma escogida (DevOps, Jira).

## Objetivos
<div style="font-size: 85%">

### Objetivo 1

| Criterio | Detalle del Objetivo |
| :--- | :--- |
| **Objetivo de negocio** | Alcanzar una cartera de 5 millones de pólizas activas |
| **Descripción del objetivo** | Lograr una base consolidada de 5 millones de pólizas activas mediante ventas directas y canales embebidos, soportando el alto volumen transaccional sin degradación de la experiencia de usuario. |
| **Tiempo de cumplimiento** | 36 meses |
| **Mejora esperada al negocio** | Crecimiento exponencial en el *Market Share*, consolidando el modelo de negocio masivo con un alto volumen de ingresos por primas. |
| **Cómo considera que pueda afectar la arquitectura del sistema este objetivo** | Afecta críticamente el **Desempeño (Escalabilidad)**. se deben aplicar tácticas de manejo de recursos como "mantener múltiples copias de procesamiento" e "introducción de concurrencia". Esto obliga a usar el patrón de **Microservicios** para escalar independientemente el dominio de pólizas. Estas decisiones definirán la *Vista de Concurrencia* y la *Vista de Despliegue* para distribuir la carga en múltiples nodos. |

### Objetivo 2

| Criterio | Detalle del Objetivo |
| :--- | :--- |
| **Objetivo de negocio** | Construir una red de más de 30 socios de distribución |
| **Descripción del objetivo** | Integrar a más de 30 aliados estratégicos (bancos, aerolíneas, e-commerce) exponiendo el catálogo y cotización a canales de terceros vía API de forma embebida. |
| **Tiempo de cumplimiento** | 36 meses |
| **Mejora esperada al negocio** | Reducción del costo de adquisición de clientes (CAC) y diversificación de los canales de venta. |
| **Cómo considera que pueda afectar la arquitectura del sistema este objetivo** | Impacta fuertemente la **Facilidad de Integración**, la **Facilidad de Modificación** y la **Seguridad**. Arquitectónicamente, exige un **API Gateway** para aislar las peticiones. Para facilitar la modificación, requerimos un "bajo acoplamiento" entre los componentes internos y los socios externos mediante el uso de interfaces (APIs). Además, requerirá aplicar tácticas de seguridad como la "autenticación" y "autorización" de cada socio mediante tokens o certificados. |

### Objetivo 3

| Criterio | Detalle del Objetivo |
| :--- | :--- |
| **Objetivo de negocio** | Expandir la operación a México, Chile y Perú |
| **Descripción del objetivo** | Habilitar la plataforma *core* para operar en tres nuevos países, adaptando el sistema a las normativas locales de *Open Finance* y protección de datos, sin afectar el núcleo del sistema. |
| **Tiempo de cumplimiento** | 36 meses |
| **Mejora esperada al negocio** | Diversificación del riesgo geográfico y aumento drástico del mercado total direccionable (TAM). |
| **Cómo considera que pueda afectar la arquitectura del sistema este objetivo** | Tensiona la **Facilidad de Modificación**. En entornos de alta demanda transaccional sabemos que cada cambio regulatorio no puede romper el *core*. Se sugiere lograr esto buscando "mantener una alta cohesión" en los componentes y reduciendo el acoplamiento. Se requiere una modularidad estricta (ej. **Arquitectura Hexagonal**) para aislar las adaptaciones de pasarelas de pago y entidades locales en adaptadores específicos sin tocar la lógica de negocio central. |

### Objetivo 4

| Criterio | Detalle del Objetivo |
| :--- | :--- |
| **Objetivo de negocio** | Sostener un ratio combinado saludable soportado por suscripción basada en datos |
| **Descripción del objetivo** | Mantener la rentabilidad mediante la automatización de la evaluación de riesgos y fijación de precios en tiempo real, enriqueciendo el perfil del cliente con datos de *Open Data* y *Open Finance*. |
| **Tiempo de cumplimiento** | 36 meses |
| **Mejora esperada al negocio** | Reducción significativa del fraude, control de la siniestralidad y optimización de márgenes operativos. |
| **Cómo considera que pueda afectar la arquitectura del sistema este objetivo** | Afecta la **Latencia**. Al depender de fuentes externas impredecibles, es necesario aplicar tácticas como "ocultar los microservicios mediante el uso de una API Gateway" para enmascarar fallas. Para el procesamiento de datos asíncrono y la trazabilidad de decisiones actuariales, se sugiere utilizar una **Arquitectura Orientada a Eventos** (*Event Sourcing*), aislando las consultas complejas de los comandos de suscripción, aplicando el patrón **CQRS** para no bloquear los hilos principales. |

</div>




## Restricciones de negocio

### Restricción de Negocio 1: Greenfield (sin sistemas heredados)

| Restricciones de negocio | |
| --- | --- |
| **Descripción de la restricción** | Solventa nace en 2026 sin sistemas heredados. No existe un core asegurador, un modelo de datos previo ni integraciones internas que reutilizar. El diseño parte desde cero. |
| **Usuario que expresa esta restricción** | CEO / Junta directiva, CTO / Arquitectura. |
| **Justificación para esta restricción** | El caso impone un modelo *fintech* greenfield. Quedan cerradas las estrategias brownfield (reuso de un core existente, *strangler* sobre un monolito legado o migración incremental desde un sistema anterior). |
| **Cómo considera que pueda afectar la arquitectura del sistema esta restricción** | Obliga a elegir y justificar estilo, persistencia y fronteras sin anclarse a un sistema previo. Toda la complejidad operable debe caber en el equipo actual; no se hereda operación, datos históricos ni conocimiento de un core antiguo. |

### Restricción de Negocio 2: Equipo reducido y evolución organizacional

| Restricciones de negocio | |
| --- | --- |
| **Descripción de la restricción** | El equipo es reducido (4 personas en el ciclo de arquitectura) y el sistema debe poder crecer con el negocio. La complejidad organizacional aumenta con la escala, pero no está disponible el día uno. |
| **Usuario que expresa esta restricción** | CEO / Junta directiva, CTO / Arquitectura, Equipos de desarrollo. |
| **Justificación para esta restricción** | Un diseño que exija muchos equipos, un área SRE dedicada o un proceso de release pesado no es operable al inicio. La arquitectura debe ser evolutiva, no presuponer la organización de los 36 meses. |
| **Cómo considera que pueda afectar la arquitectura del sistema esta restricción** | Favorece una modularidad que permita crecer el equipo después, sin exigir esa organización al arranque. Limita el número de desplegables y la carga operativa que el equipo de 4 personas puede sostener. |

## Restricciones de tecnología

### Restricción de Tecnología 1: Infraestructura exclusiva en nube pública

| | |
| --- | --- |
| **Descripción de la restricción** | El sistema se diseña, construye y ejecuta en una plataforma de nube pública (AWS, GCP o Azure). Queda prohibida la infraestructura física local (*on-premises*) y los servidores dedicados tradicionales. |
| **Usuario que expresa esta restricción** | CEO / Junta directiva, CTO / Arquitectura. |
| **Justificación para esta restricción** | El caso impone *nube primero* como decisión ya tomada. Cierra el espacio de diseño on-premises. La elasticidad, el multi-zona y el autoescalado no forman parte de esta restricción: son requisitos de **escalabilidad**. |
| **Cómo considera que pueda afectar la arquitectura del sistema esta restricción** | Impide dimensionar un data center propio o un core en servidores dedicados. El proveedor de nube queda como premisa de despliegue; las metas medibles de capacidad se especifican en los escenarios de calidad, no aquí. |

### Restricción de Tecnología 2: Stack de implementación ya decidido

| | |
| --- | --- |
| **Descripción de la restricción** | El dominio se implementa en Python. El cliente web se implementa en Angular. El cliente móvil se implementa en Android / Kotlin. No se introduce un segundo runtime de negocio ni se unifica web y móvil en un único cliente híbrido. |
| **Usuario que expresa esta restricción** | CTO / Arquitectura, Equipos de desarrollo. |
| **Justificación para esta restricción** | El caso no prescribe estilo arquitectónico, pero el equipo ya fijó el stack de entrega. Esa decisión cierra alternativas (otro backend, solo web responsiva, o un único cliente híbrido) y no es un atributo de calidad. |
| **Cómo considera que pueda afectar la arquitectura del sistema esta restricción** | Acota librerías, empaquetado y pipeline a ese stack. Cómo se exponen las APIs a cada canal (API única vs. BFF) y las capacidades de cámara, biometría u offline son requisitos funcionales o de integración, no esta restricción. |

## Requisitos de calidad

Cada escenario usa **un entorno** y **una sola medida de respuesta**. La latencia no se mezcla con la escalabilidad. La disponibilidad (RTO/RPO, % de uptime) no aplica a este curso.

### 6.1 Latencia

| Escenario | Estímulo | Respuesta medible |
| --- | --- | --- |
| **Cotización embebida** | Socio pide cotización en horario pico. | p95 ≤ 250 ms extremo a extremo. |
| **Perfilamiento en línea (vida hipotecario)** | Se dispara el perfilamiento con Open Data / Open Finance. | p95 ≤ 400 ms. |
| **Suscripción y emisión automática** | El cliente acepta la oferta. | p95 ≤ 1,5 s. |
| **Presupuesto por dependencia externa** | Cada llamada a un tercero (KYC, datos, pago). | ≤ 120 ms por dependencia. |
| **Dependencia degradada** | Un proveedor supera 700 ms o falla. | El journey de cotización se completa en p95 ≤ 250 ms con caché o valor por defecto. |
| **Consulta de póliza y estado de siniestro** | Cliente o socio consulta el estado. | p95 ≤ 150 ms. |

### 6.2 Escalabilidad

| Escenario | Estímulo | Respuesta medible |
| --- | --- | --- |
| **Campaña masiva de socio** | Un socio lanza una promoción; el tráfico crece 100×. | 50.000 cotizaciones/min sostenidas. |
| **Originación hipotecaria a fin de mes** | Pico de cierres de crédito de varios bancos aliados. | ≥ 20.000 perfilamientos + ofertas de vida hipotecario/hora. |
| **Evento paramétrico masivo** | Un evento climático dispara pólizas paramétricas. | ≥ 1.000.000 de eventos absorbidos en 10 min. |
| **Reprocesamiento de perfiles (batch)** | Se recalculan perfiles con nuevas fuentes de Open Data. | ≥ 10 M de perfiles en < 2 h. |
| **Crecimiento del ecosistema de socios** | Se pasa de 5 a 50 socios de distribución. | 50 socios concurrentes con cuota propia. |
| **Expansión a nuevo país** | Se habilita un mercado nuevo. | Onboarding de país en ≤ 4 semanas. |

## Recorridos críticos y priorización del MVP

Los seis recorridos del caso (PDF §5.1) son el hilo funcional del backlog. El inventario en Jira trata hoy cada ítem como *Medium*; el orden de trabajo hacia el MVP del curso no es ese. El MVP se implementa en **7 semanas**: primero el núcleo de negocio (recorridos 1 y 2), en paralelo las HA de **latencia** y **escalabilidad** sobre ese núcleo, y un corte delgado de siniestro. El resto (seguridad, modificación, integración y canales que no cierran la venta) queda después de la semana 7.

Un equipo de 4 personas no puede entregar los seis recorridos a calidad de producción. El MVP es un **corte vertical** que demuestra la promesa de Solventa y los dos ejes de calidad que aplican en este curso (latencia y escalabilidad). Disponibilidad (RTO/RPO, % de uptime) y las antiguas HA de pérdida de zona / cero downtime quedan fuera.

**El MVP está hecho cuando** un socio o un asesor puede **cotizar → aceptar → emitir** una póliza, el cliente puede **verla**, y se evidencia cotización en p95 ≤ 250 ms (HA-01) más escala de campaña (HA-07). Siniestros y Open Finance entran como cortes delgados, no como producto completo.

### Recorridos (PDF §5.1)

| # | Recorrido | Qué recorre | En el MVP | Profundidad |
| --- | --- | --- | --- | --- |
| 1 | **Cotización embebida** | Un socio pide cotización desde su canal; Solventa combina rating y señales y devuelve precio en tiempo real. | **Must** | Recorrido completo: API embebida + web. |
| 2 | **Suscripción y emisión** | El cliente acepta; se ejecuta la suscripción automática, se cobra la prima (stub/idempotente), se firma y se emite la póliza. | **Must** | Decisión automática + póliza emitida; pago en *stub* con clave de idempotencia. |
| 3 | **Siniestro asistido** | El cliente reporta; se evalúa, se aprueba y se paga o se enruta a un perito. | **Should** (delgado) | Aviso + estado; sin mapa de prestadores ni red de peritos. |
| 4 | **Siniestro paramétrico automático** | Un evento externo (clima, vuelo) dispara el pago sin intervención humana. | Después del MVP | Un tipo de evento; no la ingesta de 1.000.000 de eventos (HA-08). |
| 5 | **Perfilamiento y oferta de vida hipotecario** | En la originación del crédito se enriquece el perfil con Open Data / Open Finance y se genera una oferta personalizada. | Después del MVP (spike en el MVP) | Adaptadores simulados + timeout y *fallback* (HA-02, HA-03, HA-04); sin agregador real. |
| 6 | **Gestión del ciclo de vida** | Renovaciones, modificaciones, cancelaciones, reportes al regulador y a reaseguradoras. | Después del MVP | Consulta de póliza/siniestro sí (HA-20); renovar / cancelar / reportes no. |

### Épicos en el MVP

| Épico | Clave | Rol en las 7 semanas |
| --- | --- | --- |
| **E6** Core rating / suscripción / emisión | SOLV-15 | Núcleo de los recorridos 1 y 2. |
| **E5** Plataforma de integración (gateway + BFF) | SOLV-13 | API embebida, contratos web/móvil, auth. |
| **E1** Cliente web — venta y gestión | SOLV-14 | Canal completo de cotizar → emitir y consulta. |
| **E8** Fundaciones y DevOps | SOLV-19 | Repos, nube y evidencia de carga (HA-07). |
| **E4** Cliente móvil — identidad y consulta | SOLV-8 | Onboarding mínimo y ver la póliza. |
| **E3** Cliente móvil — siniestros | SOLV-7 | Corte delgado del recorrido 3 (aviso + estado). |
| **E2** Cliente web — back-office | SOLV-16 | Una pantalla para evaluar/aprobar el aviso. |
| **E7** Open Finance | SOLV-18 | Solo adaptadores simulados (spike HA-02 / HA-04). |

Fuera de las 7 semanas: cobertura total de UI (SOLV-76), back-office de socios, tableros, biometría, offline, mapa de prestadores, reportes al regulador y HA-08 / HA-10–14 / HA-16–17 / HA-26–28 / HA-30–33.

### Plan de 7 semanas

El MVP se implementa en **7 semanas**, no por oleadas. Cada semana cierra un incremento demostrable. El equipo de 4 personas reparte en paralelo núcleo (E6), borde (E5), un canal (E1 o E4/E3) y evidencia de HA (E8).

| Semana | Incremento | Recorridos | Épicos | HA en alcance | Criterio de salida |
| --- | --- | --- | --- | --- | --- |
| **1** | Plataforma mínima: repos, contrato de API, esqueleto hexagonal y auth. | Enabler | **E8**, **E5**, **E6** | **HA-03** (diseño del presupuesto por dependencia; aún no se mide en prod) | Un servicio de cotización vacío responde detrás del gateway con JWT; web y móvil tienen contrato BFF versionado. |
| **2** | Cotización embebida de extremo a extremo. | **1** | **E6**, **E5**, **E1** | **HA-01**, **HA-15** | Socio o asesor obtiene un precio en firme por API y por web; un socio se da de alta por configuración. |
| **3** | Suscripción y emisión automática. | **1 → 2** | **E6**, **E1**, **E4** | **HA-05** | El cliente acepta, queda una póliza emitida; pago en *stub* con clave de idempotencia; onboarding mínimo (sin biometría). |
| **4** | Presupuesto de latencia y degradación. | **1**, **5** (spike) | **E6**, **E5**, **E7**, **E8** | **HA-01**, **HA-03**, **HA-04**, **HA-02** (spike) | Cotización en p95 ≤ 250 ms; cada salida ≤ 120 ms con corte a 700 ms; si Open Finance falla, se responde con caché o valor por defecto. Adaptadores de perfilamiento **simulados**. |
| **5** | Consulta de póliza y siniestro delgado. | **3** (delgado), **6** (solo consulta) | **E4**, **E1**, **E3**, **E2** | **HA-20** | Cliente ve la póliza (web y móvil) en p95 ≤ 150 ms; reporta un siniestro (una foto); operador aprueba o rechaza en back-office. Sin mapa de prestadores. |
| **6** | Escala de campaña y aislamiento por socio. | **1** | **E6**, **E5**, **E8** | **HA-07**, **HA-09** | 50.000 cotizaciones/min sostenidas (o evidencia del techo alcanzado y el trade-off); cuota por socio respetada con al menos dos tenants. |
| **7** | Cierre del MVP: integración, evidencia y demo. | **1 + 2 + 3** delgado | **E1**, **E4**, **E3**, **E6**, **E8** | **HA-01**, **HA-05**, **HA-07**, **HA-20** (cierre) | Recorrido demo **cotizar → aceptar → emitir → ver póliza → aviso de siniestro**; informe de p95 de cotización y de escala de campaña. |

### Correlación recorrido · épico · HA

| Recorrido | Épicos que lo construyen | HA en las 7 semanas | HA o alcance después de la semana 7 |
| --- | --- | --- | --- |
| 1. Cotización embebida | **E6**, **E5**, **E1** | HA-01, HA-03, HA-04, HA-07, HA-09, HA-15 | — |
| 2. Suscripción y emisión | **E6**, **E1**, **E4** | HA-05 | Firma y recaudo reales; HA-12 (reglas en caliente) |
| 3. Siniestro asistido | **E3**, **E2**, **E4** | HA-20 (estado) | Enrutamiento a prestadores; evidencia rica; geo |
| 4. Paramétrico automático | — | — | **E3**/**E1** vistas; **HA-08** |
| 5. Vida hipotecario / Open Finance | **E7** (stubs) | HA-02, HA-03, HA-04 (spike) | HA-17, HA-31, HA-32; fuentes reales |
| 6. Ciclo de vida | **E1**, **E4** (consulta) | HA-20 | HA-26, HA-27, HA-33; renovación / cancelación / reportes |

## Backlog de arquitectura

Historias de arquitectura según la plantilla del curso: *Como [Fuente], cuando [Estímulo] dado que [Ambiente] quiero [función] para [Respuesta]. Esto debe suceder [Medida].* Una fuente, un estímulo, un ambiente y una medida (salvo escalabilidad, que admite volumen y ventana). El bloque **Decide** es la hipótesis de diseño, no el requisito.

**Núcleo** — escenarios 6.1 y 6.2: HA-01 a HA-05, HA-07 a HA-09, HA-20, HA-31 a HA-33.

**Complemento** — seguridad, modificación e integración (PDF §6.4–6.6): HA-10 a HA-17, HA-26 a HA-28, HA-30.

**Fuera de este backlog.** Disponibilidad no aplica: la antigua HA de pérdida de zona (RTO/RPO) y HA-06 (cero downtime) quedan excluidas; el ID **HA-05** se reutiliza para suscripción y emisión. HA-18, HA-19 y HA-21 a HA-25 son historias de canal (SOLV). HA-29 nace de disponibilidad (recaudo 99,99%). HA-34 a HA-43 son tácticas (hexagonal, EKS, CQRS, Kafka, BFF) y viven en Decide / spikes, no aquí.

| ID | Historia | Eje | Medida |
|---|---|---|---|
| HA-01 | Cotización embebida | Latencia | p95 ≤ 250 ms |
| HA-02 | Perfilamiento en línea | Latencia | p95 ≤ 400 ms |
| HA-03 | Presupuesto por dependencia | Latencia | ≤ 120 ms |
| HA-04 | Dependencia degradada | Latencia | p95 ≤ 250 ms del journey |
| HA-05 | Suscripción y emisión automática | Latencia | p95 ≤ 1,5 s |
| HA-07 | Campaña masiva de socio | Escalabilidad | 50.000 cotizaciones/min |
| HA-08 | Evento paramétrico masivo | Escalabilidad | ≥ 1.000.000 eventos / 10 min |
| HA-09 | 50 socios con cuota | Escalabilidad | 50 socios concurrentes con cuota |
| HA-10 | Revocación de consentimiento | Seguridad | ≤ 5 min |
| HA-11 | Reconstrucción de decisiones | Seguridad | 100% reconstruibles |
| HA-12 | Cambio aislado de rating | Modificación | Sin redespliegue del resto |
| HA-13 | Nuevo ramo | Modificación | ≤ 2 semanas-equipo |
| HA-14 | Sustitución de proveedor | Modificación | Cero cambios en consumidores |
| HA-15 | Alta de socio embebido | Integración | ≤ 1 semana |
| HA-16 | Evolución de API | Integración | Cero redespliegues forzados |
| HA-17 | Nueva fuente Open Data | Integración | Cero impacto en consumidores |
| HA-20 | Consulta de póliza y siniestro | Latencia | p95 ≤ 150 ms |
| HA-26 | Reportes regulador / reaseguro | Integración | Cero cambios en el núcleo |
| HA-27 | Cambio regulatorio | Modificación | ≤ 2 semanas-equipo |
| HA-28 | Consumo analítico | Integración | Cero cambios en productores |
| HA-30 | Ataque o fraude en línea | Seguridad | Detección y bloqueo ≤ 1 s |
| HA-31 | Originación hipotecaria | Escalabilidad | ≥ 20.000/hora |
| HA-32 | Reprocesamiento de perfiles | Escalabilidad | ≥ 10 M en < 2 h |
| HA-33 | Habilitación de un país | Escalabilidad | ≤ 4 semanas |

## HA-01 · Presupuesto de latencia en cotización embebida

> Como socio de distribución, cuando solicito una cotización vía API dado que es horario pico, quiero recibir el precio en firme para mostrarlo en el recorrido de compra del cliente. Esto debe suceder en p95 ≤ 250 ms extremo a extremo.

| Parte | Contenido |
|---|---|
| Fuente | Socio de distribución |
| Estímulo | Solicitud de cotización vía API |
| Artefacto | Motor de rating y orquestador de cotización |
| Entorno | Horario pico |
| Respuesta | Se devuelve precio en firme |
| Medida | p95 ≤ 250 ms extremo a extremo |

**Decide:** si el rating se ejecuta síncrono en línea o sobre valores precalculados; qué se cachea y con qué frescura; cuántos saltos de red admite el recorrido.

---

## HA-02 · Perfilamiento en línea con fuentes externas

> Como cliente en originación de crédito, cuando se dispara el perfilamiento con Open Data / Open Finance dado que opero en línea con consentimiento vigente, quiero un perfil de riesgo y un precio personalizado para seguir en el mismo flujo. Esto debe suceder en p95 ≤ 400 ms.

| Parte | Contenido |
|---|---|
| Fuente | Cliente con consentimiento |
| Estímulo | Se dispara el perfilamiento |
| Artefacto | Motor de perfilamiento y capa de integración externa |
| Entorno | Operación en línea |
| Respuesta | Perfil de riesgo y precio personalizado |
| Medida | p95 ≤ 400 ms |

**Decide:** paralelización de llamadas salientes; materialización previa de señales; particionamiento del cálculo entre línea y lote.

---

## HA-03 · Aislamiento del presupuesto por dependencia

> Como orquestador del journey, cuando invoco una dependencia externa dado que la operación es normal, quiero que esa llamada respete su presupuesto para no comerse la latencia del recorrido. Esto debe suceder en ≤ 120 ms por dependencia.

| Parte | Contenido |
|---|---|
| Fuente | Orquestador del journey |
| Estímulo | Llamada saliente a un tercero |
| Artefacto | Adaptador de integración |
| Entorno | Operación normal |
| Respuesta | La llamada termina o se corta al presupuesto |
| Medida | ≤ 120 ms por dependencia |

**Decide:** ubicación del control de timeout (adaptador, gateway o malla de servicios); política de reintentos y su costo en el presupuesto total.

---

## HA-04 · Degradación ante caída de fuente externa

> Como socio de distribución, cuando un proveedor de Open Finance supera 700 ms o falla dado que estoy cotizando en horario pico, quiero completar la cotización con perfil cacheado o valor por defecto para no perder la venta. Esto debe suceder en p95 ≤ 250 ms.

| Parte | Contenido |
|---|---|
| Fuente | Proveedor de Open Finance / Open Data |
| Estímulo | El proveedor supera 700 ms o falla |
| Artefacto | Adaptador de integración y caché de perfil |
| Entorno | Horario pico |
| Respuesta | Cotización con caché o valor por defecto, marcada como decisión degradada |
| Medida | p95 ≤ 250 ms del journey de cotización |

**Decide:** circuit breakers y su umbral de apertura; política de caché y frescura aceptable; qué valores por defecto son actuarialmente admisibles.

---

## HA-05 · Suscripción y emisión automática

> Como cliente asegurado, cuando acepto la oferta dado que la suscripción es automática, quiero la decisión y la póliza emitida para quedar cubierto en el mismo flujo. Esto debe suceder en p95 ≤ 1,5 s.

| Parte | Contenido |
|---|---|
| Fuente | Cliente asegurado |
| Estímulo | Acepta la oferta |
| Artefacto | Motor de suscripción y emisión |
| Entorno | Suscripción automática |
| Respuesta | Decisión + póliza emitida |
| Medida | p95 ≤ 1,5 s |

**Decide:** qué debe ser síncrono (decisión y emisión) frente a lo que puede diferirse (documentos, notificación); presupuesto de las dependencias de firma y pago dentro de los 1,5 s.

---

## HA-07 · Absorción de pico por campaña de socio

> Como socio de distribución, cuando lanzo una promoción y el tráfico de cotización crece 100× dado que el pico no estaba anunciado, quiero que el sistema sostenga las cotizaciones para convertir la campaña en ventas. Esto debe suceder a 50.000 cotizaciones/min sostenidas.

| Parte | Contenido |
|---|---|
| Fuente | Socio de distribución |
| Estímulo | El tráfico de cotización crece 100× |
| Artefacto | Servicio de cotización y su infraestructura |
| Entorno | Pico no anunciado |
| Respuesta | El sistema sostiene el volumen de cotización |
| Medida | 50.000 cotizaciones/min sostenidas |

**Decide:** qué componentes escalan de forma independiente; disparadores y ventana del autoescalado; capacidad mínima caliente frente al costo de infraestructura ociosa.

---

## HA-08 · Ingesta masiva de eventos paramétricos

> Como fuente de telemetría climática, cuando un evento dispara pólizas paramétricas en masa dado que el pico es extremo, quiero que los eventos se absorban con contrapresión para que cada asegurado entre al pago automático. Esto debe suceder con ≥ 1.000.000 de eventos absorbidos en 10 min.

| Parte | Contenido |
|---|---|
| Fuente | Fuente de telemetría / clima |
| Estímulo | Un evento dispara pólizas paramétricas en masa |
| Artefacto | Canal de eventos y procesador de siniestros paramétricos |
| Entorno | Pico extremo |
| Respuesta | Se absorben los eventos con contrapresión |
| Medida | ≥ 1.000.000 de eventos absorbidos en 10 min |

**Decide:** mensajería asíncrona y garantías de entrega; particionamiento del flujo; idempotencia en el consumo y manejo de duplicados.

---

## HA-09 · Aislamiento de carga por socio

> Como socio de distribución, cuando opero junto a hasta 49 socios más dado que la operación es normal, quiero que mi cuota se respete para que otro canal no sature el mío. Esto debe suceder con 50 socios concurrentes, cada uno dentro de su cuota.

| Parte | Contenido |
|---|---|
| Fuente | Socio de distribución |
| Estímulo | Hasta 50 socios concurrentes consumen la API |
| Artefacto | Gateway de APIs de socios |
| Entorno | Operación normal |
| Respuesta | El exceso de un socio no afecta a los demás |
| Medida | 50 socios concurrentes con cuota propia |

**Decide:** ubicación del control de cuotas; granularidad del aislamiento (por socio, por plan, por recurso); política ante exceso (rechazo, encolado o degradación).

---

## HA-10 · Revocación efectiva del consentimiento

> Como cliente asegurado, cuando revoco el acceso a mis datos dado que la operación es normal, quiero que cese todo uso de esos datos y quede registro auditable para cumplir habeas data y Finanzas Abiertas. Esto debe suceder en ≤ 5 min de propagación.

| Parte | Contenido |
|---|---|
| Fuente | Cliente asegurado |
| Estímulo | Revoca el acceso a sus datos |
| Artefacto | Servicio de consentimiento y todos sus consumidores |
| Entorno | Operación normal |
| Respuesta | Cesa todo uso de esos datos y queda registro auditable |
| Medida | Tiempo de propagación de la revocación ≤ 5 min |

**Decide:** propagación por eventos frente a verificación síncrona en cada uso; invalidación de cachés y de datos derivados; alcance de la revocación sobre decisiones ya emitidas; políticas de acceso de mínimo privilegio.

---

## HA-11 · Explicabilidad y reconstrucción de decisiones

> Como actuaría o regulador, cuando exijo justificar un precio emitido en el pasado dado que la auditoría es posterior, quiero reconstruir la decisión con sus insumos y la versión de reglas vigente para responder ante el supervisor. Esto debe suceder para el 100% de las decisiones trazables y reconstruibles.

| Parte | Contenido |
|---|---|
| Fuente | Actuaría o regulador |
| Estímulo | Exige justificar un precio emitido en el pasado |
| Artefacto | Motor de rating/suscripción y almacén de trazas |
| Entorno | Auditoría posterior |
| Respuesta | Se reconstruye la decisión con sus insumos y versión de reglas |
| Medida | 100% de decisiones trazables y reconstruibles |

**Decide:** versionado de reglas de rating; bitácora inmutable o event sourcing; linaje del dato y retención de insumos externos.

> **Tensión con HA-10.** La reconstrucción exige conservar insumos; la revocación exige dejar de usarlos. Resolver qué se conserva, bajo qué base legal y en qué forma (anonimizada, sellada, referenciada) es una decisión de diseño explícita, no un detalle de implementación.

---

## HA-12 · Cambio aislado de reglas de rating

> Como actuaría, cuando ajusto la fórmula de tarificación dado que estoy en tiempo de configuración, quiero que el cambio quede contenido en el componente de rating para experimentar al ritmo del mercado. Esto debe suceder sin redesplegar el resto del sistema.

| Parte | Contenido |
|---|---|
| Fuente | Actuaría |
| Estímulo | Ajusta la fórmula de tarificación |
| Artefacto | Componente de rating |
| Entorno | Tiempo de configuración |
| Respuesta | El cambio queda contenido en el componente |
| Medida | Sin redespliegue del resto del sistema |

**Decide:** motor de reglas externalizado frente a reglas compiladas; gobierno del cambio (quién aprueba, cómo se prueba, cómo se revierte).

---

## HA-13 · Incorporación de un nuevo ramo

> Como equipo de producto, cuando lanzo una línea nueva (p. ej. mascotas) dado que estoy en tiempo de diseño, quiero incorporar el ramo sin modificar el núcleo para sostener el ritmo de lanzamiento. Esto debe suceder en ≤ 2 semanas-equipo.

| Parte | Contenido |
|---|---|
| Fuente | Equipo de producto |
| Estímulo | Se lanza una línea nueva (p. ej. mascotas) |
| Artefacto | Modelo de producto y motor de rating |
| Entorno | Tiempo de diseño |
| Respuesta | Se incorpora el ramo sin modificar el núcleo |
| Medida | ≤ 2 semanas-equipo |

**Decide:** modelo de producto genérico frente a modelo por ramo; qué se configura y qué se programa; extensibilidad del ciclo de vida de póliza.

---

## HA-14 · Sustitución de proveedor externo

> Como equipo técnico, cuando se cambia el proveedor de KYC o de pagos dado que estoy en tiempo de diseño, quiero sustituir solo el adaptador para no propagar el cambio al resto. Esto debe suceder con cero cambios en componentes consumidores.

| Parte | Contenido |
|---|---|
| Fuente | Equipo técnico |
| Estímulo | Se cambia el proveedor |
| Artefacto | Adaptador de la integración |
| Entorno | Tiempo de diseño |
| Respuesta | El cambio no se propaga fuera del adaptador |
| Medida | Cero cambios en componentes consumidores |

**Decide:** definición del puerto interno estable; modelo canónico propio frente a exposición del modelo del proveedor; convivencia temporal de dos proveedores durante la transición.

---

## HA-15 · Alta de socio embebido

> Como nuevo socio de distribución, cuando solicito integrarme para vender vía API dado que estoy en tiempo de onboarding, quiero quedar operativo con contratos y credenciales estándar para no depender de un desarrollo a medida. Esto debe suceder en ≤ 1 semana.

| Parte | Contenido |
|---|---|
| Fuente | Nuevo socio (retailer, banco, aerolínea) |
| Estímulo | Solicita integrarse para vender vía API |
| Artefacto | Contratos públicos de API y onboarding de socios |
| Entorno | Tiempo de onboarding |
| Respuesta | Queda operativo mediante configuración, no mediante desarrollo |
| Medida | ≤ 1 semana |

**Decide:** autoservicio de credenciales y catálogo; grado de personalización admitido por socio; ambiente de pruebas (sandbox) para el socio.

---

## HA-16 · Evolución de API sin romper clientes

> Como equipo de desarrollo, cuando publico una nueva versión de la API dado que hay clientes web, móvil y socios ya desplegados, quiero que los clientes existentes sigan operando para no forzar un redespliegue conjunto. Esto debe suceder con cero redespliegues forzados de clientes existentes.

| Parte | Contenido |
|---|---|
| Fuente | Equipo de desarrollo |
| Estímulo | Se publica una nueva versión de la API |
| Artefacto | Contratos de API y clientes web, móvil y de socios |
| Entorno | Clientes ya desplegados |
| Respuesta | Los clientes existentes siguen operando sin cambios |
| Medida | Cero redespliegues forzados de clientes existentes |

**Decide:** API única frente a BFF por canal; política de versionado y de deprecación; pruebas de contrato entre productor y consumidores.

---

## HA-17 · Nueva fuente de Open Data tras adaptador

> Como agregador o fuente pública nueva, cuando me sumo al ecosistema de datos dado que estoy en tiempo de diseño, quiero conectarme tras un adaptador estándar para no afectar a los consumidores existentes. Esto debe suceder con cero impacto en consumidores existentes.

| Parte | Contenido |
|---|---|
| Fuente | Agregador o fuente pública nueva |
| Estímulo | Se suma al ecosistema de datos |
| Artefacto | Capa de adaptadores y modelo canónico interno |
| Entorno | Tiempo de diseño |
| Respuesta | La fuente se integra tras un adaptador estándar |
| Medida | Cero impacto en consumidores existentes |

**Decide:** modelo canónico interno y su mapeo semántico (p. ej. vocabulario ACORD); versionado de esquemas; tratamiento de fuentes con calidad variable.

---

## HA-20 · Consulta de póliza y estado de siniestro

> Como cliente asegurado o socio, cuando consulto el estado de una póliza o de un siniestro dado que la operación es normal, quiero el estado vigente para no depender del canal telefónico. Esto debe suceder en p95 ≤ 150 ms.

| Parte | Contenido |
|---|---|
| Fuente | Cliente asegurado o socio de distribución |
| Estímulo | Consulta el estado |
| Artefacto | Servicios de consulta de póliza y siniestro |
| Entorno | Operación normal |
| Respuesta | Se devuelve el estado vigente |
| Medida | p95 ≤ 150 ms |

**Decide:** separación de modelos de lectura y escritura; frescura aceptable de la vista de consulta.

---

## HA-26 · Reportes al regulador y a reaseguradoras

> Como regulador o reaseguradora, cuando exijo un reporte periódico dado que la operación es periódica, quiero el reporte conciliado en el formato requerido para cumplir la obligación sin acoplar el modelo interno. Esto debe suceder con cero cambios en el núcleo.

| Parte | Contenido |
|---|---|
| Fuente | Regulador o reaseguradora |
| Estímulo | Exige un reporte periódico |
| Artefacto | Modelo canónico interno y adaptadores de estándar (p. ej. ACORD) |
| Entorno | Operación periódica |
| Respuesta | Se genera el reporte conciliado en el formato requerido |
| Medida | Cero cambios en el núcleo |

**Decide:** uso de vocabulario ACORD como capa semántica frente a adopción de sus formatos; origen del dato para reportes (transaccional o analítico).

---

## HA-27 · Absorción de cambio regulatorio

> Como responsable de cumplimiento, cuando se publica una nueva exigencia de Finanzas Abiertas o de habeas data dado que estoy en tiempo de diseño, quiero absorber el cambio en módulos de consentimiento, datos y reportes para no abrir una intervención mayor. Esto debe suceder en ≤ 2 semanas-equipo.

| Parte | Contenido |
|---|---|
| Fuente | Responsable de cumplimiento |
| Estímulo | Se publica una nueva exigencia normativa |
| Artefacto | Módulos de consentimiento, datos personales y reportes |
| Entorno | Tiempo de diseño |
| Respuesta | El cambio se absorbe en componentes acotados |
| Medida | ≤ 2 semanas-equipo |

**Decide:** concentración de la lógica normativa en módulos dedicados; configurabilidad de reglas de consentimiento y retención.

---

## HA-28 · Consumo por terceros analíticos

> Como equipo de analítica y fraude, cuando requiero datos del negocio para modelos dado que la operación es normal, quiero consumirlos mediante contratos explícitos para no acoplarme a los productores. Esto debe suceder con cero cambios en productores al sumar consumidores.

| Parte | Contenido |
|---|---|
| Fuente | Equipo de BI, analítica o fraude |
| Estímulo | Requiere datos del negocio para modelos y reportes |
| Artefacto | Contratos de datos y canal de eventos |
| Entorno | Operación normal |
| Respuesta | Los datos se exponen sin acoplar al productor |
| Medida | Cero cambios en productores al sumar consumidores |

**Decide:** publicación de eventos de negocio frente a acceso directo a almacenes; anonimización para uso analítico.

---

## HA-30 · Detección de ataque o fraude en línea

> Como actor malicioso, cuando ataco la API o simulo siniestros dado que la operación es normal, el sistema detecta y bloquea el patrón anómalo para contener el fraude. Esto debe suceder en ≤ 1 s.

| Parte | Contenido |
|---|---|
| Fuente | Actor malicioso |
| Estímulo | Ataca la API o simula siniestros |
| Artefacto | Gateway de APIs y motor de detección |
| Entorno | Operación normal |
| Respuesta | Se detecta y bloquea el patrón |
| Medida | Detección y bloqueo ≤ 1 s |

**Decide:** detección en línea frente a asíncrona; ubicación del punto de bloqueo; costo en latencia del recorrido legítimo.

---

## HA-31 · Originación hipotecaria de fin de mes

> Como banco aliado, cuando ocurre el pico de cierres de crédito a fin de mes dado que el pico es previsible, quiero perfilamientos y ofertas de vida hipotecario procesados para no perder la originación. Esto debe suceder a ≥ 20.000 perfilamientos + ofertas/hora.

| Parte | Contenido |
|---|---|
| Fuente | Bancos aliados |
| Estímulo | Pico de cierres de crédito a fin de mes |
| Artefacto | Motor de perfilamiento y capacidad de cómputo |
| Entorno | Pico previsible |
| Respuesta | Se procesa el volumen del pico |
| Medida | ≥ 20.000 perfilamientos + ofertas/hora |

**Decide:** aislamiento de recursos entre carga en línea y por lotes; encolamiento y priorización.

---

## HA-32 · Reprocesamiento masivo de perfiles

> Como área de riesgo, cuando se recalculan perfiles con nuevas fuentes de Open Data dado que la ejecución es programada, quiero reprocesar la cartera para mantener la tarificación. Esto debe suceder con ≥ 10 M de perfiles en < 2 h.

| Parte | Contenido |
|---|---|
| Fuente | Área de riesgo |
| Estímulo | Se recalculan perfiles con nuevas fuentes |
| Artefacto | Pipeline de procesamiento por lotes |
| Entorno | Ejecución programada |
| Respuesta | Se reprocesa la cartera |
| Medida | ≥ 10 M de perfiles en < 2 h |

**Decide:** separación física de la carga por lotes; materialización de perfiles frente a cálculo bajo demanda.

---

## HA-33 · Habilitación de un nuevo país

> Como negocio de Solventa, cuando se habilita un mercado nuevo dado que el núcleo no se reescribe, quiero el país operativo con configuración local acotada para expandir a México, Chile o Perú. Esto debe suceder en ≤ 4 semanas de onboarding.

| Parte | Contenido |
|---|---|
| Fuente | Negocio / expansión internacional |
| Estímulo | Se habilita un mercado nuevo |
| Artefacto | Plataforma completa y su configuración por país |
| Entorno | Tiempo de diseño |
| Respuesta | El país queda operativo con configuración y componentes locales acotados |
| Medida | Onboarding de país en ≤ 4 semanas |

**Decide:** qué es específico de país (regulación, moneda, proveedores, ramos) y qué es común; residencia de datos por jurisdicción.
