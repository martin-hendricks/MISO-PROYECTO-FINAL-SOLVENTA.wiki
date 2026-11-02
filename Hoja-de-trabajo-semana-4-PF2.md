# Hoja de trabajo semana 4 — Proyecto Final 2

| | |
| --- | --- |
| **Proyecto** | Solventa — Aseguradora digital |
| **Elaboración** | Juan Acevedo, John Guerrero, Mauricio Rodriguez, Martin Romero |
| **Versión** | 0.1 |
| **Insumos** | [Hoja de trabajo semana 3 (PF2)](Hoja-de-trabajo-semana-3-PF2) · [Plan de trabajo PF2 (semana 7)](Hoja-de-trabajo-semana-7#4-versión-inicial-del-plan-de-trabajo-proyecto-final-2) · [Lecciones aprendidas PF1](Lecciones-aprendidas-PF1) |

> **Estado: borrador.** Esta página recoge el esqueleto de entregables de la semana 4 del Proyecto Final 2 según la rúbrica, correspondiente a la semana 2 del Sprint 2. Se construye sobre la [semana 3](Hoja-de-trabajo-semana-3-PF2), documentando lo que cambió: `bff-web` ya desplegado end-to-end y el despliegue continuo extendido a los demás microservicios.

## Índice

- [Hoja de trabajo semana 4 — Proyecto Final 2](#hoja-de-trabajo-semana-4--proyecto-final-2)
  - [Índice](#índice)
  - [1. Configuración del ambiente de trabajo DevOps](#1-configuración-del-ambiente-de-trabajo-devops)
    - [1.1 Parametrización de integración continua / despliegue continuo](#11-parametrización-de-integración-continua--despliegue-continuo)
      - [1.1.1 Qué cambió desde la semana 3](#111-qué-cambió-desde-la-semana-3)
      - [1.1.2 `bff-web` desplegado end-to-end](#112-bff-web-desplegado-end-to-end)
      - [1.1.3 Despliegue continuo extendido a los demás microservicios](#113-despliegue-continuo-extendido-a-los-demás-microservicios)
      - [1.1.4 Qué sigue pendiente](#114-qué-sigue-pendiente)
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

> El ambiente DevOps descrito en la [semana 3](Hoja-de-trabajo-semana-3-PF2#1-configuración-del-ambiente-de-trabajo-devops) sigue vigente: GitHub Actions + Codecov, el monorepo con sus tres componentes, GitFlow, Terraform y Docker/ECR, con `deploy.yml` y `deploy-web.yml` ya en producción desde la semana 3. Esta sección documenta **solo lo que cambió** durante la semana 4 (semana 2 del Sprint 2): `bff-web` ya quedó conectado end-to-end y el despliegue continuo se extendió al resto de microservicios.

### 1.1 Parametrización de integración continua / despliegue continuo

| Criterio | Estado al cierre de la semana 3 | Estado al cierre de la semana 4 |
| --- | --- | --- |
| Integración continua (build, pruebas, cobertura) | ✅ | ✅ Sin cambios |
| Despliegue continuo del backend a EKS | ✅ `deploy.yml` en producción | ✅ Sin cambios |
| Despliegue continuo del frontend | ✅ `deploy-web.yml` en producción | ✅ Sin cambios |
| `bff-web` desplegado end-to-end | ⏳ En construcción (valores de Helm listos, sin conectar en producción) | ✅ Desplegado y conectado; la SPA deja de hablar directo con `api-socios`/`ms-cotizacion` |
| Despliegue continuo de los demás microservicios | ⏳ Parcial (solo los servicios cubiertos en la semana 3) | ✅ Extendido al resto de microservicios bajo `deploy.yml` |
| Aprobación manual para `main` | ⏳ Pendiente | ⏳ Pendiente, sin cambios |
| Análisis estático en el pipeline de PR | ⏳ Pendiente | ⏳ Pendiente, sin cambios |
| Validación de infraestructura (`terraform plan` en PR) | ⏳ Pendiente | ⏳ Pendiente, sin cambios |

#### 1.1.1 Qué cambió desde la semana 3

En el cierre de la [semana 3](Hoja-de-trabajo-semana-3-PF2#115-qué-sigue-pendiente), la brecha principal era `bff-web`: tenía archivo de valores de Helm y rutas versionadas bajo `/v1`, pero no estaba conectado en producción. Durante la semana 2 del Sprint 2 el equipo cerró esa brecha y, en paralelo, extendió la cobertura de `deploy.yml` a los microservicios que aún no se desplegaban automáticamente.

#### 1.1.2 `bff-web` desplegado end-to-end

- `bff-web` quedó registrado en el ALB mediante una entrada nueva en `var.alb_routes` del módulo `alb` de Terraform, siguiendo el mismo patrón que ya usan los demás servicios (`TargetGroupBinding`, sin `Ingress` propio).
- La SPA Angular dejó de apuntar directamente a `api-socios`/`ms-cotizacion`: ahora todo el tráfico del canal web entra por `bff-web`, consistente con el patrón BFF documentado en la arquitectura desde la semana 2.
- El workflow `deploy.yml` despliega `bff-web` con la misma matriz dinámica (`discover` → `deploy` → verificación de rollout → registro en el ALB) usada para los demás servicios, sin pasos adicionales.

#### 1.1.3 Despliegue continuo extendido a los demás microservicios

- Los microservicios que en la semana 3 todavía no tenían archivo de valores de Helm (`infra/k8s/values/<servicio>.yaml`) quedaron incorporados, por lo que el job `discover` de `deploy.yml` ya los detecta automáticamente en la matriz de despliegue.
- No se modificó la lógica del pipeline: la misma estrategia de la semana 3 (imagen única por commit, SHA como tag, rol OIDC, despliegue solo de lo que cambió) aplica ahora a todos los microservicios del monorepo.

#### 1.1.4 Qué sigue pendiente

| Brecha | Estado |
| --- | --- |
| Aprobación manual para `main` | Sigue pendiente desde la semana 2: `deploy.yml` y `deploy-web.yml` despliegan a `produccion` con el mismo disparador automático de push, sin *gate* de aprobación |
| Análisis estático en el pipeline de PR | Sigue pendiente (ruff, ESLint, lint de Android) |
| Validación de infraestructura (`terraform plan` en PR) | Sigue pendiente |

### 1.2 Sprint Backlog y asignación por integrante

Historias del Sprint 2 cargadas en el tablero: [SOLV — Backlog](https://uniandes-team-proyecto.atlassian.net/jira/software/projects/SOLV/boards/1/backlog?epics=visible)

Corte al cierre de la semana 4 (semana 2 del Sprint 2, 26 de octubre – 1 de noviembre de 2026):

> ⏳ **Pendiente de completar con el corte real del tablero de Jira.**

| Estado | Historias de usuario | Tareas |
| --- | --- | --- |
| Done | — | — |
| In Review | — | — |
| In Progress | — | — |
| To Do | — | — |

El detalle por integrante y la asignación completa se consultan directamente en el tablero de Jira enlazado arriba.

### 1.3 Commits / pull requests

- Actividad de commits de la semana (26 de octubre – 1 de noviembre de 2026):
https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/commits/develop?since=2026-10-26&until=2026-11-01

- Pull requests cerrados en la semana:
https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/pulls?q=is%3Apr+state%3Aclosed

El equipo mantiene la [convención de mensajes de commit](Hoja-de-trabajo-semana-2-PF2#13-commits--pull-requests) y la plantilla de Pull Request definidas desde la semana 2, sin cambios.

### 1.4 Flujo de trabajo y estrategia de versionamiento

Sin cambios respecto a la semana 3: GitFlow, convención de ramas, versionamiento semántico y reglas de protección de ramas siguen vigentes tal como se documentaron en [§1.4 de la semana 2](Hoja-de-trabajo-semana-2-PF2#14-flujo-de-trabajo-y-estrategia-de-versionamiento).

### 1.6 Peer review (opcional)

Sin cambios respecto a [§1.6 de la semana 2](Hoja-de-trabajo-semana-2-PF2#16-peer-review-opcional): toda historia requiere Pull Request hacia `develop` con al menos una aprobación de un integrante distinto del autor.

### 1.7 Revisión automática de código (opcional)

Sin cambios respecto a [§1.7 de la semana 2](Hoja-de-trabajo-semana-2-PF2#17-revisión-automática-de-código-opcional): Codecov sigue aplicando el umbral de 80 % por *flag* (`backend`, `web`, `mobile`) sobre el proyecto y el *patch* de cada Pull Request.

---

## 2. Evidencias de avance semanal

Corte al cierre de la semana 4 (semana 2 del Sprint 2, 1 de noviembre de 2026).

### 2.1 Burndown chart

Trabajo restante del Sprint 2. El sprint cerró con los 35 puntos de historia completados.

<img width="100%" alt="Burndown-Chart-Solventa-Sprint-2" src="images/Burndown-chart-sprint-2.png" />

### 2.2 Release burndown chart

Puntos de historia restantes del release: 55 después del cierre de los Sprints 1 y 2.

<img width="100%" alt="Release-Burndown-Chart-Solventa-Sprint-2" src="images/release-burndown-chart-sprint-2.png" />

### 2.3 Velocity chart

Sprints 1 y 2 cerrados: 75 puntos de historia completados.

<img width="100%" alt="Velocity-Chart-Solventa-Sprint-2" src="images/velocity-chart-sprint-2.png" />

### 2.4 Value chart

Valor de negocio acumulado: 53 de 53 puntos entregados al cierre del Sprint 2.

<img width="100%" alt="Business-Value-Chart-Solventa-Sprint-2" src="images/value-chart-sprint-2.png" />

### 2.5 Code coverage chart

Cobertura de código al cierre del Sprint 2: 96,47 % (10.530 de 10.915 líneas cubiertas).

<img width="100%" alt="Code-Coverage-Chart-Solventa-Sprint-2" src="images/Code-coverage-chart-sprint-2.jpeg" />

### 2.6 Retrospectiva

#### Lo que salió bien

- Se cerraron los flujos de punta a punta del portal web (registro, consentimiento, cotización, emisión con firma real y consulta de pólizas) apoyados en los contratos de los BFF definidos al inicio del sprint, lo que redujo la incertidumbre de integración identificada en el sprint 1.
- La cobertura de pruebas se mantuvo alta: el frontend web conserva el 100 % y los microservicios incorporan pruebas por cada regla de negocio nueva, escritas antes de la implementación.
- Los ajustes de dimensionamiento de infraestructura planteados en la retrospectiva anterior se ejecutaron (hotfixes de cuota de vCPU, tamaño de node groups y ambiente mínimo de ms-perfilamiento), bajando costos sin afectar los despliegues.
- Las migraciones de base de datos quedaron automatizadas en el despliegue (`run-migrations.sh` con registro en `schema_migrations`), por lo que los cambios de esquema se aplican de forma controlada en cada ambiente.
- Se completaron los 35 puntos de historia comprometidos para el Sprint 2.
- `bff-web` quedó desplegado y conectado end-to-end, centralizando el tráfico de la SPA.
- El despliegue continuo se extendió al resto de microservicios.
- Se mantuvo una cobertura de código de 96,47 % al cierre del sprint.

#### Lo que salió mal

- El ajuste de los Dockerfiles y de los recursos (CPU/memoria) de cada contenedor no se hizo en paralelo a medida que se construían los microservicios, sino que quedó como trabajo de cierre de sprint: varios servicios llegaron a la semana 4 sin su dimensionamiento de recursos afinado para desplegarse.
- La infraestructura (archivos de valores de Helm, entradas del ALB) no estaba alineada con el total de microservicios ya construidos en código: el job discover de deploy.yml solo despliega un servicio si existe su archivo de valores, y varios de los que ya estaban listos en código llegaron a la semana 3 sin ese archivo, teniendo que incorporarse recién en la semana 4.
- Esto se suma al sobredimensionamiento de infraestructura ya identificado en la retrospectiva del sprint 1, que seguía sin ajustarse del todo: el equipo construía microservicios más rápido de lo que alineaba su infraestructura y recursos de despliegue.
- Trabajar por separado los bff genero que no estuvieran alineados y un re-trabajo cuando cambiaban cosas en uno u el otro.

#### Acciones de mejora

- Actualizar el Sprint Backlog al cierre de cada semana con los estados, responsables y evidencias del tablero de Jira.
- Configurar un *gate* de aprobación manual antes de desplegar a producción desde `main`.
- Incorporar análisis estático y validación de infraestructura en el pipeline de Pull Requests.
- Mantener el seguimiento semanal de cobertura y revisar los módulos que concentran las líneas no cubiertas.

---



## Control de versiones

| Versión | Fecha | Cambios | Autor |
| --- | --- | --- | --- |
| 0.1 | 2026-10-31 | Creación de la hoja de trabajo de la semana 4 del PF2 a partir de la semana 3: `bff-web` desplegado end-to-end y despliegue continuo extendido al resto de microservicios (§1.1); Sprint Backlog y evidencias de avance (§2) pendientes de corte real | Juan Acevedo |
