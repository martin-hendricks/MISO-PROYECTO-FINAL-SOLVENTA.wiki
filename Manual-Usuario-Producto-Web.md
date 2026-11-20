# Manual de usuario — Portal web del producto

**Seguros digitales para la persona asegurada — navegador**

Esta guía describe el portal que ya está construido. Cada figura es una captura de ese portal. El [manual del prototipo](Manual-Usuario-Cliente-Web) sigue documentando Figma.

| | Detalle |
| --- | --- |
| **Aplicación** | Solventa — portal web del cliente |
| **Superficie** | Navegador. La barra de destinos se ve en escritorio; a 390 px se abre un menú |
| **Audiencia** | Persona que contrata y consulta sus propios seguros |

Otras guías del producto: [App Android](Manual-Usuario-Producto-Movil) · [Back-office](Manual-Usuario-Producto-Backoffice)

---

## 1. Qué puedes hacer

Desde el portal cotizas, ves la prima, consultas lo que ya tienes y administras tu cuenta. La cartera de otras personas, la renovación, la cancelación y el catálogo de talleres pertenecen al [back-office](Manual-Usuario-Producto-Backoffice).

- Elegir país e idioma antes del alta: Colombia, México, Chile o Perú.
- Crear la cuenta y aceptar el tratamiento de datos en ese momento. Ese permiso no se vuelve a pedir desde Perfil.
- Entrar y moverte por Inicio, Pólizas, Siniestros, Billetera y Perfil.
- Cotizar un dispositivo y ver la oferta en firme, o una oferta ya vencida.
- Seguir una originación de vida hipotecario desde Inicio.
- Consultar un aviso de vencimiento. Renovar, modificar o cancelar la póliza no está en este canal.
- Ver el dinero ya depositado por siniestros pagados.
- Buscar prestadores cerca de ti o junto a un siniestro.

Avisar un siniestro, listar las pólizas como destino propio y emitir en el paso feliz todavía no tienen captura. Esta guía no los presenta como si ya se pudieran recorrer.

---

## 2. Cómo entrar

### 2.1. Idioma y región

En el primer arranque eliges Español · Colombia, México, Chile o Perú. **Continuar** lleva al alta, no a un permiso del navegador.

![Idioma y región en el primer arranque](files/e2e/web/idioma-region--first-launch.png)

Si eliges México, el alta siguiente usa ese formato. Cambiar el idioma desde Perfil, ya con sesión, cierra el diálogo con **Listo** y no te devuelve al registro.

![El cambio desde Perfil no reinicia el alta](files/e2e/web/idioma-region--change-from-perfil-does-not-restart-sign-up.png)

### 2.2. Alta y consentimiento

**Crear cuenta** pide nombre, apellidos, documento, correo, contraseña, ingresos y gastos mensuales. No pide foto ni biometría. Los ingresos tienen que ser mayores que cero; los gastos pueden ser cero. **Ya tengo cuenta** regresa al inicio de sesión.

![Crear cuenta](files/e2e/web/idioma-region--mexico-locale-formats-on-the-channel.png)

Al terminar el alta quedas en **Consentimiento de datos**: autorizas el tratamiento para cotizar y emitir. Puedes marcar **Acepto la política de datos** y pulsar **Autorizar y continuar**, o **Ahora no**.

![Consentimiento al terminar el alta](files/e2e/web/sign-up--sign-up-without-camera.png)

### 2.3. Inicio de sesión

Sin sesión, el portal abre el login: correo, contraseña, **Entrar** y **Crear cuenta**. La pantalla aclara que no hay KYC ni biometría en web.

![Inicio de sesión](files/e2e/web/navigation--a-visitor-without-session-lands-on-login.png)

Con credenciales válidas llegas a Inicio. Si la cuenta aún no tiene productos, lees **Aún no tienes productos** y el botón **Nueva cotización**.

![Inicio después de entrar](files/e2e/web/sign-in--valid-credentials-open-the-customer-home.png)

Una contraseña incorrecta deja el aviso **Correo o contraseña incorrectos.** en la misma vista. Una caída de red también se queda en el login, sin cambiar de página.

![Credenciales incorrectas](files/e2e/web/sign-in--invalid-credentials-stay-on-the-login-view.png)

![Fallo de red](files/e2e/web/sign-in--a-network-failure-stays-on-the-login-view.png)

Quien ya tiene sesión y vuelve a abrir el login no sale del portal: sigue en Inicio.

---

## 3. Cómo moverte

En escritorio la barra muestra **Inicio**, **Pólizas**, **Siniestros**, **Billetera** y **Perfil**. **Nueva cotización** es un botón, no un destino subrayado. **Cerrar sesión** está a la derecha.

![Destinos en escritorio](files/e2e/web/navigation--destinations-on-desktop.png)

A 390 px la misma lista vive en el menú que abre el icono de la izquierda: Inicio, Pólizas, Siniestros, Billetera y Perfil. Cerrarlo no cambia la página en la que estabas.

![Menú a 390 px](files/e2e/web/navigation--hamburger-menu-open.png)

![Inicio a 390 px, con el menú cerrado](files/e2e/web/navigation--hamburger-menu-on-390.png)

En una pantalla anidada, por ejemplo el detalle de una póliza, el destino padre sigue subrayado y **Volver** regresa a la lista, no a Inicio.

![Detalle con Pólizas como destino padre](files/e2e/web/navigation--a-nested-page-keeps-its-parent-destination.png)

Mientras se emite, la barra de destinos no está disponible.

![Emisión sin barra de destinos](files/e2e/web/navigation--issuance-hides-the-navigation.png)

---

## 4. Inicio

Inicio resume lo que ya tienes: póliza vigente, cotización lista para aceptar, vida hipotecario y el siguiente paso de un siniestro. Cada tarjeta nombra el ramo y el estado.

![Tarjetas según el estado de la cuenta](files/e2e/web/home--cards-by-customer-state.png)

**Nueva cotización** permanece en la cabecera aunque ya exista una oferta. Aceptar esa oferta no vuelve a calcular la prima.

![Aceptar no sustituye a Nueva cotización](files/e2e/web/home--the-quote-cta-does-not-replace-accept.png)

---

## 5. Cómo cotizar y ver la oferta

**Nueva cotización** abre el paso 1 de 4. El ramo de ejemplo es **Dispositivo**: valor, marca, modelo y si el equipo tiene más de 12 meses. La prima es el precio del seguro, calculada sobre ese valor. **Cotizar** sigue deshabilitado hasta completar los datos.

![Nueva cotización de dispositivo](files/e2e/web/quote--one-line-of-business.png)

La oferta en firme separa prima neta y expedición, muestra la vigencia y hasta cuándo puedes aceptarla. **Aceptar** sigue; **Ir al inicio** vuelve sin perder la sesión.

![Oferta en firme](files/e2e/web/view-offer--firm-price.png)

Si la oferta ya venció, la misma pantalla lo dice y no deja aceptarla como si siguiera vigente.

![Oferta vencida](files/e2e/web/view-offer--already-expired-offer.png)

---

## 6. Vida hipotecario

Con una originación activa y el consentimiento de perfilamiento, la tarjeta de Inicio abre la oferta: prima y factores. **Aceptar** arranca la emisión. Perfil no inicia este flujo.

![Oferta de vida hipotecario desde Inicio](files/e2e/web/mortgage-life-offer--entry-from-inicio.png)

También puedes llegar eligiendo vida hipotecario en **Nueva cotización**. Si revocas el perfilamiento después de cotizar, la aceptación se detiene en ese consentimiento.

![Vida hipotecario desde Nueva cotización](files/e2e/web/mortgage-from-new-quote--vida-hipotecario-continues-in-the-profiled-offer.png)

![Cotización con el perfilamiento revocado](files/e2e/web/revoked-consent--consent-revoked-after-quoting.png)

---

## 7. Pólizas, avisos y lo que no haces tú

En **Pólizas** abres **Avisos de vencimiento**. Cada fila nombra el ramo, la fecha en que vence y un enlace **Ver póliza**. No hay botón para renovarla.

![Aviso de vencimiento](files/e2e/web/notices--expiry-notice.png)

El detalle de tu póliza muestra coberturas, vigencia y prima. El texto de la prima lo dice: la renovación y los cambios los gestiona tu asesor; aquí solo consultas.

![Detalle que solo se consulta](files/e2e/web/self-service--without-an-advisor.png)

---

## 8. Billetera

**Billetera** es el dinero ya depositado por siniestros pagados, no la lista de pólizas. Con dos depósitos ves el total, el ramo, si el pago fue asistido o automático, el comprobante y la fecha.

![Dos depósitos y el total](files/e2e/web/billetera--deposits-and-total.png)

Sin depósitos, la pantalla explica que un abono aparece cuando Solventa paga.

![Billetera vacía](files/e2e/web/billetera--empty-wallet.png)

Si la lectura falla, ves **No pudimos cargar tu billetera.** y **Reintentar**. No aparece un total en cero. Al reintentar con éxito vuelves a ver los depósitos.

![La billetera no cargó](files/e2e/web/billetera--error-y-reintento.png)

---

## 9. Prestadores

En **Siniestros** abres **Prestadores**. Con la ubicación disponible ves la distancia, el ramo y la ficha del taller: dirección, teléfono, horario y cómo llegar. Puedes filtrar por ramo y por ciudad, o pedir prestadores cerca de un siniestro.

![Prestadores cerca de ti](files/e2e/web/mapa-cliente--near-me-with-a-stubbed-location.png)

Si bloqueas la ubicación, el mapa ofrece las ciudades del catálogo y no muestra distancias. En es-MX esas ciudades son de México. Sin clave de mapa, la lista sigue disponible.

![Ubicación bloqueada](files/e2e/web/mapa-cliente--blocked-location-offers-the-catalog-cities-and-hides-distances.png)

![Ciudades de México](files/e2e/web/mapa-cliente--blocked-location-in-es-mx-offers-mexican-cities.png)

![Lista sin mapa](files/e2e/web/mapa-cliente--missing-map-key-keeps-the-list.png)

Si el siniestro tiene coordenadas, el ramo queda fijo y la distancia se etiqueta desde ese punto. Sin coordenadas, la misma vista ofrece «cerca de mí». El siniestro de otra persona responde que no se encontró.

![Siniestro con ubicación](files/e2e/web/cerca-del-siniestro--geotagged-claim-fixes-the-ramo-and-labels-the-distance.png)

![Siniestro sin ubicación](files/e2e/web/cerca-del-siniestro--a-claim-without-a-geotag-offers-near-me.png)

![Siniestro de otra persona](files/e2e/web/cerca-del-siniestro--another-customer-s-claim-is-not-found.png)

---

## 10. Perfil

Desde Perfil abres idioma y región, y el consentimiento de perfilamiento si alguna vez lo otorgaste. Revocarlo deja el estado en revocado. Si abres el diálogo y cancelas, el consentimiento sigue vigente y Perfil conserva la fecha en que lo diste. Si nunca lo otorgaste, Perfil no lista esa fila.

![Perfilamiento revocado](files/e2e/web/profiling-consent--revoking-the-profiling-consent-from-perfil.png)

![Cancelar deja el consentimiento vigente](files/e2e/web/profiling-consent--cancelling-keeps-the-profiling-consent-in-force.png)

![Perfil sin consentimiento de perfilamiento](files/e2e/web/profiling-consent--no-profiling-consent-to-manage.png)

---

## 11. Lo que esta guía no muestra

Estos recorridos todavía no tienen captura, así que no se ilustran aquí:

- Lista y detalle de pólizas como flujo propio, alta del aviso, evidencia del siniestro y pago automático del cliente.
- Aceptar y emitir en el camino feliz, y la suscripción rechazada en el portal.
- El destino Perfil como hub completo, más allá del idioma y del perfilamiento que sí se capturaron.
