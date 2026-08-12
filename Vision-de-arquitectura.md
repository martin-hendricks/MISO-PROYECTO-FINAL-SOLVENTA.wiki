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

## Restricciones de negocio y tecnología

## Esfuerzo estimado para construir la aplicación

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

## Modelo de componentes

## Modelo de despliegue
