# Requerimiento prestadores

Un prestador es un punto de la red de servicios que atiende un siniestro: taller, IPS, grúa, servicio técnico, funeraria o centro de atención. Cada prestador atiende uno o más ramos y tiene una dirección en la ciudad. El operador administra el catálogo. El cliente lo consulta en un mapa, filtrado por ramo, de dos maneras: cerca de su posición y cerca del lugar geoetiquetado del siniestro.

El enunciado nombra a peritos, talleres y prestadores como la red de evaluación y atención de siniestros, y pide en el canal móvil ubicar prestadores cercanos y solicitar asistencia en sitio ([MISW4501-202614-Proyecto.pdf](files/MISW4501-202614-Proyecto.pdf), §3.2 y §5.2). Los ramos de partida están en §2.2. Este requerimiento toma el catálogo que hoy es un stub y lo vuelve datos del núcleo, visibles en web, en Android y en el back-office.

Hoy `GET /cliente/prestadores` de `bff-movil` responde dos filas fijas, `PR-1` y `PR-2`, sin ramo ni coordenada. La pantalla Android `mapa-prestadores` es una lista. El portal no tiene mapa. [Requerimiento siniestros](Requerimiento-siniestros.md) deja ese catálogo como stub (HU-39, HU-40, HU-41). Aquí el mapa pasa a Google Maps y el catálogo queda en `ms-siniestros`.

## Decisiones

- El dueño del catálogo es `ms-siniestros`. Dos tablas nuevas: `prestador` y `prestador_ramo`. No se crea otro microservicio.
- `prestador` guarda `id` (`PRE-…`), `nombre`, `tipo`, `direccion`, `ciudad`, `barrio`, `lat`, `lng`, `telefono`, `horario`, `estado` (`activo` o `inactivo`) y la auditoría de alta y de cambio.
- `prestador_ramo` es N:M. La clave de ramo es el código con guion de `parametro_ramo` y de `bff-web/app/ramos.py`: `proteccion-dispositivo`, `soat-motocicleta`, `microseguro-de-vida`, `clima-y-vuelos`, `vida-hipotecario`, `pagos`, `viaje`, `vida-crediticia`. Un ramo desconocido responde 422 `ramo_desconocido`.
- Un prestador atiende varios ramos. Una IPS de urgencias atiende `soat-motocicleta` y `viaje`. El tipo describe el local; los ramos describen qué póliza lo cubre.
- La distancia se calcula con haversine en SQL. No hay PostGIS. El radio por defecto es 10 km y el máximo es 50 km. El resultado llega ordenado por `distanciaKm`.
- Dos modos, la misma consulta del núcleo:
  - **Cerca de mí.** El centro es la ubicación del teléfono o del navegador. Los chips de ramo filtran.
  - **Cerca del siniestro.** El centro es `geo_lat` y `geo_lng` del aviso, y el ramo queda fijo en el ramo de esa póliza. Si el aviso no tiene geoetiqueta, la pantalla pasa a cerca de mí y lo dice.
- El mapa es Google Maps: `@angular/google-maps` en el portal y `maps-compose` en Android, solo en esta pantalla. `ClaimLocationMap` sigue con osmdroid. La clave sale de `GOOGLE_MAPS_API_KEY`, restringida por referente o por paquete. Si la clave falta o el mapa no carga, la misma respuesta se muestra como lista ordenada por distancia.
- El permiso de ubicación se pide al abrir el mapa. Si la persona lo niega, un selector de ciudad (Bogotá, Medellín, Chía) centra el mapa en el casco urbano y la lista no promete "cerca de ti".
- En el portal el mapa vive anidado en Siniestros (`/siniestros/prestadores` y `/siniestros/:id/prestadores`). No es un quinto destino. Esto actualiza la nota de [Arquitectura de información](Arquitectura-de-informacion-cliente-L1.md): la web sí tiene mapa de prestadores.
- Roles del JWT: el `operador` crea, edita e inactiva. El `asesor` lee. El `cliente` solo ve filas `activo`. No hay borrado físico: un prestador citado por una asistencia conserva el rastro.
- La asistencia en sitio sigue siendo el stub `POST /v1/cliente/asistencias`. El cambio es que `prestadorId` apunta a una fila real. No hay despacho ni rastreo.

### Tipo de prestador por ramo

| Ramo | Tipos que lo atienden |
| --- | --- |
| `proteccion-dispositivo` | Servicio técnico autorizado |
| `soat-motocicleta` | Taller de motos, IPS de urgencias, grúa |
| `viaje` | IPS de urgencias, asistencia al viajero |
| `clima-y-vuelos` | Punto de asistencia en aeropuerto |
| `microseguro-de-vida`, `vida-crediticia`, `vida-hipotecario` | IPS de exámenes, funeraria |
| `pagos` | Centro de atención y orientación |

## Navegación

```mermaid
flowchart LR
  ListaSiniestros --> MapaPrestadores
  DetalleSiniestro -->|"cerca del siniestro"| MapaSiniestro
  MapaPrestadores --> FichaPrestador
  MapaSiniestro --> FichaPrestador
  FichaPrestador --> AsistenciaSitio
  BoPrestadores --> BoPrestadorForm
  BoPrestadores --> BoInactivar
```

| Canal | Pantalla | Entrada |
| --- | --- | --- |
| Android | `mapa-prestadores-google` | FAB **Prestadores** en la lista de siniestros, encima de **Reportar siniestro**. Al abrir pide la ubicación. |
| Android | `mapa-prestadores-siniestro` | Detalle del aviso, con el ramo del aviso fijo. |
| Android | `prestador-ficha` | Pin o fila. **Cómo llegar** abre Google Maps. **Pedir asistencia** abre `asistencia-sitio`. |
| Web cliente | `/siniestros/prestadores` | Botón **Prestadores** en `/siniestros`, a la izquierda de **Reportar siniestro**. |
| Web cliente | `/siniestros/:id/prestadores` | Detalle del aviso. Centro en la geoetiqueta. |
| Back-office | `/cms/prestadores` | Operador edita. Asesor lee. |

## Requisitos funcionales

[SOLV-30](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-30), [SOLV-31](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-31) y [SOLV-32](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-32) (HU-39, HU-40, HU-41) cubren el mapa, la cercanía y la asistencia en Android. Dejan de leer el stub `PR-1` / `PR-2`. El mapa web, el modo del siniestro y el alta del catálogo son historias nuevas.

### App Android

| Historia | Comportamiento |
| --- | --- |
| [SOLV-30](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-30) Mapa | Google Maps con un pin por prestador activo. El color del pin distingue el tipo y la leyenda escribe el tipo en texto. |
| [SOLV-31](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-31) Cerca de mí | El FAB **Prestadores** de la lista de siniestros abre este mapa. Pide la ubicación al abrir. Ordena por distancia dentro del radio. Los chips filtran por ramo y vuelven a pedir al núcleo cuando cambia el ramo. |
| [SOLV-31](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-31) Sin permiso | Si niega la ubicación, el selector de ciudad centra el mapa. La lista no dice "cerca de ti". |
| [crear HU] Cerca del siniestro | Desde el detalle, el mapa se centra en la geoetiqueta y el ramo queda fijo. Sin geoetiqueta, ofrece cerca de mí. |
| [SOLV-32](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-32) Asistencia | La ficha envía `prestadorId` de la fila real con la ubicación actual. La respuesta sigue siendo `asistenciaId` y `estado = registrada`. |

### Portal cliente (web)

| Historia | Comportamiento |
| --- | --- |
| [crear HU] Mapa | El botón **Prestadores** de `/siniestros` abre `/siniestros/prestadores`. Mapa, chips de ramo y lista lateral ordenada por distancia. Misma degradación a lista si el mapa no carga. |
| [crear HU] Ubicación | **Usar mi ubicación** está en el mapa, no en la lista. Si el navegador la bloquea, el selector de ciudad sigue disponible y el aviso de prestadores no se pierde. |
| [crear HU] Siniestro | `/siniestros/:id/prestadores` centra el mapa en el aviso y fija el ramo. Un aviso de otro cliente responde 404. |

### Back-office (operador, web)

| Historia | Comportamiento |
| --- | --- |
| [crear HU] Lista | `/cms/prestadores`. Filtros de ramo, ciudad y estado, conteos y un mapa pequeño de los filtrados. El asesor ve la tabla y no ve **Nuevo** ni **Inactivar**. |
| [crear HU] Alta y edición | Nombre, tipo, uno o más ramos, dirección, ciudad, barrio, teléfono, horario y un pin en el mapa. Sin ramo, el formulario no envía. |
| [crear HU] Estado | Inactivar pide confirmación y deja la fila en `inactivo`. El cliente deja de verla. Reactivar la devuelve al mapa. |

### Núcleo y BFF

| Historia | Comportamiento |
| --- | --- |
| [crear HU] Catálogo | `ms-siniestros` persiste `prestador` y `prestador_ramo`. `GET /v1/prestadores` calcula `distanciaKm` y ordena. |
| [crear HU] Cliente | `bff-web` y `bff-movil` reemplazan el stub. El cliente solo recibe `activo`. |
| [crear HU] Semilla | El CSV de este requerimiento alimenta `db/08_ms_siniestros_prestadores.sql`. Escribir ese script en el repositorio de código queda fuera de este documento. |

## Vistas

Los marcos nuevos viven en una sección **Propuesta · Prestadores** de **Screens · S7 validación**, en el archivo web y en el archivo Android. `mapa-prestadores` (la lista stub) sigue en su sitio como línea base. Las dos listas de siniestros de S7 sí cambian: cada una gana la entrada **Prestadores**, que abre el mapa cerca de mí.

Web: [Propuesta · Prestadores](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=407-485). Android: [Propuesta · Prestadores](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=365-1352).

| Web | | | |
| --- | --- | --- | --- |
| [Lista](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=407-486) | [Formulario](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=407-575) | [Inactivar](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=407-628) | [Vacía](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=407-636) |
| ![Lista de prestadores](files/figma/prestadores/bo-prestadores-lista.png) | ![Formulario de prestador](files/figma/prestadores/bo-prestador-form.png) | ![Inactivar prestador](files/figma/prestadores/bo-prestador-inactivar.png) | ![Filtro vacío](files/figma/prestadores/bo-prestadores-vacia.png) |
| [Mapa](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=407-661) | [Sin ubicación](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=407-715) | [Cerca del siniestro](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=407-755) | |
| ![Mapa de prestadores](files/figma/prestadores/prestadores-mapa.png) | ![Mapa sin ubicación](files/figma/prestadores/prestadores-mapa-sin-ubicacion.png) | ![Prestadores del siniestro](files/figma/prestadores/detalle-siniestro-prestadores.png) | |

| Android | | | |
| --- | --- | --- | --- |
| [Mapa](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=365-1353) | [Ficha](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=365-1392) | [Cerca del siniestro](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=365-1428) | [Sin ubicación](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=365-1463) |
| ![Mapa Android](files/figma/prestadores/mapa-prestadores-google.png) | ![Ficha del prestador](files/figma/prestadores/prestador-ficha.png) | ![Mapa del siniestro](files/figma/prestadores/mapa-prestadores-siniestro.png) | ![Selector de ciudad](files/figma/prestadores/mapa-prestadores-sin-ubicacion.png) |

| Lista de siniestros | |
| --- | --- |
| [Android](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=209-942) | [Web](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=174-561) |
| ![Lista de siniestros Android](files/figma/prestadores/lista-siniestros-android.png) | ![Lista de siniestros web](files/figma/prestadores/lista-siniestros-web.png) |

En Android el FAB **Prestadores** queda encima de **Reportar siniestro** y abre el mapa cerca de mí. En la web el botón **Prestadores** queda a la izquierda de **Reportar siniestro** y abre el mismo mapa. La fila **Taller Moto Chapinero** abre la ficha, **Pedir asistencia** abre [`asistencia-sitio`](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=264-982), y la hoja enlaza el modo del siniestro y el de sin ubicación. En el back-office, **Nuevo prestador** abre el formulario, **Inactivar fila seleccionada** abre el diálogo, **Guardar** y **Quitar filtros** vuelven a la lista, y **Ver cerca de un siniestro** abre el mapa del aviso.

### Back-office

#### 1. Lista (`bo-prestadores-lista`)

Título **Prestadores**. Filtros **Ramo**, **Ciudad** (Bogotá, Medellín, Chía) y **Estado**. Conteos por ciudad. Tabla: nombre, tipo, ramos, barrio, ciudad, estado. A la derecha, un mapa con los pines del filtro activo. **Nuevo prestador** abre el formulario. Cada fila abre el mismo formulario en edición. **Inactivar** abre la confirmación.

Vacía: "No hay prestadores con ese filtro." El mapa queda en Bogotá sin pines.

#### 2. Formulario (`bo-prestador-form`)

Alta y edición en el mismo marco. Campos obligatorios: nombre, tipo, al menos un ramo, dirección, ciudad, barrio, teléfono y horario. El mapa permite mover el pin; lat y lng se leen del pin. El error de ramo aparece después del primer intento de guardar: "Elige al menos un ramo." **Guardar** vuelve a la lista.

#### 3. Inactivar (`bo-prestador-inactivar`)

Diálogo: "Inactivar deja de mostrar este prestador en el mapa del cliente. Las asistencias ya pedidas conservan el nombre." **Inactivar** y **Cancelar**.

#### 4. Vacía (`bo-prestadores-vacia`)

Misma lista con el filtro en Chía y ramo Clima y vuelos, que la semilla deja en cero. Texto de vacío y botón **Quitar filtros**.

### Portal cliente

#### 5. Mapa (`prestadores-mapa`)

Título **Prestadores**. Chips de ramo; el seleccionado usa el relleno menta de S7. Mapa a la izquierda con la posición del cliente y los pines. Lista a la derecha: nombre, tipo, barrio y distancia (`A 1,2 km`). La fila abre el detalle breve: dirección, teléfono, horario y **Cómo llegar**.

#### 6. Sin ubicación (`prestadores-mapa-sin-ubicacion`)

El navegador bloqueó la ubicación. Selector **Bogotá**, **Medellín**, **Chía**. El mapa se centra en la ciudad elegida y la lista omite la distancia.

#### 7. Cerca del siniestro (`detalle-siniestro-prestadores`)

Encabezado `SIN-1988 · SOAT motocicleta`. Texto: "Prestadores cerca de donde registraste el evento." El pin del aviso se distingue de los prestadores. El ramo no se puede cambiar. Si el aviso no tiene geoetiqueta, el mismo marco ofrece **Usar mi ubicación**.

### App Android

#### 8. Mapa (`mapa-prestadores-google`)

Mapa a pantalla completa, chips de ramo bajo la barra y una hoja inferior con las tres filas más cercanas. Un pin abre la ficha. El permiso se pide en esta pantalla.

#### 9. Ficha (`prestador-ficha`)

Nombre, tipo, dirección, teléfono, horario y distancia. **Cómo llegar** abre la app de mapas del teléfono con el destino. **Pedir asistencia** abre [`asistencia-sitio`](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=264-982).

#### 10. Cerca del siniestro (`mapa-prestadores-siniestro`)

El centro es el pin del aviso. El chip del ramo queda fijo y los demás se ven deshabilitados. La hoja dice "Cerca de tu siniestro".

#### 11. Sin ubicación (`mapa-prestadores-sin-ubicacion`)

Sin permiso. Tres filas de ciudad. Al elegir una, el mapa vuelve con ese centro y sin distancias.

## Contratos

Prefijo de cliente en `bff-web`: `/v1/cliente`. `bff-movil` publica la misma ruta en `/v1` y en `/bff-movil/v1`. El operador usa `/v1/operador`. El Bearer se reenvía a `ms-siniestros`. `X-Correlation-Id`, si viene, se propaga.

`zona` del stub pasa a llamarse `barrio`. `id`, `nombre` y `distanciaKm` conservan el significado. El DTO Android `ProviderDto` cambia en esa entrega.

### Cliente (`bff-web` y `bff-movil`)

| Método y ruta | Rol | Respuesta |
| --- | --- | --- |
| `GET /v1/cliente/prestadores?lat&lng&ramo&ciudad&radioKm` | `cliente` | `{prestadores: [{id, nombre, tipo, ramos, direccion, ciudad, barrio, lat, lng, telefono, horario, distanciaKm}]}`. Solo `activo`. |
| `GET /v1/cliente/siniestros/{id}/prestadores` | `cliente` | El BFF lee geo y ramo del aviso y llama al núcleo. 404 si el aviso es de otro cliente o no existe. |

`radioKm` ausente vale 10. Por encima de 50 el BFF lo recorta a 50. Sin `lat` y `lng`, `ciudad` es obligatoria y `distanciaKm` viene `null`.

### Operador (`bff-web`)

| Método y ruta | Cuerpo | Respuesta |
| --- | --- | --- |
| `GET /v1/operador/prestadores?ramo&ciudad&estado` | — | `{conteos, prestadores[]}`. Incluye `inactivo`. El asesor puede leer. |
| `POST /v1/operador/prestadores` | Prestador sin `id`, con `ramos` (1 o más) y `lat`, `lng` | `201` y la fila con `id` `PRE-…` |
| `PATCH /v1/operador/prestadores/{id}` | Campos editables y `ramos` completo | Fila actualizada |
| `POST /v1/operador/prestadores/{id}/estado` | `{estado: activo\|inactivo}` | Fila. El asesor recibe 403. |

### Núcleo `ms-siniestros`

| Método y ruta | Rol | Notas |
| --- | --- | --- |
| `GET /v1/prestadores` | cualquier rol autenticado | Haversine, orden por distancia, `limite` de 1 a 100 |
| `POST /v1/prestadores` | operador | Exige un ramo conocido y coordenada en rango |
| `PATCH /v1/prestadores/{id}` | operador | Reemplaza el conjunto de ramos |
| `POST /v1/prestadores/{id}/estado` | operador | No borra la fila |

Errores:

| Código | HTTP | Cuándo |
| --- | --- | --- |
| `NoEncontrado` | 404 | Id inexistente, o aviso de otro cliente |
| `prestador_sin_ramo` | 422 | `ramos` vacío |
| `ramo_desconocido` | 422 | Código que no está en `parametro_ramo` |
| `coordenada_fuera_de_rango` | 422 | `lat` o `lng` fuera de rango |
| Red o 5xx del núcleo | 503 `servicio_no_disponible` | Traducción del BFF |

Ejemplo de alta:

```json
{
  "nombre": "Taller Moto Norte Usaquén",
  "tipo": "taller-motos",
  "ramos": ["soat-motocicleta"],
  "direccion": "Cll 134 #9-20",
  "ciudad": "Bogotá",
  "barrio": "Usaquén",
  "lat": 4.7104,
  "lng": -74.034,
  "telefono": "601 555 0111",
  "horario": "Lun–Sáb 7:00–19:00"
}
```

## Datos semilla

[prestadores-semilla.csv](files/prestadores-semilla.csv) trae 60 prestadores ficticios: 30 en Bogotá, 20 en Medellín y 10 en Chía. Los teléfonos usan `601 555` y `604 555`. Los nombres declaran que son de ejemplo (`Taller Moto Norte Usaquén`, `Punto El Dorado T1`).

En Chía las tres IPS de exámenes también atienden `soat-motocicleta` y `viaje`: el municipio queda cubierto con un solo tipo de local clínico. `clima-y-vuelos` solo tiene puntos en El Dorado y en Olaya Herrera, así que Chía con ese ramo es el estado vacío.

| Ramo | Bogotá | Medellín | Chía |
| --- | --- | --- | --- |
| `proteccion-dispositivo` | 4 | 3 | 3 |
| `soat-motocicleta` | 11 | 7 | 3 |
| `viaje` | 6 | 4 | 3 |
| `clima-y-vuelos` | 2 | 2 | 0 |
| `microseguro-de-vida` | 7 | 4 | 4 |
| `vida-crediticia` | 7 | 4 | 4 |
| `vida-hipotecario` | 7 | 4 | 4 |
| `pagos` | 4 | 3 | 3 |

El script previsto en el código es `apps/backend/ms-siniestros/db/08_ms_siniestros_prestadores.sql`, el siguiente número libre después de `07_pago_parametrico_comprobante.sql`. Se genera desde el CSV. Este requerimiento no lo escribe.

## Brechas y comportamiento objetivo

| Id | Hoy | Objetivo |
| --- | --- | --- |
| P1 | `GET /cliente/prestadores` devuelve `PR-1` y `PR-2` | La ruta lee `ms-siniestros` y devuelve los prestadores activos del radio |
| P2 | No hay tabla de prestador | `prestador` y `prestador_ramo` en `ms-siniestros`, con la semilla de 60 filas |
| P3 | Android muestra una lista y el permiso denegado cierra el mapa | Google Maps, y sin permiso el selector de ciudad |
| P4 | El portal no tiene mapa | `/siniestros/prestadores` y `/siniestros/:id/prestadores` |
| P5 | El back-office no administra la red | `/cms/prestadores` para el operador; el asesor solo lee |
| P6 | El ramo del aviso no filtra prestadores | El modo cerca del siniestro fija el ramo y centra la geoetiqueta |

## Modelos

### Contenedores

```mermaid
C4Container
title Contenedores del catálogo de prestadores

Person(customer, "Cliente")
Person(operator, "Operador")

Container(web, "Portal cliente", "Angular", "Mapa y lista por ramo")
Container(android, "App Android", "Compose", "Mapa, ficha y asistencia")
Container(cms, "Back-office", "Angular", "Alta, edición y estado")

Container(bffw, "bff-web", "FastAPI", "Cliente y operador")
Container(bffm, "bff-movil", "FastAPI", "Cliente móvil")
Container(sin, "ms-siniestros", "FastAPI", "Prestador, ramo y distancia")

ContainerDb(db, "Postgres ms_siniestros", "PostgreSQL", "prestador y prestador_ramo")
System_Ext(maps, "Google Maps", "Mosaico. La clave vive en el cliente")

Rel(customer, web, "Usa")
Rel(customer, android, "Usa")
Rel(operator, cms, "Usa")
Rel(web, bffw, "HTTPS")
Rel(cms, bffw, "HTTPS")
Rel(android, bffm, "HTTPS")
Rel(bffw, sin, "REST /v1/prestadores")
Rel(bffm, sin, "REST /v1/prestadores")
Rel(sin, db, "Lee y escribe")
Rel(web, maps, "Mosaico con la clave del portal")
Rel(android, maps, "Mosaico con la clave de la app")
```

### Secuencia: cerca de mí y cerca del siniestro

```mermaid
sequenceDiagram
    actor Cliente
    participant App as Web o Android
    participant BFF as bff-web o bff-movil
    participant Sin as ms-siniestros

    alt Cerca de mí
        Cliente->>App: Abre Prestadores y elige ramo
        App->>App: Pide la ubicación
        App->>BFF: GET /cliente/prestadores lat lng ramo
        BFF->>Sin: GET /prestadores estado activo
        Sin-->>App: Lista ordenada por distancia
    else Cerca del siniestro
        Cliente->>App: Abre prestadores desde el aviso
        App->>BFF: GET /cliente/siniestros/id/prestadores
        BFF->>Sin: Lee geo y ramo del aviso
        Sin-->>App: Prestadores de ese ramo cerca del aviso
    end
    App-->>Cliente: Pines y lista
```

### Dominio

```mermaid
classDiagram
class Prestador {
  id
  nombre
  tipo
  direccion
  ciudad
  barrio
  lat
  lng
  telefono
  horario
  estado
}
class PrestadorRamo {
  prestador_id
  ramo
}
class Siniestro {
  id
  ramo
  geo_lat
  geo_lng
}
class Asistencia {
  asistenciaId
  prestadorId
  estado
}
Prestador --> PrestadorRamo
Siniestro --> Prestador : cerca del aviso, mismo ramo
Asistencia --> Prestador
```

`Prestador.estado` es `activo` o `inactivo`. `Prestador.tipo` es `servicio-tecnico`, `taller-motos`, `ips-urgencias`, `grua`, `asistencia-viajero`, `punto-aeropuerto`, `ips-examenes`, `funeraria` o `centro-atencion`.

## Aceptación

- El operador crea un prestador con al menos un ramo y un pin. La fila aparece en `GET /v1/prestadores` con su `distanciaKm`.
- Guardar sin ramo responde 422 `prestador_sin_ramo` y el formulario lo explica.
- Un ramo que no está en `parametro_ramo` responde 422 `ramo_desconocido`.
- Inactivar oculta la fila al cliente y la deja visible para el operador con estado `inactivo`.
- El asesor abre `/cms/prestadores` y no ve **Nuevo** ni **Inactivar**.
- En la lista de siniestros, **Prestadores** abre el mapa cerca de mí y la pantalla pide la ubicación ahí.
- Con la ubicación concedida, el mapa del cliente muestra los prestadores activos del ramo dentro de 10 km, ordenados por distancia.
- Negar la ubicación deja el mapa usable con Bogotá, Medellín o Chía, y la lista no muestra distancia.
- Desde un aviso con geoetiqueta, el mapa se centra en ese punto y el ramo queda fijo en el del aviso.
- Un aviso sin geoetiqueta ofrece pasar a cerca de mí.
- Un aviso de otro cliente responde 404.
- `clima-y-vuelos` en Chía muestra el estado vacío.
- Si la clave de Google Maps falta, la lista ordenada sigue visible.
- **Pedir asistencia** envía el `id` `PRE-…` de la ficha y recibe `estado = registrada`.
- El cliente no ve prestadores `inactivo` ni acciones de alta.

## Fuera de alcance

- Despacho real a un prestador, cupos, agenda y rastreo del desplazamiento.
- La ruta dibujada dentro de la app. **Cómo llegar** abre Google Maps con el destino.
- Calificación del prestador y disponibilidad en vivo.
- Carga masiva por archivo en el back-office. La semilla entra por el script SQL.
- Escribir el código del núcleo, de los BFF, del portal, de Android o el script `08_ms_siniestros_prestadores.sql`.
- El borrado físico de un prestador.
