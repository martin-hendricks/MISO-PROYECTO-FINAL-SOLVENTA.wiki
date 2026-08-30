# 🖼️ Diagramas de arquitectura — Semana 4

> Diagramas embebidos de las tres vistas actualizadas (funcional, despliegue, información). Si el embebido no se ve bien en tu navegador (los SVG grandes a veces se recortan en la vista de wiki), usa el link "Abrir el SVG completo" debajo de cada uno para verlo en tamaño real con zoom/scroll.

- [Vista funcional — Modelo de componentes](#vista-funcional--modelo-de-componentes)
- [Vista de despliegue — AWS](#vista-de-despliegue--aws)
- [Vista de información — Modelo de datos](#vista-de-información--modelo-de-datos)

---

## Vista funcional — Modelo de componentes

Incluye `Consentimiento` conectado a los adaptadores de datos externos, el `Dominio · Transversal` (Documentos, Analítica, Notificaciones) separado de Venta y Operación, e interfaces nombradas (`ICotizacion`, `IPerfilamiento`, `IPublicacion`, `ISuscripcion`, etc.).

![Modelo de componentes — Solventa](files/DiagramaComponentesSolventa.svg)

**Abrir el SVG completo:** [files/DiagramaComponentesSolventa.svg](files/DiagramaComponentesSolventa.svg)

---

## Vista de despliegue — AWS

VPC con subred pública (ALB, WAF, CloudFront) y subredes privadas multi-AZ (EKS con grupos de escalado independientes, RDS PostgreSQL Multi-AZ, ElastiCache Redis, MSK/Kafka), más KMS y Secrets Manager para gestión de credenciales.

![Modelo de despliegue — Solventa (AWS)](files/DiagramaDespliegueSolventa.svg)

**Abrir el SVG completo:** [files/DiagramaDespliegueSolventa.svg](files/DiagramaDespliegueSolventa.svg)

---

## Vista de información — Modelo de datos

Modelo entidad-relación por microservicio (`ms_identidad`, `ms_consentimiento`, `ms_cotizacion`, `ms_perfilamiento`, `ms_suscripcion`, `ms_polizas`, `ms_siniestros`, `ms_pagos`, `ms_parametrico`, `ms_socios`, `analitica`, `notificaciones`), con claves foráneas cruzando límites de servicio donde aplica.

![Modelo de datos — Solventa](files/ModeloDatosSolventa.svg)

**Abrir el SVG completo:** [files/ModeloDatosSolventa.svg](files/ModeloDatosSolventa.svg)

---

## Referencias

- [Semana 4 — checklist de rúbrica](Semana-4)
- [Tácticas y patrones v2 (análisis sobre este modelo de componentes)](files/Tacticas-y-patrones-v2.md)
- [Diseño del experimento HA-08](files/Diseno_Experimento_HA-08.md)
