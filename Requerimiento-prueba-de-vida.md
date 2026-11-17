# Requerimiento prueba de vida

La prueba de vida es el paso 4 de 4 del alta en Android. El orden se mantiene: idioma, consentimiento, registro, prueba de vida. El registro ya creó la cuenta con `pruebaDeVida = no`. En este paso la persona encuadra la cara en una elipse, toma una foto con la cámara frontal y la app la envía al stub de `bff-movil`. El stub responde `ok` o `no`. Un `ok` actualiza la cuenta. No hay proveedor de identidad.

El enunciado pide, en el canal móvil, verificación de identidad por selfie o prueba de vida, y aparte el acceso con huella o rostro ([MISW4501-202614-Proyecto.pdf](files/MISW4501-202614-Proyecto.pdf), §2.3 KYC y §5.2; la cita está en [análisis de flujos](analisis-final/analisis-flujos-faltantes.md) y en [Backlog refinado · semana 3](Backlog-refinado-semana-3.md), épica E4). Este requerimiento cubre solo la selfie del alta. La huella y el rostro del login son [HU-49](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-142) y [HU-50](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-143): el teléfono los resuelve y la foto no sale del dispositivo.

[SOLV-141](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-141) (TASK-48, HU-48) está en Done. Pide un resultado simulado `ok` o `no` tras el selfie, sin el informe del proveedor. La historia padre es [SOLV-246](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-246) (HU-145), también Done. En el código la pantalla es un view model stub, sin llamada al BFF. El análisis de flujos deja ese hueco como reabrir HU-48, no como épica nueva.

[Contratos BFF · HU-123](Contratos-BFF.md) guardaba solo la cadena `pruebaDeVida` en `POST /registro` y dejaba la selfie en el teléfono. Este paso cambia eso: la foto viaja al stub de `bff-movil` y la cadena del registro sigue siendo el resultado, no el archivo.

El portal no tiene esta pantalla. El alta web sigue en tres pasos: idioma, registro y consentimiento ([Arquitectura de información](Arquitectura-de-informacion-cliente-L1.md), [Manual móvil](Manual-Usuario-Cliente-Movil.md) §4.3).

## Decisiones

- La vista es `prueba-de-vida`, Shell A. La barra inferior sigue oculta. El orden del alta Android se mantiene como está en la app: idioma, consentimiento, registro, prueba de vida. Registro crea la cuenta con `pruebaDeVida = no`. Después del selfie, un `ok` actualiza esa cuenta.
- El permiso de cámara se pide en esta pantalla, en el momento del disparo. Splash no lo pide.
- Solo se abre la cámara frontal. El encuadre es una elipse (silueta) sobre el preview. El disparo guarda una foto fija JPEG. No hay video ni ráfaga.
- La app envía ese JPEG al stub de `bff-movil` y espera la respuesta antes de marcar el paso.
- El stub no llama a un proveedor de KYC, no escribe la imagen en `ms-identidad` ni en almacenamiento de objetos, y no deja los bytes en el log. Responde `{ "resultado": "ok" }` o `{ "resultado": "no" }`.
- `ok` habilita **Continuar**. Esa acción abre Inicio. La cuenta ya existe: `PATCH /v1/cliente/prueba-de-vida` guarda la cadena `ok`. La foto no viaja en ese cuerpo. `POST /registro` sigue mandando `pruebaDeVida = no` en el alta, y el cuerpo de HU-123 no cambia. `bff-movil` reenvía esa cadena a `ms-identidad`, que la guarda en `prueba_de_vida`.
- `no`, el permiso denegado o un fallo del stub dejan seguir con la foto del documento que ya se cargó en el registro. La persona puede repetir la captura.
- **Ya tengo cuenta** abre el login, igual que en el resto del alta.
- `POST /v1/identidad/prueba-de-vida` no lleva Bearer. `PATCH /v1/cliente/prueba-de-vida` sí, porque la cuenta ya existe. Si la app manda `X-Correlation-Id`, el BFF lo propaga.
- Un archivo vacío, de otro tipo o por encima de 10 MB responde HTTP 200 con `resultado = no`, para que la app muestre el mismo camino de documento. 10 MB es el tope ya usado para la evidencia del siniestro.
- El stub caído responde 503 `servicio_no_disponible`. La pantalla ofrece reintento y, en el mismo estado, **Continuar con el documento**.

## Navegación

```mermaid
flowchart LR
  Consentimiento --> Registro
  Registro --> PruebaDeVida
  PruebaDeVida -->|"foto JPEG"| StubBff["bff-movil stub"]
  StubBff -->|"ok o no"| PruebaDeVida
  PruebaDeVida -->|"ok"| Inicio
  PruebaDeVida -->|"documento"| Inicio
  PruebaDeVida -->|"Ya tengo cuenta"| Login
```

| Canal | Pantalla | Barra |
| --- | --- | --- |
| Android | `prueba-de-vida`, paso 4 de 4 | Oculta. Shell A |
| Web | No hay vista | El alta no pide cámara ni `pruebaDeVida` |

## Requisitos funcionales

[SOLV-141](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-141) ya existe y está cerrada como stub de view model. Estas filas son el alcance que falta en esa tarea. No se abre otra épica.

### App Android

| Historia | Comportamiento |
| --- | --- |
| [SOLV-141](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-141) Captura | Paso 4 de 4. Preview de la cámara frontal con la cara dentro de la elipse. Un disparo produce un JPEG. |
| [SOLV-141](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-141) Permiso | El permiso se pide al disparar. Si se niega, el texto explica que se puede seguir con el documento ya cargado. |
| [SOLV-141](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-141) Resultado | Con `ok`, **Continuar** abre Inicio. Con `no`, con 503 o con permiso denegado, se puede reintentar o **Continuar con el documento**. |
| [SOLV-141](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-141) Registro | `POST /registro` ya ocurrió y mandó `pruebaDeVida = no`. Un `ok` posterior se guarda con `PATCH /v1/cliente/prueba-de-vida`. Seguir sin foto deja la cuenta en `no`. |

### Núcleo y BFF

| Historia | Comportamiento |
| --- | --- |
| [SOLV-141](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-141) Stub | `bff-movil` recibe el JPEG, no lo persiste y devuelve `ok` o `no`. `bff-web` no publica esta ruta. `ms-identidad` guarda la cadena en `usuario.prueba_de_vida`. |

## Vistas

El paso de datos sigue en [prueba-de-vida](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=264-904). La cámara frontal del paso siguiente está en [prueba-de-vida-camara](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=359-1349), en la página Screens · S7 validación, al lado de ese marco.

### App Android (`prueba-de-vida`)

Título **Prueba de vida**. Línea de paso: `Paso 4 de 4 · Prueba de vida`. Texto: "Una selfie confirma que eres tú. Si la verificación simulada no pasa, sigues con tu documento."

El centro de la pantalla es el preview de la cámara frontal. Una elipse recorta la silueta de la cara; lo de fuera de la elipse queda atenuado. Debajo, el botón de disparo toma una sola foto.

Después del envío:

- `ok`: la elipse muestra la foto tomada y el botón primario **Continuar** abre Inicio y guarda `ok`.
- `no`: el texto dice que la verificación simulada no pasó. Botón primario **Repetir foto**. Botón de texto **Continuar con el documento**, que abre Inicio y deja `prueba_de_vida = no`.
- Permiso denegado: no hay preview. El mismo par **Repetir foto** (vuelve a pedir el permiso) y **Continuar con el documento**.
- 503: el texto pide reintento. **Reintentar** vuelve a mandar el mismo JPEG. **Continuar con el documento** no espera al stub.

**Ya tengo cuenta** queda como enlace de texto y abre el login. No envía la foto.

## Contratos

Solo `bff-movil`. El stub existe en `/v1` y en `/bff-movil/v1`, sin Bearer. El `PATCH` existe solo en `/v1` y pide Bearer. `X-Correlation-Id`, si viene, se propaga.

| Método y ruta | Quién | Cuerpo |
| --- | --- | --- |
| `POST /v1/identidad/prueba-de-vida` | Alta Android, sin sesión | `multipart/form-data`, un archivo `foto`, `image/jpeg`, hasta 10 MB |
| `PATCH /v1/cliente/prueba-de-vida` | La misma cuenta, con Bearer | `{ "pruebaDeVida": "ok" }` o `"no"`. Solo el dueño. `ms-identidad` guarda la cadena en `prueba_de_vida` |

Respuesta 200:

```json
{ "resultado": "ok" }
```

`resultado` es `ok` o `no`.

El stub responde así:

1. JPEG no vacío, tipo `image/jpeg` y tamaño hasta 10 MB: `resultado = ok`.
2. Vacío, otro tipo o más de 10 MB: HTTP 200 y `resultado = no`.
3. El proceso del stub no responde: 503 `servicio_no_disponible`.

El archivo se descarta al armar la respuesta. `POST /registro` no recibe la imagen. En este orden el alta manda `no`, y un `ok` posterior viaja en el `PATCH`:

```json
{
  "nombre": "Camila",
  "apellidos": "Restrepo",
  "documento": "1012345678",
  "correo": "camila@correo.com",
  "pruebaDeVida": "no",
  "habeasData": true
}
```

Ese cuerpo es el de [HU-123](Contratos-BFF.md). `pruebaDeVida` sigue siendo `ok` o `no`.

## Brechas y comportamiento objetivo

| Id | Hoy | Objetivo |
| --- | --- | --- |
| V1 | [SOLV-141](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-141) está Done y la pantalla no llama al BFF | La vista toma la foto en la elipse y espera `ok` o `no` del stub |
| V2 | HU-123 deja la selfie en el teléfono | `POST /v1/identidad/prueba-de-vida` en `bff-movil` recibe el JPEG y no lo guarda |
| V3 | El marco S7 de datos no muestra la cámara | [prueba-de-vida-camara](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=359-1349) es el preview con la elipse y el disparo |
| V4 | Un fallo de verificación no tiene acción distinta de **Continuar** | `no`, permiso denegado y 503 ofrecen repetir o seguir con el documento |

## Aceptación

- En el alta Android, después del registro, se abre **Prueba de vida** con la barra oculta y el paso 4 de 4.
- El permiso de cámara se pide en esta pantalla. Splash no lo pide.
- Con el permiso concedido, el preview usa la cámara frontal y la cara queda dentro de la elipse.
- El disparo produce un JPEG y la app lo envía a `POST /v1/identidad/prueba-de-vida`.
- Un JPEG válido recibe `resultado = ok`. **Continuar** abre Inicio y `PATCH /v1/cliente/prueba-de-vida` manda `"pruebaDeVida": "ok"`.
- Un archivo vacío, de otro tipo o mayor de 10 MB recibe HTTP 200 y `resultado = no`.
- Con `no`, la persona puede repetir la foto o continuar con el documento. En ese segundo caso la cuenta queda en `"pruebaDeVida": "no"`.
- Si niega el permiso, no hay preview y puede seguir con el documento.
- Si el stub responde 503, **Reintentar** reenvía el mismo JPEG y **Continuar con el documento** no bloquea el alta.
- El stub no guarda la imagen, no la escribe en el log y no llama a un proveedor de identidad.
- **Ya tengo cuenta** abre el login sin enviar la foto.
- El portal no muestra esta pantalla y su `POST /registro` no lleva `pruebaDeVida`.
- La huella o el rostro del login no usan esta ruta.

## Fuera de alcance

- Proveedor real de prueba de vida, comparación con el documento y OCR. El alta sigue pidiendo la foto de una cara del documento, como en [HU-145](Grouped-HUs.md).
- Guardar el JPEG en `ms-identidad`, en S3 o en el teléfono más allá de la petición en curso.
- Cámara trasera, video, ráfaga y galería en este paso.
- La misma vista en el portal.
- Huella o rostro para entrar a una cuenta ya creada ([HU-49](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-142), [HU-50](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-143)).
- Los estados `ok`, `no`, permiso denegado y 503 como marcos aparte. La pantalla de cámara es el marco S7; esos estados se describen en este documento.
