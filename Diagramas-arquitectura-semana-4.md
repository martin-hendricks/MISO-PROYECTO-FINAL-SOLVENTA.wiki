# 🖼️ Diagramas de arquitectura — Semana 4

> Diagramas embebidos de las tres vistas actualizadas (funcional, despliegue, información). Si el embebido no se ve bien en tu navegador (los SVG grandes a veces se recortan en la vista de wiki), usa el link "Abrir el SVG completo" debajo de cada uno para verlo en tamaño real con zoom/scroll.

- [Vista funcional — Modelo de componentes](#vista-funcional--modelo-de-componentes)
- [Vista de despliegue — AWS](#vista-de-despliegue--aws)
- [Vista de información — Modelo de datos](#vista-de-información--modelo-de-datos)
- [Arquitectura del portal web (MVVM)](#arquitectura-del-portal-web-mvvm)
- [Arquitectura del cliente móvil (Android)](#arquitectura-del-cliente-móvil-android)
- [Identidad y autenticación (`ms-identidad`)](#identidad-y-autenticación-ms-identidad)

---

## Vista funcional — Modelo de componentes

Incluye `Consentimiento` conectado a los adaptadores de datos externos, el `Dominio · Transversal` (Documentos, Analítica, Notificaciones) separado de Venta y Operación, e interfaces nombradas (`ICotizacion`, `IPerfilamiento`, `IPublicacion`, `ISuscripcion`, etc.).

![Modelo de componentes — Solventa](files/DiagramaComponentesSolventa.svg)

**Abrir el SVG completo:** [files/DiagramaComponentesSolventa.svg](files/DiagramaComponentesSolventa.svg)

---

## Vista de despliegue — AWS

VPC con subred pública (ALB, WAF, CloudFront) y subredes privadas multi-AZ (EKS con grupos de escalado independientes, RDS PostgreSQL Multi-AZ, ElastiCache Redis, MSK/Kafka), más KMS y Secrets Manager para gestión de credenciales.

![Modelo de despliegue — Solventa (AWS)](files/DiagramaDespliegueSolventa.svg)

**Abrir el SVG completo:** [files/DiagramaDespliegueSolventa.svg](files/DiagramaDespliegueSolventa.svg)

---

## Vista de información — Modelo de datos

Modelo entidad-relación por microservicio (`ms_identidad`, `ms_consentimiento`, `ms_cotizacion`, `ms_perfilamiento`, `ms_suscripcion`, `ms_polizas`, `ms_siniestros`, `ms_pagos`, `ms_parametrico`, `ms_socios`, `analitica`, `notificaciones`), con claves foráneas cruzando límites de servicio donde aplica.

![Modelo de datos — Solventa](files/ModeloDatosSolventa.svg)

**Abrir el SVG completo:** [files/ModeloDatosSolventa.svg](files/ModeloDatosSolventa.svg)

---

## Arquitectura del portal web (MVVM)

| | |
| --- | --- |
| **Proyecto** | Solventa — Aseguradora digital |
| **Vista** | Desarrollo / capas |
| **Modelo** | Patrón MVVM del portal web (Angular) |
| **Alcance** | Solo el canal web (SPA Angular). No cubre el cliente móvil, el BFF ni los microservicios. |

Diagrama de **componentes** del portal web Angular: View (componentes `standalone`, sin lógica de negocio) → ViewModel (estado observable con `signals`, expone `loading` / `ready` / `degraded` / `error`) → Model (dominio puro, casos de uso y puertos, arquitectura hexagonal en el front). Cada uno de los cinco recorridos críticos (cotización, suscripción y emisión, perfilamiento hipotecario, siniestro asistido, ciclo de vida de póliza) es un feature module con lazy loading.

![Arquitectura MVVM — Portal web Solventa](files/Diagram-web/solventa-portal-web-mvvm.png)

**Abrir en tamaño completo:** [files/Diagram-web/solventa-portal-web-mvvm.png](files/Diagram-web/solventa-portal-web-mvvm.png) · **Fuente PlantUML:** [files/Diagram-web/solventa-portal-web-componentes_1.puml](files/Diagram-web/solventa-portal-web-componentes_1.puml) · **Documento completo (razonamiento, código de ejemplo, convenciones de carpetas, riesgos):** [files/Diagram-web/mvvm-portal-web-solventa_1.md](files/Diagram-web/mvvm-portal-web-solventa_1.md)

**Patrones**

| Patrón | Dónde se ve | Para qué |
| --- | --- | --- |
| MVVM | View (componentes `standalone`) → ViewModel (`signals`) → Model (dominio + casos de uso) | Vista sin lógica de negocio; estado explícito, incluido el estado `degraded` como camino de diseño, no una excepción |
| Arquitectura hexagonal (puertos y adaptadores) | `ICotizacionRepo`, `IPolizaRepo`, `ISiniestroRepo`, `IPerfilRepo` implementados por adaptadores HTTP | Cambiar el contrato del BFF no toca ViewModels ni componentes |
| Feature modules con lazy loading | Un módulo por recorrido crítico (`cotizacion`, `suscripcion`, `perfilamiento`, `siniestros`, `polizas`) | Añadir un ramo nuevo no obliga a tocar los existentes (EC-MOD) |
| Cache-aside en el adaptador HTTP | Degradación a "precio referencial en caché" si el BFF excede el presupuesto de latencia | Sostener el escenario de dependencia degradada sin bloquear la UI |
| AuthInterceptor + ConsentGuard | Capa de adaptadores, fuera de los ViewModels | Revocación de consentimiento (≤ 5 min) invalida caché local y fuerza `idle` en los VM afectados |

---

## Arquitectura del cliente móvil (Android)

| | |
| --- | --- |
| **Proyecto** | Solventa — Aseguradora digital |
| **ID** | VC-005 |
| **Elaboración** | Juan Acevedo, John Guerrero, Mauricio Rodriguez, Martin Romero |
| **Versión** | 1.0 |
| **Vista** | Desarrollo / capas |
| **Modelo** | Capas del cliente Android (Clean Architecture + MVVM + Repository) |

Diagrama de **capas en tiempo de ejecución** de la app Android (Kotlin / Jetpack). No describe el sistema Solventa completo: cubre el canal móvil (login, póliza, siniestro con evidencia, pagos y renovación) y cómo el cliente se conecta al **Mobile BFF** y a **Room** en modo offline-first. El bloque **Identidad** (derecha) concentra biometría, tokens y el interceptor JWT.

**Capas (izquierda → derecha)**

| Capa | Responsabilidad |
| --- | --- |
| Presentation (Jetpack + MVVM) | `MainActivity` y fragments (`LoginFragment`, `DetalleFragment`, `PagoFragment`, `RenovacionFragment`) observan ViewModels (`StateFlow` / `LiveData` / `UiState`). Push vía FCM. El ViewModel invoca casos de uso; no habla con red ni con Room. |
| Domain | Casos de uso (`EntrarAlSistema`, `ReportarSiniestro`, `ValidarCodigos`, `ConsultarPagos`, `RenovarPoliza`, `SincronizarUsuario`) y contratos de repositorio (Póliza / Siniestro / Pago). Sin APIs de Android. |
| Data (Repository) | `*RepositoryImpl` orquesta remoto vs local: Retrofit y DTO → Mobile BFF; DAOs → Room (SQLite). WorkManager encola evidencia diferida. |
| Identidad | `BiometricPrompt` (huella / rostro; fallback PIN) desbloquea la sesión en el dispositivo. `TokenStore` (DataStore / EncryptedPrefs) y `AuthInterceptor` (OkHttp) inyectan JWT **solo** en APIs protegidas. Login y refresh no llevan access token; Room y Push no pasan por el interceptor. El JWT se valida en el BFF. |

![Arquitectura Android Solventa — capas (Clean + MVVM + Repository)](images/android-arquitectura-runtime.svg)

**Abrir el SVG completo:** [images/android-arquitectura-runtime.svg](images/android-arquitectura-runtime.svg)

**Patrones**

| Patrón | Dónde se ve | Para qué |
| --- | --- | --- |
| Clean Architecture | Cuatro bloques Presentation / Domain / Data / Identidad; el dominio no depende de Android | Invertir dependencias: los casos de uso hablan contratos, no Retrofit ni Room |
| MVVM | Fragments observan ViewModels (`StateFlow` / `LiveData` / `UiState`) | Separar estado de UI de la vista; sobrevivir rotación y recomposición |
| Repository | `*RepositoryImpl` entre use cases y fuentes (mediator remoto vs local) | Una sola puerta de datos; el ViewModel no elige BFF vs SQLite |
| BFF | Retrofit → Mobile BFF, no al núcleo de dominio | Aislar el contrato móvil (offline, evidencia) sin romper web ni socios (EC-INT-04) |
| Offline-first | Room + WorkManager; lectura local cuando no hay red | Billetera y evidencia sin perder el recorrido si cae la red |
| Auth interceptor + TokenStore | `AuthInterceptor` (OkHttp) y `TokenStore` en Identidad | JWT solo en APIs protegidas; login/refresh y Room/Push quedan fuera del interceptor |
| Biometría en dispositivo | `BiometricPrompt` → desbloqueo de la sesión; no sale del dispositivo | Autenticar al usuario sin enviar huella/rostro al BFF; PIN si falla |

---

## Identidad y autenticación (`ms-identidad`)

| | |
| --- | --- |
| **Proyecto** | Solventa — Aseguradora digital |
| **ID** | VC-006 |
| **Elaboración** | Juan Acevedo, John Guerrero, Mauricio Rodriguez, Martin Romero |
| **Versión** | 1.0 |
| **Vista** | Funcional / despliegue (zoom) |
| **Modelo** | Componentes y despliegue de `ms-identidad` (JWT, RBAC) |

Zoom de **Identidad** (VC-003) acotado a **autenticación y registro de usuarios**. Login, refresh y validación JWT no invocan AML: el adaptador KYC queda en onboarding / suscripción, fuera de este servicio. El JWT se **emite** aquí y se **valida** en el BFF (SOLV-39 / SOLV-42).

![ms-identidad — componentes UML](images/ms-identidad-componentes.svg)

**Abrir el SVG completo:** [images/ms-identidad-componentes.svg](images/ms-identidad-componentes.svg)

![ms-identidad — despliegue UML](images/ms-identidad-despliegue.svg)

**Abrir el SVG completo:** [images/ms-identidad-despliegue.svg](images/ms-identidad-despliegue.svg)

**Patrones**

| Patrón | Dónde se ve | Para qué |
| --- | --- | --- |
| Microservicio + base por servicio | `ms-identidad` y **Identity DB** propios | Escalar y cambiar identidad sin acoplar pólizas o siniestros |
| BFF | BFF Web y BFF Móvil consumen `IAuth` / `IIdentidad` | Validar JWT en el borde del canal; un cambio de app no redespliega el emisor |
| Interfaces provided/required (lollipop) | `IAuth` / `IIdentidad`, `IToken`, `IUserStore` | Contratos estables; el BFF no conoce Persistence ni Postgres |
| RBAC + JWT | JWT Issuer, RBAC; validación en BFF | Autenticación (quién) y autorización (qué puede hacer en web vs móvil) |
| Contenedor (Docker) | Nodo-Identidad: `solventa-identidad:latest` + `postgres:16` | Empaquetar FastAPI/uvicorn y la BD de identidad de forma reproducible |

## Referencias

- [Semana 4 — checklist de rúbrica](Semana-4)
- [Tácticas y patrones (análisis sobre este modelo de componentes)](Tacticas-y-patrones)
- [Diseño del experimento HA-08](files/Diseno_Experimento_HA-08.md)
