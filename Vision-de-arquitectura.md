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
| **Elaboración** | John Guerrero, Mauricio Rodriguez, Juan Acevedo, Martin Romero |
| **Versión** | 1.0 |
| **Vista** | Contexto |
| **Modelo** | Contexto |

**Convención**

| | |
|---|---|
| 🟩 Sistema a diseñar | Solventa |
| 🟨 Canal | Cliente web, cliente móvil, API embebida |
| 🟦 Sistema externo | Open Finance, Open Data, KYC, pagos, firma, IoT, reaseguro, estándares |
| 👤 Actor | Usuarios de cada canal y autoridades |

```mermaid
%%{init: {"flowchart": {"htmlLabels": true, "curve": "basis", "nodeSpacing": 20, "rankSpacing": 50}}}%%
flowchart LR
    %% Actores
    Cliente(["Cliente asegurado"])
    Asesor(["Asesor / Operaciones"])
    Socio(["Socio de distribución"])
    Perito(["Peritos / talleres / prestadores"])
    Regulador(["Superfinanciera"])
    ProteccionDatos(["Autoridad de protección de datos"])

    %% Canales (web y móvil tienen actores distintos)
    Web["Cliente web<br/>Gestión completa"]
    Movil["Cliente móvil<br/>Autoservicio en movilidad"]
    API["API embebida<br/>Socios / terceros"]

    %% Sistema a diseñar
    Solventa["Solventa<br/>Aseguradora digital<br/>Open Finance / Open Data"]

    %% Sistemas externos
    OpenFinance["Open Finance<br/>Bancos y agregadores"]
    OpenData["Open Data<br/>Clima, geo, movilidad"]
    KYC["KYC / AML / Identidad"]
    Pagos["Pasarelas y redes de pago"]
    Firma["Firma electrónica<br/>y notificación"]
    IoT["Telemetría / IoT"]
    Reaseguro["Reaseguradoras"]
    ACORD["Estándares del sector<br/>(p. ej. ACORD)"]

    %% Actores → canales (según propósito del caso)
    Cliente -->|Escritorio: compra y gestión de pólizas| Web
    Cliente -->|Siniestro con evidencia, push, biometría, geo| Movil
    Asesor -->|Venta asistida y back-office| Web
    Socio -->|Back-office de socios y tableros| Web
    Socio -->|Cotización / emisión embebida| API
    Perito -->|Evaluación y atención de siniestros| Web
    Regulador -->|Reportes, solvencia| Solventa
    ProteccionDatos -->|Habeas data / consentimiento| Solventa

    %% Canales → plataforma
    Web --> Solventa
    Movil --> Solventa
    API --> Solventa

    %% Plataforma → externos
    Solventa -->|Datos financieros consentidos| OpenFinance
    Solventa -->|Enriquecimiento de riesgo| OpenData
    Solventa -->|Verificación e onboarding| KYC
    Solventa -->|Cobro de primas / indemnizaciones| Pagos
    Solventa -->|Emisión legal y avisos| Firma
    Solventa -->|Eventos paramétricos / uso| IoT
    Solventa -->|Cesión de riesgo y reportes| Reaseguro
    Solventa -->|Intercambio estandarizado| ACORD

    classDef system fill:#D4F7D4,stroke:#2E7D32,color:#1B5E20,stroke-width:1.5px
    classDef channel fill:#FFF8E1,stroke:#F9A825,color:#7D6608,stroke-width:1.5px
    classDef ext fill:#C0E8FF,stroke:#1565C0,color:#0D47A1,stroke-width:1.5px
    classDef actor fill:#FFFFFF,stroke:#424242,color:#212121,stroke-width:1.5px

    class Solventa system
    class Web,Movil,API channel
    class OpenFinance,OpenData,KYC,Pagos,Firma,IoT,Reaseguro,ACORD ext
    class Cliente,Asesor,Socio,Perito,Regulador,ProteccionDatos actor
```

## Modelo de dominio

## Modelo de componentes

## Modelo de despliegue
