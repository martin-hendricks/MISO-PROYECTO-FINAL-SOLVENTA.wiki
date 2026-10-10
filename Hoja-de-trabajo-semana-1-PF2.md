# Hoja de trabajo semana 1 — Proyecto Final 2

| | |
| --- | --- |
| **Proyecto** | Solventa — Aseguradora digital |
| **Elaboración** | Juan Acevedo, John Guerrero, Mauricio Rodriguez, Martin Romero |
| **Versión** | 0.1 (borrador) |
| **Insumos** | [Plan de trabajo PF2 (semana 7)](Hoja-de-trabajo-semana-7#4-versión-inicial-del-plan-de-trabajo-proyecto-final-2) · [Lecciones aprendidas PF1](Lecciones-aprendidas-PF1) · [Documento final de arquitectura (semana 8)](Hoja-de-trabajo-semana-8#1-documento-final-de-arquitectura-proyecto-i) |

> **Estado: borrador.** Esta página recoge el esqueleto de entregables de la semana 1 del Proyecto Final 2 según la rúbrica. Cada sección se completa a medida que el equipo avanza en la construcción.

## Índice

1. [Configuración del ambiente de trabajo DevOps (55 puntos)](#1-configuración-del-ambiente-de-trabajo-devops-55-puntos)
   - [1.1 Parametrización de integración continua / despliegue continuo (10 puntos)](#11-parametrización-de-integración-continua--despliegue-continuo-10-puntos)
   - [1.2 Sprint Backlog y asignación por integrante (10 puntos)](#12-sprint-backlog-y-asignación-por-integrante-10-puntos)
   - [1.3 Commits / pull requests (15 puntos)](#13-commits--pull-requests-15-puntos)
   - [1.4 Flujo de trabajo y estrategia de versionamiento (10 puntos)](#14-flujo-de-trabajo-y-estrategia-de-versionamiento-10-puntos)
   - [1.5 Ejecución de pruebas (10 puntos)](#15-ejecución-de-pruebas-10-puntos)
   - [1.6 Peer review (opcional)](#16-peer-review-opcional)
   - [1.7 Revisión automática de código (opcional)](#17-revisión-automática-de-código-opcional)
2. [Evidencias de avance semanal (15 puntos)](#2-evidencias-de-avance-semanal-15-puntos)
   - [2.1 Burndown chart (5 puntos)](#21-burndown-chart-5-puntos)
   - [2.2 Velocity chart (5 puntos)](#22-velocity-chart-5-puntos)
   - [2.3 Value chart (5 puntos)](#23-value-chart-5-puntos)
3. [Tablero del Proyecto (15 puntos)](#3-tablero-del-proyecto-15-puntos)
4. [Video con evidencias (15 puntos)](#4-video-con-evidencias-15-puntos)

---

## 1. Configuración del ambiente de trabajo DevOps (55 puntos)

> Descripción general del ambiente DevOps montado para el Sprint 1 del PF2: repositorios, pipelines, ramas y responsables.

### 1.1 Parametrización de integración continua / despliegue continuo (10 puntos)

- [ ] Herramienta de CI/CD seleccionada (ej. GitHub Actions)
- [ ] Pipelines configurados por componente (web, móvil, backend/BFF)
- [ ] Etapas del pipeline: build, pruebas, análisis estático, despliegue
- [ ] Evidencia de al menos una ejecución exitosa del pipeline

*Pendiente de documentar.*

### 1.2 Sprint Backlog y asignación por integrante (10 puntos)

- [ ] Historias del Sprint 1 cargadas en el tablero (Jira / GitHub Projects)
- [ ] Asignación de historias/tareas por integrante del equipo
- [ ] Estimación de esfuerzo por historia

*Pendiente de documentar. Ver [HU refinadas para el Sprint 1](Hoja-de-trabajo-semana-8#2-historias-de-usuario-detalladas-del-sprint-1-del-proyecto-2).*

### 1.3 Commits / pull requests (15 puntos)

- [ ] Convención de mensajes de commit
- [ ] Plantilla y checklist de Pull Request
- [ ] Evidencia de PRs abiertos/fusionados durante la semana 1

*Pendiente de documentar.*

### 1.4 Flujo de trabajo y estrategia de versionamiento (10 puntos)

- [x] Estrategia de ramas: **GitFlow**, según [acuerdos del equipo](Home#-acuerdos-del-equipo)
- [x] Política de nombres de rama
- [x] Reglas de protección de `main` y `develop`
- [x] Estrategia de versionamiento (SemVer + tags)
- [ ] Evidencia: capturas de las reglas de protección y del primer tag por repositorio

#### 1.4.1 Estrategia: GitFlow

El equipo trabaja con **GitFlow**, como fija el acuerdo de gestión de código y ramas de la [página de inicio](Home#-acuerdos-del-equipo): todo desarrollo nuevo sale de `develop` y vuelve a `develop` por Pull Request. La misma estrategia aplica a todos los repositorios del equipo (web, móvil y backend).

Las reglas que gobiernan todo lo demás:

1. **`main` solo contiene versiones liberadas.** Cada commit en `main` corresponde a un tag `vX.Y.Z` y es lo que se presenta en la revisión de sprint.
2. **`develop` es la rama de integración.** Refleja lo último terminado del sprint en curso y siempre debe compilar y pasar las pruebas.
3. **Nadie hace push directo a `main` ni a `develop`.** Todo cambio entra por Pull Request con CI en verde y al menos una aprobación ([acuerdo de revisión por pares](Home#-acuerdos-del-equipo)).

**Por qué GitFlow y no GitHub Flow.** El PF2 se entrega en tres sprints con una revisión al cierre de cada uno. GitFlow separa lo que se está integrando (`develop`) de lo que ya se mostró y aceptó (`main`), y la rama `release/*` da un espacio para estabilizar el incremento antes de la demo sin congelar el trabajo del siguiente sprint. Con un equipo pequeño y CI automatizado, el costo extra de mantener `develop` es bajo.

#### 1.4.2 Ramas y su propósito

| Rama | Tipo | Nace de | Se fusiona en | Propósito | Vida |
| --- | --- | --- | --- | --- | --- |
| `main` | Permanente | — | — | Versiones liberadas y etiquetadas. Es lo que se demuestra al cierre de cada sprint. | Todo el proyecto |
| `develop` | Permanente | `main` (una sola vez) | `release/*` | Integración continua del sprint en curso. | Todo el proyecto |
| `feature/*` | Temporal | `develop` | `develop` | Una historia de usuario o de arquitectura. | Días; idealmente ≤ 3 |
| `bugfix/*` | Temporal | `develop` | `develop` | Defecto encontrado en `develop`, antes de liberar. | Horas o días |
| `release/*` | Temporal | `develop` | `main` **y** `develop` | Estabilizar el incremento del sprint: solo correcciones, versión y notas de liberación. No entran funcionalidades nuevas. | Del cierre del desarrollo a la demo |
| `hotfix/*` | Temporal | `main` | `main` **y** `develop` | Defecto en una versión ya liberada que no puede esperar al siguiente sprint. | Horas |

```mermaid
gitGraph
   commit id: "init"
   branch develop
   checkout develop
   commit id: "ci: pipeline base"
   branch feature/SOLV-123-descripcion
   checkout feature/SOLV-123-descripcion
   commit id: "feat: cambio A"
   commit id: "test: pruebas A"
   checkout develop
   merge feature/SOLV-123-descripcion
   branch feature/SOLV-124-descripcion
   checkout feature/SOLV-124-descripcion
   commit id: "feat: cambio B"
   checkout develop
   merge feature/SOLV-124-descripcion
   branch release/0.1.0
   checkout release/0.1.0
   commit id: "fix: estabilizacion"
   checkout main
   merge release/0.1.0 tag: "v0.1.0"
   checkout develop
   merge release/0.1.0
   checkout main
   branch hotfix/0.1.1
   checkout hotfix/0.1.1
   commit id: "fix: correccion urgente"
   checkout main
   merge hotfix/0.1.1 tag: "v0.1.1"
   checkout develop
   merge hotfix/0.1.1
```

#### 1.4.3 Política de nombres de rama

**Formato:** `<tipo>/<clave-jira>-<descripcion-corta>`

| Regla | Detalle |
| --- | --- |
| Tipo | `feature`, `bugfix`, `release` o `hotfix` |
| Clave Jira | Clave de la historia en el proyecto **SOLV** (ej. `SOLV-123`). Enlaza la rama con la tarjeta del [tablero](https://uniandes-team-proyecto.atlassian.net/jira/software/projects/SOLV/boards/1/backlog?epics=visible) y con el sprint backlog de la [§1.2](#12-sprint-backlog-y-asignación-por-integrante-10-puntos). |
| Descripción | Minúsculas, en *kebab-case*, sin tildes ni ñ, máximo 5 palabras |
| `release` y `hotfix` | Llevan el número de versión en lugar de la clave Jira: `release/0.1.0`, `hotfix/0.1.1` |

| Correcto | Incorrecto | Por qué |
| --- | --- | --- |
| `feature/SOLV-123-registro-usuario` | `feature/registro` | Sin clave Jira no hay trazabilidad con la historia |
| `feature/SOLV-124-consulta-poliza` | `Feature/SOLV-124_ConsultaPoliza` | Mayúsculas y `_` rompen la convención |
| `bugfix/SOLV-125-validacion-formulario` | `fix-formulario` | Falta tipo con `/` y clave |
| `release/0.1.0` | `release/sprint-1` | La rama de release se nombra por versión, no por sprint |
| `hotfix/0.1.1` | `hotfix/SOLV-126` | El hotfix se nombra por la versión que produce |

#### 1.4.4 Flujo de trabajo paso a paso

**Desarrollo de una historia (`feature/*` / `bugfix/*`)**

1. Mover la historia a *En curso* en Jira (sistema *pull*, ver [metodología](Home#-metodología-de-trabajo-dad-scrum-híbrido)).
2. Actualizar `develop` y crear la rama:
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/SOLV-123-descripcion-corta
   ```
3. Hacer commits pequeños con la convención de mensajes de la [§1.3](#13-commits--pull-requests-15-puntos) (Conventional Commits con la clave Jira).
4. Mantener la rama al día con `develop` (`git pull --rebase origin develop` o merge de `develop`) al menos una vez al día para evitar conflictos grandes.
5. Abrir Pull Request **hacia `develop`** con la plantilla del repositorio. El PR dispara el pipeline de la [§1.1](#11-parametrización-de-integración-continua--despliegue-continuo-10-puntos): build, pruebas unitarias, cobertura y análisis estático.
6. Revisión por al menos un integrante distinto al autor (CODEOWNERS sugiere el revisor).
7. Con CI en verde y aprobación: **squash and merge** a `develop` y borrar la rama.
8. Mover la historia a *Hecho* solo si cumple la DoD.

**Cierre de sprint (`release/*`)**

1. Al terminar el desarrollo del sprint se crea `release/X.Y.0` desde `develop`.
2. En la rama de release solo se permiten correcciones, ajuste del número de versión (`package.json`, `build.gradle`, `pyproject.toml`) y actualización del `CHANGELOG.md`.
3. Se abre PR de `release/X.Y.0` hacia `main`. Al aprobarse se fusiona con **merge commit** (`--no-ff`) para que la liberación quede visible en el historial.
4. Se crea el tag anotado `vX.Y.0` sobre `main` y la *GitHub Release* con las notas.
5. Se fusiona `release/X.Y.0` de vuelta en `develop` para no perder las correcciones, y se borra la rama.

**Corrección urgente (`hotfix/*`)**

1. Se crea `hotfix/X.Y.Z` desde `main` (Z = parche siguiente).
2. Se corrige, se sube el número de versión y se abre PR hacia `main`.
3. Al fusionar se etiqueta `vX.Y.Z` y se fusiona también en `develop` (o en la `release/*` abierta, si existe).

#### 1.4.5 Estrategia de versionamiento

Se usa **versionamiento semántico** ([SemVer 2.0.0](https://semver.org/lang/es/)) con formato `MAJOR.MINOR.PATCH`:

| Componente | Se incrementa cuando… | Ejemplo |
| --- | --- | --- |
| **MAJOR** | Cambia de forma incompatible un contrato público (API de socios, contrato de un BFF consumido por web o móvil). | `1.4.2` → `2.0.0` |
| **MINOR** | Se libera funcionalidad nueva compatible hacia atrás. Es el incremento normal **al cierre de cada sprint**. | `0.1.0` → `0.2.0` |
| **PATCH** | Se libera una corrección compatible (hotfix o corrección dentro de una release). | `0.2.0` → `0.2.1` |

**Hoja de ruta de versiones del PF2.** Mientras el producto sea un MVP en construcción se mantiene `MAJOR = 0`, lo que en SemVer indica que la API todavía puede cambiar:

| Hito | Versión | Contenido |
| --- | --- | --- |
| Cierre Sprint 1 | `v0.1.0` | Incremento aceptado en la revisión del Sprint 1 |
| Cierre Sprint 2 | `v0.2.0` | Incremento aceptado en la revisión del Sprint 2 |
| Cierre Sprint 3 | `v0.3.0` | Incremento aceptado en la revisión del Sprint 3 |
| Entrega final del PF2 | `v1.0.0` | Versión aceptada del MVP; desde aquí los contratos públicos quedan estables |

**Reglas de etiquetado**

- Cada repositorio (web, móvil, backend) se versiona **de forma independiente**, pero al cierre de sprint los tres liberan el mismo MINOR para que la demo sea trazable (`v0.1.0` web + `v0.1.0` móvil + `v0.1.0` backend).
- Los tags son **anotados** y llevan el prefijo `v`: `git tag -a v0.1.0 -m "Release Sprint 1"`.
- Solo se crean tags sobre commits de `main`. Un tag publicado no se mueve ni se borra.
- Versiones previas para validación desde `release/*` usan sufijo de pre-release: `v0.2.0-rc.1`.
- **Imágenes Docker:** se publican con el tag de la versión (`0.1.0`) y con el SHA corto del commit (`sha-1a2b3c4`); las construidas desde `develop` se etiquetan `develop` + SHA, nunca con número de versión.
- **App Android:** `versionName` = versión SemVer; `versionCode` = entero creciente calculado como `MAJOR*10000 + MINOR*100 + PATCH` (ej. `0.2.1` → `201`).
- Cada liberación actualiza `CHANGELOG.md` agrupando los cambios por tipo (*Added*, *Changed*, *Fixed*), alimentado por los mensajes de commit de la [§1.3](#13-commits--pull-requests-15-puntos).

#### 1.4.6 Relación entre ramas, pipeline y ambientes

| Evento | Pipeline | Despliegue |
| --- | --- | --- |
| Push a `feature/*` / `bugfix/*` | Build + pruebas unitarias | Ninguno |
| PR hacia `develop` | Build, pruebas unitarias, cobertura mínima, análisis estático, `terraform plan` si hay cambios de IaC | Ninguno; el PR no se puede fusionar si algún job falla |
| Merge a `develop` | Pipeline completo + construcción de imágenes `develop`-SHA | Ambiente de desarrollo/integración en AWS |
| PR `release/*` → `main` | Pipeline completo + pruebas de integración/E2E | Ambiente de validación previo a la demo |
| Tag `vX.Y.Z` en `main` | Construcción y publicación de artefactos versionados (imágenes, APK, *build* web) | Ambiente de demostración del sprint |

El detalle de cada workflow de GitHub Actions se documenta en la [§1.1](#11-parametrización-de-integración-continua--despliegue-continuo-10-puntos).

#### 1.4.7 Reglas de protección de ramas

Configuradas en *Settings → Branches* (*branch protection rules* / *rulesets*) de cada repositorio:

| Regla | `main` | `develop` |
| --- | :---: | :---: |
| Requiere Pull Request antes de fusionar | ✅ | ✅ |
| Aprobaciones mínimas | 1 | 1 |
| Descartar aprobaciones si se suben nuevos commits | ✅ | ✅ |
| Requiere revisión de CODEOWNERS | ✅ | ✅ |
| Requiere *status checks* en verde (build, pruebas, cobertura) | ✅ | ✅ |
| Requiere que la rama esté actualizada antes de fusionar | ✅ | ✅ |
| Requiere resolver todas las conversaciones del PR | ✅ | ✅ |
| Bloquea *force push* | ✅ | ✅ |
| Bloquea borrado de la rama | ✅ | ✅ |
| Solo acepta PR desde `release/*` y `hotfix/*` | ✅ (verificado por el revisor) | — |
| Método de merge permitido | Merge commit | Squash |
| Protección de tags `v*` (solo mantenedores crean tags) | ✅ | — |

Adicionalmente, en cada repositorio se habilita el borrado automático de ramas tras el merge y se mantienen una plantilla de PR y un archivo `CODEOWNERS`.

#### 1.4.8 Buenas prácticas acordadas

- **Ramas cortas:** una `feature/*` no debería vivir más de tres días; si la historia es más grande, se parte en sub-tareas con su propia rama.
- **Un propósito por rama:** no se mezclan funcionalidades con refactors ni con cambios de infraestructura.
- **`develop` siempre en verde:** si el pipeline falla en `develop`, arreglarlo es la prioridad del equipo antes de fusionar nada más.
- **Sin secretos en el repositorio:** credenciales en GitHub Secrets o AWS SSM Parameter Store; nunca en código ni en `.env` versionados.
- **El PR describe el porqué:** enlace a la historia de Jira, qué cambia, cómo se probó y capturas cuando hay cambios de UI.

> **Integración y liberación.** Con GitFlow, una historia se considera integrada cuando llega a **`develop`** por PR revisado; llega a `main` al cierre del sprint con la `release/*`.

#### 1.4.9 Evidencias

*Pendiente:* capturas de las reglas de protección de `main` y `develop` en cada repositorio, del primer PR fusionado en `develop` y del tag `v0.1.0` al cierre del Sprint 1.

### 1.5 Ejecución de pruebas (10 puntos)

- [ ] Suites de pruebas automatizadas vinculadas al pipeline
- [ ] Cobertura reportada
- [ ] Evidencia de ejecución (logs / reportes)

*Pendiente de documentar. Ver [Estrategia de pruebas](Estrategia-de-pruebas).*

### 1.6 Peer review (opcional)

*Pendiente de documentar.*

### 1.7 Revisión automática de código (opcional)

- [ ] Herramienta de análisis estático (linter / SonarQube / similar)
- [ ] Reglas de calidad configuradas
- [ ] Evidencia de ejecución

*Pendiente de documentar.*

---

## 2. Evidencias de avance semanal (15 puntos)

### 2.1 Burndown chart (5 puntos)

*Pendiente de generar al cierre de la semana 1.*

### 2.2 Velocity chart (5 puntos)

*Pendiente de generar. Ver referencia histórica en [Velocidad de Equipo](Velocidad-Equipo).*

### 2.3 Value chart (5 puntos)

*Pendiente de generar.*

---

## 3. Tablero del Proyecto (15 puntos)

- [ ] Enlace al tablero actualizado con el estado de la semana 1
- [ ] Columnas reflejan el flujo de trabajo acordado (Pull System)

*Pendiente de documentar. Ver tablero en Jira: [SA — entregables](https://uniandes-team-proyecto.atlassian.net/jira/software/projects/SA/boards/2?filter=&groupBy=none).*

---

## 4. Video con evidencias (15 puntos)

- [ ] Guion del video
- [ ] Grabación con evidencias de los puntos anteriores
- [ ] Enlace al video publicado

*Pendiente de documentar.*

---

## Control de versiones

| Versión | Fecha | Cambios | Autor |
| --- | --- | --- | --- |
| 0.1 | 2026-10-09 | Creación del borrador con la estructura de títulos de la rúbrica de la semana 1 del PF2 | Juan Acevedo |
