# 🧪 Documento de estrategia de pruebas

## 1. Aplicación bajo pruebas

### 1.1. Nombre de la aplicación

Solventa

### 1.2. Versión

1.0 (ciclo de arquitectura y prototipos MISW4501-202614)

### 1.3. Descripción

Solventa es una aseguradora digital (insurtech) fundada en 2026, concebida desde cero (arquitectura greenfield y nativa en la nube) sobre el ecosistema de Finanzas Abiertas (Open Finance) y Datos Abiertos (Open Data). Opera como aseguradora de nicho y como plataforma de distribución de seguros embebidos orientada a APIs (API-first), con sede en Bogotá y expansión planeada a México, Chile y Perú.

La plataforma cotiza, suscribe, emite pólizas y paga siniestros de bajo monto de forma casi instantánea, embebiendo la cobertura en el punto de necesidad del cliente (por ejemplo al comprar un tiquete, alquilar un carro o originar un crédito hipotecario). El producto se ofrece por cliente web (gestión completa y back-office), cliente móvil (autoservicio en movilidad) y API embebida (socios de distribución).

### 1.4. Funcionalidades core

Capacidades de negocio del caso ([MISW4501-202614-Proyecto](files/MISW4501-202614-Proyecto.pdf)):

- Cotización y precio (rating): prima en tiempo real con reglas actuariales y señales de Open Finance
- Suscripción (underwriting): aceptar, rechazar o ajustar riesgo de forma automática o asistida
- Emisión y gestión de pólizas: alta, cambios, renovación y cancelación
- Distribución y socios (embedded): catálogo y cotización en canales de terceros vía API
- Siniestros: aviso, evaluación, aprobación y pago; automatización de siniestros paramétricos
- Cobros, pagos y recaudo: débito de primas, conciliación y desembolso de indemnizaciones
- Identidad, consentimiento y KYC: onboarding, verificación y gestión del consentimiento
- Perfilamiento y personalización (Open Data / Open Finance): oferta de vida hipotecario en el flujo de originación
- Analítica, fraude y cumplimiento: modelos de riesgo, detección de fraude y reportes regulatorios

Esas capacidades viven **una sola vez** en el backend (Python). Web y móvil no son productos distintos: son canales sobre el mismo núcleo. La web tiene cobertura funcional total; el móvil un subconjunto de tareas rápidas más capacidades del dispositivo.

Recorridos críticos y dónde se prueban:

| Recorrido | Núcleo (API / dominio) | Cliente web (AngularJS) | Cliente móvil (Android / Kotlin) | API embebida |
| --- | :---: | :---: | :---: | :---: |
| 1. Cotización embebida | Sí | Consulta / venta asistida | Subconjunto (si aplica al journey del asegurado) | Sí (canal principal del socio) |
| 2. Suscripción y emisión | Sí | Sí (aceptar oferta, escritorio) | Sí (aceptar oferta en movilidad) | Sí (emisión en canal del tercero) |
| 3. Siniestro asistido | Sí | Sí (aviso y back-office / peritos) | Sí (aviso con evidencia nativa) | No (salvo estado vía socio) |
| 4. Siniestro paramétrico | Sí | Sí (consulta de estado y pago) | Sí (push y consulta) | No |
| 5. Perfilamiento vida hipotecario | Sí | Sí (flujo asistido / escritorio) | Subconjunto de consulta de oferta | Sí (originación en banco aliado) |
| 6. Ciclo de vida de la póliza | Sí | Sí (gestión completa) | Sí (billetera, vencimiento, renovación) | Parcial (según contrato del socio) |

Solo web (no se duplican en móvil): venta asistida, back-office de socios, evaluación de peritos, tableros y reportes al regulador.

Solo móvil (no tienen equivalente pleno en web): cámara y geoetiquetado del siniestro, biometría, notificaciones push, geolocalización y asistencia en sitio, modo offline y escaneo de documentos.

### 1.5. Diagrama de arquitectura

Los diagramas de arquitectura están en [Visión de arquitectura](Vision-de-arquitectura):

- [Modelo de componentes](Vision-de-arquitectura#modelo-de-componentes) — canales (web, móvil, API embebida), BFF y capacidades de negocio a probar.
- [Modelo de despliegue](Vision-de-arquitectura#modelo-de-despliegue) — nodos de ejecución (pendiente en el documento de visión).


### 1.6. Diagrama de contexto

Los diagramas de contexto están en [Modelo de contexto](Vision-de-arquitectura#modelo-de-contexto):

### 1.7. Modelo de datos

El modelo de información vigente es el [modelo de dominio](Vision-de-arquitectura#modelo-de-dominio) (entidades y relaciones usadas en validación de datos).

### 1.8. Modelo de GUI

Pendiente: la [visión de arquitectura](Vision-de-arquitectura) no incluye aún un modelo de GUI. Las pruebas de GUI se harán sobre **los mismos recorridos core** en web y móvil, más las pantallas solo-web (back-office) y solo-móvil (cámara, biometría, offline) del [modelo de contexto](Vision-de-arquitectura#modelo-de-contexto).

## 2. Contexto de la estrategia de pruebas

### 2.1. Objetivos

- Verificar en aislamiento las reglas y cálculos del **núcleo compartido** (una sola vez en dominio/Python), y la lógica de presentación de cada canal (web AngularJS y móvil Kotlin)
- Conocer el funcionamiento de Solventa y detectar defectos en los recorridos críticos con pruebas exploratorias manuales **en cada canal donde aplique el recorrido**
- Verificar el ensamblaje entre canales, núcleo comercial y terceros (con dobles de Open Finance, Open Data, KYC y pagos)
- Validar extremo a extremo los seis recorridos: el núcleo siempre; web y móvil cuando el recorrido es de cliente; API embebida cuando es de socio
- Diseñar y ejecutar escenarios de validación de datos (válidos e inválidos) sobre Cotización, Suscripción, Pólizas, Siniestros, Pagos e Identidad
- Obtener evidencia de que la arquitectura sostiene las metas medibles de latencia y escalabilidad del caso
- Verificar degradación elegante, RTO/RPO y continuidad de venta y siniestros cuando fallan dependencias o infraestructura
- Verificar privacy & security by design (Ley 1581, Finanzas Abiertas, PCI-DSS en pagos) y aislamiento entre socios
- Confirmar con GUI que web y móvil **comparten el núcleo** pero no son la misma interfaz redimensionada: cobertura total vs subconjunto + nativo

### 2.2. Duración de la iteración de pruebas

Iteración alineada al [EDT](EDT-tabular) del ciclo de 8 semanas (Semana 2: estrategia inicial; Semanas 3–5: refinamiento y diseño de experimentos; Semanas 6–7: prototipos y ejecución; Semana 8: análisis).

| Tarea | S1 | S2 | S3 | S4 | S5 | S6 | S7 | S8 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Diseño de la estrategia de pruebas | | X | X | X | X | | | |
| Definición de framework de pruebas | | | X | | | | | |
| Pruebas unitarias (núcleo compartido y canales) | | | | | | X | X | X |
| Pruebas exploratorias | | | | | | X | X | |
| Pruebas de integración y contrato | | | X | X | X | X | X | |
| Pruebas E2E de recorridos críticos | | | | | | X | X | |
| Validación de datos | | | | | | X | X | |
| Experimentos de arquitectura (latencia, escalabilidad, disponibilidad) | | | | X | X | X | X | |
| Pruebas de seguridad | | | | | | X | X | |
| Pruebas de GUI manuales (core en web y móvil + particularidades) | | | | | | X | X | |
| Análisis de resultados | | | | | | | X | X |

### 2.3. Presupuesto de pruebas

El ciclo de planeación y arquitectura estima ~15 h/sem por integrante durante 8 semanas ([visión de arquitectura](Vision-de-arquitectura#esfuerzo-estimado-para-construir-la-aplicación)). De ese cupo se destinan **8 h/sem** a actividades de esta estrategia (64 h por persona; 256 h en total).

#### 2.3.1. Recursos humanos

| Recurso | Rol en pruebas | Valor/hora (COP) | Horas | Valor total (COP) |
| --- | --- | ---: | ---: | ---: |
| John Guerrero | Ingeniero 1 — cotización embebida, API de socios, latencia | 70.769 | 64 | 4.529.216 |
| Mauricio Rodriguez | Ingeniero 2 — suscripción, emisión y perfilamiento hipotecario | 70.769 | 64 | 4.529.216 |
| Juan Acevedo | Ingeniero 3 — siniestros asistido y paramétrico, disponibilidad | 70.769 | 64 | 4.529.216 |
| Martin Romero | Ingeniero 4 — ciclo de vida (núcleo + web y móvil) y particularidades nativas | 70.769 | 64 | 4.529.216 |
| **Total** | | | **256** | **18.116.864** |

Fuente de tarifa de referencia: [talent.com — ingeniero QA senior (Colombia)](https://co.talent.com/salary?job=ingeniero+qa+senior) (mismo criterio de costeo de la plantilla de ejemplo).

El equipo son cuatro ingenieros de software del MISO (arquitectura y full stack), no un área QA externa. El framework de pruebas se define en la Semana 3. Deben poder ejecutar pruebas unitarias, de integración/contrato, E2E, GUI manuales y experimentos de carga/resiliencia sobre los seis atributos de calidad del caso.

#### 2.3.2. Recursos computacionales

| Recurso | Horas/mes | Valor (COP) |
| --- | --- | --- |
| 4 equipos portátiles con especificaciones para desarrollo de software | N/A | N/A (recursos propios) |
| Emulador o dispositivo Android (Kotlin) para el subconjunto core y las pruebas nativas | N/A | N/A (recursos propios) |
| Ambiente cloud para backend y experimentos de arquitectura | Según Semana 3 | N/A (créditos académicos / recursos propios) |

Restricción: la infraestructura de pruebas del backend debe ser nube primero (sin on-premises), coherente con las [restricciones de tecnología](Hoja-de-trabajo#restricciones-de-tecnología).

#### 2.3.3. Recursos económicos para la contratación de servicios/personal

N/A. No hay presupuesto para tercerizar pruebas ni contratar personal adicional.

### 2.4. TNT (técnicas, niveles y tipos) de pruebas

Cada combinación TNT cubre un objetivo de la Sec. 2.1. Los niveles siguen ISTQB (unidad, integración, sistema, aceptación). Los tipos indican qué se evalúa. Las técnicas indican cómo se diseña y ejecuta la prueba. Las herramientas concretas se fijarán en la semana 3 (framework de pruebas).

| Nivel | Tipo | Técnica | Objetivos |
| --- | --- | --- | --- |
| Unidad | Caja blanca | Pruebas unitarias automatizadas (cobertura de sentencias y ramas) sobre (1) el **núcleo compartido** una sola vez: Cotización, Suscripción, Pólizas, Siniestros, Pagos e Identidad; (2) presentación web (AngularJS) de esos recorridos; (3) presentación móvil (Kotlin): subconjunto core, billetera, offline y sincronización | Verificar en aislamiento las reglas del dominio (sin duplicarlas por canal) y la lógica propia de cada cliente |
| Sistema | Caja negra | Pruebas exploratorias manuales: mismos recorridos core en web y en móvil donde apliquen; más solo-web (venta asistida, back-office, peritos, tableros) y solo-móvil (cámara, biometría, push, geo, offline) | Conocer el funcionamiento de Solventa y detectar defectos en el núcleo y en cada canal |
| Integración | Caja negra / contrato | Pruebas de integración y de contrato sobre BFF Web, BFF Móvil, BFF Socios y API embebida, con dobles (mocks/stubs) de Open Finance, Open Data, KYC y pasarela de pagos | Verificar que ambos clientes y los socios ensamblan el **mismo** núcleo y los terceros, sin depender de la disponibilidad real de los proveedores |
| Aceptación | Positivas / negativas | Escenarios E2E de los seis recorridos: siempre contra el núcleo; repetir en web y móvil el subconjunto de cliente; cotización/emisión embebida también en API de socios | Validar extremo a extremo que cotizar, suscribir, emitir y pagar siniestros cumplen aceptación **en cada canal aplicable**, no solo en uno |
| Sistema | Positivas / negativas | Validación de datos y reglas de negocio (rating, suscripción aceptar/rechazar/ajustar, consentimiento, estados de póliza y reclamación, idempotencia de pagos) | Diseñar y ejecutar escenarios de datos válidos e inválidos sobre las capacidades Cotización, Suscripción, Pólizas, Siniestros, Pagos e Identidad (independiente del canal) |
| Sistema | No funcional — latencia y escalabilidad | Experimentos de arquitectura: pruebas de carga, picos (spike) y presupuesto de latencia (p95/p99 de cotización embebida, perfilamiento en línea y emisión; campaña 100×; originación hipotecaria; evento paramétrico masivo) | Obtener evidencia de que la arquitectura sostiene las metas medibles de latencia y escalabilidad del caso |
| Sistema | No funcional — disponibilidad | Experimentos de resiliencia y caos: caída de zona, timeout/falla de Open Finance u otro tercero, contrapresión en eventos paramétricos, idempotencia en recaudo y pago | Verificar degradación elegante, RTO/RPO y continuidad de venta y siniestros cuando fallan dependencias o infraestructura |
| Sistema | No funcional — seguridad | Pruebas de autenticación, autorización por alcance, cuotas por socio, consentimiento Open Finance (otorgar/revocar), minimización y trazabilidad de decisiones de suscripción | Verificar privacy & security by design (Ley 1581, Finanzas Abiertas, PCI-DSS en pagos) y aislamiento entre socios |
| Aceptación | Funcionales (positivas / negativas) | Pruebas de GUI manuales: (a) mismo recorrido core en web y móvil (paridad del subconjunto); (b) pantallas solo-web; (c) nativas solo-móvil (cámara, biometría, push, geo, offline) | Confirmar paridad del núcleo compartido y que web y móvil no son la misma interfaz redimensionada |

### 2.5. Distribución de esfuerzo

Asignación de las 256 h del presupuesto (Sec. 2.3) a las actividades de la Sec. 2.4. El núcleo se prueba **una vez** (unitarias, datos, integración). E2E y GUI cubren el recorrido en **cada canal aplicable** (web y/o móvil), más particularidades solo-web o solo-móvil. El momento de ejecución es el de la Sec. 2.2.

| Funcionalidad | Tarea | Horas | Recurso |
| --- | --- | ---: | --- |
| Cotización embebida y rating | Pruebas exploratorias (API + web; móvil si aplica) | 6 | John Guerrero |
| | Pruebas unitarias (núcleo compartido) | 8 | John Guerrero |
| | Integración y contrato (API / BFF Socios / BFF Web) | 8 | John Guerrero |
| | Pruebas E2E (núcleo + canal socio y web) | 14 | John Guerrero |
| | Validación de datos | 10 | John Guerrero |
| | Pruebas de GUI (web; paridad móvil si hay consulta de oferta) | 6 | John Guerrero |
| | Experimentos de latencia y escalabilidad | 8 | John Guerrero |
| | Análisis de resultados | 4 | John Guerrero |
| Suscripción, emisión y perfilamiento de vida hipotecario | Pruebas exploratorias (web y móvil) | 6 | Mauricio Rodriguez |
| | Pruebas unitarias (núcleo compartido) | 8 | Mauricio Rodriguez |
| | Integración y contrato (Open Finance / Open Data / KYC) | 8 | Mauricio Rodriguez |
| | Pruebas E2E (web, móvil y originación embebida) | 14 | Mauricio Rodriguez |
| | Validación de datos | 10 | Mauricio Rodriguez |
| | Pruebas de GUI (mismo flujo en web y móvil) | 6 | Mauricio Rodriguez |
| | Experimentos de latencia (perfilamiento y emisión) y seguridad | 8 | Mauricio Rodriguez |
| | Análisis de resultados | 4 | Mauricio Rodriguez |
| Siniestros asistido y paramétrico | Pruebas exploratorias (web back-office y móvil con evidencia) | 6 | Juan Acevedo |
| | Pruebas unitarias (núcleo compartido) | 8 | Juan Acevedo |
| | Integración y contrato (pagos, IoT / eventos) | 8 | Juan Acevedo |
| | Pruebas E2E (aviso web, aviso móvil, pago paramétrico) | 14 | Juan Acevedo |
| | Validación de datos | 10 | Juan Acevedo |
| | Pruebas de GUI (web vs móvil; cámara/push/geo en móvil) | 6 | Juan Acevedo |
| | Experimentos de disponibilidad y contrapresión | 8 | Juan Acevedo |
| | Análisis de resultados | 4 | Juan Acevedo |
| Ciclo de vida de pólizas (núcleo + web y móvil) | Pruebas exploratorias (gestión web y billetera móvil) | 6 | Martin Romero |
| | Pruebas unitarias (núcleo; web; móvil: billetera, offline, sync) | 8 | Martin Romero |
| | Integración y contrato (BFF Móvil / BFF Web sobre el mismo dominio) | 8 | Martin Romero |
| | Pruebas E2E (ciclo de vida en web y subconjunto en móvil) | 14 | Martin Romero |
| | Validación de datos | 10 | Martin Romero |
| | Pruebas de GUI (paridad core web/móvil + nativas + back-office) | 6 | Martin Romero |
| | Experimentos de seguridad de canal y aislamiento de clientes | 8 | Martin Romero |
| | Análisis de resultados | 4 | Martin Romero |
| **Total** | | **256** | |

### 2.6. Patrones y Lineamientos de Automatización

Para evitar que las pruebas se conviertan en deuda técnica, el framework y los scripts producidos por el equipo deben acatar:

1. **Granularidad E2E Clara:** Diferenciar siempre entre *Caso de Prueba* (validación de un solo oráculo), *Escenario de Prueba* (secuencia de comportamiento del cliente) y *Suite* (agrupación de regresión).
2. **Behavior-Driven Development (BDD):** Todo escenario E2E debe redactarse con *Given-When-Then* para acercar el negocio al código.
3. **PageObject Model (POM):** Cero localizadores (`xpath`, `css`) dentro de los scripts de negocio. Toda interacción con AngularJS o Kotlin debe aislarse en clases de página.
4. **Cero Esperas Estáticas:** Está prohibido el uso de comandos `sleep()`. Se utilizarán únicamente *dynamic waits* (esperando a que un elemento esté presente en el DOM o se reciba un código 200 de la API).
