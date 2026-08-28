# 🏗️ Visión de arquitectura

## Problema de negocio a resolver

| Problema a resolver |
| --- |
| Solventa es una aseguradora digital (insurtech) fundada en 2026, concebida desde cero (arquitectura greenfield y nativa en la nube) y construida sobre el ecosistema de Finanzas Abiertas (Open Finance) y Datos Abiertos (Open Data). A diferencia de las empresas tradicionales, no cuenta con sistemas heredados y su modelo de negocio funciona simultáneamente como una aseguradora de nicho y como una plataforma de distribución de seguros embebidos orientada a APIs (API-first)<br/><br/>El mercado de seguros en América Latina ha sufrido históricamente de una baja penetración, procesos manuales, tiempos de emisión que toman días y una experiencia de reclamo de siniestros que destruye la confianza del cliente.<br/><br/>Solventa busca resolver este problema eliminando la fricción y la demora en todo el ciclo de vida del seguro. Su objetivo es cotizar, suscribir, emitir pólizas y pagar siniestros de bajo monto de forma casi instantánea. En lugar de esperar a que el cliente busque un seguro, Solventa resuelve el problema de la distribución al "embeber" o integrar el seguro en el punto y momento exacto de la necesidad del cliente, por ejemplo, al comprar un tiquete, alquilar un carro o solicitar un crédito hipotecario. Además, soluciona el problema de los precios estandarizados y costosos al perfilar al cliente en tiempo real usando datos financieros y públicos para ofrecer tarifas altamente personalizadas y justas.|

## Objetivos de los stakeholders

| Objetivos de los Stakeholders |
| --- |
| • Alcanzar 5 millones de pólizas activas en 36 meses, con cotización, suscripción y emisión casi instantáneas sobre Open Finance y Open Data.<br/>• Integrar 30+ socios de distribución (bancos, aerolíneas, e-commerce, fintech y retail) mediante seguro embebido vía API.<br/>• Automatizar el pago de siniestros de bajo monto y paramétricos, reduciendo tiempos de atención y mejorando la experiencia 24/7 del cliente.<br/>• Posicionarse como la aseguradora digital de referencia en Finanzas Abiertas en Colombia, con expansión a México, Chile y Perú. |

## Riesgos

| Riesgos identificados |
| --- |
| • Pérdida de clientes a manos de la competencia si la cotización/emisión no es casi instantánea.<br/>• Degradación o caída de Open Finance / Open Data que impida cotizar y perfilar dentro del presupuesto de latencia.<br/>• Incumplimiento de habeas data o de estándares de Finanzas Abiertas (consentimiento, auditoría, Superfinanciera).<br/>• Indisponibilidad en venta o pago de siniestros que erosione la confianza 24/7 del cliente.<br/>• Incapacidad de absorber picos (campañas 100×, originación hipotecaria, eventos paramétricos) sin degradar el servicio.<br/>• Retraso en el alta de socios embebidos o en nuevos ramos/países por acoplamiento de la arquitectura. |

## Restricciones de negocio y tecnología

| Restricciones de Negocio | Restricciones de Tecnología |
| --- | --- |
| • Solventa nace en 2026 como greenfield: no hay sistemas heredados y el diseño parte desde cero.<br/>• El equipo es reducido y debe poder crecer con el negocio; la complejidad organizacional aumenta con la escala.<br/>• Gran parte del valor de negocio depende de integraciones externas (Open Finance, Open Data, KYC, pagos, socios) fuera del control de Solventa.<br/>• Debe operar bajo Ley 1581 (habeas data), Decreto 1297 de 2022 y Circular Externa 004 de 2024 de la Superfinanciera; la regulación de Finanzas Abiertas sigue madurando.<br/>• El producto debe entregarse con cliente web y cliente móvil, y habilitar distribución embebida vía API a 30+ socios. | • Infraestructura nube primero: elástica, multi-zona y con posibilidad multi-región.<br/>• La arquitectura debe asumir fallos y latencia de terceros (timeouts, reintentos, circuit breakers, caché y degradación elegante).<br/>• Seguridad y privacidad by design: cifrado, tokenización de PII, consentimiento auditable y PCI-DSS en pagos.<br/>• Clientes web y móvil con propósitos distintos; el móvil exige capacidades nativas (cámara, biometría, push, geo y modo offline).<br/>• El estilo arquitectónico no está prescrito, pero debe sostener latencia, escalabilidad, disponibilidad, seguridad, facilidad de modificación e integración. |

## Esfuerzo Estimado (Horas / Hombre) — Ciclo total: 4 meses, una fase por mes

| Duración | Fase | Actividades | Responsables | Horas -Hombre | Total Horas - Equipo |
| --- | --- | --- | --- | --- | --- |
| 1 mes | Análisis | • Identificación del problema y objetivos<br/>• Revisión de requisitos funcionales y no funcionales<br/>• Identificación de puntos de integración<br/>• Identificación de restricciones<br/>• Evaluación de riesgos | Equipo de arquitectura y desarrollo | 60 | 240 (4 arquitectos) |
| 1 mes | Diseño de arquitectura | • Modelado de sistema (vistas contexto, dominio, despliegue, componentes)<br/>• Definición de backlog de arquitectura<br/>• Definición de microservicios<br/>• Especificación de APIs<br/>• Plan de seguridad<br/>• Hipótesis de diseño y experimentación | Equipo de arquitectura (4 personas) | 60 | 240 (4 arquitectos) |
| 1 mes | Construcción de la solución | • Desarrollo del backend (Python)<br/>• Implementación de integraciones (Open Finance, Open Data, pagos, KYC)<br/>• Desarrollo de app móvil<br/>• Pruebas de integración<br/>• Pruebas de carga | Equipo de desarrollo / DevOps (4 personas) | 60 | 240 (2 dev backend, 1 dev frontend web, 1 dev móvil híbrido) |
| 1 mes | Pruebas | • Pruebas E2E<br/>• Pruebas de aceptación<br/>• Validación de normativa regulatoria (Superfinanciera, habeas data)<br/>• Pruebas de seguridad | Q/A Testing (4 personas) | 60 | 240 (4 testers) |
| **Total (4 meses)** | | | | **240** | **960** |

## Modelo de contexto

| | |
|---|---|
| **Proyecto** | Solventa — Aseguradora digital |
| **ID** | VC-001 |
| **Elaboración** | Juan Acevedo, John Guerrero, Mauricio Rodriguez, Martin Romero |
| **Versión** | 1.0 |
| **Vista** | Contexto |
| **Modelo** | Contexto |

**Convención**

| | |
|---|---|
| 🟩 Sistema a diseñar | Solventa |
| 🟨 Canal | Cliente web, cliente móvil, API embebida |
| 🟦 Sistema externo | Open Finance, Open Data, KYC, pagos, firma, IoT, reaseguro, estándares |
| 👤 Actor | Un nodo por rol × canal (evita cruces) |

**Actores por canal**

| Canal | Actores | Uso principal |
|---|---|---|
| Cliente web | Asesor / Operaciones, Socio, Peritos, Cliente (escritorio) | Gestión completa y back-office |
| Cliente móvil | Cliente asegurado | Autoservicio: siniestro con evidencia, push, biometría, geo |
| API embebida | Socio de distribución | Cotización / emisión en canal del tercero |

> GitHub Wiki no renderiza PlantUML nativo. El diagrama se publica como SVG generado desde la fuente PlantUML.

![Modelo de contexto — Solventa](images/modelo-contexto.png)

<details>
<summary>Fuente PlantUML (para editar / regenerar)</summary>

```plantuml
@startuml Modelo_contexto_Solventa
skinparam shadowing false
skinparam packageStyle rectangle
skinparam componentStyle rectangle
skinparam defaultTextAlignment center
skinparam linetype polyline
skinparam nodesep 130
skinparam ranksep 120

<style>
root {
  Margin 48
  Padding 46
}
element {
  Margin 46
  Padding 48
}
actor {
  Margin 46
  Padding 44
}
rectangle {
  Margin 50
  Padding 52
}
component {
  Margin 46
  Padding 48
}
arrow {
  Padding 80
  FontSize 10
  Margin 80
  LineThickness 1
}
</style>

skinparam actor {
  BackgroundColor White
  BorderColor #424242
}
skinparam rectangle {
  BackgroundColor #D4F7D4
  BorderColor #2E7D32
}
skinparam component<<channel>> {
  BackgroundColor #FFF8E1
  BorderColor #F9A825
  FontColor #7D6608
}
skinparam component<<external>> {
  BackgroundColor #C0E8FF
  BorderColor #1565C0
  FontColor #0D47A1
}

title Modelo de contexto — Solventa

' --- Actores ---
actor "Asesor / Operaciones" as Asesor
actor "Peritos / talleres" as Perito
actor "Cliente asegurado\n(escritorio)" as ClienteWeb
actor "Socio de distribución\n(back-office)" as SocioWeb
actor "Cliente asegurado\n(movilidad)" as ClienteMov
actor "Socio de distribución\n(embebido)" as SocioAPI
actor "Superfinanciera" as Regulador
actor "Autoridad de datos" as ProteccionDatos

' --- Sistema bajo diseño ---
rectangle "Solventa\nAseguradora digital" as Solventa {
  component "Cliente web" as Web <<channel>>
  component "Cliente móvil" as Movil <<channel>>
  component "API embebida" as API <<channel>>
}

' --- Sistemas externos ---
component "Open Finance" as OpenFinance <<external>>
component "Open Data" as OpenData <<external>>
component "KYC / AML" as KYC <<external>>
component "Pasarelas de pago" as Pagos <<external>>
component "Firma / notificación" as Firma <<external>>
component "Telemetría / IoT" as IoT <<external>>
component "Reaseguradoras" as Reaseguro <<external>>
component "Estándares sector\n(p. ej. ACORD)" as ACORD <<external>>

' --- Actores → canales / sistema ---
Asesor --> Web : Venta asistida /\nback-office
Perito --> Web : Evaluación de\nsiniestros
ClienteWeb --> Web : Compra y gestión\nde pólizas
SocioWeb --> Web : Tableros y\nadministración
ClienteMov --> Movil : Siniestro, push,\nbiometría, geo
SocioAPI --> API : Cotización /\nemisión
Regulador --> Solventa : Reportes /\nsolvencia
ProteccionDatos --> Solventa : Habeas data /\nconsentimiento

' --- Sistema → integraciones ---
Solventa --> OpenFinance : «flow»\nDatos financieros consentidos
Solventa --> OpenData : «flow»\nEnriquecimiento de riesgo
Solventa --> KYC : «flow»\nVerificación / onboarding
Solventa --> Pagos : «flow»\nPrimas / indemnizaciones
Solventa --> Firma : «flow»\nEmisión legal y avisos
Solventa --> IoT : «flow»\nEventos paramétricos
Solventa --> Reaseguro : «flow»\nCesión de riesgo
Solventa --> ACORD : «flow»\nIntercambio estandarizado

@enduml
```

</details>

## Modelo de dominio

| | |
|---|---|
| **Proyecto** | Solventa — Aseguradora digital |
| **ID** | VC-002 |
| **Elaboración** | Juan Acevedo, John Guerrero, Mauricio Rodriguez, Martin Romero |
| **Versión** | 1.0 |
| **Vista** | Información / Dominio |
| **Modelo** | Dominio (diagrama de clases) |

**Convención**

| | |
|---|---|
| Rectángulo (clase) | Entidad del dominio de negocio |
| `+` atributo | Campo público / dato de negocio relevante |
| `-->` | Asociación dirigida entre entidades |
| `"1"`, `"0..*"`, `"1..*"` | Cardinalidad de la relación |
| Etiqueta en arista | Rol o verbo de la relación (p. ej. otorga, genera) |

**Formato del diagrama**

| | |
|---|---|
| Lenguaje | Mermaid `classDiagram` |
| Orientación | Left-to-right (`direction LR`) |
| Alcance | Entidades y relaciones del caso Solventa (cotización → póliza → siniestro / pago) |

### Propuesta de dominio (caso Solventa)

```mermaid
classDiagram
direction LR

class Cliente {
  +UUID clienteId
  +String tipoDocumento
  +String numeroDocumento
  +String nombreCompleto
  +String email
  +String telefono
}

class ConsentimientoDatos {
  +UUID consentimientoId
  +String fuente
  +DateTime otorgadoEn
  +DateTime revocadoEn
  +String estado
}

class PerfilRiesgo {
  +UUID perfilId
  +Float score
  +String segmento
  +DateTime calculadoEn
  +String explicacion
}

class SocioDistribucion {
  +UUID socioId
  +String nombre
  +String canal
  +String estado
}

class SolicitudCotizacion {
  +UUID solicitudId
  +DateTime creadaEn
  +String producto
  +String canal
  +String estado
}

class OfertaSeguro {
  +UUID ofertaId
  +Decimal prima
  +String moneda
  +DateTime venceEn
  +String coberturas
}

class Suscripcion {
  +UUID suscripcionId
  +DateTime evaluadaEn
  +String decision
  +String motivo
}

class Poliza {
  +UUID polizaId
  +String numero
  +Date inicioVigencia
  +Date finVigencia
  +String estado
}

class Cobertura {
  +UUID coberturaId
  +String nombre
  +Decimal sumaAsegurada
  +Decimal deducible
}

class Prima {
  +UUID primaId
  +Decimal valor
  +String periodicidad
  +Date proximoCobro
}

class Reclamacion {
  +UUID reclamacionId
  +DateTime reportadaEn
  +String tipo
  +String estado
  +Decimal montoReclamado
}

class EvidenciaSiniestro {
  +UUID evidenciaId
  +String tipoArchivo
  +String url
  +DateTime capturadaEn
}

class EvaluacionSiniestro {
  +UUID evaluacionId
  +DateTime evaluadaEn
  +String resultado
  +String observaciones
}

class Pago {
  +UUID pagoId
  +DateTime fecha
  +Decimal monto
  +String concepto
  +String estado
}

class MedioPago {
  +UUID medioPagoId
  +String tipo
  +String tokenReferencia
}

Cliente "1" --> "0..*" ConsentimientoDatos : otorga
Cliente "1" --> "0..*" SolicitudCotizacion : solicita
Cliente "1" --> "0..*" Poliza : titular
Cliente "1" --> "0..*" Reclamacion : reporta
Cliente "1" --> "0..*" MedioPago : registra

ConsentimientoDatos "1" --> "0..*" PerfilRiesgo : habilitaDatos
SolicitudCotizacion "1" --> "1" OfertaSeguro : genera
SolicitudCotizacion "1" --> "1" Suscripcion : evalua
SolicitudCotizacion "0..*" --> "0..1" SocioDistribucion : originadaPor
PerfilRiesgo "1" --> "0..*" Suscripcion : insumo

OfertaSeguro "1" --> "0..1" Poliza : emitidaComo
Poliza "1" --> "1..*" Cobertura : incluye
Poliza "1" --> "1..*" Prima : define

Reclamacion "1" --> "0..*" EvidenciaSiniestro : adjunta
Reclamacion "1" --> "0..1" EvaluacionSiniestro : seEvaluaCon
Reclamacion "0..*" --> "0..1" Poliza : sobre

Prima "1" --> "0..*" Pago : recaudo
Reclamacion "1" --> "0..*" Pago : indemnizacion
Pago "0..*" --> "0..1" MedioPago : utiliza
```

## Modelo de componentes

| | |
| --- | --- |
| **Proyecto** | Solventa — Aseguradora digital |
| **ID** | VC-003 |
| **Elaboración** | Juan Acevedo, John Guerrero, Mauricio Rodriguez, Martin Romero |
| **Versión** | 1.0 |
| **Vista** | Funcional |
| **Modelo** | Componentes |

![Modelo componentes - Vista funcional](images/uml-1-estructura_2.png)

## Arquitectura del cliente móvil (Android)

| | |
| --- | --- |
| **Proyecto** | Solventa — Aseguradora digital |
| **ID** | VC-005 |
| **Elaboración** | Juan Acevedo, John Guerrero, Mauricio Rodriguez, Martin Romero |
| **Versión** | 1.0 |
| **Vista** | Desarrollo / capas |
| **Modelo** | Capas del cliente Android (Clean Architecture + MVVM + Repository) |

Diagrama de **capas en tiempo de ejecución** de la app Android (Kotlin / Jetpack). No describe el sistema Solventa completo: cubre el canal móvil (billetera de pólizas, siniestro con evidencia, pagos y renovación) y cómo el cliente se conecta al **Mobile BFF** y a **Room** en modo offline-first.

**Capas (izquierda → derecha)**

| Capa | Responsabilidad |
| --- | --- |
| Presentation (Jetpack + MVVM) | Fragments / Activity observan ViewModels (`StateFlow` / `LiveData`). El ViewModel no habla con red ni con Room. |
| Domain | Casos de uso (`ObtenerPolizas`, `ReportarSiniestro`, …) y contratos de repositorio. Sin APIs de Android. |
| Data (Repository) | `*RepositoryImpl` orquesta remoto vs local: Retrofit → Mobile BFF, DAOs → Room (SQLite). |

![Arquitectura Android Solventa — capas (Clean + MVVM + Repository)](<images/Solventa — Arquitectura Android (Clean + MVVM + Repository) - Arquitectura runtime.png>)

**Patrones**

| Patrón | Dónde se ve | Para qué |
| --- | --- | --- |
| Clean Architecture | Tres columnas Presentation / Domain / Data; el dominio no depende de Android | Invertir dependencias: los casos de uso hablan contratos, no Retrofit ni Room |
| MVVM | Fragments observan ViewModels (`StateFlow` / `LiveData`) | Separar estado de UI de la vista; sobrevivir rotación y recomposición |
| Repository | `*RepositoryImpl` entre use cases y fuentes | Una sola puerta de datos; el ViewModel no elige BFF vs SQLite |
| BFF | Retrofit → Mobile BFF, no al núcleo de dominio | Aislar el contrato móvil (offline, evidencia) sin romper web ni socios (EC-INT-04) |
| Offline-first | Room + WorkManager; lectura local cuando no hay red | Billetera y evidencia sin perder el recorrido si cae la red |

## Identidad y autenticación (`ms-identidad`)

| | |
| --- | --- |
| **Proyecto** | Solventa — Aseguradora digital |
| **ID** | VC-006 |
| **Elaboración** | Juan Acevedo, John Guerrero, Mauricio Rodriguez, Martin Romero |
| **Versión** | 1.0 |
| **Vista** | Funcional / despliegue (zoom) |
| **Modelo** | Componentes y despliegue de `ms-identidad` (JWT, sin KYC) |

Zoom de **Identidad y consentimiento** (VC-003) acotado a **autenticación y registro de usuarios**. No incluye el adaptador KYC: login, refresh y validación JWT no invocan AML (KYC queda en onboarding / suscripción). El JWT se **emite** aquí y se **valida** en el BFF (SOLV-39 / SOLV-42).

![ms-identidad — componentes UML](<images/Solventa — ms-identidad (componentes y despliegue) - Componentes UML.png>)

![ms-identidad — despliegue UML](<images/Solventa — ms-identidad (componentes y despliegue) - Despliegue UML.png>)

**Patrones**

| Patrón | Dónde se ve | Para qué |
| --- | --- | --- |
| Microservicio + base por servicio | `ms-identidad` y **Identity DB** propios | Escalar y cambiar identidad sin acoplar pólizas o siniestros |
| BFF | BFF Web y BFF Móvil consumen `IAuth` / `IIdentidad` | Validar JWT en el borde del canal; un cambio de app no redespliega el emisor |
| Interfaces provided/required (lollipop) | `IAuth` / `IIdentidad`, `IToken`, `IUserStore` | Contratos estables; el BFF no conoce Persistence ni Postgres |
| RBAC + JWT | JWT Issuer, RBAC; validación en BFF | Autenticación (quién) y autorización (qué puede hacer en web vs móvil) |
| Contenedor (Docker) | Nodo-Identidad: `solventa-identidad:latest` + `postgres:16` | Empaquetar FastAPI/uvicorn y la BD de identidad de forma reproducible |

## Modelo de despliegue

| | |
| --- | --- |
| **Proyecto** | Solventa — Aseguradora digital |
| **ID** | VC-004 |
| **Elaboración** | Juan Acevedo, John Guerrero, Mauricio Rodriguez, Martin Romero |
| **Versión** | 1.0 |
| **Vista** | Funcional |
| **Modelo** | Despliegue |

![Modelo de despliegue - Vista componentes](images/aws-despliegue-solventa_6.png)

## Tecnologías a utilizar para el desarrollo y operación del producto

El caso exige **dos clientes con propósito distinto** sobre el **mismo núcleo de negocio**. La web cubre la gestión completa; el móvil cubre un subconjunto de esos recorridos y añade capacidades del dispositivo. Python concentra cotización, suscripción, emisión, pólizas, siniestros, pagos y perfilamiento, y las expone a web, móvil y API embebida.

| Capa | Tecnología | Funcionalidad core (compartida) | Particular del canal |
| --- | --- | --- | --- |
| Backend y nube | Python | Recorridos de extremo a extremo: cotización, suscripción y emisión, siniestro asistido, siniestro paramétrico, perfilamiento (p. ej. vida hipotecario) y ciclo de vida de la póliza. Una sola API de dominio para web, móvil y socios embebidos. | Operación nube primero (elástica, multi-zona) e integraciones (Open Finance, Open Data, KYC, pagos, IoT, reaseguro). |
| Frontend web | AngularJS | Los mismos recorridos de cliente: consultar póliza y siniestro, aceptar oferta, gestionar renovación/cambio/cancelación, y operación asistida sobre ese núcleo. | Cobertura funcional **total**: venta asistida, back-office de socios, peritos, tableros y administración. |
| Aplicación móvil | Android / Kotlin | **Subconjunto** del núcleo orientado a tareas rápidas: billetera de pólizas, aviso y seguimiento de siniestro, estado de pago paramétrico, vencimiento y renovación. | Capacidades nativas **sin equivalente pleno en web**: cámara y evidencia geoetiquetada, biometría, push, geolocalización/asistencia en sitio, modo offline y escaneo de documentos. |



