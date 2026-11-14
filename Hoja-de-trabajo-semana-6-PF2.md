# Hoja de trabajo semana 6 — Proyecto Final 2

| | |
| --- | --- |
| **Proyecto** | Solventa — Aseguradora digital |
| **Elaboración** | Juan Acevedo, John Guerrero, Mauricio Rodriguez, Martin Romero |
| **Versión** | 0.1 |
| **Insumos** | [Hoja de trabajo semana 5 (PF2)](Hoja-de-trabajo-semana-5-PF2) · [Plan de trabajo PF2 (semana 7)](Hoja-de-trabajo-semana-7#4-versión-inicial-del-plan-de-trabajo-proyecto-final-2) · [Lecciones aprendidas PF1](Lecciones-aprendidas-PF1) |

> **Estado: borrador.** Esta página recoge el esqueleto de entregables de la semana 6 del Proyecto Final 2 según la rúbrica, correspondiente al Sprint 3 (SCRUM Sprint 3, 2–23 de noviembre de 2026). Se construye sobre la [semana 5](Hoja-de-trabajo-semana-5-PF2): el ambiente DevOps sigue vigente sin cambios en su diseño (las brechas de aprobación manual, análisis estático y `terraform plan` en PR siguen pendientes), y el equipo avanzó en observabilidad (Prometheus + Grafana), consentimiento de perfilamiento en los tres canales, ajuste competitivo de la oferta de vida hipotecario, el cierre del circuito MSK/BusEventos de R6 en producción y la gestión de clientes real en el back-office.

## Índice

- [Hoja de trabajo semana 6 — Proyecto Final 2](#hoja-de-trabajo-semana-6--proyecto-final-2)
  - [Índice](#índice)
  - [1. Avance en el ambiente de trabajo DevOps](#1-avance-en-el-ambiente-de-trabajo-devops)
    - [1.1 Qué cambió desde la semana 5](#11-qué-cambió-desde-la-semana-5)
    - [1.2 Commits / pull requests](#12-commits--pull-requests)
    - [1.3 Flujo de trabajo y estrategia de versionamiento](#13-flujo-de-trabajo-y-estrategia-de-versionamiento)
    - [1.4 Ejecución de pruebas](#14-ejecución-de-pruebas)
    - [1.6 Peer review (opcional)](#16-peer-review-opcional)
    - [1.7 Revisión automática de código (opcional)](#17-revisión-automática-de-código-opcional)
  - [2. Evidencias de avance semanal](#2-evidencias-de-avance-semanal)
    - [2.1 Burndown chart](#21-burndown-chart)
    - [2.2 Velocity chart](#22-velocity-chart)
    - [2.3 Value chart](#23-value-chart)
  - [3. Tablero del Proyecto](#3-tablero-del-proyecto)
  - [4. Video con evidencias](#4-video-con-evidencias)
  - [Control de versiones](#control-de-versiones)

---

## 1. Avance en el ambiente de trabajo DevOps

> El ambiente DevOps descrito desde la [semana 2](Hoja-de-trabajo-semana-2-PF2#1-configuración-del-ambiente-de-trabajo-devops) sigue vigente sin cambios de diseño: GitHub Actions + Codecov, el monorepo con sus tres componentes, GitFlow, Terraform y Docker/ECR, con `deploy.yml`/`deploy-web.yml` en producción desde la semana 3 y la matriz dinámica de despliegue cubriendo todos los microservicios (incluidos los tres nuevos de la semana 5) desde entonces. Esta sección documenta lo que cambió en el *uso* de ese ambiente durante la semana 6: volumen de integración (commits/PR), afinamiento de infraestructura y un nuevo componente de observabilidad.

### 1.1 Qué cambió desde la semana 5

| Criterio | Estado al cierre de la semana 5 | Estado al cierre de la semana 6 |
| --- | --- | --- |
| Integración continua (build, pruebas, cobertura) | ✅ | ✅ Sin cambios |
| Despliegue continuo del backend a EKS | ✅ | ✅ Sin cambios |
| Despliegue continuo del frontend | ✅ | ✅ Sin cambios |
| Despliegue continuo de todos los microservicios (incluido R6) | ✅ | ✅ Sin cambios en la lógica del pipeline |
| Circuito MSK/BusEventos de R6 en producción | ⏳ `outbox-relay` desplegado, pendiente de verificar el publicador/consumidor reales contra MSK | ✅ Cerrado: puerto SASL/IAM (9098) abierto en el security group, `TokenProvider` corregido (hereda de `AbstractTokenProvider`), contexto TLS explícito en los clientes `aiokafka`, permisos de ECR/MSK habilitados para `outbox-relay` y provisión de `BusEventos` vía Job de una sola ejecución |
| Observabilidad | ⏳ No contemplada | ✅ Stack de Prometheus + Grafana desplegado; `bff-web`/`bff-movil` instrumentados con métricas de negocio |
| Dimensionamiento de nodos (Grupo B) | ⏳ Ajustes puntuales en semanas anteriores | ✅ Bajado a 1 réplica/`minReplicas` en los 9 servicios restantes del Grupo B; `analitica` movida al Grupo A; corregido el puerto de métricas duplicado y desalineado en 14 microservicios |
| Aprobación manual para `main` | ⏳ Pendiente | ⏳ Pendiente, sin cambios |
| Análisis estático en el pipeline de PR | ⏳ Pendiente | ⏳ Pendiente, sin cambios |
| Validación de infraestructura (`terraform plan` en PR) | ⏳ Pendiente | ⏳ Pendiente, sin cambios |

- **Cierre del circuito de eventos de R6.** La semana 5 dejó `outbox-relay` desplegado pero sin verificar contra MSK real. Esta semana se encontraron y corrigieron tres problemas de infraestructura/código que bloqueaban la publicación/consumo real de eventos: el security group de MSK no abría el puerto SASL/IAM (9098), el `TokenProvider` de IAM no heredaba de la clase base que `aiokafka` espera, y los clientes Kafka no recibían un contexto TLS explícito. Con los tres corregidos, `BusEventos` quedó provisto en producción vía un Job de Kubernetes de una sola ejecución.
- **Observabilidad nueva.** Se desplegó un stack de Prometheus + Grafana (local y en el clúster) y se instrumentaron métricas de negocio en `bff-web` y `bff-movil`. Es la primera vez que el proyecto tiene visibilidad de métricas más allá de los *health checks* ya existentes.
- **Afinamiento de capacidad.** Continuando la lección de la retrospectiva de la semana 4 (sobredimensionamiento de infraestructura), se bajaron a 1 réplica/`minReplicas` los 9 servicios restantes del Grupo B que aún no se habían ajustado, y `analitica` se reubicó al Grupo A por presión de capacidad. Se corrigió además un bug transversal: 14 microservicios tenían el puerto de métricas desalineado con el puerto real de la aplicación, y el chart de Helm no soportaba el caso en que el puerto de métricas coincidiera con el puerto de la app (generaba puertos duplicados).
- Ninguno de estos cambios tocó la lógica de `deploy.yml`/`deploy-web.yml`: siguen siendo ajustes de configuración (Terraform, valores de Helm, security groups) sobre el mismo pipeline documentado desde la semana 3.

Brechas que siguen pendientes, sin cambios respecto a la semana 5:

| Brecha | Estado |
| --- | --- |
| Aprobación manual para `main` | `deploy.yml` y `deploy-web.yml` siguen desplegando a `produccion` con el mismo disparador automático de push, sin *gate* de aprobación |
| Análisis estático en el pipeline de PR | Pendiente (ruff, ESLint, lint de Android) |
| Validación de infraestructura (`terraform plan` en PR) | Pendiente |

### 1.2 Commits / pull requests

- Actividad de commits de la semana (8–13 de noviembre de 2026):
https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/commits/develop?since=2026-11-08&until=2026-11-14

- Pull requests cerrados en la semana:
https://github.com/martin-hendricks/MISO-PROYECTO-FINAL-SOLVENTA/pulls?q=is%3Apr+state%3Aclosed

27 Pull Requests mergeados a `develop` en la semana (del #173 al #202), cubriendo observabilidad, consentimiento de perfilamiento en los tres canales (web, Android, `bff-movil`), el ajuste competitivo de la oferta de vida hipotecario, el cierre del circuito MSK de R6, habeas data en `ms-consentimiento`, y la gestión real de clientes (`ms-identidad` + `bff-web`) en el back-office.

El equipo mantiene la [convención de mensajes de commit](Hoja-de-trabajo-semana-2-PF2#13-commits--pull-requests) y la plantilla de Pull Request definidas desde la semana 2, sin cambios.

### 1.3 Flujo de trabajo y estrategia de versionamiento

Sin cambios respecto a la semana 5: GitFlow, convención de ramas, versionamiento semántico y reglas de protección de ramas siguen vigentes tal como se documentaron en [§1.4 de la semana 2](Hoja-de-trabajo-semana-2-PF2#14-flujo-de-trabajo-y-estrategia-de-versionamiento).

### 1.4 Ejecución de pruebas

Sin cambios de diseño respecto a lo documentado desde la [semana 1](Hoja-de-trabajo-semana-1-PF2#15-ejecución-de-pruebas-10-puntos): cada Pull Request dispara `backend-unit-tests.yml` (pytest, por servicio tocado mediante selección dinámica), `web-pr.yml` (Karma + E2E con Chrome headless) y los workflows de `mobile-*` (JUnit/Gradle) según el componente modificado, con el umbral de cobertura de Codecov (80 % por *flag* y por *patch*) como *gate* obligatorio.

Lo nuevo de la semana 6 es la cobertura real alcanzada por los cambios del sprint:

- Los tres microservicios nuevos de R6 (`notificaciones`, `outbox-relay`, `analitica`), desplegados en la semana 5, ya corren bajo el mismo *flag* `backend` y reportan cobertura a Codecov sin configuración adicional.
- El cierre del circuito MSK (§1.1) se verificó con pruebas de integración reales contra Kafka/MSK, no solo contra dobles en memoria, antes de considerarse resuelto.
- `ms-consentimiento` incorporó las pruebas de otorgamiento, consulta y revocación de habeas data como parte del mismo Pull Request que la funcionalidad.

### 1.6 Peer review (opcional)

Sin cambios respecto a [§1.6 de la semana 2](Hoja-de-trabajo-semana-2-PF2#16-peer-review-opcional): toda historia requiere Pull Request hacia `develop` con al menos una aprobación de un integrante distinto del autor.

### 1.7 Revisión automática de código (opcional)

Sin cambios respecto a [§1.7 de la semana 2](Hoja-de-trabajo-semana-2-PF2#17-revisión-automática-de-código-opcional): Codecov sigue aplicando el umbral de 80 % por *flag* (`backend`, `web`, `mobile`) sobre el proyecto y el *patch* de cada Pull Request.

---

## 2. Evidencias de avance semanal

### 2.1 Burndown chart

<img width="1362" height="686" alt="Captura de pantalla 2026-11-13 204842" src="https://github.com/user-attachments/assets/cabf3e31-657a-4200-9e12-7efcce53b168" />


### 2.2 Velocity chart

<img width="2200" height="1240" alt="Velocity-Chart-Solventa-semana6" src="https://github.com/user-attachments/assets/9a679a05-2f97-4bc7-896a-15de68a6b955" />


### 2.3 Value chart


<img width="2200" height="1240" alt="Business-Value-Chart-Solventa-semana6" src="https://github.com/user-attachments/assets/7e1ab57e-f864-414c-81ad-3146d5354306" />

---

## 3. Tablero del Proyecto

Tablero del Sprint 3 (SCRUM Sprint 3, 2–23 de noviembre de 2026): [SOLV — Backlog](https://uniandes-team-proyecto.atlassian.net/jira/software/projects/SOLV/boards/1/backlog?epics=visible)

Corte al cierre de la semana 6 (13 de noviembre de 2026):

| Estado | Historias de usuario | Tareas |
| --- | --- | --- |
| Done | 12 | 16 |
| In Progress | 10 | 10 |
| To Do | 5 | 19 |
| **Total** | **27** | **45** |

> ⚠️ **Brecha ya señalada en la [semana 5](Hoja-de-trabajo-semana-5-PF2#12-sprint-backlog-y-asignación-por-integrante), parcialmente vigente.** Varias historias de R6 (ciclo de vida, avisos, reportes, analítica) que estaban implementadas en código desde la semana 5 pero figuraban en `To Do` en el tablero avanzaron de estado esta semana; queda pendiente verificar en el tablero mismo cuáles de las 5 historias de usuario que aún aparecen en `To Do` corresponden a trabajo real no iniciado y cuáles solo están desactualizadas, y reconciliar el proyecto duplicado `SOLVP` contra `SOLV`.

## 4. Video con evidencias

⏳ Pendiente de grabar al cierre de la semana 6.

---

## Control de versiones

| Versión | Fecha | Cambios | Autor |
| --- | --- | --- | --- |
| 0.1 | 2026-11-13 | Creación de la hoja de trabajo de la semana 6 del PF2 a partir de la semana 5, siguiendo la rúbrica de esta semana (Commits/PR, flujo de trabajo, ejecución de pruebas, tablero del proyecto y video con evidencias): cierre del circuito MSK/BusEventos de R6, observabilidad con Prometheus/Grafana y afinamiento de capacidad (§1.1); corte real del tablero de Jira (§3); evidencias gráficas (§2) y video (§4) pendientes | Juan Acevedo |
