# Requerimiento billetera

La billetera muestra el dinero que el cliente ya recibió cuando un siniestro quedó pagado. Es un destino nuevo, al lado de Siniestros, en la barra de la app y en la navegación del portal.

El enunciado ([MISW4501-202614-Proyecto.pdf](files/MISW4501-202614-Proyecto.pdf), §2.3, §5.1 y §5.2) deja dos pagos que llegan al cliente:

- **R3a. Siniestro asistido.** El operador (o el motor, en bajo monto) aprueba y paga. El desembolso queda en `PagoSiniestro`: monto, comprobante y clave de idempotencia. Ver [Requerimiento siniestros](Requerimiento-siniestros).
- **R3b. Siniestro paramétrico.** El evento cruza el umbral y la póliza está vigente. Solventa deposita el monto pactado. El cliente ve el depósito en **Pago automático**. El desembolso queda en `PagoParametrico`.

La lista de pólizas sigue llamándose **Pólizas** (HU-47). Este requerimiento usa la palabra **Billetera** solo para el dinero ya depositado. Los manuales que dicen "Billetera de tus pólizas" pasan a decir "Tus pólizas".

En Android, la billetera también se lee sin red. Esa lectura es [SOLV-144](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-144) (HU-51, billetera offline) y la puesta al día al volver la red es [SOLV-145](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-145) (HU-52). El teléfono guarda el último `GET /v1/cliente/billetera` de ese `uid`. Sin red muestra ese total, esas filas y ese detalle. Al volver la red, la app vuelve a leer el BFF y el núcleo reemplaza la copia local. El cliente no elige cuál copia queda. La web no guarda esta lista: sin red muestra el reintento.

El cliente no mueve, recarga ni gasta ese total. `ms-pagos` cobra la prima y no entra en esta lectura.

## Decisiones

- La billetera es de solo lectura. No crea un pago ni una máquina de estados nueva. Lee los pagos que `ms-siniestros` ya guardó.
- Una fila exige `estado = pagado` y un pago ejecutado. `PagoSiniestroIntento.resultado = ejecutado` en el asistido. En el paramétrico, el caso pagado con `PagoParametrico.monto`.
- Un reintento con el mismo comprobante es la misma fila. La clave es `PagoSiniestro.clave_idempotencia` o `PagoParametrico.evento_id`.
- La reserva del aviso no es dinero recibido. En la lista de siniestros, un caso en evaluación puede mostrar reserva. Esa cifra no suma el total de la billetera.
- El cliente solo ve sus filas (`uid` del JWT). Un id ajeno responde 404.
- Moneda del MVP: COP. El total es la suma de `monto` de los movimientos.
- `tipo` en el canal es `asistido` o `pago_automatico`. La palabra *paramétrico* no va en el título.
- El push de un pago sigue abriendo **Pago automático** o el detalle del siniestro. La billetera es la lista que el cliente abre a propósito.
- La copia local es del canal Android. Se escribe solo después de un `GET` con 200. La clave es el `uid`. Otra cuenta en el mismo teléfono no lee esa copia.
- Sin red, [SOLV-144](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-144) muestra la copia. El total y las filas son los del último 200, con la fecha de esa lectura. Un 503 o un corte no borra la copia y no pinta `$0` en su lugar.
- Al volver la red, [SOLV-145](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-145) repite el `GET`. La respuesta sustituye la copia. Un comprobante que ya estaba no crea otra fila. Si el `GET` falla, sigue en pantalla la copia anterior.
- **Descargar comprobante** pide red. El número del comprobante sí se lee en la copia. **Ver siniestro** abre el caso si esa pantalla ya está en el teléfono. Si no, pide red.
- Cinco destinos: Inicio, Pólizas, Siniestros, Billetera, Perfil. El FAB rojo **Reportar siniestro** se queda en Inicio y en Siniestros. **Nueva cotización** se queda como botón de la web, no como sexto destino.

## Navegación

Shell B es la lista. Shell C es el detalle, y el tab padre sigue siendo Billetera. **Ver siniestro** cambia el tab seleccionado a Siniestros, igual que el atajo de Inicio.

```mermaid
flowchart LR
  Siniestros --> Billetera
  Billetera --> ListaBilletera["lista-billetera"]
  ListaBilletera --> DetalleDeposito["detalle-deposito"]
  DetalleDeposito -->|"Ver siniestro"| DetalleSiniestro["detalle-siniestro o Pago automatico"]
```

| Canal | Lista | Detalle | Barra |
| --- | --- | --- | --- |
| Android | `lista-billetera` | `detalle-deposito` | `NavigationBar`: Inicio · Pólizas · Siniestros · Billetera · Perfil. Icono `account_balance_wallet`. Seleccionado: píldora menta (`secondary-container`), igual que Siniestros en S7 |
| Web | `/billetera` | `/billetera/:id` | Top nav con los mismos cinco textos. El activo lleva subrayado. En 390 el ítem entra en el mismo menú hamburguesa |

## Requisitos funcionales por canal

Los identificadores marcados [crear HU] son propuesta. La lectura sin red ya está en Jira: [SOLV-144](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-144) y [SOLV-145](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-145).

### Portal cliente (web)

| Historia | Comportamiento |
| --- | --- |
| [crear HU] Lista | Tabla de depósitos: aviso, ramo, tipo, monto, comprobante, fecha. Total recibido arriba. Vacía, error con reintento. |
| [crear HU] Detalle | Solo lectura: ramo, póliza, monto depositado, comprobante, fecha, tipo. Enlace al siniestro y volver a la lista. |
| [crear HU] Inicio | El resumen de tres tarjetas no cambia. Un enlace de texto abre la billetera cuando hay al menos un depósito. |
| [crear HU] Desde el siniestro | El bloque de pago del detalle y la vista de pago automático enlazan **Ver en billetera**. |

### App Android

| Historia | Comportamiento |
| --- | --- |
| [crear HU] Lista | Tab Billetera. Tarjeta `RECIBIDO` con el total. Chips Todos, Asistido y Pago automático. Cada fila abre el depósito. Sin FAB. |
| [crear HU] Detalle | Pantalla **Depósito realizado**: monto, póliza, comprobante. **Volver a billetera**, **Descargar comprobante**, **Ver siniestro**. |
| [crear HU] Inicio | Una línea bajo `TUS SINIESTROS`: número, monto y "depositados". Abre la billetera. |
| [crear HU] Desde el siniestro | El detalle pagado y **Pago automático** ofrecen **Ver en billetera**. El tab pasa a Billetera. |
| [SOLV-144](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-144) | Sin red, la lista y el detalle muestran el último 200 guardado. Banner: "Sin conexión. Ves el último depósito guardado en el teléfono." Si nunca hubo un 200, el texto pide conectarse una vez y no muestra un total. |
| [SOLV-145](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-145) | Al volver la red, la app repite el `GET` y sustituye la copia. El cliente no resuelve el conflicto. Si el total o los comprobantes cambiaron, el banner pasa a "Billetera actualizada". |

### Núcleo y BFF

| Historia | Comportamiento |
| --- | --- |
| [crear HU] Lectura | `bff-web` y `bff-movil` arman la billetera con `GET /v1/siniestros?estado=pagado` y el bloque `pago` del detalle. No hay tabla nueva en `ms-siniestros`. |

## Vistas

Los marcos viven en una sección **Propuesta · Billetera**, al lado de las pantallas S7. Las pantallas S7 no se modifican.

### App Android

#### 1. Lista (`lista-billetera`)

Título **Billetera**. Tarjeta de resumen con el rótulo `RECIBIDO` y el total en COP, en el mismo tamaño que la prima del Inicio web. Segunda línea: cantidad de depósitos y `COP`.

Sección `MOVIMIENTOS`. Cada tarjeta repite la de Siniestros (tres líneas y chevron). La tercera línea es el depósito, porque todas las filas ya están pagadas.

```
SIN-220                                          >
Protección de dispositivo · hurto
$890.000 COP · 11 jul 2026
```

```
SIN-P01                                          >
Clima y vuelos · retraso de vuelo
$180.000 COP · depositado
```

`$180.000 COP` es el monto del marco Android **Pago automático** de S7. `$890.000 COP` es el monto de la fila pagada `SIN-1988` en la lista web S7. En la billetera ese número es `pago.monto`, no la reserva.

Chips **Todos**, **Asistido** y **Pago automático**. El seleccionado usa el relleno menta de S7. Filtran la lista ya cargada.

Banner menta, el mismo bloque que en Pólizas: "Cada línea es un depósito de un siniestro pagado. El comprobante no cambia si Solventa reintenta el pago."

- Vacía: "Cuando Solventa pague un siniestro, el depósito aparece aquí." Botón de texto **Ver siniestros**. Sin FAB rojo.
- Error con copia guardada: se queda la copia y el banner de [SOLV-144](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-144).
- Error sin copia: mensaje y reintento de `GET /v1/cliente/billetera`. El total no pasa a `$0`.

#### 1.1 Sin red (`lista-billetera`, `detalle-deposito`)

Misma pantalla. El banner menta de información va arriba del resumen, el mismo componente que el aviso de Pólizas. Texto sin red: "Sin conexión. Ves el último depósito guardado en el teléfono." y la fecha de esa lectura. Los chips filtran esa copia.

La primera apertura sin un 200 previo no usa la pantalla vacía de "$0 COP". El texto es: "Conéctate una vez para guardar tu billetera en el teléfono." El botón es **Reintentar**.

En el detalle, **Descargar comprobante** queda inactivo hasta que haya red. **Volver a billetera** sigue en la copia. Al completar [SOLV-145](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-145), el banner dice "Billetera actualizada" y los montos son los del núcleo. La línea de Inicio, sin red, usa el depósito más reciente de esa misma copia.

Figma: [lista](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=352-1268) · [vacía](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=352-1354).

#### 2. Detalle (`detalle-deposito`)

Reutiliza el marco **Pago automático realizado**. Flecha atrás y título **Depósito**. El tab padre sigue en Billetera. Círculo menta con la paloma. Título **Depósito realizado**.

Tarjeta: ramo y resumen, monto con la palabra "depositados", póliza y comprobante `CMP-…`.

- Pago automático: se conserva la frase del marco S7. El cliente no reporta nada. Solventa deposita el monto pactado al confirmarse el dato oficial.
- Asistido: "Solventa aprobó el aviso y depositó este monto."

Botón primario **Volver a billetera**. Contorno **Descargar comprobante** (ya está en el marco Android de pago automático). Contorno **Ver siniestro**, que abre el detalle o **Pago automático** y selecciona el tab Siniestros.

Figma: [detalle](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=352-1413).

#### 3. Línea en Inicio

Bajo `TUS SINIESTROS`, el mismo estilo de texto que `SIN-441 · …`: `SIN-P01 · $180.000 COP depositados`. Abre la lista de la billetera. No se agrega una quinta tarjeta al Inicio.

Figma: [inicio](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=352-1483).

### Portal cliente

#### 4. Lista (`/billetera`)

Mismos cinco ítems en el top nav. **Billetera** subrayado. Tarjeta de resumen con el total. Tabla: Aviso, Ramo, Tipo, Monto, Comprobante, Fecha. El monto va en el verde del design system, como la reserva de la lista de siniestros, y aquí sí es dinero depositado.

- Vacía: la frase de la app y el enlace **Ver siniestros**.
- Error: reintento.

Figma: [lista web](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=404-479).

#### 5. Detalle (`/billetera/:id`)

Lista de definición como **Pago automático** web: etiqueta a la izquierda, valor a la derecha. Se agrega la fila Comprobante, que ese marco S7 todavía no tiene. **Volver a billetera** y **Ver siniestro**.

Figma: [detalle web](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=404-548).

## Contratos

Prefijo de cliente en `bff-web`: `/v1/cliente`. `bff-movil` publica la misma ruta en `/v1` y en `/bff-movil/v1`. El token Bearer se reenvía. `X-Correlation-Id` se propaga.

| Método y ruta | Rol | Respuesta |
| --- | --- | --- |
| `GET /v1/cliente/billetera` | `cliente` | `{moneda, totalRecibido, movimientos: [{id, siniestroId, tipo, ramo, resumen, poliza, monto, moneda, comprobante, depositadoEn}]}` |
| `GET /v1/cliente/billetera/{id}` | `cliente` | Un movimiento. `id` es el UUID del siniestro |

`tipo` es `asistido` o `pago_automatico`. `totalRecibido` suma `monto`. Orden: `depositadoEn` descendente.

El BFF no escribe. Arma la lista así:

1. `GET /v1/siniestros?estado=pagado` del núcleo, acotado al `uid`.
2. Por cada fila con bloque `pago` ejecutado, un movimiento. Sin `pago`, la fila no entra aunque el estado diga pagado.
3. El reintento idempotente no duplica: una fila por `comprobante` (asistido) o por `evento_id` (pago automático).

Android guarda ese JSON tras un 200 y lo vuelve a pedir en [SOLV-145](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-145). No hay otra ruta para la copia local.

| Código | HTTP | Cuándo |
| --- | --- | --- |
| `NoEncontrado` | 404 | Id ajeno o inexistente en el detalle |
| Red o 5xx del núcleo | 503 `servicio_no_disponible` | Traducción del BFF |

`401` y `403` del núcleo se reenvían.

## Brechas y comportamiento objetivo (MVP)

| Id | Hoy | Objetivo |
| --- | --- | --- |
| B1 | No hay `GET /v1/cliente/billetera` | Los dos BFF leen siniestros pagados y devuelven el cuerpo de arriba |
| B2 | La web tiene cuatro destinos y la reserva mezclada con lo pagado | `/billetera` y `/billetera/:id`, con monto depositado y comprobante |
| B3 | La `NavigationBar` de Android tiene cuatro ítems | Quinto ítem Billetera, lista, vacía, detalle y la línea de Inicio |
| B4 | La IA, el prototipo y los manuales llaman "billetera" a la lista de pólizas | Esos textos pasan a **Pólizas**. Billetera nombra solo este destino |
| B5 | [SOLV-144](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-144) y [SOLV-145](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-145) están en Jira como la lectura sin red, y la app todavía no guarda esta lista | Android persiste el último 200 y lo sustituye al volver la red |

## Aceptación

- Un siniestro `pagado` con pago ejecutado aparece en la billetera, en web y en Android, con ramo, monto, comprobante y fecha.
- Un siniestro en evaluación, rechazado o enrutado no aparece, aunque tenga reserva.
- Repetir el pago con la misma clave no agrega una segunda fila ni cambia el comprobante.
- El total es la suma de los montos visibles y está en COP.
- Un cliente no ve el depósito de otro. El detalle ajeno responde 404.
- La lista vacía explica que el depósito aparece cuando Solventa pague, y enlaza a Siniestros. No hay FAB de reportar en esta tab.
- **Ver siniestro** abre el detalle del caso o **Pago automático**, con el tab Siniestros seleccionado.
- El chip Pago automático deja solo las filas `pago_automatico`. Asistido deja solo `asistido`.
- Fallo de red sin una copia previa muestra reintento y no un total en cero.
- Con una copia previa, [SOLV-144](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-144) muestra ese total, esas filas y ese detalle, con el banner de sin conexión.
- Al volver la red, [SOLV-145](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-145) sustituye la copia con el `GET` nuevo. Un depósito aparecido en el núcleo entra. Uno que el núcleo ya no devuelve sale. El comprobante repetido no duplica la fila.
- Dos cuentas en el mismo teléfono no comparten la copia. Cerrar sesión borra la copia de ese `uid`.
- **Descargar comprobante** no llama a la red mientras la app está sin conexión. El número del comprobante sigue visible.

## Fuera de alcance

- Desembolso real, pasarela y `ms-pagos`. El stub de [Requerimiento siniestros](Requerimiento-siniestros#fuera-de-alcance) sigue igual. Esta vista solo lee.
- Mover, retirar o recargar el saldo. No hay cuenta bancaria editable.
- Moneda distinta de COP.
- Push cuyo destino sea la billetera. El aviso de pago sigue abriendo la pantalla que ya existe.
- Copia offline en la web. El portal, sin red, muestra el reintento.
- Editar la copia local. El teléfono no crea, borra ni corrige un depósito. Solo la sustituye con la respuesta del núcleo.

## Propuesta en Figma

Sección **Propuesta · Billetera**, al lado de S7. Los marcos S7 quedan como están.

Los montos de ejemplo salen de S7: `$890.000 COP` es la fila pagada de la lista web y `$180.000 COP` es el depósito del **Pago automático** Android. El total `$1.070.000 COP` es la suma de esas dos filas. El marco web de pago automático sigue mostrando `$1.200.000 COP` para la lluvia en Bogotá; esta propuesta no lo cambia.

| Canal | Marco | Enlace |
| --- | --- | --- |
| Android | Lista | [billetera-lista](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=352-1268) |
| Android | Vacía | [billetera-vacia](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=352-1354) |
| Android | Detalle | [billetera-detalle-deposito](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=352-1413) |
| Android | Inicio | [inicio-con-billetera](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=352-1483) |
| Web | Lista | [billetera](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=404-479) |
| Web | Detalle | [billetera-detalle](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=404-548) |

| Android · lista | Android · vacía | Android · detalle |
| --- | --- | --- |
| ![Lista de la billetera](files/figma/billetera/android-lista.png) | ![Billetera vacía](files/figma/billetera/android-vacia.png) | ![Depósito realizado](files/figma/billetera/android-detalle.png) |

| Android · inicio | Web · lista | Web · detalle |
| --- | --- | --- |
| ![Inicio con el depósito](files/figma/billetera/android-inicio.png) | ![Lista web](files/figma/billetera/web-lista.png) | ![Detalle web](files/figma/billetera/web-detalle.png) |
