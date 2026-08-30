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

**Página con los tres diagramas embebidos (y link para abrirlos en tamaño completo):** [Diagramas-arquitectura-semana-4](Diagramas-arquitectura-semana-4)

| Vista | Modelo | Estado | Ubicación |
|---|---|---|---|
| Funcional | Modelo de componentes (actualizado semana 4) | ✅ Nuevo — incluye `Consentimiento` conectado a adaptadores, `Dominio · Transversal`, interfaces nombradas | [Embebido](Diagramas-arquitectura-semana-4#vista-funcional--modelo-de-componentes) · [SVG completo](files/DiagramaComponentesSolventa.svg) |
| Despliegue | Modelo de despliegue AWS (VPC, EKS, RDS, ElastiCache, MSK, WAF, KMS) | ✅ Nuevo | [Embebido](Diagramas-arquitectura-semana-4#vista-de-despliegue--aws) · [SVG completo](files/DiagramaDespliegueSolventa.svg) |
| Información | Modelo de datos (entidad-relación por microservicio) | ✅ Nuevo | [Embebido](Diagramas-arquitectura-semana-4#vista-de-información--modelo-de-datos) · [SVG completo](files/ModeloDatosSolventa.svg) |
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

**Documento principal:** [files/Tacticas-y-patrones-v2.md](files/Tacticas-y-patrones-v2.md) — marco conceptual (estilo → táctica → patrón), inventario del diagrama, estilos arquitectónicos, tácticas de latencia y escalabilidad con su estado (✅ actual / 🟡 implícita / ➕ propuesta), tabla de patrones (GoF, GRASP, SOLID, MVVM) con su ASR asociado, trade-offs asumidos y un cuadro resumen estilo/táctica/patrón. Cubre la mayor parte de este punto de la rúbrica.

| Patrón / táctica | Dónde aplica | ASR relacionado | Estado |
|---|---|---|---|
| Clean Architecture, MVVM, Repository | Cliente Android | Modificabilidad | ✅ Documentado — [Vision-de-arquitectura · Arquitectura Android](Vision-de-arquitectura#arquitectura-del-cliente-móvil-android) |
| Fachada, BFF | `ApiGateway`, `BFFWeb`/`BFFMovil` | EC-INT-04, EC-LAT-05 | ✅ Documentado — Tácticas-y-patrones-v2 §7 |
| Adaptador / anticorrupción, reducción de acoplamiento | `AdaptadorOF/OD/Pasarela/KYC/Telemetria` | EC-MOD-05, EC-INT-03 | ✅ Documentado |
| Mediador (pub/sub), limitar respuesta a eventos | `BusEventos`, `ColaPagos` | EC-LAT-05/06, EC-DISP-05 | ✅ Documentado |
| Múltiples copias de datos | `CacheOF`, `CacheOD` | EC-LAT-09 | ✅ Documentado |
| Microservicio + BD por servicio, RBAC + JWT | `ms-identidad` y resto del backend | Modificabilidad, seguridad | ✅ Documentado — [Vision-de-arquitectura · ms-identidad](Vision-de-arquitectura#identidad-y-autenticación-ms-identidad) |
| **CQRS** | `ms-siniestros` (lectura de estado) | **HA-08 / EC-LAT-11** | ➕ Propuesta — diseñada en el experimento, pendiente de incorporar al diagrama de componentes |
| Manejo de prioridad de eventos (cuotas por socio) | `APISocios`, `BusEventos` | EC-ESC-05 | ➕ Propuesta — brecha identificada, sin anotar en el diagrama |
| Circuit breaker / timeout / retry | Adaptadores a sistemas externos | Disponibilidad — HA-14 a HA-20 | ➕ Propuesta — brecha de mayor riesgo (Riesgo #2 de Visión de arquitectura) |

**Pendiente para cerrar el punto:**
- Decidir si las filas ➕ (CQRS, prioridad de eventos, circuit breaker) se quedan como "propuesta documentada" para esta entrega, o si alguna se materializa ya en el diagrama de componentes antes de entregar.
- Confirmar que `Tacticas-y-patrones-v2.md` quede enlazado también desde la página de Visión de arquitectura, no solo desde Semana 4.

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
| 1.a | Modelos de arquitectura (funcional, despliegue, información) | 20 | ✅ Diagramas listos, 🟡 pendiente resolver brechas (CQRS, Consentimiento) |
| 1.b | Diseño detallado y patrones + razonamiento vs. ASR | 30 | ✅ Documento completo (Tacticas-y-patrones-v2), 🟡 pendiente decidir qué propuestas se materializan |
| 1.c | Experimentos de arquitectura | 20 | ✅ HA-08 completo |
| 2 | Refinamiento estrategia de pruebas | 10 | 🔴 Pendiente de definir |
| 3 | Plan de trabajo y tablero | 10 | 🔴 Pendiente de enlazar |
| 4 | Showcase (video) | 10 | 🔴 Pendiente de grabar |
| **Total** | | **100** | |
