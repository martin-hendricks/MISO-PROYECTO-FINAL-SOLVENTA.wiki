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

## Backlog de arquitectura

HA-05 (pérdida de zona / RTO-RPO) y HA-06 (cero downtime) se excluyen: disponibilidad no aplica a este curso. La degradación de un tercero se mide como **latencia** (HA-04).

## Índice

| ID | Historia | Actor / fuente | Atributo | Riesgo arquitectónico |
|---|---|---|---|---|
| HA-01 | Presupuesto de latencia en cotización embebida | Socio (sistema) | Latencia | Medio |
| HA-02 | Perfilamiento en línea con fuentes externas | Cliente (flujo crédito) | Latencia | **Alto** |
| HA-03 | Aislamiento del presupuesto por dependencia | Proveedor externo | Latencia | Bajo |
| HA-04 | Degradación ante caída de fuente externa | Proveedor externo | Latencia | **Alto** |
| HA-07 | Absorción de pico por campaña de socio | Socio (sistema) | Escalabilidad | Medio |
| HA-08 | Ingesta masiva de eventos paramétricos | Telemetría / clima | Escalabilidad | **Alto** |
| HA-09 | Aislamiento de carga por socio | Socios | Escalabilidad | Bajo |
| HA-10 | Revocación efectiva del consentimiento | Cliente asegurado | Seguridad | **Alto** |
| HA-11 | Explicabilidad y reconstrucción de decisiones | Actuaría / regulador | Seguridad | Medio |
| HA-12 | Cambio aislado de reglas de rating | Actuaría | Modificabilidad | Bajo |
| HA-13 | Incorporación de un nuevo ramo | Producto | Modificabilidad | Bajo |
| HA-14 | Sustitución de proveedor externo | Equipo técnico | Modificabilidad | Bajo |
| HA-15 | Alta de socio embebido | Nuevo socio | Integrabilidad | Bajo |
| HA-16 | Evolución de API sin romper clientes | Equipo de desarrollo | Integrabilidad | **Alto** |
| HA-17 | Nueva fuente de Open Data tras adaptador | Fuente de datos | Integrabilidad | Bajo |
| HA-18 | Reporte de siniestro con conectividad intermitente | Cliente asegurado | Integrabilidad | **Alto** |
| HA-19 | Billetera de pólizas en modo offline | Cliente asegurado | Integrabilidad | Bajo |
| HA-20 | Consulta de póliza y estado de siniestro | Cliente / socio | Latencia | Medio |
| HA-21 | Onboarding y autenticación biométrica | Cliente asegurado | Seguridad | Bajo |
| HA-22 | Notificación de eventos relevantes | Cliente asegurado | Integrabilidad | Bajo |
| HA-23 | Venta asistida y operación desde web | Asesor / operaciones | Seguridad | Bajo |
| HA-24 | Gestión del ciclo de vida y enrutamiento | Operaciones / perito | Integrabilidad | Bajo |
| HA-25 | Autogestión del socio | Socio de distribución | Escalabilidad | Bajo |
| HA-26 | Reportes al regulador y a reaseguradoras | Regulador / reaseguradora | Integrabilidad | Bajo |
| HA-27 | Absorción de cambio regulatorio | Cumplimiento | Modificabilidad | Medio |
| HA-28 | Consumo por terceros analíticos | Analítica / fraude | Integrabilidad | Bajo |
| HA-29 | Recaudo y pago sin pérdida de transacciones | Cliente asegurado | Seguridad | **Alto** |
| HA-30 | Detección de ataque o fraude en línea | Actor malicioso | Seguridad | Medio |
| HA-31 | Originación hipotecaria de fin de mes | Bancos aliados | Escalabilidad | Bajo |
| HA-32 | Reprocesamiento masivo de perfiles | Área de riesgo | Escalabilidad | Medio |
| HA-33 | Habilitación de un nuevo país | Negocio | Escalabilidad | Medio |

---

## HA-01 · Presupuesto de latencia en cotización embebida

> Como plataforma de Solventa, necesito resolver una cotización embebida de extremo a extremo en menos de 250 ms en p95 durante el horario pico, para que el socio de distribución pueda mostrar el precio dentro de su propio recorrido de compra sin que el cliente perciba espera ni abandone la transacción.

| Parte | Contenido |
|---|---|
| Fuente | Socio de distribución (sistema externo) |
| Estímulo | Solicitud de cotización vía API |
| Artefacto | Motor de rating y orquestador de cotización |
| Entorno | Horario pico |
| Respuesta | Se devuelve precio en firme |
| Medida | p95 ≤ 250 ms extremo a extremo |

**Decide:** si el rating se ejecuta síncrono en línea o sobre valores precalculados; qué se cachea y con qué frescura; cuántos saltos de red admite el recorrido.

---

## HA-02 · Perfilamiento en línea con fuentes externas

> Como plataforma de Solventa, necesito componer señales de Open Finance y Open Data de múltiples proveedores externos y devolver un perfil de riesgo con precio personalizado en menos de 400 ms en p95, para que la oferta de vida hipotecario se genere dentro del mismo flujo de originación del crédito sin que el cliente abandone.

| Parte | Contenido |
|---|---|
| Fuente | Cliente que otorga consentimiento en el flujo de crédito |
| Estímulo | Se dispara el perfilamiento con consentimiento vigente |
| Artefacto | Motor de perfilamiento y capa de integración externa |
| Entorno | Operación normal |
| Respuesta | Perfil de riesgo y precio personalizado |
| Medida | p95 ≤ 400 ms |

**Decide:** paralelización de llamadas salientes; materialización previa de señales; particionamiento del cálculo entre línea y lote.

---

## HA-03 · Aislamiento del presupuesto por dependencia

> Como plataforma de Solventa, necesito acotar cada llamada saliente a un tercero a 120 ms de presupuesto, para que un proveedor lento de KYC, datos o pagos no consuma el presupuesto de latencia del recorrido completo ni arrastre a los demás.

| Parte | Contenido |
|---|---|
| Fuente | Proveedor externo (KYC, datos, pago) |
| Estímulo | Llamada saliente a la dependencia |
| Artefacto | Adaptador de integración |
| Entorno | Operación normal |
| Respuesta | Se respeta el presupuesto asignado o se corta la llamada |
| Medida | ≤ 120 ms por dependencia |

**Decide:** ubicación del control de timeout (adaptador, gateway o malla de servicios); política de reintentos y su costo en el presupuesto total.

---

## HA-04 · Degradación ante caída de fuente externa

> Como plataforma de Solventa, necesito completar la cotización embebida en p95 ≤ 250 ms con perfil cacheado o valor por defecto cuando un proveedor de Open Finance falla, para no perder la venta por una dependencia que no controlo.

| Parte | Contenido |
|---|---|
| Fuente | Proveedor de Open Finance / Open Data |
| Estímulo | El proveedor supera 700 ms, falla o queda indisponible |
| Artefacto | Adaptador de integración y caché de perfil |
| Entorno | Operación degradada |
| Respuesta | Se responde con perfil cacheado o valor por defecto, marcado como decisión degradada |
| Medida | p95 ≤ 250 ms del journey de cotización |

**Decide:** circuit breakers y su umbral de apertura; política de caché y frescura aceptable; qué valores por defecto son actuarialmente admisibles; manejo del presupuesto de latencia.

---

## HA-07 · Absorción de pico por campaña de socio

> Como plataforma de Solventa, necesito sostener 50.000 cotizaciones por minuto cuando el tráfico de un socio crece 100×, para que la campaña promocional se convierta en ingreso y no en errores y frustración del cliente.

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

> Como plataforma de Solventa, necesito absorber más de 1.000.000 de eventos en 10 minutos cuando un evento climático dispara pólizas paramétricas en masa, para que cada asegurado afectado reciba su pago automático y no se incumpla la promesa del producto.

| Parte | Contenido |
|---|---|
| Fuente | Fuente de telemetría / clima |
| Estímulo | Un evento dispara pólizas paramétricas en masa |
| Artefacto | Canal de eventos y procesador de siniestros paramétricos |
| Entorno | Pico extremo |
| Respuesta | Se procesan todos los eventos con contrapresión |
| Medida | ≥ 1.000.000 de eventos absorbidos en 10 min |

**Decide:** mensajería asíncrona y garantías de entrega; particionamiento del flujo; idempotencia en el consumo y manejo de duplicados.

---

## HA-09 · Aislamiento de carga por socio

> Como plataforma de Solventa, necesito limitar el consumo de cada socio a su cuota asignada, para que el crecimiento de 5 a 50 socios de distribución no sature la plataforma.

| Parte | Contenido |
|---|---|
| Fuente | Socios de distribución |
| Estímulo | Se incorporan nuevos socios o uno satura su cuota |
| Artefacto | Gateway de APIs de socios |
| Entorno | Operación normal |
| Respuesta | El exceso se limita rechazando o encolando peticiones sin afectar a otros socios |
| Medida | cuota por socio respetada en el 100% de las peticiones |

**Decide:** ubicación del control de cuotas; granularidad del aislamiento (por socio, por plan, por recurso); política ante exceso (rechazo, encolado o degradación).

---

## HA-10 · Revocación efectiva del consentimiento

> Como plataforma de Solventa, necesito propagar la revocación del consentimiento a todos los componentes y cachés que contienen datos derivados, para cumplir habeas data y la regulación de Finanzas Abiertas.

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

> Como plataforma de Solventa, necesito reconstruir al 100% cualquier decisión de suscripción con sus insumos y la versión de reglas vigente en el momento, para responder ante actuaría y el regulador cuando exijan justificar un precio emitido meses atrás.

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

> Como equipo de Solventa, necesito que actuaría ajuste una fórmula de tarificación sin redesplegar el sistema completo, para que el negocio pueda experimentar con precios al ritmo del mercado y no al ritmo del ciclo de release.

| Parte | Contenido |
|---|---|
| Fuente | Actuaría |
| Estímulo | Ajusta la fórmula de tarificación |
| Artefacto | Componente de rating |
| Entorno | Tiempo de diseño / configuración |
| Respuesta | El cambio queda contenido en el componente |
| Medida | Sin redespliegue del resto del sistema |

**Decide:** motor de reglas externalizado frente a reglas compiladas; gobierno del cambio (quién aprueba, cómo se prueba, cómo se revierte).

---

## HA-13 · Incorporación de un nuevo ramo

> Como equipo de Solventa, necesito añadir un ramo nuevo modificando únicamente componentes acotados y en menos de 2 semanas-equipo, para sostener el ritmo de lanzamiento de producto sin que cada línea nueva obligue a intervenir el núcleo.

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

> Como equipo de Solventa, necesito reemplazar el proveedor de KYC o de pagos modificando solo su adaptador, para no quedar atado comercialmente a un tercero ni asumir un costo de ingeniería desproporcionado cada vez que cambien las condiciones del contrato.

| Parte | Contenido |
|---|---|
| Fuente | Equipo técnico / decisión comercial |
| Estímulo | Se cambia el proveedor |
| Artefacto | Adaptador de la integración |
| Entorno | Tiempo de diseño |
| Respuesta | El cambio no se propaga fuera del adaptador |
| Medida | Cero cambios en componentes consumidores |

**Decide:** definición del puerto interno estable; modelo canónico propio frente a exposición del modelo del proveedor; convivencia temporal de dos proveedores durante la transición.

---

## HA-15 · Alta de socio embebido

> Como plataforma de Solventa, necesito incorporar un socio nuevo con contratos y credenciales estándar en menos de 1 semana y sin cambios en el núcleo, para que la meta de 30+ socios de distribución no dependa de un esfuerzo de ingeniería proporcional a cada alta.

| Parte | Contenido |
|---|---|
| Fuente | Nuevo socio (retailer, banco, aerolínea) |
| Estímulo | Solicita integrarse para vender vía API |
| Artefacto | Contratos públicos de API y onboarding de socios |
| Entorno | Tiempo de diseño / operación |
| Respuesta | Queda operativo mediante configuración, no mediante desarrollo |
| Medida | ≤ 1 semana |

**Decide:** autoservicio de credenciales y catálogo; grado de personalización admitido por socio; ambiente de pruebas (sandbox) para el socio.

---

## HA-16 · Evolución de API sin romper clientes

> Como plataforma de Solventa, necesito publicar nuevas versiones de API manteniendo compatibilidad hacia atrás, para que agregar una capacidad al cliente móvil no obligue a redesplegar la web ni a los 30+ socios de distribución al mismo tiempo.

| Parte | Contenido |
|---|---|
| Fuente | Equipo de desarrollo |
| Estímulo | Se publica una nueva versión de la API |
| Artefacto | Contratos de API y clientes web, móvil y de socios |
| Entorno | Tiempo de diseño / despliegue |
| Respuesta | Los clientes existentes siguen operando sin cambios |
| Medida | Cero redespliegues forzados de clientes existentes |

**Decide:** API única frente a BFF por canal; política de versionado y de deprecación; pruebas de contrato entre productor y consumidores.

---

## HA-17 · Nueva fuente de Open Data tras adaptador

> Como plataforma de Solventa, necesito conectar una fuente nueva de Open Data u Open Finance detrás de un adaptador estándar sin afectar a los consumidores existentes, para enriquecer el perfilamiento de forma continua sin que cada fuente nueva propague cambios por todo el sistema.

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

### HA-18 · Reporte de siniestro con conectividad intermitente

> Como cliente asegurado, necesito reportar un siniestro con fotos geoetiquetadas desde el lugar del hecho aunque tenga conectividad intermitente, para que la evidencia no se pierda y el trámite avance sin que deba repetir la captura al recuperar señal.

| Parte | Contenido |
|---|---|
| Fuente | Cliente asegurado |
| Estímulo | Reporta un siniestro con evidencia desde el móvil |
| Artefacto | App móvil, almacenamiento local y servicio de siniestros |
| Entorno | Conectividad intermitente o ausente |
| Respuesta | La captura se persiste local y se sincroniza al recuperar conexión |
| Medida | Cero pérdida de evidencia |

**Decide:** modelo de sincronización y resolución de conflictos; idempotencia del aviso de siniestro; carga diferida de archivos pesados.

---

### HA-19 · Billetera de pólizas en modo offline

> Como cliente asegurado, necesito consultar mis coberturas y credenciales sin conexión, para poder acreditar mi seguro en el momento en que lo necesito aunque no tenga red disponible.

| Parte | Contenido |
|---|---|
| Fuente | Cliente asegurado |
| Estímulo | Consulta su póliza sin conectividad |
| Artefacto | App móvil y caché local cifrado |
| Entorno | Sin conexión |
| Respuesta | Se muestran coberturas y credenciales vigentes al último sincronismo |
| Medida | 100% de pólizas sincronizadas consultables sin conexión |

**Decide:** qué subconjunto de datos se replica al dispositivo; política de caducidad; protección del dato sensible en reposo local.

---

### HA-20 · Consulta de póliza y estado de siniestro

> Como cliente asegurado o socio, necesito consultar el estado de mi póliza o de mi siniestro en menos de 150 ms en p95, para obtener respuesta inmediata en el momento en que la necesito y no recurrir al canal telefónico.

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

### HA-21 · Onboarding y autenticación biométrica

> Como cliente asegurado, necesito verificar mi identidad con selfie y prueba de vida y luego acceder con huella o rostro, para completar la contratación sin fricción y proteger mi cuenta sin recordar contraseñas.

| Parte | Contenido |
|---|---|
| Fuente | Cliente asegurado |
| Estímulo | Se registra o inicia sesión desde el móvil |
| Artefacto | Servicio de identidad y proveedor de KYC |
| Entorno | Operación normal |
| Respuesta | Se verifica identidad y se concede acceso |
| Medida | Credenciales biométricas no salen del dispositivo |

**Decide:** dónde reside el material biométrico; mecanismo de sesión y renovación de token; ruta alterna cuando la biometría falla.

---

### HA-22 · Notificación de eventos relevantes

> Como cliente asegurado, necesito recibir aviso del pago paramétrico automático, del vencimiento de mi póliza y del avance de mi siniestro, para enterarme sin tener que consultar la aplicación.

| Parte | Contenido |
|---|---|
| Fuente | Evento de negocio (pago emitido, siniestro aprobado, póliza por vencer) |
| Estímulo | Se produce el hecho de negocio |
| Artefacto | Canal de eventos y servicio de notificaciones |
| Entorno | Operación normal, incluido pico paramétrico masivo |
| Respuesta | Se entrega la notificación al dispositivo del cliente |
| Medida | Entrega sin duplicados |

**Decide:** acoplamiento entre productores del hecho y el canal de notificación; deduplicación y reintentos.

---

### HA-23 · Venta asistida y operación desde el cliente web

> Como asesor de Solventa, necesito cotizar, suscribir y emitir en nombre de un cliente desde el cliente web con cobertura funcional completa, para atender casos que el autoservicio no resuelve sin depender de herramientas por fuera de la plataforma.

| Parte | Contenido |
|---|---|
| Fuente | Asesor u operador |
| Estímulo | Gestiona una operación en nombre de un cliente |
| Artefacto | Cliente web y servicios de negocio |
| Entorno | Operación normal |
| Respuesta | Se completa la operación con trazabilidad del actor que la ejecutó |
| Medida | Toda acción atribuible a un usuario identificado |

**Decide:** modelo de autorización por rol y alcance; actuación en nombre de terceros; registro de auditoría de acciones internas.

---

### HA-24 · Gestión del ciclo de vida y enrutamiento a prestadores

> Como operador de siniestros, necesito evaluar, aprobar o enrutar un siniestro a un perito, y gestionar renovaciones, modificaciones y cancelaciones de póliza, para sostener la operación del negocio más allá del momento de la venta.

| Parte | Contenido |
|---|---|
| Fuente | Operador de siniestros o de pólizas |
| Estímulo | Evalúa un siniestro o modifica una póliza vigente |
| Artefacto | Servicios de siniestros y de ciclo de vida de póliza |
| Entorno | Operación normal |
| Respuesta | Se aplica la decisión y se notifica a los actores involucrados |
| Medida | Trazabilidad completa del cambio |

**Decide:** modelo de estados de póliza y siniestro; versionado histórico de la póliza; integración con red de prestadores.

---

### HA-25 · Autogestión del socio

> Como socio de distribución, necesito consultar mis ventas, mi consumo de API y el estado de mis integraciones desde un back-office, para operar mi canal sin depender del equipo de Solventa para cada consulta.

| Parte | Contenido |
|---|---|
| Fuente | Socio de distribución |
| Estímulo | Consulta su operación y sus métricas |
| Artefacto | Back-office de socios y modelo de lectura analítico |
| Entorno | Operación normal |
| Respuesta | Se muestran datos acotados exclusivamente a ese socio |
| Medida | Aislamiento estricto de datos entre socios |

**Decide:** separación entre carga transaccional y analítica; modelo de multi-tenencia de datos.

---

### HA-26 · Reportes al regulador y a reaseguradoras

> Como área de cumplimiento, necesito generar los reportes regulatorios y de cartera y siniestralidad hacia reaseguradoras mapeados a estándares del sector, para responder a obligaciones periódicas sin acoplar el modelo interno al formato de cada contraparte.

| Parte | Contenido |
|---|---|
| Fuente | Regulador o reaseguradora |
| Estímulo | Exige un reporte periódico o un intercambio de datos |
| Artefacto | Modelo canónico interno y adaptadores de estándar (p. ej. ACORD) |
| Entorno | Operación periódica |
| Respuesta | Se genera el reporte conciliado en el formato requerido |
| Medida | El modelo interno permanece aislado del formato externo |

**Decide:** uso de vocabulario ACORD como capa semántica frente a adopción de sus formatos; origen del dato para reportes (transaccional o analítico).

---

### HA-27 · Absorción de cambio regulatorio

> Como responsable de cumplimiento, necesito que una nueva exigencia de Finanzas Abiertas o de habeas data se implemente en módulos localizados con impacto trazable, para responder dentro del plazo del regulador sin abrir una intervención mayor del sistema.

| Parte | Contenido |
|---|---|
| Fuente | Regulador (SFC) / área de cumplimiento |
| Estímulo | Se publica una nueva exigencia normativa |
| Artefacto | Módulos de consentimiento, datos personales y reportes |
| Entorno | Tiempo de diseño |
| Respuesta | El cambio se absorbe en componentes acotados |
| Medida | Impacto acotado a módulos de consentimiento, datos y reportes |

**Decide:** concentración de la lógica normativa en módulos dedicados; configurabilidad de reglas de consentimiento y retención.

---

### HA-28 · Consumo por terceros analíticos

> Como equipo de analítica y fraude, necesito consumir datos y eventos del negocio mediante contratos explícitos, para construir modelos de riesgo sin acoplarme a los componentes que producen esos datos ni afectar su desempeño.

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

### HA-29 · Recaudo y pago sin pérdida de transacciones

> Como cliente asegurado, necesito que el débito de mi prima y el desembolso de mi indemnización se apliquen una sola vez incluso ante reintentos o fallas, para que no se me cobre dos veces ni quede sin pagar una indemnización confirmada.

| Parte | Contenido |
|---|---|
| Fuente | Cliente asegurado / pasarela de pago |
| Estímulo | Se ejecuta un cobro o desembolso, con posibles reintentos |
| Artefacto | Servicio de cobros y pagos, y su conciliación |
| Entorno | Operación normal y bajo falla |
| Respuesta | La operación se aplica una sola vez y queda conciliada |
| Medida | 0 transacciones duplicadas o perdidas |

**Decide:** implementación de idempotencia verificada; claves de idempotencia y su vigencia; patrón de consistencia entre póliza y pago; proceso de conciliación y compensación.

---

### HA-30 · Detección de ataque o fraude en línea

> Como área de seguridad, necesito detectar y bloquear un patrón anómalo en menos de 1 segundo cuando un actor malicioso ataca la API o simula siniestros, para contener el fraude sin interrumpir el servicio a los usuarios legítimos.

| Parte | Contenido |
|---|---|
| Fuente | Actor malicioso |
| Estímulo | Ataca la API o simula siniestros |
| Artefacto | Gateway de APIs y motor de detección |
| Entorno | Operación normal |
| Respuesta | Se detecta y bloquea el patrón, manteniendo el servicio |
| Medida | Detección y bloqueo ≤ 1 s |

**Decide:** detección en línea frente a asíncrona; ubicación del punto de bloqueo; costo en latencia del recorrido legítimo.

---

### HA-31 · Originación hipotecaria de fin de mes

> Como negocio de Solventa, necesito procesar al menos 20.000 perfilamientos y ofertas de vida hipotecario por hora durante el pico de cierres de crédito, para capturar la demanda concentrada de los bancos aliados.

| Parte | Contenido |
|---|---|
| Fuente | Bancos aliados |
| Estímulo | Pico de cierres de crédito a fin de mes |
| Artefacto | Motor de perfilamiento y capacidad de cómputo |
| Entorno | Pico previsible |
| Respuesta | Se procesa el volumen completo del pico |
| Medida | ≥ 20.000 perfilamientos + ofertas/hora |

**Decide:** aislamiento de recursos entre carga en línea y por lotes; encolamiento y priorización.

---

### HA-32 · Reprocesamiento masivo de perfiles

> Como área de riesgo, necesito recalcular más de 10 millones de perfiles en menos de 2 horas cuando se incorporan nuevas fuentes de Open Data, para mantener la cartera correctamente tarificada.

| Parte | Contenido |
|---|---|
| Fuente | Área de riesgo / nueva fuente de datos |
| Estímulo | Se recalculan perfiles con nuevas fuentes |
| Artefacto | Pipeline de procesamiento por lotes |
| Entorno | Ejecución programada |
| Respuesta | Se reprocesa la cartera completa |
| Medida | ≥ 10 M de perfiles en < 2 h |

**Decide:** separación física de la carga por lotes; materialización de perfiles frente a cálculo bajo demanda.

---

### HA-33 · Habilitación de un nuevo país

> Como negocio de Solventa, necesito habilitar un mercado nuevo escalando por dominio y región en menos de 4 semanas, para sostener la expansión a México, Chile y Perú sin reescribir el núcleo de la plataforma.

| Parte | Contenido |
|---|---|
| Fuente | Negocio / expansión internacional |
| Estímulo | Se habilita un mercado nuevo |
| Artefacto | Plataforma completa y su configuración por país |
| Entorno | Tiempo de diseño / despliegue |
| Respuesta | El país queda operativo con configuración y componentes locales acotados |
| Medida | Onboarding de país en ≤ 4 semanas |

**Decide:** qué es específico de país (regulación, moneda, proveedores, ramos) y qué es común; residencia de datos por jurisdicción.
