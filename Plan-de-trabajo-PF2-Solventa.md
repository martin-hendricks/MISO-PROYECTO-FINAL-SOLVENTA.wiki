# Plan de trabajo · Proyecto Final 2 — Solventa (MISW4501)

**Versión 2.1** (18 de septiembre de 2026) · equipo Mauricio, Juan, Martin, John · tablero Jira **SOLV**

Este documento reparte el alcance del Proyecto Final 2 en los **tres sprints** (S1 de 2 semanas, S2 de 2 semanas, S3 de 3 semanas), con la velocidad del equipo detrás de cada cifra y con el Sprint 1 aliviado. La versión 2 reemplaza el primer borrador (semana 7): incorpora las historias de pantalla del cliente asegurado del [backlog de UI](Backlog-UI-cliente-L1.md) que los recorridos críticos necesitan para poder recorrerse de punta a punta en la app, incluye la internacionalización del canal móvil (HU-94) y sanea las restricciones del borrador que quedaban en conflicto (§12). La 2.1 corrige la cuenta de la holgura (§2), reclasifica la carga móvil de HU-53 (§8) y fija la correspondencia entre los códigos `HA-xx` y `EC-*` (§7). **Ninguno de esos cambios altera los 131 SP comprometidos.**

---

## 1. Resumen

| | |
| --- | --- |
| Historias de usuario en SOLV (sin etiqueta `ha`) | **120 HU · 399 SP** (89 del backlog refinado + 31 de pantallas del cliente, HU-90–HU-120) |
| De ellas, MVP (`mvp`) | **100 HU · 304 SP** |
| Capacidad de los tres sprints (velocidad calculada) | **137 SP** |
| Comprometido en el plan | **131 SP · 58 HU** |
| Holgura reservada | **6 SP** (colchón de arranque en S1) |

Las **historias de arquitectura (etiqueta `ha`, 23 en SOLV del catálogo HA-01–HA-31)** quedan fuera de este conteo: no se desarrollan como producto. Cada una se evidencia con un experimento o spike sobre las HU que ya están en el sprint correspondiente (§7).

El catálogo MVP (304 SP) **no cabe** en 137 SP de capacidad. El plan no infla la velocidad ni recorta recorridos: **renegocia el tamaño de las historias** hasta que los seis recorridos del PDF §5.1 quepan en la capacidad real, y declara explícitamente qué queda fuera (§6).

### Cambios frente al borrador

| Movimiento | HU | SP neg. |
| --- | --- | ---: |
| **Entran** (pantallas del cliente en Android) | HU-90 Login · HU-93 Shell de navegación · HU-94 Idioma y región · HU-97 Confirmación de aviso · HU-99 Suscripción rechazada · HU-101 Permisos JIT de cámara | **+11** |
| **Salen** (diferimiento declarado) | HU-28 Enrutar aviso a perito · HU-60 Modificar póliza · HU-62 Reporte al regulador (y con él HU-63) | **−6** |
| **Se adelantan a S1** | HU-7 Reconsultar oferta · HU-86 Harness Karma | 0 |
| **Neto** | 55 → 58 HU | **126 → 131** |

---

## 2. Velocidad del equipo

Fuente: plantilla `EstimaciónHUBase` + `VelocidadEquipo`. No hay histórico de sprints — este es el primer sprint del equipo junto —, así que la velocidad se deriva de la estimación por desarrollador sobre la historia de referencia.

**Conversión horas ↔ puntos.** HU-6 (historia base, 5 SP) se desglosó en actividades técnicas y el planning poker de los cuatro integrantes (3, 5, 3, 3) dio **12 h para 5 SP** → **2,4 h por punto de historia**.

**Capacidad por sprint.**

| | Sprint 1 | Sprint 2 | Sprint 3 |
| --- | ---: | ---: | ---: |
| Semanas | 2 | 2 | 3 |
| Horas/semana por desarrollador | 12 | 12 | 12 |
| Desarrolladores | 4 | 4 | 4 |
| Capacidad bruta (h) | 96 | 96 | 144 |
| Horas transversales (refinamiento, daily, retro, planeación, revisión) | 2 | 2 | 2 |
| Capacidad neta (h) | 94 | 94 | 142 |
| ÷ 2,4 h/SP → **velocidad (SP)** | **39** | **39** | **59** |


**Capacidad total de los tres sprints: 137 SP.** La versión 2 no cambia la velocidad ni las fechas: las 11 SP que entran se financian con 6 SP que salen y 5 SP de holgura — 4 SP del colchón de S1 (que baja de 10 a 6) y la única SP libre que tenía S2, que queda al 100 %.

---

## 3. Distribución de los tres sprints

Se aplica la recomendación de la clase: el Sprint 1 no se carga igual que el Sprint 2 aunque ambos duren dos semanas, porque se va en organización del equipo, infraestructura, pipelines y primer contacto con el stack.

| Sprint | Semanas | Velocidad | Comprometido | Holgura | % de la velocidad |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Sprint 1** | 2 | 39 | **33** | 6 | 85 % |
| **Sprint 2** | 2 | 39 | **39** | 0 | 100 % |
| **Sprint 3** | 3 | 59 | **59** | 0 | 100 % |
| **Total** | 7 | **137** | **131** | 6 | 96 % |

**Colchón de S1: 15 %.** El borrador reservaba 25 % y no lo redistribuía. La versión 2 adelanta a S1 dos historias sin dependencias posteriores (HU-7, que sigue a HU-6, y HU-86, en paralelo a HU-87) para abrir espacio en S2 al shell móvil y a la internacionalización. Las 6 SP restantes **no se redistribuyen**: absorben el arranque. La semana de receso se usa para dejar instalado el tutorial, las imágenes base y una corrida de prueba de los GitHub Actions; si eso se cumple, el colchón queda disponible para adelantar historias de S2.

**Tema de cada sprint**

| Sprint | Tema | Recorridos §5.1 que quedan cerrados al final |
| --- | --- | --- |
| **S1** | Fundación + motor de cotización + reconsulta + harness web y móvil | — (núcleo del #1 sin canal) |
| **S2** | Recorrido #1 completo con canal, BFF, carga e identidad; app móvil navegable e internacionalizada; núcleo del #2 | **#1** cotización embebida |
| **S3** | Cierre de los cinco recorridos restantes, login y estados de canal | **#2, #3, #4, #5, #6** |

---

## 4. Criterio de asignación

En este orden:

1. **ASR de latencia y escalabilidad primero.** El equipo tomó `EC-LAT-*` y `EC-ESC-*` (HA-01–HA-13). Las HU que sostienen esos escenarios (cotización, emisión, perfilamiento, paramétrico) entran antes que las que no tienen ASR asociado. Por eso el ciclo de vida de póliza (#6, sin ASR LAT/ESC) cierra en S3 y es el primero en adelgazarse.
2. **El lab antes del experimento.** Repos, imágenes, nube, dobles y ambiente de carga están en S1/S2 porque sin ellos no hay evidencia que mostrar de HA-01, HA-02, HA-07, HA-09 y HA-10.
3. **Móvil desde el Sprint 1.** S1 monta el harness JUnit, S2 entrega la app navegable (shell, idioma, onboarding, oferta) y S3 cierra los recorridos. Detalle en §8.
4. **Dependencias INVEST.** Catálogo → prima → oferta → aceptación → emisión. Consentimiento antes del adaptador de perfilamiento. BFF antes de las UIs que lo consumen. **Shell e idioma antes de las pantallas que formatean moneda y fecha** (HU-93/HU-94 junto a HU-11). Login junto al validador JWT móvil (HU-90 con HU-76).
5. **Recorrido recorrible, no solo demostrable.** Una historia de pantalla del cliente entra si sin ella el recorrido no se puede completar en la app (entrar, navegar, pedir permiso al SO, ver el resultado de negocio). Las que agregan riqueza a un recorrido que ya cierra quedan fuera (§6).

---

## 5. Renegociación del alcance

304 SP de MVP contra 137 SP de capacidad. La diferencia se cierra **adelgazando historias**, no eliminando recorridos. Tres movimientos:

**a) Historias ya resueltas en Proyecto Final 1.** Los mockups navegables web y móvil ya se construyeron y se validaron con usuarios en las semanas 6–7; la infraestructura IaC y el ambiente de experimentos ya están montados y corriendo. Esas historias se cierran con la evidencia existente o se reestiman a lo que falta (versionar, hacer destruible, documentar).

**b) Fusiones.** Una capacidad, una historia: la foto entra dentro del aviso de siniestro; la consulta ligera de póliza es la misma consulta de póliza; un solo validador de JWT sirve a web y móvil; un solo mecanismo de aviso in-app cubre estado de siniestro y pago paramétrico.

**c) Canal delgado.** Las reglas vigentes del canal están en §11 (versión saneada). En resumen: una vista por paso del recorrido, sin estados vacíos ricos, errores solo donde el negocio, el sistema operativo o el ASR los imponen, e internacionalización acotada a formato regional en el canal móvil. Las UIs bajan de 3–5 SP a 1–3 SP.

### Renegociaciones aplicadas

| HU | Cat. | Neg. | Razón |
| --- | ---: | ---: | --- |
| HU-3 Recibir solicitud de cotización | 3 | 2 | Contrato mínimo; el `cotizacionId` no persiste histórico en MVP |
| HU-5 Combinar factor de riesgo (stub) | 3 | 2 | Stub de 2 atributos + valor de respaldo; sin caché de perfil (eso es HA-07) |
| HU-11 Ver oferta (Android) | 5 | 3 | Una pantalla de precio firme; formato por locale de HU-94 |
| HU-13 Decisión automática de suscripción | 3 | 2 | Regla única aceptar/rechazar con motivo |
| HU-15 Cobro de prima (stub) | 3 | 2 | Solo clave de idempotencia; sin conciliación |
| HU-19 UI web suscripción y emisión | 3 | 2 | Canal delgado |
| HU-20 UI móvil aceptar y póliza | 5 | 3 | Emitiendo → póliza emitida, sin navegación visible |
| HU-22 Reportar siniestro | 5 | 3 | Formulario único que absorbe HU-23 (foto); permiso y confirmación van en HU-101 / HU-97 |
| HU-26 Ver aviso en back-office | 3 | 2 | Una pantalla de lectura |
| HU-29 Pagar siniestro de bajo monto | 3 | 2 | Stub idempotente, sin autorización por montos |
| HU-31 Lista de siniestros (Android) | 3 | 2 | Lista con estado; absorbe el aviso in-app de HU-35 |
| HU-32 / HU-34 Evento y pago paramétrico | 3 / 3 | 2 / 2 | Stub con un valor comparable; **la historia no implementa reintentos ni DLQ**: esa capacidad se diseña y se mide en HA-11 / HA-12, aunque el criterio de aceptación cite la meta del escenario |
| HU-36 Vista móvil paramétrico | 3 | 2 | Canal delgado; absorbe la traza de HU-37 |
| HU-45 Onboarding con datos y documento | 5 | 2 | Sin OCR ni validación externa del documento |
| HU-46 Consentimiento de datos | 3 | 2 | Otorgar/revocar con auditoría; la propagación es HA-21 |
| HU-54 Adaptadores stub OF/OD | 3 | 2 | Dos atributos propios detrás del adaptador |
| HU-55 Perfil y oferta explicable | 5 | 3 | Factores internos en lista, sin visualización |
| HU-56 Degradar perfilamiento lento | 3 | 2 | Timeout + valor de respaldo |
| HU-59 Renovar póliza | 3 | 2 | Un verbo, un comando, sin recálculo de prima |
| HU-71 Imágenes Docker base | 3 | 2 | Base ya construida en PF1; se documenta y se versiona |
| HU-72 / HU-73 Contratos BFF web y móvil | 5 / 5 | 3 / 3 | Solo los endpoints de los recorridos comprometidos |
| HU-74 / HU-75 JWT y roles web | 3 / 3 | 2 / 2 | Validación y RBAC sobre el gateway existente |
| HU-76 Validar JWT Móvil | 2 | 2 | Absorbe HU-77 (mismo validador, misma política de roles) |
| HU-78 Red y clúster cloud | 5 | 3 | IaC de PF1; falta versionarlo y hacerlo destruible |
| HU-79 Pruebas de carga de cotización | 5 | 3 | Script K6 del experimento PR-01 reutilizado |
| HU-83 Framework E2E | 8 | 3 | Runner + un recorrido feliz web; el E2E móvil pasa a operación |
| HU-86 / HU-87 Harness Karma y JUnit | 3 / 3 | 2 / 2 | CI ya existe; se agrega el runner y un caso semilla |
| HU-88 Ambiente de integración con dobles | 5 | 3 | Los dobles ya existen del experimento PI-01; falta Pact |
| HU-89 Ambiente cloud de experimentos | 5 | 3 | Ya montado en PF1; se versiona y se documenta |
| HU-8 / HU-10 / HU-57 UIs web y móvil | 3 c/u | 2 c/u | Canal delgado |
| **HU-90 Login con correo y contraseña** | 3 | **2** | Correo + contraseña; error de credenciales y de red inline en la misma vista; sin recuperación de contraseña ni biometría |
| **HU-93 Shell de navegación cliente (Android)** | 3 | **2** | NavigationBar de 4 destinos que alojan las pantallas ya comprometidas; Inicio con los CTA de los recorridos (sin el Inicio rico de HU-96); Perfil solo con la entrada a Idioma y región |
| **HU-94 Idioma y región (Android)** | 3 | **3** | Sin recorte: selector al primer arranque + cambio desde Perfil, 4 locales y formato de moneda y fecha en todas las pantallas móviles |
| **HU-97 Confirmación de aviso de siniestro (Android)** | 2 | **1** | Estado final de HU-22 con `siniestroId` y salida a la lista |
| **HU-99 UI de suscripción rechazada (Android)** | 2 | **1** | Estado de rechazo dentro del flujo de HU-20 con motivo y volver a Inicio |
| **HU-101 Permisos JIT de cámara y fotos** | 3 | **2** | Rationale + diálogo del SO al evidenciar; estado de permiso denegado en la misma ruta |

**Efecto:** 304 SP de MVP → 131 SP comprometidos (187 SP de catálogo) + 117 SP del catálogo declarados fuera. Los seis recorridos §5.1 siguen cerrando.

---

## 6. Plan por sprint

### Sprint 1 — 33 SP · 14 HU

| Jira | HU | Nombre | Épica | Ola | SP cat. | SP neg. |
| --- | --- | --- | --- | ---: | ---: | ---: |
| SOLV-94 | HU-1 | Catálogo mínimo (1 ramo) | E1 | 1 | 2 | **2** |
| SOLV-95 | HU-2 | Publicar catálogo al socio | E1 | 1 | 2 | **2** |
| SOLV-96 | HU-3 | Recibir solicitud de cotización | E1 | 1 | 3 | **2** |
| SOLV-97 | HU-4 | Calcular prima con reglas | E1 | 1 | 5 | **5** |
| SOLV-98 | HU-5 | Combinar factor de riesgo (stub) | E1 | 1 | 3 | **2** |
| SOLV-99 | HU-6 | Devolver oferta en firme | E1 | 1 | 2 | **2** |
| SOLV-100 | HU-7 | Reconsultar oferta por id | E1 | 2 | 2 | **2** |
| SOLV-163 | HU-70 | Repositorios del equipo | E7 | 1 | 2 | **2** |
| SOLV-164 | HU-71 | Imágenes Docker base | E7 | 1 | 3 | **2** |
| SOLV-171 | HU-78 | Red y clúster cloud (mínimo) | E7 | 1 | 5 | **3** |
| SOLV-178 | HU-85 | Harness unitario del núcleo (PyTest) | E7 | 1 | 2 | **2** |
| SOLV-179 | HU-86 | Harness unitario web (Karma) | E7 | 2 | 3 | **2** |
| SOLV-180 | HU-87 | Harness unitario móvil (JUnit) | E7 | 2 | 3 | **2** |
| SOLV-182 | HU-89 | Ambiente cloud de experimentos | E7 | 1 | 5 | **3** |

### Sprint 2 — 39 SP · 16 HU

| Jira | HU | Nombre | Épica | Ola | SP cat. | SP neg. |
| --- | --- | --- | --- | ---: | ---: | ---: |
| SOLV-101 | HU-8 | Shell UI Web | E1 | 3 | 3 | **2** |
| SOLV-103 | HU-10 | UI web cotización | E1 | 3 | 3 | **2** |
| SOLV-104 | HU-11 | Ver oferta (Android) | E1 | 3 | 5 | **3** |
| SOLV-105 | HU-12 | Aceptar oferta vigente | E2 | 2 | 2 | **2** |
| SOLV-106 | HU-13 | Decisión automática de suscripción | E2 | 2 | 3 | **2** |
| SOLV-108 | HU-15 | Cobro de prima (stub idempotente) | E2 | 2 | 3 | **2** |
| SOLV-109 | HU-16 | Emitir póliza | E2 | 2 | 3 | **3** |
| SOLV-110 | HU-17 | Firma electrónica (stub) | E2 | 2 | 2 | **2** |
| SOLV-138 | HU-45 | Onboarding con datos y documento | E4 | 3 | 5 | **2** |
| SOLV-139 | HU-46 | Consentimiento de datos | E4 | 3 | 3 | **2** |
| SOLV-218 | HU-93 | Shell de navegación cliente (Android) | E4 | 3 | 3 | **2** |
| SOLV-219 | HU-94 | Idioma y región (Android) | E4 | 3 | 3 | **3** |
| SOLV-165 | HU-72 | Contrato BFF Web | E7 | 2 | 5 | **3** |
| SOLV-166 | HU-73 | Contrato BFF Móvil | E7 | 2 | 5 | **3** |
| SOLV-172 | HU-79 | Pruebas de carga de cotización | E7 | 1 | 5 | **3** |
| SOLV-181 | HU-88 | Ambiente de integración con dobles | E7 | 1 | 5 | **3** |

### Sprint 3 — 59 SP · 28 HU

| Jira | HU | Nombre | Épica | Ola | SP cat. | SP neg. |
| --- | --- | --- | --- | ---: | ---: | ---: |
| SOLV-111 | HU-18 | Consultar póliza emitida | E2 | 3 | 2 | **2** |
| SOLV-112 | HU-19 | UI web suscripción y emisión | E2 | 3 | 3 | **2** |
| SOLV-113 | HU-20 | UI móvil aceptar y póliza | E2 | 3 | 5 | **3** |
| SOLV-223 | HU-99 | UI de suscripción rechazada (Android) | E2 | 3 | 2 | **1** |
| SOLV-115 | HU-22 | Reportar siniestro | E3 | 3 | 5 | **3** |
| SOLV-224 | HU-101 | Permisos JIT de cámara y fotos | E3 | 3 | 3 | **2** |
| SOLV-221 | HU-97 | Confirmación de aviso de siniestro (Android) | E3 | 3 | 2 | **1** |
| SOLV-119 | HU-26 | Ver aviso en back-office | E3 | 3 | 3 | **2** |
| SOLV-120 | HU-27 | Aprobar o rechazar aviso | E3 | 3 | 2 | **2** |
| SOLV-122 | HU-29 | Pagar siniestro de bajo monto (stub) | E3 | 3 | 3 | **2** |
| SOLV-123 | HU-30 | Estados del siniestro | E3 | 3 | 3 | **3** |
| SOLV-124 | HU-31 | Lista de siniestros (Android) | E3 | 3 | 3 | **2** |
| SOLV-125 | HU-32 | Recibir evento paramétrico (stub) | E3 | 3 | 3 | **2** |
| SOLV-126 | HU-33 | Evaluar umbral paramétrico | E3 | 3 | 2 | **2** |
| SOLV-127 | HU-34 | Disparar pago paramétrico (stub) | E3 | 3 | 3 | **2** |
| SOLV-129 | HU-36 | Vista móvil paramétrico | E3 | 3 | 3 | **2** |
| SOLV-146 | HU-53 | Consentimiento de perfilamiento | E5 | 2 | 2 | **2** |
| SOLV-147 | HU-54 | Adaptadores stub Open Finance / Open Data | E5 | 2 | 3 | **2** |
| SOLV-148 | HU-55 | Perfil y oferta explicable | E5 | 2 | 5 | **3** |
| SOLV-149 | HU-56 | Degradar perfilamiento lento | E5 | 2 | 3 | **2** |
| SOLV-150 | HU-57 | UI móvil oferta vida hipotecario | E5 | 3 | 3 | **2** |
| SOLV-152 | HU-59 | Renovar póliza | E6 | 4 | 3 | **2** |
| SOLV-154 | HU-61 | Cancelar póliza | E6 | 4 | 2 | **2** |
| SOLV-215 | HU-90 | Login con correo y contraseña | E4 | 3 | 3 | **2** |
| SOLV-167 | HU-74 | Validar JWT Web | E7 | 3 | 3 | **2** |
| SOLV-168 | HU-75 | Autorizar roles Web | E7 | 3 | 3 | **2** |
| SOLV-169 | HU-76 | Validar JWT Móvil | E7 | 3 | 2 | **2** |
| SOLV-176 | HU-83 | Framework E2E | E7 | 1 | 8 | **3** |

### Fuera del compromiso — 117 SP del catálogo

**Backlog refinado (47 SP)**

| Jira | HU | Nombre | SP cat. | Motivo |
| --- | --- | --- | ---: | --- |
| SOLV-102 | HU-9 | Mockup Web | 3 | Resuelta en PF1 |
| SOLV-107 | HU-14 | Reconstruir decisión de suscripción | 3 | Diferida |
| SOLV-116 | HU-23 | Una foto del siniestro | 3 | Fusionada en HU-22 |
| SOLV-117 | HU-24 | Geoetiquetar evidencia | 3 | Diferida |
| SOLV-118 | HU-25 | Conservar evidencia sin red | 5 | Diferida (sin frame Figma) |
| SOLV-121 | HU-28 | Enrutar aviso a perito | 2 | **Diferida en v2** |
| SOLV-128 | HU-35 | Aviso de pago paramétrico | 2 | Fusionada en HU-31 |
| SOLV-130 | HU-37 | Vista web paramétrico | 2 | Fusionada en HU-36 |
| SOLV-137 | HU-44 | Mockup Móvil | 3 | Resuelta en PF1 |
| SOLV-140 | HU-47 | Consulta de póliza | 3 | Fusionada en HU-18 |
| SOLV-151 | HU-58 | UI web perfil y oferta | 3 | Fusionada en HU-57 |
| SOLV-153 | HU-60 | Modificar póliza | 3 | **Diferida en v2** |
| SOLV-155 | HU-62 | Reporte al regulador (stub) | 3 | **Diferida en v2** |
| SOLV-156 | HU-63 | Reporte a reaseguradora (stub) | 3 | Diferida (iba fusionada en HU-62) |
| SOLV-157 | HU-64 | Aviso de vencimiento | 2 | Diferida |
| SOLV-158 | HU-65 | Aviso de renovación efectiva | 2 | Fusionada en HU-31 |
| SOLV-170 | HU-77 | Autorizar roles Móvil | 2 | Fusionada en HU-76 |

**Pantallas del cliente no comprometidas (70 SP)**

| HU | Nombre | SP cat. | Motivo |
| --- | --- | ---: | --- |
| HU-91 | Hub Perfil y cierre de sesión | 3 | Perfil mínimo vive en HU-93 |
| HU-92 | Cotización in-app (1 ramo) | 3 | Opcional: el #1 lo inicia socio (HU-3) o asesor (HU-10) |
| HU-95 | Splash de primer arranque | 2 | La app abre en Idioma y región (HU-94) |
| HU-96 | Inicio | 3 | Inicio mínimo con CTA dentro de HU-93 |
| HU-98 | Detalle de siniestro | 3 | Sin frame Figma (G-03); el estado se ve en HU-31 |
| HU-100, HU-102–HU-120 | Portal web del cliente (20 HU) | 56 | El canal web del plan son los portales de asesor y operador; los recorridos ya cierran en web con ellos |

Estas 117 SP no son deuda oculta: son historias `mvp` que el equipo **decide no comprometer** en el Proyecto Final 2 y que quedan en el tablero con su prioridad original. Nueve desaparecen por fusión o porque ya están resueltas (HU-9, HU-23, HU-35, HU-37, HU-44, HU-47, HU-58, HU-65, HU-77); ocho son diferimientos reales que no rompen ningún recorrido §5.1 (HU-14, HU-24, HU-25, HU-28, HU-60, HU-62, HU-63, HU-64), y las pantallas del cliente restantes son riqueza sobre recorridos que ya cierran.

---

## 7. Evidencia de los ASR por sprint

Las HA no consumen velocidad de producto. Cada una se ejecuta como experimento sobre las HU que ya están en el sprint; el esfuerzo (50 SP de HA-01–HA-12) es diseño, corrida, análisis y nota de arquitectura, y se reparte entre los cuatro integrantes fuera del compromiso de producto.

| Sprint | HA que se evidencian | HU habilitadoras ya en el sprint | Qué se corre |
| --- | --- | --- | --- |
| **S1** | — | HU-1…HU-7, HU-78, HU-89 | Línea base de latencia en local y en el ambiente de experimentos (no es aún evidencia formal) |
| **S2** | **HA-01** p95 ≤ 250 ms · **HA-02** p99 ≤ 500 ms · **HA-07** degradación · **HA-09** 50k cot/min · **HA-10** autoescalado ≤ 60 s | HU-1…HU-7, HU-79, HU-88, HU-89 | Campaña K6 sobre cotización en el ambiente de experimentos; stub lento para HA-07 |
| **S3** | **HA-05** p95 aceptación→póliza ≤ 1,5 s · **HA-06** p99 ≤ 3 s · **HA-03** p95 perfilamiento ≤ 400 ms · **HA-04** p99 ≤ 800 ms · **HA-08** p95 estado de siniestro ≤ 150 ms · **HA-11** 1M eventos/10 min · **HA-12** exactamente una vez | HU-12…HU-17, HU-53…HU-56, HU-26, HU-30, HU-31, HU-32…HU-34 | Reloj extremo a extremo del recorrido #2; medición sobre el stub OF/OD; ráfaga de eventos contra el canal paramétrico |

**Correspondencia de códigos.** El plan nombra los escenarios como `HA-xx` (que es como están creados en Jira, SOLV-183 a SOLV-195 y SOLV-203 a SOLV-213) y la hoja de trabajo los nombra como `EC-*`. Son el mismo escenario con dos numeraciones: HA-01 ↔ EC-LAT-01, HA-02 ↔ EC-LAT-02, HA-03 ↔ EC-LAT-03, HA-04 ↔ EC-LAT-04, HA-05 ↔ EC-LAT-05, HA-06 ↔ EC-LAT-06, HA-07 ↔ EC-LAT-08, HA-08 ↔ EC-LAT-11, HA-11 ↔ EC-ESC-03. Los criterios de aceptación en Jira citan el código `EC-*` y enlazan la hoja de trabajo. **HA-12** (procesamiento exactamente una vez, EC-ESC-04) y **EC-LAT-10** (consulta de póliza) no tienen issue propio en el tablero.

**HA-13** (aislamiento de cuota entre socios) queda como spike de SBA solo si sobra cupo en S3: su producto, HU-81, es ola 5 y está fuera del MVP. **HA-14–HA-31** (disponibilidad, seguridad, modificabilidad, integrabilidad) no ordenan el tablero SOLV en este corte. HU-94 no altera HA-01/HA-02: el núcleo sigue devolviendo solo prima y código de moneda, y el formato ocurre en el canal (PL-01).

---

## 8. Estrategia de canal móvil

El canal móvil tiene **bus factor 1** (John es el único con Kotlin/Jetpack y Swift). Dejarlo para el final es el patrón que hace que los equipos no cierren el Proyecto Final 2, así que el plan lo ataca desde el Sprint 1:

| Sprint | Entregable móvil | SP |
| --- | --- | ---: |
| **S1** | HU-87 harness JUnit de Kotlin en CI, sin emulador | 2 |
| **S2** | HU-73 BFF móvil (3) + HU-93 shell de navegación (2) + HU-94 idioma y región (3) + HU-45 onboarding (2) + HU-46 consentimiento (2) + HU-11 ver oferta (3) | 15 |
| **S3** | HU-90 login (2) + HU-76 JWT móvil (2) + HU-20 aceptar y póliza (3) + HU-99 rechazo (1) + HU-22 reportar siniestro (3) + HU-101 permisos (2) + HU-97 confirmación (1) + HU-31 lista de siniestros (2) + HU-36 paramétrico (2) + HU-57 hipotecario (2) + HU-53 consentimiento hipotecario (2) | 22 |

**39 SP de los 131** son móvil (el borrador declaraba 23: omitía HU-22 y HU-53). HU-53 lleva etiqueta de núcleo en Jira, pero su pantalla de consentimiento hipotecario la construye el canal Android, así que cuenta como carga móvil. **Esto no cambia el compromiso ni los SP del plan**: solo reclasifica 2 SP que ya estaban en S3. La carga supera lo que una sola persona entrega en S2 y S3, así que **el trabajo en pareja es obligatorio desde S2**: cada HU móvil tiene a John como revisor y a un segundo integrante (Python/React) como autor en las de menor riesgo técnico (HU-94, HU-97, HU-99, HU-31). El harness JUnit de S1 existe precisamente para que ese segundo integrante pueda tocar el módulo con red de seguridad. El E2E móvil (parte de HU-83 original) se sacrifica conscientemente antes que el producto móvil.

**Recorrido del cliente en Android:**

```
Primer arranque  Idioma y región (HU-94) → Onboarding (HU-45) | Login (HU-90) → Consentimiento (HU-46) → Inicio (HU-93)
#1  Inicio → Ver oferta (HU-11)
#2  Ver oferta → Emitiendo → Póliza emitida (HU-20) | Rechazo (HU-99)
#3  Siniestros (HU-31) → Reportar (HU-22) → Permiso (HU-101) → Confirmación (HU-97)
#4  Aviso in-app (HU-31) → Paramétrico (HU-36)
#5  Inicio → Consentimiento de perfilamiento (HU-53) → Oferta hipotecario (HU-57)
#6  Póliza emitida (HU-20) · renovar y cancelar por operador (HU-59, HU-61)
```

---

## 9. Arranque del backlog del Sprint 1

**Los criterios de aceptación definitivos viven en Jira.** Desde el refinamiento del 18-sep, cada una de las 58 historias comprometidas tiene en su descripción: aceptación en viñetas, Gherkin con camino feliz y alterno, dependencias y bloque *Fuera*; las de canal traen además navegación, prototipo, enlace de Figma e imagen. La tabla de abajo se conserva solo como resumen de arranque de S1 y **no sustituye** lo que está en el tablero.

**Orden de ejecución dentro del S1**

```
HU-70 ──▶ HU-71 ──┬──▶ HU-78 ──▶ HU-89
                  ├──▶ HU-85 ──▶ HU-1 ──▶ HU-2
                  │               └────▶ HU-3 ──▶ HU-4 ──▶ HU-5 ──▶ HU-6 ──▶ HU-7
                  ├──▶ HU-86  (paralelo, canal web)
                  └──▶ HU-87  (paralelo, canal móvil)
```

**Detalle inicial**

| HU | Criterio de aceptación (borrador) | Esquema de pruebas |
| --- | --- | --- |
| **HU-70** Repositorios | Tres repos (web, móvil, backend) con protección de rama, plantilla de PR y CODEOWNERS; el equipo completo tiene acceso | Verificación manual + un PR de humo por repo |
| **HU-71** Imágenes Docker base | Una imagen base documentada que arranca igual en local y en CI; `docker build` reproducible | Job de CI que construye la imagen y corre `--version` de las herramientas |
| **HU-78** Red y clúster cloud | IaC versionado que levanta y destruye el ambiente mínimo; `terraform destroy` deja la cuenta limpia | `terraform plan` en CI + corrida completa apply/destroy documentada |
| **HU-89** Ambiente de experimentos | Ambiente separado del de HU-78, con K6 instalado y apuntando al servicio de cotización | Corrida de humo de K6 con 10 usuarios virtuales |
| **HU-85** Harness PyTest | PyTest corre en CI sobre el dominio Python y falla el pipeline ante un test rojo | Un test semilla del cálculo de prima |
| **HU-86** Harness Karma web | Karma corre en CI sobre el proyecto web y falla el pipeline ante un test rojo | Un test semilla de un componente |
| **HU-87** Harness JUnit móvil | JUnit de Kotlin corre en CI sin emulador y falla el pipeline ante un test rojo | Un test semilla de la capa de presentación |
| **HU-1** Catálogo mínimo | Un ramo con coberturas fijas persistido; misma definición para todos los canales | Unitaria de dominio |
| **HU-2** Publicar catálogo | `GET` del catálogo devuelve el ramo y sus coberturas | Unitaria + contrato |
| **HU-3** Recibir solicitud | `POST` con producto y datos mínimos devuelve `cotizacionId`; entrada inválida devuelve error de validación | Unitaria + contrato |
| **HU-4** Calcular prima | Mismos insumos → misma prima; las reglas viven fuera del código compilado | Unitaria con tabla de casos (es la historia base de la estimación) |
| **HU-5** Combinar factor (stub) | El adaptador ajusta la prima; si el stub falla o tarda, se usa el valor de respaldo y la cotización se completa | Unitaria + doble con modos ok/fallo/lento |
| **HU-6** Devolver oferta | La oferta trae `prima`, `moneda` y `venceEn`; se puede recuperar dentro de la vigencia | Unitaria + contrato |
| **HU-7** Reconsultar oferta | `GET` por `cotizacionId` devuelve la misma oferta sin recalcular mientras esté vigente; vencida devuelve estado explícito | Unitaria + contrato |

**Definición de terminado**

- **Todas las HU:** código en `main` vía PR revisado · pruebas unitarias verdes en CI · imagen construida por el pipeline · IaC aplicable y destruible · historia demostrable en la revisión de sprint.
- **HU móviles (desde S2):** además, revisión de John · textos y formato de moneda y fecha a través del formateador de HU-94 (sin cadenas de moneda armadas a mano) · seleccionado con borde + check + texto, no solo color.
- **HU de un recorrido medido:** su aceptación cita el escenario de calidad con su meta (p. ej. `EC-LAT-01`, p95 ≤ 250 ms) y la historia no se cierra sin ese dato. Aplica a HU-3 a HU-7, HU-12 a HU-18, HU-31, HU-32 a HU-34, HU-53 a HU-56.

---

## 10. Internacionalización (HU-94)

| | Alcance comprometido |
| --- | --- |
| Canal | Android (app del cliente) |
| Locales | `es-CO`, `es-MX`, `es-CL`, `es-PE` |
| Qué cambia por locale | Formato de moneda y de fecha en el canal (p. ej. `es-MX` → `$1,234.56 MXN`, `09/07/2026`) |
| Dónde se elige | Primer arranque (antes de onboarding) y Perfil (entrada mínima dentro de HU-93), sin reiniciar el alta |
| Contrato con el núcleo | El núcleo devuelve solo prima y código de moneda (PL-01); no se traduce ni se formatea en el backend |
| **Fuera** | Traducir el núcleo · idiomas distintos al español · locales fuera de LatAm · paridad web HU-108 · portales de asesor y operador (quedan en `es-CO`) |

---

## 11. Restricciones del plan (versión saneada)

El borrador contenía prohibiciones que chocaban con la versión 2. Esta tabla es la lista única y vigente; cualquier otra mención en el tablero o la wiki se lee contra ella.

| # | Restricción del borrador | Estado en v2 | Regla vigente |
| --- | --- | --- | --- |
| R1 | Sin internacionalización | **Reemplazada** | i18n acotada según §10 |
| R2 | Una pantalla por canal por recorrido | **Reemplazada** | Una vista por paso del recorrido en cada canal (regla de canal delgado, §5c; el recorrido móvil resultante está en §8). No se agregan vistas que no sean paso del recorrido |
| R3 | Sin variantes de error más allá de la degradación que exige el ASR | **Reemplazada** | Solo cuatro variantes: degradación del ASR · resultado de negocio (rechazo, HU-99) · permiso denegado por el SO (HU-101) · credenciales inválidas o fallo de red inline (HU-90) |
| R4 | Sin estados vacíos ricos | Vigente | — |
| R5 | El colchón de S1 no se redistribuye | **Ajustada** | Colchón de 15 % (6 SP) que no se redistribuye; HU-7 y HU-86 entran a S1 por dependencias, no como uso del colchón |
| R6 | HU-22 pierde el flujo guiado multipaso | **Ajustada** | HU-22 es un formulario único con foto; permiso (HU-101) y confirmación (HU-97) son historias propias |
| R7 | Respuesta a riesgo de S3: soltar HU-62 y HU-60 | **Reemplazada** | Ambas están fuera del compromiso (§6) |
| R8 | Respuesta a overflow de S1: HU-89 a S2 | **Eliminada** | S2 está al 100 %: el overflow se resuelve en la planeación del sprint, no con una regla fija |
| R9 | Sin OCR ni validación externa del documento (HU-45) · sin caché de perfil (HU-5) · sin histórico de `cotizacionId` (HU-3) · regla única de suscripción (HU-13) · sin conciliación (HU-15) · sin autorización por montos (HU-29) · sin reintentos ni DLQ (HU-32/HU-34) · sin visualización de factores (HU-55) · sin recálculo de prima (HU-59) | Vigentes | — |
| R10 | E2E móvil fuera de HU-83 | Vigente | — |
| R11 | HA-14–HA-31 no ordenan el tablero; HA-13 solo con cupo en S3 | Vigente | — |
| R12 | Sin recuperación de contraseña ni biometría (HU-90) · sin splash (HU-95) · sin notificaciones push ni campana (G-05) · sin cierre de sesión en Perfil (HU-91) | **Nueva** | Derivadas del canal del cliente no comprometido (§6) |

**Nombres alineados con Jira.** El borrador usaba nombres que ya no coinciden con el tablero; v2 adopta los de Jira: HU-11 *Ver oferta (Android)* (antes "UI móvil cotización"), HU-22 *Reportar siniestro* (antes "Aviso de siniestro guiado"), HU-31 *Lista de siniestros (Android)* (antes "Aviso in-app de cambio de estado"; conserva la absorción del aviso de HU-35), HU-47 *Consulta de póliza* (antes "payload ligero").

---

## Fuentes

- Tablero Jira **SOLV** — [uniandes-team-proyecto.atlassian.net](https://uniandes-team-proyecto.atlassian.net/browse/SOLV) · 7 épicos, 120 HU sin etiqueta `ha` (89 del backlog refinado + 31 de pantallas del cliente, SOLV-214–SOLV-244) y 23 HA con etiqueta `ha`. Campo *Story point estimate* leído de cada issue.
- [Backlog-UI-cliente-L1.md](Backlog-UI-cliente-L1.md) — historias de pantalla del cliente HU-90–HU-120, matriz vista ↔ backlog, recorridos §5.1 por canal, frames Figma y huecos de diseño G-02…G-10. En esa wiki, el cliente asegurado es el nivel **L1** de los carriles de Lucid; este plan lo llama simplemente *cliente*.
- `Backlog-refinado-semana-3.md` — épicos, olas de priorización, relación HA → HU, escala de SP.
- `Velocidad-Equipo.md` — plantillas `EstimaciónHUBase` (12 h / 5 SP) y `VelocidadEquipo` (12 h/semana, 4 desarrolladores).
- Transcripción MISW4501-202614-S7C1 — duración de los sprints, recomendación de aliviar el Sprint 1, advertencia sobre el canal móvil.
