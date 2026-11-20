# Requerimiento prestadores

Un prestador es un punto de la red de servicios que atiende un siniestro: taller, IPS, grúa, servicio técnico, funeraria o centro de atención. Cada prestador atiende uno o más ramos y tiene una dirección en una ciudad de un país. El operador administra el catálogo. El cliente lo consulta en un mapa, filtrado por ramo, de dos maneras: cerca de su posición y cerca del lugar geoetiquetado del siniestro. Sobre el mapa, las ciudades principales del país elegido en el idioma de la app llevan la cámara a cada ciudad. Los prestadores cercanos se agrupan en un marcador con número, y tocar un prestador abre su ficha en una tarjeta flotante.

El enunciado nombra a peritos, talleres y prestadores como la red de evaluación y atención de siniestros, y pide en el canal móvil ubicar prestadores cercanos y solicitar asistencia en sitio ([MISW4501-202614-Proyecto.pdf](files/MISW4501-202614-Proyecto.pdf), §3.2 y §5.2). Los ramos de partida están en §2.2. Este requerimiento toma el catálogo que hoy es un stub y lo vuelve datos del núcleo, visibles en web, en Android y en el back-office.

Hoy `GET /cliente/prestadores` de `bff-movil` responde dos filas fijas, `PR-1` y `PR-2`, sin ramo ni coordenada. La pantalla Android `mapa-prestadores` es una lista. El portal no tiene mapa. [Requerimiento siniestros](Requerimiento-siniestros.md) deja ese catálogo como stub (HU-39, HU-40, HU-41). Aquí el mapa pasa a Google Maps y el catálogo queda en `ms-siniestros`.

## Decisiones

- El dueño del catálogo es `ms-siniestros`. Tres tablas nuevas: `prestador`, `prestador_ramo` y `ciudad_prestador`. No se crea otro microservicio.
- `prestador` guarda `id` (`PRE-…`), `nombre`, `tipo`, `direccion`, `ciudad`, `pais`, `barrio`, `lat`, `lng`, `telefono`, `horario`, `estado` (`activo` o `inactivo`) y la auditoría de alta y de cambio. `pais` es el código ISO de dos letras: `CO`, `MX`, `CL` o `PE`.
- `ciudad_prestador` es el catálogo de ciudades: `pais`, `nombre`, `lat`, `lng` del centro, `zoom` inicial y `orden`. La pareja `pais` y `ciudad` del prestador debe existir en esta tabla; si no, 422 `ciudad_desconocida`. El operador no crea ciudades; entran por la semilla.
- `prestador_ramo` es N:M. La clave de ramo es el código con guion de `bff-web/app/ramos.py`, que `ms-siniestros` valida contra su propia lista `RAMOS_PRESTADOR` (no lee `parametro_ramo`): `proteccion-dispositivo`, `soat-motocicleta`, `microseguro-de-vida`, `clima-y-vuelos`, `vida-hipotecario`, `pagos`, `viaje`, `vida-crediticia`. Un ramo desconocido responde 422 `ramo_desconocido`.
- Un prestador atiende varios ramos. Una IPS de urgencias atiende `soat-motocicleta` y `viaje`. El tipo describe el local; los ramos describen qué póliza lo cubre.
- La distancia se calcula con haversine en SQL. No hay PostGIS. El radio por defecto es 10 km y el máximo es 50 km. El resultado llega ordenado por `distanciaKm`.
- Dos modos, la misma consulta del núcleo:
  - **Cerca de mí.** El centro es la ubicación del teléfono o del navegador. Los chips de ramo filtran.
  - **Cerca del siniestro.** El centro es `geo_lat` y `geo_lng` del aviso, y el ramo queda fijo en el ramo de esa póliza. Si el aviso no tiene geoetiqueta, la pantalla pasa a cerca de mí y lo dice.
- El mapa es Google Maps: `@angular/google-maps` en el portal y `maps-compose` en Android, solo en esta pantalla. `ClaimLocationMap` sigue con osmdroid. La clave sale de `GOOGLE_MAPS_API_KEY`, restringida por referente o por paquete. Si la clave falta o el mapa no carga, la misma respuesta se muestra como lista ordenada por distancia.
- El permiso de ubicación se pide al abrir el mapa. Si la persona lo niega, la cámara va a la primera ciudad del país y la lista no promete "cerca de ti".
- El agrupamiento usa las librerías oficiales: `MapMarkerClusterer` de `@angular/google-maps` con `@googlemaps/markerclusterer` en el portal, y `Clustering` de `maps-compose-utils` en Android. Las dos son dependencias nuevas. Las reglas están en [Comportamiento del mapa](#comportamiento-del-mapa).

### Ciudades por país

El país sale del idioma elegido en la app: `es-CO`, `es-MX`, `es-CL` o `es-PE`. En el portal es `LocaleService.locale()`; en Android es `Region`. Cambiar el idioma cambia la lista de ciudades la próxima vez que se abre el mapa.

Sobre el mapa hay una fila de chips con las ciudades principales del país. Solo aparece una ciudad si tiene al menos un prestador `activo`. El orden lo da `ciudad_prestador.orden`.

| Idioma | País | Ciudades, en orden | Centro y zoom de la primera |
| --- | --- | --- | --- |
| `es-CO` | `CO` | Bogotá, Medellín, Chía | 4.6097, -74.0817, zoom 12 |
| `es-MX` | `MX` | Ciudad de México, Guadalajara, Monterrey | 19.4326, -99.1332, zoom 11 |
| `es-CL` | `CL` | Santiago, Valparaíso, Concepción | -33.4489, -70.6693, zoom 11 |
| `es-PE` | `PE` | Lima, Arequipa, Trujillo | -12.0464, -77.0428, zoom 11 |

Las demás ciudades usan zoom 13: Medellín (6.2442, -75.5812), Chía (4.8619, -74.0597), Guadalajara (20.6597, -103.3496), Monterrey (25.6866, -100.3161), Valparaíso (-33.0472, -71.6127), Concepción (-36.8270, -73.0503), Arequipa (-16.4090, -71.5375) y Trujillo (-8.1116, -79.0288).

- **Elegir una ciudad** mueve la cámara a su centro con su zoom, con animación, y carga los prestadores del área visible. El chip queda marcado. El ramo elegido se mantiene.
- **Con ubicación concedida**, la cámara arranca en la persona con zoom 14 y ningún chip queda marcado. La persona puede saltar a una ciudad y volver con **Mi ubicación**. La distancia se sigue midiendo desde su posición, aunque mire otra ciudad.
- **Sin ubicación**, arranca en la primera ciudad del país, con su chip marcado, y la lista no muestra distancia.
- **Al mover la cámara a mano** el chip se desmarca, porque el mapa ya no está en el centro de esa ciudad.
- **Cerca del siniestro** no muestra chips de ciudad. El centro es la geoetiqueta del aviso.
- Si el país no tiene prestadores activos, la fila de chips no aparece y el mapa dice "Aún no hay prestadores en {país}."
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

## Comportamiento del mapa

Estas reglas valen igual en el portal y en Android, en los dos modos. El back-office usa un mapa pequeño sin agrupamiento ni tarjeta.

### Navegación del mapa

- Se arrastra para desplazarse en cualquier dirección. En Android con un dedo; en el portal con el mouse o con el touchpad.
- Se acerca y se aleja con pellizco, doble toque, la rueda del mouse y los botones **+** y **−**. En el portal la rueda hace zoom sin pedir Ctrl (`gestureHandling: 'greedy'`), porque el mapa ocupa su columna y no compite con el scroll de la página. La lista lateral sí hace scroll propio.
- Zoom mínimo 5, para ver el país entero. Zoom máximo 18.
- Sin rotación ni inclinación. El norte queda arriba.
- **Mi ubicación** aparece solo con permiso y lleva la cámara a la persona con zoom 14.
- En el portal las flechas del teclado desplazan y **+** y **−** acercan cuando el mapa tiene el foco. Esto ya lo trae Google Maps.

### Carga por área visible

La app no pide un radio fijo mientras la persona navega. Cuando la cámara se detiene (300 ms sin movimiento), pide los prestadores del rectángulo visible con el ramo elegido. Si la persona tiene ubicación, o si el modo es cerca del siniestro, manda también ese origen para que vuelva `distanciaKm`. Los resultados ya cargados se mantienen mientras llega la respuesta, así que el mapa no parpadea.

El núcleo devuelve como máximo 500 prestadores por área. Si hay más, responde `truncado: true` y el mapa dice "Acerca el mapa para ver todos los prestadores." Con la semilla esto no ocurre.

### Agrupamiento

- Los prestadores que quedan a menos de 60 px en pantalla se agrupan en un marcador redondo, teal, con el número de prestadores dentro. El tamaño crece con el número: hasta 9, de 10 a 49 y 50 o más.
- El agrupamiento funciona hasta el zoom 13. Desde el zoom 14 cada prestador es un marcador propio. En el zoom 14, 60 px equivalen a unos 570 m en Bogotá y a unos 480 m en Santiago, siempre menos de 1 km. Así, al acercarse, dos prestadores a menos de 1 km dejan de compartir marcador y se ven por separado.
- Tocar un grupo acerca la cámara hasta que sus prestadores caben en pantalla. No abre la tarjeta.
- Si dos prestadores tienen la misma coordenada (a menos de 10 m), siguen agrupados en cualquier zoom. En ese caso tocar el grupo abre la tarjeta con una fila por prestador. La semilla no trae ese caso.
- El marcador individual lleva el color del tipo. El de la persona y el del aviso no se agrupan nunca.
- Cambiar el ramo vuelve a agrupar con los nuevos resultados sin mover la cámara.
- Lectores de pantalla: el grupo se anuncia como "12 prestadores, toca para acercar"; el marcador, con el nombre y el tipo.

Con la semilla, en Bogotá a zoom 12 Chapinero se ve como un solo grupo: Servicio Técnico Chapinero, Taller Moto Chapinero, IPS Urgencias Chapinero, Funeraria Chapinero y Centro de Atención Chapinero quedan a menos de 2 km entre sí. En Chía, Servicio Técnico Sabana Centro, IPS Exámenes Centro y Centro de Atención Centro quedan a menos de 500 m: forman un grupo hasta el zoom 13 y se separan en el 14.

### Tarjeta flotante

- Tocar un marcador individual abre una tarjeta flotante en la parte inferior del mapa, con 16 px de margen y esquinas redondeadas. No tapa los chips ni los botones de zoom. En Android queda encima de la barra inferior y reemplaza la hoja "Más cercanos" mientras está abierta. En el portal queda sobre la columna del mapa, no sobre la lista.
- El marcador elegido crece y se dibuja encima de los demás. La cámara se desplaza solo si el marcador quedaría tapado por la tarjeta.
- Contenido: nombre, tipo, dirección y barrio, distancia si hay origen (`A 1,2 km`), teléfono, horario y ramos atendidos.
- Acciones en Android: **Cómo llegar** (abre la app de mapas con el destino), **Llamar** y **Pedir asistencia** (abre `asistencia-sitio`). Tocar el nombre abre `prestador-ficha`. Acciones en el portal: **Cómo llegar** y el teléfono como enlace `tel:`.
- Tocar otro marcador cambia el contenido sin cerrar la tarjeta. Se cierra con la **X**, tocando el mapa fuera de un marcador, con Escape en el portal o con Atrás en Android.
- Desplazar o acercar el mapa no cierra la tarjeta. Si un cambio de ramo deja fuera al prestador elegido, la tarjeta se cierra.
- En el portal, elegir una fila de la lista lateral centra el marcador, lo saca del grupo si hace falta (acerca la cámara al zoom 14) y abre la misma tarjeta. Al abrirse, el foco pasa a la tarjeta y al cerrarse vuelve al marcador o a la fila.

## Navegación

```mermaid
flowchart LR
  ListaSiniestros --> MapaPrestadores
  DetalleSiniestro -->|"cerca del siniestro"| MapaSiniestro
  MapaPrestadores -->|"chip de ciudad"| MapaPrestadores
  MapaPrestadores -->|"marcador"| TarjetaFlotante
  MapaSiniestro -->|"marcador"| TarjetaFlotante
  TarjetaFlotante -->|"nombre, Android"| FichaPrestador
  TarjetaFlotante -->|"Pedir asistencia"| AsistenciaSitio
  FichaPrestador --> AsistenciaSitio
  BoPrestadores --> BoPrestadorForm
  BoPrestadores --> BoInactivar
```

| Canal | Pantalla | Entrada |
| --- | --- | --- |
| Android | `mapa-prestadores-google` | FAB **Prestadores** en la lista de siniestros, encima de **Reportar siniestro**. Al abrir pide la ubicación. |
| Android | `mapa-prestadores-siniestro` | Detalle del aviso, con el ramo del aviso fijo. |
| Android | Tarjeta flotante | Toque en un marcador individual. **Pedir asistencia** abre `asistencia-sitio`. |
| Android | `prestador-ficha` | Nombre en la tarjeta o fila de la hoja. **Cómo llegar** abre Google Maps. **Pedir asistencia** abre `asistencia-sitio`. |
| Web cliente | `/siniestros/prestadores` | Botón **Prestadores** en `/siniestros`, a la izquierda de **Reportar siniestro**. |
| Web cliente | `/siniestros/:id/prestadores` | Detalle del aviso. Centro en la geoetiqueta. |
| Back-office | `/cms/prestadores` | Operador edita. Asesor lee. |

## Requisitos funcionales

[SOLV-132](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-132), [SOLV-133](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-133) y [SOLV-134](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-134) (HU-39, HU-40, HU-41) cubren el mapa, la cercanía y la asistencia en Android. Dejan de leer el stub `PR-1` / `PR-2`. El mapa web, el modo del siniestro y el alta del catálogo son historias nuevas.

### App Android

| Historia | Comportamiento |
| --- | --- |
| [SOLV-132](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-132) Mapa | Google Maps navegable: arrastre, pellizco, doble toque y botones de zoom, entre el zoom 5 y el 18. El color del marcador distingue el tipo y la leyenda escribe el tipo en texto. |
| [SOLV-132](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-132) Agrupamiento | Hasta el zoom 13, los prestadores cercanos se ven como un marcador con número. Desde el zoom 14 cada uno es un marcador propio. Tocar un grupo acerca la cámara. |
| [SOLV-132](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-132) Tarjeta | Tocar un marcador abre la tarjeta flotante sobre la barra inferior, con **Cómo llegar**, **Llamar** y **Pedir asistencia**. Hoy el toque abre la ficha directamente; pasa a abrir la tarjeta. |
| [SOLV-133](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-133) Ciudades | Chips con las ciudades del país de `Region`. Elegir una mueve la cámara a su centro. |
| [SOLV-133](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-133) Cerca de mí | El FAB **Prestadores** de la lista de siniestros abre este mapa. Pide la ubicación al abrir y arranca en la persona. Al detenerse la cámara, carga el área visible. Los chips de ramo filtran y vuelven a pedir al núcleo. |
| [SOLV-133](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-133) Sin permiso | Si niega la ubicación, la cámara arranca en la primera ciudad del país, con su chip marcado. La lista no dice "cerca de ti". |
| [crear HU] Cerca del siniestro | Desde el detalle, el mapa se centra en la geoetiqueta y el ramo queda fijo. Sin geoetiqueta, ofrece cerca de mí. |
| [SOLV-134](https://uniandes-team-proyecto.atlassian.net/browse/SOLV-134) Asistencia | La ficha envía `prestadorId` de la fila real con la ubicación actual. La respuesta sigue siendo `asistenciaId` y `estado = registrada`. |

### Portal cliente (web)

| Historia | Comportamiento |
| --- | --- |
| [crear HU] Mapa | El botón **Prestadores** de `/siniestros` abre `/siniestros/prestadores`. Mapa, chips de ciudad, chips de ramo y lista lateral con los prestadores del área visible. Misma degradación a lista si el mapa no carga. |
| [crear HU] Navegación | Arrastre con mouse o touchpad, rueda sin Ctrl, botones **+** y **−** y teclado. Zoom de 5 a 18. La lista lateral se actualiza cuando la cámara se detiene. |
| [crear HU] Ciudades | Chips con las ciudades del país de `LocaleService.locale()`. Elegir una mueve la cámara a su centro. |
| [crear HU] Agrupamiento y tarjeta | Las mismas reglas que Android. La fila de la lista también abre la tarjeta y saca el marcador del grupo. |
| [crear HU] Ubicación | **Usar mi ubicación** está en el mapa, no en la lista. Si el navegador la bloquea, los chips de ciudad siguen disponibles y el aviso de prestadores no se pierde. |
| [crear HU] Siniestro | `/siniestros/:id/prestadores` centra el mapa en el aviso y fija el ramo. Un aviso de otro cliente responde 404. |

### Back-office (operador, web)

| Historia | Comportamiento |
| --- | --- |
| [crear HU] Lista | `/cms/prestadores`. Filtros de ramo, país, ciudad y estado, conteos y un mapa pequeño de los filtrados. Las ciudades del filtro dependen del país. El asesor ve la tabla y no ve **Nuevo** ni **Inactivar**. |
| [crear HU] Alta y edición | Nombre, tipo, uno o más ramos, dirección, país, ciudad del catálogo de ese país, barrio, teléfono, horario y un pin en el mapa. Elegir la ciudad centra el mapa del formulario. Sin ramo, el formulario no envía. |
| [crear HU] Estado | Inactivar pide confirmación y deja la fila en `inactivo`. El cliente deja de verla. Reactivar la devuelve al mapa. |

### Núcleo y BFF

| Historia | Comportamiento |
| --- | --- |
| [crear HU] Catálogo | `ms-siniestros` persiste `prestador`, `prestador_ramo` y `ciudad_prestador`. `GET /v1/prestadores` filtra por radio o por área visible, calcula `distanciaKm` y ordena. |
| [crear HU] Ciudades | `GET /v1/prestadores/ciudades?pais` devuelve las ciudades del país con prestadores activos. Reemplaza las listas fijas de Bogotá, Medellín y Chía del código. |
| [crear HU] Cliente | `bff-web` y `bff-movil` reemplazan el stub. El cliente solo recibe `activo`. |
| [crear HU] Semilla | El CSV de este requerimiento alimenta `apps/backend/ms-siniestros/db/08_ms_siniestros_prestadores.sql` (las 60 filas de Colombia) y `db/09_ms_siniestros_prestadores_paises.sql` (catálogo de ciudades, `pais` y las 39 filas de México, Chile y Perú). |

## Vistas

Los marcos nuevos viven en una sección **Propuesta · Prestadores** de **Screens · S7 validación**, en el archivo web y en el archivo Android. `mapa-prestadores` (la lista stub) sigue en su sitio como línea base. Las dos listas de siniestros de S7 sí cambian: cada una gana la entrada **Prestadores**, que abre el mapa cerca de mí.

Los marcos de mapa siguen [Comportamiento del mapa](#comportamiento-del-mapa): chips de ciudad del país, grupos con número, botones de zoom y **Mi ubicación**, y tarjeta flotante. Cada sección tiene al pie los componentes locales `prestadores/grupo`, `prestadores/chip`, `prestadores/zoom`, `prestadores/mi-ubicacion` y `prestadores/tarjeta-flotante`. Los marcos nuevos son **México** en la web y **Tarjeta** en Android.

Web: [Propuesta · Prestadores](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=407-485). Android: [Propuesta · Prestadores](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=365-1352).

| Web | | | |
| --- | --- | --- | --- |
| [Lista](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=407-486) | [Formulario](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=407-575) | [Inactivar](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=407-628) | [Vacía](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=407-636) |
| ![Lista de prestadores](files/figma/prestadores/bo-prestadores-lista.png) | ![Formulario de prestador](files/figma/prestadores/bo-prestador-form.png) | ![Inactivar prestador](files/figma/prestadores/bo-prestador-inactivar.png) | ![Filtro vacío](files/figma/prestadores/bo-prestadores-vacia.png) |
| [Mapa](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=407-661) | [Sin ubicación](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=407-715) | [Cerca del siniestro](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=407-755) | [México](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=416-550) |
| ![Mapa de prestadores](files/figma/prestadores/prestadores-mapa.png) | ![Mapa sin ubicación](files/figma/prestadores/prestadores-mapa-sin-ubicacion.png) | ![Prestadores del siniestro](files/figma/prestadores/detalle-siniestro-prestadores.png) | ![Mapa con idioma es-MX](files/figma/prestadores/prestadores-mapa-mx.png) |

| Android | | | | |
| --- | --- | --- | --- | --- |
| [Mapa](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=365-1353) | [Tarjeta](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=380-1371) | [Ficha](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=365-1392) | [Cerca del siniestro](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=365-1428) | [Sin ubicación](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=365-1463) |
| ![Mapa Android](files/figma/prestadores/mapa-prestadores-google.png) | ![Tarjeta flotante](files/figma/prestadores/mapa-prestadores-tarjeta.png) | ![Ficha del prestador](files/figma/prestadores/prestador-ficha.png) | ![Mapa del siniestro](files/figma/prestadores/mapa-prestadores-siniestro.png) | ![Mapa sin ubicación](files/figma/prestadores/mapa-prestadores-sin-ubicacion.png) |

| Lista de siniestros | |
| --- | --- |
| [Android](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=209-942) | [Web](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=174-561) |
| ![Lista de siniestros Android](files/figma/prestadores/lista-siniestros-android.png) | ![Lista de siniestros web](files/figma/prestadores/lista-siniestros-web.png) |

En Android el FAB **Prestadores** queda encima de **Reportar siniestro** y abre el mapa cerca de mí. En la web el botón **Prestadores** queda a la izquierda de **Reportar siniestro** y abre el mismo mapa. En el mapa Android, el grupo de Chapinero abre el marco **Tarjeta**; ahí el nombre de la tarjeta abre la ficha y **Pedir asistencia** abre `asistencia-sitio`. La fila **Taller Moto Chapinero** de la hoja abre la ficha, **Pedir asistencia** abre [`asistencia-sitio`](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=264-982), y la hoja enlaza el modo del siniestro y el de sin ubicación. En el back-office, **Nuevo prestador** abre el formulario, **Inactivar fila seleccionada** abre el diálogo, **Guardar** y **Quitar filtros** vuelven a la lista, y **Ver cerca de un siniestro** abre el mapa del aviso.

### Back-office

#### 1. Lista (`bo-prestadores-lista`)

Título **Prestadores**. Filtros **Ramo**, **País**, **Ciudad** (las del catálogo del país) y **Estado**. Conteos por ciudad del país filtrado. Tabla: nombre, tipo, ramos, barrio, ciudad, estado. A la derecha, un mapa con los pines del filtro activo. **Nuevo prestador** abre el formulario. Cada fila abre el mismo formulario en edición. **Inactivar** abre la confirmación.

Vacía: "No hay prestadores con ese filtro." El mapa queda en la ciudad filtrada, o en la primera del país, sin pines.

#### 2. Formulario (`bo-prestador-form`)

Alta y edición en el mismo marco. Campos obligatorios: nombre, tipo, al menos un ramo, dirección, país, ciudad, barrio, teléfono y horario. Elegir la ciudad centra el mapa del formulario. El mapa permite mover el pin; lat y lng se leen del pin. El error de ramo aparece después del primer intento de guardar: "Elige al menos un ramo." **Guardar** vuelve a la lista.

#### 3. Inactivar (`bo-prestador-inactivar`)

Diálogo: "Inactivar deja de mostrar este prestador en el mapa del cliente. Las asistencias ya pedidas conservan el nombre." **Inactivar** y **Cancelar**.

#### 4. Vacía (`bo-prestadores-vacia`)

Misma lista con el filtro en Chía y ramo Clima y vuelos, que la semilla deja en cero. Texto de vacío y botón **Quitar filtros**.

### Portal cliente

#### 5. Mapa (`prestadores-mapa`)

Título **Prestadores**. Una fila de chips de ciudad del país del idioma y, debajo, los chips de ramo; el seleccionado usa el relleno menta de S7. Mapa a la izquierda con la posición del cliente, grupos con número y marcadores individuales. Botones **+**, **−** y **Mi ubicación** en la esquina del mapa. Lista a la derecha con los prestadores del área visible: nombre, tipo, barrio y distancia (`A 1,2 km`). Un marcador o una fila abre la tarjeta flotante sobre el mapa: dirección, teléfono, horario, ramos y **Cómo llegar**.

#### 6. Sin ubicación (`prestadores-mapa-sin-ubicacion`)

El navegador bloqueó la ubicación. La cámara arranca en la primera ciudad del país, con su chip marcado. Con `es-CO` es Bogotá; con `es-MX`, Ciudad de México. Elegir otro chip mueve la cámara. La lista omite la distancia.

#### 6b. México (`prestadores-mapa-mx`)

El mismo mapa sin ubicación con el idioma `es-MX`. Los chips de ciudad son **Ciudad de México**, **Guadalajara** y **Monterrey**, y el primero queda marcado. Los marcadores son los cinco prestadores de la semilla en la capital. **IPS Urgencias Roma Norte** está seleccionado con su tarjeta flotante, sin distancia porque no hay ubicación.

#### 7. Cerca del siniestro (`detalle-siniestro-prestadores`)

Encabezado `SIN-1988 · SOAT motocicleta`. Texto: "Prestadores cerca de donde registraste el evento." El pin del aviso se distingue de los prestadores y nunca se agrupa. El ramo no se puede cambiar y no hay chips de ciudad. El mapa se navega igual y la distancia se mide desde el aviso. Si el aviso no tiene geoetiqueta, el mismo marco ofrece **Usar mi ubicación**.

### App Android

#### 8. Mapa (`mapa-prestadores-google`)

Mapa a pantalla completa. Bajo la barra, una fila de chips de ciudad del país de `Region` y una de chips de ramo, las dos con scroll horizontal. Botones de zoom y **Mi ubicación** a la derecha. Grupos con número hasta el zoom 13 y marcadores individuales desde el 14. Una hoja inferior con las filas más cercanas. Tocar un marcador abre la tarjeta flotante, que reemplaza la hoja mientras está abierta; tocar el nombre en la tarjeta abre la ficha. El permiso se pide en esta pantalla.

#### 8b. Tarjeta (`mapa-prestadores-tarjeta`)

El mismo mapa a zoom 14, después de tocar el grupo de Chapinero: el grupo se separó en **Taller Moto Chapinero** e **IPS Chapinero**. El marcador del taller está seleccionado y la tarjeta flotante queda sobre la barra inferior, sin la hoja. Los botones de zoom y **Mi ubicación** suben para no quedar tapados. La tarjeta trae **Cómo llegar**, **Pedir asistencia** y el botón de llamada.

#### 9. Ficha (`prestador-ficha`)

Nombre, tipo, dirección, teléfono, horario y distancia. **Cómo llegar** abre la app de mapas del teléfono con el destino. **Pedir asistencia** abre [`asistencia-sitio`](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=264-982).

#### 10. Cerca del siniestro (`mapa-prestadores-siniestro`)

El centro es el pin del aviso. El chip del ramo queda fijo y los demás se ven deshabilitados. No hay chips de ciudad. El rótulo dice "Cerca de tu siniestro · SIN-1988". El marco muestra el zoom 14 con **Taller Moto Kennedy** seleccionado y su tarjeta: "A 0,8 km del evento". Agrupamiento y tarjeta como en el mapa general.

#### 11. Sin ubicación (`mapa-prestadores-sin-ubicacion`)

Sin permiso. El mapa arranca en la primera ciudad del país con su chip marcado, y los demás chips llevan a las otras ciudades. La hoja omite la distancia, dice "Prestadores en {ciudad}" y ofrece **Activar ubicación**. No hay botón **Mi ubicación**.

## Contratos

Prefijo de cliente en `bff-web`: `/v1/cliente`. `bff-movil` publica la misma ruta en `/v1` y en `/bff-movil/v1`. El operador usa `/v1/operador`. El Bearer se reenvía a `ms-siniestros`. `X-Correlation-Id`, si viene, se propaga.

`zona` del stub pasa a llamarse `barrio`. `id`, `nombre` y `distanciaKm` conservan el significado. El DTO Android `ProviderDto` cambia en esa entrega.

### Cliente (`bff-web` y `bff-movil`)

| Método y ruta | Rol | Respuesta |
| --- | --- | --- |
| `GET /v1/cliente/prestadores/ciudades?pais` | `cliente` | `{pais, ciudades: [{nombre, lat, lng, zoom, prestadores}]}`. Solo ciudades con prestadores `activo`, en el orden del catálogo. |
| `GET /v1/cliente/prestadores?lat&lng&ramo&pais&ciudad&radioKm` | `cliente` | `{prestadores: [{id, nombre, tipo, ramos, direccion, ciudad, pais, barrio, lat, lng, telefono, horario, distanciaKm}], truncado}`. Solo `activo`. |
| `GET /v1/cliente/prestadores?norte&sur&este&oeste&ramo&lat&lng` | `cliente` | La misma respuesta, para el área visible del mapa. `lat` y `lng` son opcionales y solo sirven para `distanciaKm`. |
| `GET /v1/cliente/siniestros/{id}/prestadores?norte&sur&este&oeste` | `cliente` | El BFF reenvía a `GET /v1/siniestros/{id}/prestadores` del núcleo, que lee geo y ramo del aviso. Sin rectángulo usa 10 km alrededor del aviso. 404 si el aviso es de otro cliente o no existe. |

`radioKm` ausente vale 10. Por encima de 50 el BFF lo recorta a 50. Sin `lat` y `lng` ni rectángulo, `ciudad` es obligatoria y `distanciaKm` viene `null`; si falta `pais` vale `CO`, así las llamadas de antes siguen funcionando.

El rectángulo usa grados. Con rectángulo se ignoran `radioKm` y `ciudad`, y el orden es por distancia si hay origen y por nombre si no. Un rectángulo que cruza el antimeridiano (`oeste > este`) responde 422 `area_invalida`; ninguna ciudad del catálogo lo necesita. El tope es 500 filas; si hay más, `truncado` vale `true`.

`pais` sale del idioma: `es-CO` manda `CO`. El BFF no deduce el país del token.

### Operador (`bff-web`)

| Método y ruta | Cuerpo | Respuesta |
| --- | --- | --- |
| `GET /v1/operador/prestadores?ramo&pais&ciudad&estado` | — | `{conteos, prestadores[]}`. Incluye `inactivo`. El asesor puede leer. |
| `GET /v1/operador/prestadores/ciudades?pais` | — | Todas las ciudades del catálogo del país, tengan o no prestadores. Alimenta los filtros y el formulario. |
| `POST /v1/operador/prestadores` | Prestador sin `id`, con `ramos` (1 o más) y `lat`, `lng` | `201` y la fila con `id` `PRE-…` |
| `PATCH /v1/operador/prestadores/{id}` | Campos editables y `ramos` completo | Fila actualizada |
| `POST /v1/operador/prestadores/{id}/estado` | `{estado: activo\|inactivo}` | Fila. El asesor recibe 403. |

### Núcleo `ms-siniestros`

| Método y ruta | Rol | Notas |
| --- | --- | --- |
| `GET /v1/prestadores` | cualquier rol autenticado | Por radio: haversine, orden por distancia, `limite` de 1 a 100. Por rectángulo: `lat BETWEEN sur AND norte` y `lng BETWEEN oeste AND este`, `limite` hasta 500 y `truncado` |
| `GET /v1/prestadores/ciudades?pais&conPrestadores` | cualquier rol autenticado | Lee `ciudad_prestador`. `conPrestadores=true` deja solo las que tienen prestadores `activo` |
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
| `ciudad_desconocida` | 422 | La pareja `pais` y `ciudad` no está en `ciudad_prestador` |
| `pais_desconocido` | 422 | `pais` distinto de `CO`, `MX`, `CL` o `PE` |
| `area_invalida` | 422 | Rectángulo incompleto, con `sur > norte` o con `oeste > este` |
| Red o 5xx del núcleo | 503 `servicio_no_disponible` | Traducción del BFF |

Ejemplo de alta:

```json
{
  "nombre": "Taller Moto Norte Usaquén",
  "tipo": "taller-motos",
  "ramos": ["soat-motocicleta"],
  "direccion": "Cll 134 #9-20",
  "ciudad": "Bogotá",
  "pais": "CO",
  "barrio": "Usaquén",
  "lat": 4.7104,
  "lng": -74.034,
  "telefono": "601 555 0111",
  "horario": "Lun–Sáb 7:00–19:00"
}
```

Ciudades de México:

```json
{
  "pais": "MX",
  "ciudades": [
    { "nombre": "Ciudad de México", "lat": 19.4326, "lng": -99.1332, "zoom": 11, "prestadores": 5 },
    { "nombre": "Guadalajara", "lat": 20.6597, "lng": -103.3496, "zoom": 13, "prestadores": 4 },
    { "nombre": "Monterrey", "lat": 25.6866, "lng": -100.3161, "zoom": 13, "prestadores": 4 }
  ]
}
```

## Datos semilla

[prestadores-semilla.csv](files/prestadores-semilla.csv) trae 99 prestadores ficticios con la columna `pais`. Colombia tiene 60: 30 en Bogotá, 20 en Medellín y 10 en Chía. México, Chile y Perú tienen 13 cada uno: 5 en la capital y 4 en cada una de las otras dos ciudades. Los teléfonos usan el bloque `555` de cada ciudad. Los nombres declaran que son de ejemplo (`Taller Moto Norte Usaquén`, `Punto El Dorado T1`, `Punto AICM T1`).

Fuera de Colombia, cada ciudad tiene un servicio técnico, una IPS de urgencias (`viaje`), una IPS de exámenes (los tres ramos de vida) y un centro de atención (`pagos`). Cada capital suma un punto de aeropuerto (`clima-y-vuelos`). `soat-motocicleta` es un seguro colombiano y no tiene prestadores fuera de Colombia, así que ese chip muestra el estado vacío en México, Chile y Perú.

| País | Ciudad | Prestadores |
| --- | --- | --- |
| `MX` | Ciudad de México | 5 |
| `MX` | Guadalajara | 4 |
| `MX` | Monterrey | 4 |
| `CL` | Santiago | 5 |
| `CL` | Valparaíso | 4 |
| `CL` | Concepción | 4 |
| `PE` | Lima | 5 |
| `PE` | Arequipa | 4 |
| `PE` | Trujillo | 4 |

La tabla siguiente es la cobertura por ramo en Colombia.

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

El script previsto en el código es `apps/backend/ms-siniestros/db/08_ms_siniestros_prestadores.sql`, el siguiente número libre después de `07_pago_parametrico_comprobante.sql`. Se genera desde el CSV, y las doce filas de `ciudad_prestador` salen de la tabla de [Ciudades por país](#ciudades-por-país). Este requerimiento no lo escribe.

## Brechas y comportamiento objetivo

| Id | Hoy | Objetivo |
| --- | --- | --- |
| P1 | `GET /cliente/prestadores` devuelve `PR-1` y `PR-2` | La ruta lee `ms-siniestros` y devuelve los prestadores activos del radio |
| P2 | No hay tabla de prestador | `prestador`, `prestador_ramo` y `ciudad_prestador` en `ms-siniestros`, con la semilla de 99 prestadores y 12 ciudades |
| P3 | Android muestra una lista y el permiso denegado cierra el mapa | Google Maps, y sin permiso la primera ciudad del país |
| P4 | El portal no tiene mapa | `/siniestros/prestadores` y `/siniestros/:id/prestadores` |
| P5 | El back-office no administra la red | `/cms/prestadores` para el operador; el asesor solo lee |
| P6 | El ramo del aviso no filtra prestadores | El modo cerca del siniestro fija el ramo y centra la geoetiqueta |
| P7 | Bogotá, Medellín y Chía están fijas en tres sitios: `CIUDADES` en `ms-siniestros/app/domain/prestador.py`, `CIUDADES_PRESTADOR` en `web/.../prestadores/tipo-prestador.ts` y `providerCities` en `MapaPrestadoresScreen.kt` | `ciudad_prestador` y `GET /prestadores/ciudades?pais`. Los clientes leen el país del idioma |
| P8 | Un marcador por prestador, sin agrupar | `MapMarkerClusterer` en el portal y `Clustering` de `maps-compose-utils` en Android, hasta el zoom 13 |
| P9 | En Android, tocar un marcador abre `prestador-ficha` directamente | El toque abre la tarjeta flotante; la ficha se abre desde el nombre |
| P10 | La consulta es por radio alrededor de un centro fijo (zoom 13 en Android) | Carga por área visible cuando la cámara se detiene, con zoom de 5 a 18 |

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

ContainerDb(db, "Postgres ms_siniestros", "PostgreSQL", "prestador, prestador_ramo y ciudad_prestador")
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
        Cliente->>App: Abre Prestadores
        App->>BFF: GET /cliente/prestadores/ciudades pais del idioma
        BFF->>Sin: GET /prestadores/ciudades conPrestadores
        Sin-->>App: Chips de ciudad
        App->>App: Pide la ubicación y ubica la cámara
    else Cerca del siniestro
        Cliente->>App: Abre prestadores desde el aviso
        App->>App: Cámara en la geoetiqueta, ramo fijo
    end
    loop Cada vez que la cámara se detiene
        App->>BFF: GET prestadores norte sur este oeste ramo origen
        BFF->>Sin: GET /prestadores rectángulo estado activo
        Sin-->>App: Prestadores del área y truncado
        App->>App: Agrupa hasta el zoom 13
    end
    Cliente->>App: Toca un chip de ciudad
    App->>App: Mueve la cámara al centro de la ciudad
    Cliente->>App: Toca un marcador
    App-->>Cliente: Tarjeta flotante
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
  pais
  barrio
  lat
  lng
  telefono
  horario
  estado
}
class CiudadPrestador {
  pais
  nombre
  lat
  lng
  zoom
  orden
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
Prestador --> CiudadPrestador : pais y ciudad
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
- Con la ubicación concedida, el mapa arranca en la persona con zoom 14 y muestra los prestadores activos del ramo en el área visible, ordenados por distancia.
- Con `es-CO` los chips de ciudad son Bogotá, Medellín y Chía. Con `es-MX` son Ciudad de México, Guadalajara y Monterrey; con `es-CL`, Santiago, Valparaíso y Concepción; con `es-PE`, Lima, Arequipa y Trujillo.
- Tocar **Medellín** mueve la cámara a 6.2442, -75.5812 con zoom 13, marca el chip y carga los prestadores de Medellín sin cambiar el ramo.
- Negar la ubicación arranca el mapa en la primera ciudad del país con su chip marcado, y la lista no muestra distancia.
- Arrastrar el mapa desmarca el chip de ciudad y, al detenerse, la lista y los marcadores corresponden al área visible.
- El mapa se desplaza con arrastre y acerca con pellizco, doble toque, rueda y botones **+** y **−**, entre el zoom 5 y el 18. En el portal la rueda no pide Ctrl.
- En Bogotá a zoom 12, los prestadores de Chapinero se ven como un grupo con su número. Tocar el grupo acerca la cámara.
- En Chía, Servicio Técnico Sabana Centro, IPS Exámenes Centro y Centro de Atención Centro forman un grupo en el zoom 13 y son tres marcadores en el zoom 14.
- Desde el zoom 14 no hay grupos, salvo prestadores con la misma coordenada.
- Tocar un marcador abre la tarjeta flotante con nombre, tipo, dirección, distancia, teléfono, horario y **Cómo llegar**. Tocar otro marcador cambia el contenido; tocar el mapa vacío la cierra. Desplazar el mapa no la cierra.
- En Android, el nombre de la tarjeta abre `prestador-ficha` y **Pedir asistencia** abre `asistencia-sitio`.
- En el portal, elegir una fila de la lista abre la misma tarjeta y separa el marcador si estaba agrupado.
- Con `es-MX`, el chip `soat-motocicleta` muestra el estado vacío.
- Un área con más de 500 prestadores responde `truncado: true` y el mapa pide acercarse.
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
- Crear ciudades o países desde el back-office. El catálogo de ciudades entra por la semilla.
- Elegir el país en el mapa sin cambiar el idioma. El país siempre sale del idioma.
- Mapas sin conexión y rotación o inclinación del mapa.
- Escribir el código del núcleo, de los BFF, del portal, de Android o el script `08_ms_siniestros_prestadores.sql`.
- El borrado físico de un prestador.
