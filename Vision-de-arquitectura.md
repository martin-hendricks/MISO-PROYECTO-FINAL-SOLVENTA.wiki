# 🏗️ Visión de arquitectura

## Problema de negocio a resolver

## Objetivos de los stakeholders

## Riesgos

## Restricciones de negocio y tecnología

## Esfuerzo estimado para construir la aplicación

## Modelo de contexto

```mermaid
flowchart TB
    %% Actores
    Cliente["👤 Cliente asegurado"]
    Asesor["👤 Asesor / Operaciones"]
    Socio["🏢 Socio de distribución<br/>(banco, aerolínea, e-commerce, fintech, retail)"]
    Perito["👷 Peritos, talleres y prestadores"]
    Regulador["⚖️ Superfinanciera"]
    ProteccionDatos["🛡️ Autoridad de protección de datos"]

    %% Sistema bajo estudio
    Solventa{{"🟦 Solventa<br/>Aseguradora digital<br/>(Open Finance / Open Data)"}}

    %% Sistemas externos
    OpenFinance["🔌 Open Finance<br/>Bancos y agregadores"]
    OpenData["📡 Open Data<br/>Clima, geo, movilidad, listas"]
    KYC["🪪 KYC / AML / Identidad"]
    Pagos["💳 Pasarelas y redes de pago"]
    Firma["✍️ Firma electrónica<br/>y notificación"]
    IoT["📶 Telemetría / IoT<br/>Telemática y clima"]
    Reaseguro["🤝 Reaseguradoras"]
    ACORD["📋 Estándares del sector<br/>(p. ej. ACORD)"]

    %% Canales del producto
    Web["🖥️ Cliente web"]
    Movil["📱 Cliente móvil"]

    %% Relaciones — canales
    Cliente -->|Compra, pólizas, siniestros| Web
    Cliente -->|Autoservicio, evidencia, push| Movil
    Asesor -->|Gestión y back-office| Web
    Socio -->|Cotización / emisión embebida vía API| Solventa
    Web --> Solventa
    Movil --> Solventa

    %% Relaciones — integraciones de datos y riesgo
    Solventa <-->|Datos financieros consentidos| OpenFinance
    Solventa <-->|Enriquecimiento de perfil de riesgo| OpenData
    Solventa <-->|Verificación e onboarding| KYC
    Solventa <-->|Cesión de riesgo y reportes| Reaseguro
    Solventa <-->|Intercambio estandarizado| ACORD

    %% Relaciones — operación comercial y siniestros
    Solventa <-->|Cobro de primas / indemnizaciones| Pagos
    Solventa <-->|Emisión legal y avisos| Firma
    Solventa <-->|Eventos paramétricos / uso| IoT
    Solventa <-->|Evaluación y atención de siniestros| Perito

    %% Relaciones — regulación
    Solventa -->|Reportes, solvencia, Open Finance| Regulador
    Solventa -->|Habeas data / consentimiento| ProteccionDatos

    classDef system fill:#1B4F72,stroke:#0B2E4A,color:#fff,stroke-width:2px
    classDef actor fill:#F8F9F9,stroke:#5D6D7E,color:#1C2833
    classDef ext fill:#EAF2F8,stroke:#2E86C1,color:#1B4F72
    classDef channel fill:#FEF9E7,stroke:#B7950B,color:#7D6608

    class Solventa system
    class Cliente,Asesor,Socio,Perito,Regulador,ProteccionDatos actor
    class OpenFinance,OpenData,KYC,Pagos,Firma,IoT,Reaseguro,ACORD ext
    class Web,Movil channel
```

## Modelo de dominio

## Modelo de componentes

## Modelo de despliegue
