# Hoja de trabajo semana 5 — Proyecto Final 2

| | |
| --- | --- |
| **Proyecto** | Solventa — Aseguradora digital |
| **Elaboración** | Juan Acevedo, John Guerrero, Mauricio Rodriguez, Martin Romero |
| **Versión** | 0.1 |
| **Insumos** | [Hoja de trabajo semana 4 (PF2)](Hoja-de-trabajo-semana-4-PF2) · [Plan de trabajo PF2 (semana 7)](Hoja-de-trabajo-semana-7#4-versión-inicial-del-plan-de-trabajo-proyecto-final-2) · [Lecciones aprendidas PF1](Lecciones-aprendidas-PF1) |

> **Estado: borrador.** Esta página recoge el esqueleto de entregables de la semana 5 del Proyecto Final 2 según la rúbrica, correspondiente al Sprint 3. Se construye sobre la [semana 4](Hoja-de-trabajo-semana-4-PF2), documentando lo que cambió: el ambiente DevOps sigue vigente sin cambios (las brechas de aprobación manual, análisis estático y `terraform plan` en PR siguen pendientes), y el equipo cerró el recorrido R6 (ciclo de vida de pólizas, avisos de vencimiento y notificaciones push, reportes al regulador/reaseguradora y analítica) con tres microservicios nuevos desplegados: `notificaciones`, `outbox-relay` y `analitica`.

## Índice

- [Hoja de trabajo semana 5 — Proyecto Final 2](#hoja-de-trabajo-semana-5--proyecto-final-2)
  - [Índice](#índice)
  - [1. Configuración del ambiente de trabajo DevOps](#1-configuración-del-ambiente-de-trabajo-devops)
    - [1.1 Parametrización de integración continua / despliegue continuo](#11-parametrización-de-integración-continua--despliegue-continuo)
      - [1.1.1 Qué cambió desde la semana 4](#111-qué-cambió-desde-la-semana-4)
      - [1.1.2 Tres microservicios nuevos incorporados al despliegue continuo](#112-tres-microservicios-nuevos-incorporados-al-despliegue-continuo)
      - [1.1.3 Qué sigue pendiente](#113-qué-sigue-pendiente)
    - [1.2 Sprint Backlog y asignación por integrante](#12-sprint-backlog-y-asignación-por-integrante)
    - [1.3 Commits / pull requests](#13-commits--pull-requests)
    - [1.4 Flujo de trabajo y estrategia de versionamiento](#14-flujo-de-trabajo-y-estrategia-de-versionamiento)
    - [1.6 Peer review (opcional)](#16-peer-review-opcional)
    - [1.7 Revisión automática de código (opcional)](#17-revisión-automática-de-código-opcional)
  - [2. Evidencias de avance semanal](#2-evidencias-de-avance-semanal)
    - [2.1 Burndown chart](#21-burndown-chart)
    - [2.2 Release burndown chart](#22-release-burndown-chart)
    - [2.3 Velocity chart](#23-velocity-chart)
    - [2.4 Value chart](#24-value-chart)
    - [2.5 Code coverage chart](#25-code-coverage-chart)
    - [2.6 Retrospectiva](#26-retrospectiva)
      - [Lo que salió bien](#lo-que-salió-bien)
      - [Lo que salió mal](#lo-que-salió-mal)
      - [Acciones de mejora](#acciones-de-mejora)
  - [Control de versiones](#control-de-versiones)

---

## 1. Configuración del ambiente de trabajo DevOps

> El ambiente DevOps descrito en la [semana 4](Hoja-de-trabajo-semana-4-PF2#1-configuración-del-ambiente-de-trabajo-devops) sigue vigente: GitHub Actions + Codecov, el monorepo con sus tres componentes, GitFlow, Terraform y Docker/ECR, con `deploy.yml` y `deploy-web.yml` en producción desde la semana 3 y `bff-web` desplegado end-to-end desde la semana 4. Esta sección documenta **solo lo que cambió** durante la semana 5 (Sprint 3): tres microservicios nuevos (`notificaciones`, `outbox-relay`, `analitica`) quedaron incorporados al mismo pipeline de despliegue continuo, sin cambios en su lógica.

### 1.1 Parametrización de integración continua / despliegue continuo

| Criterio | Estado al cierre de la semana 4 | Estado al cierre de la semana 5 |
| --- | --- | --- |
| Integración continua (build, pruebas, cobertura) | ✅ | ✅ Sin cambios |
| Despliegue continuo del backend a EKS | ✅ | ✅ Sin cambios |
| Despliegue continuo del frontend | ✅ | ✅ Sin cambios |
| `bff-web` desplegado end-to-end | ✅ | ✅ Sin cambios |
| Despliegue continuo de los demás microservicios | ✅ Extendido al resto de microservicios existentes | ✅ Extendido automáticamente a los 3 microservicios nuevos del Sprint 3 (`notificaciones`, `outbox-relay`, `analitica`) en cuanto se les agregó `Dockerfile` + archivo de valores de Helm |
| Aprobación manual para `main` | ⏳ Pendiente | ⏳ Pendiente, sin cambios |
| Análisis estático en el pipeline de PR | ⏳ Pendiente | ⏳ Pendiente, sin cambios |
| Validación de infraestructura (`terraform plan` en PR) | ⏳ Pendiente | ⏳ Pendiente, sin cambios |

#### 1.1.1 Qué cambió desde la semana 4

En el cierre de la [semana 4](Hoja-de-trabajo-semana-4-PF2#114-qué-sigue-pendiente), el pipeline de despliegue continuo ya cubría `bff-web` end-to-end y todos los microservicios existentes. Durante el Sprint 3 el equipo construyó el recorrido **R6 (ciclo de vida de pólizas, avisos de vencimiento, notificaciones push y reportes al regulador/reaseguradora)**, que introdujo tres servicios de backend completamente nuevos. Ninguno de los tres requirió cambios en la lógica de `deploy.yml`: el job `discover` ya los detecta automáticamente en cuanto existen su `Dockerfile` y su archivo de valores de Helm, el mismo mecanismo documentado desde la semana 3.

#### 1.1.2 Tres microservicios nuevos incorporados al despliegue continuo

| Servicio | Responsabilidad | Integración con el resto del sistema |
| --- | --- | --- |
| `notificaciones` | Consume eventos de dominio (`PolizaEmitida/Renovada/Modificada/Cancelada/PorVencer`) desde `BusEventos` (MSK) y los traduce en notificaciones idempotentes por canal (push); expone API para registrar dispositivos y consultar notificaciones por usuario | Consumidor Kafka (IAM/OAUTHBEARER) + adaptador de push (stub determinista; FCM/APNs real queda listo para conectar cuando existan credenciales) |
| `outbox-relay` | Publica a `BusEventos` los eventos pendientes del patrón *outbox* de los microservicios productores (`SELECT ... FOR UPDATE SKIP LOCKED` por esquema, una transacción por lote) | Productor Kafka; cierra el ciclo "evento en base de datos → evento publicado" que antes dependía de un publicador por servicio |
| `analitica` | Consume el mismo `BusEventos` y agrega métricas de ciclo de vida de pólizas por tipo/fecha, idempotente por `evento_id` | Expuesto al back-office vía `bff-web` (`GET /operador/metricas`), ya que los servicios `ms-*` internos no tienen ruta propia en el ALB |

- Los tres siguieron el mismo patrón hexagonal que el resto del backend (generados desde `ms-arquetipo`), con su propio `infra/k8s/values/<servicio>.yaml`, por lo que quedaron dentro de la matriz dinámica de `deploy.yml` sin pasos adicionales.
- `HU-67` (avisos de vencimiento automáticos) agregó además un `CronJob` real de Kubernetes que ejecuta el job `python -m app.jobs.avisos_vencimiento` de `ms-polizas` de forma periódica, cerrando el ciclo `ms-polizas → outbox-relay → notificaciones` sin depender de que alguien llame el endpoint manualmente.
- Se encontró y corrigió un bug de infraestructura repetido en dos de los servicios nuevos: `infra/k8s/values/notificaciones.yaml` y `infra/k8s/values/analitica.yaml` tenían `externalSecrets.habilitado: false`, por lo que ninguno de los dos iba a recibir el secreto de verificación de JWT en producción y cualquier llamada autenticada habría fallado con 500; corregido en ambos antes de desplegar.

#### 1.1.3 Qué sigue pendiente

| Brecha | Estado |
| --- | --- |
| Aprobación manual para `main` | Sigue pendiente desde la semana 3: `deploy.yml` y `deploy-web.yml` despliegan a `produccion` con el mismo disparador automático de push, sin *gate* de aprobación |
| Análisis estático en el pipeline de PR | Sigue pendiente (ruff, ESLint, lint de Android) |
| Validación de infraestructura (`terraform plan` en PR) | Sigue pendiente |

### 1.2 Sprint Backlog y asignación por integrante

Historias del Sprint 3 cargadas en el tablero: [SOLV — Backlog](https://uniandes-team-proyecto.atlassian.net/jira/software/projects/SOLV/boards/1/backlog?epics=visible)

Corte al cierre de la semana 5 (Sprint 3, 2–8 de noviembre de 2026):

> ⏳ **Pendiente de completar con el corte real del tablero de Jira.**

| Estado | Historias de usuario | Tareas |
| --- | --- | --- |
| Done | — | — |
| In Review | — | — |
| In Progress | — | — |
| To Do | — | — |

El detalle por integrante y la asignación completa se consultan directamente en el tablero de Jira enlazado arriba.

### 1.3 Commits / pull requests

- Actividad de commits de la semana (2–8 de noviembre de 2026):
https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/commits/develop?since=2026-11-02&until=2026-11-08

- Pull requests cerrados en la semana:
https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/pulls?q=is%3Apr+state%3Aclosed

El equipo mantiene la [convención de mensajes de commit](Hoja-de-trabajo-semana-2-PF2#13-commits--pull-requests) y la plantilla de Pull Request definidas desde la semana 2, sin cambios.

### 1.4 Flujo de trabajo y estrategia de versionamiento

Sin cambios respecto a la semana 4: GitFlow, convención de ramas, versionamiento semántico y reglas de protección de ramas siguen vigentes tal como se documentaron en [§1.4 de la semana 2](Hoja-de-trabajo-semana-2-PF2#14-flujo-de-trabajo-y-estrategia-de-versionamiento).

### 1.6 Peer review (opcional)

Sin cambios respecto a [§1.6 de la semana 2](Hoja-de-trabajo-semana-2-PF2#16-peer-review-opcional): toda historia requiere Pull Request hacia `develop` con al menos una aprobación de un integrante distinto del autor.

### 1.7 Revisión automática de código (opcional)

Sin cambios respecto a [§1.7 de la semana 2](Hoja-de-trabajo-semana-2-PF2#17-revisión-automática-de-código-opcional): Codecov sigue aplicando el umbral de 80 % por *flag* (`backend`, `web`, `mobile`) sobre el proyecto y el *patch* de cada Pull Request. Los tres microservicios nuevos quedaron incorporados bajo el *flag* `backend` sin configuración adicional.

---

## 2. Evidencias de avance semanal

Corte al cierre de la semana 5 (Sprint 3).

> ⏳ **Gráficas pendientes de generar con el corte real del tablero de Jira y de Codecov al cierre del Sprint 3.**

### 2.1 Burndown chart

⏳ Pendiente.

### 2.2 Release burndown chart

⏳ Pendiente.

### 2.3 Velocity chart

⏳ Pendiente.

### 2.4 Value chart

⏳ Pendiente.

### 2.5 Code coverage chart

⏳ Pendiente.

### 2.6 Retrospectiva

#### Lo que salió bien

- Se cerró el recorrido R6 de punta a punta: ciclo de vida de pólizas (renovar, modificar coberturas, cancelar, autoservicio), avisos de vencimiento por web y móvil con notificaciones push reales (adaptador stub mientras no existan credenciales de FCM/APNs), y reportes al regulador y a la reaseguradora.
- Se incorporaron tres microservicios nuevos (`notificaciones`, `outbox-relay`, `analitica`) siguiendo el mismo patrón hexagonal y de despliegue continuo ya validado, sin necesidad de tocar la lógica de `deploy.yml`.
- Se reconcilió el alcance contra el trabajo ya mergeado en `develop` (PRs de renovar/cancelar, avisos de vigencia móvil y preferencia de renovación automática) antes de construir, evitando reimplementar funcionalidad existente.
- Varios bugs reales se encontraron y corrigieron antes de llegar a producción: precedencia de rutas en FastAPI que devolvía 404 en dos BFF distintos, un cálculo de fecha en hora local en vez de UTC, el campo `estado` de una notificación que nunca reflejaba el resultado real del despacho, y el secreto de JWT deshabilitado en dos servicios nuevos.
- Las pruebas de integración contra una base de datos Postgres real (no solo dobles en memoria) confirmaron el comportamiento del patrón *outbox* (`FOR UPDATE SKIP LOCKED`, atomicidad del lote) antes de desplegarlo.

#### Lo que salió mal

- Dos servicios nuevos (`notificaciones` y `analitica`) llegaron a la semana con el mismo error de configuración (`externalSecrets.habilitado: false`), repitiendo un problema que ya se había corregido una vez; la plantilla de valores de Helm para servicios nuevos no incorporó el ajuste como valor por defecto.
- El back-office cambió de número de secciones dos veces en el mismo sprint (reportes, luego métricas) y en ambos casos aparecieron pruebas que seguían afirmando el número anterior de secciones, rompiendo escenarios ajenos al cambio.
- Construir varias historias en paralelo sobre el mismo árbol de código (web, móvil, BFF) sigue generando puntos de colisión previsibles (`main.py`, `app.routes.ts`, archivos de i18n, navegación móvil) que se resuelven caso por caso en cada integración en lugar de prevenirse con anticipación.

#### Acciones de mejora

- Agregar `externalSecrets.habilitado: true` como valor por defecto en la plantilla de Helm (`infra/k8s/values/`) usada para dar de alta un microservicio nuevo, en vez de depender de que cada autor lo recuerde.
- Cuando un cambio modifica el número de secciones o pasos de un flujo ya cubierto por pruebas, incluir en el mismo commit una búsqueda explícita de las aserciones que dependen de ese número.
- Actualizar el Sprint Backlog al cierre de cada semana con los estados, responsables y evidencias del tablero de Jira.
- Configurar un *gate* de aprobación manual antes de desplegar a producción desde `main`.
- Incorporar análisis estático y validación de infraestructura en el pipeline de Pull Requests.

---

## Control de versiones

| Versión | Fecha | Cambios | Autor |
| --- | --- | --- | --- |
| 0.1 | 2026-11-07 | Creación de la hoja de trabajo de la semana 5 del PF2 a partir de la semana 4: cierre del recorrido R6 y tres microservicios nuevos (`notificaciones`, `outbox-relay`, `analitica`) incorporados al despliegue continuo (§1.1); Sprint Backlog y evidencias de avance (§2) pendientes de corte real | Juan Acevedo |
