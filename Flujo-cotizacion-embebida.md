# Flujo cotización embebida

Comportamiento de cliente compartido entre web (`apps/web`, `bff-web`) y Android (`apps/mobile`, `bff-movil`). R1 sigue siendo la cotización y R2 la emisión. Este flujo agrega tres pantallas y dos comportamientos de servidor que esas pantallas necesitan: idoneidad por ingresos y gastos, confirmación de tarjeta sin persistir datos de tarjeta, y preferencia de renovación automática sobre la póliza emitida.

La cotización del socio por `api-socios` no cambia en este flujo.

## Decisiones

- Open Finance no es un microservicio de Solventa. `AdaptadorOF` es el stub externo, detrás de CacheOF (Redis). `ms-cotizacion` le envía el documento de identidad del usuario (cédula). El stub responde `true` o `false`. En esta versión responde siempre `true`. Ese valor fijo es el que se cambiará después para probar el proyecto. Ante timeout o fallo, la cotización sigue y aun así hay oferta.
- `ms-pagos` es el microservicio interno del cobro de prima. Número de tarjeta, vencimiento y código de seguridad se quedan en el dispositivo. Ambos BFF le envían `token_medio_pago = stub-medio-pago`. Cualquier token distinto de `tok_rechazo` es `APROBADO`; `tok_rechazo` es `RECHAZADO`. No recibe ni persiste datos de tarjeta. Guarda el string que recibe como `token_referencia`. El pago paramétrico no pasa por `ms-pagos`: lo liquida `ms-siniestros`.
- La idoneidad es gastos mensuales dividido entre ingresos mensuales, comparado con `porcentaje_maximo` de una `regla_rating` versionada. El cliente no edita ese porcentaje.
- Las reglas de rating quedan fijas en el backend (`ms-cotizacion`). La app Android no las edita: no hay pantalla, formulario ni llamada para cambiar `porcentaje_maximo`, la fórmula o la versión. El cliente solo envía ingresos y gastos; el servidor aplica la regla vigente.
- El checkbox de renovación es una preferencia de la Póliza. En un pago paramétrico, esa preferencia opta la Póliza a la renovación automática de la prima. No renueva el pago del siniestro.
- Publicar otra versión de `porcentaje_maximo` es un cambio de backend desde el back-office web. Android no tiene shell de operador ni acceso a ese editor.

## Estado actual del código

| Paso | Web | Android | Servidor |
| --- | --- | --- | --- |
| Registro | `/registro` y luego consentimiento. Campos: nombre, apellidos, documento, correo, contrasena | Onboarding en `CustomerShell`. Los mismos campos más pruebaDeVida y tipoDocumento | `bff-web` y `bff-movil` `POST /registro` crean el usuario en `ms-identidad` |
| Cotización | La pantalla de oferta enlaza a `/emision?cotizacion=` | `CotizacionScreen` y luego `VerOfertaScreen` | `ms-cotizacion` cotiza con `regla_rating.formula` (`base`, `gastos_fijos`, `moneda`, `insumos_requeridos`). `AdaptadorOF` aún no recibe la cédula ni responde `true` o `false` |
| Aceptar y pagar | `POST /polizas` en `bff-web` acepta, cobra y emite en una sola llamada. `/emision` muestra el progreso y la Póliza emitida. El formulario de tarjeta está en S7 y todavía no está en el código | `POST /cotizaciones/{id}/aceptacion` hace lo mismo con `TOKEN_MEDIO_PAGO`. La confirmación de tarjeta está en S7 y todavía no está en el código | `ms-pagos` `POST /v1/pagos/primas` guarda `token_referencia` y responde `APROBADO` o `RECHAZADO`; `ms-polizas` emite solo si ese pago es `APROBADO` para la misma oferta |
| Éxito paramétrico | No hay pantalla en el código. S7 ya muestra `parametrico` con el monto, la póliza y el opt-in | `ParametricoScreen` todavía no tiene el checkbox. S7 ya lo muestra en `parametrico` | Pago paramétrico en `ms-siniestros`, no en `ms-pagos` |
| Renovación | Nada en el resumen del cliente | Solo avisos de vigencia | Renovación R6 de back-office. No hay campo de opt-in del cliente |

`calcular_prima` no lee ingresos ni gastos. Nada guarda el opt-in de renovación.

## Vistas

### 1. Confirmación de tarjeta

Se muestra después de que el cliente acepta la Cotización y antes de la pantalla de Póliza emitida, en los dos clientes.

- Prima de solo lectura, tomada de la oferta.
- Campos: titular, número de tarjeta, vencimiento, código de seguridad. El formato se valida en el cliente. Los valores se descartan al enviar.
- El envío llama al endpoint de aceptación que ya existe, sin payload de tarjeta.
- `APROBADO` sigue a la emisión y luego a la vista 3.
- Suscripción `RECHAZADA` mantiene la pantalla de rechazo actual.
- `tok_rechazo` no es un campo del cliente. Queda para pruebas.

Web: `ver-oferta` deja de saltar directo a `/emision` en emisión. Se inserta `confirmacion-tarjeta` y después siguen el progreso y los estados de emitida que ya existen. Android: se inserta `confirmacion-tarjeta` antes de la llamada de aceptación que ya encadena cobro y emisión.

### 2. Ingresos y gastos en el registro

Dos montos obligatorios en el `registro` web y en el `onboarding` Android: `ingresos_mensuales` y `gastos_mensuales`, moneda COP. El ingreso es mayor que cero. Si no lo es, el registro no continúa.

Los dos cuerpos de `POST /registro` ganan esos campos. `bff-web` los pasa a `ms-identidad` junto con el usuario que ya crea. `bff-movil` persiste el mismo par en ese usuario. La contraseña sigue ausente de los borradores guardados y de la salida de log.

En la cotización, el BFF carga el par guardado y lo envía dentro de `datos_riesgo`. El cliente no lo vuelve a escribir.

Nueva versión de `regla_rating`, acotada al producto. La fórmula se extiende con:

- `porcentaje_maximo`: decimal en `(0, 1]`. Ejemplo: `0.40` significa que el gasto puede ser como máximo el 40 % del ingreso.
- Los insumos requeridos incluyen `ingresos_mensuales` y `gastos_mensuales`.

Evaluación en `ms-cotizacion`, antes de persistir la oferta:

- `ratio = gastos_mensuales / ingresos_mensuales`.
- Si `ratio > porcentaje_maximo`, error de negocio. No hay oferta.
- Si no, corre el camino de prima que ya existe. `ms-cotizacion` consulta CacheOF con el documento del usuario y, si no hay valor, llama a `AdaptadorOF` con esa cédula. El stub responde `true` o `false` y hoy está fijo en `true`.

La `regla_rating` es fija en `ms-cotizacion`. Las cotizaciones usan la versión vigente del backend. Cambiar `porcentaje_maximo` inserta una versión nueva y solo ocurre en el backend, desde el control de back-office web. La app Android no lee la regla para editarla ni publica versiones.

### 3. Resumen de la transacción y renovación

Un mismo resumen en los dos clientes, usado en dos sitios:

- Después de una prima `APROBADO` y una emisión exitosa. `poliza-emitida` muestra número de Póliza, Prima, moneda y referencia de pago.
- Después de un pago paramétrico exitoso. `parametrico` muestra el monto del depósito y el número de la Póliza relacionada. Ese depósito no es el cobro de la prima ni pasa por `ms-pagos`.

Etiqueta del checkbox: pago de renovación automática. Apagado por defecto en `poliza-emitida` y en `parametrico`. Guardarlo persiste `renovacion_automatica` en esa Póliza en `ms-polizas`. Marcarlo no vuelve a cobrar y no llama al endpoint de renovación del operador de R6.

## Evidencia S7

`Screens` de S6 no cambia. Las ocho vistas de este flujo están en **Screens · S7 validación**.

| Vista | Web | Android |
| --- | --- | --- |
| Registro con ingresos y gastos | [`registro`](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=174-443) | [`onboarding`](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=209-815) |
| Confirmación de tarjeta | [`confirmacion-tarjeta`](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=389-519) | [`confirmacion-tarjeta`](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=338-1224) |
| Resumen de prima y renovación | [`poliza-emitida`](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=174-681) | [`poliza-emitida`](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=209-880) |
| Resumen paramétrico y renovación | [`parametrico`](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=174-795) | [`parametrico`](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=209-973) |

Recorrido oferta, tarjeta, emisión y póliza emitida: [Play web](https://www.figma.com/proto/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?page-id=174%3A382&node-id=174-647&starting-point-node-id=174-647&scaling=scale-down-width&content-scaling=fixed&hotspot-hints=1) · [Play Android](https://www.figma.com/proto/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?page-id=209%3A810&node-id=209-868&starting-point-node-id=209-868&scaling=scale-down&content-scaling=fixed&hotspot-hints=1).

Registro: [Play web](https://www.figma.com/proto/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?page-id=174%3A382&node-id=174-443&starting-point-node-id=174-443&scaling=scale-down-width&content-scaling=fixed&hotspot-hints=1) · [Play Android](https://www.figma.com/proto/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?page-id=209%3A810&node-id=209-815&starting-point-node-id=209-815&scaling=scale-down&content-scaling=fixed&hotspot-hints=1).

Pago paramétrico: [Play web](https://www.figma.com/proto/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?page-id=174%3A382&node-id=174-795&starting-point-node-id=174-795&scaling=scale-down-width&content-scaling=fixed&hotspot-hints=1) · [Play Android](https://www.figma.com/proto/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?page-id=209%3A810&node-id=209-973&starting-point-node-id=209-973&scaling=scale-down&content-scaling=fixed&hotspot-hints=1).

## Secuencia: cotizar, idoneidad, pagar, resumir

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web or Android
    participant BFF as bff-web or bff-movil
    participant Cot as ms-cotizacion
    participant Cache as CacheOF
    participant OF as AdaptadorOF
    participant Pay as ms-pagos
    participant Pol as ms-polizas

    Customer->>Client: Request Cotización
    Client->>BFF: Quote
    BFF->>Cot: datos_riesgo including stored income and spending
    Cot->>Cot: ratio against porcentaje_maximo
    alt Ratio above the rule
        Cot-->>BFF: Suitability error
        BFF-->>Client: Error
        Client-->>Customer: Show the error
    else Within the rule
        Cot->>Cache: Lookup by documento
        alt Cache miss
            Cache->>OF: Citizen id
            Note over OF: Fixed response is true
            OF-->>Cache: true
        end
        Cache-->>Cot: true or fallback on timeout
        Cot-->>BFF: Oferta and Prima
        BFF-->>Client: Oferta
        Customer->>Client: Accept
        Client->>Customer: Card form
        Customer->>Client: Confirm
        Note over Client: Card data discarded
        Client->>BFF: Accept, no card payload
        BFF->>Pay: stub-medio-pago and Prima
        Pay-->>BFF: APROBADO
        BFF->>Pol: Emit
        Pol-->>BFF: Póliza
        BFF-->>Client: Issued Póliza
        Client-->>Customer: Summary and renewal checkbox
        Customer->>Client: Set checkbox
        Client->>BFF: renovacion_automatica
        BFF->>Pol: Store preference on the Póliza
    end
```

## Secuencia: montos en el registro

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web or Android
    participant BFF as bff-web or bff-movil
    participant Id as ms-identidad

    Customer->>Client: Name, document, email, password, income, spending
    Client->>BFF: POST /registro
    BFF->>Id: Create user with ingresos_mensuales and gastos_mensuales
    Id-->>BFF: usuario_id
    BFF-->>Client: Session
```

## Contenedores

```mermaid
C4Container
title Channels and the services these views call

Person(customer, "Customer")
Person(operator, "Back-office operator")

Container(web, "Web", "Angular", "Sign-up amounts, card step, summary")
Container(android, "Android", "Compose", "Customer views only; no rating-rule editor")
Container(cms, "Back office", "Angular", "Publish porcentaje_maximo on the backend")

Container(bffw, "bff-web", "FastAPI", "Registro, POST /polizas")
Container(bffm, "bff-movil", "FastAPI", "Registro, accept cotización")

Container(id, "ms-identidad", "FastAPI", "User plus monthly amounts")
Container(cot, "ms-cotizacion", "FastAPI", "Suitability ratio and prima")
Container(cache, "CacheOF", "Redis", "Boolean per citizen id, in front of AdaptadorOF")
Container(of, "AdaptadorOF", "External stub", "Not a Solventa microservice; citizen id in; true or false; fixed true")
Container(pay, "ms-pagos", "FastAPI", "Prima token, token_referencia, APROBADO or RECHAZADO")
Container(pol, "ms-polizas", "FastAPI", "Emit and renovacion_automatica")
Container(sin, "ms-siniestros", "FastAPI", "Parametric payout")

Rel(customer, web, "Uses")
Rel(customer, android, "Uses")
Rel(operator, cms, "Changes the percentage")
Rel(web, bffw, "HTTPS")
Rel(android, bffm, "HTTPS")
Rel(cms, cot, "New regla_rating version")
Rel(bffw, id, "Create user")
Rel(bffm, id, "Create user")
Rel(bffw, cot, "Quote")
Rel(bffm, cot, "Quote")
Rel(cot, cache, "Lookup by documento")
Rel(cache, of, "Miss: citizen id, boolean")
Rel(bffw, pay, "stub-medio-pago")
Rel(bffm, pay, "stub-medio-pago")
Rel(bffw, pol, "Emit and preference")
Rel(bffm, pol, "Emit and preference")
Rel(android, sin, "Existing payout, via BFF")
Rel(web, sin, "New summary, via BFF")
```

## Dominio

```mermaid
classDiagram
class Usuario {
  usuario_id
  documento
  ingresos_mensuales
  gastos_mensuales
}
class ReglaRating {
  producto
  version
  porcentaje_maximo
  base
  gastos_fijos
  moneda
}
class Oferta {
  oferta_id
  prima
}
class PagoPrima {
  estado
  referencia_externa
}
class Poliza {
  numero
  renovacion_automatica
}
class PagoParametrico {
  monto
  poliza_numero
}
Usuario --> Oferta : stored amounts
ReglaRating --> Oferta : prices when ratio is within the rule
Oferta --> PagoPrima : charge
PagoPrima --> Poliza : APROBADO emits
PagoParametrico --> Poliza : summary sets the same flag
```

## Aceptación

- El registro web y Android exige los dos montos, rechaza un ingreso que no sea mayor que cero, y `ms-identidad` los devuelve para ese usuario.
- Una cotización cuyo ratio de gasto supera el `porcentaje_maximo` vigente devuelve error y no crea oferta.
- La cotización envía el documento del usuario a `AdaptadorOF`. El stub responde `true` o `false`, y en esta versión responde siempre `true`.
- Una cotización dentro de la regla sigue devolviendo oferta cuando `AdaptadorOF` hace timeout.
- Cambiar el `true` fijo del stub es la forma de probar el proyecto más adelante. No se reemplaza el stub por Open Finance real.
- Publicar un porcentaje nuevo en el backend cambia la siguiente cotización y deja igual la oferta anterior.
- La app Android no crea ni modifica `regla_rating`. La idoneidad usa la regla fija de `ms-cotizacion`.
- Confirmar la pantalla de tarjeta no envía el número, el vencimiento ni el código de seguridad a ninguno de los dos BFF.
- Una prima aprobada termina en el resumen, y la Póliza emitida existe.
- Marcar el checkbox en cualquiera de los dos resúmenes guarda `renovacion_automatica` en esa Póliza y no inicia otro cobro.
- El recibo paramétrico de Android y el resumen paramétrico nuevo de web muestran el pago y el mismo checkbox.

## Fuera de alcance

- Reemplazar CacheOF o `AdaptadorOF` por la integración real, o convertir Open Finance en un microservicio interno. Cambiar el booleano fijo del stub queda para las pruebas.
- Cambiar la decisión de `ms-suscripcion`.
- Una pasarela de tarjeta real. `PasarelaStub` se queda.
- Volver a pedir ingresos en la pantalla de cotización.
- Tratar un pago paramétrico como cobro de prima.
