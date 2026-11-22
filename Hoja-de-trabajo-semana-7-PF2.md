# Hoja de trabajo semana 7 — Proyecto Final 2

| | |
| --- | --- |
| **Proyecto** | Solventa — Aseguradora digital |
| **Elaboración** | Juan Acevedo, John Guerrero, Mauricio Rodriguez, Martin Romero |
| **Versión** | 1.0 |
| **Insumos** | [Hoja de trabajo semana 6 (PF2)](Hoja-de-trabajo-semana-6-PF2) · [Hoja de trabajo semana 2 (PF2)](Hoja-de-trabajo-semana-2-PF2) · [Plan de trabajo PF2 (semana 7)](Hoja-de-trabajo-semana-7#4-versión-inicial-del-plan-de-trabajo-proyecto-final-2) |

> **Cierre del Sprint 3 y entrega final del Proyecto Final 2.** Esta página recoge los entregables de la semana 7 según la rúbrica: evidencias de avance DevOps, evidencias de cierre de sprint, documentación del producto final, tablero del proyecto y video. Corresponde al cierre del SCRUM Sprint 3 (2–23 de noviembre de 2026). Todas las cifras salen de GitHub, Codecov y Jira con corte al 22 de noviembre de 2026.

## Índice

- [Hoja de trabajo semana 7 — Proyecto Final 2](#hoja-de-trabajo-semana-7--proyecto-final-2)
  - [Índice](#índice)
  - [1. Evidencias de avance DevOps](#1-evidencias-de-avance-devops)
    - [1.1 Commits / pull request](#11-commits--pull-request)
    - [1.2 Flujo de trabajo y estrategia de versionamiento](#12-flujo-de-trabajo-y-estrategia-de-versionamiento)
    - [1.3 Ejecución de pruebas](#13-ejecución-de-pruebas)
    - [1.4 Peer review](#14-peer-review)
    - [1.5 Revisión automática de código](#15-revisión-automática-de-código)
  - [2. Evidencias de cierre sprint](#2-evidencias-de-cierre-sprint)
    - [2.1 Burndown chart](#21-burndown-chart)
    - [2.2 Velocity chart](#22-velocity-chart)
    - [2.3 Value chart](#23-value-chart)
    - [2.4 Release burndown chart](#24-release-burndown-chart)
    - [2.5 Code coverage chart](#25-code-coverage-chart)
    - [2.6 Retrospectiva](#26-retrospectiva)
  - [3. Documentación del producto final](#3-documentación-del-producto-final)
    - [3.1 Documentación técnica del producto](#31-documentación-técnica-del-producto)
    - [3.2 Instructivo de usuario para el uso del producto](#32-instructivo-de-usuario-para-el-uso-del-producto)
  - [4. Tablero del Proyecto](#4-tablero-del-proyecto)
  - [5. Video con evidencias incluido funcionalidad](#5-video-con-evidencias-incluido-funcionalidad)
  - [Control de versiones](#control-de-versiones)

---

## 1. Evidencias de avance DevOps

El ambiente DevOps del proyecto vive en el monorepo [MISO-PROYECTO-FINAL-SOLVENTA](https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA): GitHub Actions para integración y despliegue continuo, Codecov para cobertura, Terraform para la infraestructura en AWS, Docker/ECR para las imágenes y Helm sobre EKS para el despliegue de los microservicios.

### 1.1 Commits / pull request

- Commits del Sprint 3 en `develop` (2–23 de noviembre de 2026):
https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/commits/develop?since=2026-11-02&until=2026-11-23

- Pull requests fusionados en el Sprint 3:
https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/pulls?q=is%3Apr+is%3Amerged+merged%3A2026-11-02..2026-11-23

**Volumen del Sprint 3**

| Indicador | Valor |
| --- | --- |
| Commits en `develop` | 369 |
| Pull requests fusionados | 105 (del #127 al #247) |
| Pull requests hacia `develop` | 97 |
| Pull requests hacia `main` y `release/0.2.0` | 4 (liberación del Sprint 2 en `main`) |
| Pull requests hacia ramas `feature/*` | 4 |
| Pull requests con al menos una aprobación | 92 de 105 |

**Commits y pull requests por integrante**

| Integrante | Commits en `develop` | Pull requests de autoría | Aprobaciones dadas |
| --- | ---: | ---: | ---: |
| Juan Acevedo | 128 | 52 | 34 |
| Mauricio Rodriguez | 101 | 20 | 12 |
| Martin Romero | 75 | 13 | 51 |
| John Guerrero | 64 | 20 | 3 |

Los conteos de commits incluyen los 132 *merge commits* que GitHub genera al fusionar un pull request desde la interfaz; 48 de ellos son de Martin Romero. El commit restante de los 369 lo generó el agente de GitHub Copilot.

**Contenido funcional integrado en el Sprint 3**

| Frente | Pull requests representativos |
| --- | --- |
| Socios de distribución | Registro declarativo de socios con huella SHA-256 y alcances; alta, rotación y revocación de socios en `ms-identidad`; cotización embebida y reconsulta para el socio; originación del crédito hipotecario por el banco aliado; vista de socios en el back-office |
| Vida hipotecario | Oferta competitiva frente a la referencia de mercado; oferta desde el crédito en Android con cotización real; cierre de R5 |
| Consentimiento y habeas data | Otorgar, consultar y revocar habeas data en `ms-consentimiento`; consentimiento de perfilamiento en web, Android y `bff-movil`; cotizar sin consentimiento y marcarlo pendiente |
| Ciclo de vida y notificaciones (R6) | Ciclo de vida, avisos, reportes y notificaciones; notificaciones push y edición de clientes; canal de correo con Amazon SES y plantillas HTML |
| Seguridad | JWT *service-to-service*, gestión de roles y blindaje de sesión; secreto de firma unificado para `bff-movil` y `bff-web` |
| Canales cliente | Billetera de depósitos; mapa de prestadores, prestadores cercanos y asistencia en sitio; mejoras del flujo de siniestros; moneda de la cotización, el cobro y el siniestro |
| Accesibilidad e internacionalización | Accesibilidad del cliente Android; accesibilidad web con axe real; cierre de la internacionalización del portal web (HU-108) |
| Back-office | Lista de clientes, alta real de clientes y edición desde el back-office; aviso de siniestro desde el back-office |
| Plataforma | Prometheus + Grafana con métricas de negocio; cierre del circuito MSK/BusEventos de R6; caché Redis/ElastiCache resiliente en `ms-perfilamiento`; canal de telemetría paramétrica |

**Convención de commits.** Los mensajes siguen Conventional Commits en español con el alcance del componente: `feat(api-socios): ...`, `fix(k8s): ...`, `feat(web): ...`. Los pull requests que cruzan plataformas usan el prefijo de canal en el título: `[Web + Móvil + Backend] - ...`.

**Plantilla de pull request.** Cada PR enlaza la historia de Jira, describe qué cambia y por qué, indica cómo se probó y adjunta capturas cuando hay cambios de interfaz.

### 1.2 Flujo de trabajo y estrategia de versionamiento

**Estrategia: GitFlow.** Todo desarrollo nuevo sale de `develop` y vuelve a `develop` por pull request. `main` solo contiene versiones liberadas al cierre de cada sprint.

```mermaid
gitGraph
   commit id: "init"
   branch develop
   checkout develop
   commit id: "ci: pipeline base"
   branch feature/HU-123-descripcion
   checkout feature/HU-123-descripcion
   commit id: "feat: cambio A"
   commit id: "test: pruebas A"
   checkout develop
   merge feature/HU-123-descripcion
   branch release/0.2.0
   checkout release/0.2.0
   commit id: "fix: estabilizacion"
   checkout main
   merge release/0.2.0 tag: "0.2.0"
   checkout develop
   merge release/0.2.0
```

**Ramas y su propósito**

| Rama | Nace de | Se fusiona en | Propósito |
| --- | --- | --- | --- |
| `main` | — | — | Versiones liberadas y etiquetadas al cierre de cada sprint |
| `develop` | `main` | `release/*` | Integración continua del sprint en curso |
| `feature/*` | `develop` | `develop` | Una historia de usuario o una sub-tarea de ella |
| `bugfix/*` | `develop` o `release/*` | Rama de origen | Defecto encontrado antes de liberar |
| `release/*` | `develop` | `main` y `develop` | Estabilizar el incremento del sprint antes de la demo |
| `hotfix/*` | `main` | `main` y `develop` | Defecto en una versión ya liberada |

**Política de nombres.** Formato `<tipo>/<clave-HU>-<descripcion-corta>` en minúsculas y *kebab-case*, por ejemplo `feature/HU-149-portal-emision`. Las ramas `release/*` y `hotfix/*` llevan el número de versión: `release/0.2.0`.

**Política de ramas automatizada.** El workflow [`branch-flow-policy.yml`](https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/blob/develop/.github/workflows/branch-flow-policy.yml) valida en cada pull request que la rama de origen sea válida para la rama destino:

| Rama destino | Ramas de origen permitidas |
| --- | --- |
| `develop` | `feature/*`, `release/*`, `hotfix/*` (back-merge) |
| `main` | `release/*`, `hotfix/*` |
| `release/*` | `bugfix/*` |

En el Sprint 3 el workflow se ejecutó 206 veces; un PR con rama de origen no permitida queda en rojo y no se puede fusionar.

**Reglas de protección de ramas**

| Regla | `main` | `develop` |
| --- | :---: | :---: |
| Requiere pull request antes de fusionar | ✅ | ✅ |
| Aprobaciones mínimas | 1 | 1 |
| Requiere *status checks* en verde | ✅ | ✅ |
| Bloquea *force push* y borrado | ✅ | ✅ |
| Método de merge | Merge commit | Squash |

**Versionamiento semántico.** Se usa SemVer `MAJOR.MINOR.PATCH`. El MINOR sube al cierre de cada sprint y el PATCH con cada corrección liberada. `MAJOR` se mantiene en `0` mientras el producto es un MVP.

| Hito | Versión | Estado |
| --- | --- | --- |
| Cierre Sprint 1 | `0.1.0` | Publicada: [Release Sprint 1](https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/releases/tag/0.1.0), 1 de noviembre de 2026 |
| Cierre Sprint 2 | `0.2.0` | Publicada: [Release Sprint 2](https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/releases/tag/0.2.0), 2 de noviembre de 2026 |
| Cierre Sprint 3 | `0.3.0` | Se libera con `release/0.3.0` desde `develop` hacia `main` |

**Relación entre ramas, pipeline y ambientes**

| Evento | Pipeline | Despliegue |
| --- | --- | --- |
| PR hacia `develop` | Política de ramas, pruebas unitarias y de contrato del componente tocado, cobertura en Codecov | Ninguno |
| Merge a `develop` | Pruebas, construcción de imágenes y `deploy.yml` / `deploy-web.yml` | EKS (backend) y frontend web |
| PR `release/*` → `main` | Política de ramas y pipeline completo | Ninguno hasta el merge |
| Tag de versión en `main` | GitHub Release con las notas del sprint | Versión demostrada en la revisión del sprint |

### 1.3 Ejecución de pruebas

Cada pull request dispara solo los workflows de las carpetas que cambian. Las pruebas son obligatorias para fusionar: un job en rojo bloquea el merge.

| Componente | Workflow | Qué ejecuta | Cuándo |
| --- | --- | --- | --- |
| Backend | [`backend-unit-tests.yml`](https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/blob/develop/.github/workflows/backend-unit-tests.yml) | `pytest` unitario de cada servicio tocado, con cobertura por servicio (`backend-<servicio>`) | PR y push |
| Backend | [`backend-contract-tests.yml`](https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/blob/develop/.github/workflows/backend-contract-tests.yml) | Pruebas de contrato entre BFF y microservicios | PR y push |
| Web | [`web-pr.yml`](https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/blob/develop/.github/workflows/web-pr.yml) | Unitarias Karma y E2E Cucumber/Playwright contra la imagen nginx | PR |
| Móvil | [`mobile-pr.yml`](https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/blob/develop/.github/workflows/mobile-pr.yml) | Unitarias JUnit con reporte JaCoCo | PR |
| Móvil | [`mobile-e2e.yml`](https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/blob/develop/.github/workflows/mobile-e2e.yml) | `connectedDebugAndroidTest` en emulador API 34 | Después del merge a `develop` |

**Inventario de pruebas en `develop` al cierre del Sprint 3**

| Componente | Tipo | Cantidad |
| --- | --- | ---: |
| Backend (17 servicios) | Pruebas `pytest` | 1.767 |
| Web | Casos unitarios (`it`/`test`) en 101 archivos `.spec.ts` | 684 |
| Web | Escenarios E2E Cucumber | 98 |
| Móvil | Pruebas unitarias JUnit | 730 |
| Móvil | Pruebas instrumentadas en emulador | 94 |

**Corridas de los workflows de prueba en el Sprint 3 (2–23 de noviembre de 2026)**

| Workflow | Corridas | Exitosas | Fallidas | Otras |
| --- | ---: | ---: | ---: | --- |
| `backend-unit-tests.yml` | 289 | 270 | 19 | — |
| `backend-contract-tests.yml` | 244 | 235 | 9 | — |
| `web-pr.yml` | 106 | 85 | 17 | 4 omitidas |
| `mobile-pr.yml` | 65 | 64 | 1 | — |
| `mobile-e2e.yml` | 24 | 2 | 13 | 9 canceladas |

Una corrida fallida en un pull request obliga al autor a corregir y subir un commit nuevo, que vuelve a disparar el workflow. Así, las 270 corridas exitosas de backend y las 85 de web incluyen las re-ejecuciones que dejaron en verde los PR que antes fallaron. Las corridas fallidas de `mobile-e2e.yml` se registran en la retrospectiva ([§2.6](#26-retrospectiva)).

Historial de ejecuciones: https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/actions

### 1.4 Peer review

El acuerdo del equipo exige que todo cambio entre por pull request y que lo apruebe al menos un integrante distinto del autor. La definición de hecho repite la condición: una historia pasa a *Hecho* cuando el código fue revisado por otro compañero, las pruebas pasaron y la documentación quedó actualizada. Nadie hace push directo a `develop` ni a `main`.

La revisión ocurre en GitHub, sobre el pull request. El autor describe el cambio, enlaza la historia de Jira, indica cómo se probó y adjunta capturas cuando hay interfaz, y solicita revisión a un compañero que no escribió el cambio. El revisor comprueba que el diff cumple la historia, que los checks del pipeline están en verde y que la rama mantiene un solo propósito. Con al menos una aprobación y los *status checks* en verde, el pull request se fusiona con *squash and merge* y se borra la rama. Si el revisor pide cambios, el autor corrige y sube commits nuevos; la aprobación previa se descarta y la revisión vuelve a empezar.

```mermaid
flowchart TD
  A["Autor toma la historia en Jira<br/>y crea feature/* desde develop"] --> B["Abre pull request hacia develop<br/>con historia, pruebas y capturas"]
  B --> C["Solicita revisión<br/>a un compañero distinto del autor"]
  B --> D["GitHub Actions ejecuta pruebas,<br/>Codecov y política de ramas"]
  C --> E{"¿El revisor aprueba?"}
  D --> F{"¿Los checks están en verde?"}
  E -->|Pide cambios| G["El autor corrige y sube commits.<br/>La aprobación anterior se descarta"]
  G --> C
  G --> D
  F -->|No| G
  E -->|Aprueba| H{"¿Hay al menos una aprobación<br/>y los checks en verde?"}
  F -->|Sí| H
  H -->|No| E
  H -->|Sí| I["Squash and merge a develop<br/>y se borra la rama"]
  I --> J["La historia pasa a Hecho<br/>cuando cumple la definición de hecho"]
```

**Evidencia del Sprint 3**

| Indicador | Valor |
| --- | --- |
| Pull requests fusionados | 105 |
| Pull requests con al menos una aprobación | 92 |
| Aprobaciones registradas | 100 |
| Aprobaciones dadas por Martin Romero | 51 |
| Aprobaciones dadas por Juan Acevedo | 34 |
| Aprobaciones dadas por Mauricio Rodriguez | 12 |
| Aprobaciones dadas por John Guerrero | 3 |

Los 13 pull requests sin aprobación registrada en GitHub los fusionaron Martin Romero (7) y Juan Acevedo (6), con permisos de administración sobre el repositorio; se tratan en la retrospectiva ([§2.6](#26-retrospectiva)).

Pull requests revisados: https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/pulls?q=is%3Apr+is%3Amerged+review%3Aapproved

### 1.5 Revisión automática de código

La revisión automática de cobertura corre en GitHub Actions y se publica en [Codecov](https://app.codecov.io/gh/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA). La política está en [`codecov.yml`](https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/blob/develop/codecov.yml):

| Regla | Configuración |
| --- | --- |
| Cobertura del proyecto | 80 % mínimo |
| Cobertura del *patch* (código nuevo o modificado del PR) | 80 % mínimo |
| Backend | Un *flag* por servicio (`backend-<servicio>`), agrupados por ruta `apps/backend/` con objetivo de 80 % |
| Web | *Flag* `web`, objetivo de 80 % |
| Móvil | *Flag* `mobile`, objetivo de 80 % |
| `carryforward` | Activo: un PR de una sola plataforma conserva la cobertura de las demás |
| Exclusiones | Pantallas Compose cubiertas por pruebas en dispositivo (`MainActivity.kt`, `CustomerShell.kt`, `SplashScreen.kt`, `IdiomaRegionScreen.kt`, `IdiomaRegionSheet.kt`, `PerfilScreen.kt`, `SolventaApp.kt`, `FrontCameraPreview.kt`) e `infra/**` |

```mermaid
flowchart TD
  PR["Pull request hacia develop, main o release/*"] --> POL["branch-flow-policy.yml<br/>valida la rama de origen"]
  PR --> RUTAS{"Carpetas que cambian"}

  RUTAS -->|apps/mobile| MUT["mobile-pr.yml<br/>JUnit + JaCoCo"]
  RUTAS -->|apps/web| WUT["web-pr.yml<br/>Karma"]
  RUTAS -->|apps/backend| BUT["backend-unit-tests.yml<br/>pytest por servicio"]
  RUTAS -->|apps/backend| BCT["backend-contract-tests.yml<br/>pruebas de contrato"]

  MUT --> MUP["report.xml<br/>flag mobile"]
  WUT --> WUP["lcov.info<br/>flag web"]
  WUT --> WE2E["E2E Cucumber/Playwright<br/>contra la imagen nginx"]
  BUT --> BUP["coverage.xml<br/>flag backend-servicio"]

  MUP --> COV["Codecov<br/>codecov.yml"]
  WUP --> COV
  BUP --> COV

  COV --> UMBRAL{"Patch y proyecto<br/>en 80 % o más"}
  UMBRAL -->|Por debajo| ROJO["Check en rojo en el PR"]
  UMBRAL -->|Cumple| VERDE["Check en verde en el PR"]

  VERDE --> REV["Aprobación de un compañero"]
  WE2E --> REV
  BCT --> REV
  POL --> REV
  REV --> MERGE["Squash and merge a develop"]
  MERGE --> ME2E["mobile-e2e.yml<br/>emulador API 34"]
```

Codecov publica en cada pull request los *status checks* de proyecto y de *patch*; un check en rojo bloquea el merge. La lectura del cambio sigue en la revisión por pares de la [§1.4](#14-peer-review).

**Resultado al cierre del Sprint 3:** cobertura de `develop` de **92,53 %** (12.626 de 13.645 líneas, 309 archivos), por encima del umbral de 80 %. El detalle por servicio está en la [§2.5](#25-code-coverage-chart).

---

## 2. Evidencias de cierre sprint

Corte al cierre del Sprint 3 (SCRUM Sprint 3, 2–23 de noviembre de 2026). Fuente: tablero SOLV en Jira y Codecov.

### 2.1 Burndown chart

El Sprint 3 comprometió 55 puntos de historia en 28 historias de usuario y cerró con 0 puntos restantes.

<img width="100%" alt="Burndown-Chart-Solventa-cierre-Sprint-3" src="images/burndown-chart-cierre-sprint-3.png" />

| Fecha | Puntos completados | Puntos restantes |
| --- | ---: | ---: |
| 2 nov | 0 | 55 |
| 4 nov | 2 | 53 |
| 5 nov | 2 | 51 |
| 6 nov | 8 | 43 |
| 9 nov | 16 | 27 |
| 16 nov | 8 | 19 |
| 19 nov | 2 | 17 |
| 21 nov | 10 | 7 |
| 22 nov | 7 | 0 |

### 2.2 Velocity chart

Los tres sprints cerraron con lo planeado: 40, 35 y 55 puntos, 130 en total.

<img width="100%" alt="Velocity-Chart-Solventa-cierre-Sprint-3" src="images/velocity-chart-cierre-sprint-3.png" />

| Sprint | Puntos planeados | Puntos completados |
| --- | ---: | ---: |
| Sprint 1 | 40 | 40 |
| Sprint 2 | 35 | 35 |
| Sprint 3 | 55 | 55 |
| **Total** | **130** | **130** |

Velocidad promedio: 43,3 puntos por sprint.

### 2.3 Value chart

Valor de negocio acumulado: 100 de 100 puntos entregados al cierre del Sprint 3.

<img width="100%" alt="Business-Value-Chart-Solventa-cierre-Sprint-3" src="images/value-chart-cierre-sprint-3.png" />

| Sprint | Valor de negocio entregado | Acumulado |
| --- | ---: | ---: |
| Sprint 1 | 27 | 27 |
| Sprint 2 | 26 | 53 |
| Sprint 3 | 47 | 100 |

### 2.4 Release burndown chart

Puntos de historia restantes del release: 0 de 130 tras el cierre de los Sprints 1, 2 y 3.

<img width="100%" alt="Release-Burndown-Chart-Solventa-cierre-Sprint-3" src="images/release-burndown-chart-cierre-sprint-3.png" />

| Corte | Puntos restantes |
| --- | ---: |
| Inicio del release | 130 |
| Cierre Sprint 1 | 90 |
| Cierre Sprint 2 | 55 |
| Cierre Sprint 3 | 0 |

### 2.5 Code coverage chart

Cobertura de código de `develop` al cierre del Sprint 3: **92,53 %** (12.626 de 13.645 líneas cubiertas), según Codecov.

<img width="100%" alt="Code-Coverage-Chart-Solventa-cierre-Sprint-3" src="images/code-coverage-chart-cierre-sprint-3.png" />

La cobertura se mantuvo por encima del umbral de 80 % durante todo el Sprint 3. Bajó de 96,47 % al cierre del Sprint 2 a 92,53 % mientras el código medido creció en 2.730 líneas (de 10.915 a 13.645).

<img width="100%" alt="Cobertura-por-microservicio-Solventa-cierre-Sprint-3" src="images/code-coverage-por-servicio-cierre-sprint-3.png" />

16 de los 17 servicios de backend superan el 80 %. `ms-parametrico` queda en 79,77 %.

### 2.6 Retrospectiva

#### Lo que salió bien

- Se completaron los 55 puntos de historia comprometidos para el Sprint 3, y con ello los 130 puntos del release y los 100 puntos de valor de negocio.
- Se integraron 105 pull requests en el sprint, con flujos completos en los tres canales: socios de distribución por API, vida hipotecario, consentimiento y habeas data, ciclo de vida de pólizas, notificaciones por push y correo, billetera y prestadores.
- El circuito de eventos de R6 sobre MSK quedó funcionando en producción, y el proyecto ganó observabilidad con Prometheus y Grafana.
- La política de ramas quedó automatizada con `branch-flow-policy.yml`, por lo que GitFlow ya no depende solo de la revisión manual.
- La cobertura se mantuvo en 92,53 %, con 16 de 17 servicios de backend sobre el 80 %.
- Accesibilidad e internacionalización quedaron cerradas en web y Android, con validación automática con axe en el portal.

#### Lo que salió mal

- Las historias se movieron a *Finalizada* en bloque: 17 de los 55 puntos cambiaron de estado entre el 21 y el 22 de noviembre, aunque el código estaba integrado desde antes. El tablero no reflejó el avance real durante el sprint.
- `mobile-e2e.yml` terminó en rojo en 13 de 24 corridas sobre `develop`. Al ejecutarse después del merge, los fallos no bloquearon la integración y se detectaron tarde.
- 13 de 105 pull requests se fusionaron sin aprobación registrada en GitHub, y la carga de revisión quedó concentrada en dos integrantes (85 de 100 aprobaciones).
- `ms-parametrico` cerró con 79,77 % de cobertura, por debajo del umbral, y la cobertura global bajó 3,9 puntos frente al Sprint 2.
- Siguieron sin implementarse la aprobación manual antes de desplegar a producción, el análisis estático en el pipeline de PR y el `terraform plan` en PR, identificados desde el Sprint 1.

#### Acciones de mejora

- Mover cada historia de estado en Jira en el mismo momento en que su pull request se fusiona, para que el burndown refleje el avance diario.
- Ejecutar las pruebas instrumentadas de Android sobre el pull request, antes del merge, para que un fallo bloquee la integración.
- Aplicar la regla de aprobación obligatoria también a los administradores del repositorio y repartir las revisiones entre los cuatro integrantes.
- Subir la cobertura de `ms-parametrico` por encima del 80 % y revisar en cada PR los servicios con mayor número de líneas sin cubrir.
- Incorporar al pipeline un *gate* de aprobación manual para producción, análisis estático (ruff, ESLint, lint de Android) y `terraform plan` en PR.

---

## 3. Documentación del producto final

### 3.1 Documentación técnica del producto

La documentación técnica principal es [Documentación Técnica UX/UI](Documentacion-Tecnica-UX-UI). Es la referencia de diseño para construir los tres canales de Solventa, con el identificador exacto de cada frame en Figma:

| Sección | Contenido |
| --- | --- |
| [1. Guía de estilos](Documentacion-Tecnica-UX-UI#1-guía-de-estilos-design-tokens) | Design tokens: color, tipografía, espaciado, radios y elevación |
| [2. Catálogo de componentes UI](Documentacion-Tecnica-UX-UI#2-catálogo-de-componentes-ui) | Componentes reutilizables del design system |
| [3. Inventario de pantallas por plataforma](Documentacion-Tecnica-UX-UI#3-inventario-de-pantallas-por-plataforma) | Pantallas de la app Android, el portal web y el back-office |
| [4. Flujos de navegación](Documentacion-Tecnica-UX-UI#4-flujos-de-navegación) | Recorridos entre pantallas de cada canal |
| [5. Consideraciones técnicas](Documentacion-Tecnica-UX-UI#5-consideraciones-técnicas) | Decisiones de implementación de la interfaz |

Documentación técnica complementaria: diseño final de arquitectura aprobado, en la [Hoja de trabajo semana 8](Hoja-de-trabajo-semana-8).

| Sección | Contenido |
| --- | --- |
| [1.1.1 Modelo de contexto](Hoja-de-trabajo-semana-8#111-modelo-de-contexto) | Actores y sistemas externos con los que interactúa Solventa |
| [1.1.2 Vista funcional](Hoja-de-trabajo-semana-8#112-vista-funcional--modelo-de-componentes) | Modelo de componentes, tácticas por atributo de calidad y razonamiento de las decisiones |
| [1.1.3 Vista de despliegue](Hoja-de-trabajo-semana-8#113-vista-de-despliegue--aws) | Asignación de componentes a la infraestructura en AWS |
| [1.1.4 Vista de información](Hoja-de-trabajo-semana-8#114-vista-de-información) | Modelo de datos, flujo de control y estrategia de replicación |
| [1.1.5 Arquitectura del portal web](Hoja-de-trabajo-semana-8#115-arquitectura-del-portal-web-mvvm) | Arquitectura MVVM del portal web |
| [1.1.6 Arquitectura del cliente móvil](Hoja-de-trabajo-semana-8#116-arquitectura-del-cliente-móvil-android) | Arquitectura de la app Android |
| [1.2 Diseño detallado de arquitectura](Hoja-de-trabajo-semana-8#12-diseño-detallado-de-arquitectura) | Marco conceptual, modelos de referencia, estilos arquitectónicos y tácticas |
| [1.2.7 Patrones de diseño](Hoja-de-trabajo-semana-8#127-patrones-de-diseño-que-aterrizan-las-tácticas) | Patrones que aterrizan las tácticas, incluido BFF |
| [1.2.8 Trade-offs asumidos](Hoja-de-trabajo-semana-8#128-trade-offs-asumidos) | Compromisos aceptados en el diseño |
| [1.3 Resultados finales de experimentación](Hoja-de-trabajo-semana-8#13-resultados-finales-de-experimentación) | Evidencias de los experimentos y validación de las hipótesis de diseño |

### 3.2 Instructivo de usuario para el uso del producto

Los instructivos están organizados por canal. Los manuales del producto describen la aplicación construida con capturas reales; los manuales de prototipo documentan el diseño en Figma.

**Manuales del producto construido**

| Manual | Usuario | Contenido |
| --- | --- | --- |
| [Portal web](Manual-Usuario-Producto-Web) | Persona asegurada en navegador | Entrar, moverse por el portal, cotizar y ver la oferta, vida hipotecario, pólizas y avisos, billetera, prestadores y perfil |
| [App Android](Manual-Usuario-Producto-Movil) | Persona asegurada en teléfono | Empezar, inicio, oferta, emisión y rechazo, avisos de la póliza, reporte de siniestro y perfil |
| [Back-office](Manual-Usuario-Producto-Backoffice) | Asesor y operador | Acceso por rol, permisos, clientes y push, cotizar para un cliente, renovar, modificar o cancelar, prestadores y avisos |
| [Socios de distribución](Manual-Usuario-Socios) | Operador de Solventa y socio aliado | Alta, rotación y revocación de socios en el back-office; consulta del catálogo, cotización, reconsulta y originación hipotecaria por API |

**Manuales del prototipo**

| Manual | Usuario | Contenido |
| --- | --- | --- |
| [Portal web](Manual-Usuario-Cliente-Web) | Persona asegurada en navegador | Navegación, registro e inicio de sesión, cotización, emisión, pólizas, siniestros, pagos, crédito, perfil y accesibilidad |
| [App móvil](Manual-Usuario-Cliente-Movil) | Persona asegurada en teléfono | Permisos, navegación, registro, cotización, emisión, pólizas, siniestros, pagos, crédito, perfil y accesibilidad |
| [Back-office](Manual-Usuario-Backoffice) | Asesor y operador | Navegación, inicio de sesión, gestión de clientes, cotización y emisión, renovación y cancelación, cola de avisos y pagos |

---

## 4. Tablero del Proyecto

Tablero del Sprint 3 (SCRUM Sprint 3, 2–23 de noviembre de 2026): [SOLV — Backlog](https://uniandes-team-proyecto.atlassian.net/jira/software/projects/SOLV/boards/1/backlog?epics=visible)

Corte al cierre del Sprint 3 (22 de noviembre de 2026):

| Estado | Historias de usuario | Puntos de historia | Tareas |
| --- | ---: | ---: | ---: |
| Finalizada | 28 | 55 | 45 |
| En curso | 0 | 0 | 0 |
| Por hacer | 0 | 0 | 0 |
| **Total** | **28** | **55** | **45** |

**Asignación por integrante**

| Integrante | Historias de usuario | Tareas |
| --- | ---: | ---: |
| John Guerrero | 11 | 17 |
| Mauricio Rodriguez | 7 | 10 |
| Martin Romero | 6 | 9 |
| Juan Acevedo | 4 | 9 |
| **Total** | **28** | **45** |

---

## 5. Video con evidencias incluido funcionalidad

El video recorre el producto final y las evidencias de esta hoja de trabajo:

| Parte | Contenido |
| --- | --- |
| DevOps | Pull requests del Sprint 3 con revisión aprobada, política de ramas, ejecución de los workflows de prueba en GitHub Actions y reporte de Codecov |
| Cierre de sprint | Burndown, velocity, value, release burndown y cobertura del Sprint 3 |
| Portal web | Registro e inicio de sesión, cotización, oferta y emisión, vida hipotecario, pólizas y avisos, billetera y prestadores |
| App Android | Inicio, consentimiento de perfilamiento, cotización y emisión, avisos de la póliza y reporte de siniestro |
| Back-office | Gestión de clientes, cotización para un cliente, renovación y cancelación, avisos y administración de socios |
| Socios | Consulta del catálogo, cotización embebida y originación hipotecaria por API |
| Tablero | Sprint 3 cerrado en Jira con las 28 historias finalizadas |

---

## Control de versiones

| Versión | Fecha | Cambios | Autor |
| --- | --- | --- | --- |
| 1.0 | 2026-11-22 | Hoja de trabajo de la semana 7 del PF2 al cierre del Sprint 3: evidencias DevOps con peer review y revisión automática integrados (§1), evidencias de cierre de sprint con gráficas y retrospectiva (§2), documentación técnica e instructivos de usuario (§3), tablero (§4) y video (§5) | Mauricio Rodriguez |
