# Gestión del Cambio de la Arquitectura — Fase H
## Architecture Change Management · AE Federada MININTER — TOGAF 9.2 ADM

| | |
|---|---|
| **Proyecto** | AE Federada MININTER |
| **Preparado por** | Equipo AE MININTER (OGTIC / OGD) |
| **Fase ADM** | Fase H — Gestión del Cambio de la Arquitectura |
| **Marco de referencia** | TOGAF 9.2 / ArchiMate 3.1 (equiv. TOGAF Standard 10.ª ed.) |
| **Clasificación** | Uso interno — MININTER |
| **Versión** | 1.0 — Julio 2026 |

Consolida los productos de la Fase H: el **enfoque y proceso de gestión del cambio**, el **Requirements Impact Assessment (RIA)** y los **Architecture Change Request (ACR)**, integrados con la gobernanza (PP-3), el Governance Log (PP-5) y el Sistema Integrado de Gestión (SIG, ISO 9001) del MININTER.

---

## 1. Propósito y enfoque

Asegurar que la Arquitectura Empresarial Federada del MININTER **siga siendo pertinente, conforme y alineada** con la estrategia, el mandato legal y la tecnología a lo largo de su ciclo de vida, gestionando los cambios de forma controlada y trazable en lugar de dejar que la arquitectura se degrade ("architecture drift").

El enfoque combina:
- **Mejora continua** (integrada con el SIG / ISO 9001, RM 0390-2025-IN): los cambios se documentan, evalúan y priorizan antes de aplicarse.
- **Gobernanza proporcional** (PP-3): cada cambio se decide en el nivel más bajo con autoridad suficiente (subsidiariedad).
- **Trazabilidad total**: todo cambio queda en el **Change Log** y actualiza el Governance Log (PP-5) y, cuando corresponde, dispara un nuevo ciclo del ADM.

## 2. Drivers del cambio arquitectónico

| Tipo | Ejemplos para el MININTER |
|---|---|
| **Tecnológico** | Nuevas versiones de plataformas; obsolescencia (PGD-04 Tier III); disponibilidad de nube estatal; madurez de capacidades de IA |
| **De negocio / estratégico** | Nuevos OEI del PEI; cambios en el PNSCLC; nuevas demandas del SINASEC; promoción de capacidades de backlog (canal ciudadano) |
| **Normativo / regulatorio** | Actualización del Reglamento de IA (DS 115-2025), de protección de datos (Ley 29733/DS 016-2024), de gobierno digital, de contrataciones (Ley 32069); nuevas directivas de la SEGDI/ANPD |
| **Operacional / de conformidad** | Hallazgos de Compliance Assessment (Fase G); incidentes de seguridad (CSIRT); brechas de calidad/cobertura de datos; incumplimiento de un Architecture Contract |

## 3. Proceso de Gestión del Cambio

```
(1) Monitoreo del entorno  →  (2) Solicitud/Detección del cambio  →  (3) Requirements Impact
Assessment (RIA)  →  (4) Clasificación del cambio  →  (5) Decisión de gobernanza  →
(6) Architecture Change Request (ACR)  →  (7) Ejecución (nuevo ciclo ADM o dispensa)  →
(8) Registro en Change Log + actualización del Repository
```

1. **Monitoreo del entorno.** La EA Function vigila drivers (tecnológicos, normativos, de negocio) y hallazgos de conformidad. Fuentes: SEGDI/ANPD, PGD, Compliance Assessments, CSIRT, Comunidad de Práctica AE.
2. **Solicitud/Detección.** Cualquier stakeholder o Architecture Liaison puede solicitar un cambio; también surge de auditorías o incidentes.
3. **Requirements Impact Assessment (RIA).** Se evalúa el impacto del cambio sobre requisitos, principios, artefactos y proyectos (§5).
4. **Clasificación.** Simplification / Incremental / Re-architecture (§4).
5. **Decisión de gobernanza.** Según el nivel: EA Function (menor), Architecture Board (medio), Comité de Gobernanza AE (mayor/estratégico).
6. **Architecture Change Request (ACR).** Se formaliza el cambio aprobado (§6).
7. **Ejecución.** Cambios menores por dispensa (Architecture Dispensation); cambios mayores reinician el ADM en la fase pertinente.
8. **Registro.** Change Log + Governance Log (PP-5).

## 4. Clasificación del Cambio (TOGAF)

| Clase | Definición | Ruta | Ejemplo MININTER |
|---|---|---|---|
| **Simplification** | Cambio que reduce complejidad; se absorbe por gestión de valor | Dispensa / EA Function | Consolidar dos catálogos referenciales duplicados |
| **Incremental** | Cambio que extiende/mejora sin alterar la arquitectura objetivo | Architecture Board | Añadir un nuevo servicio PIDE; nuevos indicadores |
| **Re-architecture** | Cambio que requiere reconsiderar la arquitectura objetivo | Comité de Gobernanza AE → nuevo ciclo ADM | Alinear el lenguaje de Fase D; promover el canal ciudadano a v2; adoptar TOGAF 10 |

## 5. Requirements Impact Assessment (RIA)

### 5.1 Plantilla
| Campo | Contenido |
|---|---|
| ID RIA | RIA-NN |
| Cambio evaluado | Descripción del cambio propuesto |
| Origen / driver | Tecnológico / negocio / normativo / conformidad |
| Requisitos afectados | RF/RNF/RL (B2), OEI/OGD, KPIs |
| Principios afectados | BP-xx / AP-xx (PP-1/PP-2) |
| Artefactos afectados | Deliverables/artefactos por fase |
| Proyectos afectados | AR-01..07 / PGD-xx |
| Nivel de impacto | Bajo / Medio / Alto |
| Clasificación | Simplification / Incremental / Re-architecture |
| Recomendación | Aprobar / Aprobar con condiciones / Rechazar / Escalar |

### 5.2 RIA aplicados (ejemplos reales del proyecto)

**RIA-01 — Alineación del lenguaje de la Fase D (Tecnología).**
| Campo | Contenido |
|---|---|
| Cambio | La documentación de Fase D describe "modelos predictivos y prescriptivos", "motor prescriptivo de asignación de recursos" y el portal ciudadano (APP-05) en producción |
| Origen | Conformidad — inconsistencia con el modelo reencuadrado |
| Requisitos afectados | RL-01 (IA responsable), RL-04 (no sustitución operativa PNP), RF-04 (escenarios con supervisión humana) |
| Principios afectados | AP-13 (separación de responsabilidades), AP-09; decisiones AD-02/AD-05 (Governance Log) |
| Artefactos afectados | Technology Portfolio, Platform Decomposition, Environments & Locations, System/Technology, Processing/Network diagrams |
| Nivel de impacto | **Alto** — cruza la frontera legal MININTER–PNP (DS 115-2025) |
| Clasificación | **Re-architecture** (del lenguaje/alcance tecnológico) |
| Recomendación | **Aprobar con condiciones** → emitir **ACR-01** |

**RIA-02 — Promoción del canal ciudadano de backlog v1 a v2.**
| Campo | Contenido |
|---|---|
| Cambio | Incorporar AlertaCiudadana / DatosAbiertos / portal ciudadano al alcance activo |
| Origen | Negocio/normativo — driver PGD `BA_DRV_08` (demanda ciudadana; meta satisfacción 60% 2028) |
| Requisitos afectados | RL-02/RL-03 (protección de datos, publicación agregada), RNF-02/03 (seguridad, disponibilidad pública) |
| Principios afectados | AP-14 (digital por diseño), AP-09, AP-16 |
| Nivel de impacto | Medio — requiere EIPD adicional, presupuesto y RNF de disponibilidad pública |
| Clasificación | Incremental (activación de capacidad ya modelada como backlog) |
| Recomendación | Escalar al Comité para decisión de alcance v2 → **ACR-02** |

**RIA-03 — Adopción formal del TOGAF Standard, 10.ª edición.**
| Campo | Contenido |
|---|---|
| Cambio | Migrar la cita del marco de TOGAF 9.2 a TOGAF 10 en todo el corpus |
| Origen | Normativo/metodológico |
| Requisitos afectados | Ninguno funcional; consistencia documental |
| Nivel de impacto | Bajo | 
| Clasificación | Simplification/Incremental |
| Recomendación | Aprobar como pasada editorial → **ACR-03** |

## 6. Architecture Change Requests (ACR)

### 6.1 Plantilla
| Campo | Contenido |
|---|---|
| ID ACR | ACR-NN |
| Título | — |
| RIA asociado | RIA-NN |
| Descripción del cambio | — |
| Justificación | Driver + impacto |
| Clasificación | Simplification / Incremental / Re-architecture |
| Fase(s) ADM a reiniciar | — |
| Órgano que decide | EA Function / Board / Comité |
| Acciones | Lista de cambios concretos |
| Estado | Propuesto / Aprobado / En ejecución / Cerrado |

### 6.2 ACR registrados

**ACR-01 — Alinear la Arquitectura de Tecnología (Fase D) al modelo reencuadrado.** *(RIA-01)*
- **Clasificación:** Re-architecture (lenguaje/alcance de Fase D). **Reinicia:** Fase D (y verificación en G).
- **Decide:** Comité de Gobernanza de la AE.
- **Acciones:**
  1. Reemplazar "modelos predictivos y prescriptivos" y "Motor Analítico Predictivo/MAP" por **Motor de Analítica Estratégica Territorial (MAET)** en todos los artefactos de Fase D.
  2. **Eliminar** toda referencia a "motor prescriptivo de asignación de recursos" / asignación de efectivos (viola RL-04 y AD-02; es competencia operativa de la PNP).
  3. Reetiquetar el **portal/servicios ciudadanos (APP-05)** y alertas como **backlog v1** (coherente con los catálogos y el Plan de Migración F §10).
  4. Incorporar en cada artefacto la nota de restricción: "zonas, no personas (DS 115-2025); no sustituye decisiones operativas de la PNP".
- **Estado:** Propuesto (pendiente de ejecución sobre los archivos de Fase D).

**ACR-02 — Promover el canal ciudadano (backlog v1 → alcance v2).** *(RIA-02)*
- **Clasificación:** Incremental. **Reinicia:** Fases B–D para el segmento ciudadano.
- **Decide:** Comité de Gobernanza de la AE (decisión de alcance/presupuesto).
- **Acciones:** aprobar presupuesto (PGD/Invierte.pe); EIPD específica; RNF de disponibilidad pública (WAF/CDN); levantar el marcado "[backlog v1]" de `BA_SVC_08`/`ISA_LAC_16`/`ISA_PAC_08` cuando se apruebe.
- **Estado:** Propuesto (a decisión del sponsor).

**ACR-03 — Adopción del TOGAF Standard, 10.ª edición.** *(RIA-03)*
- **Clasificación:** Simplification. **Decide:** Architecture Board.
- **Acciones:** pasada editorial que actualiza la cita del marco (TOGAF 9.2 → TOGAF 10) en carátulas y notas de versión de todos los deliverables.
- **Estado:** Propuesto.

## 7. Gobernanza e integración

- Las decisiones de cambio se toman en la estructura de tres niveles de **PP-3** y se registran en el **Governance Log** del Architecture Repository (**PP-5**).
- El proceso se integra con el **ciclo de mejora continua del SIG** (ISO 9001, RM 0390-2025-IN): los cambios de arquitectura son entradas al SIG y viceversa.
- La **Comunidad de Práctica AE** (INNOVA) y los **Architecture Liaisons** son canales de retroalimentación que alimentan el monitoreo del entorno.
- Los cambios que afectan a las adscritas se coordinan vía los Architecture Contracts (AC-03) sin invadir sus Segment Architectures (AP-02/AP-13).

## 8. Registro de Cambios (Change Log)

| ID | Cambio | Clase | Origen | Órgano | Estado | Fecha |
|---|---|---|---|---|---|---|
| ACR-01 | Alinear Fase D (quitar predictivo/prescriptivo/motor de asignación; MAET; ciudadano backlog) | Re-architecture | Conformidad | Comité | Propuesto | Jul 2026 |
| ACR-02 | Promover canal ciudadano a v2 | Incremental | Negocio/PGD | Comité | Propuesto | Jul 2026 |
| ACR-03 | Adopción TOGAF 10 (pasada editorial) | Simplification | Metodológico | Board | Propuesto | Jul 2026 |

---

## Nota de cierre del ciclo ADM
Con la Fase H, el ADM de la AE Federada del MININTER queda cerrado como **ciclo iterativo**: los cambios monitoreados reinician el método en la fase que corresponda (Preliminar–A para cambios estratégicos; B–D para cambios de diseño; E–F para transición). El Architecture Repository (PP-5) es el activo vivo que preserva la trazabilidad de decisiones, conformidad y cambios a lo largo del horizonte del PGD 2025-2028.
