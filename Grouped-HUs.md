# Historias agrupadas — web y móvil

Plan para el siguiente ajuste en **SOLV** (`uniandes-team-proyecto.atlassian.net`). Cada padre cubre **un canal**. Web y móvil que comparten una función son una pareja de padres, no una sola historia. Las hijas siguen siendo **Tareas** sin estimación. El enlace es **Relates**.

**El Sprint 1 no se toca.** Núcleo, BFF, JWT, harness, laboratorio y demás plataforma **no se agrupan y no se reestiman**.

| Sprint en Jira | Id | Qué se hace | SP |
| --- | ---: | --- | ---: |
| SCRUM Sprint 1 | 1 | No se toca. Sigue cerrado | **40** |
| SCRUM Sprint 2 | 37 | Padres de canal en este sprint | **35** |
| SCRUM Sprint 3 | 38 | Padres de canal en este sprint | **55** |
| | | **Total** | **130** |

Campo de puntos en Jira: **Story point estimate**. Los padres HU-144 a HU-154 y HU-155 a HU-162 **ya existen** en SOLV. HU-155 es SOLV-254, HU-156 es SOLV-255, HU-157 es SOLV-256, HU-158 es SOLV-257, HU-159 es SOLV-258, HU-160 es SOLV-259, HU-161 es SOLV-260 y HU-162 es SOLV-261. No se crea una segunda copia.

Los puntos de cada padre son una parte del total que ese grupo tiene hoy. Si los dos canales ya tenían puntos dentro del sprint, se respeta ese reparto. Si un canal solo estaba en el backlog, el total del padre actual se parte para que los dos padres queden con al menos 1 SP y la suma del grupo no cambie. Los puntos viejos del backlog no se vuelven a sumar.

En este proyecto, Tarea e Historia de usuario están al mismo nivel. Una Tarea no aparece en la lista de hijas de la Historia: el vínculo es **Relates**, y el campo **Parent** de la hija sigue apuntando a su épico E1–E7. No cambiar ese épico.

## Cómo se aplica

Los padres ya están en SOLV, con el resumen, la definición del canal y los puntos de esta página. Cada hija Relates solo a su padre de canal. El Relates viejo, el que mezclaba el otro canal, ya se borró.

1. Dejar cada hija como **Tarea**, con su descripción original y la estimación en blanco. No cambiar el épico del campo Parent.
2. No tocar el Sprint 1 ni las historias de [Plataforma y núcleo que no cambian](#plataforma-y-núcleo-que-no-cambian).

La sesión del Sprint 3 sigue siendo **un solo padre**, el de la app. No se crea padre web de sesión: el login web (HU-103) está en el Sprint 1 cerrado.

---

## Sprint 1 — no se toca · 40 SP

No se crean padres, no se convierten historias a Tarea, no se limpian estimaciones y no se mueve nada de este sprint.

Las 12 SP de canal que siguen aquí, más las 28 SP de plataforma de más abajo, dejan el sprint en 40.

| Jira | HU | Resumen | Dónde está | SP que se dejan |
| --- | --- | --- | --- | ---: |
| SOLV-101 | HU-8 | Shell UI Web | Sprint 1 · Done | 2 |
| SOLV-218 | HU-93 | Shell de navegación cliente (Android) | Sprint 1 · Done | 2 |
| SOLV-214 | HU-95 | Splash de primer arranque | Sprint 1 · Done | 2 |
| SOLV-219 | HU-94 | Idioma y región (Android) | Sprint 1 · Done | 3 |
| SOLV-227 | HU-103 | Login web (misma cuenta) | Sprint 1 · In Review | 3 |

HU-107 (SOLV-231) y HU-108 (SOLV-232) siguen en el backlog, con su estimación. No tienen padre en este plan.

---

## Sprint 2 — los padres suman 9 SP · el sprint sigue en 35

Las 26 SP de núcleo, BFF y laboratorio no cambian. Los 9 SP de canal que ya están en los padres se reparten entre portal y app. Las Tareas siguen sin puntos.

### HU-144 · Cotización en el portal — 2 SP · SOLV-245 · editar

**Como** asesor o cliente en el portal, **quiero** pedir y ver la oferta firme (prima, moneda, vigencia), **para** cerrar la cotización sin duplicar el cálculo.

El asesor arma la cotización en el back-office. El cliente puede pedir el precio del ramo único y ver esa oferta en el portal. El cálculo sigue en el núcleo.

**Vistas**

[![Cotización asesor](files/figma/hu-10-asesor-cotizacion-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=132-31)
[![Cotización con error](files/figma/hu-10-asesor-cotizacion-error-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=132-126)
[![Ver oferta web](files/figma/hu-11-ver-oferta-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=6-162)
[![Nueva cotización web](files/figma/hu-104-nueva-cotizacion-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=6-128)

**Aceptación**

```gherkin
# language: es
Característica: Cotización en el portal
  Escenario: El asesor arma la oferta
    Dado el ramo y los datos de riesgo
    Cuando pide la cotización
    Entonces ve prima, moneda y vigencia de la oferta firme

  Escenario: El dato no sirve
    Dado un valor asegurado fuera de rango
    Entonces el botón de continuar queda bloqueado

  Escenario: El cliente ve esa oferta
    Dado una oferta ya calculada
    Cuando abre Ver oferta en el portal
    Entonces ve la misma prima, moneda y vigencia
    Y puede pedir la cotización del ramo único sin un segundo cálculo
```

| Jira | TASK | Resumen | Dónde está | Acción |
| --- | --- | --- | --- | --- |
| SOLV-103 | TASK-10 | UI web cotización | Sprint 2 · Tarea · sin SP | Sigue enlazada a HU-144 |
| SOLV-237 | TASK-113 | Ver oferta (web) | Sprint 2 · Tarea · sin SP | Sigue enlazada a HU-144 |
| SOLV-228 | TASK-104 | Cotización in-app web | Sprint 2 · Tarea · sin SP | Sigue enlazada a HU-144 |

### HU-155 · Cotización en la app — 3 SP · SOLV-254 · SCRUM Sprint 2

**Como** cliente en la app, **quiero** ver el precio firme y, si quiero, pedir la cotización del ramo único, **para** decidir sin salir del flujo de compra.

La pantalla muestra prima, moneda y vigencia de la oferta que ya calculó el núcleo. La cotización in-app es un camino opcional sobre ese mismo cálculo.

**Vistas**

[![Ver oferta Android](files/figma/hu-11-ver-oferta-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=4-223)
[![Nueva cotización Android](files/figma/hu-92-nueva-cotizacion-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=4-181)

**Aceptación**

```gherkin
# language: es
Característica: Cotización en la app
  Escenario: Ver la oferta firme
    Dado una oferta ya calculada por el núcleo
    Cuando abre Ver oferta
    Entonces ve prima, moneda y vigencia

  Escenario: Cotizar sin salir de la app
    Dado el ramo único
    Cuando completa Nueva cotización
    Entonces recibe la oferta de ese mismo cálculo
    Y el camino es opcional
```

| Jira | TASK | Resumen | Dónde está | Acción |
| --- | --- | --- | --- | --- |
| SOLV-104 | TASK-11 | Ver oferta (Android) | Sprint 2 · Tarea · sin SP | El enlace Relates pasa de HU-144 a HU-155 |
| SOLV-217 | TASK-92 | Cotización in-app (1 ramo) | Sprint 2 · Tarea · sin SP | El enlace Relates pasa de HU-144 a HU-155 |

### HU-145 · Alta y consentimiento en la app — 2 SP · SOLV-246 · editar

**Como** nuevo cliente en la app, **quiero** registrarme con datos y documento y otorgar o revocar el consentimiento, **para** que la cuenta quede asociada a la póliza.

El alta pide foto de una cara del documento y no usa OCR. Después de esa foto y antes del consentimiento, un stub de prueba de vida devuelve ok o no. El consentimiento de habeas data es auditable.

**Vistas**

[![Onboarding](files/figma/hu-45-onboarding-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=4-6)
[![Consentimiento Android](files/figma/hu-46-consentimiento-datos-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=4-49)

TASK-48 (prueba de vida) no tiene PNG.

**Aceptación**

```gherkin
# language: es
Característica: Alta y consentimiento en la app
  Escenario: Registro con documento
    Dado un cliente nuevo
    Cuando envía datos y la foto de una cara del documento
    Entonces la cuenta queda creada sin OCR

  Escenario: Prueba de vida
    Dado un cliente nuevo
    Cuando envía la foto del documento y el selfie
    Entonces el stub devuelve ok
    Y el flujo sigue al consentimiento

  Escenario: Otorgar consentimiento
    Cuando otorga el tratamiento de datos
    Entonces llega a Inicio
    Y la marca queda auditable

  Escenario: Revocar
    Dado un consentimiento otorgado
    Cuando lo revoca desde Perfil
    Entonces el estado pasa a revocado sin volver al onboarding
```

| Jira | TASK | Resumen | Dónde está | Acción |
| --- | --- | --- | --- | --- |
| SOLV-138 | TASK-45 | Onboarding con datos y documento | Sprint 2 · Tarea · sin SP | Sigue enlazada a HU-145 |
| SOLV-139 | TASK-46 | Consentimiento de datos | Sprint 2 · Tarea · sin SP | Sigue enlazada a HU-145 |
| SOLV-141 | TASK-48 | Onboarding con prueba de vida (stub) | Sprint 2 · Tarea · sin SP | Pasa a Tarea sin SP y Relates solo a HU-145. El Parent del épico no se toca. |

### HU-156 · Alta y consentimiento en el portal — 2 SP · SOLV-255 · SCRUM Sprint 2

**Como** nuevo cliente en el navegador, **quiero** crear la cuenta sin cámara y otorgar el consentimiento de datos, **para** asociar la póliza sin ir a una oficina.

El registro no pide foto ni biometría. El consentimiento del alta es el mismo tratamiento de datos que en la app.

**Vistas**

[![Registro web](files/figma/hu-102-registro-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=4-55)
[![Consentimiento web](files/figma/hu-46-consentimiento-datos-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=4-80)

**Aceptación**

```gherkin
# language: es
Característica: Alta y consentimiento en el portal
  Escenario: Crear la cuenta en el navegador
    Dado un cliente nuevo
    Cuando completa el registro
    Entonces no se pide foto ni biometría

  Escenario: Consentimiento del alta
    Cuando otorga el tratamiento de datos
    Entonces la póliza queda asociada a esa cuenta
    Y el tratamiento es el mismo que en la app
```

| Jira | TASK | Resumen | Dónde está | Acción |
| --- | --- | --- | --- | --- |
| SOLV-226 | TASK-102 | Registro web | Sprint 2 · Tarea · sin SP | El enlace Relates pasa de HU-145 a HU-156 |
| SOLV-239 | TASK-115 | Consentimiento de datos (web) | Sprint 2 · Tarea · sin SP | El enlace Relates pasa de HU-145 a HU-156 |

---

## Sprint 3 — los padres suman 31 SP · el sprint sigue en 55

Las 24 SP de núcleo, perfilamiento, JWT y E2E no cambian. Los 31 SP de canal que ya están en los padres se reparten por canal. Las Tareas siguen sin puntos.

### HU-150 · Aviso de siniestro en la app — 5 SP · SOLV-247 · editar

**Como** cliente en la app, **quiero** abrir el aviso con evidencia y ver que quedó recibido, **para** no repetir el reporte.

El formulario pide la póliza vigente y, en el momento de la foto, el permiso de cámara. En ese mismo paso caben un video corto, el recibo o el daño extra, y un soporte escaneado con recorte que queda adjunto al aviso. La ubicación es opcional. La confirmación muestra el `siniestroId`.

**Vistas**

[![Aviso Android](files/figma/hu-22-aviso-siniestro-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=6-394)
[![Permiso de cámara](files/figma/hu-101-permiso-camara-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=70-677)
[![Permiso de fotos](files/figma/hu-101-permiso-fotos-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=70-692)
[![Confirmación](files/figma/hu-97-confirmacion-siniestro-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=54-557)
[![Evidencia](files/figma/hu-23-evidencia-siniestro-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=6-451)
[![Permiso de ubicación](files/figma/hu-24-permiso-ubicacion-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=66-592)
[![Ubicación denegada](files/figma/hu-24-evidencia-geo-denegada-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=66-599)

TASK-38, TASK-42 y TASK-43 no tienen PNG.

**Aceptación**

```gherkin
# language: es
Característica: Aviso de siniestro en la app
  Escenario: Abrir el aviso
    Dado una póliza vigente
    Cuando envía el formulario con una foto
    Entonces el permiso de cámara se pide en ese momento
    Y la confirmación muestra el siniestroId

  Escenario: Evidencia del aviso
    Dado el paso de la foto
    Cuando adjunta un video corto, el recibo o daño extra, y un soporte escaneado con recorte
    Entonces esos archivos quedan en el aviso

  Escenario: Ubicación opcional
    Cuando niega el permiso de ubicación
    Entonces el aviso sigue y la evidencia queda sin geoetiqueta
```

| Jira | TASK | Resumen | Dónde está | Acción |
| --- | --- | --- | --- | --- |
| SOLV-115 | TASK-22 | Reportar siniestro | Sprint 3 · Tarea · sin SP | Sigue enlazada a HU-150 |
| SOLV-224 | TASK-101 | Permisos JIT de cámara y fotos | Sprint 3 · Tarea · sin SP | Sigue enlazada a HU-150 |
| SOLV-221 | TASK-97 | Confirmación de aviso de siniestro (Android) | Sprint 3 · Tarea · sin SP | Sigue enlazada a HU-150 |
| SOLV-116 | TASK-23 | Una foto del siniestro | Sprint 3 · Tarea · sin SP | Sigue enlazada a HU-150 |
| SOLV-117 | TASK-24 | Geoetiquetar evidencia | Sprint 3 · Tarea · sin SP | Sigue enlazada a HU-150 |
| SOLV-131 | TASK-38 | Recibo / daño extra | Sprint 3 · Tarea · sin SP | Pasa a Tarea sin SP y Relates solo a HU-150. El Parent del épico no se toca. |
| SOLV-135 | TASK-42 | Escaneo de documentos | Sprint 3 · Tarea · sin SP | Pasa a Tarea sin SP y Relates solo a HU-150. El Parent del épico no se toca. |
| SOLV-136 | TASK-43 | Carga de soporte digitalizado | Sprint 3 · Tarea · sin SP | Pasa a Tarea sin SP y Relates solo a HU-150. El Parent del épico no se toca. |

### HU-157 · Aviso de siniestro en el portal y back-office — 6 SP · SOLV-256 · SCRUM Sprint 3

**Como** cliente en el portal y como operador, **quiero** reportar el aviso con un archivo y cerrarlo en escritorio, **para** que el caso de la calle y la gestión sean el mismo.

El cliente adjunta un archivo y, si quiere, la ubicación del navegador. El operador ve la cola, decide con motivo y autoriza el pago simulado de bajo monto.

**Vistas**

[![Aviso web](files/figma/hu-22-aviso-siniestro-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=7-191)
[![Evidencia web](files/figma/hu-100-evidencia-siniestro-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=7-216)
[![Cola de avisos](files/figma/hu-26-cola-avisos-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=135-129)
[![Cola vacía](files/figma/hu-26-cola-avisos-vacia-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=135-247)
[![Decisión](files/figma/hu-27-aviso-decision-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=136-189)
[![Decisión sin motivo](files/figma/hu-27-aviso-decision-sin-motivo-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=136-235)
[![Pago de bajo monto](files/figma/hu-29-pago-parametrico-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=136-282)
[![Reintento de pago](files/figma/hu-29-pago-reintento-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=136-357)

TASK-110 (confirmación web) no tiene PNG.

**Aceptación**

```gherkin
# language: es
Característica: Aviso de siniestro en el portal y back-office
  Escenario: El cliente reporta en el portal
    Cuando adjunta un archivo
    Entonces el aviso queda recibido
    Y la ubicación del navegador es opcional

  Escenario: El operador decide
    Dado un aviso en la cola
    Cuando rechaza sin motivo
    Entonces la acción queda bloqueada
    Y al aprobar un bajo monto el pago simulado deja un comprobante
    Y un reintento no crea otro comprobante
```

| Jira | TASK | Resumen | Dónde está | Acción |
| --- | --- | --- | --- | --- |
| SOLV-119 | TASK-26 | Ver aviso en back-office | Sprint 3 · Tarea · sin SP | El enlace Relates pasa de HU-150 a HU-157 |
| SOLV-120 | TASK-27 | Aprobar o rechazar aviso | Sprint 3 · Tarea · sin SP | El enlace Relates pasa de HU-150 a HU-157 |
| SOLV-122 | TASK-29 | Pagar siniestro de bajo monto (stub) | Sprint 3 · Tarea · sin SP | El enlace Relates pasa de HU-150 a HU-157 |
| SOLV-240 | TASK-116 | Reportar siniestro (web) | Sprint 3 · Tarea · sin SP | El enlace Relates pasa de HU-150 a HU-157 |
| SOLV-234 | TASK-110 | Confirmación de aviso de siniestro (web) | Sprint 3 · Tarea · sin SP | El enlace Relates pasa de HU-150 a HU-157 |
| SOLV-225 | TASK-100 | Evidencia web (archivo y geo del navegador) | Sprint 3 · Tarea · sin SP | El enlace Relates pasa de HU-150 a HU-157 |

### HU-149 · Aceptar, emitir y consultar en el portal — 4 SP · SOLV-248 · editar

**Como** asesor o cliente en el portal, **quiero** aceptar la oferta, ver emisión o rechazo, y consultar la póliza, **para** cerrar la suscripción con el estado real del núcleo.

El asesor acepta, firma y emite en una pantalla. El cliente ve el progreso, el rechazo con motivo, la lista y el detalle. TASK-18 queda aquí porque su texto es el detalle web. HU-83 (framework E2E) no es hija.

**Vistas**

[![Emisión asesor](files/figma/hu-19-asesor-emision-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=134-79)
[![Emisión rechazada](files/figma/hu-19-asesor-emision-rechazo-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=134-161)
[![Emisión en progreso](files/figma/hu-20-emision-progreso-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=6-186)
[![Póliza emitida](files/figma/hu-20-poliza-emitida-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=6-191)
[![Suscripción rechazada](files/figma/hu-99-suscripcion-rechazada-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=6-199)
[![Lista de pólizas](files/figma/hu-47-lista-polizas-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=5-43)
[![Detalle de póliza](files/figma/hu-18-detalle-poliza-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=7-122)

**Aceptación**

```gherkin
# language: es
Característica: Aceptar, emitir y consultar en el portal
  Escenario: El asesor emite
    Dado una oferta aceptada
    Cuando firma y emite en la misma pantalla
    Entonces ve la póliza emitida o el rechazo con motivo

  Escenario: El cliente consulta
    Dado una póliza del núcleo
    Cuando abre la lista y el detalle
    Entonces ve coberturas, vigencia y estado
    Y no puede renovar ni cancelar
```

| Jira | TASK | Resumen | Dónde está | Acción |
| --- | --- | --- | --- | --- |
| SOLV-112 | TASK-19 | UI web suscripción y emisión | Sprint 3 · Tarea · sin SP | Sigue enlazada a HU-149 |
| SOLV-111 | TASK-18 | Consultar póliza emitida | Sprint 3 · Tarea · sin SP | Sigue enlazada a HU-149 |
| SOLV-238 | TASK-114 | Aceptar y póliza (web) | Sprint 3 · Tarea · sin SP | Sigue enlazada a HU-149 |
| SOLV-236 | TASK-112 | UI de suscripción rechazada (web) | Sprint 3 · Tarea · sin SP | Sigue enlazada a HU-149 |
| SOLV-242 | TASK-118 | Lista de pólizas (web) | Sprint 3 · Tarea · sin SP | Sigue enlazada a HU-149 |

### HU-158 · Aceptar, emitir y consultar en la app — 4 SP · SOLV-257 · SCRUM Sprint 3

**Como** cliente en la app, **quiero** aceptar la oferta, ver la póliza emitida o el rechazo con motivo, y consultar la cobertura, **para** cerrar el recorrido en el teléfono.

Durante la emisión no hay navegación. El rechazo no muestra número de póliza. La consulta es de solo lectura. Sin red, las mismas vistas de Pólizas muestran la cobertura y la credencial en caché. Al volver la red, la app sincroniza y muestra el aviso.

**Vistas**

[![Emisión en progreso](files/figma/hu-20-emision-progreso-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=4-261)
[![Póliza emitida](files/figma/hu-20-poliza-emitida-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=4-275)
[![Suscripción rechazada](files/figma/hu-99-suscripcion-rechazada-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=4-287)
[![Lista de pólizas](files/figma/hu-47-lista-polizas-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=5-239)
[![Detalle de póliza](files/figma/hu-18-detalle-poliza-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=5-297)

TASK-51 y TASK-52 no tienen PNG.

**Aceptación**

```gherkin
# language: es
Característica: Aceptar, emitir y consultar en la app
  Escenario: Emitir en el teléfono
    Cuando acepta la oferta
    Entonces la navegación se oculta hasta ver la póliza emitida o el rechazo
    Y el rechazo muestra el motivo y no un número de póliza

  Escenario: Consultar la cobertura
    Dado el destino Pólizas
    Cuando abre una póliza
    Entonces ve coberturas, vigencia y estado
    Y no puede renovar, modificar ni cancelar

  Escenario: Sin red
    Dado las mismas vistas de Pólizas
    Cuando no hay red
    Entonces ve la cobertura y la credencial en caché
    Y al volver la red la app sincroniza y muestra el aviso
    Y no puede renovar, modificar ni cancelar
```

| Jira | TASK | Resumen | Dónde está | Acción |
| --- | --- | --- | --- | --- |
| SOLV-113 | TASK-20 | UI móvil aceptar y póliza | Sprint 3 · Tarea · sin SP | El enlace Relates pasa de HU-149 a HU-158 |
| SOLV-223 | TASK-99 | UI de suscripción rechazada (Android) | Sprint 3 · Tarea · sin SP | El enlace Relates pasa de HU-149 a HU-158 |
| SOLV-140 | TASK-47 | Consulta de póliza (payload ligero) | Sprint 3 · Tarea · sin SP | El enlace Relates pasa de HU-149 a HU-158 |
| SOLV-144 | TASK-51 | Billetera offline | Sprint 3 · Tarea · sin SP | Pasa a Tarea sin SP y Relates solo a HU-158. El Parent del épico no se toca. |
| SOLV-145 | TASK-52 | Sincronizar billetera al recuperar red | Sprint 3 · Tarea · sin SP | Pasa a Tarea sin SP y Relates solo a HU-158. El Parent del épico no se toca. |

### HU-154 · Renovar y cancelar en back-office — 2 SP · SOLV-249 · editar

**Como** operador, **quiero** renovar o cancelar en escritorio, y que el cliente lea el aviso en el portal, **para** que el comando viva en back-office y el resultado se vea en el canal web.

Renovar exige vigencia o ventana de gracia. Cancelar exige motivo y no se repite. El cliente no ejecuta el comando.

**Vistas**

[![Renovar](files/figma/hu-59-renovar-poliza-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=137-312)
[![No vigente](files/figma/hu-59-renovar-no-vigente-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=137-381)
[![Cancelar](files/figma/hu-61-cancelar-poliza-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=137-450)
[![Ya cancelada](files/figma/hu-61-cancelar-ya-cancelada-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=137-519)
[![Aviso de vencimiento](files/figma/hu-64-aviso-vencimiento-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=7-145)
[![Aviso de renovación](files/figma/hu-65-aviso-renovacion-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=7-168)

**Aceptación**

```gherkin
# language: es
Característica: Renovar y cancelar en back-office
  Escenario: Renovar
    Dado una póliza vigente o en ventana de gracia
    Cuando el operador renueva
    Entonces la vigencia nueva queda en el núcleo
    Y una póliza no vigente no se renueva

  Escenario: Cancelar
    Cuando cancela con motivo
    Entonces la acción no se puede repetir

  Escenario: El cliente solo lee
    Dado el aviso en el portal
    Entonces ve el vencimiento o la renovación
    Y no ejecuta el comando
```

| Jira | TASK | Resumen | Dónde está | Acción |
| --- | --- | --- | --- | --- |
| SOLV-152 | TASK-59 | Renovar póliza | Sprint 3 · Tarea · sin SP | Sigue enlazada a HU-154 |
| SOLV-154 | TASK-61 | Cancelar póliza | Sprint 3 · Tarea · sin SP | Sigue enlazada a HU-154 |
| SOLV-243 | TASK-119 | Aviso de vencimiento (web) | Sprint 3 · Tarea · sin SP | Sigue enlazada a HU-154 |
| SOLV-244 | TASK-120 | Aviso de renovación (web) | Sprint 3 · Tarea · sin SP | Sigue enlazada a HU-154 |

### HU-159 · Avisos de vigencia en la app — 2 SP · SOLV-258 · SCRUM Sprint 3

**Como** cliente en la app, **quiero** leer que la póliza está por vencer y que la renovación quedó vigente, **para** enterarme sin ejecutar el comando del operador.

Las dos pantallas son de lectura. Renovar y cancelar siguen en el padre de back-office.

**Vistas**

[![Vencimiento](files/figma/hu-64-aviso-vencimiento-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=5-349)
[![Renovación](files/figma/hu-65-aviso-renovacion-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=5-398)

**Aceptación**

```gherkin
# language: es
Característica: Avisos de vigencia en la app
  Escenario: Leer el vencimiento
    Dado una póliza por vencer
    Cuando abre el aviso
    Entonces ve la fecha y no puede renovar

  Escenario: Leer la renovación
    Dado una renovación ya vigente
    Entonces ve que quedó vigente
    Y no ejecuta el comando del operador

  Escenario: Push de vigencia
    Dado el aviso de vencimiento o de renovación
    Entonces también puede llegar como push
```

| Jira | TASK | Resumen | Dónde está | Acción |
| --- | --- | --- | --- | --- |
| SOLV-157 | TASK-64 | Aviso de vencimiento | Sprint 3 · Tarea · sin SP | El enlace Relates pasa de HU-154 a HU-159 |
| SOLV-158 | TASK-65 | Aviso de renovación efectiva | Sprint 3 · Tarea · sin SP | El enlace Relates pasa de HU-154 a HU-159 |

### HU-151 · Lista de siniestros en la app — 1 SP · SOLV-250 · editar

**Como** cliente en la app, **quiero** ver la lista de avisos y abrir el detalle, **para** saber en qué va el caso sin llamar a soporte.

El estado lo lee del núcleo. HU-30 (máquina de estados, 3 SP) no es hija. Sigue estimada en el Sprint 3. Desde la lista se abre un catálogo stub de prestadores en el mapa, ordenado por distancia, y el pedido de asistencia con la ubicación actual. No hay rastreo en segundo plano. Si niega la ubicación, el mapa y el pedido no abren. El estado del caso también puede llegar como push.

**Vistas**

[![Lista Android](files/figma/hu-31-lista-siniestros-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=6-324)

TASK-98 (detalle Android) no tiene PNG. TASK-39, TASK-40 y TASK-41 no tienen PNG.

**Aceptación**

```gherkin
# language: es
Característica: Lista de siniestros en la app
  Escenario: Ver el caso
    Dado avisos del núcleo
    Cuando abre la lista y un detalle
    Entonces ve el estado del caso
    Y el estado también puede llegar como push
    Y no aprueba ni paga

  Escenario: Prestadores y asistencia
    Dado la lista de siniestros
    Cuando abre el mapa
    Entonces ve el catálogo stub ordenado por distancia
    Y puede pedir asistencia con la ubicación actual

  Escenario: Ubicación denegada
    Cuando niega el permiso de ubicación
    Entonces el mapa y el pedido no abren
```

| Jira | TASK | Resumen | Dónde está | Acción |
| --- | --- | --- | --- | --- |
| SOLV-124 | TASK-31 | Lista de siniestros (Android) | Sprint 3 · Tarea · sin SP | Sigue enlazada a HU-151 |
| SOLV-222 | TASK-98 | Detalle de siniestro (Android) | Sprint 3 · Tarea · sin SP | Sigue enlazada a HU-151 |
| SOLV-132 | TASK-39 | Mapa de prestadores (stub) | Sprint 3 · Tarea · sin SP | Pasa a Tarea sin SP y Relates solo a HU-151. El Parent del épico no se toca. |
| SOLV-133 | TASK-40 | Prestadores cercanos | Sprint 3 · Tarea · sin SP | Pasa a Tarea sin SP y Relates solo a HU-151. El Parent del épico no se toca. |
| SOLV-134 | TASK-41 | Asistencia en sitio (stub) | Sprint 3 · Tarea · sin SP | Pasa a Tarea sin SP y Relates solo a HU-151. El Parent del épico no se toca. |

### HU-160 · Lista de siniestros en el portal — 1 SP · SOLV-259 · SCRUM Sprint 3

**Como** cliente en el portal, **quiero** ver Mis siniestros y el detalle, **para** seguir el caso en escritorio con el mismo estado del núcleo.

No aprueba ni paga. Eso es del operador.

**Vistas**

[![Lista web](files/figma/hu-31-lista-siniestros-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=5-72)

TASK-111 (detalle web) no tiene PNG.

**Aceptación**

```gherkin
# language: es
Característica: Lista de siniestros en el portal
  Escenario: Seguir el caso
    Dado el mismo estado del núcleo
    Cuando abre Mis siniestros y el detalle
    Entonces ve el caso en escritorio
    Y no aprueba ni paga
```

| Jira | TASK | Resumen | Dónde está | Acción |
| --- | --- | --- | --- | --- |
| SOLV-241 | TASK-117 | Lista de siniestros (web) | Sprint 3 · Tarea · sin SP | El enlace Relates pasa de HU-151 a HU-160 |
| SOLV-235 | TASK-111 | Detalle de siniestro (web) | Sprint 3 · Tarea · sin SP | El enlace Relates pasa de HU-151 a HU-160 |

### HU-152 · Pago paramétrico en la app — 1 SP · SOLV-251 · editar

**Como** cliente en la app, **quiero** ver el resumen que Solventa guardó y el aviso del pago, **para** entender el disparo sin el mensaje del tercero.

El núcleo del evento y del pago (HU-32, HU-33, HU-34) no es hijo. Sigue estimado en el Sprint 3.

**Vistas**

[![Paramétrico Android](files/figma/hu-36-parametrico-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=6-500)

TASK-35 usa esa misma pantalla.

**Aceptación**

```gherkin
# language: es
Característica: Pago paramétrico en la app
  Escenario: Ver el disparo
    Dado un pago que Solventa ya guardó
    Cuando abre el resumen
    Entonces ve el aviso del pago
    Y el aviso del pago también puede llegar como push
    Y no ve el mensaje del tercero
```

| Jira | TASK | Resumen | Dónde está | Acción |
| --- | --- | --- | --- | --- |
| SOLV-129 | TASK-36 | Vista móvil paramétrico | Sprint 3 · Tarea · sin SP | Sigue enlazada a HU-152 |
| SOLV-128 | TASK-35 | Aviso de pago paramétrico | Sprint 3 · Tarea · sin SP | Sigue enlazada a HU-152 |

### HU-161 · Pago paramétrico en el portal — 1 SP · SOLV-260 · SCRUM Sprint 3

**Como** cliente en el portal, **quiero** ver la trazabilidad que Solventa guardó del pago paramétrico, **para** conservar la evidencia en escritorio.

**Vistas**

[![Paramétrico web](files/figma/hu-36-parametrico-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=7-241)

**Aceptación**

```gherkin
# language: es
Característica: Pago paramétrico en el portal
  Escenario: Conservar la evidencia
    Dado el pago que Solventa guardó
    Cuando abre la vista web
    Entonces ve la trazabilidad en escritorio
```

| Jira | TASK | Resumen | Dónde está | Acción |
| --- | --- | --- | --- | --- |
| SOLV-130 | TASK-37 | Vista web paramétrico | Sprint 3 · Tarea · sin SP | El enlace Relates pasa de HU-152 a HU-161 |

### HU-153 · Oferta de vida hipotecario en la app — 1 SP · SOLV-252 · editar

**Como** cliente en la app, dentro del flujo de crédito, **quiero** ver la oferta que armó Solventa, **para** decidir en originación.

HU-53, HU-54, HU-55 y HU-56 son núcleo de perfilamiento. No son hijas y conservan sus puntos en el Sprint 3.

**Vistas**

[![Oferta Android](files/figma/hu-57-oferta-hipotecario-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=5-200)

**Aceptación**

```gherkin
# language: es
Característica: Oferta de vida hipotecario en la app
  Escenario: Ver la oferta en originación
    Dado una oferta que armó Solventa
    Cuando el cliente la abre dentro del crédito
    Entonces ve prima y coberturas para decidir
    Y el perfilamiento del núcleo no es parte de esta pantalla
```

| Jira | TASK | Resumen | Dónde está | Acción |
| --- | --- | --- | --- | --- |
| SOLV-150 | TASK-57 | UI móvil oferta vida hipotecario | Sprint 3 · Tarea · sin SP | Sigue enlazada a HU-153 |

### HU-162 · Oferta de vida hipotecario en el portal — 1 SP · SOLV-261 · SCRUM Sprint 3

**Como** cliente o asesor en el portal, **quiero** ver esa misma oferta interna, **para** explicarla o aceptarla sin salir del flujo de crédito.

**Vistas**

[![Oferta web](files/figma/hu-105-oferta-hipotecario-web.png)](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=7-292)

TASK-58 no tiene un PNG aparte.

**Aceptación**

```gherkin
# language: es
Característica: Oferta de vida hipotecario en el portal
  Escenario: Explicar o aceptar
    Dado la oferta interna de Solventa
    Cuando el cliente o el asesor la abre en el portal
    Entonces ve la misma oferta sin salir del flujo de crédito
```

| Jira | TASK | Resumen | Dónde está | Acción |
| --- | --- | --- | --- | --- |
| SOLV-229 | TASK-105 | Oferta vida hipotecario web (cliente) | Sprint 3 · Tarea · sin SP | El enlace Relates pasa de HU-153 a HU-162 |
| SOLV-151 | TASK-58 | UI web perfil y oferta | Sprint 3 · Tarea · sin SP | El enlace Relates pasa de HU-153 a HU-162 |

### HU-148 · Sesión en la app — 2 SP · SOLV-253 · editar

**Como** cliente recurrente, **quiero** entrar con correo y contraseña, y con huella o rostro cuando el dispositivo puede, **para** abrir la cuenta sin un segundo registro.

Un solo padre. El login web HU-103 se queda en el Sprint 1, con sus 3 SP. JWT y roles (HU-74, HU-75, HU-76) no son hijas. Si la biometría falla o el dispositivo no puede usarla, correo y contraseña siguen. El login no pide foto de documento. El tab Perfil muestra la identidad y abre el consentimiento que ya existe, y cerrar sesión vuelve a Login. Después del ingreso, Inicio muestra la oferta vigente, el atajo a la póliza, el siniestro en curso y la card de vida hipotecario cuando hay originación. Nueva cotización queda debajo de Aceptar oferta.

**Vistas**

[![Login](files/figma/hu-90-login-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=4-23)
[![Login con error](files/figma/hu-90-login-error-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=53-525)
[![Hub Perfil](files/figma/hu-91-hub-perfil-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=6-559)
[![Cerrar sesión](files/figma/hu-91-overlay-cerrar-sesion-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=54-768)
[![Inicio Android](files/figma/hu-96-inicio-android.png)](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=4-138)

TASK-49 y TASK-50 no tienen PNG.

**Aceptación**

```gherkin
# language: es
Característica: Sesión en la app
  Escenario: Ingreso
    Dado un cliente que ya tiene cuenta
    Cuando ingresa correo y contraseña válidos
    Entonces abre Inicio
    Y no hay foto de documento

  Escenario: Huella o rostro
    Dado el mismo login
    Cuando el dispositivo ofrece huella o rostro
    Entonces abre Inicio
    Y si falla, o el dispositivo no puede usarla, correo y contraseña siguen

  Escenario: Error en la misma pantalla
    Dado credenciales inválidas
    Entonces el error es un estado del login, no otra ruta

  Escenario: Perfil y cierre
    Dado el tab Perfil
    Cuando confirma Cerrar sesión
    Entonces vuelve a Login
    Y la fila de consentimiento abre la pantalla ya existente

  Escenario: Inicio
    Dado una sesión abierta
    Cuando abre Inicio
    Entonces ve la oferta vigente, el atajo a la póliza y el siniestro en curso
    Y Nueva cotización queda debajo de Aceptar oferta
```

| Jira | TASK | Resumen | Dónde está | Acción |
| --- | --- | --- | --- | --- |
| SOLV-215 | TASK-90 | Login con correo y contraseña | Sprint 3 · Tarea · sin SP | Sigue enlazada a HU-148 |
| SOLV-142 | TASK-49 | Autenticación biométrica | Sprint 3 · Tarea · sin SP | Pasa a Tarea sin SP y Relates solo a HU-148. El Parent del épico no se toca. |
| SOLV-143 | TASK-50 | Fallback de biometría | Sprint 3 · Tarea · sin SP | Pasa a Tarea sin SP y Relates solo a HU-148. El Parent del épico no se toca. |
| SOLV-216 | TASK-91 | Hub Perfil y cierre de sesión | Sprint 3 · Tarea · sin SP | Pasa a Tarea sin SP y Relates solo a HU-148. El Parent del épico no se toca. |
| SOLV-220 | TASK-96 | Inicio del cliente (Android) | Sprint 3 · Tarea · sin SP | Pasa a Tarea sin SP y Relates solo a HU-148. El Parent del épico no se toca. |

---

## Plataforma y núcleo que no cambian

Estas historias **no se agrupan y no se reestiman**. Hace falta dejarlas así para que, al repartir solo los puntos de canal que ya están en los padres, el Sprint 2 siga en 35 y el Sprint 3 en 55.

### SCRUM Sprint 1 — 28 SP, sin cambio

| Jira | HU | Resumen | SP que se dejan |
| --- | --- | --- | ---: |
| SOLV-94 | HU-1 | Catálogo mínimo (1 ramo) | 2 |
| SOLV-95 | HU-2 | Publicar catálogo al socio | 2 |
| SOLV-96 | HU-3 | Recibir solicitud de cotización | 2 |
| SOLV-97 | HU-4 | Calcular prima con reglas | 3 |
| SOLV-98 | HU-5 | Combinar factor de riesgo (stub) | 2 |
| SOLV-99 | HU-6 | Devolver oferta en firme | 2 |
| SOLV-100 | HU-7 | Reconsultar oferta por id | 2 |
| SOLV-163 | HU-70 | Repositorios del equipo | 2 |
| SOLV-164 | HU-71 | Imágenes Docker base | 2 |
| SOLV-171 | HU-78 | Red y clúster cloud (mínimo) | 3 |
| SOLV-178 | HU-85 | Harness unitario del núcleo (PyTest) | 2 |
| SOLV-179 | HU-86 | Harness unitario web (Karma) | 2 |
| SOLV-180 | HU-87 | Harness unitario móvil (JUnit) | 2 |

### SCRUM Sprint 2 — 26 SP, sin cambio

| Jira | HU | Resumen | SP que se dejan |
| --- | --- | --- | ---: |
| SOLV-105 | HU-12 | Aceptar oferta vigente | 2 |
| SOLV-106 | HU-13 | Decisión automática de suscripción | 2 |
| SOLV-108 | HU-15 | Cobro de prima (stub idempotente) | 2 |
| SOLV-109 | HU-16 | Emitir póliza | 3 |
| SOLV-110 | HU-17 | Firma electrónica (stub) | 2 |
| SOLV-165 | HU-72 | Contrato BFF Web | 3 |
| SOLV-166 | HU-73 | Contrato BFF Móvil | 3 |
| SOLV-172 | HU-79 | Pruebas de carga de cotización | 3 |
| SOLV-181 | HU-88 | Ambiente de integración con dobles | 3 |
| SOLV-182 | HU-89 | Ambiente cloud de experimentos | 3 |

### SCRUM Sprint 3 — 24 SP, sin cambio

| Jira | HU | Resumen | SP que se dejan |
| --- | --- | --- | ---: |
| SOLV-123 | HU-30 | Estados del siniestro | 3 |
| SOLV-125 | HU-32 | Recibir evento paramétrico (stub) | 2 |
| SOLV-126 | HU-33 | Evaluar umbral paramétrico | 2 |
| SOLV-127 | HU-34 | Disparar pago paramétrico (stub) | 2 |
| SOLV-146 | HU-53 | Consentimiento de perfilamiento | 2 |
| SOLV-147 | HU-54 | Adaptadores stub Open Finance / Open Data | 2 |
| SOLV-148 | HU-55 | Perfil y oferta explicable | 3 |
| SOLV-149 | HU-56 | Degradar perfilamiento lento | 2 |
| SOLV-167 | HU-74 | Validar JWT Web | 1 |
| SOLV-168 | HU-75 | Autorizar roles Web | 2 |
| SOLV-169 | HU-76 | Validar JWT Móvil | 2 |
| SOLV-176 | HU-83 | Framework E2E | 1 |

---

## Cuentas

El Sprint 1 no cede ni recibe puntos. En los sprints 2 y 3 los puntos de canal que ya están en los padres se reparten entre el padre del portal y el de la app. La suma de cada sprint no se mueve, y las tres siguen en 130.

| Sprint | Padres de canal | Plataforma y núcleo, o canal que se deja | Total |
| --- | --- | --- | ---: |
| Sprint 1 | **0** (no se toca) | 12 de canal + 28 de plataforma = **40** | **40** |
| Sprint 2 | 2 + 3 + 2 + 2 = **9** | **26** | **35** |
| Sprint 3 | 5 + 6 + 4 + 4 + 2 + 2 + 1 + 1 + 1 + 1 + 1 + 1 + 2 = **31** | **24** | **55** |
| | | | **130** |

Las Tareas siguen sin estimación. Esos puntos no se vuelven a poner en la hija ni se suman otra vez al padre. Si se dejaran en la Tarea y además en el padre, el sprint 2 o el 3 pasarían de 35 o de 55 y el total dejaría de ser 130.

Estas once Historias salen del backlog con 50 SP (5 en el Sprint 2 vía HU-145 y 45 en el Sprint 3) y esos puntos no se suman al padre ni a la Tarea. HU-91 sale del backlog con 3 SP y esos puntos tampoco se suman al padre ni a la Tarea. HU-96 sale del backlog con 3 SP y esos puntos tampoco se suman al padre ni a la Tarea.
