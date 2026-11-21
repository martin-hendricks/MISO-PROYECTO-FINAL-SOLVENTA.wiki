# Accesibilidad · portal web y back-office

Esta página registra cómo se prueba la accesibilidad del portal web compilado (cliente y back-office) y qué miden esas pruebas. La app Android tiene su propia página: [Accesibilidad y localización · app móvil](Accesibilidad-y-localizacion-movil). El prototipo de Figma especifica las condiciones y no las ejecuta; su cumplimiento está en [Cumplimiento Axe y Nielsen · prototipo cliente](Cumplimiento-axe-nielsen-prototipo-cliente) y [· back-office](Cumplimiento-axe-nielsen-prototipo-back-office).

El portal es Angular y TypeScript, con textos traducidos con `ngx-translate` en cuatro locales: `es-CO`, `es-MX`, `es-CL` y `es-PE`. Las etiquetas accesibles salen de las mismas claves de traducción que el texto visible.

## Cómo se prueba

Tres capas. Las dos primeras se corren desde `apps/web`. La tercera no se ha hecho.

| Capa | Qué cubre | Cómo se corre |
| --- | --- | --- |
| Unitarias (Karma) | Atributos ARIA, relaciones `aria-describedby`/`aria-controls`, foco al abrir y cerrar diálogos, Escape y teclado de cada componente | `pnpm test`. Exige 100% de cobertura en sentencias, ramas, funciones y líneas. |
| E2E con axe | La página real en un navegador (Playwright) con `@axe-core/playwright`. Las respuestas del BFF están simuladas en el navegador, así que no hace falta el backend | `BASE_URL=http://localhost:8080 pnpm e2e`. El step `the current page has no accessibility violations` falla el escenario si axe reporta una violación. |
| Manual | Lector de pantalla, solo teclado de punta a punta y zoom del navegador | Pendiente: ninguna persona ha hecho esta pasada en el portal web. |

El step de axe está en 17 archivos `.feature`: acceso (inicio de sesión y registro), cotizar, firma del asesor, cancelación de póliza, billetera, notificaciones, consentimiento de perfil, clientes del operador, prestadores del back-office, socios, prestadores cerca del siniestro, mapa de prestadores del cliente, idioma y región, y tres escenarios que terminan en la pantalla de emisión (inicio, navegación y consentimiento revocado).

El e2e corre contra el build de producción servido como estático, igual que en CI. Contra el servidor de desarrollo de Angular la suite se vuelve inestable y da tiempos de espera.

## Qué se midió

| Criterio | Cómo se verifica |
| --- | --- |
| Reglas de axe | Step de axe en los escenarios listados, con todas las reglas de axe (incluidas las de mejores prácticas) salvo `color-contrast`, desactivada a propósito: es una auditoría del sistema de diseño, no de la implementación. |
| Diálogo de confirmación | `role="alertdialog"`, `aria-modal`, `aria-labelledby` y `aria-describedby`, trampa de foco, cierre con Escape y foco de vuelta al botón que lo abrió |
| Formularios | `aria-invalid` y `aria-describedby` por campo en login, registro, consentimiento y siniestros. `aria-required` en clientes, notificaciones y socios |
| Mensajes | `role="alert"` para errores y `role="status"` para estados de carga, vacío y resultado |
| Navegación | Enlace "Saltar al contenido", `<nav>` con nombre, `aria-current="page"`, menú móvil con trampa de foco y Escape |
| Tablas | `<caption>`, `th scope="col"` y `th scope="row"` |
| Estado de botones | `aria-pressed` en chips, `aria-expanded` y `aria-controls` en filas que despliegan detalle |
| Alternativa al arrastre | Latitud y longitud siempre visibles junto al mapa del formulario de prestador (WCAG 2.5.7) |
| Enlaces que abren pestaña nueva | Aviso "se abre en una pestaña nueva" visible solo para lectores de pantalla |

## Comparación main contra develop

Corrida del 2026-11-21 sobre `main` (`40268ff1`, release 0.2.0) y `develop` (`ef16360b`), ambas actualizadas en local antes de correr.

`main` no tiene axe ni su step. Para medir las dos ramas con el mismo criterio se corrió la suite e2e completa de cada una con un hook temporal que ejecuta axe sobre la página final de cada escenario. Ese hook no está en el repositorio. Igual que en el repo, el conteo principal excluye `color-contrast`.

| | main | develop |
| --- | --- | --- |
| Escenarios e2e | 30 de 30 en verde | 71 de 71 en verde |
| Escenarios con violaciones de axe | 18 de 30 (60%) | 3 de 71 (4%) |
| Páginas distintas auditadas | 13 | 29 |
| Reglas violadas | `region`, `landmark-one-main`, `page-has-heading-one` | las mismas tres |
| Severidad | todas `moderate` | todas `moderate` |
| `color-contrast` | 0 violaciones | 0 violaciones |

Páginas con violaciones:

| Rama | Páginas |
| --- | --- |
| main | inicio de sesión, inicio de sesión del back-office, consentimiento, inicio, pólizas, cotizar, detalle de cotización y emisión |
| develop | solo emisión (`/emision`) |

### Conclusiones

1. Las siete páginas de `main` con violaciones, sin contar emisión, quedan limpias en `develop`. El cambio viene del shell del portal con `<main>` y `<nav>` y de los dos planes de accesibilidad.
2. Quedaba un solo foco: el flujo de emisión del cliente, que vive fuera del shell. No tenía `<main>`, tenía contenido fuera de landmarks y sus estados de expirada, revocada y error no tenían ningún encabezado (el de enlace inválido usaba `<h2>`). Se cerró después de esta medición; ver la sección siguiente.
3. No hay violaciones serias ni críticas en ninguna de las dos ramas. Todo lo detectado es `moderate`.
4. `develop` audita más del doble de páginas que `main`. El 4% no compara pantallas idénticas; la tabla por página sí.

### Actualización: pantalla de emisión (PR #223)

El PR #223 se mergeó a `develop` después de la medición anterior. La vista de emisión quedó con `<main>` y con un `<h1>` en todos sus estados: los de expirada, revocada y error recibieron un título nuevo, y el de enlace inválido pasó de `<h2>` a `<h1>`. Tres escenarios que terminan en esa pantalla ahora ejecutan axe y pasan.

Verificación hecha antes del merge: pruebas unitarias en verde con cobertura del 100%, esos tres escenarios con axe en verde y 25 de 25 escenarios de los flujos de portal del cliente, suscripción y cotización. **No se repitió el barrido completo sobre `develop`**, así que la tabla de arriba sigue siendo la foto del 2026-11-21 y no incluye este cambio.

## Límites de la medición

- Axe es automático y detecta solo una parte de los problemas. Foco al cerrar diálogos, `aria-describedby` hacia contadores, `aria-expanded` y el uso solo con teclado no los ve. La mejora real es mayor que la que muestra la tabla.
- Se audita el estado final de cada escenario, no cada estado posible de cada pantalla.
- `color-contrast` dio 0 violaciones, pero no se guardaron los resultados `incomplete` de axe. No es prueba de que el contraste esté bien: sigue sin auditarse.
- El e2e corre sin clave de Google Maps, así que las vistas de prestadores se auditan en su variante sin mapa. El caso con mapa y pin arrastrable no lo cubre ningún test.
- El formulario de prestador y la vista del mapa del cliente no tienen prueba unitaria de vista; se verifican con axe y revisando la plantilla.

## Pendiente

- Repetir el barrido completo sobre `develop` para confirmar que `/emision` quedó limpia y que no hay violaciones nuevas.
- Que producto revise los títulos nuevos de emisión: «Oferta vencida», «Autorización revocada» y «No pudimos emitir tu póliza».
- Pasada manual con lector de pantalla y solo teclado.
- Auditar contraste, `prefers-reduced-motion` y `prefers-contrast` con el sistema de diseño.
- Incorporar el barrido de axe al CI para que audite la página final de cada escenario y no solo los 14 archivos con el step.
