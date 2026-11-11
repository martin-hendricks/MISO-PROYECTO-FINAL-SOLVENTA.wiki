# Requerimiento notificaciones push (FCM) y usuarios en el CMS

El cliente Android recibe en el teléfono los cambios de su póliza y los mensajes que el operador escribe a propósito. Al tocar un aviso de póliza, la app abre el detalle de esa póliza. El operador, en el CMS, elige a quién avisar y administra las cuentas `cliente`.

El estado de partida es la rama `develop` (`5078dac`).

Hoy `notificaciones` ya registra dispositivos (`POST /v1/notificaciones/dispositivos`), guarda `dispositivo_push`, consume `PolizaEmitida`, `PolizaRenovada`, `PolizaModificada` y `PolizaCancelada` desde MSK y despacha por el puerto `EnviadorPush`. La fábrica en `apps/backend/notificaciones/app/main.py` conecta `PushStub`: devuelve `stub-<notificacion_id>` y no llama a FCM ni a APNs. No hay credenciales de Firebase en el repositorio ni en el ExternalSecret del chart.

La app (`com.grupo8_uniandes.solventa`, minSdk 24) no declara `firebase-messaging`, no tiene `google-services.json`, no pide `POST_NOTIFICATIONS` y no registra un `FirebaseMessagingService`. `PushRepository` está en Koin y ninguna pantalla lo llama. El cliente publica en `cliente/push`; `bff-movil` expone `POST /cliente/avisos/token` y, en v1, reenvía el token a `notificaciones`. `POST /cliente/push` responde 404. `CustomerShell` no pasa un push a `CustomerNavHost`, y `MainActivity` no lee un número de póliza en el intent.

En el CMS, **Clientes** está reservada al `asesor` (`sections.ts`). La lista sale de la constante `CLIENTES` de `bff-web` (`asesor.py`); el propio código marca que el CRM depende de `ms-identidad` y no está conectado. `ms-identidad` crea, autentica, consulta y actualiza el perfil de un usuario. No lista cuentas ni cambia `estado`. El dominio ya distingue `ACTIVO` e `INACTIVO`, y `autenticar` rechaza la cuenta inactiva.

## Decisiones

- El envío real es un adaptador nuevo del puerto `EnviadorPush` dentro de `notificaciones`. Sustituye a `PushStub` en `main.py`. No se crea otro microservicio.
- La cuenta de servicio de Firebase vive en Secrets Manager y llega al pod por ExternalSecret, el mismo mecanismo que `SOLVENTA_TOKEN_SECRET`. `google-services.json` va en la app. Ningún secreto se commitea.
- Cada push lleva un mensaje `data`: `notificacionId`, `tipo`, `titulo`, `cuerpo`, `destino` y `poliza` (opcional). `titulo` y `cuerpo` son el texto que el usuario lee en la bandeja.
- Un evento de póliza guarda `poliza` con `payload.numero` y `destino = poliza-detalle`. El texto sale de `construir_contenido`: emitida, renovada, coberturas actualizadas, cancelada con devolución si el evento la trae.
- Un mensaje escrito en el CMS usa `tipo = mensaje_operador`. Puede traer `poliza`. Sin póliza, el toque abre Inicio.
- El identificador del dispositivo es el Firebase Installation ID (FID), no el token de registro de FCM. La app lo obtiene con `FirebaseMessaging.register()` y lo guarda en `dispositivo_push.token`. El adaptador lo envía en `message.fid`. El campo JSON del API sigue llamándose `token`.
- FCM responde `UNREGISTERED` o que el FID es inválido: esa fila de `dispositivo_push` pasa a `activo = false`.
- El CRUD del CMS cubre solo `rol = cliente`. Eliminar pone `INACTIVO` y conserva la fila. Desactivar la cuenta desactiva también sus dispositivos, así que deja de recibir push.
- **Clientes** la ven el `asesor` (solo lectura, más **Cotizar**) y el `operador` (alta, edición y activar o desactivar). **Notificaciones** es solo del `operador`.

## Flujo

```mermaid
flowchart LR
  Login[Login Android] --> Permiso[POST_NOTIFICATIONS]
  Permiso -->|concedido| Fid[Firebase Installation ID]
  Fid --> BffMovil["bff-movil avisos/token"]
  BffMovil --> Dispositivo[dispositivo_push]
  Evento[Evento de poliza] --> Notificaciones[notificaciones]
  Cms[CMS Notificaciones] --> BffWeb[bff-web]
  BffWeb --> Notificaciones
  Dispositivo --> Notificaciones
  Notificaciones --> Fcm[Adaptador FCM]
  Fcm --> Bandeja[Bandeja del telefono]
  Bandeja -->|toque con poliza| Detalle[PolizaDetalleRoute]
```

## Requisitos funcionales por canal

Los identificadores son propuesta. En Jira se crean como historias nuevas.

### App Android

| Historia | Comportamiento |
| --- | --- |
| [crear HU] Permiso al entrar | Tras un login correcto, en API 33 o superior, la app pide `POST_NOTIFICATIONS`. En API 24 a 32 el permiso es implícito y se sigue al registro del FID. |
| [crear HU] Registro del FID | Si el usuario concede el permiso, la app llama `FirebaseMessaging.register()` y envía el Firebase Installation ID con `plataforma = android`. El manifiesto declara `firebase_messaging_installation_id_enabled`. Si niega el permiso, la sesión continúa y esa entrada no vuelve a preguntar. |
| [crear HU] FID que cambia | `onRegistered` vuelve a registrar el FID de la sesión abierta. Cerrar sesión lee el FID con `FirebaseInstallations` y desactiva el dispositivo, sin llamar a `getToken()`. |
| [crear HU] Bandeja | El aviso se muestra en un canal de notificaciones. El título y el cuerpo son los del mensaje `data`. |
| [crear HU] Toque de póliza | Con `destino = poliza-detalle` y `poliza`, el toque abre la app, en frío o en caliente, en `PolizaDetalleRoute` de ese número. Si la sesión venció, el login termina en ese detalle. Sin `poliza`, el toque abre Inicio. |
| [crear HU] Ruta del identificador | El cliente deja de llamar `cliente/push`. Usa `POST /v1/cliente/avisos/token`, que `bff-movil` reenvía a `notificaciones`. El cuerpo sigue llamando `token` al valor, y ese valor es el FID. |

### Servicio `notificaciones`

| Historia | Comportamiento |
| --- | --- |
| [crear HU] Adaptador FCM | Implementa `EnviadorPush` con la API HTTP v1 de FCM y dirige el mensaje con `message.fid`. `main.py` lo usa cuando hay credenciales. Sin credenciales, el proceso no arranca en el ambiente desplegado. `PushStub` queda solo para pruebas. |
| [crear HU] Póliza en la fila | `notificacion` guarda `poliza`. Los cuatro eventos de póliza la llenan con `payload.numero` y fijan `destino = poliza-detalle`. |
| [crear HU] Difusión | `POST /v1/notificaciones/difusiones`, rol `operador`. Audiencia `todos` o una lista de `usuarioIds`, más `titulo`, `cuerpo` y `poliza` opcional. Crea una notificación por usuario con al menos un dispositivo activo y responde cuántas se enviaron, cuántas fallaron y cuántos usuarios no tenían dispositivo. |
| [crear HU] Audiencia | `GET /v1/notificaciones/audiencia` lista los clientes con dispositivo activo: usuario, nombre y cantidad de dispositivos. |

### `ms-identidad`

| Historia | Comportamiento |
| --- | --- |
| [crear HU] Listar | `GET /v1/usuarios` filtra `rol=cliente`, `estado` y un texto `q` sobre nombre, correo y documento. Paginado. Lo llaman `operador` y `asesor`. |
| [crear HU] Editar | `PATCH /v1/usuarios/{id}` lo usa el `operador` sobre una cuenta `cliente`: nombre, apellidos y correo. |
| [crear HU] Estado | `POST /v1/usuarios/{id}/estado` pone `ACTIVO` o `INACTIVO`. Solo `operador` y solo si el rol es `cliente`. Al pasar a `INACTIVO` publica el hecho para que `notificaciones` desactive los dispositivos de esa cuenta. |
| [crear HU] Alta | El alta del CMS reutiliza `POST /v1/usuarios`. La cuenta nace `ACTIVO` con `rol = cliente`. |

### `bff-web`

| Historia | Comportamiento |
| --- | --- |
| [crear HU] Clientes de verdad | `/v1/operador/clientes` lista, crea, edita y cambia estado contra `ms-identidad`. Desaparece la constante `CLIENTES` de `asesor.py`. |
| [crear HU] Push del operador | `/v1/operador/notificaciones` expone audiencia, envío e historial, y reenvía el Bearer a `notificaciones`. |

### CMS

| Historia | Comportamiento |
| --- | --- |
| [crear HU] Clientes | La tabla lee el núcleo. Busca por nombre, correo o documento y filtra por estado. Una columna **Push** dice si la cuenta tiene un dispositivo activo. El operador crea, edita y desactiva o reactiva. El asesor ve la tabla y conserva **Cotizar**. |
| [crear HU] Notificaciones | Sección nueva, solo operador. Formulario con título, mensaje, audiencia (todos o clientes elegidos) y póliza opcional. Muestra una vista previa, respeta el tope de caracteres y, al enviar, el resultado: enviadas, fallidas y sin dispositivo. Debajo, el historial. |
| [crear HU] Dos roles en Clientes | `REQUIRED_ROLE` de `clientes` acepta `asesor` y `operador`. El alta, la edición y el cambio de estado solo se pintan para el operador. |

## Contratos

Prefijo de `bff-web`: `/v1`. `bff-movil` publica el registro del FID en `/v1/cliente/avisos/token` y en la ruta sin versión que ya existe. El Bearer se reenvía. `X-Correlation-Id` se propaga.

### Mensaje que entrega FCM

El adaptador envía un mensaje `data` dirigido al FID (`message.fid`). La app arma la notificación de sistema con `titulo` y `cuerpo`; no depende de un bloque `notification` de FCM, para que el toque llegue también con la app en primer plano.

| Campo | Obligatorio | Uso |
| --- | --- | --- |
| `notificacionId` | sí | Id de la fila en `notificaciones.notificacion` |
| `tipo` | sí | `poliza_emitida`, `poliza_renovada`, `poliza_modificada`, `poliza_cancelada` o `mensaje_operador` |
| `titulo` | sí | Texto corto de la bandeja. Máximo 80 caracteres |
| `cuerpo` | sí | Texto que explica el cambio o el recado. Máximo 240 caracteres |
| `destino` | sí | `poliza-detalle` o `inicio` |
| `poliza` | no | Número de negocio (`POL-…`). Obligatorio si `destino` es `poliza-detalle` |

Ejemplo de una póliza renovada:

```json
{
  "notificacionId": "6f1c0a2e-1b4d-4e3a-9c77-0a1b2c3d4e5f",
  "tipo": "poliza_renovada",
  "titulo": "Tu póliza fue renovada",
  "cuerpo": "La póliza POL-2026-00000002 ahora vence el 2027-03-12.",
  "destino": "poliza-detalle",
  "poliza": "POL-2026-00000002"
}
```

### Dispositivos

| Método y ruta | Rol | Cuerpo |
| --- | --- | --- |
| `POST /v1/cliente/avisos/token` | `cliente` | `{token, plataforma}`. `token` lleva el Firebase Installation ID y `plataforma` es `android`. 201 la primera vez, 200 si el par usuario y FID ya existía |
| `DELETE /v1/cliente/avisos/token` | `cliente` | `{token}` con el mismo FID. Deja el dispositivo inactivo. Lo llama el cierre de sesión |

`bff-movil` sigue reenviando el alta a `POST /v1/notificaciones/dispositivos`. El usuario sale del JWT, no del cuerpo.

### Difusión

| Método y ruta | Rol | Cuerpo |
| --- | --- | --- |
| `GET /v1/operador/notificaciones/audiencia` | `operador` | `{usuarios: [{usuarioId, nombre, apellidos, dispositivosActivos}]}` |
| `POST /v1/operador/notificaciones/difusiones` | `operador` | `{titulo, cuerpo, audiencia: {tipo: "todos"} \| {tipo: "usuarios", usuarioIds: []}, poliza?: string}` |
| `GET /v1/operador/notificaciones/difusiones` | `operador` | Historial: `{items: [{difusionId, titulo, cuerpo, poliza, creadaEn, enviadas, fallidas, sinDispositivo}]}` |

La respuesta del envío es `{difusionId, enviadas, fallidas, sinDispositivo}`. Un usuario sin dispositivo activo cuenta en `sinDispositivo` y no genera fila `pendiente`. La idempotencia de un evento de dominio no cambia: sigue el único `(evento_origen_id, canal)`.

`bff-web` traduce esas tres rutas a `GET /v1/notificaciones/audiencia`, `POST /v1/notificaciones/difusiones` y `GET /v1/notificaciones/difusiones`.

### Clientes

| Método y ruta | Rol | Cuerpo |
| --- | --- | --- |
| `GET /v1/operador/clientes` | `operador`, `asesor` | Query `q`, `estado`, `pagina`. `{clientes: [{usuarioId, nombre, apellidos, email, documento, estado, dispositivosActivos}], pagina, hayMas}` |
| `POST /v1/operador/clientes` | `operador` | Alta: documento, correo, contraseña inicial, nombre y apellidos. Respuesta 201 con el usuario, sin el hash |
| `PATCH /v1/operador/clientes/{usuarioId}` | `operador` | `{nombre, apellidos, email}` |
| `POST /v1/operador/clientes/{usuarioId}/estado` | `operador` | `{estado: "ACTIVO" \| "INACTIVO"}` |

`bff-web` llama a `ms-identidad`:

| Método y ruta | Rol | Notas |
| --- | --- | --- |
| `GET /v1/usuarios` | `operador`, `asesor` | `rol=cliente` fijo en esta historia. `q`, `estado`, `pagina` |
| `POST /v1/usuarios` | `operador` vía BFF | El alta pública de la app no cambia de contrato |
| `PATCH /v1/usuarios/{id}` | `operador` | Solo si la cuenta es `cliente`. 404 en cualquier otro rol |
| `POST /v1/usuarios/{id}/estado` | `operador` | `ACTIVO` o `INACTIVO`. Al inactivar, `notificaciones` apaga los dispositivos de ese `usuario_id` |

| Código | HTTP | Cuándo |
| --- | --- | --- |
| `NoEncontrado` | 404 | Usuario inexistente, rol distinto de `cliente`, o póliza que no es del destinatario cuando el toque pide el detalle |
| `Conflicto` | 409 | Correo o documento ya registrados en el alta o en el cambio de correo |
| `ReglaDeNegocioViolada` | 422 | Título o cuerpo vacíos o sobre el tope, audiencia vacía, o `poliza` con un número que `ms-polizas` no reconoce |
| `ServicioExternoNoDisponible` | 503 | FCM no responde. La fila queda `fallida` y la difusión la cuenta en `fallidas` |

`401` y `403` se reenvían. Un `asesor` que llama a crear, editar, cambiar estado o difundir recibe 403.

## Brechas y comportamiento objetivo (MVP)

| Id | Hoy | Objetivo |
| --- | --- | --- |
| B1 | `app.state.push` es `PushStub` | Adaptador FCM HTTP v1 detrás de `EnviadorPush`, con la cuenta de servicio por ExternalSecret |
| B2 | `notificacion` no guarda el número de póliza. `destino` es `aviso-vigencia` o `poliza-detalle` sin identificador | Columna `poliza`. Los cuatro eventos de póliza usan `destino = poliza-detalle` y el número del payload |
| B3 | La app no tiene SDK de Firebase, ni permiso, ni servicio de mensajería | `firebase-messaging`, `POST_NOTIFICATIONS` al entrar, canal de notificaciones y registro del FID si el usuario acepta |
| B4 | `MainActivity` no lee una póliza del intent y el handler de push no abre el detalle | El toque con `poliza` navega a `PolizaDetalleRoute`, también con la app cerrada |
| B5 | La app llama `cliente/push` y el BFF responde 404 | El registro usa `POST /v1/cliente/avisos/token` y envía el FID. El cierre de sesión desactiva ese FID |
| B6 | **Clientes** muestra la constante `CLIENTES` y solo la abre el asesor. `ms-identidad` no lista ni cambia estado | Lista real, alta, edición y `INACTIVO` reversible, hechas por el operador. El asesor solo lee y cotiza |
| B7 | No hay pantalla para escribir un push | Sección **Notificaciones** del CMS: audiencia con dispositivo activo, envío, resultado e historial |

## Aceptación

- Con el permiso concedido, el login registra un solo dispositivo por par usuario y FID. Un segundo envío del mismo FID responde 200 y no duplica la fila.
- Con el permiso negado, el cliente entra a Inicio. Esa sesión no vuelve a mostrar el diálogo.
- `PolizaRenovada` (y cada uno de los otros tres eventos) produce un push cuyo título y cuerpo nombran el cambio, con el número de póliza en `poliza`.
- Tocar ese push con la app cerrada la abre en el detalle de esa póliza. El detalle de una póliza de otro cliente responde 404.
- Un push `mensaje_operador` sin póliza abre Inicio. Con póliza, abre el detalle.
- Una difusión a `todos` llega solo a dispositivos activos y la respuesta separa enviadas, fallidas y sin dispositivo.
- Repetir el mismo evento de dominio no crea una segunda notificación ni un segundo push.
- Un FID que FCM rechaza deja el dispositivo inactivo y no se reintenta en la misma difusión.
- Desactivar un cliente impide el login y apaga sus dispositivos. Reactivarlo permite el login; el push vuelve cuando la app registra el FID otra vez.
- El asesor ve **Clientes** y no ve alta, edición, cambio de estado ni **Notificaciones**. Esas llamadas responden 403.
- Título o cuerpo vacío, o por encima del tope, responde 422 y no llama a FCM.

## Fuera de alcance

- iOS y APNs.
- Push del navegador en el portal del cliente. La web sigue leyendo la póliza en **Pólizas**.
- Canal `email`. El valor existe en el modelo y este requerimiento no lo envía.
- Envíos programados y segmentos por ramo o producto. La audiencia es todos los dispositivos activos, o una lista explícita de usuarios.
- Notificaciones con imagen, botones o bandeja dentro de la app.
- CRUD de cuentas `asesor` y `operador`.
- Borrado físico de la cuenta o del dispositivo. Desactivar conserva la fila.
