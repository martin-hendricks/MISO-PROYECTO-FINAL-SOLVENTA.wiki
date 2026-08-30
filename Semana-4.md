# 📅 Semana 4 — Arquitectura y diseño

> Fuente de la rúbrica: `files/Rúbricas Proyecto 1 v5.pdf`, página 4, sección **"SEMANA 4"** (100 puntos).
> Estructura alineada punto por punto con la rúbrica. Cada sección indica el puntaje y dónde vive (o debe vivir) la evidencia.

- [1. Hoja de trabajo con avance de los modelos de arquitectura, patrones detallados y experimento (70 puntos)](#1-hoja-de-trabajo-con-avance-de-los-modelos-de-arquitectura-patrones-detallados-y-experimento-70-puntos)
  - [1.a Modelos de arquitectura (20 puntos)](#1a-modelos-de-arquitectura-20-puntos)
  - [1.b Diseño detallado de arquitectura y patrones (30 puntos)](#1b-diseño-detallado-de-arquitectura-y-patrones-30-puntos)
  - [1.c Experimentos de arquitectura (20 puntos)](#1c-experimentos-de-arquitectura-20-puntos)
- [2. Refinamiento estrategia de pruebas (10 puntos)](#2-refinamiento-estrategia-de-pruebas-10-puntos)
- [3. Plan de trabajo y tablero (10 puntos)](#3-plan-de-trabajo-y-tablero-10-puntos)
- [4. Showcase (10 puntos)](#4-showcase-10-puntos)

---

## 1. Hoja de trabajo con avance de los modelos de arquitectura, patrones detallados y experimento (70 puntos)

### 1.a Modelos de arquitectura (20 puntos)

> *"Se incluyen los modelos de arquitectura (vista funcional, de despliegue y de información con sus respectivos modelos)."*

| Vista | Modelo | Estado | Ubicación |
|---|---|---|---|
| Funcional | Modelo de componentes (actualizado semana 4) | ✅ Nuevo — incluye `Consentimiento` conectado a adaptadores, `Dominio · Transversal`, interfaces nombradas | [files/DiagramaComponentesSolventa.svg](files/DiagramaComponentesSolventa.svg) |
| Despliegue | Modelo de despliegue AWS (VPC, EKS, RDS, ElastiCache, MSK, WAF, KMS) | ✅ Nuevo | [files/DiagramaDespliegueSolventa.svg](files/DiagramaDespliegueSolventa.svg) |
| Información | Modelo de datos (entidad-relación por microservicio) | ✅ Nuevo | [files/ModeloDatosSolventa.svg](files/ModeloDatosSolventa.svg) |
| Funcional (semana 2, referencia) | Modelo de componentes original | ✅ Existente | [Vision-de-arquitectura · Modelo de componentes](Vision-de-arquitectura#modelo-de-componentes) |
| Despliegue (semana 2, referencia) | Modelo de despliegue original | ✅ Existente | [Vision-de-arquitectura · Modelo de despliegue](Vision-de-arquitectura#modelo-de-despliegue) |
| Información (semana 2, referencia) | Modelo de dominio original | ✅ Existente | [Vision-de-arquitectura · Modelo de dominio](Vision-de-arquitectura#modelo-de-dominio) |
| Contexto | Modelo de contexto | ✅ Existente (soporte, no puntúa aparte) | [Vision-de-arquitectura · Modelo de contexto](Vision-de-arquitectura#modelo-de-contexto) |

**Pendiente para cerrar el punto:**
- Confirmar que `DiagramaComponentesSolventa.svg` ya refleja el rediseño CQRS de `Siniestros` propuesto por HA-08 (proyector, caché, API de lectura) o si falta incorporarlo.
- Verificar en `ModeloDatosSolventa.svg` si ya están representados los dos esquemas de lectura/escritura (`siniestros_w` / `siniestros_r`) que introduce el experimento HA-08.
- Enlazar estos tres diagramas nuevos también desde `Vision-de-arquitectura.md` (o decidir si la reemplazan) para no dejar dos versiones sin relación explícita entre sí.

---

### 1.b Diseño detallado de arquitectura y patrones (30 puntos)

> *"Se incluye el diseño detallado de arquitectura con los patrones de diseño detallado. Se explica el razonamiento para la selección de dichos patrones y su relación con los ASRs del proyecto."*

| Patrón | Dónde aplica | Razonamiento (resumen) | ASR relacionado | Estado |
|---|---|---|---|---|
| Clean Architecture (Presentation/Domain/Data) | Cliente Android | Invertir dependencias; el dominio no depende de Android | Modificabilidad | ✅ Documentado — [Vision-de-arquitectura · Arquitectura Android](Vision-de-arquitectura#arquitectura-del-cliente-móvil-android) |
| MVVM | Cliente Android (Fragments/ViewModel) | Separar estado de UI; sobrevivir rotación | Modificabilidad, usabilidad | ✅ Documentado |
| Repository | Cliente Android (`*RepositoryImpl`) | Una sola puerta de datos remoto/local | Modificabilidad | ✅ Documentado |
| BFF (Web/Móvil) | Borde de cada canal | Aislar el contrato por canal sin romper el núcleo | Modificabilidad, integrabilidad (EC-INT-04) | ✅ Documentado |
| Microservicio + BD por servicio | `ms-identidad` y resto del backend | Escalar y cambiar sin acoplar dominios | Modificabilidad, disponibilidad | ✅ Documentado — [Vision-de-arquitectura · ms-identidad](Vision-de-arquitectura#identidad-y-autenticación-ms-identidad) |
| RBAC + JWT | `ms-identidad`, validación en BFF | Autenticación y autorización por canal | Seguridad | ✅ Documentado |
| **CQRS** | `ms-siniestros` (lectura de estado) | Desacoplar lectura/escritura para cumplir p95 sin tocar el modelo transaccional | **HA-08 / EC-LAT-11** | 🆕 Diseñado en el experimento, **falta incorporar como patrón documentado en el diseño detallado** |
| Cache-aside | `CacheSiniestro` (Redis), `CacheOF`, `CacheDD` | Acortar camino de lectura a costa de staleness acotado | HA-08, HA-01/HA-02 | 🟡 Parcial — cachés ya existen en el modelo de componentes; falta documentar la política (TTL, invalidación) como patrón |
| Circuit breaker / timeout / retry | Adaptadores a sistemas externos (OpenFinance, OpenData, Pasarela, KYC) | Evitar que la caída de un tercero degrade el sistema completo | Disponibilidad — Riesgo #2 de Visión de arquitectura, HA-14 a HA-20 | 🔴 **Pendiente** — identificado como hueco en la revisión del diagrama de componentes, sin patrón detallado documentado aún |
| Publicación/suscripción (event-carried state transfer) | `BusEventos`, proyector de HA-08 | Desacoplar dominios; alimentar el modelo de lectura sin consulta de vuelta | HA-08, integrabilidad | 🟡 Parcial — el bus existe en el modelo; falta documentar el contrato del evento |

**Pendiente para cerrar el punto:**
- Redactar el razonamiento explícito de selección para CQRS, cache-aside y circuit breaker (hoy solo están en el experimento HA-08 y en la revisión informal del diagrama, no en una sección formal de "diseño detallado").
- Vincular cada patrón a su(s) ASR de forma explícita en una tabla como la de arriba, dentro del documento oficial.

---

### 1.c Experimentos de arquitectura (20 puntos)

> *"Se proponen los experimentos de arquitectura, para validar o refutar las hipótesis de diseño. La propuesta incluye el propósito, respuesta esperada, tecnologías asociadas, interpretación de resultado y esfuerzo asociado."*

| Experimento | HA / ASR | Estado | Ubicación |
|---|---|---|---|
| Modelo de lectura de baja latencia para estado de siniestro (CQRS + proyección + caché) | HA-08 / EC-LAT-11 | ✅ Diseño completo (ficha, hipótesis, puntos de sensibilidad, componentes, conectores, tecnología, distribución de actividades, criterios de aceptación, amenazas a validez) | [files/Diseno_Experimento_HA-08.md](files/Diseno_Experimento_HA-08.md) |
| Guía técnica de implementación del experimento HA-08 | HA-08 | ✅ Completa (Docker, esquemas, scripts) | [files/Guia_Tecnica_HA-08.md](files/Guia_Tecnica_HA-08.md) |
| *(Siguiente candidato sugerido)* Disponibilidad de adaptadores externos ante caída/latencia de terceros | HA-14–HA-20 (disponibilidad) | 🔴 No iniciado — identificado como el hueco de mayor riesgo en la revisión de esta semana (Riesgo #2 de Visión de arquitectura) | — |

**Pendiente para cerrar el punto:**
- Decidir si se presenta solo HA-08 esta semana (ya cumple los 5 elementos exigidos: propósito, respuesta esperada, tecnologías, interpretación, esfuerzo) o si se agrega un segundo experimento de disponibilidad.
- Si solo se presenta HA-08, verificar que quede excelentemente enlazado desde la hoja de trabajo (no solo en `files/`, sino referenciado desde la página principal de la semana).

---

## 2. Refinamiento estrategia de pruebas (10 puntos)

> *"Documento de estrategia de pruebas refinado - si aplica."*

| Elemento | Estado | Ubicación |
|---|---|---|
| Documento base (componentes, alcance, tipos, frameworks) | ✅ Existente desde semana 3 | [Estrategia-de-pruebas](Estrategia-de-pruebas) |
| Refinamiento semana 4 (¿qué cambió respecto a semana 3?) | 🔴 Pendiente de definir si aplica | `[Reemplazar por link o justificar "no aplica" si no hubo cambios]` |

**Pendiente para cerrar el punto:**
- Revisar si los ajustes de arquitectura de esta semana (CQRS, circuit breaker) introducen nuevos tipos de prueba (p. ej. pruebas de *staleness*, pruebas de resiliencia sobre los adaptadores) que deban añadirse a `Estrategia-de-pruebas.md`.
- Si no hay cambios sustantivos, dejar constancia explícita de "sin refinamiento adicional esta semana" con la justificación.

---

## 3. Plan de trabajo y tablero (10 puntos)

> *"Se evidencia actualización del plan de trabajo y tablero en la plataforma seleccionada por el equipo (Azure DevOps, Jira, Otro)."*

| Tablero | Enlace |
|---|---|
| SOLV — producto (épicas, HU, HA) | [Tablero SOLV](https://uniandes-team-proyecto.atlassian.net/jira/software/projects/SOLV/boards/1/backlog?epics=visible) |
| SA — entregables del curso (Sprint 4/5, confirmar cuál aplica) | `[Reemplazar por el link del sprint correspondiente a semana 4]` |

**Pendiente para cerrar el punto:**
- Confirmar el número de sprint del tablero SA que corresponde a esta entrega.
- Verificar que las tareas de esta semana (modelos, patrones, experimento HA-08) estén reflejadas como ítems movidos/actualizados en el tablero.

---

## 4. Showcase (10 puntos)

> *"Se entrega video con evidencias."*

`[Reemplazar por el link del video una vez grabado]`

---

## Checklist de cierre

| # | Punto de la rúbrica | Puntos | Estado |
|---|---|---:|---|
| 1.a | Modelos de arquitectura (funcional, despliegue, información) | 20 | 🟡 Parcial |
| 1.b | Diseño detallado y patrones + razonamiento vs. ASR | 30 | 🟡 Parcial |
| 1.c | Experimentos de arquitectura | 20 | ✅ HA-08 completo |
| 2 | Refinamiento estrategia de pruebas | 10 | 🔴 Pendiente de definir |
| 3 | Plan de trabajo y tablero | 10 | 🔴 Pendiente de enlazar |
| 4 | Showcase (video) | 10 | 🔴 Pendiente de grabar |
| **Total** | | **100** | |
