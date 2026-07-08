# Plan de Implementación y Migración — Fase F
## Implementation and Migration Plan · AE Federada MININTER — TOGAF 9.2 ADM

| | |
|---|---|
| **Proyecto** | AE Federada MININTER |
| **Preparado por** | Equipo AE MININTER (OGTIC / OGD) |
| **Fase ADM** | Fase F — Planificación de la Migración |
| **Marco de referencia** | TOGAF 9.2 / ArchiMate 3.1 (equivale a TOGAF Standard 10.ª ed.) |
| **Clasificación** | Uso interno — MININTER |
| **Versión** | 1.0 — Julio 2026 |

Este entregable consolida los productos de la Fase F: el **Plan de Implementación y Migración** detallado, los **Architecture Building Blocks (ABB)**, el **Modelo de Gobierno de Implementación** y los **Architecture Contracts**. Toma como insumo el Architecture Roadmap v0 (B3), las Arquitecturas de Transición (Fase E), el Sustento de Viabilidad (C1–C6) y la gobernanza definida en PP-3/PP-5.

---

## 1. Propósito

Ordenar en el tiempo, recursos y responsables el paso de la línea base (AS-IS) a la arquitectura objetivo (TO-BE) de la **Plataforma de Inteligencia Estratégica para la Planificación y Evaluación de Políticas de Seguridad Ciudadana**, respetando el enfoque federado (el MININTER gobierna la meta-arquitectura; las adscritas conservan sus Segment Architectures) y las restricciones normativas (IA responsable "zonas, no personas" DS 115-2025; protección de datos Ley 29733/DS 016-2024; interoperabilidad PIDE; contrataciones Ley 32069).

## 2. Arquitecturas de Transición (recap de Fase E)

| Transición | Periodo | Capacidad entregada | Estado objetivo |
|---|---|---|---|
| **T1 — Fundamentos** | 2026 | Gobernanza de AE constituida; Architecture Repository inicial; gobierno de datos básico; arquitectura de integración definida; ampliación inicial de PIDE | Madurez de gobernanza 1→2 |
| **T2 — Capacidad analítica** | 2026–2027 | Data lake federado operativo; motor de analítica territorial (MAET) prototipado en INNOVA; primeros dashboards de rectoría | Capacidad analítica prototipada y validada |
| **T3 — Escalamiento** | 2027–2028 | Infraestructura Tier III; SGSI ampliado a procesos misionales; dashboards en producción; Reportes SINASEC; competencias digitales | Madurez de gobernanza 3 (Definido); KPIs 2028 cumplidos |

## 3. Building Blocks

### 3.1 Architecture Building Blocks (ABB)
Bloques de arquitectura (agnósticos de solución) que la implementación debe realizar:

| ID | ABB | Capa | Deriva de |
|---|---|---|---|
| ABB-01 | Integración e Interoperabilidad Gobernada | Aplicación/Datos | AP-11 PIDE · AR-01 |
| ABB-02 | Repositorio de Datos Federado y Gobernado (data lake) | Datos | AP-07/AP-10 · AR-01/AR-04 |
| ABB-03 | Motor de Analítica Estratégica Territorial (MAET) — "zonas, no personas" | Aplicación | AD-02/AD-05 · C3–C6 · AR-02 |
| ABB-04 | Inteligencia y Visualización Estratégica (dashboards / reportes SINASEC) | Aplicación | AR-03 |
| ABB-05 | Gobierno de Datos (calidad, linaje, protección, Oficial de Datos) | Gobernanza | AP-07/AP-09 · AR-04 |
| ABB-06 | Seguridad e Infraestructura (SGSI, Tier III, CSIRT, IAM) | Tecnología | AP-16/AP-18 · AR-05 |
| ABB-07 | Gobernanza de AE y Architecture Repository | Gobernanza | PP-3/PP-5 · AR-06 |
| ABB-08 | Competencias digitales y Comunidad de Práctica AE | Habilitador | PGD-06 · AR-07 |

### 3.2 Solution Building Blocks (SBB)
Los SBB (soluciones concretas que materializan cada ABB) se especifican y evalúan por conformidad en la **Fase G** (Compliance Assessment / Solution Building Blocks). Correspondencia inicial: ABB-01→Bus PIDE/API Gateway (ISA_PAC_06); ABB-02→Data Lake (ISA_PAC_03) + DWAS (ISA_PAC_04); ABB-03→MAET (ISA_PAC_05); ABB-04→Dashboard (ISA_PAC_07); ABB-05→Plataforma de Gobierno de Datos (ISA_PAC_14); ABB-06→SIAM/SGSI/Tier III (ISA_PAC_11/12).

## 4. Plan de Implementación y Migración

### 4.1 Paquetes de trabajo → transición → financiamiento

| Proyecto (B3) | ABB | Transición | Proyecto PGD | Prioridad |
|---|---|---|---|---|
| AR-06 Gobernanza de AE y Repositorio | ABB-07 | T1 | PP-3 / PP-5 | Alta (primero) |
| AR-04 Gobierno de datos | ABB-05 | T1 | **Sin PGD directo — brecha presupuestal (§6)** | Alta |
| AR-01 Integración e interoperabilidad | ABB-01/02 | T1–T2 | PGD-01 · PGD-18 | Alta |
| AR-02 Motor analítico territorial (MAET) | ABB-03 | T2 | PGD-32 (INNOVA) | Alta |
| AR-05 Infraestructura y seguridad (Tier III, SGSI) | ABB-06 | T3 | PGD-01/04/31/05 | Alta |
| AR-03 Dashboards e inteligencia estratégica | ABB-04 | T2–T3 | PGD-18 | Media-Alta |
| AR-07 Competencias digitales | ABB-08 | T3 | PGD-06 · PGD-32 | Media |

### 4.2 Secuenciamiento y dependencias
1. **AR-06** (gobernanza) es prerrequisito de todo: sin Comité/Board/EA Function no hay conformidad ni aprobación de outputs.
2. **AR-04** (gobierno de datos) y **AR-01** (integración) habilitan datos confiables para **AR-02** (MAET).
3. **AR-02** produce las entidades derivadas que alimentan **AR-03** (dashboards/reportes).
4. **AR-05** (infraestructura/seguridad) sostiene la operación en producción de T3.
5. **AR-07** (competencias) es transversal y continuo.
6. **Prerrequisitos incrementales** (de B3 §3.1): seguridad (RNF-02) y linaje (RNF-04) son condiciones tempranas, no resultados del escalamiento — RNF-04 parcial en T1/completo en T2; RNF-02 parcial en T2/completo en T3.

### 4.3 Cronograma referencial
```
2026        2026-2027            2027-2028
[  T1  ]────[     T2     ]───────[     T3     ]
AR-06 ▓▓
AR-04 ▓▓▓▓
AR-01  ▓▓▓▓▓▓▓▓
AR-02       ▓▓▓▓▓▓▓▓
AR-03           ▓▓▓▓▓▓▓▓▓▓
AR-05                   ▓▓▓▓▓▓▓▓
AR-07  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ (continuo)
```

### 4.4 Criterios de transición (gates) por hito
| Gate | Al cierre de | Criterio de paso |
|---|---|---|
| G1 | T1 | Comité y Board constituidos; Repository operativo; gobierno de datos básico; RNF-01/RNF-04(parcial)/RL-02 satisfechos; ≥ 2 nuevos servicios PIDE |
| G2 | T2 | Data lake operativo; MAET prototipado y validado en INNOVA (EIPD aprobada, supervisión humana); RF-01 a RF-04, RNF-04(completo), RNF-02(parcial), RL-01/RL-04 satisfechos |
| G3 | T3 | Tier III certificado; SGSI en ≥ 3 procesos misionales; dashboards en producción; RF-05/06, RNF-02(completo)/RNF-03, RL-03; KPIs 2028 |

## 5. Enfoque de Migración
**Opción adoptada:** migración **incremental con prototipado previo en INNOVA MININTER** (reduce riesgo, aprovecha el alto potencial de reutilización de ONASC/Mapa del Delito/Catálogo de datos). **Opción descartada:** implementación big-bang (riesgo operativo, presupuestal y de cumplimiento). Entrega de valor temprano ("early wins") en T1–T2 (integración, gobierno de datos, primeros dashboards); consolidación y escalamiento en T3.

## 6. Costos y Financiamiento
La implementación se financia con el portafolio del **PGD 2025-2028** (PGD-01 a PGD-32) y los créditos del **MEF/DGPP** en el marco de **Invierte.pe**; la adquisición de herramientas especializadas (TOGAF/ArchiMate, plataforma de IA) requiere aprobación presupuestal separada (PP-3, C-05). Contrataciones conforme a la **Ley 32069 (OECE)** cuando corresponda.

> **Brecha presupuestal a resolver:** **AR-04 (Gobierno de datos)** no tiene un proyecto PGD directo asociado. Se registra como brecha a resolver en esta fase: candidato a nuevo proyecto o a ampliación de **PGD-31** (que ya cubre seguridad y protección de datos). Decisión escalada al Comité de Gobernanza de la AE.

## 7. Modelo de Gobierno de Implementación (Implementation Governance Model)
Gobierna la ejecución conforme a la estructura de tres niveles de PP-3:

| Órgano | Rol en la implementación | Periodicidad |
|---|---|---|
| Comité de Gobernanza de la AE | Aprueba paso de gates (G1–G3), presupuesto y escalaciones (p.ej. brecha AR-04) | Semestral / por gate |
| Architecture Board | Aprueba Architecture Contracts; emite/valida Compliance Assessments; autoriza dispensas | Trimestral / por proyecto |
| EA Function (OGTIC/OGD) | Ejecuta el plan; mantiene el Repository; coordina Liaisons; gestiona el backlog | Continua |
| Compliance Assessment Officer | Verifica conformidad de cada SBB/proyecto contra los Principios (PP-2) **antes** de producción | Por proyecto |

Cada proyecto TIC incorpora un **Architecture Definition Document** alineado a la arquitectura objetivo y se somete a **Compliance Assessment** (Fase G) antes de su aprobación. Los hallazgos se registran en el **Governance Log** del Architecture Repository (PP-5).

## 8. Architecture Contracts
Formalizan los compromisos de nivel de servicio y de conformidad entre la arquitectura y quienes la implementan/operan:

| Contrato | Partes | Objeto / compromisos |
|---|---|---|
| **AC-01 — Con partners de desarrollo** (OGTIC/OGD ↔ proveedores) | MININTER — Proveedor TIC | Conformidad con Principios (PP-2), estándares abiertos (REST/JSON, OAuth2, ISO 27001), acceso a código y datos en formato estándar (AP-17), cláusulas de salida; entregables sujetos a Compliance Assessment |
| **AC-02 — Con usuarios de negocio** (EA Function ↔ DGIS/DGCS/DGSC) | MININTER — áreas usuarias | Niveles de servicio de los productos de inteligencia (Diagnóstico, ZonaRiesgo, Escenario, ReporteSINASEC); supervisión humana; "zonas, no personas"; solo datos agregados/anonimizados |
| **AC-03 — Con entidades adscritas** (MININTER ↔ PNP/SUCAMEC/Migraciones/INBP) | Acuerdos de interoperabilidad | Datos compartidos solo por PIDE, agregados/anonimizados, con acuerdo formal de intercambio; el MININTER no accede a sistemas operativos internos (AP-02/AP-13) |

Los Architecture Contracts se rigen por el **Implementation Governance Model** (§7) y su incumplimiento activa el proceso de gestión del cambio (Fase H).

## 9. Riesgos y Mitigaciones (de A2, aplicados a la implementación)
| ID | Riesgo | Mitigación |
|---|---|---|
| R-01 | Exceso de alcance hacia usos de IA prohibidos / datos indebidos | Diseño "zonas, no personas"; EIPD; anonimización; supervisión humana (DS 115 / DS 016) — verificado en G2 |
| R-02 | Baja cooperación de adscritas (Liaisons) | Oficios de nombramiento; acuerdos de intercambio; asiento en el Board (AC-03) |
| R-03 | Calidad/cobertura de datos insuficiente | Gobierno de datos (AR-04); reportar "brecha de cobertura" como hallazgo |
| R-04 | Restricción presupuestal (incl. brecha AR-04) | Alineación a PGD/INNOVA/Invierte.pe; escalar AR-04 al Comité |
| R-05 | Brecha de competencias | AR-07, PGD-06, Comunidad de Práctica AE |
| R-06 | Dependencia de infraestructura crítica (Tier III) | PGD-01/04; planes de continuidad (DRP) |

## 10. Alcance diferido (backlog v1)
Se difiere explícitamente a una versión posterior (v2), sin desarrollarse en este plan: el **canal ciudadano** (AlertaCiudadana, DatosAbiertos/portal ciudadano — `BA_SVC_08`, `ISA_LAC_16`, `ISA_PAC_08`). Justificado por el driver del PGD `BA_DRV_08` (demanda ciudadana de servicios digitales) pero fuera del alcance v1 de la capacidad de rectoría. Su promoción a v2 se tramitará como Architecture Change Request (Fase H).

---
*Próximo paso: Fase G (Gobierno de la Implementación) — Compliance Assessment de cada SBB contra los Principios de Arquitectura, y Solution Building Blocks. Fase H gestiona los cambios sobre la arquitectura establecida.*
