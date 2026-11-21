# Manual de usuario — Socios de distribución

**Cómo administrar a los socios en el back-office y cómo un socio usa el API de Solventa**

Un **socio de distribución** es una empresa aliada, por ejemplo un banco o una agencia de viajes, que ofrece seguros de Solventa a sus propios clientes desde sus sistemas. Este manual tiene dos partes:

- **Parte A:** el equipo de Solventa da de alta a cada socio y controla sus claves desde el back-office.
- **Parte B:** el socio usa su clave para consultar el catálogo, cotizar y enviar originaciones por API.

| | Detalle |
| --- | --- |
| **Aplicación** | Solventa — back-office web (pestaña **Socios**) y API de socios |
| **Audiencia** | Operador y asesor de Solventa (parte A) · equipo técnico del socio (parte B) |
| **Formato del API** | REST sobre HTTPS, cuerpos en JSON |

Otras guías del producto: [Back-office](Manual-Usuario-Producto-Backoffice) · [Portal web](Manual-Usuario-Producto-Web) · [App Android](Manual-Usuario-Producto-Movil)

---

## Tabla de contenidos

**Parte A — Administración en el back-office**

1. [Quién puede hacer qué](#1-quién-puede-hacer-qué)
2. [Cómo ver los socios](#2-cómo-ver-los-socios)
3. [Cómo crear un socio](#3-cómo-crear-un-socio)
4. [Cómo rotar la clave de un socio](#4-cómo-rotar-la-clave-de-un-socio)
5. [Cómo revocar una clave](#5-cómo-revocar-una-clave)
6. [Cómo revocar un socio](#6-cómo-revocar-un-socio)

**Parte B — Uso del API por parte del socio**

7. [Antes de empezar](#7-antes-de-empezar)
8. [Consultar el catálogo](#8-consultar-el-catálogo)
9. [Consultar un producto](#9-consultar-un-producto)
10. [Cotizar para un cliente](#10-cotizar-para-un-cliente)
11. [Volver a consultar una cotización](#11-volver-a-consultar-una-cotización)
12. [Enviar una originación hipotecaria](#12-enviar-una-originación-hipotecaria)
13. [Qué ve el cliente](#13-qué-ve-el-cliente)
14. [Errores y cómo resolverlos](#14-errores-y-cómo-resolverlos)

---

# Parte A — Administración en el back-office

## 1. Quién puede hacer qué

Los socios se administran en la pestaña **Socios** del back-office. Se entra con el mismo usuario y la misma contraseña del back-office.

| Acción | Operador | Asesor |
| --- | :---: | :---: |
| Ver el listado de socios y su estado | ✅ | ✅ |
| Ver los alcances y las claves de cada socio | ✅ | — |
| Crear un socio | ✅ | — |
| Rotar la clave de un socio | ✅ | — |
| Revocar una clave | ✅ | — |
| Revocar un socio | ✅ | — |

> **Resumen:** el **operador** administra a los socios. El **asesor** solo consulta qué socios existen y si están activos.

---

## 2. Cómo ver los socios

1. Inicia sesión en el back-office.
2. Abre la pestaña **Socios** en la barra superior.

**Vista del asesor.** Muestra el nombre de cada socio, su estado (**Activo** o **Revocado**) y la fecha en que se creó.

![Listado de socios para el asesor](images/socios/asesor-listado.png)

**Vista del operador.** Además del nombre, el estado y la fecha, muestra:

| Columna | Qué significa |
| --- | --- |
| **Alcances** | Qué partes del API puede usar el socio (ver [sección 3](#3-cómo-crear-un-socio)) |
| **Claves** | Cada clave del socio: su identificador corto, la fecha de creación y si está **Vigente** o **Revocada** |
| **Acciones** | **Rotar clave** y **Revocar socio** |

![Listado de socios para el operador](images/socios/operador-listado.png)

> El identificador corto de la clave (por ejemplo `5b0e7c3a`) **no es la clave**. Solo sirve para distinguir una clave de otra. La clave completa se muestra una sola vez, cuando se crea.

---

## 3. Cómo crear un socio

1. En la pestaña **Socios**, haz clic en **Nuevo socio**.
2. Escribe el **Nombre** del socio, de hasta 120 caracteres.
3. Marca los **Alcances** que tendrá. Debes marcar al menos uno:

   | Alcance | Permite al socio |
   | --- | --- |
   | `catalogo:leer` | Consultar el catálogo de productos |
   | `originaciones:escribir` | Enviar originaciones hipotecarias |
   | `cotizaciones:escribir` | Cotizar para sus clientes |
   | `cotizaciones:leer` | Volver a consultar sus cotizaciones |

4. Haz clic en **Crear socio**. El botón se habilita cuando el formulario está completo.

![Formulario de nuevo socio](images/socios/operador-nuevo-socio.png)

Al crear el socio aparece su **Clave de API**:

![Clave de API recién creada](images/socios/operador-clave-creada.png)

> ⚠️ **Copia la clave ahora.** Solventa no la guarda en ningún lado y **no se volverá a mostrar**. Usa **Copiar**, entrégala al socio por un canal seguro y después haz clic en **Ya la guardé**. Si se pierde, rota la clave ([sección 4](#4-cómo-rotar-la-clave-de-un-socio)).

El socio nuevo aparece en el listado, activo y con una clave vigente:

![Listado con el socio nuevo](images/socios/operador-listado-con-nuevo.png)

---

## 4. Cómo rotar la clave de un socio

Rotar es **emitir una clave nueva** para un socio activo. Sirve para cambiar la clave cada cierto tiempo o para reponer una que se perdió.

1. En la fila del socio, haz clic en **Rotar clave**.
2. Copia la clave nueva, igual que al crear el socio, y haz clic en **Ya la guardé**.

![Clave rotada](images/socios/operador-clave-rotada.png)

> La clave anterior **sigue funcionando** hasta que la revoques. Así el socio puede cambiar a la nueva sin cortar su servicio. Cuando confirme que ya usa la nueva, revoca la anterior ([sección 5](#5-cómo-revocar-una-clave)).

---

## 5. Cómo revocar una clave

Revocar una clave la deja inservible para siempre. El socio sigue activo con sus otras claves.

1. En la columna **Claves**, junto a la clave vigente, haz clic en **Revocar**.
2. Confirma con **Confirmar**, o vuelve atrás con **Cancelar**.

![Confirmación para revocar una clave](images/socios/operador-revocar-clave.png)

La clave pasa a mostrarse como **Revocada el** con su fecha. Las integraciones que la usen dejan de funcionar en menos de un minuto.

---

## 6. Cómo revocar un socio

Revocar un socio corta todo su acceso al API: el socio y **todas** sus claves dejan de funcionar.

1. En la fila del socio, haz clic en **Revocar socio**.
2. Lee la advertencia y confirma con **Confirmar**.

![Confirmación para revocar un socio](images/socios/operador-revocar-socio.png)

> ⚠️ **No se puede deshacer.** Si el socio vuelve a trabajar con Solventa, hay que crearlo de nuevo.

El socio queda en estado **Revocado**, con todas sus claves revocadas y sin acciones disponibles:

![Socio revocado](images/socios/operador-socio-revocado.png)

---

# Parte B — Uso del API por parte del socio

## 7. Antes de empezar

Para usar el API necesitas:

| Qué | Dónde se consigue |
| --- | --- |
| **URL base** del API | La entrega Solventa. En este manual aparece como `{{baseUrlApiSocios}}` |
| **Clave de API** | La entrega el operador de Solventa al crear el socio o al rotar su clave |
| **Alcances** | Los define Solventa al crear el socio. Cada operación pide uno (ver la tabla) |

**Cómo autenticarte.** Envía tu clave en la cabecera `X-Socio-Api-Key` en **cada** solicitud. No hay inicio de sesión ni token que renovar.

```http
X-Socio-Api-Key: {{socioApiKey}}
```

**Operaciones disponibles**

| Operación | Método y ruta | Alcance requerido |
| --- | --- | --- |
| Consultar el catálogo | `GET {{baseUrlApiSocios}}/v1/catalogo` | `catalogo:leer` |
| Consultar un producto | `GET {{baseUrlApiSocios}}/v1/catalogo/{{productoCodigo}}` | `catalogo:leer` |
| Cotizar para un cliente | `POST {{baseUrlApiSocios}}/v1/cotizaciones` | `cotizaciones:escribir` |
| Volver a consultar una cotización | `GET {{baseUrlApiSocios}}/v1/cotizaciones/{{cotizacionId}}` | `cotizaciones:leer` |
| Enviar una originación hipotecaria | `POST {{baseUrlApiSocios}}/v1/originaciones-hipotecarias` | `originaciones:escribir` |

> 🔒 **Cuida tu clave como una contraseña.** No la publiques en el código de un sitio web ni de una app móvil: úsala solo desde tus servidores. Si crees que se filtró, pide a Solventa que la rote y revoque la anterior.

> **Variables.** Los valores entre `{{ }}` son variables, igual que en Postman. Reemplázalos por tus datos.

---

## 8. Consultar el catálogo

Devuelve todos los productos que puedes ofrecer, con sus coberturas, sus límites y los datos de riesgo que pide cada uno para cotizar.

**Solicitud**

```http
GET {{baseUrlApiSocios}}/v1/catalogo
X-Socio-Api-Key: {{socioApiKey}}
```

```bash
curl "{{baseUrlApiSocios}}/v1/catalogo" \
  -H "X-Socio-Api-Key: {{socioApiKey}}"
```

**Respuesta `200 OK`** (fragmento)

```json
{
  "productos": [
    {
      "codigo": "soat-motocicleta",
      "nombre": "SOAT motocicleta",
      "moneda": "COP",
      "coberturas": [
        {
          "codigo": "gastos_medicos",
          "nombre": "Gastos médicos, quirúrgicos, farmacéuticos y hospitalarios",
          "limite": { "valor": "800.00", "unidad": "SMLDV" }
        },
        {
          "codigo": "incapacidad_permanente",
          "nombre": "Incapacidad permanente",
          "limite": { "valor": "180.00", "unidad": "SMLDV" }
        }
      ],
      "datosRiesgo": [
        { "nombre": "cilindraje_cc", "tipo": "rango", "minimo": "50.00", "maximo": "1800.00" },
        {
          "nombre": "ciudad_circulacion",
          "tipo": "valores",
          "valores": ["bogota", "medellin", "cali", "barranquilla", "bucaramanga"]
        },
        { "nombre": "modelo_anio", "tipo": "rango", "minimo": "2000.00", "maximo": "2026.00" }
      ]
    }
  ]
}
```

El fragmento muestra 2 de las 4 coberturas del SOAT y omite los demás productos.

![Consulta del catálogo en Postman](images/socios/api-catalogo.png)

---

## 9. Consultar un producto

Devuelve un solo producto. Lo más útil de esta consulta es `datosRiesgo`: los datos que debes enviar para cotizar ese producto.

**Solicitud**

```http
GET {{baseUrlApiSocios}}/v1/catalogo/{{productoCodigo}}
X-Socio-Api-Key: {{socioApiKey}}
```

```bash
curl "{{baseUrlApiSocios}}/v1/catalogo/viaje" \
  -H "X-Socio-Api-Key: {{socioApiKey}}"
```

**Respuesta `200 OK`**

```json
{
  "codigo": "viaje",
  "nombre": "Viaje",
  "moneda": "COP",
  "coberturas": [
    {
      "codigo": "viaje",
      "nombre": "Viaje cubierto",
      "limite": { "valor": "10000000.00", "unidad": "MONEDA" }
    }
  ],
  "datosRiesgo": [
    { "nombre": "destino", "tipo": "texto" },
    { "nombre": "duracion", "tipo": "rango", "minimo": "1.00", "maximo": "365.00" }
  ]
}
```

**Cómo leer `datosRiesgo`**

| `tipo` | Qué debes enviar al cotizar |
| --- | --- |
| `texto` | Un texto libre. Ejemplo: `"destino": "cartagena"` |
| `rango` | Un número entre `minimo` y `maximo`. Ejemplo: `"duracion": 7` |
| `valores` | Uno de los valores de la lista `valores` |

![Consulta de un producto en Postman](images/socios/api-catalogo-producto.png)

Si el código no existe, la respuesta es `404 Not Found`:

```json
{ "codigo": "no_encontrado", "mensaje": "No existe" }
```

---

## 10. Cotizar para un cliente

Crea una cotización a nombre de un cliente que **ya tiene cuenta en Solventa**. El cliente se identifica por su documento.

**Cabeceras**

| Cabecera | Obligatoria | Descripción |
| --- | :---: | --- |
| `X-Socio-Api-Key` | ✅ | Tu clave de API |
| `Idempotency-Key` | ✅ | Un identificador único por cotización, de 8 a 91 caracteres. Si repites la solicitud con la misma clave, no se crea una cotización nueva (ver abajo) |
| `Content-Type` | ✅ | `application/json` |

**Cuerpo**

| Campo | Tipo | Descripción |
| --- | --- | --- |
| `tipoDocumento` | texto | Tipo de documento del cliente. Ejemplo: `CC` |
| `numeroDocumento` | texto | Número de documento del cliente |
| `producto` | texto | Código del producto, tomado del catálogo |
| `datosRiesgo` | objeto | Los datos de riesgo que pide el producto ([sección 9](#9-consultar-un-producto)) |

**Solicitud**

```http
POST {{baseUrlApiSocios}}/v1/cotizaciones
X-Socio-Api-Key: {{socioApiKey}}
Idempotency-Key: {{idempotencyKey}}
Content-Type: application/json
```

```json
{
  "tipoDocumento": "{{tipoDocumento}}",
  "numeroDocumento": "{{numeroDocumento}}",
  "producto": "{{productoCodigo}}",
  "datosRiesgo": {
    "destino": "cartagena",
    "duracion": 7
  }
}
```

```bash
curl -X POST "{{baseUrlApiSocios}}/v1/cotizaciones" \
  -H "X-Socio-Api-Key: {{socioApiKey}}" \
  -H "Idempotency-Key: {{idempotencyKey}}" \
  -H "Content-Type: application/json" \
  -d '{"tipoDocumento": "CC", "numeroDocumento": "{{numeroDocumento}}", "producto": "viaje", "datosRiesgo": {"destino": "cartagena", "duracion": 7}}'
```

**Respuesta `201 Created`**

```json
{
  "cotizacionId": "8e4acd4f-9b18-4f02-873a-a67ae6ac6517",
  "estado": "cotizada",
  "producto": "viaje",
  "prima": "84000.00",
  "primaNeta": "77000.00",
  "gastosExpedicion": "7000.00",
  "moneda": "COP",
  "venceEn": "2026-11-21T16:57:47.291072Z",
  "vencida": false,
  "consentimientoPendiente": true
}
```

![Cotización creada en Postman](images/socios/api-cotizacion-creada.png)

**Qué significa cada campo**

| Campo | Significado |
| --- | --- |
| `cotizacionId` | Identificador de la cotización. Guárdalo para volver a consultarla |
| `prima` | Valor total que paga el cliente: `primaNeta` + `gastosExpedicion` |
| `venceEn` | Fecha y hora (UTC) hasta la que el cliente puede aceptar la oferta |
| `vencida` | `true` cuando ya pasó `venceEn` |
| `consentimientoPendiente` | `true` si el cliente todavía no autorizó el uso de sus datos. La cotización se crea igual, y el cliente autoriza cuando acepta la oferta |

**Reintentos seguros (`Idempotency-Key`).** Si la red falla y no sabes si la cotización se creó, repite la solicitud con la **misma** `Idempotency-Key`. Recibirás `200 OK` con la misma cotización, sin duplicarla. Para una cotización nueva, usa una clave nueva.

**Cliente sin cuenta.** Si el documento no pertenece a un cliente de Solventa, la respuesta es `404 Not Found`. El cliente debe registrarse en Solventa antes de cotizar.

```json
{
  "codigo": "cliente_no_registrado",
  "mensaje": "El documento no corresponde a un cliente de Solventa"
}
```

![Cotización para un documento sin cuenta](images/socios/api-cotizacion-cliente-no-registrado.png)

---

## 11. Volver a consultar una cotización

Devuelve el estado actual de una cotización que creaste. Solo puedes consultar **tus** cotizaciones: la de otro socio responde `404`.

**Solicitud**

```http
GET {{baseUrlApiSocios}}/v1/cotizaciones/{{cotizacionId}}
X-Socio-Api-Key: {{socioApiKey}}
```

```bash
curl "{{baseUrlApiSocios}}/v1/cotizaciones/{{cotizacionId}}" \
  -H "X-Socio-Api-Key: {{socioApiKey}}"
```

**Respuesta `200 OK`**

```json
{
  "cotizacionId": "8e4acd4f-9b18-4f02-873a-a67ae6ac6517",
  "estado": "cotizada",
  "producto": "viaje",
  "prima": "84000.00",
  "primaNeta": "77000.00",
  "gastosExpedicion": "7000.00",
  "moneda": "COP",
  "venceEn": "2026-11-21T16:57:47.291072Z",
  "vencida": false
}
```

![Reconsulta de la cotización en Postman](images/socios/api-cotizacion-reconsulta.png)

---

## 12. Enviar una originación hipotecaria

Si eres una entidad que otorga créditos hipotecarios, envía a Solventa los datos del crédito de tu cliente. Con eso Solventa le ofrece un **seguro de vida hipotecario** con esos valores. El cliente debe tener cuenta en Solventa.

**Cuerpo**

| Campo | Tipo | Descripción |
| --- | --- | --- |
| `tipoDocumento` | texto | Tipo de documento del cliente |
| `numeroDocumento` | texto | Número de documento del cliente |
| `valor` | número | Valor del crédito, en la moneda del cliente |
| `plazoMeses` | número | Plazo del crédito en meses, entre 6 y 360 |

**Solicitud**

```http
POST {{baseUrlApiSocios}}/v1/originaciones-hipotecarias
X-Socio-Api-Key: {{socioApiKey}}
Content-Type: application/json
```

```json
{
  "tipoDocumento": "{{tipoDocumento}}",
  "numeroDocumento": "{{numeroDocumento}}",
  "valor": 250000000,
  "plazoMeses": 240
}
```

```bash
curl -X POST "{{baseUrlApiSocios}}/v1/originaciones-hipotecarias" \
  -H "X-Socio-Api-Key: {{socioApiKey}}" \
  -H "Content-Type: application/json" \
  -d '{"tipoDocumento": "CC", "numeroDocumento": "{{numeroDocumento}}", "valor": 250000000, "plazoMeses": 240}'
```

**Respuesta `201 Created`**

```json
{
  "estado": "pendiente",
  "valor": 250000000,
  "plazoMeses": 240
}
```

`pendiente` significa que la oferta está esperando a que el cliente la autorice y la acepte ([sección 13](#13-qué-ve-el-cliente)).

![Originación hipotecaria en Postman](images/socios/api-originacion-hipotecaria.png)

---

## 13. Qué ve el cliente

Lo que envías por API le llega a tu cliente en el portal y en la app de Solventa. **El cliente siempre decide:** nada se emite sin que él acepte.

### 13.1. Una cotización

1. En **Inicio** el cliente ve la cotización lista para aceptar.

   ![Cotización del socio en el inicio del cliente](images/socios/cliente-inicio-cotizacion-socio.png)

2. Abre la oferta, con la prima, la prima neta, los gastos de expedición y la vigencia, y la acepta.

   ![Oferta de viaje](images/socios/cliente-oferta-viaje.png)

3. Si la cotización tenía `consentimientoPendiente: true`, en este paso autoriza el uso de sus datos. Después confirma el medio de pago.

   ![Confirmación del medio de pago](images/socios/cliente-pago-viaje.png)

4. La póliza queda emitida y aparece en **Pólizas**.

   ![Póliza de viaje emitida](images/socios/cliente-poliza-viaje-emitida.png)

   ![Detalle de la póliza de viaje](images/socios/cliente-poliza-viaje-detalle.png)

### 13.2. Una originación hipotecaria

1. En **Inicio** aparece la tarjeta **Vida hipotecario**. El cliente autoriza la consulta de su información crediticia. El valor y el plazo vienen de tu originación y el cliente no puede cambiarlos.

   ![Consentimiento de vida hipotecario](images/socios/cliente-consentimiento-hipotecario.png)

2. Solventa calcula una oferta personalizada.

   ![Cálculo de la oferta](images/socios/cliente-calculando-oferta-hipotecario.png)

3. El cliente ve la prima y los factores que la explican, y acepta.

   ![Oferta de vida hipotecario](images/socios/cliente-oferta-hipotecario.png)

4. Confirma el medio de pago y la póliza queda emitida.

   ![Pago de vida hipotecario](images/socios/cliente-pago-hipotecario.png)

   ![Póliza de vida hipotecario emitida](images/socios/cliente-poliza-hipotecario-emitida.png)

Al final, el cliente ve todas sus pólizas juntas, incluidas las que nacieron por un socio:

![Pólizas del cliente](images/socios/cliente-polizas.png)

---

## 14. Errores y cómo resolverlos

Todas las respuestas de error vienen en JSON.

| Código | Cuándo pasa | Ejemplo de respuesta | Qué hacer |
| --- | --- | --- | --- |
| `401` | Falta la cabecera `X-Socio-Api-Key` | `{"detail": "API key de socio requerida"}` | Envía tu clave en cada solicitud |
| `401` | La clave no existe, fue revocada o el socio fue revocado | `{"detail": "API key de socio invalida"}` | Revisa la clave. Si la rotaron, usa la nueva. Si no, contacta a Solventa |
| `403` | Tu socio no tiene el alcance que pide la operación | `{"detail": "El socio no tiene el alcance requerido"}` | Pide a Solventa que habilite el alcance (ver [sección 7](#7-antes-de-empezar)) |
| `404` | El documento no es de un cliente de Solventa | `{"codigo": "cliente_no_registrado", "mensaje": "El documento no corresponde a un cliente de Solventa"}` | El cliente debe registrarse en Solventa primero |
| `404` | El producto o la cotización no existe, o la cotización es de otro socio | `{"codigo": "no_encontrado", "mensaje": "No existe"}` | Revisa el código o el `cotizacionId` |
| `422` | Falta un campo, sobra un campo, un dato no es válido o falta `Idempotency-Key` | Detalle del campo con problema | Corrige el cuerpo o las cabeceras según la tabla de cada operación |
| `503` | Solventa no está disponible en este momento | `{"codigo": "servicio_no_disponible", "mensaje": "Intenta de nuevo en unos minutos"}` | Reintenta más tarde. En cotizaciones, reintenta con la misma `Idempotency-Key` |

> **¿Revocaron tu clave?** Una clave revocada deja de funcionar en menos de un minuto y responde `401`. Pide una nueva al operador de Solventa.
