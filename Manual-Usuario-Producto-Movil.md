# Manual de usuario — App Android del producto

**Seguros digitales para la persona asegurada — teléfono**

Esta guía describe la app que ya está construida. Cada figura es una captura de esa app. El [manual del prototipo](Manual-Usuario-Cliente-Movil) sigue documentando Figma.

| | Detalle |
| --- | --- |
| **Aplicación** | Solventa — app Android |
| **Superficie** | Teléfono. Barra inferior: Inicio, Pólizas, Siniestros, Billetera y Perfil |
| **Audiencia** | Persona que contrata y consulta sus propios seguros en el teléfono |

Otras guías del producto: [Portal web](Manual-Usuario-Producto-Web) · [Back-office](Manual-Usuario-Producto-Backoffice)

---

## 1. Qué puedes hacer

La app hace el trabajo del [portal](Manual-Usuario-Producto-Web) y además usa el teléfono: biometría cuando está disponible, prueba de ingresos en el alta, geotiqueta del aviso y confirmación de la prima en el dispositivo.

- Pasar la pantalla de carga y elegir país e idioma.
- Aceptar el tratamiento de datos y crear la cuenta, con ingresos y gastos mensuales.
- Entrar con correo y contraseña si la biometría no está disponible.
- Ver en Inicio la cotización por aceptar, la póliza y los siniestros.
- Revisar la prima y aceptar para emitir, o leer por qué una cotización no sigue.
- Confirmar el pago de la prima sin que la tarjeta quede guardada.
- Reportar un siniestro, adjuntar foto o archivo y ver el aviso recibido.
- Consultar un pago automático y los avisos de vigencia.
- En Perfil, revisar idioma, huella o rostro, permisos y cerrar sesión.

La lista de pólizas, la póliza ya emitida, el mapa de prestadores y la asistencia en sitio no tienen captura. Esta guía no los presenta como si ya se pudieran recorrer.

---

## 2. Cómo empezar

Al abrir la app ves la marca, sin la barra inferior.

![Pantalla de carga](files/e2e/mobile/splash.png)

En el primer uso eliges el país. Colombia queda seleccionado. **Continuar** sigue al consentimiento, no a un permiso de fotos.

![Idioma y región](files/e2e/mobile/idioma-region.png)

El consentimiento de datos es el paso siguiente. El interruptor nace apagado: sin aceptarlo no continúas el alta.

![Consentimiento de datos](files/e2e/mobile/consentimiento.png)

El alta pide correo, tipo y número de documento, contraseña (de 8 a 72 caracteres) e ingresos y gastos mensuales en COP. El ingreso tiene que ser mayor que cero. **Continuar** sigue apagado hasta completar el formulario. Si ya tienes cuenta, **Ya tengo cuenta** abre el ingreso.

![Alta con ingresos y gastos](files/e2e/mobile/registro.png)

Si la biometría no está disponible, entras con correo y contraseña. **Crear cuenta** vuelve al alta. No hay barra inferior en esta vista.

![Ingreso sin biometría](files/e2e/mobile/login.png)

---

## 3. Inicio

Con sesión, Inicio agrupa lo que ya tienes: una cotización por aceptar (COT-1042, Protección de dispositivo) con **Aceptar oferta**, el detalle de POL-88219-CO, un depósito de siniestro y SIN-441. **Nueva cotización** no reemplaza a aceptar. **Reportar siniestro** queda sobre la barra.

La barra inferior tiene cinco destinos: **Inicio**, **Pólizas**, **Siniestros**, **Billetera** y **Perfil**.

![Inicio](files/e2e/mobile/inicio.png)

---

## 4. Oferta, emisión y rechazo

Abrir la oferta muestra la prima, el ramo y hasta cuándo puedes aceptarla. **Aceptar y emitir póliza** sigue. **Ahora no** te deja en Inicio, que sigue seleccionado.

![Revisar el precio](files/e2e/mobile/ver-oferta.png)

Mientras se emite lees el paso 3 de 4. No hay salida ni barra: el cobro y la firma ocurren ahí.

![Emitiendo la póliza](files/e2e/mobile/emision.png)

Antes de cobrar, confirmas la prima. El número que escribes no se envía ni se guarda: se descarta al confirmar.

![Confirmación de la prima](files/e2e/mobile/confirmacion-tarjeta.png)

Si la suscripción rechaza el riesgo, ves el motivo y vuelves a Inicio. No aparece un número de póliza.

![Suscripción rechazada](files/e2e/mobile/suscripcion-rechazada.png)

Una cotización que el motor no convierte en oferta deja la frase del servidor en el formulario. No se abre una oferta.

![Cotización que no sigue](files/e2e/mobile/cotizacion-rechazada.png)

La vida hipotecario llega desde Inicio, no desde Perfil. La oferta muestra la prima mensual y la cobertura.

![Oferta de vida hipotecario](files/e2e/mobile/oferta-hipotecario.png)

---

## 5. Avisos de la póliza

El aviso de vencimiento dice hasta cuándo sigue la cobertura y que la renovación la confirma un operador. No hay un botón **Renovar**. El de renovación confirma que la póliza sigue vigente y que el comando lo ejecuta el operador: aquí solo consultas.

![Aviso de vencimiento](files/e2e/mobile/aviso-vencimiento.png)

![Aviso de renovación](files/e2e/mobile/aviso-renovacion.png)

---

## 6. Cómo reportar un siniestro

**Reportar siniestro** pide la póliza vigente, la fecha, una descripción corta y, si quieres, el lugar. **Geotiquetar** nace apagado: la ubicación solo se adjunta si lo enciendes. **Continuar a evidencia** sigue. **Cancelar** vuelve atrás. Siniestros queda seleccionado en la barra.

![Aviso de siniestro](files/e2e/mobile/aviso-siniestro.png)

La pantalla siguiente pide foto, video o archivo del daño, según el ramo. **Enviar aviso** permanece apagado mientras no haya archivos. Después de enviarlo, el aviso recibido nombra el caso y el estado.

![Fotos y archivos del aviso](files/e2e/mobile/evidencia-siniestro.png)

![Aviso recibido](files/e2e/mobile/aviso-recibido.png)

El pago automático es otro aviso, no el cobro de la prima. Muestra el ramo, la póliza y el monto depositado. Desde ahí vuelves a siniestros, abres la billetera o descargas el comprobante.

![Pago automático](files/e2e/mobile/parametrico.png)

---

## 7. Perfil

Perfil muestra el idioma aplicado (Español · Colombia · es-CO · COP), el interruptor de huella o rostro, y el estado de ubicación, cámara y fotos. Si otorgaste el perfilamiento de vida hipotecario, ves la fecha. **Cerrar sesión** pide confirmación: cancelar te deja en Perfil con la barra visible.

![Perfil](files/e2e/mobile/perfil-sesion.png)

---

## 8. Lo que esta guía no muestra

Estas pantallas todavía no tienen captura:

- Lista y detalle de pólizas.
- La póliza recién emitida.
- Prestadores cerca de ti y asistencia en sitio.
