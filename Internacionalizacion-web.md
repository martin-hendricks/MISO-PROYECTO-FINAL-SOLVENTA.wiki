# Internacionalización · portal web

Esta página registra cómo el portal web (Angular) maneja el idioma y el formato regional, y cómo se prueba. La versión móvil está en [Localización · app móvil](Localizacion-movil).

El portal tiene cuatro locales: `es-CO` (por defecto), `es-MX`, `es-CL` y `es-PE` (HU-108). El núcleo entrega el monto y el código de moneda. El canal formatea el monto y la fecha.

## Cómo está construido

Todo vive en `apps/web/src/app/core/i18n/`.

| Pieza | Archivo | Qué hace |
| --- | --- | --- |
| Librería | `@ngx-translate/core` | Traduce las claves de las vistas con `TranslatePipe` |
| Arranque | `provide-i18n.ts` | Lee el locale guardado en `localStorage` (`solventa.locale`) antes del primer render. Idioma de respaldo: `es-CO` |
| Catálogos | `es-CO.json`, `es-MX.json`, `es-CL.json`, `es-PE.json` | Textos por país, empaquetados en el build. Cada catálogo tiene 1.275 líneas |
| Cargador | `catalog-translate.loader.ts` | Entrega el catálogo del locale. Un locale desconocido cae en `es-CO` |
| Estado | `locale.service.ts` | Locale activo como signal. Lo persiste entre sesiones, cambia el idioma y mantiene `<html lang>` al día para los lectores de pantalla |
| Formato | `format.ts` | Pipes `svMoney`, `svDate` y `svDateTime` sobre `Intl` |
| Entrada de montos | `money-input.ts` | Agrupa dígitos al escribir y envía el valor con dos decimales, sin símbolo |
| Moneda | `tasas-moneda.ts` | Convierte los rangos del catálogo (en COP) a la moneda del locale. Misma tabla que `ms-cotizacion` |

`app.config.ts` instancia `LocaleService` al arrancar, así `<html lang>` coincide con el locale guardado desde el inicio.

## Cómo elige el usuario

La vista `features/idioma-region` muestra las cuatro regiones y un ejemplo con la misma prima y fecha formateadas en la región elegida. Tiene dos usos:

- **Primer ingreso** (`/idioma-region`): el guard `requireLocaleChosen` obliga a elegir antes del registro. Continuar lleva a `/registro`.
- **Desde Perfil**: se abre como diálogo. Continuar cierra el diálogo, sin reiniciar el registro ni el consentimiento.

Cada locale fija su moneda: `es-CO` → COP, `es-MX` → MXN, `es-CL` → CLP, `es-PE` → PEN. Cambiar de región cambia cómo se ve la prima, no su valor.

## Reglas de formato

Los decimales están fijados en el código y no dependen del navegador, porque Chrome y Node no coinciden en los datos ICU:

| Moneda | Decimales |
| --- | --- |
| COP, CLP | 0 |
| MXN, PEN | 2, solo si el monto tiene centavos |

El monto siempre lleva su código ISO 4217, por ejemplo `$1,234.56 MXN` en `es-MX`. Las fechas se leen en UTC para que el día nunca cambie.

## Cómo se prueba

Se corre con `npm test` desde `apps/web` (`ng test --watch=false`).

| Prueba | Qué cubre |
| --- | --- |
| `catalogs.parity.spec.ts` | `es-MX`, `es-CL` y `es-PE` definen exactamente las claves de `es-CO`. Una clave faltante caería en silencio al texto de Colombia |
| `es-CO.catalog.spec.ts` | El catálogo base define los textos esperados |
| `format.spec.ts` | Ejemplo de aceptación en `es-MX`, montos enteros sin decimales, COP y CLP redondeados, el valor no cambia entre regiones y la fecha no se corre de día |
| `locale.service.spec.ts` | `es-CO` por defecto, persistencia de la elección, arranque desde lo guardado, `<html lang>` sincronizado y valores corruptos ignorados |
| `money-input.spec.ts` | Agrupamiento en Colombia, envío con dos decimales y rechazo de montos inválidos o demasiado grandes |
