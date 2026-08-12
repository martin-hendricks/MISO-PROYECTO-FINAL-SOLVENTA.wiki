# 🏗️ Visión de arquitectura

## Problema de negocio a resolver

| Problema a resolver |
| --- |
| Solventa es una aseguradora digital (insurtech) que nace en 2026 sin sistemas heredados: una “fintech de seguros” concebida desde cero sobre la nube y sobre el ecosistema de Finanzas Abiertas (Open Finance) y Datos Abiertos (Open Data), con sede en Bogotá y expansión planeada a México, Chile y Perú.<br/><br/>Solventa desea construir una plataforma integral (web, móvil y API) que le permita cotizar, suscribir, emitir y pagar siniestros de forma casi instantánea, embebiendo seguros en el punto de necesidad del cliente e integrándose de manera confiable y segura con Open Finance, Open Data y socios de distribución. |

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

## Esfuerzo estimado para construir la aplicación

| Esfuerzo Estimado<br/>(Horas / Hombre) |
| --- |
| • 8 semanas de planeación / arquitectura (4 personas full stack + arquitectos, ~15 h/sem) -> 480 h/Hombre<br/>• 8 semanas de implementación del MVP con las funcionalidades prioritarias (4 personas full stack + arquitectos, ~15 h/sem) -> 480 h/Hombre<br/>• Total del ciclo (16 semanas) -> 960 h/Hombre |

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

### Actores, canales y plataforma

```mermaid
%%{init: {"flowchart": {"htmlLabels": true, "curve": "linear", "nodeSpacing": 35, "rankSpacing": 55}}}%%
flowchart TB
    %% Un actor por arista → sin abanicos que se cruzan
    Asesor(["Asesor / Operaciones"])
    Perito(["Peritos / talleres"])
    ClienteWeb(["Cliente asegurado<br/>escritorio"])
    SocioWeb(["Socio de distribución<br/>back-office"])
    ClienteMov(["Cliente asegurado<br/>movilidad"])
    SocioAPI(["Socio de distribución<br/>embebido"])
    Regulador(["Superfinanciera"])
    ProteccionDatos(["Autoridad de datos"])

    Web["Cliente web"]
    Movil["Cliente móvil"]
    API["API embebida"]
    Solventa["Solventa<br/>Aseguradora digital"]

    %% Columna web
    Asesor -->|Venta asistida / back-office| Web
    Perito -->|Evaluación de siniestros| Web
    ClienteWeb -->|Compra y gestión de pólizas| Web
    SocioWeb -->|Tableros y administración| Web

    %% Columna móvil
    ClienteMov -->|Siniestro, push, biometría, geo| Movil

    %% Columna API
    SocioAPI -->|Cotización / emisión| API

    %% Canales → plataforma
    Web --> Solventa
    Movil --> Solventa
    API --> Solventa

    %% Autoridades → plataforma
    Regulador -->|Reportes / solvencia| Solventa
    ProteccionDatos -->|Habeas data / consentimiento| Solventa

    classDef system fill:#D4F7D4,stroke:#2E7D32,color:#1B5E20,stroke-width:1.5px
    classDef channel fill:#FFF8E1,stroke:#F9A825,color:#7D6608,stroke-width:1.5px
    classDef actor fill:#FFFFFF,stroke:#424242,color:#212121,stroke-width:1.5px

    class Solventa system
    class Web,Movil,API channel
    class Asesor,Perito,ClienteWeb,SocioWeb,ClienteMov,SocioAPI,Regulador,ProteccionDatos actor
```

### Integraciones externas

```mermaid
%%{init: {"flowchart": {"htmlLabels": true, "curve": "linear", "nodeSpacing": 30, "rankSpacing": 60}}}%%
flowchart LR
    Solventa["Solventa<br/>Aseguradora digital"]

    OpenFinance["Open Finance"]
    OpenData["Open Data"]
    KYC["KYC / AML"]
    Pagos["Pasarelas de pago"]
    Firma["Firma / notificación"]
    IoT["Telemetría / IoT"]
    Reaseguro["Reaseguradoras"]
    ACORD["Estándares sector"]

    Solventa -->|Datos financieros consentidos| OpenFinance
    Solventa -->|Enriquecimiento de riesgo| OpenData
    Solventa -->|Verificación / onboarding| KYC
    Solventa -->|Primas / indemnizaciones| Pagos
    Solventa -->|Emisión legal y avisos| Firma
    Solventa -->|Eventos paramétricos| IoT
    Solventa -->|Cesión de riesgo| Reaseguro
    Solventa -->|Intercambio estandarizado| ACORD

    classDef system fill:#D4F7D4,stroke:#2E7D32,color:#1B5E20,stroke-width:1.5px
    classDef ext fill:#C0E8FF,stroke:#1565C0,color:#0D47A1,stroke-width:1.5px

    class Solventa system
    class OpenFinance,OpenData,KYC,Pagos,Firma,IoT,Reaseguro,ACORD ext
```

## Modelo de dominio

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
| **Vista** | Componentes |
| **Modelo** | Componentes |

**Convención**

| | |
| --- | --- |
| Rectángulo `<<component>>` | Módulo de una capacidad de negocio |
| Cuadrado en el borde | **Puerto** de conexión |
| Círculo (lollipop) | Interfaz **provista** |
| Semicírculo (socket) | Interfaz **requerida** |
| BFF | Un backend por experiencia: web, móvil y API embebida |

Cobertura de capacidades del caso (PDF):

| Capacidad / integración (PDF) | Componente |
| --- | --- |
| Cliente web, móvil y API embebida | Clientes + BFF Web / Móvil / Socios |
| Cotización y precio (rating) | Cotización |
| Suscripción (underwriting) | Suscripción |
| Perfilamiento Open Data / Open Finance | Perfilamiento + Open Finance / Open Data |
| Identidad, consentimiento y KYC | Identidad y consentimiento + KYC / AML |
| Emisión y gestión de pólizas | Pólizas |
| Cobros, pagos y recaudo | Pagos + Pasarela de pagos |
| Siniestros (asistido y paramétrico) | Siniestros + IoT / eventos |
| Analítica, fraude y cumplimiento | Fraude y analítica |
| Firma electrónica y notificación | Firma y notificación |
| Reaseguro y estándares ACORD | Reaseguro / ACORD |

Cada ensamblaje une **un** consumidor con **un** proveedor.

### Canales y BFF

```plantuml
@startuml
left to right direction
skinparam componentStyle uml2
skinparam shadowing false
skinparam nodesep 35
skinparam ranksep 70
skinparam backgroundColor #FFFFFF
skinparam port {
  backgroundColor #FFFFFF
  borderColor #212121
}
skinparam package {
  BorderColor #90A4AE
  FontSize 12
}

title Visión parcial – Canales y BFF

package "Clientes" #FFF5F7 {
  component "Cliente web" as Web <<component>> #F8BBD0 {
    portout " " as webOut
  }
  component "Cliente móvil" as Movil <<component>> #F8BBD0 {
    portout " " as movilOut
  }
  component "API embebida\n(socio)" as Socio <<component>> #F8BBD0 {
    portout " " as socioOut
  }
}

package "BFF por plataforma" #FCE4EC {
  component "BFF Web" as BFFWeb <<component>> #F48FB1 {
    portin " " as bffWebIn
  }
  component "BFF Móvil" as BFFMovil <<component>> #F48FB1 {
    portin " " as bffMovilIn
  }
  component "BFF Socios" as BFFSocios <<component>> #F48FB1 {
    portin " " as bffSocioIn
  }
}

interface "IBFFWeb" as IBFFWeb
interface "IBFFMovil" as IBFFMovil
interface "IAPIEmbebida" as IAPIEmbebida

webOut -right-( IBFFWeb
bffWebIn -left- IBFFWeb

movilOut -right-( IBFFMovil
bffMovilIn -left- IBFFMovil

socioOut -right-( IAPIEmbebida
bffSocioIn -left- IAPIEmbebida

@enduml
```

### Núcleo comercial

La **capa BFF** agrupa BFF Web, BFF Móvil y BFF Socios.

```plantuml
@startuml
left to right direction
skinparam componentStyle uml2
skinparam shadowing false
skinparam nodesep 40
skinparam ranksep 65
skinparam backgroundColor #FFFFFF
skinparam port {
  backgroundColor #FFFFFF
  borderColor #212121
}
skinparam package {
  BorderColor #90A4AE
  FontSize 12
}

title Visión parcial – Núcleo comercial

package "Experiencia" #FCE4EC {
  component "Capa BFF\n(Web / Móvil / Socios)" as BFF <<component>> #F48FB1 {
    portout " " as bffOut
  }
}

package "Comercial" #FFFDE7 {
  component "Cotización" as Cotizacion <<component>> #FFF59D {
    portin " " as cotLeft
    portout " " as cotRight
    portout " " as cotEmision
  }
  component "Suscripción" as Suscripcion <<component>> #C8E6C9 {
    portout " " as susPerfil
    portout " " as susId
  }
  component "Pólizas" as Polizas <<component>> #B3E5FC {
    portin " " as polIn
  }
}

package "Riesgo e identidad" #F3E5F5 {
  component "Perfilamiento" as Perfilamiento <<component>> #E1BEE7 {
    portin " " as perfilIn
    portin " " as perfilSus
    portout " " as perfilDatos
  }
  component "Identidad y\nconsentimiento" as Identidad <<component>> #F8BBD0 {
    portin " " as idIn
    portout " " as idExt
  }
}

package "Externos" #E3F2FD {
  component "Open Finance /\nOpen Data" as OpenX <<component>> #FFCC80 {
    portout " " as openOut
  }
  component "KYC / AML" as KYC <<component>> #BBDEFB {
    portout " " as kycOut
  }
}

interface "ICotizacion" as ICotizacion
interface "IEmision" as IEmision
interface "IPerfilRiesgo" as IPerfil
interface "IPerfilSuscripcion" as IPerfilSus
interface "IIdentidad" as IIdentidad
interface "IDatosConsentidos" as IDatos
interface "IVerificacionKYC" as IKYC

bffOut -right-( ICotizacion
cotLeft -left- ICotizacion

cotEmision -right-( IEmision
polIn -left- IEmision

cotRight -right-( IPerfil
perfilIn -left- IPerfil

susPerfil -right-( IPerfilSus
perfilSus -left- IPerfilSus

susId -right-( IIdentidad
idIn -left- IIdentidad

perfilDatos -right-( IDatos
openOut -left- IDatos

idExt -right-( IKYC
kycOut -left- IKYC

@enduml
```

### Operación, siniestros e integraciones

```plantuml
@startuml
left to right direction
skinparam componentStyle uml2
skinparam shadowing false
skinparam nodesep 40
skinparam ranksep 65
skinparam backgroundColor #FFFFFF
skinparam port {
  backgroundColor #FFFFFF
  borderColor #212121
}
skinparam package {
  BorderColor #90A4AE
  FontSize 12
}

title Visión parcial – Operación e integraciones

package "Experiencia" #FCE4EC {
  component "Capa BFF" as BFF <<component>> #F48FB1 {
    portout " " as bffOut
  }
}

package "Operación" #F3E5F5 {
  component "Siniestros" as Siniestros <<component>> #E1BEE7 {
    portin " " as sinLeft
    portin " " as sinPol
    portout " " as sinPago
    portout " " as sinFraude
    portout " " as sinIoT
  }
  component "Pólizas" as Polizas <<component>> #B3E5FC {
    portout " " as polOut
    portout " " as polFirma
    portout " " as polReas
  }
  component "Pagos" as Pagos <<component>> #BBDEFB {
    portin " " as pagosIn
    portout " " as pagosPsp
  }
}

package "Soporte" #FFFDE7 {
  component "Fraude y analítica" as Fraude <<component>> #C8E6C9 {
    portin " " as fraudeIn
  }
  component "Firma y\nnotificación" as Firma <<component>> #FFF59D {
    portin " " as firmaIn
  }
}

package "Externos" #E3F2FD {
  component "IoT / clima / vuelos" as IoT <<component>> #FFCC80 {
    portout " " as iotOut
  }
  component "Pasarela de pagos" as PSP <<component>> #BBDEFB {
    portout " " as pspOut
  }
  component "Reaseguro / ACORD" as Reas <<component>> #FFE0B2 {
    portout " " as reasOut
  }
}

interface "ISiniestro" as ISiniestro
interface "IPolizaVigente" as IPoliza
interface "IIndemnizacion" as IIndemnizacion
interface "IFraude" as IFraude
interface "IEventoParametrico" as IEvento
interface "IFirma" as IFirma
interface "ICobroDesembolso" as ICobro
interface "ICesionReaseguro" as ICesion

bffOut -right-( ISiniestro
sinLeft -left- ISiniestro

polOut -right-( IPoliza
sinPol -left- IPoliza

sinPago -right-( IIndemnizacion
pagosIn -left- IIndemnizacion

sinFraude -right-( IFraude
fraudeIn -left- IFraude

sinIoT -right-( IEvento
iotOut -left- IEvento

polFirma -right-( IFirma
firmaIn -left- IFirma

pagosPsp -right-( ICobro
pspOut -left- ICobro

polReas -right-( ICesion
reasOut -left- ICesion

@enduml
```

## Modelo de despliegue
