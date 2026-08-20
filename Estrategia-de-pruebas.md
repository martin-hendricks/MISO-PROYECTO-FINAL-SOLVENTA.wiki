# 🧪 Documento de estrategia de pruebas

## 1. Aplicación bajo pruebas

### 1.1. Nombre de la aplicación

Solventa

### 1.2. Versión

1.0 (ciclo de arquitectura y prototipos MISW4501-202614)

### 1.3. Descripción

Solventa es una aseguradora digital (insurtech) fundada en 2026, concebida desde cero (arquitectura greenfield y nativa en la nube) sobre el ecosistema de Finanzas Abiertas (Open Finance) y Datos Abiertos (Open Data). Opera como aseguradora de nicho y como plataforma de distribución de seguros embebidos orientada a APIs (API-first), con sede en Bogotá y expansión planeada a México, Chile y Perú.

La plataforma cotiza, suscribe, emite pólizas y paga siniestros de bajo monto de forma casi instantánea, embebiendo la cobertura en el punto de necesidad del cliente (por ejemplo al comprar un tiquete, alquilar un carro o originar un crédito hipotecario). El producto se ofrece por cliente web (gestión completa y back-office), cliente móvil (autoservicio en movilidad) y API embebida (socios de distribución).

### 1.4. Funcionalidades core y componentes a probar

Las capacidades de negocio a evaluar se describen en el documento base ([MISW4501-202614-Proyecto](files/MISW4501-202614-Proyecto.pdf)).

Con el fin de asegurar tanto la **Verificación** (es decir, que el producto esté construido correctamente) como la **Validación** (que la solución corresponda realmente a lo que el negocio necesita), las pruebas se alinean de forma directa con la arquitectura de microservicios de Solventa. A continuación, se detallan los componentes técnicos evaluados para cada capacidad de negocio:

- **Cotización y precio (rating):**
  - *Componentes a probar:* `ms-cotizacion`, `ms-catalogo` y `conn-open-finance`. Se verifica el cálculo síncrono de la prima en tiempo real con reglas actuariales.
- **Suscripción (underwriting) y Perfilamiento:**
  - *Componentes a probar:* `ms-suscripcion`, `ms-perfilamiento` y `conn-open-data`. Se verifica la decisión automatizada y el perfilamiento de riesgo individualizado (ej. seguro de vida hipotecario).
- **Emisión y gestión de pólizas:**
  - *Componentes a probar:* `ms-polizas`, `ms-consentimiento` y `conn-firma`. Ciclo de vida completo, garantizando la trazabilidad y el habeas data.
- **Distribución y socios (embedded):**
  - *Componentes a probar:* `API Gateway (socios)`, `ms-socios` y `ms-identidad`. Verificación de integración API-first, RBAC y control de cuotas para canales de terceros.
- **Siniestros y paramétricos:**
  - *Componentes a probar:* `ms-siniestros`, `ms-parametrico` y `conn-telemetria`. Flujos asistidos y automatización de eventos climáticos/vuelos con alta concurrencia.
- **Cobros, pagos y recaudo:**
  - *Componentes a probar:* `ms-pagos` y `conn-pagos`. Verificación estricta de reglas de idempotencia y desembolsos.
- **Experiencia de Cliente (Canales):**
  - *Componentes a probar:* Clientes frontend (Web AngularJS/TypeScript, Móvil Android Kotlin con Jetpack Compose) interactuando exclusivamente a través de la Capa de Borde (`BFF Web`, `BFF Movil`).

Esas capacidades viven **una sola vez** en el backend (Python). Web y móvil no son productos distintos: son canales sobre el mismo núcleo. La web tiene cobertura funcional total; el móvil un subconjunto de tareas rápidas más capacidades del dispositivo.

Recorridos críticos y dónde se prueban:

| Recorrido | Núcleo (API / dominio) | Cliente web (AngularJS / TypeScript) | Cliente móvil (Android / Kotlin / Jetpack Compose) | API embebida |
| --- | :---: | :---: | :---: | :---: |
| 1. Cotización embebida | Sí | Consulta / venta asistida | Subconjunto (si aplica al journey del asegurado) | Sí (canal principal del socio) |
| 2. Suscripción y emisión | Sí | Sí (aceptar oferta, escritorio) | Sí (aceptar oferta en movilidad) | Sí (emisión en canal del tercero) |
| 3. Siniestro asistido | Sí | Sí (aviso y back-office / peritos) | Sí (aviso con evidencia nativa) | No (salvo estado vía socio) |
| 4. Siniestro paramétrico | Sí | Sí (consulta de estado y pago) | Sí (push y consulta) | No |
| 5. Perfilamiento vida hipotecario | Sí | Sí (flujo asistido / escritorio) | Subconjunto de consulta de oferta | Sí (originación en banco aliado) |
| 6. Ciclo de vida de la póliza | Sí | Sí (gestión completa) | Sí (billetera, vencimiento, renovación) | Parcial (según contrato del socio) |

Solo web (no se duplican en móvil): venta asistida, back-office de socios, evaluación de peritos, tableros y reportes al regulador.

Solo móvil (no tienen equivalente pleno en web): cámara y geoetiquetado del siniestro, biometría, notificaciones push, geolocalización y asistencia en sitio, modo offline y escaneo de documentos.

Los experimentos de arquitectura de la [Sec. 3](#3-tipos-de-pruebas) ejercitan esos mismos componentes frente a los ASR del [backlog](Hoja-de-trabajo#backlog-de-arquitectura):

| Componente | Experimentos |
| --- | --- |
| `ms-cotizacion` / motor de rating | [PR-01](#pr-01-escalabilidad-ante-picos-masivos-campaña-de-socio), [PM-01](#pm-01-modificación-en-caliente-del-motor-de-reglas-rating) |
| `ms-perfilamiento`, `conn-open-finance`, `conn-open-data` | [PR-02](#pr-02-presupuesto-de-latencia-en-perfilamiento-complejo), [PD-01](#pd-01-degradación-elegante-por-caída-de-terceros) |
| `ms-parametrico`, `conn-telemetria` | [PR-03](#pr-03-ingesta-masiva-paramétrica-contrapresión) |
| `API Gateway (socios)`, `ms-socios` | [PS-01](#ps-01-bloqueo-de-ataques-en-línea-y-aislamiento-por-socio), [PI-01](#pi-01-evolución-de-api-sin-romper-clientes-backwards-compatibility) |
| `ms-consentimiento` | [PS-02](#ps-02-propagación-de-revocación-de-consentimiento) |
| `BFF Movil` / cliente Kotlin | [PD-03](#pd-03-tolerancia-a-desconexión-del-cliente-modo-offline) |
| Despliegue multi-zona | [PD-02](#pd-02-recuperación-ante-pérdida-de-zona-de-disponibilidad) |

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

## 2. Alcance de pruebas

Alcance del periodo de pruebas: **unitarias**, **módulo** e **integrales** (rúbrica Semana 2). Incluye objetivos, duración, presupuesto, TNT y distribución de esfuerzo.

### 2.1. Objetivos

- Verificar en aislamiento las reglas y cálculos del **núcleo compartido** (una sola vez en dominio/Python), y la lógica de presentación de cada canal (web AngularJS/TypeScript y móvil Android Kotlin / Jetpack Compose)
- Conocer el funcionamiento de Solventa y detectar defectos en los recorridos críticos con pruebas exploratorias manuales **en cada canal donde aplique el recorrido**
- Verificar el ensamblaje entre canales, núcleo comercial y terceros (con dobles de Open Finance, Open Data, KYC y pagos)
- Validar extremo a extremo los seis recorridos: el núcleo siempre; web y móvil cuando el recorrido es de cliente; API embebida cuando es de socio
- Diseñar y ejecutar escenarios de validación de datos (válidos e inválidos) sobre Cotización, Suscripción, Pólizas, Siniestros, Pagos e Identidad
- Obtener evidencia de que la arquitectura sostiene las metas medibles de latencia y escalabilidad del caso ([PR-01](#pr-01-escalabilidad-ante-picos-masivos-campaña-de-socio), [PR-02](#pr-02-presupuesto-de-latencia-en-perfilamiento-complejo), [PR-03](#pr-03-ingesta-masiva-paramétrica-contrapresión))
- Verificar degradación elegante, RTO/RPO y continuidad de venta y siniestros cuando fallan dependencias o infraestructura ([PD-01](#pd-01-degradación-elegante-por-caída-de-terceros), [PD-02](#pd-02-recuperación-ante-pérdida-de-zona-de-disponibilidad), [PD-03](#pd-03-tolerancia-a-desconexión-del-cliente-modo-offline))
- Verificar privacy & security by design (Ley 1581, Finanzas Abiertas, PCI-DSS en pagos) y aislamiento entre socios ([PS-01](#ps-01-bloqueo-de-ataques-en-línea-y-aislamiento-por-socio), [PS-02](#ps-02-propagación-de-revocación-de-consentimiento))
- Confirmar con GUI que web y móvil **comparten el núcleo** pero no son la misma interfaz redimensionada: cobertura total vs subconjunto + nativo
- Verificar contratos estables entre canales y núcleo ([PI-01](#pi-01-evolución-de-api-sin-romper-clientes-backwards-compatibility)) y bajo acoplamiento del motor de rating ([PM-01](#pm-01-modificación-en-caliente-del-motor-de-reglas-rating))

### 2.2. Duración de la iteración de pruebas

Iteración alineada al [documento de alcance (EDT)](Documento-de-alcance) del ciclo de 8 semanas. Semana 2: estrategia inicial y diseño de experimentos (Sec. 3); Semanas 3–5: [frameworks y ambientes](#4-frameworks-y-ambientes), refinamiento y diseño final (rúbrica: propósito, respuesta esperada, tecnologías, interpretación y esfuerzo); Semanas 6–7: prototipos y ejecución; Semana 8: análisis.

| Tarea | S1 | S2 | S3 | S4 | S5 | S6 | S7 | S8 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Diseño de la estrategia de pruebas | | X | X | X | X | | | |
| Definición de framework de pruebas | | | X | | | | | |
| Diseño de experimentos de arquitectura (PR, PD, PS, PI, PM) | | X | | X | X | | | |
| Pruebas unitarias (núcleo compartido y canales) | | | | | | X | X | X |
| Pruebas exploratorias | | | | | | X | X | |
| Pruebas de integración y contrato (incl. PI-01) | | | X | X | X | X | X | |
| Pruebas E2E de recorridos críticos | | | | | | X | X | |
| Validación de datos | | | | | | X | X | |
| Ejecución de experimentos (rendimiento, resiliencia, seguridad) | | | | | | X | X | |
| Pruebas de GUI manuales (core en web y móvil + PD-03) | | | | | | X | X | |
| Análisis de resultados | | | | | | | X | X |

### 2.3. Presupuesto de pruebas

El ciclo de planeación y arquitectura estima ~15 h/sem por integrante durante 8 semanas ([visión de arquitectura](Vision-de-arquitectura#esfuerzo-estimado-para-construir-la-aplicación)). De ese cupo se destinan **8 h/sem** a actividades de esta estrategia (64 h por persona; 256 h en total).

#### 2.3.1. Recursos humanos

| Recurso | Rol en pruebas | Valor/hora (COP) | Horas | Valor total (COP) |
| --- | --- | ---: | ---: | ---: |
| John Guerrero | Ingeniero 1 — cotización embebida, API de socios, [PR-01](#pr-01-escalabilidad-ante-picos-masivos-campaña-de-socio) | 70.769 | 64 | 4.529.216 |
| Mauricio Rodriguez | Ingeniero 2 — suscripción, perfilamiento, [PR-02](#pr-02-presupuesto-de-latencia-en-perfilamiento-complejo) / [PS-02](#ps-02-propagación-de-revocación-de-consentimiento) | 70.769 | 64 | 4.529.216 |
| Juan Acevedo | Ingeniero 3 — siniestros paramétricos, [PR-03](#pr-03-ingesta-masiva-paramétrica-contrapresión) / [PD-01](#pd-01-degradación-elegante-por-caída-de-terceros) / [PD-02](#pd-02-recuperación-ante-pérdida-de-zona-de-disponibilidad) | 70.769 | 64 | 4.529.216 |
| Martin Romero | Ingeniero 4 — ciclo de vida, canal móvil, [PD-03](#pd-03-tolerancia-a-desconexión-del-cliente-modo-offline) / [PS-01](#ps-01-bloqueo-de-ataques-en-línea-y-aislamiento-por-socio) / [PI-01](#pi-01-evolución-de-api-sin-romper-clientes-backwards-compatibility) / [PM-01](#pm-01-modificación-en-caliente-del-motor-de-reglas-rating) | 70.769 | 64 | 4.529.216 |
| **Total** | | | **256** | **18.116.864** |

Fuente de tarifa de referencia: [talent.com — ingeniero QA senior (Colombia)](https://co.talent.com/salary?job=ingeniero+qa+senior) (mismo criterio de costeo de la plantilla de ejemplo).

El equipo son cuatro ingenieros de software del MISO (arquitectura y full stack), no un área QA externa. El [framework de pruebas](#41-framework-para-pruebas) se define en la Semana 3. Deben poder ejecutar pruebas unitarias, de integración/contrato, E2E, GUI manuales y los experimentos de la Sec. 3 (carga, caos, seguridad, contratos y modificabilidad) sobre los atributos de calidad del [backlog de arquitectura](Hoja-de-trabajo#backlog-de-arquitectura).

#### 2.3.2. Recursos computacionales

| Recurso | Horas/mes | Valor (COP) |
| --- | --- | --- |
| 4 equipos portátiles con especificaciones para desarrollo de software | N/A | N/A (recursos propios) |
| Emulador o dispositivo Android (Kotlin / Jetpack Compose) para el subconjunto core y las pruebas nativas | N/A | N/A (recursos propios) |
| [Ambiente cloud](#44-ambiente-cloud-para-backend-herramientas-de-test) para backend y experimentos de arquitectura | Según Semana 3 | N/A (créditos académicos / recursos propios) |

Restricción: la infraestructura de pruebas del backend debe ser nube primero (sin on-premises), coherente con las [restricciones de tecnología](Hoja-de-trabajo#restricciones-de-tecnología).

#### 2.3.3. Recursos económicos para la contratación de servicios/personal

N/A. No hay presupuesto para tercerizar pruebas ni contratar personal adicional.

### 2.4. TNT (técnicas, niveles y tipos) de pruebas

Cada combinación TNT cubre un objetivo de la Sec. 2.1. Los niveles siguen ISTQB (unidad, integración, sistema, aceptación) y el alcance de la rúbrica (unitarias, módulo, integrales). Los tipos indican qué se evalúa (manuales, automáticas, rendimiento, usabilidad, seguridad, internacionalización). Las técnicas indican cómo se diseña y ejecuta la prueba. El detalle medible de los experimentos de arquitectura está en la Sec. 3. Las herramientas concretas se fijan en la Semana 3 ([framework de pruebas](#41-framework-para-pruebas)).

| Nivel | Alcance | Tipo | Técnica / experimentos | Objetivos |
| --- | --- | --- | --- | --- |
| Unidad | Unitarias | Automáticas | Pruebas unitarias automatizadas (cobertura de sentencias y ramas) sobre (1) el **núcleo compartido** una sola vez: Cotización, Suscripción, Pólizas, Siniestros, Pagos e Identidad; (2) presentación web (AngularJS/TypeScript con Karma); (3) presentación móvil (JUnit sobre Kotlin / Jetpack Compose): subconjunto core, billetera, offline y sincronización | Verificar en aislamiento las reglas del dominio (sin duplicarlas por canal) y la lógica propia de cada cliente |
| Sistema | Integrales | Manuales | Pruebas exploratorias: mismos recorridos core en web y móvil; más solo-web y solo-móvil | Conocer el funcionamiento de Solventa y detectar defectos en el núcleo y en cada canal |
| Integración | Módulo | Automáticas | Integración y contrato sobre BFF Web, BFF Móvil, BFF Socios y API embebida, con dobles de Open Finance, Open Data, KYC y pagos. Incluye [PI-01](#pi-01-evolución-de-api-sin-romper-clientes-backwards-compatibility) | Verificar que ambos clientes y los socios ensamblan el **mismo** núcleo y los terceros |
| Aceptación | Integrales | Automáticas / manuales | Escenarios E2E de los seis recorridos en cada canal aplicable | Validar extremo a extremo cotizar, suscribir, emitir y pagar siniestros |
| Sistema | Integrales | Automáticas | Validación de datos y reglas de negocio (rating, suscripción, consentimiento, estados, idempotencia de pagos) | Escenarios válidos e inválidos independientes del canal |
| Sistema | Integrales | Rendimiento | [PR-01](#pr-01-escalabilidad-ante-picos-masivos-campaña-de-socio), [PR-02](#pr-02-presupuesto-de-latencia-en-perfilamiento-complejo), [PR-03](#pr-03-ingesta-masiva-paramétrica-contrapresión) | Evidencia de latencia y escalabilidad del caso (campaña 100×, originación hipotecaria, evento paramétrico) |
| Sistema | Integrales | Rendimiento / disponibilidad | [PD-01](#pd-01-degradación-elegante-por-caída-de-terceros), [PD-02](#pd-02-recuperación-ante-pérdida-de-zona-de-disponibilidad), [PD-03](#pd-03-tolerancia-a-desconexión-del-cliente-modo-offline) | Degradación elegante, RTO/RPO y continuidad de venta y siniestros |
| Sistema | Integrales | Seguridad | [PS-01](#ps-01-bloqueo-de-ataques-en-línea-y-aislamiento-por-socio), [PS-02](#ps-02-propagación-de-revocación-de-consentimiento) | Privacy & security by design y aislamiento entre socios |
| Sistema | Módulo | Automáticas | [PM-01](#pm-01-modificación-en-caliente-del-motor-de-reglas-rating) | Cambio aislado de reglas de rating sin redesplegar el núcleo |
| Aceptación | Integrales | Usabilidad | Pruebas de GUI: paridad core web/móvil; solo-web; nativas solo-móvil (complementa PD-03) | Confirmar que web y móvil no son la misma interfaz redimensionada |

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
| | Experimentos de arquitectura [PR-01](#pr-01-escalabilidad-ante-picos-masivos-campaña-de-socio) | 8 | John Guerrero |
| | Análisis de resultados | 4 | John Guerrero |
| Suscripción, emisión y perfilamiento de vida hipotecario | Pruebas exploratorias (web y móvil) | 6 | Mauricio Rodriguez |
| | Pruebas unitarias (núcleo compartido) | 8 | Mauricio Rodriguez |
| | Integración y contrato (Open Finance / Open Data / KYC) | 8 | Mauricio Rodriguez |
| | Pruebas E2E (web, móvil y originación embebida) | 14 | Mauricio Rodriguez |
| | Validación de datos | 10 | Mauricio Rodriguez |
| | Pruebas de GUI (mismo flujo en web y móvil) | 6 | Mauricio Rodriguez |
| | Experimentos [PR-02](#pr-02-presupuesto-de-latencia-en-perfilamiento-complejo) (5 h) y [PS-02](#ps-02-propagación-de-revocación-de-consentimiento) (3 h) | 8 | Mauricio Rodriguez |
| | Análisis de resultados | 4 | Mauricio Rodriguez |
| Siniestros asistido y paramétrico | Pruebas exploratorias (web back-office y móvil con evidencia) | 6 | Juan Acevedo |
| | Pruebas unitarias (núcleo compartido) | 8 | Juan Acevedo |
| | Integración y contrato (pagos, IoT / eventos) | 8 | Juan Acevedo |
| | Pruebas E2E (aviso web, aviso móvil, pago paramétrico) | 14 | Juan Acevedo |
| | Validación de datos | 10 | Juan Acevedo |
| | Pruebas de GUI (web vs móvil; cámara/push/geo en móvil) | 6 | Juan Acevedo |
| | Experimentos [PR-03](#pr-03-ingesta-masiva-paramétrica-contrapresión) (3 h), [PD-01](#pd-01-degradación-elegante-por-caída-de-terceros) (3 h), [PD-02](#pd-02-recuperación-ante-pérdida-de-zona-de-disponibilidad) (2 h) | 8 | Juan Acevedo |
| | Análisis de resultados | 4 | Juan Acevedo |
| Ciclo de vida de pólizas (núcleo + web y móvil) | Pruebas exploratorias (gestión web y billetera móvil) | 6 | Martin Romero |
| | Pruebas unitarias (núcleo; web; móvil: billetera, offline, sync) | 8 | Martin Romero |
| | Integración y contrato (BFF Móvil / BFF Web sobre el mismo dominio) | 8 | Martin Romero |
| | Pruebas E2E (ciclo de vida en web y subconjunto en móvil) | 14 | Martin Romero |
| | Validación de datos | 10 | Martin Romero |
| | Pruebas de GUI (paridad core web/móvil + nativas + back-office) | 6 | Martin Romero |
| | Experimentos [PD-03](#pd-03-tolerancia-a-desconexión-del-cliente-modo-offline) (3 h), [PS-01](#ps-01-bloqueo-de-ataques-en-línea-y-aislamiento-por-socio) (2 h), [PI-01](#pi-01-evolución-de-api-sin-romper-clientes-backwards-compatibility) (2 h), [PM-01](#pm-01-modificación-en-caliente-del-motor-de-reglas-rating) (1 h) | 8 | Martin Romero |
| | Análisis de resultados | 4 | Martin Romero |
| **Total** | | **256** | |

### 2.6. Patrones y Lineamientos de Automatización

Para evitar que las pruebas se conviertan en deuda técnica, el framework y los scripts producidos por el equipo deben acatar:

1. **Granularidad E2E Clara:** Diferenciar siempre entre *Caso de Prueba* (validación de un solo oráculo), *Escenario de Prueba* (secuencia de comportamiento del cliente) y *Suite* (agrupación de regresión).
2. **Behavior-Driven Development (BDD):** Todo escenario E2E debe redactarse con *Given-When-Then* para acercar el negocio al código.
3. **PageObject Model (POM):** Cero localizadores (`xpath`, `css`) dentro de los scripts de negocio. Toda interacción con AngularJS o con la UI de Jetpack Compose debe aislarse en clases de página (o equivalentes de *semantics* / *test tags* en Compose).
4. **Cero Esperas Estáticas:** Está prohibido el uso de comandos `sleep()`. Se utilizarán únicamente *dynamic waits* (esperando a que un elemento esté presente en el DOM o se reciba un código 200 de la API).

## 3. Tipos de pruebas

Tipos de la rúbrica Semana 2: **manuales**, **automáticas**, **rendimiento**, **usabilidad**, **seguridad** e **internacionalización**. El detalle medible son los experimentos de arquitectura (PR, PD, PS, PI, PM), alineados con los ASR del [backlog de arquitectura](Hoja-de-trabajo#backlog-de-arquitectura) y con el TNT de la Sec. 2.4.

Este apartado detalla esos experimentos. Semanas 4–5: propósito, respuesta esperada, tecnologías, interpretación y esfuerzo; Semanas 6–7: ejecución.

| ID | Atributo | Historias | Tipo (rúbrica / TNT) |
| --- | --- | --- | --- |
| PR-01 … PR-03 | Latencia / escalabilidad | [HA-07](Hoja-de-trabajo#ha-07--absorción-de-pico-por-campaña-de-socio), [HA-02](Hoja-de-trabajo#ha-02--perfilamiento-en-línea-con-fuentes-externas), [HA-08](Hoja-de-trabajo#ha-08--ingesta-masiva-de-eventos-paramétricos) | Rendimiento |
| PD-01 … PD-03 | Disponibilidad | [HA-03](Hoja-de-trabajo#ha-03--aislamiento-del-presupuesto-por-dependencia), [HA-04](Hoja-de-trabajo#ha-04--degradación-ante-caída-de-fuente-externa), [HA-05](Hoja-de-trabajo#ha-05--continuidad-ante-pérdida-de-zona), [HA-18](Hoja-de-trabajo#ha-18--reporte-de-siniestro-con-conectividad-intermitente), [HA-19](Hoja-de-trabajo#ha-19--billetera-de-pólizas-en-modo-offline) | Disponibilidad / usabilidad (PD-03) |
| PS-01 … PS-02 | Seguridad | [HA-09](Hoja-de-trabajo#ha-09--aislamiento-de-carga-por-socio), [HA-30](Hoja-de-trabajo#ha-30--detección-de-ataque-o-fraude-en-línea), [HA-10](Hoja-de-trabajo#ha-10--revocación-efectiva-del-consentimiento) | Seguridad |
| PI-01 | Integrabilidad | [HA-16](Hoja-de-trabajo#ha-16--evolución-de-api-sin-romper-clientes) | Automáticas (contrato) |
| PM-01 | Modificabilidad | [HA-12](Hoja-de-trabajo#ha-12--cambio-aislado-de-reglas-de-rating) | Automáticas (módulo) |

Las herramientas de carga, caos y contrato se eligen en la Sec. 4 ([framework de pruebas](#41-framework-para-pruebas) / EDT 3.4.1). Las [tecnologías](Vision-de-arquitectura#tecnologías-a-utilizar-para-el-desarrollo-y-operación-del-producto) de producto (Python, nube elástica, AngularJS/TypeScript, Android Kotlin / Jetpack Compose) son el sistema bajo prueba.

---

### 3.1. Pruebas de rendimiento y escalabilidad

Validan el comportamiento bajo carga y el aprovisionamiento elástico, asegurando los presupuestos de latencia del caso.

#### PR-01: Escalabilidad ante picos masivos (Campaña de Socio)

- **Historia asociada:** [HA-07](Hoja-de-trabajo#ha-07--absorción-de-pico-por-campaña-de-socio) (Absorción de pico por campaña de socio). Conserva el presupuesto de [HA-01](Hoja-de-trabajo#ha-01--presupuesto-de-latencia-en-cotización-embebida) (p95 ≤ 250 ms).
- **Objetivo:** Validar que el sistema escala horizontalmente sin degradar los tiempos de respuesta ante un incremento súbito de tráfico.
- **Precondiciones:** Entorno de pruebas con autoescalado habilitado. Tráfico base de 500 cotizaciones/minuto.
- **Estímulo:** Inyectar un crecimiento exponencial de tráfico de 500 a 50.000 solicitudes de cotización embebida por minuto.
- **Respuesta esperada / medida:**
  - El clúster provisiona nuevos nodos/contenedores en ≤ 60 segundos.
  - El presupuesto de latencia de cotización se conserva en p95 ≤ 250 ms durante todo el pico.
  - Tasa de error (HTTP 5xx) 0%.
- **Tecnologías asociadas:** `ms-cotizacion`, API embebida / BFF Socios, autoescalado en nube; generador de carga ([Sec. 4.1](#41-framework-para-pruebas)).
- **Interpretación:** Si el p95 se mantiene y el error es 0%, se acepta el diseño de escala independiente del rating. Si el p95 se rompe o el autoescalado supera 60 s, hay que revisar capacidad mínima caliente o el disparador de escala (HA-07).
- **Esfuerzo asociado:** 8 h — John Guerrero.

#### PR-02: Presupuesto de latencia en perfilamiento complejo

- **Historia asociada:** [HA-02](Hoja-de-trabajo#ha-02--perfilamiento-en-línea-con-fuentes-externas) (Perfilamiento en línea con fuentes externas).
- **Objetivo:** Validar el paralelismo y la orquestación de múltiples llamados externos para no superar el umbral de espera del cliente en originación hipotecaria.
- **Precondiciones:** Motores de mock activos simulando latencias entre 50 ms y 200 ms para Open Data y Open Finance.
- **Estímulo:** Ejecutar 20.000 peticiones concurrentes de perfilamiento.
- **Respuesta esperada / medida:**
  - Tiempo de respuesta del perfilamiento personalizado p95 ≤ 400 ms y p99 ≤ 800 ms de extremo a extremo.
- **Tecnologías asociadas:** `ms-perfilamiento`, `conn-open-finance`, `conn-open-data`, mocks de terceros; generador de carga ([Sec. 4.1](#41-framework-para-pruebas)).
- **Interpretación:** Cumplir p95/p99 confirma paralelismo y materialización de señales. Incumplir implica serialización de llamadas o falta de caché (HA-02).
- **Esfuerzo asociado:** 5 h — Mauricio Rodriguez.

#### PR-03: Ingesta masiva paramétrica (Contrapresión)

- **Historia asociada:** [HA-08](Hoja-de-trabajo#ha-08--ingesta-masiva-de-eventos-paramétricos) (Ingesta masiva de eventos paramétricos).
- **Objetivo:** Comprobar la resiliencia de la plataforma de mensajería (event broker) ante tormentas de eventos climáticos/IoT.
- **Precondiciones:** Suscriptores operando a capacidad estándar.
- **Estímulo:** Inyectar 1.000.000 de eventos en un lapso de 10 minutos en los tópicos paramétricos.
- **Respuesta esperada / medida:**
  - El sistema aplica contrapresión (backpressure) encolando mensajes.
  - 0% de pérdida de eventos (garantía at-least-once).
  - Consumo asíncrono sin afectar el pool de conexiones de las bases de datos transaccionales.
- **Tecnologías asociadas:** `ms-parametrico`, `conn-telemetria`, broker de eventos, `ms-pagos` (desembolso idempotente).
- **Interpretación:** Cero pérdida y contrapresión validan mensajería asíncrona. Pérdida o saturación de BD implica mal particionamiento o falta de idempotencia (HA-08 / HA-29).
- **Esfuerzo asociado:** 3 h — Juan Acevedo.

---

### 3.2. Pruebas de disponibilidad y resiliencia (ingeniería de caos)

Validan enmascaramiento de fallos (*fault masking*), degradación elegante y recuperación.

#### PD-01: Degradación elegante por caída de terceros

- **Historia asociada:** [HA-03](Hoja-de-trabajo#ha-03--aislamiento-del-presupuesto-por-dependencia), [HA-04](Hoja-de-trabajo#ha-04--degradación-ante-caída-de-fuente-externa).
- **Objetivo:** Comprobar que los *circuit breakers* y tiempos de espera duros aíslan fallas externas y protegen el *core*.
- **Precondiciones:** Sistema en operación. Integración de KYC / Open Finance activa.
- **Estímulo:** Introducir latencia artificial severa (mayor a 1 segundo) o indisponibilidad (HTTP 503) en el mock del proveedor externo.
- **Respuesta esperada / medida:**
  - El adaptador corta la petición a los 700 ms exactos (timeout duro).
  - El *circuit breaker* se abre.
  - El sistema responde con el perfil en caché o valores por defecto.
  - Disponibilidad del recorrido de venta ≥ 99,9%.
- **Tecnologías asociadas:** adaptadores `conn-open-finance` / KYC, caché de perfil, mocks con falla inyectada.
- **Interpretación:** Timeout + breaker + respuesta degradada aceptan HA-03/HA-04. Si el *core* espera al tercero o cae la venta, el aislamiento es insuficiente.
- **Esfuerzo asociado:** 3 h — Juan Acevedo.

#### PD-02: Recuperación ante pérdida de zona de disponibilidad

- **Historia asociada:** [HA-05](Hoja-de-trabajo#ha-05--continuidad-ante-pérdida-de-zona) (Continuidad ante pérdida de zona).
- **Objetivo:** Validar la topología multi-zona y la replicación de datos transaccionales.
- **Precondiciones:** Nodos distribuidos en al menos dos zonas de disponibilidad (AZ).
- **Estímulo:** Desconexión forzada (apagado o partición de red) de una AZ completa.
- **Respuesta esperada / medida:**
  - Redirección de tráfico automático hacia la AZ sana.
  - Tiempo de recuperación objetivo (RTO) ≤ 10 minutos.
  - Punto de recuperación objetivo (RPO) ≤ 30 segundos (pérdida máxima de transacciones no confirmadas).
- **Tecnologías asociadas:** despliegue nube multi-AZ ([modelo de despliegue](Vision-de-arquitectura#modelo-de-despliegue)), almacenes replicados.
- **Interpretación:** RTO/RPO dentro de umbral aceptan replicación y failover. Incumplir obliga a revisar síncrona vs asíncrona (HA-05).
- **Esfuerzo asociado:** 2 h — Juan Acevedo.

#### PD-03: Tolerancia a desconexión del cliente (modo offline)

- **Historia asociada:** [HA-18](Hoja-de-trabajo#ha-18--reporte-de-siniestro-con-conectividad-intermitente), [HA-19](Hoja-de-trabajo#ha-19--billetera-de-pólizas-en-modo-offline).
- **Objetivo:** Validar la arquitectura de sincronización asíncrona y almacenamiento local del cliente móvil.
- **Precondiciones:** Cliente móvil autenticado, con caché local inicializada.
- **Estímulo:** Corte de conectividad de red en el móvil → captura de siniestro con evidencia → reconexión.
- **Respuesta esperada / medida:**
  - La arquitectura (vía BFF y almacenamiento local) asegura el guardado de captura y evidencia cifrada localmente.
  - Al recuperar la red, los datos se sincronizan aplicando idempotencia (cero avisos duplicados). Las pruebas manuales/usabilidad comprobarán la respuesta visual.
- **Tecnologías asociadas:** cliente Android (Kotlin / Jetpack Compose), `BFF Movil`, `ms-siniestros`, almacenamiento local cifrado.
- **Interpretación:** Persistencia local + sync idempotente aceptan HA-18/HA-19. Duplicados o pérdida de evidencia implican fallo de cola local o de claves de idempotencia.
- **Esfuerzo asociado:** 3 h — Martin Romero.

---

### 3.3. Pruebas de seguridad

Garantizan protección de datos, mínimo privilegio y cumplimiento normativo (Ley 1581, Finanzas Abiertas, PCI-DSS en pagos).

#### PS-01: Bloqueo de ataques en línea y aislamiento por socio

- **Historia asociada:** [HA-09](Hoja-de-trabajo#ha-09--aislamiento-de-carga-por-socio), [HA-30](Hoja-de-trabajo#ha-30--detección-de-ataque-o-fraude-en-línea).
- **Objetivo:** Validar las políticas del API Gateway (rate limiting, cuotas y detección de anomalías).
- **Precondiciones:** API Gateway configurado con cuotas específicas por *tenant* (socio).
- **Estímulo:** Un socio (o atacante) excede intencionalmente su cuota enviando miles de peticiones malformadas o un ataque DoS (capa 7).
- **Respuesta esperada / medida:**
  - Patrón anómalo bloqueado (HTTP 429 / 403) en ≤ 1 segundo.
  - El exceso de carga no afecta el presupuesto de latencia del resto del sistema (aislamiento de carga efectivo).
- **Tecnologías asociadas:** `API Gateway (socios)`, `ms-identidad`, cuotas por socio.
- **Interpretación:** 429/403 en ≤ 1 s sin degradar otros tenants acepta HA-09/HA-30. Contagio de latencia implica falta de mamparos en el gateway.
- **Esfuerzo asociado:** 2 h — Martin Romero.

#### PS-02: Propagación de revocación de consentimiento

- **Historia asociada:** [HA-10](Hoja-de-trabajo#ha-10--revocación-efectiva-del-consentimiento).
- **Objetivo:** Confirmar que la arquitectura basada en eventos propaga la revocación de acceso a los datos de forma centralizada (*privacy by design*).
- **Precondiciones:** Múltiples proyecciones de lectura pobladas con datos de un cliente.
- **Estímulo:** El cliente revoca su consentimiento desde la aplicación.
- **Respuesta esperada / medida:**
  - Evento de revocación publicado y procesado por todos los consumidores en ≤ 5 minutos.
  - Consultas subsecuentes desde módulos analíticos y cotizadores tienen 0% de visibilidad sobre esos datos.
- **Tecnologías asociadas:** `ms-consentimiento`, bus de eventos, proyecciones de `ms-cotizacion` / analítica.
- **Interpretación:** Cero visibilidad en ≤ 5 min acepta HA-10. Datos residuales en proyecciones exigen revisar consumidores y retención (tensión con HA-11).
- **Esfuerzo asociado:** 3 h — Mauricio Rodriguez.

---

### 3.4. Pruebas de integración y contratos de APIs

#### PI-01: Evolución de API sin romper clientes (backwards compatibility)

- **Historia asociada:** [HA-16](Hoja-de-trabajo#ha-16--evolución-de-api-sin-romper-clientes).
- **Objetivo:** Asegurar que los componentes (canal web, app móvil, API socios) confíen en contratos estables (patrón BFF o versionado de API).
- **Precondiciones:** Cliente web y móvil consumiendo la versión v1.
- **Estímulo:** Despliegue de la versión v2 de la API central con cambios en la estructura de entidades subyacente.
- **Respuesta esperada / medida:**
  - Pruebas de contrato controladas por el consumidor (*consumer-driven contract tests*) pasan.
  - Coexistencia de versiones permitida arquitectónicamente sin forzar actualizaciones (0 despliegues simultáneos forzados).
- **Tecnologías asociadas:** BFF Web / BFF Móvil / BFF Socios, contratos de API, versionado; herramienta de contrato ([Sec. 4.1](#41-framework-para-pruebas)).
- **Interpretación:** Contratos verdes y v1 viva aceptan HA-16. Rotura de clientes implica acoplamiento al modelo interno (falta de BFF o de versionado).
- **Esfuerzo asociado:** 2 h — Martin Romero.

---

### 3.5. Pruebas de modificabilidad

#### PM-01: Modificación en caliente del motor de reglas (rating)

- **Historia asociada:** [HA-12](Hoja-de-trabajo#ha-12--cambio-aislado-de-reglas-de-rating).
- **Objetivo:** Comprobar el bajo acoplamiento arquitectónico separando la lógica actuarial de los componentes de orquestación (alta cohesión).
- **Precondiciones:** Sistema operando con reglas versión A.
- **Estímulo:** Se inyecta la versión de reglas B para recalcular primas.
- **Respuesta esperada / medida:**
  - El cambio se aplica en el contenedor/módulo de reglas sin requerir redespliegue del núcleo.
  - Cero interrupciones en flujos de cotización que no utilicen esas reglas.
- **Tecnologías asociadas:** `ms-cotizacion` / módulo de reglas, `ms-catalogo`.
- **Interpretación:** Cambio en caliente sin downtime acepta HA-12. Redespliegue del núcleo implica reglas embebidas en la orquestación.
- **Esfuerzo asociado:** 1 h — Martin Romero.

---

## 4. Frameworks y ambientes

### 4.1. Framework para pruebas

#### 1. Pruebas de Extremo a Extremo (E2E) - Multiplataforma

Para validar los 6 recorridos críticos simulando el uso real (Validación) en Web y Móvil:

- **Herramienta Principal:** Kraken (Framework BDD Multiplataforma).
- **Justificación:** Kraken está diseñado específicamente para orquestar escenarios BDD escritos en Gherkin y mapearlos a definiciones de pasos (Step Definitions) sin importar si el canal subyacente es Web (AngularJS) o Móvil (Android/Kotlin). Cumple directamente con los lineamientos de la [Sec. 2.6](#26-patrones-y-lineamientos-de-automatización).
- **Stack por canal (repositorios separados):** el detalle vive en [Sec. 4.2](#42-framework-para-el-componente-web) (Cucumber + Gherkin + Karma) y [Sec. 4.3](#43-framework-para-el-componente-móvil) (JUnit E2E de Jetpack Compose y JUnit unitario).

#### 2. Pruebas de Integración y Contrato (Módulo)

Para el experimento [PI-01](#pi-01-evolución-de-api-sin-romper-clientes-backwards-compatibility) (Evolución de API sin romper clientes) y la validación del núcleo en Python:

- **Herramienta:** PyTest (Python) integrado con Pact (para pruebas de contrato impulsadas por el consumidor - CDC).
- **Justificación:** PyTest verificará la correcta implementación de las reglas del motor de rating (Verificación), mientras que Pact nos asegurará que las modificaciones en el core no rompan los contratos esperados por el BFF Web, BFF Movil o el API Gateway de Socios.

#### 3. Pruebas de Rendimiento y Escalabilidad (Experimentos PR)

Para validar los atributos de latencia y absorción de picos ([PR-01](#pr-01-escalabilidad-ante-picos-masivos-campaña-de-socio), [PR-02](#pr-02-presupuesto-de-latencia-en-perfilamiento-complejo), [PR-03](#pr-03-ingesta-masiva-paramétrica-contrapresión)):

- **Herramienta:** K6 (de Grafana) o JMeter.
- **Justificación:** K6 permite escribir los scripts de carga en JavaScript, integrándose muy bien en repositorios de código modernos, y es capaz de simular las 50.000 solicitudes/minuto exigidas para verificar el aprovisionamiento elástico y la contrapresión del broker de eventos.

#### 4. Pruebas de Reconocimiento Autónomas (Exploración y Robustez)

Para someter el cliente móvil a estrés y evaluar la degradación del modo offline ([PD-03](#pd-03-tolerancia-a-desconexión-del-cliente-modo-offline)):

- **Herramienta:** Android UI Exerciser Monkey o la familia RIP X.
- **Justificación:** Estas herramientas inyectarán un alto volumen de eventos aleatorios rápidos para asegurar que la aplicación Android (Kotlin / Jetpack Compose) no sufra crashes inesperados bajo conectividad intermitente (oráculo implícito).

#### 5. Validación Visual (VRT - Visual Regression Testing)

Para confirmar que AngularJS y Android (Jetpack Compose) no son simplemente la misma interfaz redimensionada:

- **Herramienta:** Resemble.js o BackstopJS.
- **Justificación:** Capturará los árboles de pintado y la jerarquía de los componentes, fallando la prueba si el umbral de diferencia visual supera lo definido en nuestra línea base.

### 4.2. Framework para el componente web

El cliente web se desarrolla en **AngularJS** con **TypeScript**. El stack de pruebas del canal web es:

- **E2E / BDD:** Cucumber, con escenarios escritos en **Gherkin** (`Given` / `When` / `Then`), alineado con los lineamientos de la [Sec. 2.6](#26-patrones-y-lineamientos-de-automatización). Cubre los seis recorridos críticos en el canal web (cobertura funcional total y pantallas solo-web: venta asistida, back-office, peritos, tableros y reportes).
- **Unitarias:** pruebas unitarias de **AngularJS** y **TypeScript**, ejecutadas con **Karma** (cobertura de sentencias y ramas de la lógica de presentación, componentes y servicios del cliente).
- **Justificación:** Cucumber acerca el lenguaje de negocio a los recorridos web sin acoplar los scripts a localizadores. Karma es el *test runner* del canal AngularJS/TypeScript en CI, de modo que las unitarias del cliente se ejecutan de forma aislada del núcleo Python.

### 4.3. Framework para el componente móvil

El cliente móvil se desarrolla en **Android (Kotlin)** con **Jetpack Compose**. El stack de pruebas del canal móvil es:

- **E2E:** **JUnit E2E** para Jetpack Compose (`createAndroidComposeRule` / Compose UI Test). Cubre el subconjunto core en movilidad, las capacidades nativas (cámara, geoetiquetado, biometría, push, geolocalización) y el modo offline ([PD-03](#pd-03-tolerancia-a-desconexión-del-cliente-modo-offline)).
- **Unitarias:** **JUnit** para pruebas unitarias de Kotlin (lógica de presentación, billetera, cola local, sincronización e idempotencia), independientes de emulador cuando no hay UI.
- **Justificación:** JUnit es el *runner* nativo de Android. Las APIs de prueba de Compose validan la UI declarativa con semántica y *test tags*, sin `xpath`/`css` ni esperas estáticas, coherente con POM y *dynamic waits* de la [Sec. 2.6](#26-patrones-y-lineamientos-de-automatización).

### 4.4. Ambiente cloud para backend, herramientas de test

_Pendiente._

