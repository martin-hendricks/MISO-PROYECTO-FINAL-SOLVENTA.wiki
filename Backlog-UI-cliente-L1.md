# 📋 Backlog UI · Cliente asegurado (L1)

Historias de **canal** para construir las vistas del cliente asegurado en **Android** y **web**. No reescribe [Backlog-refinado-semana-3.md](Backlog-refinado-semana-3.md). Los ids nuevos continúan después de **HU-92** ([HUs L1 — sesión y cotización](HUs-l1-sesion-y-cotizacion-in-app.md)).

**Rol:** cliente asegurado final (PDF §5.2) para las HU **nuevas** (HU-93+). El Gherkin de historias **ya existentes** de Semana 3 incluye también portal **asesor**, back-office **operador**, mockups y `post-mvp` (sin frames Figma L1).

**Gherkin:** `# language: es` (Cucumber web / Compose UI Test móvil). Keywords `Dado` / `Cuando` / `Entonces` = Given / When / Then de la [estrategia de pruebas](Estrategia-de-pruebas#42-framework-para-el-componente-web).

No se crean tickets Jira en este documento.

## Fuentes

| Artefacto | Qué aporta |
| --- | --- |
| [Solventa — Navegación por rol y canal](https://lucid.app/lucidchart/21e26450-b8a6-44b3-814a-038e61a1fa5d/edit) | Swimlanes L1–L5, navegación Android/web, handoffs, **Falta UI** de asesor/operador |
| [Solventa — Design System](https://www.figma.com/design/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?node-id=1-122) | Prototipo móvil (390). Play: [Splash](https://www.figma.com/proto/i1gPKcr57WER11B8lDM8fz/Solventa-%E2%80%94-Design-System?page-id=1-122&node-id=4-3&starting-point-node-id=4-3) |
| [Solventa — Web Customer Experience](https://www.figma.com/design/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?node-id=1-5) | Prototipo web (1440 / 768 / 390). Play: [Login 1440](https://www.figma.com/proto/07wURlQHlfUpAGMWcBgOBq/Solventa-%E2%80%94-Web-Customer-Experience?page-id=1-5&node-id=4-15&starting-point-node-id=4-15) |
| [Solventa — Mobile Navigation Map](https://www.figma.com/design/8nbXOjX41qyJsbxfmn5rsG/Solventa-%E2%80%94-Mobile-Navigation-Map--L1---gaps-?node-id=0-1) | Grafo + gaps G-02…G-10 |
| [Prototipo web/móvil](Prototipo-web-movil) | Shell A–E, i18n, JIT |

## Convención

Igual que Semana 3: `HU-#` · Summary `HU - #. {Name}` · SP Fibonacci 1·2·3·5·8 · ola 3 (`mvp`) salvo lo marcado `post-mvp`. Cada historia lleva **al menos un label de plataforma** (`web` / `mobile`) y `mvp`.

Gherkin cubre **la vista**. El núcleo (prima, póliza, siniestroId) ya está en S3; aquí no se duplica el motor.

## Navegación L1 (Android y web)

```
Pre-login   Splash (Android) → Idioma y región → Onboarding | Login → Consentimiento → Inicio
Post-login  Inicio | Pólizas | Siniestros | Perfil
            CTA Nueva cotización (no es un quinto destino)
```

| Shell | Pantallas | Android | Web |
| --- | --- | --- | --- |
| A Pre-login | splash, idioma-region, onboarding/registro, login, consentimiento (alta) | NavigationBar oculta | TopNav oculta; split 1440 / stacked 390 |
| B Destino raíz | Inicio, lista-polizas, lista-siniestros, hub-perfil | BottomNav, este tab | TopNav / hamburger 390, este destino subrayado |
| C Anidada | cotización, oferta, detalle, avisos, reportar, evidencia, paramétrico, hipotecario, rechazo | BottomNav del **tab padre** | TopNav del **padre**. ← Volver |
| D / E | emisión · póliza emitida | Nav oculta | Nav oculta |

## Matriz vista ↔ backlog S3

Estado: **cubre** = se puede construir con la HU de S3/L1; **Gherkin aquí** = la HU existe pero no tenía escenarios; **nueva** = hay que agregar HU; **post-mvp** = no se construye en L1; **Falta UI** = otro rol.

| Slug Figma | Canal | Vista | HU S3 / L1 | Estado |
| --- | --- | --- | --- | --- |
| splash-solventa | mobile | Splash | — | **nueva HU-95** |
| idioma-region / idioma-region-mx | ambos | Primer arranque + overlay Perfil | PL-01 (experimento, no HU de producto) | **nueva HU-94** |
| onboarding | mobile | Registro con documento/foto | [HU-45](Backlog-refinado-semana-3.md) | cubre · Gherkin aquí |
| registro | web | Crear cuenta (sin cámara) | HU-45 es móvil | **nueva HU-102** |
| login / login-error | mobile | Ingresar | [HU-90](HUs-l1-sesion-y-cotizacion-in-app.md) | cubre · Gherkin aquí |
| login | web | Ingresar (misma cuenta) | HU-90 es `mobile` | **nueva HU-103** |
| consentimiento-datos | ambos | Alta habeas data | [HU-46](Backlog-refinado-semana-3.md) | cubre · Gherkin aquí |
| inicio | ambos | Destino Inicio (cards + CTA) | [HU-44](Backlog-refinado-semana-3.md) es mockup | **nueva HU-96** |
| *(navegación)* | ambos | 4 destinos: Android BottomNav / web TopNav | [HU-8](Backlog-refinado-semana-3.md) es portal **asesor/socio** | **nueva HU-93** |
| nueva-cotizacion | mobile | Cotización in-app | [HU-92](HUs-l1-sesion-y-cotizacion-in-app.md) | cubre · Gherkin aquí |
| nueva-cotizacion | web | Mismo formulario, CTA header | HU-92 es `mobile` | **nueva HU-104** |
| ver-oferta | ambos | Precio firme | [HU-11](Backlog-refinado-semana-3.md) / [HU-7](Backlog-refinado-semana-3.md) | cubre · Gherkin aquí |
| emision-progreso / poliza-emitida | ambos | Aceptar → póliza | [HU-20](Backlog-refinado-semana-3.md) | cubre · Gherkin aquí |
| suscripcion-rechazada | ambos | Motivo de rechazo | [HU-13](Backlog-refinado-semana-3.md) es **core**, sin UI | **nueva HU-99** |
| lista-polizas | ambos | Billetera | [HU-47](Backlog-refinado-semana-3.md) | cubre · Gherkin aquí |
| detalle-poliza | ambos | Coberturas y vigencia | [HU-18](Backlog-refinado-semana-3.md) | cubre · Gherkin aquí |
| aviso-vencimiento | ambos | Lectura | [HU-64](Backlog-refinado-semana-3.md) | cubre · Gherkin aquí |
| aviso-renovacion | ambos | Lectura | [HU-65](Backlog-refinado-semana-3.md) | cubre · Gherkin aquí |
| lista-siniestros | ambos | Destino + chips de estado | [HU-31](Backlog-refinado-semana-3.md) | cubre · Gherkin aquí |
| aviso-siniestro | ambos | Formulario | [HU-22](Backlog-refinado-semana-3.md) | cubre · Gherkin aquí |
| evidencia-siniestro | mobile | Cámara + geo JIT | [HU-23](Backlog-refinado-semana-3.md)–[HU-25](Backlog-refinado-semana-3.md) | cubre · Gherkin aquí |
| evidencia-siniestro | web | Dropzone + geo del navegador | HU-23/24 son cámara/GPS Android | **nueva HU-100** |
| permiso-camara / permiso-fotos | mobile | Rationale + diálogo SO | Empotrado en HU-23, sin vista | **nueva HU-101** |
| evidencia-geo-denegada / evidencia-camara-denegada | mobile | Misma ruta, otro estado | HU-24 / HU-23 | Gherkin en HU-101 / HU-24 |
| confirmacion-siniestro | ambos | Aviso recibido (G-02 cerrado en Figma) | No está en S3 | **nueva HU-97** |
| detalle-siniestro | ambos | Ver avance (G-03 **sigue missing** en el mapa) | HU-31 es la **lista** | **nueva HU-98** |
| parametrico | mobile | Resumen pago | [HU-36](Backlog-refinado-semana-3.md) | cubre · Gherkin aquí |
| parametrico | web | Misma lectura cliente | [HU-37](Backlog-refinado-semana-3.md) | cubre · Gherkin aquí |
| consentimiento-hipotecario | ambos | Desde **Inicio**, nunca Perfil | [HU-53](Backlog-refinado-semana-3.md) | cubre · Gherkin aquí |
| oferta-hipotecario | mobile | Oferta + banner degradación | [HU-57](Backlog-refinado-semana-3.md) / [HU-56](Backlog-refinado-semana-3.md) | cubre · Gherkin aquí |
| oferta-hipotecario | web | Misma oferta cliente | [HU-58](Backlog-refinado-semana-3.md) es **asesor** (Falta UI) | **nueva HU-105** |
| hub-perfil | mobile | Hub + sheets Close | [HU-91](HUs-l1-sesion-y-cotizacion-in-app.md) | cubre · Gherkin aquí |
| hub-perfil | web | Hub + **diálogos** Close | HU-91 es `mobile` | **nueva HU-106** |
| nav-menu / 390 | web | Hamburger | Parte de HU-93 | Gherkin en HU-93 |
| centro-notificaciones (G-05) | — | Campana | Fuera de L1 (Lucid) | no se construye |
| mapa-asistencia (G-07) | mobile | Mapa | [HU-39](Backlog-refinado-semana-3.md)–[HU-41](Backlog-refinado-semana-3.md) | `post-mvp` |
| billetera-offline (G-08) | mobile | Sin red | [HU-51](Backlog-refinado-semana-3.md)–[HU-52](Backlog-refinado-semana-3.md) | `post-mvp` |
| escaner-documentos (G-09) | mobile | Scan | [HU-42](Backlog-refinado-semana-3.md) | `post-mvp` |
| config-biometria (G-10) | mobile | Huella/rostro | [HU-48](Backlog-refinado-semana-3.md)–[HU-50](Backlog-refinado-semana-3.md) | `post-mvp` |

**Falta UI (no L1, no este backlog):** shell asesor HU-8/HU-10/HU-19, cola operador HU-26–29, renovar/modificar/cancelar HU-59–63, checkout del socio HU-11 embebido, originación banco.

## Historias nuevas (HU-93–HU-106)

Ola **3**, labels `mvp`. Total **38 SP**.

<div style="font-size: 85%">

| ID | Summary | Como, quiero, para | §5.1 | Labels | SP |
| --- | --- | --- | ---: | --- | ---: |
| **HU-93** | HU - 93. Shell de navegación cliente (4 destinos) | Como cliente, quiero Inicio / Pólizas / Siniestros / Perfil en Android y web, para recorrer el producto sin un quinto destino ni el portal del asesor. | — | `web` `mobile` `mvp` | 5 |
| **HU-94** | HU - 94. Idioma y región | Como cliente, quiero elegir es-CO / es-MX / es-CL / es-PE al primer arranque y luego en Perfil, para ver moneda y fecha en el canal. | — | `web` `mobile` `mvp` | 3 |
| **HU-95** | HU - 95. Splash de primer arranque | Como cliente en Android, quiero un splash de marca antes de idioma o login, para reconocer Solventa sin pedir permisos. | — | `mobile` `mvp` | 2 |
| **HU-96** | HU - 96. Inicio del cliente | Como cliente con sesión, quiero un Inicio con oferta vigente, póliza, siniestro en curso, vida hipotecario y CTA de cotización, para actuar sin buscar en otros tabs. | 1–6 | `web` `mobile` `mvp` | 3 |
| **HU-97** | HU - 97. Confirmación de aviso de siniestro | Como cliente, quiero ver que el aviso quedó recibido con `siniestroId`, para no repetir el reporte. | 3 | `web` `mobile` `mvp` | 2 |
| **HU-98** | HU - 98. Detalle de siniestro (avance) | Como cliente, quiero abrir un siniestro y ver estado, evidencia y trazas, para conocer el avance sin llamar a soporte (HA-08). | 3 | `web` `mobile` `mvp` | 3 |
| **HU-99** | HU - 99. UI de suscripción rechazada | Como cliente, quiero ver el motivo de rechazo en pantalla y volver a Inicio, para entender por qué no se emitió. | 2 | `web` `mobile` `mvp` | 2 |
| **HU-100** | HU - 100. Evidencia web (archivo y geo del navegador) | Como cliente en escritorio, quiero adjuntar un archivo y opcionalmente la ubicación del navegador, para evidenciar el aviso sin cámara Android. | 3 | `web` `mvp` | 3 |
| **HU-101** | HU - 101. Permisos JIT de cámara y fotos | Como cliente en Android, quiero el permiso de cámara o fotos en el momento de evidenciar, para no otorgarlo en splash. | 3 | `mobile` `mvp` | 3 |
| **HU-102** | HU - 102. Registro web | Como nuevo cliente en el navegador, quiero crear cuenta con datos y documento (sin foto de cámara), para asociar una póliza sin oficina. | — | `web` `mvp` | 3 |
| **HU-103** | HU - 103. Login web (misma cuenta) | Como cliente con cuenta, quiero ingresar en el portal con correo y contraseña, para abrir Inicio web sin repetir registro. | — | `web` `mvp` | 3 |
| **HU-104** | HU - 104. Cotización in-app web | Como cliente en el portal, quiero pedir precio del ramo único desde el CTA del header, para cotizar sin el canal del socio. | 1 | `web` `mvp` | 3 |
| **HU-105** | HU - 105. Oferta vida hipotecario web (cliente) | Como cliente en originación, quiero ver la oferta que armó Solventa en el portal, para decidir sin el portal del asesor. | 5 | `web` `mvp` | 3 |
| **HU-106** | HU - 106. Hub Perfil web (diálogos) | Como cliente en escritorio, quiero Perfil con diálogos Close (idioma, consentimiento, logout), para no empujar onboarding ni hipotecario. | — | `web` `mvp` | 3 |

</div>

Dependencias: HU-93 → HU-96; HU-95 → HU-94 → HU-102/HU-45 y HU-103/HU-90; HU-97 después de HU-22 y HU-100/HU-23; HU-98 después de HU-31; HU-99 después de HU-20; HU-104 reutiliza HU-3/HU-6/HU-7 como HU-92; HU-105 reutiliza HU-53/HU-56; HU-106 reutiliza HU-46.

---

### HU-93 · Shell de navegación cliente (4 destinos)

**Como** cliente, **quiero** Inicio / Pólizas / Siniestros / Perfil en Android y web, **para** recorrer el producto sin un quinto destino ni el portal del asesor.

**Navegación:** Android `NavigationBar` (Inicio · Pólizas · Siniestros · Perfil). Web TopNav texto (1440/768) o hamburger `nav-menu / 390`. CTA **Nueva cotización** no es destino. Seleccionado = secondary-container / subrayado; no enfatizar Siniestros de forma permanente.

```gherkin
# language: es
Característica: Shell de cuatro destinos del cliente
  Escenario: Tabs raíz en Android
    Dado que el cliente tiene sesión
    Cuando abre la app
    Entonces ve NavigationBar con Inicio, Pólizas, Siniestros y Perfil
    Y no ve campana de notificaciones ni un quinto tab

  Escenario: Destinos en web escritorio
    Dado que el cliente tiene sesión en canvas 1440
    Entonces el TopNav muestra Inicio, Pólizas, Siniestros y Perfil como texto
    Y "Nueva cotización" es un botón filled, no un destino subrayable

  Escenario: Hamburger en web 390
    Dado que el cliente está en canvas 390
    Cuando abre el menú
    Entonces ve nav-menu / 390 con los mismos cuatro destinos
    Y cerrar el overlay no cambia de página

  Escenario: Anidada conserva el padre
    Dado que el cliente está en Detalle de póliza
    Entonces el destino Pólizas permanece seleccionado
    Y "Volver" regresa a la lista, no a Inicio

  Escenario: Emisión oculta la navegación
    Dado que el cliente aceptó una oferta vigente
    Cuando está en Emitiendo o Póliza emitida
    Entonces no puede cambiar de tab (Android) ni de destino (web)
```

**Fuera:** HU-8 (asesor/socio). Open Finance / Risk Analysis.

---

### HU-94 · Idioma y región

**Como** cliente, **quiero** elegir `es-CO` / `es-MX` / `es-CL` / `es-PE` al primer arranque y luego en Perfil, **para** ver moneda y fecha en el canal.

El **núcleo** solo recibe prima y código de moneda. Formato en el canal (PL-01). Seleccionado = borde + check + texto, no solo color.

```gherkin
# language: es
Característica: Idioma y región
  Escenario: Primer arranque
    Dado que el cliente abre Solventa por primera vez
    Cuando llega a idioma-region
    Entonces puede elegir Español · Colombia, México, Chile o Perú
    Y Continuar sigue a onboarding o registro, no a splash de permisos

  Escenario: Locale México formatea en el canal
    Dado que el cliente elige Español · México
    Entonces una prima de ejemplo se muestra como $1,234.56 MXN
    Y la fecha de ejemplo es 09/07/2026

  Escenario: Cambio desde Perfil no reinicia el alta
    Dado que el cliente tiene sesión
    Cuando abre Idioma y región desde Perfil
    Entonces el overlay o diálogo se cierra con Listo
    Y no navega a onboarding ni a consentimiento de alta
```

**Fuera:** traducir el núcleo; locales fuera de LatAm.

---

### HU-95 · Splash de primer arranque

**Como** cliente en Android, **quiero** un splash de marca antes de idioma o login, **para** reconocer Solventa sin pedir permisos.

```gherkin
# language: es
Característica: Splash Android
  Escenario: Marca sin permisos
    Dado que el cliente instala la app
    Cuando abre Solventa
    Entonces ve splash-solventa (wordmark, sin NavigationBar)
    Y no se pide cámara, fotos ni GPS

  Escenario: Encadenamiento
    Dado el splash
    Cuando termina el arranque
    Entonces si es primer uso va a idioma-region
    Y si ya tiene cuenta puede ir a login (HU-90)
```

**Fuera:** splash web (el portal arranca en login).

---

### HU-96 · Inicio del cliente

**Como** cliente con sesión, **quiero** un Inicio con oferta vigente, póliza, siniestro en curso, vida hipotecario y CTA de cotización, **para** actuar sin buscar en otros tabs.

```gherkin
# language: es
Característica: Inicio del cliente
  Escenario: Cards según estado
    Dado que el cliente tiene sesión
    Cuando abre Inicio
    Entonces ve la card de oferta vigente si hay cotizacionId reconsultable
    Y ve atajo a Detalle de póliza si hay póliza vigente
    Y ve atajo a siniestro en curso si hay caso
    Y ve card Vida Crediticia si hay originación (nunca desde Perfil)

  Escenario: CTA cotización no reemplaza Aceptar
    Dado una oferta vigente en Inicio
    Entonces "Nueva cotización" está debajo de Aceptar oferta
    Y Aceptar dispara emisión (HU-20), no un recálculo
```

**Fuera:** tableros KPI de socio; HU-44 como único entregable (el mockup no sustituye esta vista).

---

### HU-97 · Confirmación de aviso de siniestro

**Como** cliente, **quiero** ver que el aviso quedó recibido con `siniestroId`, **para** no repetir el reporte.

Cierra G-02 del mapa de navegación. Figma: `confirmacion-siniestro`.

```gherkin
# language: es
Característica: Confirmación de aviso
  Escenario: Aviso recibido
    Dado que el cliente envió formulario y evidencia
    Cuando el núcleo persiste el aviso
    Entonces ve "Aviso recibido" con siniestroId
    Y un CTA lo lleva a Mis siniestros
    Y otro CTA puede ir a Inicio
    Y el tab Siniestros permanece seleccionado
```

**Fuera:** decisión del operador (HU-27).

---

### HU-98 · Detalle de siniestro (avance)

**Como** cliente, **quiero** abrir un siniestro y ver estado, evidencia y trazas, **para** conocer el avance sin llamar a soporte.

Cierra G-03 (**sigue missing** en el mapa Figma: hay que **construir** la vista). Lectura HA-08 / [HU-30](Backlog-refinado-semana-3.md) / [HU-31](Backlog-refinado-semana-3.md).

```gherkin
# language: es
Característica: Detalle de siniestro
  Escenario: Ver avance desde la lista
    Dado que el cliente tiene un siniestro en curso
    Cuando toca la fila en Mis siniestros
    Entonces ve detalle-siniestro con estado vigente (recibido / en evaluación / decidido / enrutado / pagado)
    Y ve la evidencia que adjuntó
    Y no puede aprobar, rechazar ni pagar (eso es operador)

  Escenario: Paramétrico abre resumen, no este detalle
    Dado un pago paramétrico
    Cuando el cliente abre ese caso
    Entonces ve parametrico (HU-36 / HU-37), no el formulario de aviso
```

**Fuera:** cola back-office HU-26.

---

### HU-99 · UI de suscripción rechazada

**Como** cliente, **quiero** ver el motivo de rechazo en pantalla y volver a Inicio, **para** entender por qué no se emitió.

[HU-13](Backlog-refinado-semana-3.md) decide en el núcleo; esta HU es la vista `suscripcion-rechazada`. Tab padre: Inicio.

```gherkin
# language: es
Característica: Suscripción rechazada
  Escenario: Motivo visible
    Dado que el cliente aceptó una oferta
    Cuando el núcleo rechaza el riesgo
    Entonces ve suscripcion-rechazada con el motivo persistido
    Y puede volver a Inicio
    Y no ve número de póliza vigente
```

---

### HU-100 · Evidencia web (archivo y geo del navegador)

**Como** cliente en escritorio, **quiero** adjuntar un archivo y opcionalmente la ubicación del navegador, **para** evidenciar el aviso sin cámara Android.

```gherkin
# language: es
Característica: Evidencia en web
  Escenario: Dropzone
    Dado que el cliente está en evidencia-siniestro web
    Cuando adjunta un archivo
    Entonces el aviso puede enviarse con esa evidencia

  Escenario: Geo opcional del navegador
    Dado el dropzone
    Cuando elige "Usar ubicación del navegador" y permite
    Entonces se guarda una coordenada
    Y si bloquea, el aviso sigue sin geoetiqueta
```

**Fuera:** diálogo de permiso Android; HU-23 cámara.

---

### HU-101 · Permisos JIT de cámara y fotos

**Como** cliente en Android, **quiero** el permiso de cámara o fotos en el momento de evidenciar, **para** no otorgarlo en splash.

PDF §5.2. Estados denegados = **misma ruta** `evidencia-siniestro`, otra UI (`evidencia-geo-denegada`, `evidencia-camara-denegada`).

```gherkin
# language: es
Característica: Permisos JIT de evidencia
  Escenario: Cámara en el momento de uso
    Dado que el cliente continúa a evidencia
    Y no ha otorgado cámara
    Cuando Android muestra el diálogo
    Entonces si permite, captura una foto (HU-23)
    Y si niega, puede usar galería (permiso-fotos) o seguir sin foto de cámara

  Escenario: GPS al geoetiquetar
    Dado una foto capturada
    Cuando hay GPS
    Entonces se pide ubicación JIT (HU-24)
    Y "No permitir" abre evidencia-geo-denegada
    Y el aviso se puede enviar igual

  Escenario: Perfil no dispara el flujo de siniestro
    Dado el hub Perfil
    Cuando abre el sheet de Cámara o Fotos
    Entonces Close vuelve al hub
    Y no navega a evidencia-siniestro
```

---

### HU-102 · Registro web

**Como** nuevo cliente en el navegador, **quiero** crear cuenta con datos y documento (sin foto de cámara), **para** asociar una póliza sin oficina.

Paridad de [HU-45](Backlog-refinado-semana-3.md) en web. Figma: `registro`. Shell A.

```gherkin
# language: es
Característica: Registro web
  Escenario: Alta sin cámara
    Dado idioma-region o "Crear cuenta" desde login
    Cuando completa nombre, documento, correo y contraseña
    Entonces continúa a consentimiento-datos (HU-46)
    Y no se pide foto del documento ni biometría

  Escenario: Ya tengo cuenta
    Dado registro
    Cuando elige ingresar
    Entonces va a login web (HU-103)
```

---

### HU-103 · Login web (misma cuenta)

**Como** cliente con cuenta, **quiero** ingresar en el portal con correo y contraseña, **para** abrir Inicio web sin repetir registro.

Paridad de [HU-90](HUs-l1-sesion-y-cotizacion-in-app.md). JWT `ms-identidad`; BFF web [HU-74](Backlog-refinado-semana-3.md).

```gherkin
# language: es
Característica: Login web
  Escenario: Credenciales válidas
    Dado una cuenta existente
    Cuando ingresa correo y contraseña
    Entonces abre Inicio con TopNav
    Y no corre AML/KYC ni biometría

  Escenario: Error en la misma vista
    Dado credenciales inválidas o fallo de red
    Entonces ve banner o inline en login
    Y no navega a una ruta login-error
```

---

### HU-104 · Cotización in-app web

**Como** cliente en el portal, **quiero** pedir precio del ramo único desde el CTA del header, **para** cotizar sin el canal del socio.

Paridad de [HU-92](HUs-l1-sesion-y-cotizacion-in-app.md). Mismo núcleo HU-3 → HU-6 → HU-7. Destino padre: Inicio.

```gherkin
# language: es
Característica: Cotización in-app web
  Escenario: Un ramo
    Dado el cliente en Inicio o el CTA del header
    Cuando abre nueva-cotizacion
    Entonces el producto está bloqueado en Protección de dispositivo
    Y Cotizar navega a ver-oferta con prima y venceEn
    Y Cancelar vuelve a Inicio
```

**Fuera:** catálogo de seis ramos; checkout del socio.

---

### HU-105 · Oferta vida hipotecario web (cliente)

**Como** cliente en originación, **quiero** ver la oferta que armó Solventa en el portal, **para** decidir sin el portal del asesor.

[HU-58](Backlog-refinado-semana-3.md) es asesor (Falta UI). Esta HU es la card **Vida Crediticia** en Inicio web.

```gherkin
# language: es
Característica: Oferta hipotecario web cliente
  Escenario: Entrada desde Inicio
    Dado originación activa y consentimiento HU-53
    Cuando el cliente abre la card Vida Crediticia
    Entonces ve oferta-hipotecario con prima y factores internos
    Y si el stub falló, ve el banner de degradación (HU-56)
    Y Aceptar entra a emisión (HU-20)
    Y Perfil no inicia este flujo
```

---

### HU-106 · Hub Perfil web (diálogos)

**Como** cliente en escritorio, **quiero** Perfil con diálogos Close (idioma, consentimiento, logout), **para** no empujar onboarding ni hipotecario.

Paridad de [HU-91](HUs-l1-sesion-y-cotizacion-in-app.md) con **diálogos**, no bottom sheets.

```gherkin
# language: es
Característica: Hub Perfil web
  Escenario: Destino Perfil
    Dado sesión
    Cuando abre Perfil
    Entonces ve identidad (nombre y documento) sin editar KYC
    Y las filas abren diálogos que se cierran con Listo / Revocar / Entendido
    Y Cerrar sesión con confirmación vuelve a login
    Y no hay Renovar / Modificar / Cancelar
```

---

## Gherkin de historias existentes (S3 / L1)

Las HU de producto no cambian. Gherkin del **cliente L1** amarra Figma. Gherkin de **asesor, operador, mockups y post-mvp** describe el portal que Semana 3 ya pidió (Lucid: Falta UI; no hay frames L1).

| HU existente | Canal S3 | ¿Gherkin aquí? | Nota |
| --- | --- | --- | --- |
| HU-11 | `mobile` | sí | Ver oferta (también web cliente) |
| HU-18 | `web` `mobile` | sí | Junto con HU-47 |
| HU-20 | `mobile` | sí | Emisión; web cliente reutiliza la misma vista |
| HU-22 | `mobile` | sí | Formulario; web usa la misma HU + evidencia HU-100 |
| HU-23 | `mobile` | sí | |
| HU-24 | `mobile` | sí | Escenario propio debajo |
| HU-25 | `mobile` | sí | |
| HU-31 | `mobile` | sí | Lista; detalle es HU-98 (nueva) |
| HU-35 | `mobile` | sí | Aviso de pago paramétrico (in-app) |
| HU-36 | `mobile` | sí | Vista resumen |
| HU-37 | `web` | sí | Junto con HU-36 |
| HU-45 | `mobile` | sí | |
| HU-46 | `mobile` | sí | Alta y revocar; web alta comparte la vista |
| HU-47 | `mobile` | sí | Lista billetera |
| HU-53 | `core` `api` | sí | UI de consentimiento; junto con HU-57 |
| HU-57 | `mobile` | sí | |
| HU-64 | `mobile` | sí | Lectura; web cliente misma vista |
| HU-65 | `mobile` | sí | |
| HU-90 | `mobile` | sí | [L1](HUs-l1-sesion-y-cotizacion-in-app.md) |
| HU-91 | `mobile` | sí | L1 |
| HU-92 | `mobile` | sí | L1 |
| HU-8, HU-10, HU-19, HU-58 | `web` | sí | UI **asesor** (sin Figma L1) |
| HU-9, HU-44 | `web` / `mobile` | sí | Mockups de validación |
| HU-26–HU-29, HU-59–HU-63 | `web` | sí | UI **operador** (sin Figma L1) |
| HU-21, HU-38–HU-43, HU-48–HU-52, HU-66 | varios | sí | `post-mvp` |

### HU-90 · Login móvil

```gherkin
# language: es
Característica: Login Android
  Escenario: Ingreso
    Dado Splash o Onboarding "Ya tengo cuenta"
    Cuando ingresa correo y contraseña válidos
    Entonces abre Inicio con NavigationBar
    Y no hay foto de documento ni biometría

  Escenario: Error en la misma pantalla
    Dado credenciales inválidas
    Entonces login-error es un estado de login, no una ruta
```

### HU-91 · Hub Perfil móvil

```gherkin
# language: es
Característica: Hub Perfil Android
  Escenario: Sheets Close
    Dado el tab Perfil seleccionado
    Cuando abre Idioma, Consentimiento o permisos
    Entonces un bottom sheet cubre el hub
    Y Close no empuja NavHost a onboarding ni a hipotecario

  Escenario: Cerrar sesión
    Cuando confirma Cerrar sesión
    Entonces vuelve a Splash o Login
    Y no queda NavigationBar residual
```

### HU-92 · Cotización in-app móvil

```gherkin
# language: es
Característica: Cotización in-app Android
  Escenario: Cotizar un ramo
    Dado Inicio y CTA debajo de la oferta vigente
    Cuando envía valor, marca/modelo y antigüedad
    Entonces ve progreso en nueva-cotizacion
    Y el éxito navega a ver-oferta (HU-11 / HU-7)
```

### HU-11 · Ver oferta

```gherkin
# language: es
Característica: Ver oferta
  Escenario: Precio firme
    Dado un cotizacionId vigente
    Cuando el cliente abre ver-oferta
    Entonces ve prima, moneda y venceEn
    Y reconsultar no recalcula (HU-7)
    Y Aceptar dispara HU-20
```

### HU-20 · Aceptar y póliza

```gherkin
# language: es
Característica: Emisión en el cliente
  Escenario: Feliz
    Dado una oferta vigente no usada
    Cuando el cliente acepta
    Entonces ve emision-progreso sin nav
    Y al éxito ve poliza-emitida con número y vigencia
    Y "Ver mi póliza" abre detalle-poliza
    Y "Ir al inicio" abre Inicio
```

### HU-45 · Onboarding móvil

```gherkin
# language: es
Característica: Registro Android
  Escenario: Datos y documento
    Dado idioma-region Continuar
    Cuando completa datos, documento, contraseña y foto de una cara
    Entonces continúa a consentimiento-datos
    Y "Ya tengo cuenta" va a login (HU-90)
```

### HU-46 · Consentimiento de datos

```gherkin
# language: es
Característica: Consentimiento habeas data
  Escenario: Alta
    Dado registro u onboarding
    Cuando otorga tratamiento de datos
    Entonces llega a Inicio
    Y la marca queda auditable (HA-21)

  Escenario: Revocar desde Perfil
    Dado consentimiento otorgado
    Cuando revoca en el hub
    Entonces el estado pasa a revocado sin salir a onboarding
```

### HU-47 / HU-18 · Billetera y detalle

```gherkin
# language: es
Característica: Pólizas del cliente
  Escenario: Lista
    Dado el destino Pólizas
    Entonces ve lista-polizas con payload ligero
  Escenario: Detalle
    Cuando abre una póliza
    Entonces ve coberturas, vigencia y estado (mismo modelo que web y móvil)
    Y no puede renovar, modificar ni cancelar
```

### HU-22 · Reportar siniestro

```gherkin
# language: es
Característica: Aviso guiado
  Escenario: Formulario mínimo
    Dado póliza vigente y destino Siniestros
    Cuando completa el formulario y continúa
    Entonces va a evidencia (móvil HU-23 / web HU-100)
```

### HU-23 · Una foto del siniestro

```gherkin
# language: es
Característica: Foto de evidencia
  Escenario: Adjuntar una foto
    Dado el cliente en evidencia-siniestro Android
    Cuando captura o elige una foto
    Entonces queda adjunta al aviso
```

### HU-24 · Geoetiquetar evidencia

```gherkin
# language: es
Característica: Geoetiqueta JIT
  Escenario: GPS otorgado
    Dado una foto en el aviso
    Cuando Android pide ubicación al geoetiquetar y el cliente permite
    Entonces la foto lleva coordenada
  Escenario: GPS denegado
    Cuando el cliente no permite
    Entonces ve evidencia-geo-denegada (misma ruta)
    Y el aviso se puede enviar sin geo
```

### HU-25 · Conservar evidencia sin red

```gherkin
# language: es
Característica: Cola local de evidencia
  Escenario: Sin red
    Dado que cae la red al enviar la foto
    Entonces la foto queda en cola
    Y el cliente no debe recapturar
```

### HU-31 · Lista de siniestros

```gherkin
# language: es
Característica: Mis siniestros
  Escenario: Estados
    Dado el destino Siniestros
    Entonces ve chips y filas con el estado del núcleo (HU-30)
    Y el FAB Reportar abre aviso-siniestro
    Y una fila abre detalle (HU-98) o parametrico
```

### HU-35 · Aviso de pago paramétrico

```gherkin
# language: es
Característica: Aviso in-app de pago paramétrico
  Escenario: Enterarse del pago
    Dado que Solventa confirmó el pago simulado (HU-34)
    Cuando el cliente abre la app o el portal
    Entonces ve un aviso in-app (no FCM) de que hubo indemnización
    Y al abrirlo llega a parametrico (HU-36 / HU-37)
```

### HU-36 / HU-37 · Paramétrico

```gherkin
# language: es
Característica: Pago paramétrico
  Escenario: Resumen persistido
    Dado un disparo HU-34
    Cuando el cliente abre parametrico
    Entonces ve póliza, umbral y monto que Solventa guardó
    Y no ve el mensaje crudo del tercero
```

### HU-53 / HU-57 · Hipotecario móvil

```gherkin
# language: es
Característica: Vida hipotecario en el cliente
  Escenario: Consentir y ver oferta
    Dado la card Vida Crediticia en Inicio
    Cuando otorga HU-53
    Entonces ve oferta-hipotecario (HU-57)
    Y el banner de degradación aparece si el stub falló (HU-56)
```

### HU-64 / HU-65 · Avisos de ciclo de vida

```gherkin
# language: es
Característica: Avisos in-app de póliza
  Escenario: Vencimiento
    Dado una póliza próxima a vencer
    Entonces el cliente ve aviso-vencimiento (lectura)
    Y no ejecuta renovar (HU-59 es operador)
  Escenario: Renovación vigente
    Dado renovación efectiva
    Entonces ve aviso-renovacion de confirmación
```

---

## Gherkin de historias existentes fuera de L1 cliente

Semana 3 ya las pidió. **No hay prototipo Figma L1** (Lucid: Falta UI). El canal del cliente no las implementa: el portal es otro producto (asesor / operador) o entra en ola 5.

### HU-8 · Shell UI Web (asesor / socio)

```gherkin
# language: es
Característica: Shell del portal asesor
  Escenario: Destinos de operación
    Dado un asesor o socio con sesión en escritorio
    Cuando abre el portal (distinto del TopNav del cliente L1)
    Entonces puede navegar a cotizar, emitir, consultar póliza y siniestros
    Y no ve BottomNav Android ni el hub Perfil del asegurado
```

### HU-9 · Mockup Web

```gherkin
# language: es
Característica: Mockup web conectado al BFF
  Escenario: Recorrido de validación
    Dado el mockup web de HU-9
    Cuando el stakeholder recorre cotizar → emitir → siniestro
    Entonces cada paso llama al BFF (no inventa estado en la UI)
    Y el mockup no sustituye HU-8 / HU-10 / HU-19 de producto
```

### HU-10 · UI web cotización (asesor)

```gherkin
# language: es
Característica: Cotización en el portal asesor
  Escenario: Pedir y ver oferta
    Dado el catálogo de un ramo (HU-1 / HU-2)
    Cuando el asesor envía producto y datos mínimos del riesgo
    Entonces obtiene cotizacionId y ve la oferta firme (HU-6)
    Y reconsultar por id no recalcula (HU-7)
```

### HU-19 · UI web suscripción y emisión (asesor)

```gherkin
# language: es
Característica: Emisión asistida en el portal
  Escenario: Estados del núcleo
    Dado una oferta vigente no usada
    Cuando el asesor acepta, firma (stub) y emite
    Entonces la pantalla muestra los estados reales del núcleo (HU-12–HU-17)
    Y no inventa "emitida" si el núcleo rechazó (HU-13)
```

### HU-58 · UI web perfil y oferta (asesor hipotecario)

```gherkin
# language: es
Característica: Oferta hipotecario en el portal asesor
  Escenario: Misma oferta interna
    Dado un perfil armado por Solventa (HU-55)
    Cuando el asesor hipotecario abre la oferta en el portal
    Entonces ve prima y factores internos sin salir del flujo
    Y si el stub falló, ve el valor de respaldo (HU-56)
    Y esta vista no es la card Vida Crediticia del cliente (HU-105)
```

### HU-44 · Mockup móvil

```gherkin
# language: es
Característica: Mockup móvil de momentos de verdad
  Escenario: Validar aviso, billetera y onboarding
    Dado el mockup móvil de HU-44
    Cuando producto recorre aviso, billetera y onboarding
    Entonces puede validar los momentos de verdad antes del canal completo
    Y el mockup no sustituye HU-22 / HU-45 / HU-47 de producto
```

### HU-26 · Ver aviso en back-office

```gherkin
# language: es
Característica: Cola de avisos (operador)
  Escenario: Evaluar un caso
    Dado un aviso creado por el cliente (siniestroId)
    Cuando el operador abre el caso
    Entonces ve evidencia, póliza y estado en una pantalla
    Y no puede editar la foto que adjuntó el cliente
```

### HU-27 · Aprobar o rechazar aviso

```gherkin
# language: es
Característica: Decisión de aviso
  Escenario: Auditoría
    Dado un aviso en evaluación
    Cuando el operador aprueba o rechaza
    Entonces queda quién, cuándo y por qué
    Y el cliente ve el nuevo estado en Mis siniestros (HU-31)
```

### HU-28 · Enrutar aviso a perito

```gherkin
# language: es
Característica: Enrutamiento a perito
  Escenario: Caso complejo
    Dado un aviso que no es de bajo monto
    Cuando el operador marca el caso enrutado a perito
    Entonces el estado pasa a enrutado (HU-30)
    Y no se exige una red de talleres en el MVP
```

### HU-29 · Pagar siniestro de bajo monto (stub)

```gherkin
# language: es
Característica: Pago de bajo monto en back-office
  Escenario: Desembolso único
    Dado un aviso aprobado de bajo monto
    Cuando el operador autoriza el pago stub
    Entonces el desembolso simulado ocurre una sola vez
    Y un reintento no duplica el movimiento
```

### HU-59 · Renovar póliza

```gherkin
# language: es
Característica: Renovar en back-office
  Escenario: Cobertura continua
    Dado una póliza vigente
    Cuando el operador ejecuta renovar
    Entonces la póliza sigue vigente con nueva vigencia
    Y el cliente puede ver aviso-renovacion (HU-65), sin ejecutar el comando
```

### HU-60 · Modificar póliza

```gherkin
# language: es
Característica: Modificar en back-office
  Escenario: Ajuste sin reemitir
    Dado una póliza vigente
    Cuando el operador cambia datos o coberturas
    Entonces la consulta (HU-18 / HU-47) muestra el estado actualizado
    Y no se crea una póliza nueva desde cero
```

### HU-61 · Cancelar póliza

```gherkin
# language: es
Característica: Cancelar en back-office
  Escenario: Retiro de cobertura
    Dado una póliza vigente
    Cuando el operador cancela
    Entonces la consulta muestra el estado cancelado
    Y el cliente ya no acredita cobertura vigente
```

### HU-62 · Reporte al regulador (stub)

```gherkin
# language: es
Característica: Extracto interno para el regulador
  Escenario: Exportar
    Dado el rol de cumplimiento en el portal
    Cuando exporta pólizas y siniestros
    Entonces obtiene un extracto interno (no el formato SFC)
    Y el archivo sale por adaptador stub
```

### HU-63 · Reporte a reaseguradora (stub)

```gherkin
# language: es
Característica: Extracto de cartera para reaseguradora
  Escenario: Generar
    Dado el rol de operaciones en el portal
    Cuando genera el extracto de cartera o siniestralidad
    Entonces el núcleo no se acopla a ACORD
    Y el adaptador stub define el archivo
```

### HU-21 · Pasarela de pago (adaptador)

```gherkin
# language: es
Característica: Pago real post-MVP
  Escenario: Débito por pasarela
    Dado que el stub de HU-15 se sustituyó por el adaptador
    Cuando el cliente paga la prima en Android
    Entonces el cobro es ok o fallo e idempotente
    Y la UI no muestra el payload PCI del proveedor
```

### HU-38 · Recibo / daño extra

```gherkin
# language: es
Característica: Evidencia adicional
  Escenario: Más que una foto
    Dado un aviso con foto (HU-23)
    Cuando el cliente adjunta recibo o daño extra
    Entonces la evaluación en back-office (HU-26) ve esos adjuntos
```

### HU-39 · Mapa de prestadores (stub)

```gherkin
# language: es
Característica: Mapa de atención
  Escenario: Catálogo simulado
    Dado el cliente en Android
    Cuando abre el mapa de prestadores
    Entonces ve un catálogo stub en mapa
    Y no se usa un proveedor cartográfico real
```

### HU-40 · Prestadores cercanos

```gherkin
# language: es
Característica: Ordenar por distancia
  Escenario: Más conveniente
    Dado el catálogo stub de HU-39
    Cuando el cliente ordena por distancia
    Entonces el más cercano aparece primero
```

### HU-41 · Asistencia en sitio (stub)

```gherkin
# language: es
Característica: Pedido de asistencia
  Escenario: Registrar ubicación
    Dado el cliente en el mapa o en siniestros
    Cuando registra un pedido de asistencia con su ubicación
    Entonces operaciones lo ve
    Y no hay despacho real a un taller
```

### HU-42 · Escaneo de documentos

```gherkin
# language: es
Característica: Escáner con cámara
  Escenario: Digitalizar soporte
    Dado un trámite que pide documento
    Cuando el cliente escanea con la cámara
    Entonces obtiene un archivo digitalizado para adjuntar (HU-43)
```

### HU-43 · Carga de soporte digitalizado

```gherkin
# language: es
Característica: Adjuntar archivo ya digitalizado
  Escenario: Completar documentación
    Dado un archivo escaneado o existente
    Cuando el cliente lo adjunta al trámite
    Entonces queda en el expediente del aviso o de la póliza
```

### HU-48 · Onboarding con prueba de vida (stub)

```gherkin
# language: es
Característica: Prueba de vida
  Escenario: Selfie simulada
    Dado el alta de HU-45
    Cuando el cliente toma un selfie
    Entonces recibe ok o no del stub
    Y no se exige el informe del proveedor de identidad
```

### HU-49 · Autenticación biométrica

```gherkin
# language: es
Característica: Acceso con biometría
  Escenario: Huella o rostro
    Dado una cuenta existente
    Cuando el cliente entra con biometría del dispositivo
    Entonces abre Inicio sin escribir la contraseña
```

### HU-50 · Fallback de biometría

```gherkin
# language: es
Característica: Acceso alterno
  Escenario: Biometría fallida
    Dado que huella o rostro fallan
    Cuando el cliente usa el fallback
    Entonces puede entrar con correo y contraseña (HU-90)
    Y no queda bloqueado
```

### HU-51 · Billetera offline

```gherkin
# language: es
Característica: Coberturas sin red
  Escenario: Acreditar en la calle
    Dado una póliza ya sincronizada
    Cuando el cliente abre la billetera sin red
    Entonces ve coberturas y vigencia en payload ligero
```

### HU-52 · Sincronizar billetera al recuperar red

```gherkin
# language: es
Característica: Sync al volver la red
  Escenario: Sin conflicto manual
    Dado HU-51 y un cambio en el núcleo mientras estuvo offline
    Cuando vuelve la red
    Entonces la app sincroniza
    Y el cliente no resuelve el conflicto a mano
```

### HU-66 · Autoservicio web

```gherkin
# language: es
Característica: Autoservicio del cliente en escritorio
  Escenario: Sin asesor
    Dado un cliente con sesión en el portal cliente
    Cuando consulta y gestiona lo básico
    Entonces no necesita al asesor (HU-8 / HU-19)
    Y no ejecuta renovar / modificar / cancelar de operador (HU-59–HU-61)
```

---

## Recorridos §5.1 (entrada de UI)

| §5.1 | Entrada | Vistas | HU UI |
| --- | --- | --- | --- |
| 1 Cotización | Inicio / CTA header | nueva-cotizacion → ver-oferta | HU-92, HU-104, HU-11 |
| 1 Cotización (asesor) | Portal HU-8 | pedir oferta | HU-8, HU-10, HU-9 |
| 2 Emisión | Aceptar | emision-progreso → poliza-emitida \| rechazo | HU-20, HU-99 |
| 2 Emisión (asesor) | Portal | aceptar, firmar, emitir | HU-19 |
| 3 Siniestro | Nav Siniestros / FAB | aviso → evidencia → confirmación → detalle | HU-22, HU-23–25, HU-100, HU-101, HU-97, HU-98, HU-31 |
| 3 Siniestro (operador) | Back-office | cola → decidir → perito \| pago | HU-26–HU-29 |
| 4 Paramétrico | Lista / aviso | aviso in-app → parametrico | HU-35, HU-36, HU-37 |
| 5 Hipotecario | Card Inicio | consentimiento → oferta | HU-53, HU-57, HU-105 |
| 5 Hipotecario (asesor) | Portal | misma oferta interna | HU-58 |
| 6 Ciclo de vida | Pólizas | wallet + avisos (leer) | HU-47, HU-18, HU-64, HU-65 |
| 6 Ciclo de vida (operador) | Back-office | renovar / modificar / cancelar / extractos | HU-59–HU-63 |

---

## Fuera de este backlog

- Import a Jira: este archivo es catálogo wiki, igual que [HUs L1](HUs-l1-sesion-y-cotizacion-in-app.md).
- Núcleo/API sin UI (HU-1–HU-7, HU-12–HU-17, HU-30, HU-32–HU-34, HU-54–HU-56, harness DevOps): no llevan Feature de pantalla aquí.
