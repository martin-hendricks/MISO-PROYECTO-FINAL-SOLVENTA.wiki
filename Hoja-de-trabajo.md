# 📋 Hoja de trabajo

Hoja de trabajo con objetivos, restricciones y requisitos de calidad. Épicas e historias de usuario en la plataforma escogida (DevOps, Jira).

## Objetivos

## Restricciones de negocio

## Restricciones de tecnología

| Restricciones de tecnología | |
| --- | --- |
| **Descripción de la restricción** | El sistema debe diseñarse, construirse y ejecutarse íntegramente sobre una plataforma de nube pública (AWS, GCP, Azure, etc.), prohibiéndose el uso de infraestructura física local (*on-premises*) o servidores dedicados tradicionales. |
| **Usuario que expresa esta restricción** | CEO / Junta directiva, CTO / Arquitectura y Equipos de desarrollo (SRE/Dev). |
| **Justificación para esta restricción** | Solventa nace como una empresa *greenfield* sin sistemas heredados que requiere alta velocidad de salida al mercado (*time-to-market*) y la capacidad elástica para expandirse a México, Chile y Perú en 36 meses, así como soportar picos de tráfico de 100x sin invertir en capital físico. |
| **Cómo considera que pueda afectar la arquitectura del sistema esta restricción** | Limita el espacio de diseño obligando a adoptar estilos distribuidos (como microservicios o *serverless*) y estrategias *multi-zona* o *multi-región* para garantizar disponibilidad. Afecta directamente obligando a usar servicios gestionados e Infraestructura como Código, lo que favorece la escalabilidad y disponibilidad, pero introduce latencia de red distribuida y requiere un estricto control de costos operativos. |

**(Finanzas)**

| Restricciones de tecnología | |
| --- | --- |
| **Descripción de la restricción** | La exposición, consumo e intercambio de información con el ecosistema externo (bancos, aseguradoras, agregadores Open Data) debe realizarse estrictamente mediante APIs estandarizadas (RESTful/Eventos), prohibiendo integraciones punto a punto propietarias o conexiones directas a base de datos. |
| **Usuario que expresa esta restricción** | Regulador (Superfinanciera), Seguridad de la información (CISO), Producto y crecimiento, y Socios de distribución. |
| **Justificación para esta restricción** | El modelo de negocio central es el seguro embebido, lo cual exige conectar canales de terceros en tiempo real. Adicionalmente, es un mandato de cumplimiento legal bajo el Decreto 1297 de 2022 y Circular Externa 004 de 2024 para garantizar el intercambio consentido y seguro de datos financieros. |
| **Cómo considera que pueda afectar la arquitectura del sistema esta restricción** | Condiciona la arquitectura introduciendo obligatoriamente un componente intermediario (patrón *API Gateway*) para gestionar seguridad (autenticación, autorización por alcance, tokens) y control de tráfico (cuotas, *rate limiting*). Exige implementar tácticas de resiliencia rigurosas (como *circuit breakers* y *timeouts* duros de 700 ms) para proteger al sistema de fallas y latencias provenientes de terceros. |

### Restricción de Tecnología 2: Clientes Tecnológicos Separados (Web y Móvil)

| Restricciones de tecnología | |
| --- | --- |
| **Descripción de la restricción** | El sistema debe implementarse con dos clientes tecnológicos separados: una aplicación web y una aplicación móvil, prohibiendo usar una misma interfaz responsiva genérica. La app móvil debe incorporar acceso a cámara, biometría, geolocalización y un modo offline para la billetera de pólizas. |
| **Usuario que expresa esta restricción** | Producto y crecimiento / Cliente asegurado. |
| **Justificación para esta restricción** | Cada canal tiene un propósito distinto, ya que la web brinda cobertura funcional total para operaciones, back-office y asesores. La aplicación móvil se enfoca en el autoservicio en momentos de movilidad, como reportar un siniestro con evidencia desde la calle o requerir asistencia. |
| **Cómo considera que pueda afectar la arquitectura del sistema esta restricción** | Obliga a descartar una única API general y empuja la adopción de un patrón Back-end por experiencia (BFF) para aislar y optimizar los flujos de cada cliente. Además, el modo offline impone retos técnicos de almacenamiento de datos locales y sincronización asíncrona. |

## Requisitos de calidad

## Backlog de arquitectura
