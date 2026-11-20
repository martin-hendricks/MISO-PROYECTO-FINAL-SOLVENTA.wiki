# Accesibilidad y localización · app móvil

Esta página registra cómo se prueba la app Android compilada y qué miden esas pruebas. El prototipo de Figma especifica las condiciones; no las ejecuta. La especificación sigue en [Usabilidad del prototipo](Prototipo-web-movil#4-usabilidad--accesibilidad-localización-e-i18n). La brecha que el prototipo dejó abierta está en [LA-15](Lecciones-aprendidas-PF1#la-15): TalkBack no lee un archivo de Figma en el teléfono.

La app es Kotlin y Jetpack Compose. Hay cuatro locales: `es-CO`, `es-MX`, `es-CL` y `es-PE`. El núcleo entrega el monto y el código de moneda. El canal formatea el monto y la fecha.

## Cómo se prueba

Tres capas. Las dos primeras corren en CI. La tercera sigue siendo una pasada de una persona con el teléfono.

| Capa | Qué cubre | Cómo se corre |
| --- | --- | --- |
| Unitarias, sin emulador | Semántica de Compose, contraste de los pares del tema, escala de fuente 2.0 y formato de monto y fecha | `./gradlew :app:testDebugUnitTest` desde `apps/mobile/Solventa`. El job `mobile-unit-tests` del workflow `mobile-pr` las exige cuando cambia la app. |
| Instrumentadas, emulador o dispositivo | Las mismas pantallas con el Accessibility Test Framework, más los recorridos de locale | `./scripts/run-connected-android-tests.sh`. El workflow `mobile-e2e` las corre al fusionar un pull request hacia `develop`. |
| Manual | TalkBack, el tamaño de fuente más grande del sistema, Light y Dark, y el cambio de región desde Perfil | En un dispositivo. Los pines del mapa reciben su descripción para TalkBack en `ProviderClusterRenderer`. |

Cada clase de pantalla instrumentada llama `enableAccessibilityChecks()` antes de los tests. Esa puerta revisa etiquetas, tamaño de toque, nodos clickeables y el orden de recorrido. Los flujos de locale están en `IdiomaRegionTest`, `LoginTest`, `InicioTest` y `ConsentTest`.

La pasada manual cubre lo que el árbol de semántica no sustituye: TalkBack leyendo la pantalla en el teléfono, el tamaño de fuente del sistema y una revisión visual de Light y Dark.

## Qué se midió

| Criterio | Umbral | Dónde |
| --- | --- | --- |
| Contraste del texto de ayuda | `onSurfaceVariant` sobre `surface` ≥ **4.5:1** (WCAG 2.2 AA) | `SolventaColorSchemeTest` |
| Contorno | `outline` sobre `surface` queda **por debajo** de 4.5:1, porque no se usa como texto | `SolventaColorSchemeTest` |
| Área de toque | Al menos **48 dp** en obturador, botones de icono, pestañas y chips | `FirstRunSemanticsTest`, `SharedControlSemanticsTest` |
| Encabezados | El título del alta, la prueba de vida, el consentimiento, el login y los destinos es `heading` | `FirstRunSemanticsTest`, `DestinationSemanticsTest` |
| Controles con nombre | Todo lo clickeable tiene texto, una descripción o es un campo editable | `FirstRunSemanticsTest` |
| Estado | La palabra (`Pagado`), no el nombre de la imagen repetido. El error y la contraseña quedan en el árbol. La selección es un rol (`RadioButton`, `Tab`, `Checkbox`) más el texto | `SharedControlSemanticsTest`, `IdiomaRegionScreenTest` |
| Región viva | El fallo de Inicio es `LiveRegion` polite. El estado de la prueba de vida también | `DestinationSemanticsTest`, `LivenessScreenTest` |
| Escala de fuente | **2.0**. Los títulos de alta y de login, y el valor del campo con su ayuda, siguen al alcance con desplazamiento | `LargeFontScaleTest`, con `AccessibleTheme` |
| Locales | `es-CO` COP, `es-MX` MXN, `es-CL` CLP, `es-PE` PEN. Recursos en `values/`, `values-es-rMX/`, `values-es-rCL/` y `values-es-rPE/` | `Region`, `FormatPremiumTest`, `FormatRegionDateTest` |

Montos medidos para el mismo número según la región:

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

## Capturas de los recorridos instrumentados

`captureJourney` guarda un PNG por recorrido en el directorio externo `manual/` de la app. Estas tomas salen de esa carpeta después de correr, en el emulador, los tests que las escriben. No son frames de Figma ni del portal web.

| ![Idioma y región](files/e2e/mobile/idioma-region.png) | ![Inicio](files/e2e/mobile/inicio.png) |
| --- | --- |
| `IdiomaRegionTest`. Colombia seleccionada con borde, check y texto. México muestra `es-MX · MXN · 09/07/2026 · $1,234.56`. Chile usa `07-09-2026`. Perú usa `S/`. | `CustomerShellTest`. Inicio queda marcado con relleno y con la etiqueta «Inicio». Las otras pestañas llevan su nombre. |

| ![Registro](files/e2e/mobile/registro.png) | ![Consentimiento](files/e2e/mobile/consentimiento.png) |
| --- | --- |
| `OnboardingAmountsTest`. Ingresos y gastos vacíos, en COP. Continuar queda deshabilitado. | `ConsentTest`. El título «Tratamiento de datos» es el encabezado del alta. El interruptor está apagado y Aceptar queda deshabilitado. |

| ![Login](files/e2e/mobile/login.png) | ![Splash](files/e2e/mobile/splash.png) |
| --- | --- |
| `LoginTest`. El emulador no tiene biometría: la pantalla lo dice y ofrece correo y contraseña. Volver lleva el nombre «Solventa». | `SplashVisibleTest`. «Solventa» y «Aseguradora digital», sin barra de navegación. |

La captura `perfil` no quedó en el dispositivo. `CustomerShellTest.givenPerfil_whenOpened_thenOnlyIdiomaYRegion` se detuvo al tocar Perfil: el Accessibility Test Framework midió ese control en **42 dp** de alto, por debajo de los 48 dp que la misma puerta exige. El test no llegó a `captureJourney("perfil")`.

## Highlights

- El mismo número se presenta de cuatro maneras. El agrupamiento, el símbolo y los decimales siguen la región elegida. El precio del seguro no cambia con el ejemplo de formato que muestra cada fila.
- La fila elegida no depende solo del color: lleva borde, check y el texto del país.
- El texto de ayuda cumple AA. El color de contorno no se usa como texto y la prueba deja constancia de que ese par queda bajo 4.5:1.
- Con la fuente al doble, los títulos y el valor del campo siguen en pantalla, desplazando si hace falta.
- La puerta instrumentada está encendida en splash, región, login, alta, consentimiento, inicio, shell, pólizas, siniestros, mapa, perfil, cotización, hipotecario y emisión.
- En esta corrida, el toque de Perfil midió 42 dp. Esa es una medida del framework, no una revisión con TalkBack.
- TalkBack en el teléfono sigue siendo la pasada humana. El árbol de semántica y el Accessibility Test Framework no la reemplazan. Así quedó escrito en [LA-15](Lecciones-aprendidas-PF1#la-15).
