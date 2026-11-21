# Accesibilidad · app móvil

Esta página registra cómo se prueba la accesibilidad de la app Android compilada y qué mide esa suite en `develop`. El prototipo de Figma especifica las condiciones; no las ejecuta. La especificación sigue en [Usabilidad del prototipo](Prototipo-web-movil#4-usabilidad--accesibilidad-localización-e-i18n). El formato de monto, fecha y región está en [Localización · app móvil](Localizacion-movil). La brecha que el prototipo dejó abierta está en [LA-15](Lecciones-aprendidas-PF1#la-15): TalkBack no lee un archivo de Figma en el teléfono.

## Cómo se prueba

Tres capas. Las dos primeras corren en CI. La tercera sigue siendo una pasada de una persona con el teléfono.

| Capa | Qué cubre | Cómo se corre |
| --- | --- | --- |
| Unitarias, sin emulador | Semántica de Compose, contraste de los pares del tema y escala de fuente 2.0 | `./gradlew :app:testDebugUnitTest` desde `apps/mobile/Solventa`. El job `mobile-unit-tests` del workflow `mobile-pr` las exige cuando cambia la app. |
| Instrumentadas, emulador o dispositivo | Las pantallas con el Accessibility Test Framework | `./scripts/run-connected-android-tests.sh`. El workflow `mobile-e2e` las corre al fusionar un pull request hacia `develop`. |
| Manual | TalkBack, el tamaño de fuente más grande del sistema, y Light y Dark | En un dispositivo. Los pines del mapa reciben su descripción para TalkBack en `ProviderClusterRenderer`. |

Cada clase de pantalla instrumentada llama `enableAccessibilityChecks()` antes de los tests. Esa puerta revisa etiquetas, tamaño de toque, nodos clickeables y el orden de recorrido.

La pasada manual cubre lo que el árbol de semántica no sustituye: TalkBack leyendo la pantalla en el teléfono, el tamaño de fuente del sistema y una revisión visual de Light y Dark.

## Qué se midió

| Criterio | Umbral | Dónde |
| --- | --- | --- |
| Contraste del texto de ayuda | `onSurfaceVariant` sobre `surface` ≥ **4.5:1** (WCAG 2.2 AA) | `SolventaColorSchemeTest` |
| Contorno | `outline` sobre `surface` queda **por debajo** de 4.5:1, porque no se usa como texto | `SolventaColorSchemeTest` |
| Área de toque | Al menos **48 dp** en obturador, botones de icono, pestañas y chips | `FirstRunSemanticsTest`, `SharedControlSemanticsTest` |
| Encabezados | El título del alta, la prueba de vida, el consentimiento, el login y los destinos es `heading` | `FirstRunSemanticsTest`, `DestinationSemanticsTest` |
| Controles con nombre | Todo lo clickeable tiene texto, una descripción o es un campo editable | `FirstRunSemanticsTest` |
| Estado | La palabra (`Pagado`), no el nombre de la imagen repetido. El error y la contraseña quedan en el árbol. La selección es un rol (`RadioButton`, `Tab`, `Checkbox`) más el texto | `SharedControlSemanticsTest` |
| Región viva | El fallo de Inicio es `LiveRegion` polite. El estado de la prueba de vida también | `DestinationSemanticsTest`, `LivenessScreenTest` |
| Escala de fuente | **2.0**. Los títulos de alta y de login, y el valor del campo con su ayuda, siguen al alcance con desplazamiento | `LargeFontScaleTest`, con `AccessibleTheme` |

## Capturas de los recorridos instrumentados

`captureJourney` guarda un PNG por recorrido en el directorio externo `manual/` de la app. Estas tomas salen de esa carpeta después de correr, en el emulador, los tests que las escriben. No son frames de Figma ni del portal web. El selector de idioma está en [Localización · app móvil](Localizacion-movil).

| ![Inicio](files/e2e/mobile/inicio.png) | ![Registro](files/e2e/mobile/registro.png) |
| --- | --- |
| `CustomerShellTest`. Inicio queda marcado con relleno y con la etiqueta «Inicio». Las otras pestañas llevan su nombre. | `OnboardingAmountsTest`. Ingresos y gastos vacíos. Continuar queda deshabilitado. |

| ![Consentimiento](files/e2e/mobile/consentimiento.png) | ![Login](files/e2e/mobile/login.png) |
| --- | --- |
| `ConsentTest`. El título «Tratamiento de datos» es el encabezado del alta. El interruptor está apagado y Aceptar queda deshabilitado. | `LoginTest`. El emulador no tiene biometría: la pantalla lo dice y ofrece correo y contraseña. Volver lleva el nombre «Solventa». |

![Splash](files/e2e/mobile/splash.png)

`SplashVisibleTest`. «Solventa» y «Aseguradora digital», sin barra de navegación.

La captura `perfil` no quedó en el dispositivo. `CustomerShellTest.givenPerfil_whenOpened_thenOnlyIdiomaYRegion` se detuvo al tocar Perfil: el Accessibility Test Framework midió ese control en **42 dp** de alto, por debajo de los 48 dp que la misma puerta exige. El test no llegó a `captureJourney("perfil")`.

## Progreso de `develop` frente a `main`

La comparación es del repositorio de la app, `main...develop`. El cambio entró en el pull request **#173** (`feature/android-accessibility-improvements`), en los commits `67b0e2fb` y `3cc3fb43`. `develop` es el estado que sale en la siguiente release.

| | `main` | `develop` |
| --- | --- | --- |
| Paquete de accesibilidad | No existe | `AccessibleTheme`, semántica de primer arranque y de destinos, controles compartidos, contraste y fuente al 200 % |
| `enableAccessibilityChecks()` | Ninguna clase | **23** clases de pantalla instrumentadas |
| Controles compartidos | Sin rol ni nombre para el lector | Botón, checkbox, switch y lista desplegable con rol. El clic agrupa el texto. El estado se pronuncia una vez. El fallo de carga es región viva |
| Títulos | Texto plano | Encabezados en alta, prueba de vida, consentimiento, login y destinos |
| Contraste y fuente grande | Sin prueba | `SolventaColorSchemeTest` exige 4.5:1 en el texto de ayuda. `LargeFontScaleTest` recorre las pantallas a escala 2.0 |

Lo que la release todavía no cierra: una pasada de TalkBack en un teléfono, y el control de Perfil que esta corrida midió en 42 dp.

## Highlights

- El texto de ayuda cumple AA. El color de contorno no se usa como texto y la prueba deja constancia de que ese par queda bajo 4.5:1.
- Con la fuente al doble, los títulos y el valor del campo siguen en pantalla, desplazando si hace falta.
- La puerta instrumentada está encendida en splash, región, login, alta, consentimiento, inicio, shell, pólizas, siniestros, mapa, perfil, cotización, hipotecario y emisión.
- Frente a `main`, `develop` pasa de cero puertas de accesibilidad a roles, nombres, encabezados, contraste y fuente al 200 %, con la puerta instrumentada en 23 clases.
- En esta corrida, el toque de Perfil midió 42 dp. Esa es una medida del framework, no una revisión con TalkBack.
- TalkBack en el teléfono sigue siendo la pasada humana. El árbol de semántica y el Accessibility Test Framework no la reemplazan. Así quedó escrito en [LA-15](Lecciones-aprendidas-PF1#la-15).
