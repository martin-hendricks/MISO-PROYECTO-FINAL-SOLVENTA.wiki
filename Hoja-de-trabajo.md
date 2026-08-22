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

Cada requisito del PDF §6 se descompone en **dos escenarios** (E1 / E2): un ambiente, una fuente o una unidad de medida. La plantilla de historia es *Como [Fuente], cuando [Estímulo], dado que [Ambiente], quiero [función] para [Respuesta]. Esto debe suceder [Medida].*

Los seis ejes del caso (PDF §6) son requisitos de calidad: latencia, escalabilidad, disponibilidad, seguridad, facilidad de modificación y facilidad de integración.

**Prioridad de la implementación actual:** **latencia** (6.1) y **escalabilidad** (6.2). HA-01 a HA-24 se diseñan, experimentan y demuestran ahora.

**Menor prioridad (no entran a la implementación actual):** seguridad (6.4), facilidad de modificación (6.5) y facilidad de integración (6.6). HA-37 a HA-68 quedan documentadas y se abordan después.

**Prioridad más baja (no entra a la implementación actual):** **disponibilidad** (6.3). Sigue siendo un requisito de calidad del PDF; HA-25 a HA-36 se conservan en el backlog y no se experimentan en este ciclo.

<div style="font-size: 85%">

### 6.1 Latencia — prioridad

| ID | Requisito PDF | Escenario | Ambiente | Medida | HA | ASR |
| --- | --- | --- | --- | --- | --- | --- |
| LAT-01-E1 | Cotización embebida | Cotización embebida en operación normal | Operación normal a carga nominal | p95 <= 250 ms extremo a extremo | HA-01 | Sí |
| LAT-01-E2 | Cotización embebida | Cotización embebida en horario pico | Horario pico con carga máxima sostenida | p99 <= 500 ms extremo a extremo | HA-02 | Sí |
| LAT-02-E1 | Perfilamiento en línea (vida hipotecario) | Perfilamiento en línea en operación normal | Operación normal a carga nominal | p95 <= 400 ms | HA-03 | Sí |
| LAT-02-E2 | Perfilamiento en línea (vida hipotecario) | Perfilamiento en línea en pico de originación | Pico de originación hipotecaria de fin de mes | p99 <= 800 ms | HA-04 | Sí |
| LAT-03-E1 | Suscripción y emisión automática | Suscripción y emisión en operación normal | Operación normal a carga nominal | p95 <= 1,5 s desde la aceptación hasta la póliza emitida | HA-05 | — |
| LAT-03-E2 | Suscripción y emisión automática | Suscripción y emisión en horario pico | Horario pico con carga máxima sostenida | p99 <= 3 s desde la aceptación hasta la póliza emitida | HA-06 | — |
| LAT-04-E1 | Presupuesto por dependencia externa | Presupuesto de latencia por dependencia | Operación normal a carga nominal | p95 <= 120 ms por dependencia | HA-07 | — |
| LAT-04-E2 | Presupuesto por dependencia externa | Corte duro ante dependencia lenta | Operación con proveedor externo lento | Timeout duro aplicado a los 700 ms en el 100% de las llamadas | HA-08 | — |
| LAT-05-E1 | Dependencia degradada | Journey de cotización con fuente degradada | Operación degradada porque un proveedor de Open Finance no responde dentro de su presupuesto | p95 <= 250 ms del journey de cotización | HA-09 | Sí |
| LAT-05-E2 | Dependencia degradada | Cortacircuitos ante degradación sostenida | Operación degradada sostenida porque un proveedor lleva más de 5 minutos sin responder | 100% de las cotizaciones resueltas con valor de respaldo | HA-10 | Sí |
| LAT-06-E1 | Consulta de póliza y estado de siniestro | Consulta de estado desde el canal propio | Operación normal a carga nominal | p95 <= 150 ms | HA-11 | — |
| LAT-06-E2 | Consulta de póliza y estado de siniestro | Consulta de estado desde el canal de socios | Horario pico con carga máxima sostenida | p99 <= 300 ms | HA-12 | — |

### 6.2 Escalabilidad — prioridad

| ID | Requisito PDF | Escenario | Ambiente | Medida | HA | ASR |
| --- | --- | --- | --- | --- | --- | --- |
| ESC-01-E1 | Campaña masiva de socio | Caudal sostenido durante la campaña | Carga transitoria alta por campaña comercial | 500 cotizaciones/min nominales, escalando a 50.000 cotizaciones/min durante 30 min consecutivos | HA-13 | Sí |
| ESC-01-E2 | Campaña masiva de socio | Tiempo de aprovisionamiento de capacidad | Rampa de carga al inicio de la campaña | Capacidad ampliada disponible <= 60 s desde el disparo | HA-14 | Sí |
| ESC-02-E1 | Originación hipotecaria a fin de mes | Caudal de perfilamiento en el cierre de mes | Carga alta programada de fin de mes | 20.000 perfilamientos con oferta/hora sostenidos durante 4 h consecutivas | HA-15 | — |
| ESC-02-E2 | Originación hipotecaria a fin de mes | Aislamiento del tráfico en línea durante el cierre | Carga alta programada de fin de mes con tráfico en línea concurrente | p95 de cotización <= 250 ms durante toda la ventana del pico | HA-16 | — |
| ESC-03-E1 | Evento paramétrico masivo | Absorción del pico de eventos | Evento masivo simultáneo | 1.000.000 de eventos absorbidos en 10 min | HA-17 | Sí |
| ESC-03-E2 | Evento paramétrico masivo | Drenado completo de la cola de eventos | Recuperación posterior al evento masivo | 100% de los eventos encolados procesados exactamente una vez | HA-18 | Sí |
| ESC-04-E1 | Reprocesamiento de perfiles (batch) | Ventana de reprocesamiento masivo | Ejecución en segundo plano fuera de la ventana pico | 10 M de perfiles reprocesados en < 2 h | HA-19 | — |
| ESC-04-E2 | Reprocesamiento de perfiles (batch) | Aislamiento del tráfico en línea durante el lote | Ejecución concurrente de lote y tráfico en línea | p95 de cotización <= 250 ms durante toda la ejecución del lote | HA-20 | — |
| ESC-05-E1 | Crecimiento del ecosistema de socios | Concurrencia del ecosistema ampliado | Operación normal con el ecosistema completo de 50 socios | 50 socios concurrentes atendidos con su cuota propia | HA-21 | Sí |
| ESC-05-E2 | Crecimiento del ecosistema de socios | Aislamiento de carga entre socios | Operación con múltiples socios activos | Cuota por socio respetada en el 100% de las peticiones | HA-22 | Sí |
| ESC-06-E1 | Expansión a nuevo país | Escalado por región del nuevo mercado | Operación normal con dos regiones activas | 500 cotizaciones/min en la región nueva conservando p95 <= 250 ms en la región existente | HA-23 | — |
| ESC-06-E2 | Expansión a nuevo país | Onboarding del nuevo país | Expansión regional planificada | Onboarding de país completado en <= 4 semanas calendario | HA-24 | — |

### 6.3 Disponibilidad — prioridad más baja

Requisito de calidad del PDF §6.3 (continuidad 24/7, recaudo, RTO/RPO, aislamiento de fallos). Misma condición que seguridad, modificación e integración: **no entra a la implementación actual**; es el eje de menor prioridad.

| ID | Requisito PDF | Escenario | Ambiente | Medida | HA | ASR |
| --- | --- | --- | --- | --- | --- | --- |
| DIS-01-E1 | Journeys críticos (venta y siniestros) | Continuidad de los journeys críticos | Operación continua 24/7 | Disponibilidad >= 99,97% mensual | HA-25 | Sí |
| DIS-01-E2 | Journeys críticos (venta y siniestros) | Detección y retiro de instancia defectuosa | Falla puntual de una instancia | Tiempo de detección y retiro <= 30 s | HA-26 | Sí |
| DIS-02-E1 | Recaudo y pago de indemnizaciones | Continuidad del servicio de dinero | Procesamiento transaccional financiero en operación normal | Disponibilidad >= 99,99% mensual del servicio de cobros y pagos | HA-27 | Sí |
| DIS-02-E2 | Recaudo y pago de indemnizaciones | Idempotencia ante reintento del medio de pago | Recuperación tras falla de comunicación | 0 transacciones duplicadas o perdidas | HA-28 | Sí |
| DIS-03-E1 | Caida de una zona de nube | Recuperación del servicio ante pérdida de zona | Falla parcial de infraestructura, restablecimiento del servicio | RTO <= 10 min | HA-29 | Sí |
| DIS-03-E2 | Caida de una zona de nube | Recuperación del estado ante pérdida de zona | Falla parcial de infraestructura, restablecimiento del estado | RPO <= 30 s | HA-30 | Sí |
| DIS-04-E1 | Caida de una región completa | Failover a la región secundaria | Falla regional catastrófica, conmutación de sitio | RTO <= 5 min | HA-31 | — |
| DIS-04-E2 | Caida de una región completa | Preservación de transacciones confirmadas | Falla regional catastrófica, reconciliación de datos | 100% de las transacciones confirmadas preservadas | HA-32 | — |
| DIS-05-E1 | Dependencia externa caida | Continuidad de la venta sin la fuente externa | Falla total de integración externa | Disponibilidad del journey de venta >= 99,9% mensual | HA-33 | Sí |
| DIS-05-E2 | Dependencia externa caida | Reintroducción del proveedor recuperado | Reintroducción del servicio recuperado | Perfiles refrescados <= 15 min desde el restablecimiento | HA-34 | Sí |
| DIS-06-E1 | Despliegues y aislamiento de fallos | Despliegue sin interrupción del servicio | Actualización continua en producción | 0 s de indisponibilidad por despliegue | HA-35 | — |
| DIS-06-E2 | Despliegues y aislamiento de fallos | Contención de la falla de un módulo no crítico | Falla parcial de un módulo no crítico | 100% de disponibilidad de venta y pago de siniestros durante la falla | HA-36 | — |

### 6.4 Seguridad — menor prioridad

Requisito de calidad del PDF §6.4. **No entra a la implementación actual**; se documenta y se aborda después de latencia y escalabilidad.

| ID | Requisito PDF | Escenario | Ambiente | Medida | HA | ASR |
| --- | --- | --- | --- | --- | --- | --- |
| SEG-01-E1 | Datos personales y financieros | Protección de la información en tránsito | Operación normal, datos en movimiento | 100% del tráfico con datos sensibles cifrado en tránsito | HA-37 | — |
| SEG-01-E2 | Datos personales y financieros | Protección de la información en reposo | Operación normal, datos en reposo | 100% de los campos de PII y de medio de pago tokenizados en reposo | HA-38 | — |
| SEG-02-E1 | Consentimiento Open Finance | Registro auditable del consentimiento | Operación normal, otorgamiento de consentimiento | 100% de los otorgamientos con registro auditable e inmutable | HA-39 | Sí |
| SEG-02-E2 | Consentimiento Open Finance | Propagación efectiva de la revocación | Operación normal, revocación de consentimiento | Tiempo de propagación de la revocación <= 5 min | HA-40 | Sí |
| SEG-03-E1 | Minimización en el perfilamiento | Uso exclusivo de variables autorizadas | Operación normal | 100% de las variables consumidas presentes en el catálogo autorizado | HA-41 | — |
| SEG-03-E2 | Minimización en el perfilamiento | Anonimización para explotación analítica | Explotación analítica | 100% de los registros del almacén analítico anonimizados | HA-42 | — |
| SEG-04-E1 | Explicabilidad y auditoría de decisiones | Reconstrucción de una decisión de suscripción | Auditoría interna | 100% de las decisiones de suscripción reconstruibles | HA-43 | Sí |
| SEG-04-E2 | Explicabilidad y auditoría de decisiones | Entrega de evidencia al regulador | Requerimiento regulatorio | Evidencia entregada <= 5 días hábiles | HA-44 | Sí |
| SEG-05-E1 | API de socios | Autorización por alcance en el consumo de la API | Operación normal | 100% de las peticiones atendidas dentro del alcance autorizado | HA-45 | — |
| SEG-05-E2 | API de socios | Rotación programada de credenciales | Mantenimiento programado de seguridad | Credenciales rotadas cada <= 90 días | HA-46 | — |
| SEG-06-E1 | Ataque o fraude en línea | Bloqueo del patron anómalo en la API | Sistema bajo ataque | Detección y bloqueo <= 1 s | HA-47 | Sí |
| SEG-06-E2 | Ataque o fraude en línea | Retención de siniestros simulados | Sistema bajo intento de fraude | 100% de los intentos retenidos con traza completa | HA-48 | Sí |

### 6.5 Facilidad de modificación — menor prioridad

Requisito de calidad del PDF §6.5. **No entra a la implementación actual**; se documenta y se aborda después de latencia y escalabilidad.

| ID | Requisito PDF | Escenario | Ambiente | Medida | HA | ASR |
| --- | --- | --- | --- | --- | --- | --- |
| MOD-01-E1 | Nuevo ramo de seguro | Esfuerzo de incorporación del ramo nuevo | Tiempo de desarrollo, planificación del cambio | <= 2 semanas-equipo de esfuerzo | HA-49 | Sí |
| MOD-01-E2 | Nuevo ramo de seguro | Confinamiento del cambio al módulo de producto | Tiempo de desarrollo, implementación del cambio | Cero componentes del núcleo modificados | HA-50 | Sí |
| MOD-02-E1 | Cambio en reglas de rating/suscripción | Alcance del cambio de la fórmula de precio | Tiempo de desarrollo | 1 solo componente modificado | HA-51 | Sí |
| MOD-02-E2 | Cambio en reglas de rating/suscripción | Publicación aislada de las reglas nuevas | Despliegue en producción | Cero redespliegues del resto del sistema | HA-52 | Sí |
| MOD-03-E1 | Cambio regulatorio | Alcance de la absorción del cambio normativo | Evolución normativa planificada | <= 3 módulos modificados | HA-53 | — |
| MOD-03-E2 | Cambio regulatorio | Trazabilidad del cambio normativo | Auditoría de cumplimiento | 100% de los cambios normativos trazables a su exigencia de origen | HA-54 | — |
| MOD-04-E1 | Nueva funcionalidad en móvil | Esfuerzo de la capacidad nueva en móvil | Tiempo de desarrollo | <= 1 semana-equipo de esfuerzo | HA-55 | — |
| MOD-04-E2 | Nueva funcionalidad en móvil | Compatibilidad hacia atras de los demas canales | Convivencia de versiones en producción con socios ya integrados | Cero redespliegues forzados de clientes web y de socios | HA-56 | — |
| MOD-05-E1 | Reemplazo de un proveedor | Sustitución detras de la interfaz estable | Tiempo de desarrollo | Cero cambios en los componentes consumidores | HA-57 | — |
| MOD-05-E2 | Reemplazo de un proveedor | Conmutación del tráfico al proveedor nuevo | Conmutación en producción | Conmutación completada <= 1 día-equipo | HA-58 | — |

### 6.6 Facilidad de integración — menor prioridad

Requisito de calidad del PDF §6.6. **No entra a la implementación actual**; se documenta y se aborda después de latencia y escalabilidad.

| ID | Requisito PDF | Escenario | Ambiente | Medida | HA | ASR |
| --- | --- | --- | --- | --- | --- | --- |
| INT-01-E1 | Alta de un nuevo socio embebido | Tiempo de alta del socio embebido | Alta de socio, proceso de onboarding | Socio operando en producción <= 1 semana | HA-59 | Sí |
| INT-01-E2 | Alta de un nuevo socio embebido | Alta por configuración sin tocar el núcleo | Alta de socio, configuración de la plataforma | Cero cambios de código en el núcleo | HA-60 | Sí |
| INT-02-E1 | Nueva fuente de Open Data/Open Finance | Esfuerzo de conexion de la fuente nueva | Tiempo de desarrollo | <= 1 semana-equipo de esfuerzo | HA-61 | Sí |
| INT-02-E2 | Nueva fuente de Open Data/Open Finance | Estabilidad de los consumidores existentes | Operación normal | Cero cambios en consumidores existentes | HA-62 | Sí |
| INT-03-E1 | Cliente web y móvil sobre la misma API | Atención concurrente de ambos canales | Operación normal con el canal web activo sobre la misma API | 100% de las peticiones resueltas en la versión declarada por el cliente | HA-63 | Sí |
| INT-03-E2 | Cliente web y móvil sobre la misma API | Publicación de versión nueva de la API | Convivencia de versiones en producción | Cero redespliegues forzados de clientes existentes | HA-64 | Sí |
| INT-04-E1 | Interoperabilidad de estándares | Intercambio de cartera en el estándar del sector | Intercambio B2B programado | 100% de los campos del estándar mapeados desde el modelo canónico | HA-65 | — |
| INT-04-E2 | Interoperabilidad de estándares | Adopción de una versión nueva del estándar | Tiempo de desarrollo | Cero cambios en el modelo canónico interno | HA-66 | — |
| INT-05-E1 | Consumo por terceros analíticos | Alta de un consumidor analítico | Alta de consumidor analítico | Cero cambios en los productores al sumar el consumidor | HA-67 | — |
| INT-05-E2 | Consumo por terceros analíticos | Frescura del flujo de eventos en régimen | Operación normal | Latencia de publicación del evento <= 5 min | HA-68 | — |

</div>

## Recorridos críticos y priorización del MVP

Los seis recorridos del caso (PDF §5.1) son el hilo funcional del backlog. El MVP se implementa en **7 semanas**: primero el núcleo de negocio (recorridos 1 y 2), en paralelo las HA de **latencia** y **escalabilidad** sobre ese núcleo, y un corte delgado de siniestro. Seguridad, modificación e integración quedan después de la semana 7. Disponibilidad (HA-25 a HA-36) tiene la **prioridad más baja** y tampoco entra a la implementación actual.

Un equipo de 4 personas no puede entregar los seis recorridos a calidad de producción. El MVP es un **corte vertical** que demuestra la promesa de Solventa sobre los dos ejes prioritarios.

**El MVP está hecho cuando** un socio o un asesor puede **cotizar → aceptar → emitir** una póliza, el cliente puede **verla**, y se evidencia cotización en p95 ≤ 250 ms (HA-01) más escala de campaña (HA-13).

### Recorridos (PDF §5.1)

| # | Recorrido | Qué recorre | En el MVP | Profundidad |
| --- | --- | --- | --- | --- |
| 1 | **Cotización embebida** | Un socio pide cotización desde su canal; Solventa combina rating y señales y devuelve precio en tiempo real. | **Must** | Recorrido completo: API embebida + web. |
| 2 | **Suscripción y emisión** | El cliente acepta; se ejecuta la suscripción automática, se cobra la prima (stub/idempotente), se firma y se emite la póliza. | **Must** | Decisión automática + póliza emitida; pago en *stub* con clave de idempotencia. |
| 3 | **Siniestro asistido** | El cliente reporta; se evalúa, se aprueba y se paga o se enruta a un perito. | **Should** (delgado) | Aviso + estado; sin mapa de prestadores ni red de peritos. |
| 4 | **Siniestro paramétrico automático** | Un evento externo (clima, vuelo) dispara el pago sin intervención humana. | Después del MVP | Un tipo de evento; no la ingesta de 1.000.000 de eventos (HA-17). |
| 5 | **Perfilamiento y oferta de vida hipotecario** | En la originación del crédito se enriquece el perfil con Open Data / Open Finance y se genera una oferta personalizada. | Después del MVP (spike en el MVP) | Adaptadores simulados + timeout y *fallback* (HA-03, HA-07, HA-08, HA-09); sin agregador real. |
| 6 | **Gestión del ciclo de vida** | Renovaciones, modificaciones, cancelaciones, reportes al regulador y a reaseguradoras. | Después del MVP | Consulta de póliza/siniestro sí (HA-11); renovar / cancelar / reportes no. |

### Épicos en el MVP

| Épico | Clave | Rol en las 7 semanas |
| --- | --- | --- |
| **E6** Core rating / suscripción / emisión | SOLV-15 | Núcleo de los recorridos 1 y 2. |
| **E5** Plataforma de integración (gateway + BFF) | SOLV-13 | API embebida, contratos web/móvil, auth. |
| **E1** Cliente web — venta y gestión | SOLV-14 | Canal completo de cotizar → emitir y consulta. |
| **E8** Fundaciones y DevOps | SOLV-19 | Repos, nube y evidencia de carga (HA-13). |
| **E4** Cliente móvil — identidad y consulta | SOLV-8 | Onboarding mínimo y ver la póliza. |
| **E3** Cliente móvil — siniestros | SOLV-7 | Corte delgado del recorrido 3 (aviso + estado). |
| **E2** Cliente web — back-office | SOLV-16 | Una pantalla para evaluar/aprobar el aviso. |
| **E7** Open Finance | SOLV-18 | Solo adaptadores simulados (spike HA-03 / HA-09). |

Fuera de las 7 semanas: cobertura total de UI (SOLV-76), back-office de socios, tableros, biometría, offline, mapa de prestadores, reportes al regulador; HA-17 (paramétrico), HA-15/HA-16 (originación), HA-19/HA-20 (batch), HA-23/HA-24 (país) y HA-37 a HA-68 (seguridad, modificación e integración). Disponibilidad HA-25 a HA-36 queda fuera de la implementación actual (prioridad más baja).

### Plan de 7 semanas

| Semana | Incremento | Recorridos | Épicos | HA en alcance | Criterio de salida |
| --- | --- | --- | --- | --- | --- |
| **1** | Plataforma mínima: repos, contrato de API, esqueleto hexagonal y auth. | Enabler | **E8**, **E5**, **E6** | **HA-07** (diseño del presupuesto por dependencia; aún no se mide en prod) | Un servicio de cotización vacío responde detrás del gateway con JWT; web y móvil tienen contrato BFF versionado. |
| **2** | Cotización embebida de extremo a extremo. | **1** | **E6**, **E5**, **E1** | **HA-01**, **HA-59** | Socio o asesor obtiene un precio en firme por API y por web; un socio se da de alta por configuración. |
| **3** | Suscripción y emisión automática. | **1 → 2** | **E6**, **E1**, **E4** | **HA-05** | El cliente acepta, queda una póliza emitida; pago en *stub* con clave de idempotencia; onboarding mínimo (sin biometría). |
| **4** | Presupuesto de latencia y degradación. | **1**, **5** (spike) | **E6**, **E5**, **E7**, **E8** | **HA-01**, **HA-07**, **HA-08**, **HA-09**, **HA-03** (spike) | Cotización en p95 ≤ 250 ms; cada salida p95 ≤ 120 ms con corte a 700 ms (HA-08); si Open Finance falla, se responde con caché o valor por defecto (HA-09). Adaptadores de perfilamiento **simulados**. |
| **5** | Consulta de póliza y siniestro delgado. | **3** (delgado), **6** (solo consulta) | **E4**, **E1**, **E3**, **E2** | **HA-11** | Cliente ve la póliza (web y móvil) en p95 ≤ 150 ms; reporta un siniestro (una foto); operador aprueba o rechaza en back-office. Sin mapa de prestadores. |
| **6** | Escala de campaña y aislamiento por socio. | **1** | **E6**, **E5**, **E8** | **HA-13**, **HA-21** | 50.000 cotizaciones/min sostenidas (o evidencia del techo alcanzado y el trade-off); cuota por socio respetada con al menos dos tenants. |
| **7** | Cierre del MVP: integración, evidencia y demo. | **1 + 2 + 3** delgado | **E1**, **E4**, **E3**, **E6**, **E8** | **HA-01**, **HA-05**, **HA-13**, **HA-11** (cierre) | Recorrido demo **cotizar → aceptar → emitir → ver póliza → aviso de siniestro**; informe de p95 de cotización y de escala de campaña. |

### Correlación recorrido · épico · HA

| Recorrido | Épicos que lo construyen | HA en las 7 semanas | HA o alcance después de la semana 7 |
| --- | --- | --- | --- |
| 1. Cotización embebida | **E6**, **E5**, **E1** | HA-01, HA-07, HA-08, HA-09, HA-13, HA-21, HA-59 | HA-02 (pico p99), HA-14 (rampa ≤ 60 s) |
| 2. Suscripción y emisión | **E6**, **E1**, **E4** | HA-05 | HA-06 (pico p99); HA-51/HA-52 (reglas en caliente) |
| 3. Siniestro asistido | **E3**, **E2**, **E4** | HA-11 (estado) | Enrutamiento a prestadores; evidencia rica; geo |
| 4. Paramétrico automático | — | — | **E3**/**E1** vistas; **HA-17**, **HA-18** |
| 5. Vida hipotecario / Open Finance | **E7** (stubs) | HA-03, HA-07, HA-08, HA-09 (spike) | HA-04, HA-15, HA-16, HA-19, HA-61/HA-62; fuentes reales |
| 6. Ciclo de vida | **E1**, **E4** (consulta) | HA-11 | HA-12, HA-53, HA-65, HA-24; renovación / cancelación / reportes |

## Backlog de arquitectura

Historias HA-01 a HA-68, derivadas de los requisitos de calidad del PDF §6 (dos escenarios por requisito). Cada historia trae la tabla de seis partes del escenario que la origina (Fuente, Estímulo, Artefacto, Respuesta, Medida de la respuesta, Ambiente).

**Implementación actual:** HA-01 a HA-12 latencia, HA-13 a HA-24 escalabilidad.

**Menor prioridad (fuera de la implementación actual):** HA-37 a HA-48 seguridad, HA-49 a HA-58 modificación, HA-59 a HA-68 integración.

**Prioridad más baja (fuera de la implementación actual):** HA-25 a HA-36 disponibilidad.

### Índice · latencia y escalabilidad

| ID | Historia | Eje | Medida |
| --- | --- | --- | --- |
| HA-01 | Cotización embebida en operación normal | Latencia | p95 <= 250 ms extremo a extremo |
| HA-02 | Cotización embebida en horario pico | Latencia | p99 <= 500 ms extremo a extremo |
| HA-03 | Perfilamiento en línea en operación normal | Latencia | p95 <= 400 ms |
| HA-04 | Perfilamiento en línea en pico de originación | Latencia | p99 <= 800 ms |
| HA-05 | Suscripción y emisión en operación normal | Latencia | p95 <= 1,5 s desde la aceptación hasta la póliza emitida |
| HA-06 | Suscripción y emisión en horario pico | Latencia | p99 <= 3 s desde la aceptación hasta la póliza emitida |
| HA-07 | Presupuesto de latencia por dependencia | Latencia | p95 <= 120 ms por dependencia |
| HA-08 | Corte duro ante dependencia lenta | Latencia | Timeout duro aplicado a los 700 ms en el 100% de las llamadas |
| HA-09 | Journey de cotización con fuente degradada | Latencia | p95 <= 250 ms del journey de cotización |
| HA-10 | Cortacircuitos ante degradación sostenida | Latencia | 100% de las cotizaciones resueltas con valor de respaldo |
| HA-11 | Consulta de estado desde el canal propio | Latencia | p95 <= 150 ms |
| HA-12 | Consulta de estado desde el canal de socios | Latencia | p99 <= 300 ms |
| HA-13 | Caudal sostenido durante la campaña | Escalabilidad | 500 cotizaciones/min nominales, escalando a 50.000 cotizaciones/min durante 30 min consecutivos |
| HA-14 | Tiempo de aprovisionamiento de capacidad | Escalabilidad | Capacidad ampliada disponible <= 60 s desde el disparo |
| HA-15 | Caudal de perfilamiento en el cierre de mes | Escalabilidad | 20.000 perfilamientos con oferta/hora sostenidos durante 4 h consecutivas |
| HA-16 | Aislamiento del tráfico en línea durante el cierre | Escalabilidad | p95 de cotización <= 250 ms durante toda la ventana del pico |
| HA-17 | Absorción del pico de eventos | Escalabilidad | 1.000.000 de eventos absorbidos en 10 min |
| HA-18 | Drenado completo de la cola de eventos | Escalabilidad | 100% de los eventos encolados procesados exactamente una vez |
| HA-19 | Ventana de reprocesamiento masivo | Escalabilidad | 10 M de perfiles reprocesados en < 2 h |
| HA-20 | Aislamiento del tráfico en línea durante el lote | Escalabilidad | p95 de cotización <= 250 ms durante toda la ejecución del lote |
| HA-21 | Concurrencia del ecosistema ampliado | Escalabilidad | 50 socios concurrentes atendidos con su cuota propia |
| HA-22 | Aislamiento de carga entre socios | Escalabilidad | Cuota por socio respetada en el 100% de las peticiones |
| HA-23 | Escalado por región del nuevo mercado | Escalabilidad | 500 cotizaciones/min en la región nueva conservando p95 <= 250 ms en la región existente |
| HA-24 | Onboarding del nuevo país | Escalabilidad | Onboarding de país completado en <= 4 semanas calendario |

### Latencia

## HA-01 · Cotización embebida en operación normal

> Como socio de distribución, cuando solicito una cotización vía API, dado que el sistema está en operación normal a carga nominal, quiero recibir el precio en firme para mostrarlo dentro de mi propio recorrido de compra. Esto debe suceder en p95 ≤ 250 ms extremo a extremo.

| Parte | Contenido |
|---|---|
| Fuente | Socio de distribución (sistema externo) |
| Estímulo | Solicita una cotización a través de la API pública |
| Artefacto | Orquestador de cotización y motor de rating |
| Respuesta | Devuelve un precio en firme dentro del recorrido de compra del socio |
| Medida de la respuesta | p95 <= 250 ms extremo a extremo |
| Ambiente | Operación normal a carga nominal |

*Escenario `LAT-01-E1` · PDF §6 Cotización embebida · ASR: Sí.*

---

## HA-02 · Cotización embebida en horario pico

> Como socio de distribución, cuando solicito una cotización vía API, dado que el sistema está en horario pico con carga máxima sostenida, quiero recibir el precio en firme para sostener la conversión también en la hora de mayor demanda. Esto debe suceder en p99 ≤ 500 ms extremo a extremo.

| Parte | Contenido |
|---|---|
| Fuente | Socio de distribución (sistema externo) |
| Estímulo | Solicita una cotización a través de la API pública |
| Artefacto | Orquestador de cotización y motor de rating |
| Respuesta | Devuelve un precio en firme dentro del recorrido de compra del socio |
| Medida de la respuesta | p99 <= 500 ms extremo a extremo |
| Ambiente | Horario pico con carga máxima sostenida |

*Escenario `LAT-01-E2` · PDF §6 Cotización embebida · ASR: Sí.*

---

## HA-03 · Perfilamiento en línea en operación normal

> Como cliente en originación de crédito, cuando otorgo el consentimiento y se dispara el perfilamiento con Open Data / Open Finance, dado que el sistema está en operación normal, quiero un perfil de riesgo con precio personalizado para seguir dentro del mismo flujo del crédito. Esto debe suceder en p95 ≤ 400 ms.

| Parte | Contenido |
|---|---|
| Fuente | Cliente que otorga consentimiento en el flujo de originación |
| Estímulo | Se dispara el perfilamiento con consentimiento vigente sobre Open Data y Open Finance |
| Artefacto | Motor de perfilamiento y capa de integración externa |
| Respuesta | Entrega un perfil de riesgo con precio personalizado |
| Medida de la respuesta | p95 <= 400 ms |
| Ambiente | Operación normal a carga nominal |

*Escenario `LAT-02-E1` · PDF §6 Perfilamiento en línea (vida hipotecario) · ASR: Sí.*

---

## HA-04 · Perfilamiento en línea en pico de originación

> Como cliente en originación de crédito, cuando otorgo el consentimiento y se dispara el perfilamiento con Open Data / Open Finance, dado que el sistema está en el pico de originación hipotecaria de fin de mes, quiero un perfil de riesgo con precio personalizado para cerrar mi crédito sin salir del flujo aunque sea fin de mes. Esto debe suceder en p99 ≤ 800 ms.

| Parte | Contenido |
|---|---|
| Fuente | Cliente que otorga consentimiento en el flujo de originación |
| Estímulo | Se dispara el perfilamiento con consentimiento vigente sobre Open Data y Open Finance |
| Artefacto | Motor de perfilamiento y capa de integración externa |
| Respuesta | Entrega un perfil de riesgo con precio personalizado |
| Medida de la respuesta | p99 <= 800 ms |
| Ambiente | Pico de originación hipotecaria de fin de mes |

*Escenario `LAT-02-E2` · PDF §6 Perfilamiento en línea (vida hipotecario) · ASR: Sí.*

---

## HA-05 · Suscripción y emisión en operación normal

> Como cliente, cuando acepto la oferta que se me presenta, dado que el sistema está en operación normal, quiero la decisión de suscripción y la póliza emitida para quedar cubierto dentro del mismo flujo. Esto debe suceder en p95 ≤ 1,5 s desde la aceptación hasta la póliza emitida.

| Parte | Contenido |
|---|---|
| Fuente | Cliente |
| Estímulo | Acepta la oferta que se le presenta |
| Artefacto | Componente de suscripción, cobro y emisión |
| Respuesta | Ejecuta la decisión de suscripción, cobra la prima y emite la póliza |
| Medida de la respuesta | p95 <= 1,5 s desde la aceptación hasta la póliza emitida |
| Ambiente | Operación normal a carga nominal |

*Escenario `LAT-03-E1` · PDF §6 Suscripción y emisión automática · ASR: No.*

---

## HA-06 · Suscripción y emisión en horario pico

> Como cliente, cuando acepto la oferta que se me presenta, dado que el sistema está en horario pico con carga máxima sostenida, quiero la decisión de suscripción y la póliza emitida para quedar cubierto sin percibir espera aunque sea la hora de mayor demanda. Esto debe suceder en p99 ≤ 3 s desde la aceptación hasta la póliza emitida.

| Parte | Contenido |
|---|---|
| Fuente | Cliente |
| Estímulo | Acepta la oferta que se le presenta |
| Artefacto | Componente de suscripción, cobro y emisión |
| Respuesta | Ejecuta la decisión de suscripción, cobra la prima y emite la póliza |
| Medida de la respuesta | p99 <= 3 s desde la aceptación hasta la póliza emitida |
| Ambiente | Horario pico con carga máxima sostenida |

*Escenario `LAT-03-E2` · PDF §6 Suscripción y emisión automática · ASR: No.*

---

## HA-07 · Presupuesto de latencia por dependencia

> Como orquestador del journey de cotización, cuando invoco una dependencia externa de KYC, datos o pago, dado que el sistema está en operación normal, quiero obtener su respuesta dentro del presupuesto asignado para que cada dependencia se mantenga dentro de su propia porción del presupuesto. Esto debe suceder en p95 ≤ 120 ms por dependencia.

| Parte | Contenido |
|---|---|
| Fuente | Orquestador interno de Solventa |
| Estímulo | Emite una llamada saliente a un tercero de KYC, datos o pago |
| Artefacto | Adaptador de integración externa |
| Respuesta | Obtiene la respuesta del tercero dentro del presupuesto asignado a esa dependencia |
| Medida de la respuesta | p95 <= 120 ms por dependencia |
| Ambiente | Operación normal a carga nominal |

*Escenario `LAT-04-E1` · PDF §6 Presupuesto por dependencia externa · ASR: No.*

---

## HA-08 · Corte duro ante dependencia lenta

> Como orquestador del journey de cotización, cuando una dependencia externa excede su presupuesto de latencia, dado que el sistema está operando con un proveedor externo lento, quiero cortar la espera y recuperar el control para aplicar el valor de respaldo dentro del presupuesto del recorrido. Esto debe suceder con timeout duro aplicado a los 700 ms en el 100% de las llamadas.

| Parte | Contenido |
|---|---|
| Fuente | Orquestador interno de Solventa |
| Estímulo | Emite una llamada saliente que excede el presupuesto asignado |
| Artefacto | Adaptador de integración externa con temporizador |
| Respuesta | Corta la espera y devuelve el control al orquestador para que aplique el respaldo |
| Medida de la respuesta | Timeout duro aplicado a los 700 ms en el 100% de las llamadas |
| Ambiente | Operación con proveedor externo lento |

*Escenario `LAT-04-E2` · PDF §6 Presupuesto por dependencia externa · ASR: No.*

---

## HA-09 · Journey de cotización con fuente degradada

> Como socio de distribución, cuando solicito una cotización, dado que el sistema está en operación degradada porque un proveedor de Open Finance no responde dentro de su presupuesto, quiero recibir el precio calculado con el perfil en caché o el valor por defecto, marcado como decisión degradada, para no perder la venta. Esto debe suceder en p95 ≤ 250 ms del journey de cotización.

| Parte | Contenido |
|---|---|
| Fuente | Socio de distribución |
| Estímulo | Solicita una cotización |
| Artefacto | Adaptador de integración y caché de perfil |
| Respuesta | Recibe el precio calculado con el perfil en caché o el valor por defecto, marcado como decisión degradada |
| Medida de la respuesta | p95 <= 250 ms del journey de cotización |
| Ambiente | Operación degradada porque un proveedor de Open Finance no responde dentro de su presupuesto |

*Escenario `LAT-05-E1` · PDF §6 Dependencia degradada · ASR: Sí.*

---

## HA-10 · Cortacircuitos ante degradación sostenida

> Como socio de distribución, cuando solicito cotizaciones de forma continua, dado que el sistema está en operación degradada sostenida porque un proveedor lleva más de 5 minutos sin responder, quiero que todas mis cotizaciones se resuelvan con el valor de respaldo para mantener el canal vendiendo durante toda la caída. Esto debe suceder en el 100% de las cotizaciones del periodo degradado.

| Parte | Contenido |
|---|---|
| Fuente | Socio de distribución |
| Estímulo | Solicita cotizaciones de forma continua |
| Artefacto | Cortacircuitos del adaptador de integración |
| Respuesta | Todas sus cotizaciones se resuelven con el valor de respaldo |
| Medida de la respuesta | 100% de las cotizaciones resueltas con valor de respaldo |
| Ambiente | Operación degradada sostenida porque un proveedor lleva más de 5 minutos sin responder |

*Escenario `LAT-05-E2` · PDF §6 Dependencia degradada · ASR: Sí.*

---

## HA-11 · Consulta de estado desde el canal propio

> Como cliente asegurado, cuando consulto el estado de mi póliza o de mi siniestro desde el cliente web o móvil, dado que el sistema está en operación normal, quiero ver el estado vigente para resolver mi duda sin recurrir al canal telefónico. Esto debe suceder en p95 ≤ 150 ms.

| Parte | Contenido |
|---|---|
| Fuente | Cliente desde el cliente web o móvil |
| Estímulo | Consulta el estado de su póliza o de su siniestro |
| Artefacto | Servicios de consulta de póliza y siniestro |
| Respuesta | Devuelve el estado vigente de la póliza o del siniestro |
| Medida de la respuesta | p95 <= 150 ms |
| Ambiente | Operación normal a carga nominal |

*Escenario `LAT-06-E1` · PDF §6 Consulta de póliza y estado de siniestro · ASR: No.*

---

## HA-12 · Consulta de estado desde el canal de socios

> Como socio de distribución, cuando consulto el estado de una póliza a través de la API, dado que el sistema está en horario pico, quiero recibir el estado vigente para resolverlo dentro de mi propia interfaz de atención. Esto debe suceder en p99 ≤ 300 ms.

| Parte | Contenido |
|---|---|
| Fuente | Socio de distribución |
| Estímulo | Consulta el estado de una póliza a través de la API |
| Artefacto | Servicios de consulta y gateway de APIs de socios |
| Respuesta | Devuelve el estado vigente de la póliza consultada |
| Medida de la respuesta | p99 <= 300 ms |
| Ambiente | Horario pico con carga máxima sostenida |

*Escenario `LAT-06-E2` · PDF §6 Consulta de póliza y estado de siniestro · ASR: No.*

### Escalabilidad

## HA-13 · Caudal sostenido durante la campaña

> Como socio de distribución, cuando lanzo una promoción y el tráfico de cotización crece 100×, dado que el sistema está en carga transitoria alta, quiero que se sostenga el volumen completo de cotizaciones para convertir la campaña en ventas. Esto debe suceder operando con normalidad a 500 cotizaciones/min y escalando hasta 50.000 cotizaciones/min durante 30 minutos consecutivos.

| Parte | Contenido |
|---|---|
| Fuente | Usuarios finales del socio de distribución |
| Estímulo | El socio lanza una promoción y el tráfico de cotización crece 100 veces |
| Artefacto | Servicio de cotización y su infraestructura de cómputo elástica |
| Respuesta | Atiende el caudal completo de cotizaciones que genera la campaña |
| Medida de la respuesta | 500 cotizaciones/min nominales, escalando a 50.000 cotizaciones/min durante 30 min consecutivos |
| Ambiente | Carga transitoria alta por campaña comercial |

*Escenario `ESC-01-E1` · PDF §6 Campaña masiva de socio · ASR: Sí.*

---

## HA-14 · Tiempo de aprovisionamiento de capacidad

> Como controlador de autoescalado, cuando el caudal de cotizaciones supera el umbral configurado, dado que el sistema está en la rampa de carga inicial de la campaña, quiero incorporar las réplicas adicionales al balanceo para absorber el crecimiento antes de que la cola se acumule. Esto debe suceder con la capacidad ampliada disponible en ≤ 60 s desde el disparo.

| Parte | Contenido |
|---|---|
| Fuente | Controlador de autoescalado |
| Estímulo | El caudal de cotizaciones supera el umbral de escalado configurado |
| Artefacto | Controlador de autoescalado del servicio de cotización |
| Respuesta | Aprovisiona las réplicas adicionales necesarias y las incorpora al balanceo |
| Medida de la respuesta | Capacidad ampliada disponible <= 60 s desde el disparo |
| Ambiente | Rampa de carga al inicio de la campaña |

*Escenario `ESC-01-E2` · PDF §6 Campaña masiva de socio · ASR: Sí.*

---

## HA-15 · Caudal de perfilamiento en el cierre de mes

> Como banco aliado, cuando concentro los cierres de crédito en la ventana de fin de mes, dado que el sistema está en carga alta programada de fin de mes, quiero que se generen los perfilamientos con su oferta de vida hipotecario para no perder la originación. Esto debe suceder procesando ≥ 20.000 perfilamientos con oferta por hora, sostenidos durante 4 horas consecutivas.

| Parte | Contenido |
|---|---|
| Fuente | Banco aliado |
| Estímulo | Concentran los cierres de crédito en la ventana de cierre de mes |
| Artefacto | Motor de perfilamiento y su capacidad de cómputo |
| Respuesta | Genera los perfilamientos y las ofertas de vida hipotecario del lote |
| Medida de la respuesta | 20.000 perfilamientos con oferta/hora sostenidos durante 4 h consecutivas |
| Ambiente | Carga alta programada de fin de mes |

*Escenario `ESC-02-E1` · PDF §6 Originación hipotecaria a fin de mes · ASR: No.*

---

## HA-16 · Aislamiento del tráfico en línea durante el cierre

> Como cliente del canal en línea, cuando cotizo mientras corre el pico de originación hipotecaria, dado que el sistema está en carga alta programada de fin de mes, quiero recibir mi cotización con el mismo desempeño de siempre para completar mi compra sin espera adicional. Esto debe suceder en p95 ≤ 250 ms durante toda la ventana del pico.

| Parte | Contenido |
|---|---|
| Fuente | Clientes del canal en línea |
| Estímulo | Cotizan mientras corre el pico de originación hipotecaria |
| Artefacto | Servicio de cotización en línea |
| Respuesta | Atiende el tráfico en línea con el mismo desempeño de la operación normal |
| Medida de la respuesta | p95 de cotización <= 250 ms durante toda la ventana del pico |
| Ambiente | Carga alta programada de fin de mes con tráfico en línea concurrente |

*Escenario `ESC-02-E2` · PDF §6 Originación hipotecaria a fin de mes · ASR: No.*

---

## HA-17 · Absorción del pico de eventos

> Como fuente de telemetría climática, cuando emito la ráfaga de eventos que dispara pólizas paramétricas, dado que el sistema está en un evento masivo simultáneo, quiero que los eventos se absorban con contrapresión para que cada asegurado entre al pago automático. Esto debe suceder absorbiendo ≥ 1.000.000 de eventos en 10 minutos.

| Parte | Contenido |
|---|---|
| Fuente | Proveedor de datos de clima o de vuelos |
| Estímulo | Un evento climático dispara la emisión masiva de eventos paramétricos |
| Artefacto | Canal de eventos y su almacenamiento de rezago |
| Respuesta | Ingiere y persiste los eventos aplicando contrapresión sobre el emisor |
| Medida de la respuesta | 1.000.000 de eventos absorbidos en 10 min |
| Ambiente | Evento masivo simultáneo |

*Escenario `ESC-03-E1` · PDF §6 Evento paramétrico masivo · ASR: Sí.*

---

## HA-18 · Drenado completo de la cola de eventos

> Como canal de eventos, cuando entrego el rezago acumulado durante el pico, dado que el sistema está en recuperación posterior al evento masivo, quiero que cada evento se procese y dispare su pago automático una sola vez para que cada asegurado reciba su indemnización íntegra. Esto debe suceder con el 100% de los eventos encolados procesados exactamente una vez.

| Parte | Contenido |
|---|---|
| Fuente | Canal de eventos |
| Estímulo | La cola acumula rezago tras el pico de ingesta |
| Artefacto | Procesador de siniestros paramétricos |
| Respuesta | Procesa la totalidad de los eventos encolados y ejecuta los pagos automaticos |
| Medida de la respuesta | 100% de los eventos encolados procesados exactamente una vez |
| Ambiente | Recuperación posterior al evento masivo |

*Escenario `ESC-03-E2` · PDF §6 Evento paramétrico masivo · ASR: Sí.*

---

## HA-19 · Ventana de reprocesamiento masivo

> Como área de riesgo, cuando ordeno el recálculo de perfiles con las nuevas fuentes de Open Data, dado que el sistema está en ejecución programada fuera de la ventana pico, quiero que se reprocese la cartera completa para mantener la tarificación vigente. Esto debe suceder reprocesando ≥ 10 M de perfiles en menos de 2 horas.

| Parte | Contenido |
|---|---|
| Fuente | Área de riesgo |
| Estímulo | Ordena el recálculo de perfiles con nuevas fuentes de Open Data |
| Artefacto | Pipeline de procesamiento por lotes |
| Respuesta | Recalcula el universo completo de perfiles con las fuentes nuevas |
| Medida de la respuesta | 10 M de perfiles reprocesados en < 2 h |
| Ambiente | Ejecución en segundo plano fuera de la ventana pico |

*Escenario `ESC-04-E1` · PDF §6 Reprocesamiento de perfiles (batch) · ASR: No.*

---

## HA-20 · Aislamiento del tráfico en línea durante el lote

> Como cliente del canal en línea, cuando cotizo mientras corre el lote de reprocesamiento, dado que el sistema está ejecutando lote y tráfico en línea de forma concurrente, quiero recibir mi cotización con el desempeño de la operación normal para no percibir el proceso de fondo. Esto debe suceder en p95 ≤ 250 ms durante toda la ejecución del lote.

| Parte | Contenido |
|---|---|
| Fuente | Cliente del canal en línea |
| Estímulo | Cursan tráfico mientras corre el lote de reprocesamiento |
| Artefacto | Servicios en línea de cotización y perfilamiento |
| Respuesta | Atiende el tráfico en línea con el desempeño de la operación normal |
| Medida de la respuesta | p95 de cotización <= 250 ms durante toda la ejecución del lote |
| Ambiente | Ejecución concurrente de lote y tráfico en línea |

*Escenario `ESC-04-E2` · PDF §6 Reprocesamiento de perfiles (batch) · ASR: No.*

---

## HA-21 · Concurrencia del ecosistema ampliado

> Como socio de distribución, cuando consumo la API junto a los demás socios activos, dado que el sistema está en operación normal con el ecosistema completo, quiero que mi cuota se atienda íntegra para sostener mi propio canal de venta. Esto debe suceder con 50 socios concurrentes atendidos, cada uno dentro de su cuota.

| Parte | Contenido |
|---|---|
| Fuente | Socio de distribución |
| Estímulo | Consume la API de forma concurrente junto a los demás socios activos |
| Artefacto | Gateway de APIs de socios |
| Respuesta | Atiende de forma concurrente el tráfico de todos los socios activos |
| Medida de la respuesta | 50 socios concurrentes atendidos con su cuota propia |
| Ambiente | Operación normal con el ecosistema completo de 50 socios |

*Escenario `ESC-05-E1` · PDF §6 Crecimiento del ecosistema de socios · ASR: Sí.*

---

## HA-22 · Aislamiento de carga entre socios

> Como socio de distribución, cuando consumo por encima de la cuota que tengo asignada, dado que el sistema está en operación con múltiples socios activos, quiero que el exceso se contenga dentro de mi propia cuota para que el resto del ecosistema conserve su capacidad íntegra. Esto debe suceder con la cuota por socio respetada en el 100% de las peticiones.

| Parte | Contenido |
|---|---|
| Fuente | Un socio de distribución individual |
| Estímulo | Consume por encima de la cuota que tiene asignada |
| Artefacto | Gateway de APIs de socios con control de cuotas |
| Respuesta | Contiene el exceso dentro de la cuota del socio emisor y preserva el servicio del resto |
| Medida de la respuesta | Cuota por socio respetada en el 100% de las peticiones |
| Ambiente | Operación con múltiples socios activos |

*Escenario `ESC-05-E2` · PDF §6 Crecimiento del ecosistema de socios · ASR: Sí.*

---

## HA-23 · Escalado por región del nuevo mercado

> Como cliente de un mercado nuevo, cuando cotizo en la región recién habilitada, dado que el sistema está en operación normal con dos regiones activas, quiero recibir mi cotización con el desempeño de la región original para tener la misma experiencia desde el primer día. Esto debe suceder sosteniendo 500 cotizaciones/min en la región nueva conservando el p95 ≤ 250 ms de la región existente.

| Parte | Contenido |
|---|---|
| Fuente | Cliente de un mercado nuevo |
| Estímulo | Solicita una cotización en la región recién habilitada |
| Artefacto | Despliegue por región y núcleo de dominio compartido |
| Respuesta | La región nueva atiende su carga y la región existente conserva su desempeño |
| Medida de la respuesta | 500 cotizaciones/min en la región nueva conservando p95 <= 250 ms en la región existente |
| Ambiente | Operación normal con dos regiones activas |

*Escenario `ESC-06-E1` · PDF §6 Expansión a nuevo país · ASR: No.*

---

## HA-24 · Onboarding del nuevo país

> Como negocio de Solventa, cuando apruebo la habilitación de un mercado nuevo, dado que el sistema está en expansión regional planificada, quiero el país operativo con configuración local acotada para abrir México, Chile o Perú sin reescribir el núcleo. Esto debe suceder con el onboarding de país completado en ≤ 4 semanas calendario.

| Parte | Contenido |
|---|---|
| Fuente | Negocio / expansión internacional |
| Estímulo | Aprueba la habilitación de un mercado nuevo |
| Artefacto | Plataforma completa y su configuración por país |
| Respuesta | El país queda operativo con configuración y componentes locales acotados |
| Medida de la respuesta | Onboarding de país completado en <= 4 semanas calendario |
| Ambiente | Expansión regional planificada |

*Escenario `ESC-06-E2` · PDF §6 Expansión a nuevo país · ASR: No.*

### Disponibilidad — prioridad más baja

Estas historias anclan el requisito de calidad del PDF §6.3. **No entran a la implementación actual**; es el eje de menor prioridad.

<details>
<summary>HA-25 a HA-36 (disponibilidad)</summary>

## HA-25 · Continuidad de los journeys críticos


> **Prioridad más baja.** Requisito de calidad del PDF §6.3. No entra a la implementación actual (mismo criterio que seguridad, modificación e integración).

> Como cliente asegurado, cuando curso transacciones de venta y de reporte de siniestro de forma continua, dado que el sistema está en operación continua 24/7, quiero que mis transacciones se atiendan sin interrupción para comprar y reportar a cualquier hora del día. Esto debe suceder con una disponibilidad ≥ 99,97% mensual.

| Parte | Contenido |
|---|---|
| Fuente | Cliente asegurado |
| Estímulo | Cursa transacciones de venta y de reporte de siniestro de forma continua |
| Artefacto | Journeys críticos de venta y de siniestros |
| Respuesta | Atiende las transacciones de los journeys críticos |
| Medida de la respuesta | Disponibilidad >= 99,97% mensual |
| Ambiente | Operación continua 24/7 |

*Escenario `DIS-01-E1` · PDF §6 Journeys críticos (venta y siniestros) · ASR: Sí.*

---

## HA-26 · Detección y retiro de instancia defectuosa


> **Prioridad más baja.** Requisito de calidad del PDF §6.3. No entra a la implementación actual (mismo criterio que seguridad, modificación e integración).

> Como monitor de salud de la plataforma, cuando detecto que una instancia de un servicio crítico deja de responder al sondeo, dado que el sistema está en falla puntual de una instancia, quiero retirarla del balanceo y enrutar el tráfico a las instancias sanas para que todo cliente sea atendido por un nodo sano. Esto debe suceder con un tiempo de detección y retiro ≤ 30 s.

| Parte | Contenido |
|---|---|
| Fuente | Monitor de salud de la plataforma |
| Estímulo | Una instancia de un servicio crítico deja de responder al sondeo |
| Artefacto | Monitor de salud y balanceador de carga |
| Respuesta | Retira la instancia del balanceo y enruta el tráfico a las instancias sanas |
| Medida de la respuesta | Tiempo de detección y retiro <= 30 s |
| Ambiente | Falla puntual de una instancia |

*Escenario `DIS-01-E2` · PDF §6 Journeys críticos (venta y siniestros) · ASR: Sí.*

---

## HA-27 · Continuidad del servicio de dinero


> **Prioridad más baja.** Requisito de calidad del PDF §6.3. No entra a la implementación actual (mismo criterio que seguridad, modificación e integración).

> Como cliente asegurado, cuando ejecuto un movimiento de dinero con Solventa, dado que el sistema está en procesamiento transaccional financiero en operación normal, quiero que el movimiento se ejecute y se me confirme para tener certeza sobre mi prima o mi indemnización. Esto debe suceder con una disponibilidad ≥ 99,99% mensual del servicio de cobros y pagos.

| Parte | Contenido |
|---|---|
| Fuente | Cliente asegurado |
| Estímulo | Ejecuta un movimiento de dinero con Solventa (pago de prima o cobro de indemnización) |
| Artefacto | Servicio de cobros y pagos |
| Respuesta | Ejecuta el movimiento de dinero y lo confirma al originador |
| Medida de la respuesta | Disponibilidad >= 99,99% mensual del servicio de cobros y pagos |
| Ambiente | Procesamiento transaccional financiero en operación normal |

*Escenario `DIS-02-E1` · PDF §6 Recaudo y pago de indemnizaciones · ASR: Sí.*

---

## HA-28 · Idempotencia ante reintento del medio de pago


> **Prioridad más baja.** Requisito de calidad del PDF §6.3. No entra a la implementación actual (mismo criterio que seguridad, modificación e integración).

> Como pasarela de pagos, cuando reintento una operación ya confirmada tras un corte de comunicación, dado que el sistema está en recuperación tras falla de comunicación, quiero que reconozca la operación como ya aplicada y conserve un único movimiento para que el asegurado vea exactamente un cargo. Esto debe suceder con 0 transacciones duplicadas o perdidas.

| Parte | Contenido |
|---|---|
| Fuente | Pasarela de pagos |
| Estímulo | Reintenta una operación ya confirmada tras un corte de comunicación |
| Artefacto | Servicio de cobros y pagos y su proceso de conciliación |
| Respuesta | Reconoce la operación como ya aplicada y conserva un único movimiento |
| Medida de la respuesta | 0 transacciones duplicadas o perdidas |
| Ambiente | Recuperación tras falla de comunicación |

*Escenario `DIS-02-E2` · PDF §6 Recaudo y pago de indemnizaciones · ASR: Sí.*

---

## HA-29 · Recuperación del servicio ante pérdida de zona


> **Prioridad más baja.** Requisito de calidad del PDF §6.3. No entra a la implementación actual (mismo criterio que seguridad, modificación e integración).

> Como infraestructura de nube, cuando pierdo una zona de disponibilidad, dado que el sistema está en falla parcial de infraestructura durante el restablecimiento del servicio, quiero que la atención del tráfico se reanude desde las zonas sanas para que la caída sea invisible para el cliente. Esto debe suceder con un RTO ≤ 10 min.

| Parte | Contenido |
|---|---|
| Fuente | Infraestructura de nube |
| Estímulo | Se pierde una zona de disponibilidad |
| Artefacto | Despliegue multi-zona de Solventa |
| Respuesta | Reanuda la atención del tráfico desde las zonas sanas |
| Medida de la respuesta | RTO <= 10 min |
| Ambiente | Falla parcial de infraestructura, restablecimiento del servicio |

*Escenario `DIS-03-E1` · PDF §6 Caida de una zona de nube · ASR: Sí.*

---

## HA-30 · Recuperación del estado ante pérdida de zona


> **Prioridad más baja.** Requisito de calidad del PDF §6.3. No entra a la implementación actual (mismo criterio que seguridad, modificación e integración).

> Como infraestructura de nube, cuando pierdo una zona de disponibilidad, dado que el sistema está en falla parcial de infraestructura durante el restablecimiento del estado, quiero que el estado se recupere desde las réplicas de las zonas sanas para que toda operación reciente sobreviva a la caída. Esto debe suceder con un RPO ≤ 30 s.

| Parte | Contenido |
|---|---|
| Fuente | Infraestructura de nube |
| Estímulo | Se pierde una zona de disponibilidad |
| Artefacto | Réplicas de datos entre zonas |
| Respuesta | Recupera el estado del sistema desde las réplicas de las zonas sanas |
| Medida de la respuesta | RPO <= 30 s |
| Ambiente | Falla parcial de infraestructura, restablecimiento del estado |

*Escenario `DIS-03-E2` · PDF §6 Caida de una zona de nube · ASR: Sí.*

---

## HA-31 · Failover a la región secundaria


> **Prioridad más baja.** Requisito de calidad del PDF §6.3. No entra a la implementación actual (mismo criterio que seguridad, modificación e integración).

> Como infraestructura de nube, cuando pierdo la región primaria completa, dado que el sistema está en falla regional catastrófica durante la conmutación de sitio, quiero que se active el failover a la región secundaria y se reanude el servicio para sostener la operación del negocio ante un desastre. Esto debe suceder con un RTO ≤ 5 min.

| Parte | Contenido |
|---|---|
| Fuente | Infraestructura de nube |
| Estímulo | Se pierde la región primaria completa |
| Artefacto | Despliegue multi-región de Solventa |
| Respuesta | Activa el failover a la región secundaria y reanuda el servicio |
| Medida de la respuesta | RTO <= 5 min |
| Ambiente | Falla regional catastrófica, conmutación de sitio |

*Escenario `DIS-04-E1` · PDF §6 Caida de una región completa · ASR: No.*

---

## HA-32 · Preservación de transacciones confirmadas


> **Prioridad más baja.** Requisito de calidad del PDF §6.3. No entra a la implementación actual (mismo criterio que seguridad, modificación e integración).

> Como infraestructura de nube, cuando pierdo la región primaria completa, dado que el sistema está en falla regional catastrófica durante la reconciliación de datos, quiero que la región secundaria conserve todas las transacciones ya confirmadas para que todo cobro e indemnización confirmados sobrevivan a la conmutación. Esto debe suceder con el 100% de las transacciones confirmadas preservadas.

| Parte | Contenido |
|---|---|
| Fuente | Infraestructura de nube |
| Estímulo | Se pierde la región primaria completa |
| Artefacto | Replicación de transacciones entre regiones |
| Respuesta | Conserva en la región secundaria todas las transacciones ya confirmadas |
| Medida de la respuesta | 100% de las transacciones confirmadas preservadas |
| Ambiente | Falla regional catastrófica, reconciliación de datos |

*Escenario `DIS-04-E2` · PDF §6 Caida de una región completa · ASR: No.*

---

## HA-33 · Continuidad de la venta sin la fuente externa


> **Prioridad más baja.** Requisito de calidad del PDF §6.3. No entra a la implementación actual (mismo criterio que seguridad, modificación e integración).

> Como proveedor de Open Finance o de datos, cuando dejo de responder por completo, dado que el sistema está en falla total de integración externa, quiero que la venta se sostenga con el perfil disponible en caché para que mi caída no detenga el negocio de Solventa. Esto debe suceder con una disponibilidad del journey de venta ≥ 99,9% mensual.

| Parte | Contenido |
|---|---|
| Fuente | Proveedor de Open Finance o de datos |
| Estímulo | Deja de responder por completo |
| Artefacto | Journey de venta y caché de perfil |
| Respuesta | Sostiene la venta con el perfil disponible en caché |
| Medida de la respuesta | Disponibilidad del journey de venta >= 99,9% mensual |
| Ambiente | Falla total de integración externa |

*Escenario `DIS-05-E1` · PDF §6 Dependencia externa caida · ASR: Sí.*

---

## HA-34 · Reintroducción del proveedor recuperado


> **Prioridad más baja.** Requisito de calidad del PDF §6.3. No entra a la implementación actual (mismo criterio que seguridad, modificación e integración).

> Como proveedor de Open Finance o de datos, cuando restablezco mi servicio después de la interrupción, dado que el sistema está en reintroducción del servicio recuperado, quiero que se me reintegre y se refresquen los perfiles servidos desde caché para que las cotizaciones vuelvan a apoyarse en datos vigentes. Esto debe suceder con los perfiles refrescados ≤ 15 min desde el restablecimiento.

| Parte | Contenido |
|---|---|
| Fuente | Proveedor de Open Finance o de datos |
| Estímulo | Restablece su servicio despues de la interrupción |
| Artefacto | Adaptador de integración y componente sincronizador de estado |
| Respuesta | Reintegra el proveedor y refresca los perfiles que se sirvieron desde caché |
| Medida de la respuesta | Perfiles refrescados <= 15 min desde el restablecimiento |
| Ambiente | Reintroducción del servicio recuperado |

*Escenario `DIS-05-E2` · PDF §6 Dependencia externa caida · ASR: Sí.*

---

## HA-35 · Despliegue sin interrupción del servicio


> **Prioridad más baja.** Requisito de calidad del PDF §6.3. No entra a la implementación actual (mismo criterio que seguridad, modificación e integración).

> Como equipo de desarrollo, cuando despliego una versión nueva en producción, dado que el sistema está en actualización continua, quiero publicar la versión y trasladar el tráfico sin interrumpir el servicio para liberar varias veces al día sin ventanas de mantenimiento. Esto debe suceder con 0 s de indisponibilidad por despliegue.

| Parte | Contenido |
|---|---|
| Fuente | Equipo de desarrollo (SRE/Dev) |
| Estímulo | Despliega una versión nueva en producción |
| Artefacto | Cadena de despliegue y servicios de negocio |
| Respuesta | Publica la versión nueva y traslada el tráfico sin interrumpir el servicio |
| Medida de la respuesta | 0 s de indisponibilidad por despliegue |
| Ambiente | Actualización continua en producción |

*Escenario `DIS-06-E1` · PDF §6 Despliegues y aislamiento de fallos · ASR: No.*

---

## HA-36 · Contención de la falla de un módulo no crítico


> **Prioridad más baja.** Requisito de calidad del PDF §6.3. No entra a la implementación actual (mismo criterio que seguridad, modificación e integración).

> Como módulo no crítico de la plataforma, cuando fallo en producción durante la operación, dado que el sistema está en falla parcial de un módulo no crítico, quiero que la falla quede contenida y que la venta y el pago de siniestros sigan operando para que un componente secundario no arrastre al negocio. Esto debe suceder con el 100% de disponibilidad de venta y pago de siniestros durante la falla.

| Parte | Contenido |
|---|---|
| Fuente | Módulo no crítico de la plataforma |
| Estímulo | Falla en producción durante la operación |
| Artefacto | Frontera de aislamiento entre módulos |
| Respuesta | Contiene la falla y mantiene operativos la venta y el pago de siniestros |
| Medida de la respuesta | 100% de disponibilidad de venta y pago de siniestros durante la falla |
| Ambiente | Falla parcial de un módulo no crítico |

*Escenario `DIS-06-E2` · PDF §6 Despliegues y aislamiento de fallos · ASR: No.*

</details>

### Seguridad, modificación e integración — menor prioridad

## HA-37 · Protección de la información en tránsito

> Como servicio interno de Solventa, cuando transmito datos personales y financieros hacia otro componente, dado que el sistema está en operación normal con datos en movimiento, quiero que la información viaje sobre canal cifrado con identidad mutua verificada para que solo los componentes autorizados puedan leerla. Esto debe suceder con el 100% del tráfico con datos sensibles cifrado en tránsito.

| Parte | Contenido |
|---|---|
| Fuente | Servicios internos de Solventa |
| Estímulo | Transmiten datos personales y financieros entre componentes |
| Artefacto | Canales de comunicación de la plataforma |
| Respuesta | Transporta la información sensible sobre canal cifrado con identidad mutua verificada |
| Medida de la respuesta | 100% del tráfico con datos sensibles cifrado en tránsito |
| Ambiente | Operación normal, datos en movimiento |

*Escenario `SEG-01-E1` · PDF §6 Datos personales y financieros · ASR: No.*

---

## HA-38 · Protección de la información en reposo

> Como servicio interno de Solventa, cuando persisto datos personales y medios de pago, dado que el sistema está en operación normal con datos en reposo, quiero que la información quede cifrada y que el medio de pago se sustituya por un token para cumplir PCI-DSS y proteger la identidad del asegurado. Esto debe suceder con el 100% de los campos de PII y de medio de pago tokenizados en reposo.

| Parte | Contenido |
|---|---|
| Fuente | Servicios internos de Solventa |
| Estímulo | Persisten datos personales y medios de pago |
| Artefacto | Almacenes de datos y bóveda de tokenización |
| Respuesta | Almacena la información cifrada y sustituye el medio de pago por un token |
| Medida de la respuesta | 100% de los campos de PII y de medio de pago tokenizados en reposo |
| Ambiente | Operación normal, datos en reposo |

*Escenario `SEG-01-E2` · PDF §6 Datos personales y financieros · ASR: No.*

---

## HA-39 · Registro auditable del consentimiento

> Como cliente, cuando otorgo consentimiento de acceso a mis datos de Open Finance, dado que el sistema está en operación normal durante el otorgamiento, quiero que el consentimiento quede registrado con evidencia verificable e inmutable para poder demostrar qué autoricé y cuándo. Esto debe suceder con el 100% de los otorgamientos con registro auditable e inmutable.

| Parte | Contenido |
|---|---|
| Fuente | Cliente |
| Estímulo | Otorga consentimiento de acceso a sus datos de Open Finance |
| Artefacto | Servicio de consentimiento y su registro de evidencia |
| Respuesta | Registra el consentimiento con evidencia verificable e inmutable |
| Medida de la respuesta | 100% de los otorgamientos con registro auditable e inmutable |
| Ambiente | Operación normal, otorgamiento de consentimiento |

*Escenario `SEG-02-E1` · PDF §6 Consentimiento Open Finance · ASR: Sí.*

---

## HA-40 · Propagación efectiva de la revocación

> Como cliente, cuando revoco un consentimiento otorgado previamente, dado que el sistema está en operación normal durante la revocación, quiero que la revocación se propague a todos los consumidores y se restrinja el acceso al dato para recuperar el control efectivo sobre mi información. Esto debe suceder con un tiempo de propagación de la revocación ≤ 5 min.

| Parte | Contenido |
|---|---|
| Fuente | Cliente |
| Estímulo | Revoca un consentimiento otorgado previamente |
| Artefacto | Servicio de consentimiento y todos sus consumidores |
| Respuesta | Propaga la revocación a todos los consumidores y restringe el acceso al dato |
| Medida de la respuesta | Tiempo de propagación de la revocación <= 5 min |
| Ambiente | Operación normal, revocación de consentimiento |

*Escenario `SEG-02-E2` · PDF §6 Consentimiento Open Finance · ASR: Sí.*

---

## HA-41 · Uso exclusivo de variables autorizadas

> Como motor de perfilamiento, cuando solicito variables de Open Data para calcular un perfil de riesgo, dado que el sistema está en operación normal, quiero recuperar exclusivamente las variables declaradas en el propósito autorizado para respetar el principio de minimización del dato. Esto debe suceder con el 100% de las variables consumidas presentes en el catálogo autorizado.

| Parte | Contenido |
|---|---|
| Fuente | Motor de perfilamiento |
| Estímulo | Solicita variables de Open Data para calcular un perfil de riesgo |
| Artefacto | Componente de perfilamiento y catálogo de variables autorizadas |
| Respuesta | Recupera exclusivamente las variables declaradas en el propósito autorizado |
| Medida de la respuesta | 100% de las variables consumidas presentes en el catálogo autorizado |
| Ambiente | Operación normal |

*Escenario `SEG-03-E1` · PDF §6 Minimización en el perfilamiento · ASR: No.*

---

## HA-42 · Anonimización para explotación analítica

> Como equipo de analítica, cuando solicito el conjunto de perfiles para explotación analítica, dado que el sistema está en explotación analítica, quiero recibir el conjunto anonimizado con el linaje del dato registrado para modelar preservando la identidad de cada asegurado. Esto debe suceder con el 100% de los registros del almacén analítico anonimizados.

| Parte | Contenido |
|---|---|
| Fuente | Equipo de analítica |
| Estímulo | Solicita el conjunto de perfiles para explotación analítica |
| Artefacto | Pipeline de anonimización y almacén analítico |
| Respuesta | Entrega el conjunto anonimizado con el linaje del dato registrado |
| Medida de la respuesta | 100% de los registros del almacén analítico anonimizados |
| Ambiente | Explotación analítica |

*Escenario `SEG-03-E2` · PDF §6 Minimización en el perfilamiento · ASR: No.*

---

## HA-43 · Reconstrucción de una decisión de suscripción

> Como actuaría, cuando solicito justificar el precio de una suscripción ya emitida, dado que el sistema está en auditoría interna, quiero recibir las entradas, la versión de reglas y el resultado que produjeron la decisión para explicar el precio ante quien lo cuestione. Esto debe suceder con el 100% de las decisiones de suscripción reconstruibles.

| Parte | Contenido |
|---|---|
| Fuente | Actuaría |
| Estímulo | Solicita justificar el precio de una suscripción ya emitida |
| Artefacto | Motor de rating y suscripción junto con el almacén de trazas |
| Respuesta | Entrega las entradas, la versión de reglas y el resultado que produjeron la decisión |
| Medida de la respuesta | 100% de las decisiones de suscripción reconstruibles |
| Ambiente | Auditoría interna |

*Escenario `SEG-04-E1` · PDF §6 Explicabilidad y auditoría de decisiones · ASR: Sí.*

---

## HA-44 · Entrega de evidencia al regulador

> Como regulador, cuando requiero la evidencia de decisiones emitidas dentro de los últimos 5 años, dado que el sistema está atendiendo un requerimiento regulatorio, quiero recibir el expediente de decisión del periodo requerido para verificar el cumplimiento normativo de la aseguradora. Esto debe suceder con la evidencia entregada ≤ 5 días hábiles.

| Parte | Contenido |
|---|---|
| Fuente | Regulador |
| Estímulo | Requiere la evidencia de decisiones emitidas dentro de los últimos 5 años |
| Artefacto | Almacén de trazas históricas y componente de reportes |
| Respuesta | Recupera y entrega el expediente de decisión del periodo requerido |
| Medida de la respuesta | Evidencia entregada <= 5 días hábiles |
| Ambiente | Requerimiento regulatorio |

*Escenario `SEG-04-E2` · PDF §6 Explicabilidad y auditoría de decisiones · ASR: Sí.*

---

## HA-45 · Autorización por alcance en el consumo de la API

> Como socio de distribución, cuando invoco una operación de la API con mis credenciales vigentes, dado que el sistema está en operación normal, quiero que se me autentique y se me autoricen únicamente los alcances contratados para operar mi canal dentro de lo que efectivamente acordé. Esto debe suceder con el 100% de las peticiones atendidas dentro del alcance autorizado.

| Parte | Contenido |
|---|---|
| Fuente | Socio de distribución |
| Estímulo | Invoca una operación de la API con sus credenciales vigentes |
| Artefacto | API Gateway y servicio de autorización |
| Respuesta | Autentica al socio y autoriza únicamente los alcances que tiene contratados |
| Medida de la respuesta | 100% de las peticiones atendidas dentro del alcance autorizado |
| Ambiente | Operación normal |

*Escenario `SEG-05-E1` · PDF §6 API de socios · ASR: No.*

---

## HA-46 · Rotación programada de credenciales

> Como equipo de seguridad, cuando ejecuto el ciclo de rotación de credenciales de un socio, dado que el sistema está en mantenimiento programado de seguridad, quiero emitir la credencial nueva y retirar la anterior conservando el servicio del socio para reducir la ventana de exposición sin cortar su operación. Esto debe suceder con las credenciales rotadas cada ≤ 90 días.

| Parte | Contenido |
|---|---|
| Fuente | Equipo de seguridad |
| Estímulo | Ejecuta el ciclo de rotación de credenciales de un socio |
| Artefacto | Servicio de gestión de credenciales de socios |
| Respuesta | Emite la credencial nueva y retira la anterior conservando el servicio del socio |
| Medida de la respuesta | Credenciales rotadas cada <= 90 días |
| Ambiente | Mantenimiento programado de seguridad |

*Escenario `SEG-05-E2` · PDF §6 API de socios · ASR: No.*

---

## HA-47 · Bloqueo del patron anómalo en la API

> Como actor malicioso, cuando emito un patrón anómalo de peticiones contra la API pública, dado que el sistema está bajo ataque, el sistema identifica el patrón y bloquea el origen conservando el servicio a los usuarios válidos, para que el ataque no degrade la operación legítima. Esto debe suceder con detección y bloqueo ≤ 1 s.

| Parte | Contenido |
|---|---|
| Fuente | Actor malicioso |
| Estímulo | Emite un patron anómalo de peticiones contra la API pública |
| Artefacto | API Gateway y motor de detección de anomalías |
| Respuesta | Identifica el patron y bloquea el origen conservando el servicio a los usuarios válidos |
| Medida de la respuesta | Detección y bloqueo <= 1 s |
| Ambiente | Sistema bajo ataque |

*Escenario `SEG-06-E1` · PDF §6 Ataque o fraude en línea · ASR: Sí.*

---

## HA-48 · Retención de siniestros simulados

> Como actor malicioso, cuando reporto siniestros simulados desde una cuenta comprometida, dado que el sistema está bajo intento de fraude, el sistema retiene el caso para revisión manual y conserva el registro completo del intento, para que el pago automático no se dispare sobre un siniestro inexistente. Esto debe suceder con el 100% de los intentos retenidos con traza completa.

| Parte | Contenido |
|---|---|
| Fuente | Actor malicioso |
| Estímulo | Reporta siniestros simulados desde una cuenta comprometida |
| Artefacto | Motor de detección de fraude y servicio de siniestros |
| Respuesta | Retiene el caso para revisión manual y conserva el registro completo del intento |
| Medida de la respuesta | 100% de los intentos retenidos con traza completa |
| Ambiente | Sistema bajo intento de fraude |

*Escenario `SEG-06-E2` · PDF §6 Ataque o fraude en línea · ASR: Sí.*

---

## HA-49 · Esfuerzo de incorporación del ramo nuevo

> Como área de producto y crecimiento, cuando apruebo el lanzamiento de una línea nueva de seguro, dado que el sistema está en tiempo de desarrollo durante la planificación del cambio, quiero que el ramo nuevo se incorpore al catálogo hasta quedar operativo para sostener el ritmo de lanzamientos que exige el mercado. Esto debe suceder en ≤ 2 semanas-equipo de esfuerzo.

| Parte | Contenido |
|---|---|
| Fuente | Producto y crecimiento |
| Estímulo | Aprueba el lanzamiento de una línea nueva de seguro (por ejemplo mascotas) |
| Artefacto | Modelo de producto y motor de rating |
| Respuesta | Incorpora el ramo nuevo al catálogo hasta dejarlo operativo |
| Medida de la respuesta | <= 2 semanas-equipo de esfuerzo |
| Ambiente | Tiempo de desarrollo, planificación del cambio |

*Escenario `MOD-01-E1` · PDF §6 Nuevo ramo de seguro · ASR: Sí.*

---

## HA-50 · Confinamiento del cambio al módulo de producto

> Como equipo de desarrollo, cuando implemento el ramo nuevo sobre la plataforma existente, dado que el sistema está en tiempo de desarrollo durante la implementación del cambio, quiero confinar la implementación a los componentes de producto y de rating para que abrir una línea no obligue a tocar el núcleo. Esto debe suceder con cero componentes del núcleo modificados.

| Parte | Contenido |
|---|---|
| Fuente | Equipo de desarrollo |
| Estímulo | Implementa el ramo nuevo sobre la plataforma existente |
| Artefacto | Núcleo de dominio y componentes de producto |
| Respuesta | Confina la implementación a los componentes de producto y de rating |
| Medida de la respuesta | Cero componentes del núcleo modificados |
| Ambiente | Tiempo de desarrollo, implementación del cambio |

*Escenario `MOD-01-E2` · PDF §6 Nuevo ramo de seguro · ASR: Sí.*

---

## HA-51 · Alcance del cambio de la fórmula de precio

> Como actuaría, cuando ajusto la fórmula de precio de un producto, dado que el sistema está en tiempo de desarrollo, quiero que la fórmula nueva se aplique de manera confinada al componente de rating para experimentar con precios sin intervenir el resto del sistema. Esto debe suceder con 1 solo componente modificado.

| Parte | Contenido |
|---|---|
| Fuente | Actuaría |
| Estímulo | Ajusta la fórmula de precio de un producto |
| Artefacto | Componente de rating |
| Respuesta | Aplica la fórmula nueva de manera confinada al componente de rating |
| Medida de la respuesta | 1 solo componente modificado |
| Ambiente | Tiempo de desarrollo |

*Escenario `MOD-02-E1` · PDF §6 Cambio en reglas de rating/suscripción · ASR: Sí.*

---

## HA-52 · Publicación aislada de las reglas nuevas

> Como equipo de despliegue, cuando publico en producción la versión nueva de las reglas de rating, dado que el sistema está en despliegue en producción, quiero activar las reglas nuevas dejando el resto de servicios en su versión vigente para que un cambio de precio no implique una liberación completa. Esto debe suceder con cero redespliegues del resto del sistema.

| Parte | Contenido |
|---|---|
| Fuente | Equipo de despliegue |
| Estímulo | Publica en producción la versión nueva de las reglas de rating |
| Artefacto | Componente de rating en producción |
| Respuesta | Activa las reglas nuevas dejando el resto de servicios en su versión vigente |
| Medida de la respuesta | Cero redespliegues del resto del sistema |
| Ambiente | Despliegue en producción |

*Escenario `MOD-02-E2` · PDF §6 Cambio en reglas de rating/suscripción · ASR: Sí.*

---

## HA-53 · Alcance de la absorción del cambio normativo

> Como área de cumplimiento y legal, cuando notifico una exigencia nueva de Finanzas Abiertas o de habeas data, dado que el sistema está en evolución normativa planificada, quiero que la exigencia se absorba dentro de los módulos de cumplimiento para responder al regulador sin abrir una intervención mayor. Esto debe suceder con ≤ 3 módulos modificados.

| Parte | Contenido |
|---|---|
| Fuente | Cumplimiento y legal |
| Estímulo | Notifica una exigencia nueva de Finanzas Abiertas o de habeas data |
| Artefacto | Módulos de consentimiento, datos personales y reportes |
| Respuesta | Absorbe la exigencia dentro de los módulos de cumplimiento |
| Medida de la respuesta | <= 3 módulos modificados |
| Ambiente | Evolución normativa planificada |

*Escenario `MOD-03-E1` · PDF §6 Cambio regulatorio · ASR: No.*

---

## HA-54 · Trazabilidad del cambio normativo

> Como auditoría de cumplimiento, cuando solicito el rastro del cambio normativo implementado, dado que el sistema está en auditoría de cumplimiento, quiero recibir la traza entre la exigencia normativa y los artefactos modificados para demostrar que la norma quedó efectivamente aplicada. Esto debe suceder con el 100% de los cambios normativos trazables a su exigencia de origen.

| Parte | Contenido |
|---|---|
| Fuente | Auditoría de cumplimiento |
| Estímulo | Solicita el rastro del cambio normativo implementado |
| Artefacto | Registro de cambios y matriz de trazabilidad normativa |
| Respuesta | Entrega la traza entre la exigencia normativa y los artefactos modificados |
| Medida de la respuesta | 100% de los cambios normativos trazables a su exigencia de origen |
| Ambiente | Auditoría de cumplimiento |

*Escenario `MOD-03-E2` · PDF §6 Cambio regulatorio · ASR: No.*

---

## HA-55 · Esfuerzo de la capacidad nueva en móvil

> Como equipo de desarrollo móvil, cuando agrego una capacidad nueva al cliente móvil, dado que el sistema está en tiempo de desarrollo, quiero publicar la capacidad en la aplicación y en su servicio de soporte para entregar valor al canal móvil en un ciclo corto. Esto debe suceder en ≤ 1 semana-equipo de esfuerzo.

| Parte | Contenido |
|---|---|
| Fuente | Equipo de desarrollo móvil |
| Estímulo | Agrega una capacidad nueva al cliente móvil |
| Artefacto | Cliente móvil y su back-end de soporte |
| Respuesta | Publica la capacidad nueva en la aplicación y en su servicio de soporte |
| Medida de la respuesta | <= 1 semana-equipo de esfuerzo |
| Ambiente | Tiempo de desarrollo |

*Escenario `MOD-04-E1` · PDF §6 Nueva funcionalidad en móvil · ASR: No.*

---

## HA-56 · Compatibilidad hacia atras de los demas canales

> Como cliente web en mi versión vigente, cuando consumo la API después de publicada la capacidad móvil, dado que el sistema está en convivencia de versiones en producción con socios ya integrados, quiero seguir operando sobre el contrato vigente sin cambio alguno para no verme obligado a liberar al mismo tiempo que el canal móvil. Esto debe suceder con cero redespliegues forzados de clientes web y de socios.

| Parte | Contenido |
|---|---|
| Fuente | Cliente web en su versión vigente |
| Estímulo | Consumen la API despues de publicada la capacidad móvil |
| Artefacto | Contratos de API de la plataforma |
| Respuesta | Continuan operando sobre el contrato vigente sin cambio alguno |
| Medida de la respuesta | Cero redespliegues forzados de clientes web y de socios |
| Ambiente | Convivencia de versiones en producción con socios ya integrados |

*Escenario `MOD-04-E2` · PDF §6 Nueva funcionalidad en móvil · ASR: No.*

---

## HA-57 · Sustitución detras de la interfaz estable

> Como equipo de arquitectura, cuando sustituyo el proveedor de KYC o de pagos por uno nuevo, dado que el sistema está en tiempo de desarrollo, quiero reimplementar el adaptador contra el proveedor nuevo conservando la interfaz publicada para cambiar de tercero sin propagar el cambio al resto. Esto debe suceder con cero cambios en los componentes consumidores.

| Parte | Contenido |
|---|---|
| Fuente | Equipo de arquitectura |
| Estímulo | Sustituye el proveedor de KYC o de pagos por uno nuevo |
| Artefacto | Adaptador de la integración |
| Respuesta | Reimplementa el adaptador contra el proveedor nuevo conservando la interfaz publicada |
| Medida de la respuesta | Cero cambios en los componentes consumidores |
| Ambiente | Tiempo de desarrollo |

*Escenario `MOD-05-E1` · PDF §6 Reemplazo de un proveedor · ASR: No.*

---

## HA-58 · Conmutación del tráfico al proveedor nuevo

> Como equipo de operación, cuando conmuto el tráfico del proveedor anterior al proveedor nuevo, dado que el sistema está en conmutación en producción, quiero redirigir el tráfico manteniendo el servicio en línea para que el cambio de proveedor sea transparente para clientes y socios. Esto debe suceder con la conmutación completada en ≤ 1 día-equipo.

| Parte | Contenido |
|---|---|
| Fuente | Equipo de operación |
| Estímulo | Conmuta el tráfico del proveedor anterior al proveedor nuevo |
| Artefacto | Configuración de enrutamiento del adaptador |
| Respuesta | Redirige el tráfico al proveedor nuevo manteniendo el servicio en línea |
| Medida de la respuesta | Conmutación completada <= 1 día-equipo |
| Ambiente | Conmutación en producción |

*Escenario `MOD-05-E2` · PDF §6 Reemplazo de un proveedor · ASR: No.*

---

## HA-59 · Tiempo de alta del socio embebido

> Como retailer que quiere vender seguros vía API, cuando solicito mi habilitación como socio embebido, dado que el sistema está en alta de socio durante el proceso de onboarding, quiero recibir credenciales y contrato operativo hasta quedar vendiendo para incorporar el seguro a mi checkout sin un desarrollo a medida. Esto debe suceder con el socio operando en producción en ≤ 1 semana.

| Parte | Contenido |
|---|---|
| Fuente | Retailer que quiere vender seguros via API |
| Estímulo | Solicita su habilitación como socio embebido |
| Artefacto | Contratos públicos de API y proceso de onboarding de socios |
| Respuesta | Entrega credenciales y contrato operativo hasta dejar al socio vendiendo |
| Medida de la respuesta | Socio operando en producción <= 1 semana |
| Ambiente | Alta de socio, proceso de onboarding |

*Escenario `INT-01-E1` · PDF §6 Alta de un nuevo socio embebido · ASR: Sí.*

---

## HA-60 · Alta por configuración sin tocar el núcleo

> Como equipo de plataforma, cuando ejecuto el alta del socio nuevo, dado que el sistema está en alta de socio durante la configuración de la plataforma, quiero habilitarlo a partir de configuración declarativa para que sumar canales no dependa de escribir código. Esto debe suceder con cero cambios de código en el núcleo.

| Parte | Contenido |
|---|---|
| Fuente | Equipo de plataforma |
| Estímulo | Ejecuta el alta del socio nuevo en la plataforma |
| Artefacto | Núcleo de la plataforma y catálogo de configuración de socios |
| Respuesta | Habilita al socio a partir de configuración declarativa |
| Medida de la respuesta | Cero cambios de código en el núcleo |
| Ambiente | Alta de socio, configuración de la plataforma |

*Escenario `INT-01-E2` · PDF §6 Alta de un nuevo socio embebido · ASR: Sí.*

---

## HA-61 · Esfuerzo de conexion de la fuente nueva

> Como proveedor de datos nuevo, cuando me sumo al ecosistema de fuentes de Solventa, dado que el sistema está en tiempo de desarrollo, quiero que mi fuente se traduzca al modelo canónico detrás de un adaptador estándar para integrarme sin imponer mi formato al resto de la plataforma. Esto debe suceder en ≤ 1 semana-equipo de esfuerzo.

| Parte | Contenido |
|---|---|
| Fuente | Proveedor de datos nuevo (agregador o fuente pública) |
| Estímulo | Se suma al ecosistema de fuentes de Solventa |
| Artefacto | Capa de adaptadores y modelo canónico interno |
| Respuesta | Traduce la fuente nueva al modelo canónico detras de un adaptador estándar |
| Medida de la respuesta | <= 1 semana-equipo de esfuerzo |
| Ambiente | Tiempo de desarrollo |

*Escenario `INT-02-E1` · PDF §6 Nueva fuente de Open Data/Open Finance · ASR: Sí.*

---

## HA-62 · Estabilidad de los consumidores existentes

> Como consumidor existente del perfilamiento, cuando opero después de incorporada la fuente nueva, dado que el sistema está en operación normal, quiero seguir operando sobre el modelo canónico sin modificaciones para que la llegada de una fuente no me obligue a cambiar. Esto debe suceder con cero cambios en consumidores existentes.

| Parte | Contenido |
|---|---|
| Fuente | Consumidores existentes del perfilamiento |
| Estímulo | Operan despues de incorporada la fuente nueva |
| Artefacto | Modelo canónico interno |
| Respuesta | Continuan operando sobre el modelo canónico sin modificaciones |
| Medida de la respuesta | Cero cambios en consumidores existentes |
| Ambiente | Operación normal |

*Escenario `INT-02-E2` · PDF §6 Nueva fuente de Open Data/Open Finance · ASR: Sí.*

---

## HA-63 · Atención concurrente de ambos canales

> Como cliente móvil, cuando consumo la API de la plataforma, dado que el sistema está en operación normal con el canal web activo sobre la misma API, quiero ser atendido sobre la versión de contrato que declaro para evolucionar la app a mi propio ritmo. Esto debe suceder con el 100% de las peticiones resueltas en la versión declarada por el cliente.

| Parte | Contenido |
|---|---|
| Fuente | Cliente móvil |
| Estímulo | Consumen de forma concurrente la misma API de la plataforma |
| Artefacto | Contratos de API versionados |
| Respuesta | Atiende ambos canales sobre la versión de contrato que cada uno declara |
| Medida de la respuesta | 100% de las peticiones resueltas en la versión declarada por el cliente |
| Ambiente | Operación normal con el canal web activo sobre la misma API |

*Escenario `INT-03-E1` · PDF §6 Cliente web y móvil sobre la misma API · ASR: Sí.*

---

## HA-64 · Publicación de versión nueva de la API

> Como equipo de plataforma, cuando publico una versión nueva de la API, dado que el sistema está en convivencia de versiones en producción, quiero publicarla manteniendo operativa la versión anterior para evolucionar el contrato sin coordinar una liberación conjunta de todos los clientes. Esto debe suceder con cero redespliegues forzados de clientes existentes.

| Parte | Contenido |
|---|---|
| Fuente | Equipo de plataforma |
| Estímulo | Publica una versión nueva de la API de la plataforma |
| Artefacto | Contratos de API y clientes web, móvil y de socios |
| Respuesta | Publica la versión nueva manteniendo operativa la versión anterior |
| Medida de la respuesta | Cero redespliegues forzados de clientes existentes |
| Ambiente | Convivencia de versiones en producción |

*Escenario `INT-03-E2` · PDF §6 Cliente web y móvil sobre la misma API · ASR: Sí.*

---

## HA-65 · Intercambio de cartera en el estándar del sector

> Como reaseguradora, cuando solicito el intercambio de cartera en el estándar del sector, dado que el sistema está en intercambio B2B programado, quiero recibir la información de cartera traducida al estándar acordado para procesarla con mis propias herramientas sin conversiones manuales. Esto debe suceder con el 100% de los campos del estándar mapeados desde el modelo canónico.

| Parte | Contenido |
|---|---|
| Fuente | Reaseguradora |
| Estímulo | Solicita el intercambio de cartera en el estándar del sector (por ejemplo ACORD) |
| Artefacto | Adaptador de estándar y modelo canónico interno |
| Respuesta | Traduce y transfiere la información de cartera en el estándar acordado |
| Medida de la respuesta | 100% de los campos del estándar mapeados desde el modelo canónico |
| Ambiente | Intercambio B2B programado |

*Escenario `INT-04-E1` · PDF §6 Interoperabilidad de estándares · ASR: No.*

---

## HA-66 · Adopción de una versión nueva del estándar

> Como equipo de integración, cuando incorporo una versión nueva del estándar del sector, dado que el sistema está en tiempo de desarrollo, quiero actualizar el adaptador conservando intacto el modelo interno para que la evolución de un estándar externo no contamine el dominio. Esto debe suceder con cero cambios en el modelo canónico interno.

| Parte | Contenido |
|---|---|
| Fuente | Equipo de integración |
| Estímulo | Incorpora una versión nueva del estándar del sector |
| Artefacto | Adaptador de estándar |
| Respuesta | Actualiza el adaptador conservando intacto el modelo interno |
| Medida de la respuesta | Cero cambios en el modelo canónico interno |
| Ambiente | Tiempo de desarrollo |

*Escenario `INT-04-E2` · PDF §6 Interoperabilidad de estándares · ASR: No.*

---

## HA-67 · Alta de un consumidor analítico

> Como sistema analítico de BI o de detección de fraude, cuando me suscribo a los eventos de negocio publicados, dado que el sistema está en alta de consumidor analítico, quiero recibir el flujo bajo el contrato de datos publicado para explotar la información sin acoplarme a quien la produce. Esto debe suceder con cero cambios en los productores al sumar el consumidor.

| Parte | Contenido |
|---|---|
| Fuente | Sistema analítico de BI o de detección de fraude |
| Estímulo | Se suscribe a los eventos de negocio publicados |
| Artefacto | Canal de eventos y contratos de datos |
| Respuesta | Entrega el flujo de eventos bajo el contrato de datos publicado |
| Medida de la respuesta | Cero cambios en los productores al sumar el consumidor |
| Ambiente | Alta de consumidor analítico |

*Escenario `INT-05-E1` · PDF §6 Consumo por terceros analíticos · ASR: No.*

---

## HA-68 · Frescura del flujo de eventos en régimen

> Como sistema analítico de BI o de detección de fraude, cuando consumo el flujo de eventos de negocio en régimen permanente, dado que el sistema está en operación normal, quiero recibir los eventos dentro de la ventana de frescura acordada para que mis modelos y alertas trabajen sobre datos vigentes. Esto debe suceder con una latencia de publicación del evento ≤ 5 min.

| Parte | Contenido |
|---|---|
| Fuente | Sistema analítico de BI o de detección de fraude |
| Estímulo | Consume el flujo de eventos de negocio en régimen permanente |
| Artefacto | Canal de eventos |
| Respuesta | Entrega los eventos dentro de la ventana de frescura acordada |
| Medida de la respuesta | Latencia de publicación del evento <= 5 min |
| Ambiente | Operación normal |

*Escenario `INT-05-E2` · PDF §6 Consumo por terceros analíticos · ASR: No.*
