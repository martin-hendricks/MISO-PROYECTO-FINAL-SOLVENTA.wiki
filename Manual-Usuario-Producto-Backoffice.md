# Manual de usuario — Back-office del producto

**Herramienta de escritorio para asesor y operador**

Esta guía describe el back-office que ya está construido. Cada figura es una captura de esa herramienta. El [manual del prototipo](Manual-Usuario-Backoffice) sigue documentando Figma.

| | Detalle |
| --- | --- |
| **Aplicación** | Solventa — back-office web |
| **Superficie** | Escritorio. Entra por el login de asesor y operador, no por el del cliente |
| **Audiencia** | Asesor comercial y operador |

Otras guías del producto: [Portal web](Manual-Usuario-Producto-Web) · [App Android](Manual-Usuario-Producto-Movil)

---

## 1. Qué es y para quién

El cliente, en el [portal](Manual-Usuario-Producto-Web) o en la [app](Manual-Usuario-Producto-Movil), solo ve sus pólizas. Aquí el asesor consulta clientes y cotiza por ellos. El operador trabaja pólizas, avisos, prestadores y notificaciones. El rol lo asigna Solventa: la pantalla de acceso lo dice y no ofrece crear cuenta.

![Login del back-office](files/e2e/backoffice/sign-out--signing-out-returns-to-the-back-office-login.png)

**Cerrar sesión** vuelve a esta misma pantalla.

La barra muestra Clientes, Cotizaciones, Pólizas, Avisos, Reportes, Métricas, Notificaciones y Prestadores. A la derecha ves el rol activo, **Asesor** u **Operador**.

---

## 2. Cómo entra cada rol

El asesor aterriza en **Clientes**. Puede buscar por nombre o correo, filtrar por estado y, si la persona está activa y tiene dispositivo, usar **Cotizar**.

![Clientes del asesor](files/e2e/backoffice/navigation--the-advisor-lands-on-clientes.png)

Si no hay personas, la misma sección dice **Aún no hay clientes**. Si la carga falla, **Actualizar** vuelve a pedir la lista.

![Cartera vacía](files/e2e/backoffice/clients--no-clients-shows-the-empty-state.png)

![Carga fallida](files/e2e/backoffice/clients--a-failed-load-can-be-retried.png)

El operador aterriza en **Avisos de siniestro**, con filtros Pendientes, Aprobados, Rechazados y Todos. En esta captura la cola no cargó: la pantalla lo dice y ofrece **Actualizar**. Decidir un aviso, pagar un bajo monto y exportar reportes todavía no tienen figura.

![Avisos del operador](files/e2e/backoffice/navigation--the-operator-lands-on-avisos.png)

Desde Clientes el asesor abre Cotizaciones. El destino activo queda subrayado.

![El asesor pasa a Cotizaciones](files/e2e/backoffice/navigation--the-advisor-moves-to-another-destination.png)

---

## 3. Permisos

Abrir una sección de otro rol no te saca del back-office. El asesor que entra a Avisos lee **No tienes permiso para ver esta sección** y **Volver al inicio**. El operador que entra a una sección de asesor conserva la barra. Una sesión de cliente no abre este canal.

![Asesor sin permiso en Avisos](files/e2e/backoffice/role-permissions--an-advisor-opening-avisos-keeps-the-shell.png)

![Operador en Clientes](files/e2e/backoffice/role-permissions--an-operator-opening-clientes-keeps-the-shell.png)

![Sesión de cliente fuera del back-office](files/e2e/backoffice/role-permissions--a-customer-session-does-not-open-the-back-office.png)

**Volver al inicio** del aviso de permiso regresa a la casa del rol.

![Regreso a la casa del rol](files/e2e/backoffice/role-permissions--the-no-permission-state-leads-back-to-the-role-home.png)

---

## 4. Clientes y push

El operador ve quién puede recibir un aviso: la columna Push marca **Sí** cuando hay dispositivo. Desde ahí puede editar. El asesor ve la misma lista en solo lectura.

![Directorio del operador](files/e2e/backoffice/clientes-operador--the-operator-sees-who-can-receive-push-and-can-edit.png)

![Clientes en solo lectura para el asesor](files/e2e/backoffice/clientes-operador--the-advisor-keeps-a-read-only-clientes.png)

---

## 5. Cómo cotizar para un cliente

En **Cotizaciones** el asesor arma la prima: datos de la persona, ramo, valor, marca y modelo. **Calcular prima** muestra la oferta en firme, con prima neta, expedición y vigencia, y **Continuar a emisión**.

![Oferta calculada por el asesor](files/e2e/web/advisor-quote--request-and-view-an-offer.png)

Si los datos del riesgo no sirven, la misma ficha no presenta una oferta válida.

![Datos de riesgo inválidos](files/e2e/web/advisor-quote--invalid-risk-data.png)

La oferta de vida hipotecario que ve el asesor es la misma oferta interna del cliente.

![Oferta hipotecaria del asesor](files/e2e/web/advisor-mortgage-offer--same-internal-offer.png)

Si la firma de la emisión falla, el asesor permanece en el flujo y ve el fallo, sin una póliza nueva.

![Firma fallida](files/e2e/web/advisor-signature--the-signature-fails.png)

---

## 6. Cómo renovar, modificar o cancelar

En **Pólizas** buscas por número. Una póliza vigente ofrece **Renovar**, **Cancelar póliza** y **Modificar coberturas**.

Al renovar, la póliza sigue vigente con una vigencia nueva. La persona asegurada solo consulta el aviso: no ejecuta el comando.

![Póliza vigente, lista para renovar](files/e2e/web/renewal--continuous-coverage.png)

El aviso que ve la persona asegurada está en el [portal web](Manual-Usuario-Producto-Web).

Si la cobertura ya no se puede recuperar por renovación, **Renovar** queda deshabilitado y la salida es emitir una póliza nueva desde Cotizaciones.

![Renovación deshabilitada](files/e2e/web/renewal--policy-no-longer-valid.png)

**Modificar coberturas** ajusta la póliza que ya existe. No crea otro número.

![Ajuste sin reemitir](files/e2e/web/modification--adjustment-without-reissuing.png)

**Cancelar póliza** deja el estado **Cancelada** y el registro: fecha, motivo, operador y devolución estimada. **Renovar** pasa a explicar que hay que emitir una póliza nueva. **Cancelar póliza** queda deshabilitado para no generar una segunda devolución.

![Póliza cancelada](files/e2e/web/cancellation--coverage-withdrawal.png)

![Cancelación ya registrada](files/e2e/web/cancellation--policy-already-cancelled.png)

---

## 7. Prestadores

**Prestadores** es el catálogo del operador. Filtras por país, ramo, ciudad y estado. **Nuevo prestador** crea la ficha. En la fila, **Inactivar** apaga el taller y se puede volver a activar. El asesor abre el catálogo y no puede cambiarlo.

![Catálogo después de crear, editar y reactivar](files/e2e/backoffice/prestadores--the-operator-creates-edits-deactivates-and-reactivates.png)

El filtro de país cambia las ciudades del formulario. Chía con clima y vuelos puede quedar vacío: la tabla lo muestra sin inventar filas.

![Filtro por país](files/e2e/backoffice/prestadores--operator-filters-by-country.png)

![Ciudades según el país](files/e2e/backoffice/prestadores--form-cities-follow-the-country.png)

![Filtro vacío](files/e2e/backoffice/prestadores--chia-with-climate-and-flights-is-an-empty-filter.png)

![El asesor no modifica el catálogo](files/e2e/backoffice/prestadores--the-advisor-cannot-change-the-catalog.png)

---

## 8. Cómo enviar un aviso

**Notificaciones** es del operador. Eliges a todas las personas con dispositivo, o una lista. Escribes título y mensaje, ves la vista previa y **Enviar**. El historial guarda el título enviado. En la corrida el mensaje fue «Mantenimiento» / «El domingo no habrá app».

![Aviso enviado y su historial](files/e2e/backoffice/notificaciones--the-operator-previews-and-sends-a-message-to-everyone.png)

---

## 9. Lo que esta guía no muestra

Estos recorridos todavía no tienen captura:

- Evaluar, aprobar o rechazar un aviso, y el pago de bajo monto.
- Exportar el reporte al regulador o el extracto a la reaseguradora.
- La emisión asistida completa, más allá del fallo de firma que sí se capturó.
