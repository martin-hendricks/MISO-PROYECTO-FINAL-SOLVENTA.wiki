# Localización · app móvil

Esta página registra cómo se prueba el idioma y el formato regional de la app Android compilada, y qué miden esas pruebas. La accesibilidad de las mismas pantallas está en [Accesibilidad · app móvil](Accesibilidad-movil). La especificación del prototipo sigue en [Usabilidad del prototipo](Prototipo-web-movil#4-usabilidad--accesibilidad-localización-e-i18n).

La app tiene cuatro locales: `es-CO`, `es-MX`, `es-CL` y `es-PE`. El núcleo entrega el monto y el código de moneda. El canal formatea el monto y la fecha.

## Cómo se prueba

| Capa | Qué cubre | Cómo se corre |
| --- | --- | --- |
| Unitarias, sin emulador | Agrupamiento, símbolo, decimales y el patrón de fecha de cada región. El borrador de idioma no se aplica hasta Continuar | `./gradlew :app:testDebugUnitTest` desde `apps/mobile/Solventa`. Clases `FormatPremiumTest`, `FormatRegionDateTest` e `IdiomaRegionScreenTest`. |
| Instrumentadas, emulador o dispositivo | El primer arranque muestra las cuatro filas, Colombia queda seleccionada y el ejemplo de México trae monto y fecha. Desde Perfil, Listo aplica la región | `IdiomaRegionTest`. También `LoginTest` e `InicioTest` recorren los cuatro locales y conservan el texto en español. |
| Recursos | Cadenas por país | `values/` (Colombia, por defecto), `values-es-rMX/`, `values-es-rCL/` y `values-es-rPE/`. |

La fila elegida no depende solo del color. Lleva borde, check y el texto del país, y el lector la anuncia como `RadioButton`. Ese criterio está medido en [Accesibilidad · app móvil](Accesibilidad-movil).

## Qué se midió

Montos para el mismo número según la región:

| Entrada | Región | Texto |
| --- | --- | --- |
| `1234.56` + `MXN` | México | `$1,234.56 MXN` |
| `1234.56` + `MXN` | Colombia | `$1.234,56 MXN` |
| `48900` + `COP` o `CLP` | Colombia o Chile | `$48.900` sin decimales |
| `48.90` + `PEN` | Perú | `S/ 48.90 PEN` |
| `10.00` + `USD` | México | `10.00 USD`, sin inventar un símbolo |

Fechas para el 7 de septiembre de 2026:

| Región | Texto |
| --- | --- |
| México | `09/07/2026` |
| Colombia y Perú | `07/09/2026` |
| Chile | `07-09-2026` |

Chile es el único locale cuya fecha usa guiones.

## Captura del primer arranque

`captureJourney` guarda un PNG por recorrido. Esta toma sale de `IdiomaRegionTest` en el emulador.

![Idioma y región](files/e2e/mobile/idioma-region.png)

Colombia seleccionada con borde, check y texto. México muestra `es-MX · MXN · 09/07/2026 · $1,234.56`. Chile usa `07-09-2026`. Perú usa `S/`. El ejemplo de cada fila es formato, no el precio del seguro.

## Highlights

- El mismo número se presenta de cuatro maneras. El agrupamiento, el símbolo y los decimales siguen la región elegida.
- La fila elegida lleva borde, check y el texto del país.
- Chile es el único locale cuya fecha usa guiones.
- Un código de moneda desconocido se muestra como número y código, sin inventar un símbolo.
