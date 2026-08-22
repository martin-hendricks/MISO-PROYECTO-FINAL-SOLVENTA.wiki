# 📋 Backlog Jira — Solventa

Inventario de work items en Jira al **19 ago 2026**, agrupado por proyecto y por tipo. Las descripciones de **SOLV** usan la plantilla MISO del archivo de actualización ([`files/SOLV_description_update.csv`](files/SOLV_description_update.csv)); **SBA** y **SA** salen del export ([`files/Jira_19-ago-26.csv`](files/Jira_19-ago-26.csv)). El caso de negocio y los recorridos críticos están en [`files/MISW4501-202614-Proyecto.pdf`](files/MISW4501-202614-Proyecto.pdf) (§§2.3, 5.1–5.2 y 6).

Propuesta de reimportación con historias más pequeñas: [Propuesta backlog granular o refinado](Propuesta-Backlog-granular-o-refinado).

## Inventario

| Proyecto | Nombre | Épico | Feature | Historia / Story | Task | Total |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| **SOLV** | Solventa | 8 | 21 | 46 | 0 | 75 |
| **SBA** | Solventa - Backlog Arquitectura | 0 | 0 | 43 | 2 | 45 |
| **SA** | Solventa - Trabajo Equipo Entregables | 8 | 0 | 0 | 93 | 101 |
| | **Total** | 16 | 21 | 89 | 95 | 221 |

## Cómo se alinea con el caso

| Proyecto | Rol en el backlog | Ancla en el PDF |
| --- | --- | --- |
| **SOLV** | Producto: épicos, features e historias de usuario web, móvil y BFF | §5.1 seis recorridos críticos; §5.2 canales web vs. móvil |
| **SBA** | Arquitectura: escenarios de calidad (HA) y spikes de experimento | §6 seis ejes (latencia, escalabilidad, disponibilidad, seguridad, modificabilidad, integración) |
| **SA** | Entrega del curso: épicos por semana EDT y tareas de evidencia | Entregas semanales del proyecto (no son capacidades de negocio) |

Recorridos críticos del PDF §5.1: **cotización embebida**, **suscripción y emisión**, **siniestro asistido**, **siniestro paramétrico automático**, **perfilamiento y oferta de vida hipotecario**, **gestión del ciclo de vida**.

---

## SOLV — Solventa

Backlog de producto. Épicos E1–E8 cubren cliente web, cliente móvil, plataforma de integración, núcleo de rating/emisión, Open Finance y fundamentos DevOps.

- [Épicos](#épicos-solv)
- [Features](#features-solv)
- [Historias](#historias-solv)

### Épicos (SOLV)

<div style="font-size: 90%">

| Clave | Resumen | Estado | Capacidad PDF 2.3 | Recorridos PDF 5.1 | Éxito |
| --- | --- | --- | --- | --- | --- |
| SOLV-14 | E1 · Cliente Web - Venta y Gestión | To Do | Cotización y precio (rating); Emisión y gestión de pólizas; Distribución y socios. | Cotización embebida; Suscripción y emisión; Siniestro paramétrico automático (vista de trazabilidad); Gestión del ciclo de vida. | Asesores y clientes en escritorio cotizan, aceptan, emiten y gestionan pólizas en un solo portal; consulta de póliza/siniestro en p95 ≤ 150 ms; un cambio de UI web no obliga a redesplegar el móvil ni a los socios. |
| SOLV-16 | E2 · Cliente Web - Back-office | To Do | Siniestros (claims); Distribución y socios; Analítica, fraude y cumplimiento. | Siniestro asistido; Gestión del ciclo de vida (reportes a regulador y reaseguradoras). | Operadores evalúan y enrutan siniestros con trazabilidad; socios se administran con aislamiento de datos; la reportería no degrada el p95 de los recorridos transaccionales. |
| SOLV-7 | E3 · Cliente Móvil - Gestión y Reporte de Siniestros | To Do | Siniestros (claims); Emisión y gestión de pólizas (consulta de estado). | Siniestro asistido; Siniestro paramétrico automático (avisos y estado). | El cliente reporta con foto/video geoetiquetado sin perder evidencia si cae la red; recibe push de paramétrico, vencimiento y estado de siniestro; solicita asistencia en sitio desde el mapa de prestadores. |
| SOLV-8 | E4 · Cliente Móvil - Identidad | To Do | Identidad, consentimiento y KYC; Emisión y gestión de pólizas; Cobros, pagos y recaudo. | Enabler de los recorridos móviles; Gestión del ciclo de vida (consulta y pago); Siniestro paramétrico automático (vista de eventos). | Onboarding con selfie/prueba de vida y acceso con huella o rostro; consulta de coberturas offline con sincronización posterior; débito de prima sin custodiar PAN; consulta de estado en p95 ≤ 150 ms. |
| SOLV-13 | E5 · Plataforma de Integración (Enabler) | To Do | Distribución y socios (embedded); Identidad, consentimiento y KYC (autorización). | Enabler de los seis recorridos críticos (PDF 5.1). | Contratos BFF versionados y estables; un cambio en web no obliga a redesplegar móvil ni a los 30+ socios; autorización Zero Trust fuera de los clientes; cuotas y aislamiento por socio. |
| SOLV-15 | E6 · Core Transversal (Enabler) | To Do | Cotización y precio (rating); Suscripción (underwriting); Emisión y gestión de pólizas. | Cotización embebida; Suscripción y emisión. | Cotización extremo a extremo p95 ≤ 250 ms y p99 ≤ 500 ms; decisión + emisión p95 ≤ 1,5 s y p99 ≤ 3 s; cada dependencia externa con presupuesto ≤ 120 ms y timeout duro a 700 ms. |
| SOLV-18 | E7 · Core Transversal (Open Finance) | To Do | Perfilamiento y personalización (Open Data); Cotización y precio; Suscripción. | Perfilamiento y oferta de vida hipotecario. | Perfil de riesgo y precio personalizado en p95 ≤ 400 ms y p99 ≤ 800 ms; toda decisión de suscripción trazable y reconstruible al 100% para actuaría y regulador; degradación con caché/valor por defecto si un proveedor supera 700 ms. |
| SOLV-19 | E8 · Fundaciones y DevOps (Enabler) | To Do | Transversal (enabler de arquitectura y operación). No es una capacidad de producto del PDF 2.3. | Enabler. No implementa un recorrido de negocio por sí mismo. | Ambientes reproducibles (destruir/recrear); monitores en vivo para disponibilidad ≥ 99,97% mensual; E2E, carga/estrés (p95 cotización) y SAST en el pipeline CI/CD. |

</div>

### Features (SOLV)

<div style="font-size: 90%">

| Clave | Resumen | Estado | Épico padre | Recorridos PDF 5.1 | Historias en alcance |
| --- | --- | --- | --- | --- | --- |
| SOLV-20 | F1.1 · Venta asistida y cotización en escritorio | To Do | SOLV-14 · E1 · Cliente Web - Venta y Gestión | Cotización embebida; Suscripción y emisión. | SOLV-37, SOLV-38, SOLV-46, SOLV-48 |
| SOLV-21 | F1.2 · Administración y ciclo de vida de pólizas | To Do | SOLV-14 · E1 · Cliente Web - Venta y Gestión | Gestión del ciclo de vida. | SOLV-56 |
| SOLV-22 | F1.3 · Autoservicio del cliente en escritorio | To Do | SOLV-14 · E1 · Cliente Web - Venta y Gestión | Siniestro paramétrico automático (vista); Gestión del ciclo de vida (consulta). | SOLV-52, SOLV-75 |
| SOLV-57 | F1.4 · Cobertura funcional total del negocio | To Do | SOLV-14 · E1 · Cliente Web - Venta y Gestión | Los seis recorridos críticos en lo que respecta a cobertura de UI web (PDF 5.1 y 5.2). | SOLV-76 |
| SOLV-58 | F2.1 · Back-office de socios de distribución | To Do | SOLV-16 · E2 · Cliente Web - Back-office | Gestión del ciclo de vida; enabler de Cotización embebida (alta y operación del socio). | SOLV-77 |
| SOLV-59 | F2.2 · Tableros y reportería operacional | To Do | SOLV-16 · E2 · Cliente Web - Back-office | Siniestro paramétrico automático (monitoreo); Gestión del ciclo de vida (reportes). | SOLV-78 |
| SOLV-60 | F2.3 · Gestión operativa de siniestros | To Do | SOLV-16 · E2 · Cliente Web - Back-office | Siniestro asistido. | SOLV-50 |
| SOLV-61 | F3.1 · Reporte de siniestro con cámara y Geoetiquetado (Geotagging) y Geolocalización. | To Do | SOLV-7 · E3 · Cliente Móvil - Gestión y Reporte de Siniestros | Siniestro asistido. | SOLV-23, SOLV-24, SOLV-49 |
| SOLV-62 | F3.2 · Notificaciones push | To Do | SOLV-7 · E3 · Cliente Móvil - Gestión y Reporte de Siniestros | Siniestro paramétrico automático; Gestión del ciclo de vida; Siniestro asistido. | SOLV-27, SOLV-28, SOLV-29 |
| SOLV-63 | F3.3 · Geoetiquetado (Geotagging) y Geolocalización.localización y asistencia | To Do | SOLV-7 · E3 · Cliente Móvil - Gestión y Reporte de Siniestros | Siniestro asistido. | SOLV-30, SOLV-31, SOLV-32 |
| SOLV-64 | F3.4 · Escaneo de documentos | To Do | SOLV-7 · E3 · Cliente Móvil - Gestión y Reporte de Siniestros | Siniestro asistido; Gestión del ciclo de vida. | SOLV-35, SOLV-36 |
| SOLV-65 | F4.1 · Onboarding biométrico Zero-Trust | To Do | SOLV-8 · E4 · Cliente Móvil - Identidad | Enabler de todos los recorridos móviles (identidad y consentimiento). | SOLV-25, SOLV-26, SOLV-40, SOLV-41 |
| SOLV-66 | F4.2 · Billetera offline y sincronización (CQRS) | To Do | SOLV-8 · E4 · Cliente Móvil - Identidad | Gestión del ciclo de vida (consulta de cobertura). | SOLV-33, SOLV-34 |
| SOLV-67 | F4.3 · Consulta rápida de pólizas y estado | To Do | SOLV-8 · E4 · Cliente Móvil - Identidad | Gestión del ciclo de vida; Siniestro paramétrico automático. | SOLV-51, SOLV-55, SOLV-79 |
| SOLV-68 | F4.4 · Gestión y pago seguro de primas | To Do | SOLV-8 · E4 · Cliente Móvil - Identidad | Suscripción y emisión (cobro de prima); Gestión del ciclo de vida (recaudo). | SOLV-80 |
| SOLV-69 | F5.1 · Despliegue API Gateway y BFF Web/Mobile | To Do | SOLV-13 · E5 · Plataforma de Integración (Enabler) | Enabler de los seis recorridos críticos. | SOLV-43, SOLV-44 |
| SOLV-70 | F5.2 · Configuración RBAC y validación JWT | To Do | SOLV-13 · E5 · Plataforma de Integración (Enabler) | Enabler (seguridad de API de socios y de clientes). | SOLV-39, SOLV-42 |
| SOLV-71 | F6.1 · Motor Rating y Decisión Automática | To Do | SOLV-15 · E6 · Core Transversal (Enabler) | Cotización embebida; Suscripción y emisión. | SOLV-45, SOLV-47 |
| SOLV-72 | F7.1 · Orquestación de Perfilamiento Externo | To Do | SOLV-18 · E7 · Core Transversal (Open Finance) | Perfilamiento y oferta de vida hipotecario. | SOLV-53, SOLV-54 |
| SOLV-73 | F8.1 · Aprovisionamiento de Infraestructura Cloud (IaC) | To Do | SOLV-19 · E8 · Fundaciones y DevOps (Enabler) | Enabler. | SOLV-81, SOLV-82, SOLV-83 |
| SOLV-74 | F8.2 · Plataforma de Pruebas y Calidad Arquitectónica | To Do | SOLV-19 · E8 · Fundaciones y DevOps (Enabler) | Enabler (evidencia de ASRs de latencia, escalabilidad y seguridad). | SOLV-84, SOLV-85, SOLV-86 |

</div>

### Historias (SOLV)

Plantilla MISO en una sola descripción (*Como …, quiero …, para …*), con recorrido PDF 5.1 y canal (web, móvil, BFF o DevOps). Criterios Gherkin y DoD viven en Jira (campo Description del CSV de actualización).

<div style="font-size: 85%">

| Clave | Resumen | Estado | Padre | Canal | Recorrido crítico | Descripción |
| --- | --- | --- | --- | --- | --- | --- |
| SOLV-37 | Desarrollo de framework base UI Web | To Do | SOLV-14 | Web | Cotización embebida; Suscripción y emisión; Gestión del ciclo de vida | Como asesor o socio que opera Solventa desde escritorio, quiero una interfaz web clara para gestionar cotizaciones, pólizas y siniestros, para operar todo el negocio desde un solo portal. |
| SOLV-38 | Programación de MockUp funcional Web | To Do | SOLV-14 | Web | Cotización embebida; Suscripción y emisión; Siniestro asistido | Como stakeholder de negocio, quiero un mockup funcional de la aplicación web, para validar flujos de cotización, emisión y siniestros antes de invertir en desarrollo completo. |
| SOLV-46 | Desarrollo de adaptador Web para Cotización | To Do | SOLV-14 | Web | Cotización embebida | Como asesor o usuario web del socio, quiero una interfaz de cotización embebida en el portal web, para ofrecer y simular seguros en tiempo real durante la venta. |
| SOLV-48 | Desarrollo de adaptador Web para Suscripción y Emisión | To Do | SOLV-14 | Web | Suscripción y emisión | Como asesor en el portal web, quiero gestionar la aceptación, firma y emisión de la póliza en una sola pantalla, para reducir errores y tiempos de procesamiento. |
| SOLV-52 | Desarrollo de vista Web para siniestros paramétricos | To Do | SOLV-14 | Web | Siniestro paramétrico automático | Como cliente asegurado en escritorio, quiero ver en el portal web la trazabilidad documental de un disparo paramétrico, para entender y conservar evidencia de por qué se pagó automáticamente. |
| SOLV-56 | Desarrollo de adaptador Web para Gestión de Ciclo de Vida | To Do | SOLV-14 | Web | Gestión del ciclo de vida | Como operador en back-office web, quiero administrar renovaciones, modificaciones, cancelaciones y reportes regulatorios desde un módulo central, para cumplir los procesos y plazos exigidos. |
| SOLV-75 | Desarrollo de portal de autoservicio web | To Do | SOLV-14 | Web | Gestión del ciclo de vida; Cotización embebida (consulta post-venta) | Como cliente asegurado en escritorio, quiero un portal de autoservicio web para consultar y gestionar lo básico de mis pólizas, para atenderme sin depender siempre de un asesor. |
| SOLV-76 | Integración de orquestador maestro web | To Do | SOLV-14 | Web | Los seis recorridos críticos (cobertura de canal web). | Como asesor o operador web, quiero que toda capacidad de negocio tenga una interfaz en el portal (orquestador maestro), para que no queden funcionalidades huérfanas sin pantalla. |
| SOLV-50 | Desarrollo de adaptador Web para Siniestro Asistido | To Do | SOLV-16 | Web | Siniestro asistido | Como operador de siniestros, quiero una pantalla web para ver, evaluar y actualizar siniestros asistidos, para tomar decisiones rápidas y trazables. |
| SOLV-77 | Panel de administración multitenant | To Do | SOLV-16 | Web | Cotización embebida (operación del socio); Gestión del ciclo de vida | Como socio de distribución, quiero consultar mis ventas, mi consumo de API y el estado de mis integraciones desde un back-office, para operar mi canal sin depender del equipo de Solventa para cada consulta. |
| SOLV-78 | Implementación de analítica y SLAs operativos | To Do | SOLV-16 | Web | Siniestro paramétrico automático; Gestión del ciclo de vida | Como analista de operaciones, quiero tableros de SLAs, volúmenes y anomalías alimentados por eventos, para monitorear sin afectar la latencia transaccional. |
| SOLV-23 | Captura de foto/video de siniestro | To Do | SOLV-7 | Móvil | Siniestro asistido | Como cliente asegurado, quiero capturar fotos y videos del siniestro desde la app, para adjuntar evidencia clara al momento del reporte. |
| SOLV-24 | Captura de recibo/daño como evidencia | To Do | SOLV-7 | Móvil | Siniestro asistido | Como cliente asegurado, quiero escanear recibos y evidencia de daño desde la cámara, para que el equipo de siniestros pueda evaluar mi caso sin pedirme documentos adicionales. |
| SOLV-27 | Avisos de paramétrico automático | To Do | SOLV-7 | Móvil | Siniestro paramétrico automático | Como cliente con pólizas paramétricas, quiero recibir notificaciones push cuando se pague automáticamente un siniestro, para tener claridad inmediata sobre la indemnización. |
| SOLV-28 | Vencimiento y renovación | To Do | SOLV-7 | Móvil | Gestión del ciclo de vida | Como cliente asegurado, quiero recibir notificaciones de vencimiento y renovación de mis pólizas, para no perder cobertura por olvido. |
| SOLV-29 | Estado de siniestro | To Do | SOLV-7 | Móvil | Siniestro asistido | Como cliente que reportó un siniestro, quiero notificaciones del cambio de estado de mi caso, para saber en qué va el proceso sin tener que llamar a soporte. |
| SOLV-30 | Mapa de prestadores | To Do | SOLV-7 | Móvil | Siniestro asistido | Como cliente con un siniestro en curso, quiero ver en un mapa los prestadores disponibles, para elegir dónde recibir atención. |
| SOLV-31 | Ubicar prestadores cercanos | To Do | SOLV-7 | Móvil | Siniestro asistido | Como cliente en la calle, quiero que la app ubique prestadores cercanos a mi posición, para acudir al lugar más conveniente y cubierto por mi póliza. |
| SOLV-32 | Solicitar asistencia en sitio | To Do | SOLV-7 | Móvil | Siniestro asistido | Como cliente con una emergencia, quiero solicitar asistencia en sitio desde la app, para que un prestador pueda llegar a mi ubicación sin que yo tenga que explicar la dirección. |
| SOLV-35 | Digitalización de soportes desde cámara | To Do | SOLV-7 | Móvil | Siniestro asistido; Gestión del ciclo de vida | Como cliente, quiero escanear documentos físicos con la cámara, para adjuntarlos al trámite sin usar un escáner tradicional. |
| SOLV-36 | Carga de soporte digitalizado | To Do | SOLV-7 | Móvil | Siniestro asistido; Gestión del ciclo de vida | Como cliente, quiero cargar archivos ya digitalizados desde mi teléfono, para completar la documentación de mi siniestro o solicitud de cambio de póliza. |
| SOLV-49 | Desarrollo de adaptador Móvil para Siniestro Asistido | To Do | SOLV-7 | Móvil | Siniestro asistido | Como cliente, quiero reportar un siniestro desde la app móvil con un flujo guiado, para que el sistema me pida solo la información necesaria y pueda iniciar la atención rápidamente. |
| SOLV-25 | Onboarding de usuario | To Do | SOLV-8 | Móvil | Enabler (identidad / KYC). Habilita los recorridos móviles. | Como nuevo cliente, quiero realizar mi onboarding desde la app móvil con captura de datos y verificación de identidad, para empezar a usar mis pólizas sin ir a una oficina. |
| SOLV-26 | Autenticación biométrica | To Do | SOLV-8 | Móvil | Enabler (identidad). Habilita los recorridos móviles. | Como cliente recurrente, quiero ingresar a la app con autenticación biométrica, para acceder rápido y seguro a mis pólizas y siniestros. |
| SOLV-33 | Consulta de coberturas y credenciales | To Do | SOLV-8 | Móvil | Gestión del ciclo de vida | Como cliente asegurado, quiero ver desde el móvil mis pólizas, coberturas y credenciales, para demostrar mi cobertura en cualquier momento. |
| SOLV-34 | Consulta de coberturas y credenciales sin conexión | To Do | SOLV-8 | Móvil | Gestión del ciclo de vida | Como cliente que viaja con conectividad limitada, quiero consultar mis pólizas offline y que la app sincronice cambios luego, para no depender siempre de la red para acceder a mi cobertura. |
| SOLV-40 | Desarrollo de flujos de fallback y UI Biometría Móvil | To Do | SOLV-8 | Móvil | Enabler (identidad). | Como cliente asegurado, quiero completar el acceso móvil aunque la biometría falle, para no quedar bloqueado fuera de mis pólizas y siniestros. |
| SOLV-41 | Programación de MockUp funcional Mobile | To Do | SOLV-8 | Móvil | Siniestro asistido; Gestión del ciclo de vida; Enabler de identidad | Como equipo de producto, quiero un mockup funcional de la app móvil, para validar los recorridos móviles clave con usuarios reales. |
| SOLV-51 | Desarrollo de vista móvil para siniestros paramétricos | To Do | SOLV-8 | Móvil | Siniestro paramétrico automático | Como cliente con pólizas paramétricas, quiero ver en la app el detalle de eventos que dispararon pagos automáticos, para entender por qué recibí una indemnización. |
| SOLV-55 | Desarrollo de adaptador Móvil para Consulta de Pólizas | To Do | SOLV-8 | Móvil | Gestión del ciclo de vida | Como cliente, quiero consultar desde la app el estado de mis pólizas, para gestionar mi cobertura en movilidad sin llamadas ni trámites físicos. |
| SOLV-79 | Implementación de consulta rápida móvil | To Do | SOLV-8 | Móvil | Gestión del ciclo de vida | Como cliente asegurado o socio, quiero consultar el estado de mi póliza o de mi siniestro en el móvil con payloads ligeros, para obtener respuesta inmediata aun en redes inestables. |
| SOLV-80 | Integración de pasarela de pago móvil | To Do | SOLV-8 | Móvil | Suscripción y emisión; Gestión del ciclo de vida | Como cliente asegurado, quiero pagar la prima desde la app sin que Solventa almacene los datos de mi tarjeta, para que el débito sea seguro incluso ante reintentos o fallas. |
| SOLV-39 | Validación de roles y tokens JWT Web | To Do | SOLV-13 | BFF | Enabler (seguridad). Aplica a todos los recorridos web. | Como administrador de Solventa, quiero que los roles y permisos de la web se validen con tokens JWT en el gateway, para que asesores, socios y operadores solo ejecuten las acciones que les corresponden. |
| SOLV-42 | Validación de roles y tokens JWT Mobile | To Do | SOLV-13 | BFF | Enabler (seguridad). Aplica a todos los recorridos móviles. | Como responsable de seguridad, quiero que la app móvil respete los roles y permisos definidos mediante JWT en el gateway, para que la información sensible se mantenga protegida incluso en dispositivos personales. |
| SOLV-43 | Diseño de API para Web BFF | To Do | SOLV-13 | BFF | Enabler de los seis recorridos (canal web). | Como desarrollador del cliente web, quiero un BFF con APIs específicas para web, para consumir datos y acciones de negocio sin exponer complejidad innecesaria del backend central. |
| SOLV-44 | Diseño de API para Mobile BFF | To Do | SOLV-13 | BFF | Enabler de los recorridos móviles (siniestro, identidad, consulta). | Como desarrollador móvil, quiero un BFF optimizado para la app móvil, para soportar latencia baja y escenarios offline sin romper las integraciones existentes. |
| SOLV-45 | Integración de motor de rating en UI Móvil | To Do | SOLV-15 | Móvil | Cotización embebida | Como cliente que compra desde la app de un socio, quiero ver en la misma app la cotización de mi seguro en segundos, para decidir sin salir del flujo de compra. |
| SOLV-47 | Integración de motor de suscripción en UI Móvil | To Do | SOLV-15 | Móvil | Suscripción y emisión | Como cliente en la app, quiero aceptar una oferta y completar el pago desde el mismo flujo, para que mi póliza quede emitida de forma casi instantánea. |
| SOLV-53 | Integración de perfilamiento Open Finance en UI Móvil | To Do | SOLV-18 | Móvil | Perfilamiento y oferta de vida hipotecario | Como cliente que toma un crédito de vivienda desde el móvil, quiero ver una oferta de seguro de vida hipotecario personalizada en el mismo flujo, para entender claramente precio y coberturas. |
| SOLV-54 | Integración de perfilamiento Open Finance en UI Web | To Do | SOLV-18 | Web | Perfilamiento y oferta de vida hipotecario | Como asesor hipotecario en la web, quiero ver el perfil de riesgo del cliente y la oferta sugerida de seguro de vida, para explicar y ajustar opciones frente al cliente en tiempo real. |
| SOLV-81 | Configuración de repositorios e imágenes Docker base | To Do | SOLV-19 | DevOps | Enabler | Como equipo de desarrollo de Solventa, quiero repositorios e imágenes Docker base estandarizadas, para eliminar el síndrome de 'en mi máquina funciona' y arrancar ambientes iguales. |
| SOLV-82 | Despliegue de red y clúster AWS ECS con Terraform | To Do | SOLV-19 | DevOps | Enabler | Como equipo SRE / arquitectura, quiero desplegar red y clúster AWS ECS con Terraform, para reproducir la vista de despliegue, destruir y recrear ambientes controlando costo. |
| SOLV-83 | Implementación de monitores de aplicaciones en vivo | To Do | SOLV-19 | DevOps | Enabler (disponibilidad de journeys de venta y siniestros) | Como equipo SRE, quiero monitores de aplicaciones en vivo, para detectar fallas y sostener disponibilidad ≥ 99,97% mensual en journeys críticos. |
| SOLV-84 | Setup de framework E2E y flujos automatizados (Puppeteer/Jest) | To Do | SOLV-19 | DevOps | Enabler (evidencia de recorridos PDF 5.1) | Como equipo de calidad, quiero un framework E2E (Puppeteer/Jest) sobre los recorridos críticos, para prevenir regresiones en web y móvil antes de promover un cambio. |
| SOLV-85 | Diseño de pruebas de Carga y Estrés (Picos de tráfico) | To Do | SOLV-19 | DevOps | Enabler (ASR de latencia y escalabilidad). Recorrido bajo prueba: Cotización embebida. | Como equipo de arquitectura, quiero diseñar y ejecutar pruebas de carga y estrés ante picos de tráfico, para validar empíricamente que la cotización conserva p95 ≤ 250 ms al escalar. |
| SOLV-86 | Configuración de escaneo de seguridad estático (SAST) | To Do | SOLV-19 | DevOps | Enabler (seguridad). | Como área de seguridad, quiero escaneo de seguridad estático (SAST) en el pipeline CI/CD, para mitigar vulnerabilidades base (STRIDE) antes de producción. |

</div>

---

## SBA — Solventa · Backlog Arquitectura

Fuente de verdad de las HA: [Hoja de trabajo](Hoja-de-trabajo#backlog-de-arquitectura) (plantilla *Como / cuando / dado que / quiero / Esto debe suceder*, escenarios 6.1/6.2 más complemento §6.4–6.6).

Inventario Jira al **19 ago 2026** todavía no está sincronizado con esa hoja. Al actualizar SBA:

- **HA-05 (SBA-24):** dejar de ser pérdida de zona; pasar a **Suscripción y emisión automática** (p95 ≤ 1,5 s).
- **Cerrar o etiquetar fuera de alcance:** SBA-25 (HA-06), SBA-37/38 (HA-18/19), SBA-40 a SBA-44 (HA-21–25), SBA-48 (HA-29), SBA-8 a SBA-17 (HA-34–43).
- **Reescribir el escenario** de SBA-20 a SBA-36, SBA-39, SBA-45 a SBA-47, SBA-49 a SBA-52 con el texto de la hoja (sin p99, sin 60 s, sin RTO).

Historias de arquitectura (HA) expresadas como escenarios de atributo de calidad: estímulo, respuesta medible y Decide. El detalle fuente / estímulo / artefacto / entorno / respuesta / medida está en la [Hoja de trabajo](Hoja-de-trabajo#backlog-de-arquitectura).

- [Stories](#stories-sba)
- [Tasks](#tasks-sba)

### Stories (SBA)

<div style="font-size: 85%">

| Clave | HA | Resumen | Estado | Prioridad | Atributo de calidad | Riesgo | Escenario (Como / necesito / para) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SBA-20 | HA-01 | HA-01 · Presupuesto de latencia en cotización embebida | Por hacer | Medium | Latencia | Medio | Como plataforma de Solventa, necesito resolver una cotización embebida de extremo a extremo en menos de 250 ms en p95 durante el horario pico, para que el socio de distribución pueda mostrar el precio dentro de su propio recorrido de compra sin que el cliente perciba espera ni abandone la transacción. |
| SBA-21 | HA-02 | HA-02 · Perfilamiento en línea con fuentes externas | Por hacer | Medium | Latencia | Alto | Como plataforma de Solventa, necesito componer señales de Open Finance y Open Data de múltiples proveedores externos y devolver un perfil de riesgo con precio personalizado en menos de 400 ms en p95, para que la oferta de vida hipotecario se genere dentro del mismo flujo de originación del crédito sin que el cliente abandone. |
| SBA-22 | HA-03 | HA-03 · Aislamiento del presupuesto por dependencia | Por hacer | Medium | Latencia | Bajo | Como plataforma de Solventa, necesito acotar cada llamada saliente a un tercero a 120 ms de presupuesto con timeout duro a 700 ms, para que un proveedor lento de KYC, datos o pagos no consuma el presupuesto de latencia del recorrido completo ni arrastre a los demás. |
| SBA-23 | HA-04 | HA-04 · Degradación ante caída de fuente externa | Por hacer | Medium | Disponibilidad | Alto | Como plataforma de Solventa, necesito continuar cotizando con perfil cacheado o valores por defecto cuando un proveedor de Open Finance falla, para no perder la venta por una dependencia que no controlo. |
| SBA-24 | HA-05 | HA-05 · Continuidad ante pérdida de zona | Por hacer | Medium | Disponibilidad | Medio | Como plataforma de Solventa, necesito continuar operando desde zonas sanas cuando falla una zona de disponibilidad, recuperando en menos de 10 minutos y perdiendo a lo sumo 30 segundos de datos, para sostener la promesa de operación 24/7 frente al cliente y a los socios. |
| SBA-25 | HA-06 | HA-06 · Aislamiento de fallos entre módulos | Por hacer | Medium | Disponibilidad | Bajo | Como equipo de desarrollo de Solventa, necesito que la falla de un componente no crítico no detenga la venta ni el pago de siniestros, para poder desplegar en producción varias veces al día sin poner en riesgo los recorridos que generan ingreso. |
| SBA-26 | HA-07 | HA-07 · Absorción de pico por campaña de socio | Por hacer | Medium | Escalabilidad | Medio | Como plataforma de Solventa, necesito escalar de 500 a 50.000 cotizaciones por minuto en menos de 60 segundos conservando el p95, para que la campaña promocional de un socio se convierta en ingreso y no en errores y frustración del cliente. |
| SBA-27 | HA-08 | HA-08 · Ingesta masiva de eventos paramétricos | Por hacer | Medium | Escalabilidad | Alto | Como plataforma de Solventa, necesito absorber más de 1.000.000 de eventos en 10 minutos aplicando contrapresión y sin pérdida cuando un evento climático dispara pólizas paramétricas en masa, para que cada asegurado afectado reciba su pago automático y no se incumpla la promesa del producto. |
| SBA-28 | HA-09 | HA-09 · Aislamiento de carga por socio | Por hacer | Medium | Escalabilidad | Bajo | Como plataforma de Solventa, necesito limitar el consumo de cada socio a su cuota asignada, para que el crecimiento de 5 a 50 socios de distribución no sature la plataforma. |
| SBA-29 | HA-10 | HA-10 · Revocación efectiva del consentimiento | Por hacer | Medium | Seguridad | Alto | Como plataforma de Solventa, necesito propagar la revocación del consentimiento a todos los componentes y cachés que contienen datos derivados, para cumplir habeas data y la regulación de Finanzas Abiertas. |
| SBA-30 | HA-11 | HA-11 · Explicabilidad y reconstrucción de decisiones | Por hacer | Medium | Seguridad | Medio | Como plataforma de Solventa, necesito reconstruir al 100% cualquier decisión de suscripción con sus insumos y la versión de reglas vigente en el momento, para responder ante actuaría y el regulador cuando exijan justificar un precio emitido meses atrás. |
| SBA-31 | HA-12 | HA-12 · Cambio aislado de reglas de rating | Por hacer | Medium | Modificabilidad | Bajo | Como equipo de Solventa, necesito que actuaría ajuste una fórmula de tarificación sin redesplegar el sistema completo, para que el negocio pueda experimentar con precios al ritmo del mercado y no al ritmo del ciclo de release. |
| SBA-32 | HA-13 | HA-13 · Incorporación de un nuevo ramo | Por hacer | Medium | Modificabilidad | Bajo | Como equipo de Solventa, necesito añadir un ramo nuevo modificando únicamente componentes acotados y en menos de 2 semanas-equipo, para sostener el ritmo de lanzamiento de producto sin que cada línea nueva obligue a intervenir el núcleo. |
| SBA-33 | HA-14 | HA-14 · Sustitución de proveedor externo | Por hacer | Medium | Modificabilidad | Bajo | Como equipo de Solventa, necesito reemplazar el proveedor de KYC o de pagos modificando solo su adaptador, para no quedar atado comercialmente a un tercero ni asumir un costo de ingeniería desproporcionado cada vez que cambien las condiciones del contrato. |
| SBA-34 | HA-15 | HA-15 · Alta de socio embebido | Por hacer | Medium | Integrabilidad | Bajo | Como plataforma de Solventa, necesito incorporar un socio nuevo con contratos y credenciales estándar en menos de 1 semana y sin cambios en el núcleo, para que la meta de 30+ socios de distribución no dependa de un esfuerzo de ingeniería proporcional a cada alta. |
| SBA-35 | HA-16 | HA-16 · Evolución de API sin romper clientes | Por hacer | Medium | Integrabilidad | Alto | Como plataforma de Solventa, necesito publicar nuevas versiones de API manteniendo compatibilidad hacia atrás, para que agregar una capacidad al cliente móvil no obligue a redesplegar la web ni a los 30+ socios de distribución al mismo tiempo. |
| SBA-36 | HA-17 | HA-17 · Nueva fuente de Open Data tras adaptador | Por hacer | Medium | Integrabilidad | Bajo | Como plataforma de Solventa, necesito conectar una fuente nueva de Open Data u Open Finance detrás de un adaptador estándar sin afectar a los consumidores existentes, para enriquecer el perfilamiento de forma continua sin que cada fuente nueva propague cambios por todo el sistema. |
| SBA-37 | HA-18 | HA-18 · Reporte de siniestro con conectividad intermitente | Por hacer | Medium | Disponibilidad | Alto | Como cliente asegurado, necesito reportar un siniestro con fotos geoetiquetadas desde el lugar del hecho aunque tenga conectividad intermitente, para que la evidencia no se pierda y el trámite avance sin que deba repetir la captura al recuperar señal. |
| SBA-38 | HA-19 | HA-19 · Billetera de pólizas en modo offline | Por hacer | Medium | Disponibilidad | Bajo | Como cliente asegurado, necesito consultar mis coberturas y credenciales sin conexión, para poder acreditar mi seguro en el momento en que lo necesito aunque no tenga red disponible. |
| SBA-39 | HA-20 | HA-20 · Consulta de póliza y estado de siniestro | Por hacer | Medium | Latencia | Medio | Como cliente asegurado o socio, necesito consultar el estado de mi póliza o de mi siniestro en menos de 150 ms en p95, para obtener respuesta inmediata en el momento en que la necesito y no recurrir al canal telefónico. |
| SBA-40 | HA-21 | HA-21 · Onboarding y autenticación biométrica | Por hacer | Medium | Seguridad | Bajo | Como cliente asegurado, necesito verificar mi identidad con selfie y prueba de vida y luego acceder con huella o rostro, para completar la contratación sin fricción y proteger mi cuenta sin recordar contraseñas. |
| SBA-41 | HA-22 | HA-22 · Notificación de eventos relevantes | Por hacer | Medium | Integrabilidad | Bajo | Como cliente asegurado, necesito recibir aviso del pago paramétrico automático, del vencimiento de mi póliza y del avance de mi siniestro, para enterarme sin tener que consultar la aplicación. |
| SBA-42 | HA-23 | HA-23 · Venta asistida y operación desde el cliente web | Por hacer | Medium | Seguridad | Bajo | Como asesor de Solventa, necesito cotizar, suscribir y emitir en nombre de un cliente desde el cliente web con cobertura funcional completa, para atender casos que el autoservicio no resuelve sin depender de herramientas por fuera de la plataforma. |
| SBA-43 | HA-24 | HA-24 · Gestión del ciclo de vida y enrutamiento a prestadores | Por hacer | Medium | Disponibilidad | Bajo | Como operador de siniestros, necesito evaluar, aprobar o enrutar un siniestro a un perito, y gestionar renovaciones, modificaciones y cancelaciones de póliza, para sostener la operación del negocio más allá del momento de la venta. |
| SBA-44 | HA-25 | HA-25 · Autogestión del socio | Por hacer | Medium | Escalabilidad | Bajo | Como socio de distribución, necesito consultar mis ventas, mi consumo de API y el estado de mis integraciones desde un back-office, para operar mi canal sin depender del equipo de Solventa para cada consulta. |
| SBA-45 | HA-26 | HA-26 · Reportes al regulador y a reaseguradoras | Por hacer | Medium | Integrabilidad | Bajo | Como área de cumplimiento, necesito generar los reportes regulatorios y de cartera y siniestralidad hacia reaseguradoras mapeados a estándares del sector, para responder a obligaciones periódicas sin acoplar el modelo interno al formato de cada contraparte. |
| SBA-46 | HA-27 | HA-27 · Absorción de cambio regulatorio | Por hacer | Medium | Modificabilidad | Medio | Como responsable de cumplimiento, necesito que una nueva exigencia de Finanzas Abiertas o de habeas data se implemente en módulos localizados con impacto trazable, para responder dentro del plazo del regulador sin abrir una intervención mayor del sistema. |
| SBA-47 | HA-28 | HA-28 · Consumo por terceros analíticos | Por hacer | Medium | Integrabilidad | Bajo | Como equipo de analítica y fraude, necesito consumir datos y eventos del negocio mediante contratos explícitos, para construir modelos de riesgo sin acoplarme a los componentes que producen esos datos ni afectar su desempeño. |
| SBA-48 | HA-29 | HA-29 · Recaudo y pago sin pérdida de transacciones | Por hacer | Medium | Disponibilidad | Alto | Como cliente asegurado, necesito que el débito de mi prima y el desembolso de mi indemnización se ejecuten de forma segura incluso ante reintentos o fallas, para que no se me cobre dos veces ni quede sin pagar una indemnización confirmada. |
| SBA-49 | HA-30 | HA-30 · Detección de ataque o fraude en línea | Por hacer | Medium | Seguridad | Medio | Como área de seguridad, necesito detectar y bloquear un patrón anómalo en menos de 1 segundo cuando un actor malicioso ataca la API o simula siniestros, para contener el fraude sin interrumpir el servicio a los usuarios legítimos. |
| SBA-50 | HA-31 | HA-31 · Originación hipotecaria de fin de mes | Por hacer | Medium | Escalabilidad | Bajo | Como negocio de Solventa, necesito procesar los perfilamientos y ofertas de vida hipotecario durante el pico de cierres de crédito, para capturar la demanda concentrada de los bancos aliados. |
| SBA-51 | HA-32 | HA-32 · Reprocesamiento masivo de perfiles | Por hacer | Medium | Escalabilidad | Medio | Como área de riesgo, necesito recalcular más de 10 millones de perfiles en menos de 2 horas cuando se incorporan nuevas fuentes de Open Data, para mantener la cartera correctamente tarificada sin afectar la experiencia de los usuarios en línea. |
| SBA-52 | HA-33 | HA-33 · Habilitación de un nuevo país | Por hacer | Medium | Escalabilidad | Medio | Como negocio de Solventa, necesito habilitar un mercado nuevo escalando por dominio y región en menos de 4 semanas, para sostener la expansión a México, Chile y Perú sin reescribir el núcleo de la plataforma. |
| SBA-8 | HA-34 | HA-34. Diseñar e Implementar Arquitectura Hexagonal Base (Boilerplate) | Por hacer | Highest | Modificabilidad | — | Como Arquitecto, necesito estructurar un template Hexagonal aislando el Dominio (núcleo) de los Adaptadores (DB, APIs externas). Trade-off: Mayor complejidad inicial (AC) a cambio de alta Facilidad de Modificación y pago temprano de deuda t |
| SBA-9 | HA-35 | HA-35. Despliegue Multi-Zona (AZ) y Autoescalado (K8s/EKS) | Por hacer | Highest | — | — | Como SRE, necesito configurar clústeres elásticos en múltiples Zonas de Disponibilidad. Trade-off: Incrementa el costo de infraestructura, pero garantiza RTO <= 10 min y mitiga caídas físicas (Disponibilidad). |
| SBA-10 | HA-36 | HA-36. Implementar CQRS para Perfilamiento de Vida Hipotecario | Por hacer | Highest | — | — | Como Arquitecto, necesito separar Ingesta (Command) de Cotización (Query). Trade-off: Obliga a gestionar 'Consistencia Eventual', pero es la única táctica para garantizar respuestas en < 400ms ante cargas masivas de datos. |
| SBA-11 | HA-37 | HA-37. Implementar Patrón Circuit Breaker hacia Open Finance | Por hacer | High | — | — | Como Backend Dev, necesito un Circuit Breaker con timeout de 700ms al consultar datos bancarios. Trade-off: Si falla, debemos enmascarar (Fallback) usando caché, degradando la precisión del riesgo para mantener la venta (Disponibilidad sobr |
| SBA-12 | HA-38 | HA-38. Configurar Bus de Mensajes (Kafka/MSK) para Siniestros | Por hacer | High | — | — | Como Arquitecto, necesito un bus (Kafka) para ingestar eventos (clima, vuelos). Trade-off: Pérdida de transaccionalidad estricta (ACID) frente a Escalabilidad masiva y contrapresión. |
| SBA-13 | HA-39 | HA-39. Diseñar Consumidores Idempotentes para Pagos de Siniestros | Por hacer | High | — | — | Como Dev, necesito garantizar que el reprocesamiento de un mensaje (At-least-once) no duplique transferencias. Riesgo mitigado: Impacto financiero por fallos de red en pasarelas. |
| SBA-14 | HA-40 | HA-40. Construir Backends for Frontends (BFF) Aislados | Por hacer | High | — | — | Como Líder Técnico, necesito crear un BFF para la App Móvil (Biometría, Offline) y otro para Web. Trade-off: Aumenta carga de despliegue (piezas extra), pero evita monolito de APIs y protege clientes existentes (Evolvabilidad). |
| SBA-15 | HA-41 | HA-41. Estrategia de Sincronización Móvil (Modo Offline) | Por hacer | Medium | — | — | Como Mobile Dev, necesito cachear consultas (SQLite/Realm) y encolar reportes de siniestro sin red. Trade-off: Consistencia eventual en el dispositivo vs. Disponibilidad percibida por el cliente en zonas sin cobertura. |
| SBA-16 | HA-42 | HA-42. Implementar API Gateway con mTLS y Rate Limiting | Por hacer | Highest | — | — | Como CISO, necesito proteger la API embebida con certificados mutuos (Spoofing) y cuotas (Denial of Service). Trade-off: Suma milisegundos a la red, esencial para blindar infraestructura externa. |
| SBA-17 | HA-43 | HA-43. Motor de Consentimiento Auditable (Open Finance) | Por hacer | High | — | — | Como Oficial de Cumplimiento, requiero revocar el acceso a datos financieros en < 5 min. Táctica: Control de Acceso y Tokenización de PII. |

</div>

HA-35 a HA-43 no traen etiqueta de atributo/riesgo en el export del 19 ago 2026. Varias están marcadas `candidato-eliminar` en Jira (duplicados de HA-01–HA-33). HA-34 sí declara **Modificabilidad**.

### Tasks (SBA)

Spikes de experimento ligados a ASRs de latencia y resiliencia (PDF §6.1 y §6.2).

| Clave | Resumen | Estado | Prioridad | Experimento |
| --- | --- | --- | --- | --- |
| SBA-18 | Spike: Prueba de Carga Cotización (Autoescalado en < 60s) | Por hacer | Highest | Riesgo a validar: Falla en campaña masiva de socios. Experimento: Inyectar 50.000 req/min y monitorear spin-up de pods EKS. Métrica: p95 <= 250ms mantenido. |
| SBA-19 | Spike: Inyección de Latencia (Chaos) en Open Finance | Por hacer | Highest | Riesgo a validar: Fallo en cascada por proveedor lento. Experimento: Simular proxy con 1000ms de retardo. Expectativa: Circuit breaker abre a los 700ms y devuelve perfil degradado. |

---

## SA — Solventa · Trabajo Equipo Entregables

Épicos por semana de la EDT y tareas de evidencia del curso (actas, wiki, prototipos, videos). No modelan capacidades de negocio del PDF; sostienen la entrega semanal.

- [Épicos](#épicos-sa)
- [Tasks](#tasks-sa)

### Épicos (SA)

| Clave | Resumen | Estado | Sprint | Tareas hijas |
| --- | --- | --- | --- | --- |
| SA-1 | Semana 1 - Fundamentos y planeación inicial | Por hacer | — | 7 |
| SA-14 | Semana 2 - Visión y alcance | Por hacer | — | 21 |
| SA-37 | Semana 3 - Refinamiento de requisitos | Por hacer | — | 14 |
| SA-52 | Semana 4 - Arquitectura y diseño | Por hacer | — | 14 |
| SA-67 | Semana 5 - Diseño detallado | Por hacer | — | 12 |
| SA-80 | Semana 6 - Prototipos y experimentación | Por hacer | — | 8 |
| SA-89 | Semana 7 - Prototipos y experimentación | Por hacer | — | 9 |
| SA-99 | Semana 8 - Evaluación | Por hacer | — | 8 |

### Tasks (SA)

<div style="font-size: 90%">

| Clave | Resumen | Estado | Padre | Épico (semana) | Sprint | Responsable |
| --- | --- | --- | --- | --- | --- | --- |
| SA-3 | 1.2 Acta de constitución del proyecto | Listo | SA-1 | Semana 1 - Fundamentos y planeación inicial | SA Sprint 1 | — |
| SA-4 | 1.3 Board del proyecto | Listo | SA-1 | Semana 1 - Fundamentos y planeación inicial | SA Sprint 1 | — |
| SA-5 | 1.4 Entrega video con evidencias | Listo | SA-1 | Semana 1 - Fundamentos y planeación inicial | SA Sprint 1 | — |
| SA-10 | 1.1.1 Épicas del componente web | Listo | SA-1 | Semana 1 - Fundamentos y planeación inicial | SA Sprint 1 | — |
| SA-11 | 1.1.2 Historias de usuario del componente web | Listo | SA-1 | Semana 1 - Fundamentos y planeación inicial | SA Sprint 1 | — |
| SA-12 | 1.1.3 Épicas del componente móvil | Listo | SA-1 | Semana 1 - Fundamentos y planeación inicial | SA Sprint 1 | — |
| SA-13 | 1.1.4 Historias de usuario del componente móvil | Listo | SA-1 | Semana 1 - Fundamentos y planeación inicial | SA Sprint 1 | — |
| SA-15 | 2.1.1 EDT en formato árbol | Listo | SA-14 | Semana 2 - Visión y alcance | SA Sprint 2 | Mauricio Rodriguez |
| SA-16 | 2.1.2 EDT en formato tabular | Listo | SA-14 | Semana 2 - Visión y alcance | SA Sprint 2 | Mauricio Rodriguez |
| SA-17 | 2.2.1 Objetivos | Listo | SA-14 | Semana 2 - Visión y alcance | SA Sprint 2 | Martin Romero |
| SA-18 | 2.2.2 Restricciones de negocio | Listo | SA-14 | Semana 2 - Visión y alcance | SA Sprint 2 | Martin Romero |
| SA-19 | 2.2.3 Restricciones de tecnología | Listo | SA-14 | Semana 2 - Visión y alcance | SA Sprint 2 | Mauricio Rodriguez |
| SA-20 | 2.2.4 Requisitos de calidad | Listo | SA-14 | Semana 2 - Visión y alcance | SA Sprint 2 | Mauricio Rodriguez |
| SA-22 | 2.2.6 Backlog de arquitectura (historias de arquitectura) | Listo | SA-14 | Semana 2 - Visión y alcance | SA Sprint 2 | Juan Acevedo |
| SA-23 | 2.3.1 Componentes a probar | Listo | SA-14 | Semana 2 - Visión y alcance | SA Sprint 2 | Martin Romero |
| SA-24 | 2.3.2 Alcance de las pruebas | Listo | SA-14 | Semana 2 - Visión y alcance | SA Sprint 2 | Martin Romero |
| SA-25 | 2.3.3 Tipos de pruebas | Listo | SA-14 | Semana 2 - Visión y alcance | SA Sprint 2 | John Guerrero |
| SA-26 | 2.4.1 Problema de negocio a resolver | Listo | SA-14 | Semana 2 - Visión y alcance | SA Sprint 2 | John Guerrero |
| SA-27 | 2.4.2 Objetivos de los stakeholders | Listo | SA-14 | Semana 2 - Visión y alcance | SA Sprint 2 | John Guerrero |
| SA-28 | 2.4.3 Riesgos | Listo | SA-14 | Semana 2 - Visión y alcance | SA Sprint 2 | John Guerrero |
| SA-29 | 2.4.4 Restricciones de negocio y tecnología | Listo | SA-14 | Semana 2 - Visión y alcance | SA Sprint 2 | John Guerrero |
| SA-30 | 2.4.5 Esfuerzo estimado para construir la aplicación | Listo | SA-14 | Semana 2 - Visión y alcance | SA Sprint 2 | John Guerrero |
| SA-31 | 2.4.6 Modelo de contexto | Listo | SA-14 | Semana 2 - Visión y alcance | SA Sprint 2 | Juan Acevedo |
| SA-32 | 2.4.7 Modelo de dominio | Listo | SA-14 | Semana 2 - Visión y alcance | SA Sprint 2 | John Guerrero |
| SA-33 | 2.4.8 Modelo de componentes | Listo | SA-14 | Semana 2 - Visión y alcance | SA Sprint 2 | John Guerrero |
| SA-34 | 2.4.9 Modelo de despliegue | Listo | SA-14 | Semana 2 - Visión y alcance | SA Sprint 2 | Martin Romero |
| SA-35 | 2.5 Board del proyecto (actualización) | Listo | SA-14 | Semana 2 - Visión y alcance | SA Sprint 2 | Mauricio Rodriguez |
| SA-36 | 2.6 Entrega video con evidencias | Listo | SA-14 | Semana 2 - Visión y alcance | SA Sprint 2 | Martin Romero |
| SA-38 | 3.1.1 Escenarios de calidad por requisito (2 escenarios x requisito) | En revisión | SA-37 | Semana 3 - Refinamiento de requisitos | SA Sprint 3 | Mauricio Rodriguez |
| SA-39 | 3.2.1 Historias de usuario web y móvil | Por hacer | SA-37 | Semana 3 - Refinamiento de requisitos | SA Sprint 3 | Juan Acevedo |
| SA-40 | 3.2.2 Detalle de historias de arquitectura | Por hacer | SA-37 | Semana 3 - Refinamiento de requisitos | SA Sprint 3 | Martin Romero |
| SA-41 | 3.2.3 Priorización de historias de usuario | Por hacer | SA-37 | Semana 3 - Refinamiento de requisitos | SA Sprint 3 | Juan Acevedo |
| SA-42 | 3.2.4 Definición de capacidad del equipo (puntos de historia por semana) Revisar agilismo | Por hacer | SA-37 | Semana 3 - Refinamiento de requisitos | SA Sprint 3 | — |
| SA-43 | 3.3.1 Componentes a probar (actualizar) | Por hacer | SA-37 | Semana 3 - Refinamiento de requisitos | SA Sprint 3 | — |
| SA-44 | 3.3.2 Alcance de las pruebas  (actualizar) | Por hacer | SA-37 | Semana 3 - Refinamiento de requisitos | SA Sprint 3 | — |
| SA-45 | 3.3.3 Tipos de pruebas  (actualizar) | Por hacer | SA-37 | Semana 3 - Refinamiento de requisitos | SA Sprint 3 | — |
| SA-46 | 3.4.1 Framework para pruebas | En revisión | SA-37 | Semana 3 - Refinamiento de requisitos | SA Sprint 3 | Mauricio Rodriguez |
| SA-47 | 3.4.2 Framework para componente web | Por hacer | SA-37 | Semana 3 - Refinamiento de requisitos | SA Sprint 3 | John Guerrero |
| SA-48 | 3.4.3 Framework para componente móvil | Por hacer | SA-37 | Semana 3 - Refinamiento de requisitos | SA Sprint 3 | John Guerrero |
| SA-49 | 3.4.4 Ambiente cloud para backend | Por hacer | SA-37 | Semana 3 - Refinamiento de requisitos | SA Sprint 3 | Martin Romero |
| SA-50 | 3.5 Plan de trabajo y tablero | En curso | SA-37 | Semana 3 - Refinamiento de requisitos | SA Sprint 3 | Mauricio Rodriguez |
| SA-51 | 3.6 Entrega video con evidencias | Por hacer | SA-37 | Semana 3 - Refinamiento de requisitos | SA Sprint 3 | — |
| SA-53 | 4.1.1 Vista funcional - Modelo de contexto | Por hacer | SA-52 | Semana 4 - Arquitectura y diseño | SA Sprint 4 | — |
| SA-54 | 4.1.2 Vista funcional - Modelo de componentes | Por hacer | SA-52 | Semana 4 - Arquitectura y diseño | SA Sprint 4 | — |
| SA-55 | 4.1.3 Vista de Información - Modelo de datos | Por hacer | SA-52 | Semana 4 - Arquitectura y diseño | SA Sprint 4 | — |
| SA-56 | 4.1.4 Vista de despliegue - Modelo de despliegue | Por hacer | SA-52 | Semana 4 - Arquitectura y diseño | SA Sprint 4 | — |
| SA-57 | 4.2.1 Patrones de diseño detallado | Por hacer | SA-52 | Semana 4 - Arquitectura y diseño | SA Sprint 4 | — |
| SA-58 | 4.2.2 Relación de patrones con los ASR(s) | Por hacer | SA-52 | Semana 4 - Arquitectura y diseño | SA Sprint 4 | — |
| SA-59 | 4.3.1 Propósito | Por hacer | SA-52 | Semana 4 - Arquitectura y diseño | SA Sprint 4 | — |
| SA-60 | 4.3.2 Respuesta esperada | Por hacer | SA-52 | Semana 4 - Arquitectura y diseño | SA Sprint 4 | — |
| SA-61 | 4.3.3 Tecnologías asociadas | Por hacer | SA-52 | Semana 4 - Arquitectura y diseño | SA Sprint 4 | — |
| SA-62 | 4.3.4 Interpretación de los resultados | Por hacer | SA-52 | Semana 4 - Arquitectura y diseño | SA Sprint 4 | — |
| SA-63 | 4.3.5 Esfuerzo asociado | Por hacer | SA-52 | Semana 4 - Arquitectura y diseño | SA Sprint 4 | — |
| SA-64 | 4.4 Refinamiento estrategia de pruebas | Por hacer | SA-52 | Semana 4 - Arquitectura y diseño | SA Sprint 4 | — |
| SA-65 | 4.5 Plan de trabajo y tablero | Por hacer | SA-52 | Semana 4 - Arquitectura y diseño | SA Sprint 4 | — |
| SA-66 | 4.6 Entrega video con evidencias | Por hacer | SA-52 | Semana 4 - Arquitectura y diseño | SA Sprint 4 | — |
| SA-68 | 5.1.1 Vista funcional - Modelo de componentes, flujo de control y conectores con responsabilidades definidas | Por hacer | SA-67 | Semana 5 - Diseño detallado | SA Sprint 5 | — |
| SA-69 | 5.1.2 Vista de Información - Modelo de datos, flujos de control, estructuras de datos y estrategia de replicación | Por hacer | SA-67 | Semana 5 - Diseño detallado | SA Sprint 5 | — |
| SA-70 | 5.1.3 Vista de despliegue - Modelo de despliegue y asignación de componentes y conectores a nodos de ejecución | Por hacer | SA-67 | Semana 5 - Diseño detallado | SA Sprint 5 | — |
| SA-71 | 5.1.4 Patrones de diseño detallados | Por hacer | SA-67 | Semana 5 - Diseño detallado | SA Sprint 5 | — |
| SA-72 | 5.2.1 Propósito | Por hacer | SA-67 | Semana 5 - Diseño detallado | SA Sprint 5 | — |
| SA-73 | 5.2.2 Respuesta esperada | Por hacer | SA-67 | Semana 5 - Diseño detallado | SA Sprint 5 | — |
| SA-74 | 5.2.3 Tecnologías asociadas | Por hacer | SA-67 | Semana 5 - Diseño detallado | SA Sprint 5 | — |
| SA-75 | 5.2.4 Interpretación de los resultados | Por hacer | SA-67 | Semana 5 - Diseño detallado | SA Sprint 5 | — |
| SA-76 | 5.2.5 Esfuerzo asociado | Por hacer | SA-67 | Semana 5 - Diseño detallado | SA Sprint 5 | — |
| SA-77 | 5.3 Refinamiento estrategia de pruebas | Por hacer | SA-67 | Semana 5 - Diseño detallado | SA Sprint 5 | — |
| SA-78 | 5.4 Plan de trabajo y tablero | Por hacer | SA-67 | Semana 5 - Diseño detallado | SA Sprint 5 | — |
| SA-79 | 5.5 Entrega video con evidencias | Por hacer | SA-67 | Semana 5 - Diseño detallado | SA Sprint 5 | — |
| SA-81 | 6.1.1 Avance en la ejecución de los experimentos que se realizaron para la validación de los ASR | Por hacer | SA-80 | Semana 6 - Prototipos y experimentación | SA Sprint 6 | — |
| SA-82 | 6.1.2 Avance del análisis de resultados y justificación de las decisiones de diseño frente a los ASR | Por hacer | SA-80 | Semana 6 - Prototipos y experimentación | SA Sprint 6 | — |
| SA-83 | 6.2.1 Avance prototipo Web con navegación a la funcionalidad definida | Por hacer | SA-80 | Semana 6 - Prototipos y experimentación | SA Sprint 6 | — |
| SA-84 | 6.2.2 Avance prototipo móvil con navegación a la funcionalidad definida | Por hacer | SA-80 | Semana 6 - Prototipos y experimentación | SA Sprint 6 | — |
| SA-85 | 6.2.3 Implementación de condiciones de usabilidad | Por hacer | SA-80 | Semana 6 - Prototipos y experimentación | SA Sprint 6 | — |
| SA-86 | 6.3.1 Ajustes basados en los resultados de los experimentos | Por hacer | SA-80 | Semana 6 - Prototipos y experimentación | SA Sprint 6 | — |
| SA-87 | 6.4 Plan de trabajo y tablero | Por hacer | SA-80 | Semana 6 - Prototipos y experimentación | SA Sprint 6 | — |
| SA-88 | 6.5 Entrega video con evidencias | Por hacer | SA-80 | Semana 6 - Prototipos y experimentación | SA Sprint 6 | — |
| SA-90 | 7.1.1 Prototipo Web con navegación a la funcionalidad definida y condiciones de usabilidad | Por hacer | SA-89 | Semana 7 - Prototipos y experimentación | SA Sprint 7 | — |
| SA-91 | 7.1.2 Prototipo móvil con navegación a la funcionalidad definida y condiciones de usabilidad | Por hacer | SA-89 | Semana 7 - Prototipos y experimentación | SA Sprint 7 | — |
| SA-92 | 7.2.1 Evidencias de experimentación | Por hacer | SA-89 | Semana 7 - Prototipos y experimentación | SA Sprint 7 | — |
| SA-93 | 7.2.2 Análisis de resultados indicando si se cumplieron o no las hipótesis de diseño | Por hacer | SA-89 | Semana 7 - Prototipos y experimentación | SA Sprint 7 | — |
| SA-94 | 7.3.1 Ajustes basados en los resultados de los experimentos | Por hacer | SA-89 | Semana 7 - Prototipos y experimentación | SA Sprint 7 | — |
| SA-95 | 7.4.1 Versión inicial del plan de trabajo para los sprints 1, 2 y 3 de Proyecto Final 2 | Por hacer | SA-89 | Semana 7 - Prototipos y experimentación | SA Sprint 7 | — |
| SA-96 | 7.4.2 Versión inicial del detalle de historias de usuario (funcional y arquitectura) refinadas para el Sprint 1 del Proyecto II | Por hacer | SA-89 | Semana 7 - Prototipos y experimentación | SA Sprint 7 | — |
| SA-97 | 7.5 Plan de trabajo y tablero | Por hacer | SA-89 | Semana 7 - Prototipos y experimentación | SA Sprint 7 | — |
| SA-98 | 7.6 Entrega video con evidencias | Por hacer | SA-89 | Semana 7 - Prototipos y experimentación | SA Sprint 7 | — |
| SA-100 | 8.1 Documento final de arquitectura | Por hacer | SA-99 | Semana 8 - Evaluación | SA Sprint 8 | — |
| SA-101 | 8.2.1 Historias de usuario detalladas del Sprint 1 del Proyecto Final 2 | Por hacer | SA-99 | Semana 8 - Evaluación | SA Sprint 8 | — |
| SA-102 | 8.3.1 Prototipo web/móvil final | Por hacer | SA-99 | Semana 8 - Evaluación | SA Sprint 8 | — |
| SA-103 | 8.3.2 Documentación técnica | Por hacer | SA-99 | Semana 8 - Evaluación | SA Sprint 8 | — |
| SA-104 | 8.3.3 Guía de usuarios | Por hacer | SA-99 | Semana 8 - Evaluación | SA Sprint 8 | — |
| SA-105 | 8.4 Lecciones aprendidas | Por hacer | SA-99 | Semana 8 - Evaluación | SA Sprint 8 | — |
| SA-106 | 8.5 Plan de trabajo y tablero cerrados | Por hacer | SA-99 | Semana 8 - Evaluación | SA Sprint 8 | — |
| SA-107 | 8.6 Entrega video con evidencias | Por hacer | SA-99 | Semana 8 - Evaluación | SA Sprint 8 | — |

</div>

---

## Fuentes

| Fuente | Uso en esta página |
| --- | --- |
| [`files/Jira_19-ago-26.csv`](files/Jira_19-ago-26.csv) | Claves, tipos, estados, padres, prioridades, escenarios SBA y tareas SA |
| [`files/SOLV_description_update.csv`](files/SOLV_description_update.csv) | Descripción MISO de épicos, features e historias SOLV |
| [`files/MISW4501-202614-Proyecto.pdf`](files/MISW4501-202614-Proyecto.pdf) | Recorridos §5.1, canales §5.2, capacidades §2.3, ASRs §6 |

