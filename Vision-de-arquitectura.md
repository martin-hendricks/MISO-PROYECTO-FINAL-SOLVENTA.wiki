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

```mermaid
flowchart LR
    %% ===== Actores (izquierda) =====
    subgraph ACT["Actores"]
        direction TB
        Cliente(["👤<br/>Cliente asegurado"])
        Asesor(["👤<br/>Asesor / Operaciones"])
        Socio(["👤<br/>Socio de distribución"])
        Perito(["👤<br/>Peritos / talleres / prestadores"])
        Regulador(["👤<br/>Superfinanciera"])
        ProteccionDatos(["👤<br/>Autoridad de protección de datos"])
    end

    %% ===== Sistema a diseñar (centro) =====
    Solventa["Solventa<br/>─────────────────<br/>Aseguradora digital<br/>Web · Móvil · API<br/>Open Finance / Open Data"]

    %% ===== Sistemas externos (derecha) =====
    subgraph EXT["Sistemas externos"]
        direction TB
        OpenFinance["Open Finance<br/>Bancos y agregadores"]
        OpenData["Open Data<br/>Clima, geo, movilidad"]
        KYC["KYC / AML / Identidad"]
        Pagos["Pasarelas y redes de pago"]
        Firma["Firma electrónica<br/>y notificación"]
        IoT["Telemetría / IoT"]
        Reaseguro["Reaseguradoras"]
        ACORD["Estándares del sector<br/>(p. ej. ACORD)"]
    end

    %% ===== Convención =====
    subgraph CONV["Convención"]
        direction TB
        L1["Sistema a diseñar"]
        L2["Sistema externo"]
        L3(["👤 Actor"])
    end

    %% Actores → Solventa
    Cliente -.->|Compra, pólizas, siniestros| Solventa
    Asesor -.->|Gestión y back-office| Solventa
    Socio -.->|Cotización / emisión embebida| Solventa
    Perito -.->|Evaluación y atención de siniestros| Solventa
    Solventa -.->|Reportes, solvencia| Regulador
    Solventa -.->|Habeas data / consentimiento| ProteccionDatos

    %% Solventa → Sistemas externos
    Solventa -.->|Datos financieros consentidos| OpenFinance
    Solventa -.->|Enriquecimiento de riesgo| OpenData
    Solventa -.->|Verificación e onboarding| KYC
    Solventa -.->|Cobro de primas / indemnizaciones| Pagos
    Solventa -.->|Emisión legal y avisos| Firma
    Solventa -.->|Eventos paramétricos / uso| IoT
    Solventa -.->|Cesión de riesgo y reportes| Reaseguro
    Solventa -.->|Intercambio estandarizado| ACORD

    %% Estilos (alineados a la convención del modelo de referencia)
    classDef system fill:#D4F7D4,stroke:#2E7D32,color:#1B5E20,stroke-width:1.5px
    classDef ext fill:#C0E8FF,stroke:#1565C0,color:#0D47A1,stroke-width:1.5px
    classDef actor fill:#FFFFFF,stroke:#424242,color:#212121,stroke-width:1.5px

    class Solventa,L1 system
    class OpenFinance,OpenData,KYC,Pagos,Firma,IoT,Reaseguro,ACORD,L2 ext
    class Cliente,Asesor,Socio,Perito,Regulador,ProteccionDatos,L3 actor
```

## Modelo de dominio

## Modelo de componentes

## Modelo de despliegue
