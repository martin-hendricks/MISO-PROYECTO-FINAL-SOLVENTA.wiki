# Requerimiento siniestros

Comportamiento de siniestros en los tres canales: portal cliente (`apps/web`, `bff-web`), app Android (`apps/mobile`, `bff-movil`) y back-office del operador (`apps/web` en `cms/avisos`, `bff-web`). El núcleo es `ms-siniestros`.

El enunciado ([MISW4501-202614-Proyecto.pdf](files/MISW4501-202614-Proyecto.pdf), §2.3 y §5.1) define dos recorridos:

- **R3a. Siniestro asistido.** El cliente reporta un siniestro con evidencia. El motor de reglas evalúa. El caso se aprueba y se paga, o se enruta a un perito. El cliente consulta el estado. El cliente no aprueba ni paga.
- **R3b. Siniestro paramétrico.** Un evento externo (retraso de vuelo, evento climático) dispara el pago cuando el valor cruza el umbral y la póliza está vigente. El cliente ve el depósito. No arma un aviso con foto.

La web cubre la gestión completa, incluida la cola del operador. La app cubre el momento en la calle: cámara, geoetiqueta, cola sin red, push, mapa de prestadores y asistencia en sitio (§5.2).

Este requerimiento fija el objetivo de MVP y el estado del código en la rama `develop` (`704c8f5`). En el MVP el desembolso, el evento paramétrico, el push y el catálogo de prestadores siguen siendo stubs. La integración real de pagos, telemetría, fraude, FCM y mapa queda en [Fuera de alcance](#fuera-de-alcance).

## Decisiones

- `ms-siniestros` no consulta `ms-polizas`. El BFF resuelve la póliza del cliente y envía un `SnapshotPoliza` (`poliza_id`, `numero`, `ramo`, `estado`, vigencias, `suma_asegurada`). La vigencia se evalúa después, en el motor.
- El motor corre en un worker que hace polling. Toma filas `tipo = asistido` y `estado = recibido` con `FOR UPDATE SKIP LOCKED`, en lotes de 20, cada `WORKER_INTERVALO_SEGUNDOS` (2 s por defecto). La cola es la tabla `siniestro`.
- El pago de bajo monto usa `AdaptadorDesembolsoStub`. Guarda el desembolso en memoria. `ms-pagos` no participa. La clave de idempotencia es `idem-{id.hex[:12]}` y el comprobante es `CMP-{hex10}`.
- La lectura del estado es la tabla `siniestro` y sus hijas. HA-08 midió p95 de 7,86 ms en la línea base y descartó CQRS para este recorrido.
- La evidencia va a S3 (`siniestros/{siniestro_id}/{adjunto_id}`), con URL prefirmada de 300 s. Sin bucket configurado, el adaptador en memoria responde `memoria://`.
- Tres idempotencias: cabecera `Idempotency-Key` en el alta asistida (`siniestro.clave_idempotencia`), `clave_pago` en el pago asistido, `evento_id` en el paramétrico.
- El push del MVP es un aviso in-app servido por un proveedor stub. El destino abre `parametrico` o `detalle-siniestro`.
- Perito es el estado `enrutado`. No hay rol, entidad ni red de talleres en el MVP.
- Roles del JWT: `cliente`, `asesor`, `operador`. El cliente solo ve sus filas (`uid`). El operador decide, enruta y paga. El asesor lista y lee.
- Ramo, reserva y umbral salen de `parametro_ramo`. La reserva del aviso es `min(reserva_base, suma_asegurada)`.

## Requisitos funcionales por canal

### Portal cliente (web)

| Historia | Comportamiento |
| --- | --- |
| HU-116 | Formulario de aviso: póliza vigente, fecha del hecho (no futura), descripción (1 a 1000). Si hay una sola póliza vigente, queda seleccionada. |
| HU-100 | Evidencia por archivo (dropzone). PNG, JPEG o PDF, hasta 10 MB. Ubicación del navegador, opcional. Si el navegador la bloquea, el aviso sigue sin geoetiqueta. |
| HU-110 | Confirmación con el número `SIN-…` y accesos a Mis siniestros y a Inicio. |
| HU-117 | Lista con número, ramo, fecha, estado y reserva. Vacía, error con reintento, y enlace a reportar. |
| HU-111 | Detalle de solo lectura: estado, motivo de rechazo, póliza, fecha, descripción, geo, reserva, evidencia, historial y pago. |
| HU-37 / HU-161 | Pago automático: póliza, umbral y monto guardados por Solventa, y preferencia de renovación. El cliente no ve el mensaje crudo del tercero. |

### App Android

| Historia | Comportamiento |
| --- | --- |
| HU-22 / HU-150 | Aviso con póliza vigente, fecha y descripción editables. Al continuar pasa a evidencia. La confirmación muestra el `siniestroId`. |
| HU-23 / HU-101 | Foto con permiso de cámara justo en ese paso. Si lo niega, puede elegir de la galería o seguir sin esa foto. |
| HU-24 | Ubicación justo en ese paso. Si la niega, el aviso se envía sin geoetiqueta. |
| HU-25 | Si cae la red al enviar, el aviso queda en cola con la misma clave de idempotencia. El cliente no vuelve a capturar la evidencia. |
| HU-38 | Video corto, recibo o daño extra, visibles después en la cola del operador. |
| HU-42 / HU-43 | Escaneo de soporte con recorte. Queda adjunto al aviso. |
| HU-97 | Confirmación con el número y accesos a Mis siniestros y a Inicio. |
| HU-31 / HU-151 | Lista con el estado del núcleo, chips de filtro, FAB de reportar, fila que abre detalle o el pago automático. |
| HU-98 | Detalle de solo lectura, los mismos datos que HU-111. |
| HU-35 / HU-36 / HU-152 | Aviso in-app de indemnización. Al abrirlo se ve póliza, umbral y monto. También puede llegar como push. |
| HU-39 / HU-40 / HU-41 | Mapa stub de prestadores, ordenado por distancia, y pedido de asistencia con la ubicación actual. Sin rastreo en segundo plano. Si niega la ubicación, el mapa y el pedido no abren. El catálogo por ramo, el mapa de Google y el modo cerca del siniestro están en [Requerimiento prestadores](Requerimiento-prestadores). |

### Back-office (operador, web)

| Historia | Comportamiento |
| --- | --- |
| HU-26 / HU-157 | Cola de avisos con filtros (pendientes, aprobados, rechazados, todos) y conteos. El detalle muestra evidencia, póliza, monto estimado y motivo de revisión. El operador no edita la evidencia del cliente. Un asesor ve la pantalla sin permiso de acción. |
| HU-27 | Aprobar o rechazar con auditoría (quién, cuándo, por qué). Rechazar sin motivo queda bloqueado. El cliente ve el estado nuevo en su lista. |
| HU-28 | Un aviso que no es de bajo monto se marca `enrutado`. No se exige red de talleres. |
| HU-29 | Pago simulado de bajo monto, una sola vez. El reintento devuelve el mismo comprobante y la misma clave. |

### Núcleo

| Historia | Comportamiento |
| --- | --- |
| HU-30 | Estados `recibido`, `en_evaluacion`, `decidido`, `enrutado`, `pagado`. Una transición fuera de la máquina responde 409. |
| HU-32 | `POST /v1/eventos-parametricos` recibe el evento. Reingestar el mismo `evento_id` no crea otro siniestro. |
| HU-33 | Umbral: `valor >= umbral` y póliza vigente. Si no, el caso queda decidido sin pago. |
| HU-34 | Pago paramétrico disparado una sola vez por `evento_id`. |

### Qué vive en un solo canal

Según §5.2, estas capacidades son de la app y el portal no las copia: cámara y video, escáner, cola offline, push, mapa de prestadores y asistencia en sitio. El portal usa archivo adjunto y la geolocalización del navegador. La cola de operador, la decisión, el perito y el pago de bajo monto viven solo en el back-office web.

## Estado actual en `develop`

Lectura de `develop` en `704c8f5`. La web de cliente y la cola del operador están cableadas a `bff-web`. La app tiene las pantallas, con datos fijos en el aviso, la evidencia y el pago automático.

| Paso | Web | Android | BFF | `ms-siniestros` |
| --- | --- | --- | --- | --- |
| Reportar | `/siniestros/nuevo`, tres pasos (`formulario`, `evidencia`, `enviado`). Pólizas `VIGENTE` vía `PolizasGateway`. `POST /v1/cliente/siniestros` multipart | `AvisoSiniestroScreen` con campos de solo lectura (`POL-88219-CO`, fecha y texto fijos). `POST cliente/siniestros` JSON | `bff-web` resuelve la póliza en `ms-polizas`, el ramo en `ms-cotizacion`, y reenvía multipart. `bff-movil` `crear_siniestro` envía JSON `{usuario_id, poliza, poliza_id}` | `POST /v1/siniestros` exige multipart `datos` (`AvisoEntrada`) y al menos un archivo. El JSON del móvil recibe 422 |
| Evidencia | Un archivo PNG, JPEG o PDF, 10 MB, dropzone. Un `Idempotency-Key` por borrador | Nombres fijos (`foto-dano`, `video-dano`, `recibo-dano`, `soporte-recorte`). Sin cámara, galería ni binario | `bff-web` manda el archivo. `bff-movil` manda solo metadatos `adjuntos[]` | Tipos `image/png`, `image/jpeg`, `application/pdf`, `video/mp4`. 1 a 5 archivos, 10 MB. SHA-256 y clave S3 |
| Ubicación | `navigator.geolocation` al pulsar. Si falla, el aviso sale sin `geo` | Coordenada fija 4.6533, -74.0836, ±12 m. El diálogo de permiso es de la app | `geo` JSON opcional `{lat, lng, precisionM}` | `Geo` valida rango. Columnas `geo_lat`, `geo_lng`, `geo_precision_m` |
| Lista | Tabla real: número, ramo, fecha, badge, reserva. Estados vacío, error y reintento | Tarjetas. Los chips Todos, En evaluación y Pagado no filtran. Solo `SIN-P01` navega | `GET /v1/cliente/siniestros`. En móvil, `_siniestro_movil` lee `poliza` y usa `evento_id` como resumen; el núcleo devuelve `poliza_numero` y `descripcion` | `GET /v1/siniestros`, cliente acotado a su `uid` |
| Detalle | `SiniestroDetalleView` completo (motivo, evidencia con URL, historial, pago) | `SiniestroDetalleScreen` muestra el id. La lista no lo abre | `bff-web` `GET /v1/cliente/siniestros/{uuid}`. `bff-movil` no tiene detalle | `GET /v1/siniestros/{id}/detalle` |
| Inicio | La tarjeta usa `siniestroId` (el número `SIN-…`). La ruta de detalle espera el UUID | `onOpenClaim` abre el stub de detalle | `GET /v1/cliente/inicio` toma `siniestroEnCurso` del primer ítem | `GET /v1/siniestros` |
| Paramétrico | `/siniestros/parametrico` lee `GET /cliente/pagos-automaticos`. Ningún enlace de la app llega a la ruta. Sin estado de carga ni de error | `ParametricoScreen` con vuelo AV-234, 180.000 COP y `POL-77310`. `GET cliente/pagos-automaticos` existe y no se usa | Ambos BFF responden un stub fijo | `POST /v1/eventos-parametricos` (rol distinto de `cliente`). Ningún BFF lo llama. Umbral y vigencia llegan en el body |
| Cola operador | `cms/avisos`, chips, panel y evidencia de solo lectura | No aplica | `GET /v1/operador/avisos?filtro=`. Cuatro lecturas al núcleo, tope 100 por conteo | `requiere_revision`, `resultado`, `tipo=asistido` |
| Decisión | Aprobar, rechazar con motivo, diálogo de confirmación. Solo en `en_evaluacion` | No aplica | `POST /v1/operador/avisos/decision` | `POST /v1/siniestros/{id}/decision`. Aprobar no paga solo |
| Perito | Visible si el monto no es bajo | No aplica | `POST /v1/operador/avisos/{id}/perito` | Pasa a `enrutado`. Desde ahí el pago exige `resultado = aprobado`, así que el caso no tiene salida por los BFF |
| Pago bajo monto | Se abre al aprobar un caso `bajoMonto`. Reintento, mismo comprobante | No aplica | `POST /v1/operador/avisos/{id}/pago` | `POST /v1/siniestros/{id}/pago`. Actor del automático: `motor-reglas-siniestros`. Stub en memoria |
| Push | No hay | Modelo `PAGO_AUTOMATICO`, `VENCIMIENTO`, `RENOVACION`, `ESTADO_SINIESTRO`. `CustomerShell` no pasa el push. La app llama `cliente/push`; el BFF expone `/avisos/token` y `/avisos/push` | Stub estático | Outbox (`AvisoSiniestroRecibido`, `SiniestroDecidido`, `SiniestroRetenido`, `PagoSiniestroRealizado`, y los del paramétrico). Nada publica `publicado_en` |
| Offline | No hay | Un aviso en `SharedPreferences` (`solventa.bff`). `BffGate.flush()` reintenta con la misma clave. Sin WorkManager | La clave de 8 a 128 caracteres es obligatoria en el móvil | `uq_siniestro_clave_idempotencia` |
| Mapa y asistencia | No hay | Pantallas con filas fijas. `onContinue` no hace nada. El permiso real de ubicación solo abre el mapa | `GET /cliente/prestadores` y `POST /cliente/asistencias` devuelven `PR-1`, `PR-2` y `AS-18` | Sin modelo de prestador |

El worker, las seis reglas, S3, la máquina de estados y la idempotencia del núcleo sí están en `develop`. El alta web de cliente y la cola del operador los usan. El alta móvil no entra.

## Brechas y comportamiento objetivo (MVP)

| Id | Hoy | Objetivo |
| --- | --- | --- |
| G1 | El aviso Android es de solo lectura y la evidencia son nombres fijos | Formulario editable (póliza vigente, fecha, descripción) con las mismas validaciones que la web. Cámara, galería y escáner del sistema. El binario viaja en el multipart |
| G2 | `bff-movil` envía JSON y mapea campos que el núcleo no devuelve | El BFF arma `AvisoEntrada` (`canal = movil`), reenvía los archivos y traduce `numero`, `descripcion`, `estado` y `resultado` a la lista móvil |
| G3 | El detalle Android es un stub y no hay `GET` de detalle | `GET /v1/cliente/siniestros/{id}` en `bff-movil`, misma forma que el detalle web. La fila de la lista abre esa pantalla. `SIN-P01` (o `tipo = parametrico` pagado) abre el pago automático |
| G4 | Los chips de la lista Android no filtran | Todos, En evaluación y Pagado filtran la lista ya cargada |
| G5 | `enrutado` no tiene salida | Desde `enrutado` el operador aprueba o rechaza. Aprobado y de bajo monto sigue al pago existente. Rechazado termina. La traza queda en `siniestro_decision` |
| G6 | Inicio web enlaza con el número `SIN-…` | La tarjeta usa el UUID (`id`) que espera `GET /v1/cliente/siniestros/{id}` |
| G7 | El outbox no se publica y el push no está conectado | Un publicador marca `publicado_en` y el aviso in-app de estado y de pago automático sale de esos eventos. Las rutas de la app y de `bff-movil` coinciden |
| G8 | `/siniestros/parametrico` no tiene enlace ni estados de carga | Un pago paramétrico de la lista abre la vista. Carga, error con reintento, y datos de `pagos-automaticos` |
| G9 | La web adjunta un solo archivo | Hasta cinco archivos, el tope del núcleo, mismos tipos y 10 MB por archivo |

G1 a G4 y G6 a G9 son del canal. G2 y G5 son de servidor y desbloquean el aviso móvil y el perito. G7 deja el evento en el outbox que ya existe; el bus y FCM siguen fuera.

## Vistas

### Portal cliente

#### 1. Lista (`/siniestros`)

Tabla de avisos del cliente. Columnas: número (enlace al detalle por UUID), ramo, fecha, estado, reserva en COP. El badge usa el resultado cuando el estado es `decidido` (`Aprobado` o `Rechazado`) y el estado en los demás casos. El estado también va en `data-estado`.

- Vacía: texto de lista vacía y botón Reportar.
- Error: mensaje y reintento de `GET /v1/cliente/siniestros`.
- Reportar navega a `/siniestros/nuevo`.

Figma: [lista web](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=5-72) (HU-117).

#### 2. Aviso (`/siniestros/nuevo`)

Tres pasos.

1. Formulario. Select de pólizas vigentes (`producto · numero`). Fecha con máximo hoy. Descripción hasta 1000 caracteres. Los tres son obligatorios. El error de campo aparece después del primer intento de continuar.
2. Evidencia. Dropzone PNG, JPEG o PDF, 10 MB, hasta cinco archivos (G9; hoy uno). Botón de ubicación del navegador, timeout 10 s. Ubicación bloqueada deja el aviso sin `geo`. Envío deshabilitado sin archivo. Un UUID de idempotencia por borrador. `422` o `409` muestran `mensaje` y generan otra clave. Un fallo de red reintenta con la misma clave.
3. Enviado. "Aviso recibido", número `SIN-…`, enlaces a `/siniestros` y a `/inicio`.

El cuerpo es `poliza`, `fechaHecho`, `descripcion`, `archivos` y `geo` opcional. `bff-web` completa el snapshot y pone `canal = web`.

Figma: [aviso](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=7-191) (HU-116), [evidencia](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=7-216) (HU-100).

#### 3. Detalle (`/siniestros/:id`)

Solo lectura. Título `número · ramo`, badge, motivo de rechazo si existe, póliza, fecha, descripción, ubicación o "Sin geoetiqueta", reserva, pago (monto, comprobante, fecha), evidencia (cada URL prefirmada abre en pestaña nueva) e historial.

- `404`: no encontrado, con enlace a la lista.
- Error de red: reintento.

Figma: sin marco (brecha de prototipo G-03). El contenido es el de HU-111.

#### 4. Pago automático (`/siniestros/parametrico`)

Muestra umbral, monto y póliza del `GET /v1/cliente/pagos-automaticos`. El checkbox de renovación llama a la preferencia de esa póliza y no vuelve a cobrar. Carga y error con reintento (G8).

Figma: [pago automático web](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=7-241) (HU-37).

### App Android

#### 5. Aviso

Póliza vigente, fecha del hecho, descripción y lugar. En el objetivo son editables y validados como en la web (G1). Continuar abre evidencia. Cancelar descarta el borrador.

Figma: [aviso Android](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=6-394) (HU-22).

#### 6. Evidencia y permisos JIT

El permiso se pide al usar la función. Ningún permiso denegado bloquea el envío.

- Cámara: si se concede, la foto queda adjunta. Si se niega, el cliente elige de la galería o sigue sin esa foto.
- Ubicación: si se concede, viaja `geo`. Si se niega, `geo` va vacío.
- Video, recibo y soporte escaneado se adjuntan en el mismo paso (HU-38, HU-42).
- Enviar arma el multipart. Guardar en cola persiste clave y aviso para el reintento (HU-25).
- Confirmación: número, "Ver mis avisos" e "Ir al inicio".

Figma: [evidencia](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=6-451), [cámara](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=70-677), [fotos](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=70-692), [ubicación](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=66-592), [confirmación](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=54-557).

#### 7. Lista, detalle, mapa

Lista con chips que filtran (G4) y FAB Reportar. Una fila abre el detalle (G3) o el pago automático si el caso es paramétrico pagado. El detalle repite HU-111 y no ofrece aprobar ni pagar.

El mapa pide ubicación. Si se niega, no abre. El catálogo stub viene ordenado por distancia. El pedido de asistencia responde `asistenciaId` y `estado = registrada`. No hay despacho a un taller.

Figma: [lista](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=6-324), [pago automático](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=6-500), [mapa](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=264-970), [asistencia](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=264-982). El detalle no tiene marco.

### Back-office (`/cms/avisos`)

Una pantalla, dos zonas. Un rol distinto de `operador` ve "Sin permiso".

Cola: `GET /v1/operador/avisos?filtro=pendientes|aprobados|rechazados|todos`. Columnas aviso, cliente, póliza, recibido, estado de cola (`en_revision`, `aprobado`, `rechazado`, `enrutado`, `pagado`, `recibido`, `en_evaluacion`). Vacía: "Cola al día".

Caso: fecha del hecho, ubicación, monto estimado, umbral, descripción, motivo de revisión, evidencia de solo lectura y traza de decisiones (`origen` motor u operador, actor, motivo, fecha).

Acciones, en `en_evaluacion` y, con G5, también en `enrutado`:

- Aprobar y rechazar por `POST /v1/operador/avisos/decision`. Rechazar exige motivo.
- Enrutar a perito si el monto supera el umbral: `POST /v1/operador/avisos/{id}/perito`.
- Pagar, si está aprobado y es de bajo monto: `POST /v1/operador/avisos/{id}/pago`. Muestra monto, umbral, clave de idempotencia y comprobante. Un reintento devuelve el mismo comprobante.

Figma: [cola](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=135-129) (HU-26), [decisión](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=136-189) (HU-27), [pago](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=136-282) (HU-29).

## Contratos

Prefijo de cliente en `bff-web`: `/v1/cliente`. El operador usa `/v1/operador`. `bff-movil` publica la misma ruta de cliente en `/v1` y en `/bff-movil/v1`. El token Bearer se reenvía a `ms-siniestros`. `X-Correlation-Id` se propaga.

### Cliente

| Método y ruta | Rol | Cuerpo | Respuesta |
| --- | --- | --- | --- |
| `POST /v1/cliente/siniestros` | `cliente` | Multipart: `poliza`, `fechaHecho`, `descripcion`, `archivos` (1 a 5), `geo` opcional. Cabecera `Idempotency-Key` | `201` `{id, siniestroId, estado: recibido}`. La misma clave devuelve `200` y el mismo número |
| `GET /v1/cliente/siniestros` | `cliente` | — | `{siniestros: [{id, siniestroId, tipo, ramo, poliza, resumen, fecha, estado, resultado, reserva, moneda}]}` |
| `GET /v1/cliente/siniestros/{id}` | `cliente` | UUID | Detalle: descripción, `geo`, motivo, `historial`, `evidencia[{nombre, tipo, contentType, url}]`, `pago` |
| `GET /v1/cliente/pagos-automaticos` | `cliente` | — | `{siniestroId, poliza, umbral, monto, moneda, estado}` |
| `GET /v1/cliente/prestadores` | `cliente` | — | `{prestadores: [{id, nombre, distanciaKm}]}` stub |
| `POST /v1/cliente/asistencias` | `cliente` | `{prestadorId, geo}` | `{asistenciaId, estado: registrada}` stub |

`bff-movil` exige `Idempotency-Key` de 8 a 128 caracteres. Una póliza de otro usuario responde `404` en los dos BFF.

### Operador (`bff-web`)

| Método y ruta | Cuerpo | Respuesta |
| --- | --- | --- |
| `GET /v1/operador/avisos?filtro=` | — | `{filtro, conteos, avisos[{id, siniestroId, clienteId, poliza, ramo, recibidoEn, estado, estadoCola, resultado, requiereRevision}]}` |
| `GET /v1/operador/avisos/{id}` | — | Caso con evidencia, decisiones, historial, pago e intentos |
| `POST /v1/operador/avisos/decision` | `{siniestroId, decision: aprobar\|rechazar, motivo?}` | Detalle. Rechazar sin motivo: `400` |
| `POST /v1/operador/avisos/{id}/perito` | `{motivo?}` | Detalle en `enrutado` |
| `POST /v1/operador/avisos/{id}/pago` | `{actor}` sale del token | `{pago, reintento, caso}`. `201` la primera vez, `200` el reintento |

### Núcleo `ms-siniestros` (`/v1`)

| Método y ruta | Rol | Notas |
| --- | --- | --- |
| `POST /siniestros` | `cliente`, y `usuario_id` igual al `uid` | Multipart `datos` + `archivos`. `201` o `200` |
| `GET /siniestros` | cliente (los suyos), asesor, operador | `limite` 1 a 100, `tipo`, `estado`, `resultado`, `requiere_revision` |
| `GET /siniestros/{id}/detalle` | el dueño o back-office | `DetalleSalida` |
| `POST /siniestros/{id}/decision` | operador | `resultado` `aprobado` o `rechazado` |
| `POST /siniestros/{id}/perito` | operador | Pasa a `enrutado` |
| `POST /siniestros/{id}/pago` | operador | Solo aprobado y `reserva <= umbral_automatico` |
| `POST /siniestros/evaluaciones-pendientes` | operador | Una pasada del motor. El worker hace lo mismo solo |
| `POST /eventos-parametricos` | asesor u operador | `evento_id`, `valor`, `umbral`, `poliza_vigente`, `monto_pago`, `poliza_id?`. `201` nuevo, `200` reingestado |
| `GET /siniestros/abiertos?poliza_id=` | distinto de cliente | Lo usa la cancelación de póliza como dato, sin bloquearla |
| `GET /parametros-ramo` | cualquier rol autenticado | Reserva, umbral y ventana por ramo |

Errores de dominio:

| Código | HTTP | Cuándo |
| --- | --- | --- |
| `NoEncontrado` | 404 | Id ajeno para un cliente, o inexistente |
| `TransicionInvalida` | 409 | Estado fuera de la máquina |
| `aviso_sin_descripcion`, `aviso_descripcion_larga`, `fecha_hecho_futura`, `aviso_sin_evidencia`, `evidencia_excede_maximo`, `evidencia_tipo_no_permitido`, `evidencia_vacia`, `evidencia_muy_grande`, `motivo_requerido`, `monto_sobre_umbral`, `siniestro_no_aprobado` | 422 | Regla de negocio |
| `evidencia_no_disponible` | 503 | Falla de S3 |
| Red o 5xx del núcleo | 503 `servicio_no_disponible` | Traducción del BFF |

`401` y `403` del núcleo se reenvían. `/health/live`, `/health/ready` y `/metrics` quedan fuera de `/v1`.

## Reglas de negocio

El motor (`motor_reglas`) evalúa las seis reglas, sin llamadas de red. Si falla una regla de rechazo, el resultado es `rechazado`. Si falla una de revisión, el caso sigue en `en_evaluacion` con `requiere_revision`. Si todas pasan, queda `aprobado` y el worker paga solo cuando `reserva <= umbral_automatico`.

| Regla | Efecto si falla |
| --- | --- |
| `poliza_vigente` (`estado` del snapshot es `vigente`) | Rechazo |
| `fecha_en_vigencia` (`inicio <= fecha_hecho <= fin`) | Rechazo |
| `ramo_parametrizado` (existe fila en `parametro_ramo`) | Revisión |
| `evidencia_adjunta` (al menos un archivo) | Revisión |
| `sin_avisos_duplicados` (ningún asistido de la misma póliza dentro de `ventana_duplicado_dias`, 30 por defecto) | Revisión |
| `monto_bajo_umbral` (`reserva <= umbral_automatico`) | Revisión |

Semilla de `parametro_ramo`:

| Ramo | `reserva_base` | `umbral_automatico` | Resultado esperado |
| --- | --- | --- | --- |
| `proteccion-dispositivo` | 420.000 | 500.000 | Aprobado y pagado por el motor |
| `vida-crediticia` | 3.200.000 | 500.000 | Revisión del operador |
| `soat-motocicleta` | 890.000 | 500.000 | Revisión del operador |

Un ramo que el BFF no resuelve viaja como `sin-clasificar` y cae en revisión por `ramo_parametrizado`.

Paramétrico, en una sola llamada: `recibido` → `en_evaluacion` → evaluación de umbral → `decidido`. Si `valor >= umbral` y `poliza_vigente`, sigue `enrutado` → pago → `pagado`. Si no, queda decidido sin pago. Motivos: `poliza_no_vigente`, `umbral_cumplido`, `umbral_no_alcanzado`.

## Modelos C4

### Contexto

```mermaid
C4Context
title Contexto de siniestros

Person(customer, "Cliente asegurado", "Reporta, consulta y recibe el pago")
Person(operator, "Operador", "Decide, enruta a perito y paga el bajo monto")

System(solventa, "Solventa", "Aviso asistido, motor de reglas, pago parametrico y pago de bajo monto")

System_Ext(gateway, "Pasarela de pago", "Stub de desembolso en el MVP")
System_Ext(telemetry, "Telemetria", "Stub: el evento parametrico entra por HTTP")
System_Ext(push, "Proveedor de push", "Stub: aviso in-app de estado y de pago")
System_Ext(perito, "Red de peritos y prestadores", "Estado enrutado y catalogo stub. Sin despacho")

Rel(customer, solventa, "Avisa, consulta y recibe el deposito")
Rel(operator, solventa, "Trabaja la cola")
Rel(solventa, gateway, "Desembolso simulado, una vez por clave")
Rel(telemetry, solventa, "Evento de umbral, llamada sincrona")
Rel(solventa, push, "Estado y pago automatico")
Rel(solventa, perito, "Enruta el caso y ofrece prestadores")
```

### Contenedores

```mermaid
C4Container
title Contenedores del recorrido de siniestros

Person(customer, "Cliente")
Person(operator, "Operador")

Container(web, "Portal cliente", "Angular", "Aviso, lista, detalle y pago automatico")
Container(android, "App Android", "Compose", "Aviso con evidencia, cola offline, push, mapa")
Container(cms, "Back-office", "Angular", "Cola, decision, perito y pago")

Container(bffw, "bff-web", "FastAPI", "Cliente y operador. Arma el snapshot de poliza")
Container(bffm, "bff-movil", "FastAPI", "Cliente movil. Multipart y detalle")

Container(sin, "ms-siniestros", "FastAPI", "Aviso, motor, estados, pago y outbox")
Container(pol, "ms-polizas", "FastAPI", "Lectura de la poliza por numero")
Container(cot, "ms-cotizacion", "FastAPI", "Ramo a partir de la oferta")
Container(notif, "Notificaciones", "Stub", "Aviso in-app desde el outbox")

ContainerDb(db, "Postgres ms_siniestros", "PostgreSQL", "Siniestro, evidencia, decisiones, pagos, outbox")
ContainerDb(s3, "Bucket de evidencias", "S3", "Binario. URL prefirmada 300 s")

Rel(customer, web, "Usa")
Rel(customer, android, "Usa")
Rel(operator, cms, "Usa")
Rel(web, bffw, "HTTPS")
Rel(cms, bffw, "HTTPS")
Rel(android, bffm, "HTTPS")
Rel(bffw, sin, "REST /v1")
Rel(bffm, sin, "REST /v1")
Rel(bffw, pol, "Poliza por numero")
Rel(bffm, pol, "Poliza por numero")
Rel(bffw, cot, "Ramo de la oferta")
Rel(sin, db, "Lee y escribe")
Rel(sin, s3, "Guarda evidencia")
Rel(sin, notif, "Eventos del outbox")
Rel(notif, android, "Push stub")
```

### Componentes de `ms-siniestros`

```mermaid
C4Component
title Componentes de ms-siniestros

Container(bff, "BFF", "FastAPI", "bff-web o bff-movil")
ContainerDb(db, "Postgres", "PostgreSQL", "Esquema ms_siniestros")
ContainerDb(s3, "Bucket", "S3", "Evidencia")

Container_Boundary(ms, "ms-siniestros") {
  Component(rutas, "rutas", "FastAPI", "Evento parametrico, listado, cambio de estado")
  Component(avisosApi, "rutas_avisos", "FastAPI", "Alta, detalle, decision, perito, pago")
  Component(ucAvisos, "avisos", "Casos de uso", "Registrar, evaluar, decidir, pagar")
  Component(ucParam, "casos_uso", "Casos de uso", "Ingestar evento, umbral y pago parametrico")
  Component(worker, "worker", "asyncio", "Polling de recibidos, SKIP LOCKED")
  Component(motor, "motor_reglas", "Dominio", "Seis reglas, sin red")
  Component(portEvi, "AlmacenEvidencias", "Puerto", "Guardar y URL de lectura")
  Component(portPago, "AdaptadorDesembolso", "Puerto", "desembolsar(clave, monto)")
  Component(sql, "Repositorios SQL", "Adaptador", "UoW, siniestro, outbox, pagos")
  Component(s3ad, "AlmacenEvidenciasS3", "Adaptador", "boto3, SSE opcional")
  Component(stub, "AdaptadorDesembolsoStub", "Adaptador", "Lista en memoria")
}

Rel(bff, rutas, "REST")
Rel(bff, avisosApi, "REST")
Rel(avisosApi, ucAvisos, "Orquesta")
Rel(rutas, ucParam, "Orquesta")
Rel(worker, ucAvisos, "evaluar_pendientes")
Rel(ucAvisos, motor, "Evalua")
Rel(ucAvisos, portEvi, "Sube antes de insertar")
Rel(ucAvisos, portPago, "Paga si aprobo y es bajo monto")
Rel(ucParam, portPago, "Paga si el umbral se cumplio")
Rel(portEvi, s3ad, "Implementa")
Rel(portPago, stub, "Implementa")
Rel(sql, db, "SQL")
Rel(s3ad, s3, "Put y URL")
Rel(ucAvisos, sql, "Transaccion y outbox")
Rel(ucParam, sql, "Transaccion y outbox")
```

## Modelos UML

### Secuencia: aviso asistido con evidencia

```mermaid
sequenceDiagram
    actor Cliente
    participant App as Web o Android
    participant BFF as bff-web o bff-movil
    participant Pol as ms-polizas
    participant Sin as ms-siniestros
    participant S3 as Bucket S3

    Cliente->>App: Poliza, fecha, descripcion, archivos, geo opcional
    App->>BFF: POST /cliente/siniestros multipart e Idempotency-Key
    BFF->>Pol: Poliza por numero y usuario
    alt Poliza de otro cliente o inexistente
        Pol-->>BFF: No encontrada
        BFF-->>App: 404
    else Poliza del cliente
        Pol-->>BFF: Snapshot
        BFF->>Sin: AvisoEntrada y archivos
        Sin->>S3: Put por adjunto
        Sin->>Sin: Inserta siniestro, adjuntos y AvisoSiniestroRecibido
        Sin-->>BFF: 201 recibido y numero SIN
        BFF-->>App: id, siniestroId, estado
        App-->>Cliente: Aviso recibido
    end
```

### Secuencia: evaluación del worker y pago automático

```mermaid
sequenceDiagram
    participant Worker as worker
    participant Sin as ms-siniestros
    participant Motor as motor_reglas
    participant Stub as AdaptadorDesembolsoStub

    loop Cada 2 s
        Worker->>Sin: Tomar recibidos asistidos SKIP LOCKED
        Sin->>Sin: recibido a en_evaluacion
        Sin->>Motor: Seis reglas
        alt Regla de rechazo
            Motor-->>Sin: rechazado
            Sin->>Sin: decidido rechazado
        else Regla de revision
            Motor-->>Sin: revision
            Sin->>Sin: Sigue en en_evaluacion, requiere_revision
        else Todas pasan y reserva dentro del umbral
            Motor-->>Sin: aprobado
            Sin->>Stub: desembolsar clave e importe
            Stub-->>Sin: ok en memoria
            Sin->>Sin: pago_siniestro, intento ejecutado, pagado
        end
    end
```

### Secuencia: decisión, perito y pago

```mermaid
sequenceDiagram
    actor Operador
    participant CMS as Back-office
    participant BFF as bff-web
    participant Sin as ms-siniestros
    participant Stub as AdaptadorDesembolsoStub

    Operador->>CMS: Abre la cola
    CMS->>BFF: GET /operador/avisos
    BFF->>Sin: Lista asistidos
    Sin-->>CMS: Casos
    alt Rechazar
        Operador->>CMS: Motivo
        CMS->>BFF: decision rechazar
        BFF->>Sin: POST /decision
        Sin-->>CMS: decidido rechazado
    else Aprobar bajo monto
        Operador->>CMS: Aprobar
        CMS->>BFF: decision aprobar
        BFF->>Sin: POST /decision
        CMS->>BFF: POST /pago
        BFF->>Sin: POST /pago
        Sin->>Stub: desembolsar
        Sin-->>CMS: 201 comprobante
        Operador->>CMS: Reintentar
        CMS->>BFF: POST /pago
        Sin-->>CMS: 200 mismo comprobante
    else Monto sobre el umbral
        Operador->>CMS: Enrutar a perito
        CMS->>BFF: POST /perito
        Sin-->>CMS: enrutado
        Note over Operador,Sin: Objetivo G5. Desde enrutado el operador aprueba o rechaza
    end
```

### Secuencia: evento paramétrico

```mermaid
sequenceDiagram
    participant Tele as Telemetria stub
    participant Sin as ms-siniestros
    participant Stub as AdaptadorDesembolsoStub
    participant Out as outbox
    participant App as Web o Android

    Tele->>Sin: POST /eventos-parametricos
    Sin->>Sin: recibido, en_evaluacion, umbral
    alt Umbral cumplido y poliza vigente
        Sin->>Sin: decidido, enrutado
        Sin->>Stub: Pago del evento
        Sin->>Out: PagoParametricoDisparado
        Sin-->>Tele: 201 pagado
    else No cumple
        Sin->>Out: UmbralEvaluado
        Sin-->>Tele: decidido sin pago
    end
    Note over Out,App: Objetivo G7. El publicador entrega el aviso in-app
    App->>App: Abre pago automatico con poliza, umbral y monto
```

### Estados del siniestro

Máquina vigente en `develop`. El pago asistido desde `decidido` exige `resultado = aprobado` y bajo monto. `decidido` con rechazo no tiene salida. `pagado` termina.

```mermaid
stateDiagram-v2
    [*] --> recibido
    recibido --> en_evaluacion: worker o ingesta
    en_evaluacion --> decidido: aprobado o rechazado
    en_evaluacion --> enrutado: perito
    decidido --> enrutado: perito
    decidido --> pagado: aprobado y bajo monto
    enrutado --> pagado: pago
    pagado --> [*]
```

Objetivo G5, todavía fuera de esta máquina: desde `enrutado` el operador registra `aprobado` o `rechazado`. Aprobado y de bajo monto usa el pago que ya existe. Rechazado termina.

### Dominio

```mermaid
classDiagram
class Siniestro {
  id
  numero
  tipo
  estado
  usuario_id
  canal
  ramo
  reserva
  umbral_automatico
  resultado
  requiere_revision
  clave_idempotencia
}
class TransicionEstado {
  estado
  ocurrido_en
  origen
}
class SnapshotPoliza {
  poliza_id
  numero
  estado
  inicio_vigencia
  fin_vigencia
  suma_asegurada
}
class Geo {
  lat
  lng
  precision_m
}
class Adjunto {
  tipo
  content_type
  tamano_bytes
  sha256
  s3_key
}
class Decision {
  origen
  actor
  resultado
  motivo
  reglas
}
class PagoSiniestro {
  clave_idempotencia
  comprobante
  monto
  autorizado_por
}
class PagoSiniestroIntento {
  resultado
  actor
}
class ParametroRamo {
  ramo
  reserva_base
  umbral_automatico
  ventana_duplicado_dias
}
class EventoParametrico {
  evento_id
  valor
}
class EvaluacionUmbral {
  umbral
  decision
  motivo
}
class PagoParametrico {
  evento_id
  monto
}
class OutboxEvento {
  tipo
  agregado_id
  payload
  publicado_en
}
Siniestro --> TransicionEstado
Siniestro --> SnapshotPoliza
Siniestro --> Geo
Siniestro --> Adjunto
Siniestro --> Decision
Siniestro --> PagoSiniestro
PagoSiniestro --> PagoSiniestroIntento
ParametroRamo --> Siniestro : reserva y umbral
EventoParametrico --> EvaluacionUmbral
EventoParametrico --> PagoParametrico
PagoParametrico --> Siniestro
Siniestro --> OutboxEvento
```

`tipo` es `asistido` o `parametrico`. `Decision.origen` es `motor` u `operador`. `Decision.resultado` es `aprobado`, `rechazado`, `revision` o `enrutado`. `PagoSiniestroIntento.resultado` es `ejecutado` o `reintento_idempotente`.

### Actividad: permisos JIT en Android

```mermaid
flowchart TD
    startNode[Abrir evidencia]
    cam{Permiso de camara}
    foto[Adjuntar foto]
    gal{Elegir de galeria}
    galeria[Adjuntar desde galeria]
    sinFoto[Seguir sin esa foto]
    extras[Video, recibo o soporte]
    geo{Permiso de ubicacion}
    conGeo[Enviar con geo]
    sinGeo[Enviar sin geo]
    cola{Red disponible}
    enviado[Confirmacion con numero]
    hold[Cola local, misma clave]

    startNode --> cam
    cam -->|Concede| foto --> extras
    cam -->|Niega| gal
    gal -->|Si| galeria --> extras
    gal -->|No| sinFoto --> extras
    extras --> geo
    geo -->|Concede| conGeo --> cola
    geo -->|Niega| sinGeo --> cola
    cola -->|Si| enviado
    cola -->|No| hold
```

## Atributos de calidad

| Escenario | Meta del enunciado | En este recorrido |
| --- | --- | --- |
| EC-LAT-11, HA-08 | Consulta de estado, p95 a lo sumo 150 ms y p99 a lo sumo 300 ms | Medido en la línea base sin CQRS: p95 7,86 ms sobre 1.000.000 de filas. La lectura del MVP es `GET /siniestros/{id}/detalle` |
| Disponibilidad del recorrido | Venta y siniestros, al menos 99,97 % mensual | El aviso, la evaluación y la consulta cuelgan de `ms-siniestros` y de su base. `/health/ready` comprueba `SELECT 1` |
| EC-DISP-06 / EC-DISP-07 | Caída de zona, RTO a lo sumo 10 min, RPO a lo sumo 30 s | Réplica pasiva de `ms_siniestros`. `multi_az` en la base. La réplica no atiende tráfico hasta el failover |
| Pago | Disponibilidad del flujo de dinero de al menos 99,99 %, con idempotencia y cero pérdida de un pago confirmado | `clave_pago` y `evento_id` únicos. El reintento devuelve el mismo comprobante. El stub en memoria pierde un intento que aún no quedó confirmado en la base si el proceso reinicia |
| EC-SEG-08, HA-24 | Fraude de siniestros simulados, detección a lo sumo en 1 s | En el MVP la regla `sin_avisos_duplicados` retiene el caso antes de pagar y deja la traza en `siniestro_decision`. El motor de fraude queda fuera |
| EC-ESC-03 / EC-ESC-04, HA-11 | 1.000.000 de eventos paramétricos en 10 min, sin pérdida, exactamente una vez | Hoy es `POST /eventos-parametricos` síncrono, idempotente por `evento_id`. La contrapresión y el tópico son HA-11, fuera de este MVP |
| Aislamiento | La falla de un módulo no crítico no detiene el pago | Evidencia, decisión y pago viven en `ms-siniestros`. Un fallo de S3 responde 503 y no marca el caso como pagado |
| Seguridad | Cifrado en tránsito y en reposo, traza de quién decidió | TLS en el BFF, SSE-KMS opcional en S3, JWT con rol, actor en `siniestro_decision` y en el pago |

Presupuesto de dependencia del enunciado: a lo sumo 120 ms por llamada externa y timeout duro a los 700 ms. En el aviso, la llamada externa del camino crítico es `ms-polizas` (y `ms-cotizacion` para el ramo). S3 va en el mismo request de alta; si no responde, el cliente recibe 503 y puede reintentar con la misma clave.

## Aceptación

- El aviso web exige póliza vigente, fecha no futura y descripción de 1 a 1000 caracteres, y rechaza el envío si falta alguno.
- El aviso web y el aviso Android envían de uno a cinco archivos PNG, JPEG, PDF o MP4, de a lo sumo 10 MB, y el núcleo guarda SHA-256 y la clave S3.
- Negar la ubicación en el navegador o en Android deja el aviso creado, con `geo` vacío.
- Negar la cámara en Android permite galería o envío sin esa foto, y la confirmación igual muestra el número.
- Repetir `Idempotency-Key` devuelve el mismo `siniestroId` y no crea otro siniestro.
- Cortar la red en Android guarda un aviso en cola. Al volver la red, el mismo envío usa la misma clave.
- Una póliza de otro cliente responde 404 en los dos BFF.
- El cliente ve en la lista y en el detalle los estados del núcleo y, si el caso fue rechazado, el motivo. No ve acciones de aprobar, rechazar ni pagar.
- La tarjeta de Inicio abre el detalle con el UUID del siniestro.
- `proteccion-dispositivo` dentro de las reglas queda `pagado` sin intervención del operador, con un comprobante.
- `vida-crediticia` y `soat-motocicleta` quedan en revisión y aparecen en la cola de pendientes.
- Un segundo aviso de la misma póliza dentro de la ventana de duplicados queda en revisión.
- Rechazar sin motivo no llama al núcleo. Rechazar con motivo deja `decidido` y `resultado = rechazado`.
- Aprobar un bajo monto y pulsar pagar deja un comprobante. El segundo POST devuelve ese mismo comprobante y un intento `reintento_idempotente`.
- Enrutar a perito deja `enrutado`. Desde ahí el operador puede aprobar y pagar si es bajo monto, o rechazar.
- Reingestar el mismo `evento_id` paramétrico responde 200 y no crea otro pago.
- Un evento con umbral cumplido y póliza vigente queda `pagado`. Uno por debajo del umbral queda decidido sin pago.
- La vista de pago automático, en web y en Android, muestra póliza, umbral y monto, y el checkbox de renovación no dispara otro cobro.
- Un asesor que abre `cms/avisos` ve la pantalla sin las acciones de decidir y pagar.

## Fuera de alcance

- Desembolso real en `ms-pagos` o en una pasarela. `AdaptadorDesembolsoStub` se queda en el MVP.
- `ms-parametrico`, tópico de telemetría y el volumen de HA-11 (1.000.000 de eventos en 10 min).
- Motor de fraude de HA-24 más allá de la regla `sin_avisos_duplicados`.
- FCM y un servicio de notificaciones con bus. El MVP publica el outbox hacia el aviso in-app stub.
- Mapa de un proveedor cartográfico real y despacho a un taller. El catálogo y la asistencia siguen en stub en este documento; el mapa y el catálogo se especifican en [Requerimiento prestadores](Requerimiento-prestadores).
- Rol o entidad de perito, y una bandeja propia del perito.
- Cesión a reaseguradoras y reporte al regulador (HU-62, HU-63).
- CQRS para la lectura del estado. HA-08 lo descartó.
