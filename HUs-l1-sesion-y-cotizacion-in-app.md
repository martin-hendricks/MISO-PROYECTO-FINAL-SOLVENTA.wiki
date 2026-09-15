# HUs L1 — Sesión y cotización in-app

Historias de usuario **adicionales** para el cliente asegurado en Android (carril L1). No reescriben [Backlog-refinado-semana-3.md](Backlog-refinado-semana-3.md). Los ids continúan después de **HU-89**.

Gherkin de HU-90–HU-92 y el resto de vistas L1 (web + móvil, HU-93+): [Backlog UI · Cliente asegurado (L1)](Backlog-UI-cliente-L1).

Canal: app Solventa (Kotlin / Android). Ola **3**, labels `mobile` `mvp`, **3** SP cada una. No se crean tickets Jira en este documento.

Stitch: proyecto [2626278273579805728](https://stitch.withgoogle.com/projects/2626278273579805728). Navegación: [Solventa — Navegación por rol y canal](https://lucid.app/lucidchart/21e26450-b8a6-44b3-814a-038e61a1fa5d/edit). Design Scope L1: [Solventa — Design Scope (cliente asegurado)](https://lucid.app/lucidchart/889e7067-51ab-4318-9f17-ba2aca1ae04a/edit).

## Por qué existen

| Vista Stitch | Hueco en el backlog | Relación |
| --- | --- | --- |
| Login | [HU-45](Backlog-refinado-semana-3.md) es registro; [HU-49](Backlog-refinado-semana-3.md)/[HU-50](Backlog-refinado-semana-3.md) biometría es `post-mvp`. El JWT de [ms-identidad](ms-identidad.md) no tiene UI de ingreso. | Depende de [HU-76](Backlog-refinado-semana-3.md) (validar JWT móvil). |
| Hub Perfil | [HU-46](Backlog-refinado-semana-3.md) es el formulario de consentimiento, no el destino del tab ni el cierre de sesión. | Abre HU-46; no sustituye [HU-59](Backlog-refinado-semana-3.md)–[HU-61](Backlog-refinado-semana-3.md) (renovar/modificar/cancelar son web operador). |
| Nueva cotización in-app | [HU-3](Backlog-refinado-semana-3.md) es API del socio; [HU-10](Backlog-refinado-semana-3.md) es portal asesor; [HU-11](Backlog-refinado-semana-3.md) es **ver precio** en la app del socio. | Reutiliza HU-3 / [HU-6](Backlog-refinado-semana-3.md) / [HU-7](Backlog-refinado-semana-3.md). El recorrido PDF §5.1 **#1** sigue siendo embebido en el socio. |

## Historias

<div style="font-size: 85%">

| ID | Summary | Como, quiero, para | §5.1 | Ola | Labels | SP |
| --- | --- | --- | ---: | ---: | --- | ---: |
| **HU-90** | HU - 90. Login con correo y contraseña | Como cliente con cuenta, quiero ingresar con correo y contraseña, para abrir Inicio sin repetir onboarding. | — | 3 | `mobile` `mvp` | 3 |
| **HU-91** | HU - 91. Hub Perfil y cierre de sesión | Como cliente, quiero un Perfil con consentimiento y cerrar sesión, para que el tab no quede vacío. | — | 3 | `mobile` `mvp` | 3 |
| **HU-92** | HU - 92. Cotización in-app (1 ramo) | Como cliente en la app Solventa, quiero enviar producto y datos mínimos del riesgo y ver la oferta firme, para cotizar sin el canal del socio. | 1 | 3 | `mobile` `mvp` | 3 |

</div>

### HU-90 · Login con correo y contraseña

**Como** cliente con cuenta, **quiero** ingresar con correo y contraseña, **para** abrir Inicio sin repetir onboarding.

**Navegación Android (pre-login):** TopAppBar Solventa, sin `NavigationBar`. CTA sticky **Ingresar**. Texto **Crear cuenta** → HU-45.

**Aceptación**

- Splash / Onboarding “Ya tengo cuenta” navega a esta pantalla.
- Campos: correo (mismo que registro) y contraseña. Sin foto de documento, sin consentimiento, sin biometría.
- Error de credenciales y fallo de red se resuelven **en esta vista** (inline / banner + Reintentar).
- Éxito → Inicio. El token lo emite `ms-identidad`; el BFF móvil valida JWT ([HU-76](Backlog-refinado-semana-3.md)). Login no invoca AML/KYC.

**Fuera:** HU-49/HU-50, recuperación de contraseña (no se inventa flujo), cotización.

### HU-91 · Hub Perfil y cierre de sesión

**Como** cliente, **quiero** un Perfil con consentimiento y cerrar sesión, **para** que el tab no quede vacío.

**Navegación Android (post-login):** `Scaffold` + TopAppBar + `NavigationBar` con **Perfil** seleccionado.

**Aceptación**

- Cabecera de identidad (nombre + tipo/número de documento de HU-45). No edita KYC aquí.
- Fila **Consentimiento de datos** abre la pantalla existente de [HU-46](Backlog-refinado-semana-3.md) (otorgar / revocar, HA-21 ≤ 5 min). Línea de auditoría *otorgado | revocado*.
- Fila opcional a consentimiento de perfilamiento ([HU-53](Backlog-refinado-semana-3.md)) solo si hay originación activa.
- **Cerrar sesión** con confirmación → Splash / Login. Sin `NavigationBar` residual.
- No incluye Renovar / Modificar / Cancelar ([HU-59](Backlog-refinado-semana-3.md)–[HU-61](Backlog-refinado-semana-3.md)), ni Nueva cotización, ni ajustes biométricos.

### HU-92 · Cotización in-app (1 ramo)

**Como** cliente en la app Solventa, **quiero** enviar producto y datos mínimos del riesgo y ver la oferta firme, **para** cotizar sin el canal del socio.

**Nota de producto:** camino **opcional**. El recorrido PDF §5.1 #1 sigue siendo: socio [HU-3](Backlog-refinado-semana-3.md) o asesor [HU-10](Backlog-refinado-semana-3.md) crean `cotizacionId`; [HU-11](Backlog-refinado-semana-3.md) solo muestra precio. Esta HU no sustituye esos contratos: llama el mismo núcleo (HU-3 → [HU-6](Backlog-refinado-semana-3.md) → [HU-7](Backlog-refinado-semana-3.md)).

**Navegación Android (post-login):** TopAppBar *Nueva cotización* + atrás. `NavigationBar` con **Inicio** seleccionado. CTA desde Inicio **debajo** de la tarjeta de oferta vigente; no reemplaza Aceptar oferta.

**Aceptación**

- Un ramo ([HU-1](Backlog-refinado-semana-3.md)): producto bloqueado **Protección de dispositivo** (Robo, Pantalla, Hurto calificado). Sin catálogo de seis ramos ni Hogar.
- Datos mínimos: valor del dispositivo (COP), marca/modelo, ¿equipo con más de 12 meses? (sí/no). Sin IMEI scan, mapa ni Open Finance en el formulario (el factor es stub [HU-5](Backlog-refinado-semana-3.md)).
- **Cotizar** muestra progreso en esta vista; éxito navega a **Ver oferta** existente (prima, `venceEn`, mismo precio al reconsultar). Fallback de factor usa el banner ya diseñado en Ver oferta.
- Validación y error de red se quedan aquí. Cancelar → Inicio.

**Fuera:** UI de aceptación/emisión (sigue [HU-20](Backlog-refinado-semana-3.md)), pasarela real ([HU-21](Backlog-refinado-semana-3.md)), navegación del checkout del socio.
