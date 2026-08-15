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

Recorridos críticos a cubrir en pruebas:

1. Cotización embebida
2. Suscripción y emisión
3. Siniestro asistido
4. Siniestro paramétrico automático
5. Perfilamiento y oferta de vida hipotecario
6. Gestión del ciclo de vida de la póliza

Capacidades propias del cliente móvil: reporte de siniestro con cámara y geoetiquetado, autenticación biométrica, notificaciones push, geolocalización y asistencia, billetera de pólizas en modo offline y escaneo de documentos.

### 1.5. Diagrama de arquitectura

Los diagramas de arquitectura están en [Visión de arquitectura](Vision-de-arquitectura):

- [Modelo de componentes](Vision-de-arquitectura#modelo-de-componentes) — canales (web, móvil, API embebida), BFF y capacidades de negocio a probar.
- [Modelo de despliegue](Vision-de-arquitectura#modelo-de-despliegue) — nodos de ejecución (pendiente en el documento de visión).

![Visión parcial – Modelo de componentes](images/componentes-solventa.png)

### 1.6. Diagrama de contexto

Los diagramas de contexto están en [Modelo de contexto](Vision-de-arquitectura#modelo-de-contexto):

- [Actores, canales y plataforma](Vision-de-arquitectura#actores-canales-y-plataforma)
- [Integraciones externas](Vision-de-arquitectura#integraciones-externas)

### 1.7. Modelo de datos

El modelo de información vigente es el [modelo de dominio](Vision-de-arquitectura#modelo-de-dominio) (entidades y relaciones usadas en validación de datos).

### 1.8. Modelo de GUI

Pendiente: la [visión de arquitectura](Vision-de-arquitectura) no incluye aún un modelo de GUI. Las pruebas de GUI manuales se harán sobre los clientes web y móvil descritos en el [modelo de contexto](Vision-de-arquitectura#modelo-de-contexto).

## 2. Contexto de la estrategia de pruebas

### 2.1. Objetivos

- Verificar en aislamiento reglas de negocio y cálculos del núcleo, y la lógica propia del canal móvil, mediante pruebas unitarias
- Conocer el funcionamiento de Solventa y detectar defectos en los recorridos críticos con pruebas exploratorias manuales
- Verificar el ensamblaje entre canales, núcleo comercial y terceros (con dobles de Open Finance, Open Data, KYC y pagos)
- Validar extremo a extremo que cotizar, suscribir, emitir y pagar siniestros cumplen los criterios de aceptación en web, móvil y API de socios
- Diseñar y ejecutar escenarios de validación de datos (válidos e inválidos) sobre Cotización, Suscripción, Pólizas, Siniestros, Pagos e Identidad
- Obtener evidencia de que la arquitectura sostiene las metas medibles de latencia y escalabilidad del caso
- Verificar degradación elegante, RTO/RPO y continuidad de venta y siniestros cuando fallan dependencias o infraestructura
- Verificar privacy & security by design (Ley 1581, Finanzas Abiertas, PCI-DSS en pagos) y aislamiento entre socios
- Confirmar con pruebas de GUI manuales que web y móvil no son la misma interfaz redimensionada y que cada canal cubre su propósito

### 2.2. Duración de la iteración de pruebas

Iteración alineada al [EDT](EDT-tabular) del ciclo de 8 semanas (Semana 2: estrategia inicial; Semanas 3–5: refinamiento y diseño de experimentos; Semanas 6–7: prototipos y ejecución; Semana 8: análisis).

| Tarea | S1 | S2 | S3 | S4 | S5 | S6 | S7 | S8 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Diseño de la estrategia de pruebas | | X | X | X | X | | | |
| Definición de framework de pruebas | | | X | | | | | |
| Pruebas unitarias (dominio y móvil) | | | | | | X | X | X |
| Pruebas exploratorias | | | | | | X | X | |
| Pruebas de integración y contrato | | | X | X | X | X | X | |
| Pruebas E2E de recorridos críticos | | | | | | X | X | |
| Validación de datos | | | | | | X | X | |
| Experimentos de arquitectura (latencia, escalabilidad, disponibilidad) | | | | X | X | X | X | |
| Pruebas de seguridad | | | | | | X | X | |
| Pruebas de GUI manuales (web y móvil) | | | | | | X | X | |
| Análisis de resultados | | | | | | | X | X |

### 2.3. Presupuesto de pruebas

El ciclo de planeación y arquitectura estima ~15 h/sem por integrante durante 8 semanas ([visión de arquitectura](Vision-de-arquitectura#esfuerzo-estimado-para-construir-la-aplicación)). De ese cupo se destinan **8 h/sem** a actividades de esta estrategia (64 h por persona; 256 h en total).

#### 2.3.1. Recursos humanos

| Recurso | Rol en pruebas | Valor/hora (COP) | Horas | Valor total (COP) |
| --- | --- | ---: | ---: | ---: |
| John Guerrero | Ingeniero 1 — cotización embebida, API de socios, latencia | 70.769 | 64 | 4.529.216 |
| Mauricio Rodriguez | Ingeniero 2 — suscripción, emisión y perfilamiento hipotecario | 70.769 | 64 | 4.529.216 |
| Juan Acevedo | Ingeniero 3 — siniestros asistido y paramétrico, disponibilidad | 70.769 | 64 | 4.529.216 |
| Martin Romero | Ingeniero 4 — ciclo de vida, cliente móvil (unitarias y GUI) | 70.769 | 64 | 4.529.216 |
| **Total** | | | **256** | **18.116.864** |

Fuente de tarifa de referencia: [talent.com — ingeniero QA senior (Colombia)](https://co.talent.com/salary?job=ingeniero+qa+senior) (mismo criterio de costeo de la plantilla de ejemplo).

El equipo son cuatro ingenieros de software del MISO (arquitectura y full stack), no un área QA externa. El framework de pruebas se define en la Semana 3. Deben poder ejecutar pruebas unitarias, de integración/contrato, E2E, GUI manuales y experimentos de carga/resiliencia sobre los seis atributos de calidad del caso.

#### 2.3.2. Recursos computacionales

| Recurso | Horas/mes | Valor (COP) |
| --- | --- | --- |
| 4 equipos portátiles con especificaciones para desarrollo de software | N/A | N/A (recursos propios) |
| Emulador o dispositivo móvil para cliente Android/iOS | N/A | N/A (recursos propios) |
| Ambiente cloud para backend y experimentos de arquitectura | Según Semana 3 | N/A (créditos académicos / recursos propios) |

Restricción: la infraestructura de pruebas del backend debe ser nube primero (sin on-premises), coherente con las [restricciones de tecnología](Hoja-de-trabajo#restricciones-de-tecnología).

#### 2.3.3. Recursos económicos para la contratación de servicios/personal

N/A. No hay presupuesto para tercerizar pruebas ni contratar personal adicional.

### 2.4. TNT (técnicas, niveles y tipos) de pruebas

Cada combinación TNT cubre un objetivo de la Sec. 2.1. Los niveles siguen ISTQB (unidad, integración, sistema, aceptación). Los tipos indican qué se evalúa. Las técnicas indican cómo se diseña y ejecuta la prueba. Las herramientas concretas se fijarán en la semana 3 (framework de pruebas).

| Nivel | Tipo | Técnica | Objetivos |
| --- | --- | --- | --- |
| Unidad | Caja blanca | Pruebas unitarias automatizadas (cobertura de sentencias y ramas) sobre (1) componentes de dominio aislados: Cotización, Suscripción, Pólizas, Siniestros, Pagos e Identidad; y (2) cliente móvil: lógica de presentación, billetera de pólizas, modo offline y sincronización | Verificar en aislamiento reglas de negocio y cálculos del núcleo, y la lógica propia del canal móvil, con retroalimentación rápida |
| Sistema | Caja negra | Pruebas exploratorias manuales en cliente web (gestión completa, venta asistida, back-office) y cliente móvil (siniestro con evidencia, biometría, push, geo, offline) | Conocer el funcionamiento de Solventa y detectar defectos en los recorridos críticos del caso |
| Integración | Caja negra / contrato | Pruebas de integración y de contrato sobre BFF Web, BFF Móvil, BFF Socios y API embebida, con dobles (mocks/stubs) de Open Finance, Open Data, KYC y pasarela de pagos | Verificar el ensamblaje entre canales, núcleo comercial y terceros sin depender de la disponibilidad real de los proveedores |
| Aceptación | Positivas / negativas | Escenarios E2E de los seis recorridos críticos: cotización embebida, suscripción y emisión, siniestro asistido, siniestro paramétrico, perfilamiento de vida hipotecario y ciclo de vida de pólizas | Validar extremo a extremo que cotizar, suscribir, emitir y pagar siniestros se comportan según los criterios de aceptación en web, móvil y API de socios |
| Sistema | Positivas / negativas | Validación de datos y reglas de negocio (rating, suscripción aceptar/rechazar/ajustar, consentimiento, estados de póliza y reclamación, idempotencia de pagos) | Diseñar y ejecutar escenarios de datos válidos e inválidos sobre las capacidades Cotización, Suscripción, Pólizas, Siniestros, Pagos e Identidad |
| Sistema | No funcional — latencia y escalabilidad | Experimentos de arquitectura: pruebas de carga, picos (spike) y presupuesto de latencia (p95/p99 de cotización embebida, perfilamiento en línea y emisión; campaña 100×; originación hipotecaria; evento paramétrico masivo) | Obtener evidencia de que la arquitectura sostiene las metas medibles de latencia y escalabilidad del caso |
| Sistema | No funcional — disponibilidad | Experimentos de resiliencia y caos: caída de zona, timeout/falla de Open Finance u otro tercero, contrapresión en eventos paramétricos, idempotencia en recaudo y pago | Verificar degradación elegante, RTO/RPO y continuidad de venta y siniestros cuando fallan dependencias o infraestructura |
| Sistema | No funcional — seguridad | Pruebas de autenticación, autorización por alcance, cuotas por socio, consentimiento Open Finance (otorgar/revocar), minimización y trazabilidad de decisiones de suscripción | Verificar privacy & security by design (Ley 1581, Finanzas Abiertas, PCI-DSS en pagos) y aislamiento entre socios |
| Aceptación | Funcionales (positivas / negativas) | Pruebas de GUI manuales en cliente web y cliente móvil (cámara, biometría, push, geolocalización, billetera offline y sincronización) | Confirmar que web y móvil no son la misma interfaz redimensionada y que cada canal cubre su propósito |

### 2.5. Distribución de esfuerzo

Asignación de las 256 h del presupuesto (Sec. 2.3) a las actividades de la Sec. 2.4, sobre las funcionalidades core del caso. El momento de ejecución es el de la Sec. 2.2.

| Funcionalidad | Tarea | Horas | Recurso |
| --- | --- | ---: | --- |
| Cotización embebida y rating | Pruebas exploratorias | 6 | John Guerrero |
| | Pruebas unitarias | 8 | John Guerrero |
| | Integración y contrato (API / BFF Socios) | 8 | John Guerrero |
| | Pruebas E2E | 14 | John Guerrero |
| | Validación de datos | 10 | John Guerrero |
| | Pruebas de GUI manuales | 6 | John Guerrero |
| | Experimentos de latencia y escalabilidad | 8 | John Guerrero |
| | Análisis de resultados | 4 | John Guerrero |
| Suscripción, emisión y perfilamiento de vida hipotecario | Pruebas exploratorias | 6 | Mauricio Rodriguez |
| | Pruebas unitarias | 8 | Mauricio Rodriguez |
| | Integración y contrato (Open Finance / Open Data / KYC) | 8 | Mauricio Rodriguez |
| | Pruebas E2E | 14 | Mauricio Rodriguez |
| | Validación de datos | 10 | Mauricio Rodriguez |
| | Pruebas de GUI manuales | 6 | Mauricio Rodriguez |
| | Experimentos de latencia (perfilamiento y emisión) y seguridad | 8 | Mauricio Rodriguez |
| | Análisis de resultados | 4 | Mauricio Rodriguez |
| Siniestros asistido y paramétrico | Pruebas exploratorias | 6 | Juan Acevedo |
| | Pruebas unitarias | 8 | Juan Acevedo |
| | Integración y contrato (pagos, IoT / eventos) | 8 | Juan Acevedo |
| | Pruebas E2E | 14 | Juan Acevedo |
| | Validación de datos | 10 | Juan Acevedo |
| | Pruebas de GUI manuales | 6 | Juan Acevedo |
| | Experimentos de disponibilidad y contrapresión | 8 | Juan Acevedo |
| | Análisis de resultados | 4 | Juan Acevedo |
| Ciclo de vida de pólizas y canal móvil | Pruebas exploratorias | 6 | Martin Romero |
| | Pruebas unitarias (móvil: billetera, offline, sincronización) | 8 | Martin Romero |
| | Integración y contrato (BFF Móvil / BFF Web) | 8 | Martin Romero |
| | Pruebas E2E | 14 | Martin Romero |
| | Validación de datos | 10 | Martin Romero |
| | Pruebas de GUI manuales (web vs móvil) | 6 | Martin Romero |
| | Experimentos de seguridad de canal y aislamiento de clientes | 8 | Martin Romero |
| | Análisis de resultados | 4 | Martin Romero |
| **Total** | | **256** | |
