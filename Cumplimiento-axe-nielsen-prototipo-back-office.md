# Cumplimiento Axe y Nielsen · prototipo back-office

Auditoría de accesibilidad (**WCAG 2.2** A/AA, lo que se puede inspeccionar en diseño) y de usabilidad (**10 heurísticas de Nielsen**) sobre la página Figma **Back-office · Asesor / Operador**. Incluye Figma Play y si el destino **Clientes** sirve para administrar clientes.

**Fuentes:** [Prototipo web/móvil §6](Prototipo-web-movil#6-prototipo-back-office--asesor--operador) · [Resultado de validación usabilidad de usuario](Resultado-de-validacion-usabilidad-de-usuario) · [Arquitectura de información · Cliente L1](Arquitectura-de-informacion-cliente-L1) · [HU-8](Backlog-refinado-semana-3) · inspección Figma **20 sep 2026**

**Figma:** [Back-office · Asesor / Operador](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=127-2) (`127:2`). 16 frames de pantalla + `TopNavAdmin`, `BadgeBO`, `DialogConfirm`, `EmptyState`.

`axe-core` necesita un DOM: no corre sobre Figma. La certificación WCAG del canal (axe + teclado) queda para **PF2**. Aquí se inspeccionan tokens, contraste, hit targets y nombres de capa, igual que en [Cumplimiento Axe y Nielsen · prototipo cliente](Cumplimiento-axe-nielsen-prototipo-cliente).

---

## Conclusión

El back-office **hereda los mismos fallos de contexto** que Karen vio en el cliente (objeto sin ramo claro, SOAT/Hogar, un flujo partido entre CTA y tabs, jerga), y encima **el destino Clientes no administra clientes**. En Play el TopNav no navega: desde `shell-asesor` solo funciona **Nueva cotización**.

| Pregunta | Respuesta |
| --- | --- |
| ¿Un asesor puede administrar clientes? | **No.** No hay lista, ficha, alta ni búsqueda. El tab abre **Mi cartera**, una cola de cotizaciones y pólizas. |
| ¿Play recorre los tres flujos del wiki? | **Parcial.** Un solo starting point. Los links profundos a avisos y renovar abren el frame, pero el chrome no cambia de destino. |
| ¿WCAG de contraste en las 16 pantallas? | **Casi.** Pares del DS cumplen. Chips de filtro a 35 px (por debajo de 48). Check decorativo 1.44:1 en cola vacía. |
| ¿Nielsen? | **H3 / H5 / H9** se sostienen (volver, error con motivo, empty/sin permiso). **H1, H2, H4, H6, H7, H8, H10** fallan o son parciales. |

Esta auditoría **documenta**; no cablea Play ni redibuja `lista-clientes`.

---

## 1. Clientes no administra clientes

`TopNavAdmin` marca **Clientes**, pero `shell-asesor` se titula **Mi cartera**. Es la cola de trabajo del asesor, no un CRM.

| Lo que un asesor necesitaría sobre un *cliente* | Lo que hay |
| --- | --- |
| Buscar / filtrar personas | No |
| Abrir ficha (documento, contacto, consentimientos) | No. Clic en el nombre **no tiene reacción** |
| Alta o edición de tercero | No. El nombre se reescribe en `asesor-cotizacion` |
| Ver *sus* pólizas y cotizaciones juntas | Una tabla mezcla `COT-*` y `POL-*` en la misma cola |
| HU-8: cotizar / emitir / consultar / siniestros *de ese cliente* | Solo CTA **Nueva cotización**; consultar y siniestros no salen de esta fila |

No existen frames `lista-clientes` ni `detalle-cliente`. HU-8 pide navegar cotizar, emitir, consultar y siniestros; el prototipo etiquetó eso como **Clientes** y pintó una cartera de objetos.

![shell-asesor: tab Clientes, título Mi cartera, SOAT/Hogar](files/figma/bo-auditoria/shell-asesor.png)

---

## 2. Mezcla de contextos (mismas reglas que Karen)

De la [validación del 18 sep 2026](Resultado-de-validacion-usabilidad-de-usuario): falta de contexto (ramo + estado + paso), un flujo partido entre cards y tabs, SOAT/Hogar, “paramétrico”, stepper opaco.

En el back-office se repite, más fuerte:

| Hallazgo (cliente) | Cómo aparece en el BO |
| --- | --- |
| Cards sin qué objeto es | Tab **Clientes** vs título **Mi cartera** vs filas que son cotización o póliza |
| SOAT / Hogar no son L1 (PDF §2.2) | Cartera: SOAT moto, Hogar, SOAT auto, Vida crediticia. Cotización: **SOAT motocicleta**, placa, cilindraje |
| Un flujo partido entre CTA y tabs | Cotizar es CTA en Clientes; el tab **Cotizaciones** no tiene lista. **Pólizas** no tiene cartera de terceros, solo renovar/cancelar |
| Avisos vs otro rol | KPI *Avisos en revisión* en el home del asesor; `shell-asesor-sin-permiso` dice que Avisos es del operador |
| “Paramétrico” | Frame `bo-pago-parametrico`; el cuerpo ya dice *Pago automático* |
| Hilo cotizar → emitir → pagar | Stepper en `asesor-emision`; las filas de cartera no dicen el paso |

![asesor-cotizacion: form de SOAT, no ramo L1](files/figma/bo-auditoria/asesor-cotizacion.png)

---

## 3. Figma Play

**Starting points en el archivo:** uno. `Back-office · Asesor / Operador` → `shell-asesor` (`131:2`).

El [wiki §6](Prototipo-web-movil#recorridos) anuncia tres prototipos (cartera, avisos, ciclo de vida). Los dos últimos son **deep links** a un frame (`135:129`, `137:312`), no starting points del archivo. El TopNav sigue sin reacción.

**23 reacciones, 0 destinos fuera de la página, 0 en el TopNav.**

| Desde | Qué está cableado | Qué falta |
| --- | --- | --- |
| `shell-asesor` | Solo `Nueva cotización` → `asesor-cotizacion` | Clientes, Cotizaciones, Pólizas, Avisos; clic en fila |
| `asesor-cotizacion` | `Calcular prima` → **error**; `Emitir` → `asesor-emision` | El cálculo feliz no existe: el error es el camino del CTA |
| `asesor-emision` | Primario y secundario → `shell-asesor` | No a una póliza del cliente |
| `bo-cola-avisos` | Aprobar → pago; Rechazar → diálogo | No se llega desde el shell |
| `bo-renovar-no-vigente` | Secundario → `asesor-cotizacion` | Mezcla ciclo de vida con venta |
| `bo-cancelar-ya-cancelada` | Secundario → `bo-renovar-poliza` | No vuelve a Pólizas |

```
shell-asesor  --Nueva cotización-->  asesor-cotizacion
                     |                      |
                     |              Calcular prima --> asesor-cotizacion-error
                     |              Emitir --> asesor-emision --> shell
TopNav Clientes / Cotizaciones / Pólizas / Avisos: sin reacción
```

Play del wiki (siguen siendo útiles como **entrada directa** al frame, no como recorrido del shell):

| Flujo anunciado | URL | En el archivo |
| --- | --- | --- |
| Asesor · cartera | [proto `131-2`](https://www.figma.com/proto/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?page-id=127-2&node-id=131-2&starting-point-node-id=131-2&scaling=scale-down-width&content-scaling=fixed&hotspot-hints=1) | Único starting point |
| Operador · avisos | [proto `135-129`](https://www.figma.com/proto/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?page-id=127-2&node-id=135-129&starting-point-node-id=135-129&scaling=scale-down-width&content-scaling=fixed&hotspot-hints=1) | Deep link; no está en Flow |
| Operador · ciclo de vida | [proto `137-312`](https://www.figma.com/proto/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?page-id=127-2&node-id=137-312&starting-point-node-id=137-312&scaling=scale-down-width&content-scaling=fixed&hotspot-hints=1) | Deep link; no está en Flow |

![Cola de avisos: no se alcanza desde el TopNav del shell](files/figma/bo-auditoria/bo-cola-avisos.png)

---

## 4. Inspección WCAG (20 sep 2026)

Contraste sobre fills (WCAG 2.2 **1.4.3** AA: 4.5:1 texto normal, 3:1 grande). Mismos pares Light del DS que el cliente.

| Par | Ratio | 1.4.3 AA | Dónde en el BO |
| --- | --- | --- | --- |
| `on-surface` `#181c1c` / `surface` `#f7faf9` | 16.4:1 | cumple | Títulos, valores, nombres de fila |
| `on-surface-variant` `#3e4948` / `surface` | 8.9:1 | cumple | Labels de campo, encabezados de tabla (11 px), footer |
| `on-primary` `#ffffff` / `primary` `#005050` | 9.3:1 | cumple | CTA filled, badges Aprobada / Pagada |
| Error `#ba1a1a` / `surface` | ≥ 5:1 | cumple | Cilindraje inválido; motivo vacío en `DialogConfirm` |
| Badge *En revisión* `#506969` / `#cce8e7` | **4.56:1** | cumple (límite) | 12 px; no hay margen |
| Check `✓` `#005050` / fill `#006a6a` | **1.44:1** | **no** | `EmptyState / ColaVacia`; el mensaje de texto sí contrasta |

| Condición | BO | Nota |
| --- | --- | --- |
| Estado nunca solo por color | cumple | Cada `BadgeBO` lleva texto (*En revisión*, *Aprobada*, *Rechazada*, *Pagada*, *Cancelada*) |
| Error con texto, no solo borde | cumple | Hint *El cilindraje debe estar entre 50 y 1.200 cc.*; *El motivo es obligatorio para rechazar.* |
| Hit targets botones | cumple | 49–51 px |
| Filtros chip (Pendientes / Aprobados / …) | **parcial** | **35 px** de alto; Material y la auditoría cliente piden ≥ 48. WCAG 2.2 **2.5.8** AA pide 24 px: los chips lo cumplen |
| Nombres de capa ≈ lo que leería un lector | parcial | Títulos de pantalla coinciden; el tab **Clientes** no coincide con **Mi cartera** |
| Contraste helper `#6e7979` (cliente) | n/a | El BO usa `#3e4948` / `#ba1a1a` en labels de error, no el helper 4.28:1 |

**Regla para PF2:** chips de filtro a 48 px; no poner un check teal sobre teal; el nombre del destino y el H1 de la vista deben ser el mismo objeto.

![Pago de bajo monto: copy “Pago automático”, frame `bo-pago-parametrico`](files/figma/bo-auditoria/bo-pago-parametrico.png)

---

## 5. Matriz Nielsen · back-office

No copia la matriz del cliente S7. Cada H se puntúa sobre **este** prototipo (`cumple` / `parcial` / `no`). La columna Karen indica el hallazgo de la sesión de cliente que se **repite** aquí.

| Heurística | Karen (cliente) | BO | Qué se ve |
| --- | --- | --- | --- |
| **H1** Visibilidad del estado | Éxito sin ramo; paso opaco | **no** | Cartera no dice si la fila es cotización o póliza más allá del prefijo `COT`/`POL`. Stepper solo en emisión. KPI de avisos en el home del asesor. |
| **H2** Lenguaje del usuario | “paramétrico”; jerga | **parcial** | Cuerpo de pago dice *Pago automático*. Slug y frame `bo-pago-parametrico`. *Oferta en firme* sin decir que falta emitir. |
| **H3** Control y libertad | Volver presente | **cumple** | `← Cotizaciones`, `← Avisos`, secundarios Volver. El TopNav no cambia de destino, pero cada anidada tiene salida. |
| **H4** Consistencia y estándares | SOAT/Hogar; cards vs tabs | **no** | Mismos ramos de ruido que el cliente S6. Destino Clientes ≠ pantalla Mi cartera. Cotizar es CTA, no el tab Cotizaciones. |
| **H5** Prevención de errores | Rechazo con motivo | **cumple** | Cilindraje fuera de rango; rechazo de aviso sin motivo deshabilita el CTA; póliza no vigente / ya cancelada con nota. |
| **H6** Reconocer antes que recordar | Cards sin ramo + estado | **no** | Columna PRODUCTO (SOAT moto) no es ramo L1. No hay ficha de cliente que recuerde el tercero. Filas no se abren. |
| **H7** Flexibilidad y eficiencia | Atajos reconocibles | **no** | TopNav de cuatro destinos **no funciona** en Play. Un solo camino: Nueva cotización. |
| **H8** Diseño minimalista | Demasiados CTA del mismo peso | **parcial** | Un CTA principal en cartera. Cuatro KPIs mezclan cotización, emisión, avisos (otro rol) y renovación. |
| **H9** Recuperación de errores | Misma ruta, otro estado | **cumple** | `asesor-cotizacion-error`, `EmptyState / SinPermiso`, `ColaVacia`, `bo-renovar-no-vigente`, `bo-cancelar-ya-cancelada`. |
| **H10** Ayuda y documentación | Consentimiento sin documento | **parcial** | Hints de validación sí. No hay enlace a habeas data del *tercero* ni glosario de ramo. Footer *Accesibilidad* no abre nada. |

---

## 6. Deudas (no ejecutadas en esta auditoría)

- Cablear `TopNavAdmin` a: cartera (`shell-asesor`), lista o vacía de cotizaciones, `bo-renovar-poliza` (o una lista de pólizas de terceros), `bo-cola-avisos`. Añadir starting points de operador al archivo.
- `BtnCalcular` en el camino feliz no debe ir a `asesor-cotizacion-error`.
- Salidas de bloqueo: no vigente → Pólizas, no a cotización; ya cancelada → Pólizas, no a renovar.
- Si **Clientes** se sostiene como destino: `lista-clientes` + `detalle-cliente` (objeto persona, no cola de COT/POL). Si no, renombrar el tab a **Cartera** y dejar de prometer administración de clientes.
- Sustituir SOAT/Hogar por ramos L1 (PDF §2.2), igual que en cliente S7.
- Renombrar frame `bo-pago-parametrico` alineado a **Pago automático**.
- Chips de filtro a 48 px; check del empty state con contraste ≥ 3:1.

---

## 7. Fuera de alcance

Navegación por teclado en Figma Play, breakpoints 768/390 (el BO es escritorio 1440), portal de socios, axe/TalkBack sobre código (PF2), clonar una página “S7” del back-office, implementar las deudas de §6.
