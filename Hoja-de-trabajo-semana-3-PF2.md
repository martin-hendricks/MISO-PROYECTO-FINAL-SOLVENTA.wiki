# Hoja de trabajo semana 3 — Proyecto Final 2

| | |
| --- | --- |
| **Proyecto** | Solventa — Aseguradora digital |
| **Elaboración** | Juan Acevedo, John Guerrero, Mauricio Rodriguez, Martin Romero |
| **Versión** | 0.1 |
| **Insumos** | [Hoja de trabajo semana 2 (PF2)](Hoja-de-trabajo-semana-2-PF2) · [Plan de trabajo PF2 (semana 7)](Hoja-de-trabajo-semana-7#4-versión-inicial-del-plan-de-trabajo-proyecto-final-2) · [Lecciones aprendidas PF1](Lecciones-aprendidas-PF1) |

> **Estado: borrador.** Esta página recoge el esqueleto de entregables de la semana 3 del Proyecto Final 2 según la rúbrica, correspondiente a la semana 1 del Sprint 2. Se construye sobre la [semana 2](Hoja-de-trabajo-semana-2-PF2), documentando lo que cambió: despliegue continuo ya en marcha hacia AWS (backend a EKS, frontend a S3/CloudFront) y las evidencias de avance del Sprint 2.

## Índice

- [Hoja de trabajo semana 3 — Proyecto Final 2](#hoja-de-trabajo-semana-3--proyecto-final-2)
  - [Índice](#índice)
  - [1. Configuración del ambiente de trabajo DevOps](#1-configuración-del-ambiente-de-trabajo-devops)
    - [1.1 Parametrización de integración continua / despliegue continuo](#11-parametrización-de-integración-continua--despliegue-continuo)
      - [1.1.1 Qué cambió desde la semana 2](#111-qué-cambió-desde-la-semana-2)
      - [1.1.2 Despliegue continuo del backend (`deploy.yml`)](#112-despliegue-continuo-del-backend-deployyml)
      - [1.1.3 Despliegue continuo del frontend (`deploy-web.yml`)](#113-despliegue-continuo-del-frontend-deploy-webyml)
      - [1.1.4 Disparadores por rama, actualizado](#114-disparadores-por-rama-actualizado)
      - [1.1.5 Qué sigue pendiente](#115-qué-sigue-pendiente)
    - [1.2 Sprint Backlog y asignación por integrante](#12-sprint-backlog-y-asignación-por-integrante)
    - [1.3 Commits / pull requests](#13-commits--pull-requests)
    - [1.4 Flujo de trabajo y estrategia de versionamiento](#14-flujo-de-trabajo-y-estrategia-de-versionamiento)
    - [1.6 Peer review (opcional)](#16-peer-review-opcional)
    - [1.7 Revisión automática de código (opcional)](#17-revisión-automática-de-código-opcional)
  - [2. Evidencias de avance semanal](#2-evidencias-de-avance-semanal)
    - [2.1 Burndown chart](#21-burndown-chart)
    - [2.2 Velocity chart](#22-velocity-chart)
    - [2.3 Value chart](#23-value-chart)
  - [Control de versiones](#control-de-versiones)

---

## 1. Configuración del ambiente de trabajo DevOps

> El ambiente DevOps descrito en la [semana 2](Hoja-de-trabajo-semana-2-PF2#1-configuración-del-ambiente-de-trabajo-devops) sigue vigente: GitHub Actions + Codecov, el monorepo con sus tres componentes, GitFlow, Terraform y Docker/ECR. Esta sección documenta **solo lo que cambió** durante la semana 3 (semana 1 del Sprint 2): el despliegue continuo, que en la semana 2 estaba descrito como plan, ya está implementado y en ejecución.

### 1.1 Parametrización de integración continua / despliegue continuo

| Criterio | Estado al cierre de la semana 2 | Estado al cierre de la semana 3 |
| --- | --- | --- |
| Integración continua (build, pruebas, cobertura) | ✅ | ✅ Sin cambios |
| Despliegue continuo del backend a EKS | ⏳ Planeado | ✅ Workflow [`deploy.yml`](https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/blob/develop/.github/workflows/deploy.yml) en producción |
| Despliegue continuo del frontend | ⏳ No contemplado aún | ✅ Workflow [`deploy-web.yml`](https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/blob/develop/.github/workflows/deploy-web.yml): build Angular → S3 → invalidación de CloudFront |
| Rol de despliegue por OIDC | ⏳ Plan | ✅ `ACTIONS_CD_ROLE_ARN`, creado por el módulo `github_actions_cd` de Terraform |
| Registro en el ALB (backend) | ⏳ Plan | ✅ `TargetGroupBinding` vía Kubernetes, sin Ingress de ALB propio |
| Migraciones de base de datos automatizadas | ⏳ Plan | ✅ Job de Kubernetes por servicio, disparado después de cada `helm upgrade` |

#### 1.1.1 Qué cambió desde la semana 2

En el cierre de la [semana 2](Hoja-de-trabajo-semana-2-PF2#118-despliegue-continuo-estado-y-plan), el despliegue continuo era una brecha documentada con un plan de cuatro reglas (imagen única, SHA por despliegue, sin llaves de AWS, despliegue solo de lo que cambió) pero sin ejecutar. Durante el Sprint 2 el equipo implementó ese plan en dos workflows nuevos:

- **`deploy.yml`**: construye, publica en ECR y despliega a EKS cada microservicio y BFF que cambió, incluyendo migraciones de base de datos y registro en el ALB.
- **`deploy-web.yml`**: construye el portal Angular con la URL real del API Gateway inyectada en build time, lo publica en el bucket S3 de la SPA e invalida CloudFront.

Las cuatro reglas de la estrategia planteada en la semana 2 se mantienen intactas en la implementación: la imagen que despliega `deploy.yml` es la misma que ya pasó por `docker-images.yml`/`backend-unit-tests.yml`, se etiqueta con el SHA del commit, el workflow asume un rol de IAM por OIDC (`ACTIONS_CD_ROLE_ARN`, sin llaves de AWS en el repositorio) y solo se construyen y despliegan los servicios con `Dockerfile` y archivo de valores de Helm.

#### 1.1.2 Despliegue continuo del backend (`deploy.yml`)

```mermaid
flowchart LR
  PUSH["Push a develop o main<br/>apps/backend/**"] --> DISC["discover:<br/>escanea Dockerfiles y arma la matrix"]
  DISC --> BOOT["bootstrap:<br/>namespace + ClusterSecretStore"]
  BOOT --> DEPLOY["deploy (matrix por servicio):<br/>build → push ECR → helm upgrade"]
  DEPLOY --> MIG["Migraciones de BD<br/>Job de Kubernetes, si aplica"]
  MIG --> ROLL["Verificar rollout"]
  ROLL --> TG["register-target-groups:<br/>TargetGroupBinding al ALB"]
```

| Job | Qué hace | Detalle |
| --- | --- | --- |
| `discover` | Arma dinámicamente la matrix de servicios a desplegar | Escanea `apps/backend/*/Dockerfile`; incluye un servicio solo si también existe `infra/k8s/values/<servicio>.yaml` y no está en la lista de arquetipos (`ms-arquetipo`, `bff-arquetipo`) |
| `bootstrap` | Prepara recursos de clúster que deben existir antes de desplegar | Crea el namespace `solventa` y el `ClusterSecretStore` si faltan |
| `deploy` | Construye, publica y despliega cada servicio de la matrix | `docker build --target runtime` → `docker push` a ECR con tag `github.sha` → `helm upgrade --install --timeout 3m` |
| Migraciones | Aplica el esquema SQL antes de dar por sano el despliegue | Job de Kubernetes aparte (no un *init container*, para no correr en paralelo con varias réplicas); espera a que el `ExternalSecret` de la base de datos esté listo, aplica el ConfigMap con los scripts y bloquea el pipeline si la migración falla |
| Verificar rollout | Confirma que el `Deployment` quedó sano | `kubectl rollout status --timeout=120s` |
| `register-target-groups` | Conecta los pods nuevos al ALB existente | `TargetGroupBinding` de AWS Load Balancer Controller, resolviendo el ARN del target group por nombre; **no** usa un `Ingress` de Kubernetes porque crearía un ALB propio, desconectado del que ya provisiona Terraform y al que apunta el API Gateway |

**Decisión registrada en el pipeline:** `ms-cotizacion` dejó de tener target group en el ALB — el canal web entra únicamente por `bff-web`, que le habla por DNS interno del clúster. Esto es consistente con el patrón BFF que ya documentaba la arquitectura.

#### 1.1.3 Despliegue continuo del frontend (`deploy-web.yml`)

```mermaid
flowchart LR
  PUSH["Push a develop o main<br/>apps/web/**"] --> RES["Resolver bucket, distribución<br/>y URL del API Gateway por nombre/tag"]
  RES --> INJ["Inyectar la URL del API Gateway<br/>en api-base-url.ts"]
  INJ --> BUILD["pnpm build<br/>(producción)"]
  BUILD --> S3["aws s3 sync --delete<br/>al bucket de la SPA"]
  S3 --> CF["Invalidar caché de CloudFront"]
```

| Paso | Qué resuelve | Por qué |
| --- | --- | --- |
| Resolver bucket / distribución / API | Busca el bucket S3, la distribución de CloudFront y el endpoint del API Gateway por prefijo, *comment* y nombre | El estado de Terraform es local y no está accesible desde CI; el bucket además lleva un sufijo aleatorio (`random_id`) |
| Inyectar la URL del API Gateway | Reemplaza en build time el valor fijo `/web` del `InjectionToken` de `api-base-url.ts` por la URL real + `/v1` | El API Gateway cambia de URL en cada `terraform apply`/`destroy`, así que ese valor nunca puede quedar *commiteado* |
| `pnpm build` | Compila la SPA Angular de producción | — |
| Publicar en S3 | `aws s3 sync dist/solventa-web/browser ... --delete` | `--delete` limpia los archivos hasheados de builds anteriores, dado que `angular.json` usa `outputHashing: "all"` |
| Invalidar CloudFront | `aws cloudfront create-invalidation --paths "/*"` | Para que el cambio se vea de inmediato, sin esperar el TTL de caché |

#### 1.1.4 Disparadores por rama, actualizado

| Evento | Backend (`deploy.yml`) | Frontend (`deploy-web.yml`) |
| --- | --- | --- |
| PR hacia `develop` | Ninguno; solo integración continua | Ninguno; solo integración continua |
| Push a `develop` | Build, push a ECR, `helm upgrade` y registro en el ALB del ambiente `desarrollo` | Build, publicación en S3 e invalidación de CloudFront del ambiente `desarrollo` |
| Push a `main` | Igual flujo, contra el ambiente `produccion` de GitHub | Igual flujo, contra el ambiente `produccion` de GitHub |
| Manual (`workflow_dispatch`) | Disponible para validar el pipeline sin depender de un commit en `apps/backend/` | Disponible para forzar una republicación del portal |

El ambiente de GitHub (`desarrollo` o `produccion`) se selecciona automáticamente según la rama (`github.ref_name == 'main'`), reutilizando el mismo rol `ACTIONS_CD_ROLE_ARN` definido por Terraform.

#### 1.1.5 Qué sigue pendiente

| Brecha | Estado |
| --- | --- |
| `bff-web` desplegado end-to-end | En construcción durante el Sprint 2: ya tiene archivo de valores de Helm (`infra/k8s/values/bff-web.yaml`) y rutas versionadas bajo `/v1`; falta conectarlo en producción para que la SPA deje de hablar directo con `api-socios`/`ms-cotizacion` |
| Entrada del ALB para `bff-web` | Requiere una entrada nueva en `var.alb_routes` del módulo `alb` de Terraform |
| Aprobación manual para `main` | El plan de la semana 2 contemplaba una aprobación manual al etiquetar versión; hoy `deploy.yml` y `deploy-web.yml` despliegan a `produccion` con el mismo disparador automático de push, sin *gate* de aprobación todavía |
| Análisis estático en el pipeline de PR | Seguía pendiente en la semana 2 (ruff, ESLint, lint de Android) y continúa pendiente |
| Validación de infraestructura (`terraform plan` en PR) | Pendiente |

### 1.2 Sprint Backlog y asignación por integrante

Historias del Sprint 2 cargadas en el tablero: [SOLV — Backlog](https://uniandes-team-proyecto.atlassian.net/jira/software/projects/SOLV/boards/1/backlog?epics=visible)

Corte al cierre de la semana 3 (semana 1 del Sprint 2, 19–25 de octubre de 2026):

| Estado | Historias de usuario | Tareas |
| --- | --- | --- |
| Done | 1 | 3 |
| In Review | 2 | — |
| In Progress | 4 | — |
| To Do | 6 | 9 |

El detalle por integrante y la asignación completa se consultan directamente en el tablero de Jira enlazado arriba.

### 1.3 Commits / pull requests

- Actividad de commits de la semana (19–25 de octubre de 2026):
https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/commits/develop?since=2026-10-18&until=2026-10-25

- Pull requests cerrados en la semana:
https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/pulls?q=is%3Apr+state%3Aclosed

El equipo mantiene la [convención de mensajes de commit](Hoja-de-trabajo-semana-2-PF2#13-commits--pull-requests) y la plantilla de Pull Request definidas desde la semana 2, sin cambios.

### 1.4 Flujo de trabajo y estrategia de versionamiento

Sin cambios respecto a la semana 2: GitFlow, convención de ramas, versionamiento semántico y reglas de protección de ramas siguen vigentes tal como se documentaron en [§1.4 de la semana 2](Hoja-de-trabajo-semana-2-PF2#14-flujo-de-trabajo-y-estrategia-de-versionamiento).

### 1.6 Peer review (opcional)

Sin cambios respecto a [§1.6 de la semana 2](Hoja-de-trabajo-semana-2-PF2#16-peer-review-opcional): toda historia requiere Pull Request hacia `develop` con al menos una aprobación de un integrante distinto del autor.

### 1.7 Revisión automática de código (opcional)

Sin cambios respecto a [§1.7 de la semana 2](Hoja-de-trabajo-semana-2-PF2#17-revisión-automática-de-código-opcional): Codecov sigue aplicando el umbral de 80 % por *flag* (`backend`, `web`, `mobile`) sobre el proyecto y el *patch* de cada Pull Request.

---

## 2. Evidencias de avance semanal

### 2.1 Burndown chart

Sprint 2 (18 de octubre – 1 de noviembre de 2026), corte al 25 de octubre de 2026: de 35 puntos planeados quedan 24 por completar. La línea de trabajo restante se mantiene por encima de la guía de quemado ideal.

<img width="100%" alt="Burndown-Chart-Solventa-Sprint-2" src="images/charts/burndown-chart-semana-3.png" />

### 2.2 Velocity chart

Puntos de historia por semana. Sprint 1 cerrado y semana 1 del Sprint 2: 57 puntos completados.

<img width="100%" alt="Velocity-Chart-Solventa-Semana-3" src="images/charts/velocity-chart-semana-3.png" />

### 2.3 Value chart

Valor de negocio acumulado sobre 100 puntos. A la semana 3: 40 de 40 puntos entregados.

<img width="100%" alt="Business-Value-Chart-Solventa-Semana-3" src="images/charts/business-value-chart-semana-3.png" />

---

## Control de versiones

| Versión | Fecha | Cambios | Autor |
| --- | --- | --- | --- |
| 0.1 | 2026-10-25 | Creación de la hoja de trabajo de la semana 3 del PF2 a partir de la semana 2: despliegue continuo de backend y frontend ya en marcha (§1.1), estado del Sprint Backlog (§1.2) y evidencias de avance semanal (§2) | Juan Acevedo |
