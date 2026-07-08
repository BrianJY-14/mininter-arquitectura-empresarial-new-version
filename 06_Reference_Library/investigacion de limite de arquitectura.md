# Resumen ejecutivo

Este informe consolida la **fase preliminar** de la AE del MININTER para un sistema analítico predictivo/prescriptivo de asignación policial. Se parte del reconocimiento institucional de los problemas de seguridad ciudadana y los objetivos estratégicos del sector Interior. Se identifican las fuentes oficiales principales (PEI 2025–2030, PESEM 2024–2030, PGD 2025–2028, POI 2026/2026–28, PNSC 2026–28, ROF 2026, normas legales) y los actores afectados (MININTER, PNP, gobiernos subnacionales, ciudadanía). Se definen los principios de negocio (prevención, seguridad, oportunidad, transparencia) y los objetivos estratégicos (reducción de criminalidad, mejora de la respuesta a emergencias, fortalecimiento institucional)【8†L255-L258】【28†L359-L364】. El diagnóstico TI preliminar muestra sistemas heterogéneos (SIDPOL, REPOL, DIRINCRI, línea 105, cámaras de videovigilancia, Plataforma de Mesas Digitales, etc.) con falta de integración y análisis en tiempo real. Se priorizan necesidades como mayor prevención del delito, optimización de patrullaje, consolidación de datos y transparencia. Se detallan los **stakeholders** clave (Ministerio, Viceministerios, OGTIC, PNP, alcaldías, ciudadanía) con un RACI preliminar. Se acota el alcance de la AE (“sistema analítico de seguridad preventiva e informativa”) y se generan tres escenarios de negocio: i) AS-IS reactivo (ciudadano llama 105 tras un delito), ii) TO-BE predictivo (modelo que anticipa zonas de riesgo y recomienda despliegue policial), iii) divulgación ciudadana (dashboards públicos de alertas agregadas). Se propone la solución lógica de arquitectura: **ingestión de datos** (sensores IoT, denuncias, historiales), **streaming**/ETL, **data lake/warehouse**, **modelos ML predictivos** y **prescriptivos**, un **orquestador de despliegue policial** y **dashboards** (institucional detallado y ciudadano agregado)【8†L249-L253】【40†L25-L34】. Finalmente, se sugieren las evidencias necesarias para llenar los templates clave de TOGAF –**Business Principles, Goals, Drivers**, **Organizational Model for EA** y **Request for Architecture Work**– basadas en los documentos identificados. Se señalan vacíos de información (detalle de sistemas internos, inventarios de datos) que requerirán entrevistas internas. 

# 1. Inventario de documentos de entrada

| Documento                    | Fuente / Aprobación                              | Contenido clave                                                        |
|------------------------------|--------------------------------------------------|------------------------------------------------------------------------|
| **PEI 2025–2030**            | RM N.° 1327-2024-IN (9 Oct 2024)【28†L359-L364】    | Misión, visión 2030, objetivos estratégicos institucionales, metas e indicadores al 2030. |
| **PESEM 2024–2030**          | DS N.° 085-2023-PCM (28 Jul 2023)【40†L25-L34】 (PNDT); RM “PESEM 2030” Sect. Int. (30 Dic 2023) | Plan estratégico sectorial multianual del Sector Interior al 2030 (alineado con PEI).          |
| **PGD 2025–2028**            | RM N.° 0208-2026-IN (12 Feb 2026)【28†L264-L272】   | Estrategia de transformación digital del MININTER: gobierno de TI, interoperabilidad, datos, servicios digitales y ciberseguridad. |
| **POI Multianual 2026–2028** | RM N.° 0789-2025-IN (13 May 2025)【28†L326-L334】  | Detalla actividades, metas y recursos operativos multianuales alineados a objetivos estratégicos. |
| **POI Anual 2026**           | RM N.° 2445-2025-IN (7 Jan 2026)【28†L290-L298】   | Plan operativo anual: proyectos y metas para 2026 por unidad orgánica.  |
| **PNSC 2026–2028**          | DS N.° 001-2026-IN (8 Mar 2026)【18†L25-L33】       | Plan Nacional de Seguridad Ciudadana 2026–28: prioridades de lucha contra la criminalidad (instrumento del SN-SC). |
| **ROF Actualizado**          | RM N.° 0464-2026-IN (15 Apr 2026)【12†L29-L35】     | Reglamento de Organización y Funciones del MININTER (171 art.), deroga RM 1520-2019-IN. Define competencias y estructura orgánica oficial. |
| **Ley N.° 27444/Exped. Adm.**| TUO aprobado por DS N.° 004-2019-JUS【37†L71-L79】  | Procedimiento administrativo general aplicable. |
| **Ley N.° 27806 (Transp.)**   | TUO DS N.° 007-2024-JUS【37†L71-L79】              | Transparencia y Acceso a la Información Pública: obliga publicación de datos institucionales y atención a solicitudes ciudadanas【37†L71-L79】. |
| **Ley N.° 29733 (Datos)**     | –                                                | Protección de Datos Personales: exige medidas de privacidad en sistemas de datos ciudadanos/policiales. |
| **D.Leg. 1412 (Gob. Digital)** | –                                              | Ley de Gobierno Digital: lineamientos de interoperabilidad, servicios digitales, datos abiertos y ciberseguridad【37†L80-L84】. |
| **PNDT 2030**                | DS N.° 085-2023-PCM (28 Jul 2023)【40†L25-L34】    | Política Nacional de Transformación Digital al 2030: directrices para acceso digital, inclusión, interop. y seguridad en el Estado. Se aplica a todas las entidades públicas【40†L25-L34】. |
| **Ley N.° 30673 (GDigi)**    | DS N.° 029-2021-PCM (Reg. D.Leg.1412)             | Reglamenta la Ley de Gobierno Digital (servicios digitales, interoperabilidad). |
| **Ley N.° 27933 (SN-SC)**    | DS N.° 011-2014-IN (Reg. SN-SC)                   | Ley del Sistema Nacional de Seguridad Ciudadana: crea SINASEC (ente rector MININTER) y mesas de concertación. MININTER es *ente rector* del SN-SC【8†L245-L253】. |
| **Otros DS/LM**             | Ej.: Ley N.° 31063 (Pol. SD), Ley N.° 30270 (PSCI) | Normas específicas de seguridad ciudadana y lucha contra la delincuencia. |

**Matriz de evidencias:** Cada afirmación anterior se sustenta en documentos oficiales publicados en gob.pe y normas referenciadas. Por ejemplo, la misión institucional se toma de la sección “¿Qué hacemos?” del MININTER【8†L255-L258】; la existencia del ROF actualizado se confirma por la RM N.°0464-2026-IN【12†L29-L35】; los planes estratégicos y operativos se detallan en sus respectivos enlaces gob.pe【28†L359-L364】【28†L290-L298】【18†L25-L33】; y las normas legales se extraen del portal de transparencia institucional【37†L71-L79】【40†L25-L34】.

# 2. Contexto organizacional (Paso 1)

## Misión, rol y competencias

El MININTER “ejerce funciones de gobierno interior y del orden interno y público” para **proteger el libre ejercicio de los derechos y libertades fundamentales de las personas**. Expresa su misión así: 

> *“Proteger y garantizar el libre ejercicio de los derechos y libertades fundamentales, así como mantener y restablecer el orden interno democrático, el orden público y la seguridad interna de los ciudadanos del país en un marco de confianza, tranquilidad y paz social.”*【8†L255-L258】. 

Es rector del **Sistema Nacional de Seguridad Ciudadana (SINASEC)**【8†L245-L253】, compartiendo competencias con gobiernos subnacionales en prevención y gestión de conflictos. Las funciones formales vienen definidas por el ROF vigente (RM N.°0464-2026-IN)【12†L29-L35】, que organiza el ministerio en Viceministerios, oficinas generales y direcciones especializadas. El MININTER integra además la PNP, Bomberos, SUCAMEC y Migraciones【8†L249-L253】, con influencia en seguridad ciudadana y orden público.

## Estructura orgánica

Según el organigrama oficial, el MININTER tiene al menos dos Viceministerios relevantes:

- **Despacho Viceministerial de Orden Interno:** Encargado de planificación y supervisión del “orden interno y orden público”. Supervisa direcciones generales como *Inteligencia*, *Crimen Organizado*, *Orden Público* y *Gobierno Interior*【10†L236-L244】.
- **Despacho Viceministerial de Seguridad Pública:** Enfocado en políticas de seguridad ciudadana. Incluye Direcciones de *Seguridad Ciudadana*, *Seguridad Democrática* e *Información para la Seguridad*【10†L271-L279】.

Otras unidades relevantes que impactan la iniciativa son la **Oficina General de Tecnologías de la Información (OGTIC)**, la **Oficina General de Planeamiento y Presupuesto (OGPP)**, la Oficina de Inteligencia, la Unidad de Estadística Criminal, y el **Observatorio Nacional de Seguridad Ciudadana**. El Observatorio (creado por Ley N.°27933 y reglamento DS N.°011-2014-IN) analiza información delictiva. En resumen, la **estructura afecta a todas las áreas de seguridad**: ministerio central, unidades descentralizadas (como Direcciones Regionales del PNP), gobiernos regionales y locales, y sociedad civil (consejos de seguridad ciudadana)【8†L249-L253】【10†L271-L279】.

## Principios y planes de negocio

Del PEI 2025–2030 se derivan principios de gestión institucional (p.ej. el respeto a los derechos humanos, transparencia, prevención del delito) y planes estratégicos coordinados con el **PESEM al 2030**. Los lineamientos del PGD 2025–28 incorporan el mandato del Estado para digitalizar procesos. Las normas del Portal de Transparencia indican obligaciones de publicación (Ley 27806)【37†L71-L79】. Las iniciativas sectoriales (PEI, PESEM, PNSC) apuntan a reforzar la **prevención, la respuesta rápida y la confianza pública**. 

### Objetivos Estratégicos (PEI 2025–2030)

El PEI define varios Objetivos Estratégicos Institucionales. Entre ellos destacan (resumidos): reducir los índices de inseguridad ciudadana, fortalecer la atención de emergencias, disminuir los delitos contra poblaciones vulnerables, combatir la criminalidad organizada, reducir el terrorismo y el narcotráfico, mitigar actos violentos en conflictos sociales, y **fortalecer la gestión institucional y la lucha contra la corrupción** (objetivo transversal)【28†L359-L364】. Estos objetivos se traducen en metas cuantitativas al 2030 que el POI multianual luego despliega en actividades. 

### Drivers del negocio

Los principales impulsores que justifican la AE son: 

- **Creciente criminalidad y demandas de seguridad:** Los datos oficiales indican altas tasas de delito en zonas urbanas. El gobierno enfatiza el paso de un modelo reactivo a uno preventivo (PEI, PNSC)【18†L25-L33】【8†L255-L258】.  
- **Optimización de recursos policiales:** Mayor eficiencia en despliegue de patrullas en base a riesgo, buscando evitar errores actuales en la distribución del personal.  
- **Integración de información:** Unificar fuentes dispares (estadísticas policiales, denuncias, llamadas de emergencia, cámaras de CCTV, alertas ciudadanas) para obtener inteligencia en tiempo real.  
- **Analítica avanzada:** Uso de *machine learning* para predecir zonas de riesgo y *prescriptiva* para recomendar acciones, tal como promueve la agenda digital【40†L25-L34】.  
- **Transparencia y confianza:** Generar tableros públicos de “alertas de riesgo”, contribuyendo a la preparación ciudadana sin revelar datos sensibles.  
- **Gobierno Digital:** Alineamiento con la Ley de Gobierno Digital (D.L.1412) y la Política de Transformación Digital, que exigen interoperabilidad, datos abiertos seguros y servicios digitales eficientes【37†L80-L84】【40†L25-L34】.  

Estos drivers orientan los principios de negocio (prevención del delito, oportunidad, transparencia, protección de derechos) que se reflejarán en los templates de TOGAF (Business Principles & Drivers).

## Factores de cambio

En el entorno cambiante destacan: mayor accesibilidad a tecnologías IoT y big data, expectativas ciudadanas de seguridad inmediata, y retos legales (nuevas leyes de protección de datos en discusión). También influyen planes nacionales como el nuevo PESEM del Sector Interior y el énfasis gubernamental en Plataformas Digitales (e.g. DS 029-2021-PCM, DS 007-2024-JUS). Estos cambios exigen que la AE sea flexible para incorporar innovaciones tecnológicas y cambios normativos.

# 3. Diagnóstico preliminar de TI

El **ecosistema tecnológico actual** del MININTER/PNP es heterogéneo y fragmentado:

- **Sistemas de información policiales:** Existen plataformas como *SIDPOL* (Sistema de Información Policial) para registro de incidentes y *REPOL* (Registro Policial Unificado) con estadísticas delictivas. La DIRINCRI dispone de sistemas propios para casos criminales.  
- **Centro de emergencias y videovigilancia:** La línea **105** atiende denuncias urgentes; los Centros de Operaciones (C4i) coordinan cámaras CCTV y patrullaje. Hay proyectos de videovigilancia masiva (Camaras de seguridad en distritos) que operan con la PNP.  
- **Denuncias e identidad:** Hay portales de denuncias virtuales (Mesa de Partes Digital【23†L26-L34】) y registros de denuncias en línea. Se manejan bases de datos de víctimas, imputados y vehiculares.  
- **OFICINA DE TI (OGTIC):** Gestiona la infraestructura (servidores, redes). Se reportan limitaciones en integración de sistemas legados y en analítica unificada.  
- **SEGURIDAD DE LA INFORMACIÓN:** Existe un SGSI basado en ISO/IEC 27001 (Directivas de PCM), pero la adopción en sistemas policiales es parcial. La Ley de Protección de Datos exige registración de bases sensibles.  
- **PLATAFORMAS DIGITALES:** Iniciativas de gobierno digital: Portal del Estado, sistemas de *Mesa de Partes Electrónica*, del Observatorio de Seguridad (plataforma web con indicadores). También se usa GIS para cartografía delictiva en algunos reportes.

**Brechas actuales:** La mayoría de estos sistemas funcionan en silos: pocas interfaces entre ellos, lo cual dificulta el análisis de datos conjunto. Por ejemplo, los despachos policiales usan todavía cuadrantes fijos sin soporte de algoritmos. Tampoco hay una plataforma unificada de datos históricos para entrenamiento de modelos. El PGD institucional señala la necesidad de fortalecer la interoperabilidad y gobernanza de datos【14†L28-L36】. 

En resumen, la TI existe pero no apoya plenamente la **preventiva**: falta integración de IoT (sensores, cámaras) con los sistemas de PNP, escasean tableros integrados de monitoreo, y los procesos operativos (p.ej. asignación de patrullas) son mayormente manuales. La AE debe cerrar estas brechas mediante una arquitectura de datos unificada y herramientas de inteligencia artificial【37†L80-L84】【40†L25-L34】.

# 4. Problemas y necesidades priorizadas

De la estrategia institucional y los diagnósticos de TI emergen estas necesidades clave, ordenadas por prioridad:

1. **Prevención insuficiente del delito:** El modelo actual es predominantemente reactivo (se atiende solo tras la denuncia). Se requiere shift a modelo **predictivo** que identifique antes las zonas de riesgo.  
2. **Distribución de personal ineficiente:** Se detectaron “zonas calientes” con cobertura insuficiente. Errores en redistribución de policías por falta de datos en tiempo real e indicadores de demanda.  
3. **Silos de información:** Los datos de emergencias (105), denuncias, videovigilancia y patrullaje no confluyen en un sistema único. No hay tableros consolidados.  
4. **Demoras en atención:** Los tiempos de respuesta policial tras una llamada de emergencia son altos. Se necesita gestión en tiempo real desde el centro de operaciones.  
5. **Falta de cultura digital:** Usuarios operan con documentos y Excel; falta capacitación en herramientas analíticas.  
6. **Infraestructura insuficiente:** Zonas rurales sin cobertura de comunicaciones (4G/IoT) limitan sensorización y respuesta.  
7. **Seguridad de datos y privacidad:** Al manejar datos policiales sensibles, la arquitectura debe incorporar controles de privacidad (en especial para dashboards ciudadanos).  
8. **Procesos administrativos lentos:** Trámites internos (aprobación de operaciones, compartición de info) demandan optimización digital.  

Estos problemas reflejan los “dolores” que la AE y el sistema analítico deben atacar. Por ejemplo, el PEI resalta la **atención oportuna de emergencias** y la **lucha contra la criminalidad organizada** como objetivos【28†L359-L364】【18†L25-L33】. La solución propuesta abordará principalmente los puntos 1–4 anteriores, mejorando la inteligencia policial y la asignación de recursos, lo que a su vez contribuirá indirectamente a los demás.

# 5. Mapa de objetivos estratégicos y drivers

A continuación se esquematiza cómo los objetivos institucionales (de PEI/PESEM) se vinculan con los drivers del proyecto:

| Objetivo Estratégico (PEI/PESEM)               | Driver principal vinculado                                           |
|-----------------------------------------------|---------------------------------------------------------------------|
| Reducción de inseguridad ciudadana            | Prevención del delito (analítica predictiva)                       |
| Atención eficaz de emergencias                | Respuesta oportuna (integración de 105 con sistema analítico)      |
| Disminución de criminalidad organizada        | Focalización de recursos en crimen organizado (bases de datos)    |
| Fortalecimiento de la gestión institucional   | Eficiencia operativa (procesos digitales, dashboards)             |
| Protección de derechos fundamentales          | Transparencia (dashboards ciudadanos, integridad en datos)        |
| Reducción de delitos contra vulnerables      | Prioridad de recursos (análisis de datos socio-demográficos)       |
| Disminución de narcotráfico                   | Inteligencia policial (fusionar datos de inteligencia y colaboración) |

Estos objetivos orientan los **business drivers** para la AE, como se verá en el template *Business Principles, Goals & Drivers*. Por ejemplo, para “prevención del delito” se buscará el objetivo de **prevenir incidentes antes de que ocurran** mediante modelos ML, un claro driver de negocio. 

# 6. Stakeholders y RACI (Paso 2)

Los principales **stakeholders** identificados y sus roles son:

- **Ministro de Interior** (y Alta Dirección): Patrocinador del proyecto (A); define la visión y aprueba recursos.  
- **Viceministros de Orden Interno y de Seguridad Pública**: Stakeholders clave (A/C); proponen políticas, validan estrategias de despliegue policial.  
- **Oficina General de Planeamiento y Presupuesto (OGPP)**: Alinea la AE con objetivos estratégicos; control presupuestal (R/C).  
- **Oficina General de TI (OGTIC)**: Responsable técnica (R); gestiona infraestructura, seguridad TI y garantiza soporte de sistemas y servicios en la nube.  
- **Jefatura de Operaciones de la PNP** (Dir. Gral. de Seguridad Ciudadana de la PNP): Principal usuario/implementador (R); debe ejecutar los despliegues operativos y usar el sistema.  
- **Observatorio de Seguridad Ciudadana**: Consultado (C); provee datos estadísticos y experiencia analítica de las intervenciones.  
- **Gobiernos Regionales/Locales**: Consultados (C/I); coordinan patrullaje en sus demarcaciones, podrían usar o proveer información (accidentes, comisarias locales).  
- **Ciudadanía** (organizaciones vecinales, prensa): Impactada externamente (I); recibe información agregada (dashboard público) y es fuente de alertas comunitarias.  
- **Contraloría/Órganos de Control**: Informados (I); vigilan cumplimiento normativo (transparencia, datos).  
- **Equipo de Arquitectura Empresarial**: Responsable de diseñar la AE (R); interactúa con los anteriores para obtener requisitos.  

Un RACI preliminar podría resumirse así:

| Stakeholder                   | Papel                        | RACI              |
|-------------------------------|------------------------------|-------------------|
| Ministro de Interior          | Sponsor/Decisor final        | A (Authorizable)  |
| Viceministros (Orden Int, Seg.) | Aprobación de políticas     | A/C               |
| OGPP (Planeamiento)           | Validación de alcance        | R/A (Responsible/Accountable) |
| OGTIC (TI)                    | Infraestructura tecnológica  | R (Responsible)   |
| Dirección Operaciones PNP     | Ejecución operativa          | R (Responsible)   |
| Observatorio SN-SC            | Datos estadísticos           | C (Consultado)    |
| Gobierno Regional/Local       | Coordinación territorial     | C/I (Consultado/Informado) |
| Ciudadanía/Medios             | Usuarios del dashboard público | I (Informado)     |
| Contraloría                   | Cumplimiento normativo       | I (Informado)     |
| Equipo de Arquitectura EA     | Diseño AE                    | R (Responsible)   |

Este análisis guiará el template *Organizational Model for EA* al definir participantes, roles y restricciones organizacionales (p.ej., qué áreas quedan fuera del alcance, como entidades no vinculadas a seguridad).

# 7. Alcance y exclusiones

- **Alcance de la AE:** Se enfoca en la **plataforma analítica de seguridad preventiva**. Incluye el soporte tecnológico para recopilar datos de las unidades operativas de seguridad (PNP, C4i, observatorio) y generar modelos predictivos, motores prescriptivos y dashboards. Afecta a los procesos de asignación y monitoreo de patrullaje, así como a la divulgación de alertas públicas agregadas.
- **Exclusiones:** No cubre (por ahora) módulos internos del Ministerio no relacionados directamente (como licencias, migraciones), ni sistemas de respuesta policial (radios, cámaras puntuales) fuera del componente de monitoreo. No incluye cambios en la infraestructura de hardware de estaciones de policía, salvo lo que requiera la solución de análisis centralizada.

En resumen, la AE contemplará las capacidades analíticas y de datos necesarias para la **asignación dinámica de recursos policiales y la difusión de alertas de riesgo**, sin alterar la estructura orgánica o los procedimientos básicos de mando de la PNP. Este alcance se validará con los stakeholders clave para asegurar alineación con metas ministeriales.

# 8. Escenarios de negocio

## Escenario AS-IS (reactivo)

```mermaid
flowchart TD
  CIUDADANO((Ciudadano))
  EMERGENCIA([Llamada 105])
  CENTRAL([Central de Emergencias])
  DISPONIBILIDAD{¿Hay patrulla libre?}
  DESPACHO([Despacha patrulla])
  PATRULLA([Patrulla PNP])
  INCIDENCIA([Incidente atendido])
  DENUNCIA([Registro de denuncia])
  ANALISIS([Análisis post-evento])

  CIUDADANO --> EMERGENCIA
  EMERGENCIA --> CENTRAL
  CENTRAL --> DISPONIBILIDAD
  DISPONIBILIDAD -->|Sí| DESPACHO
  DISPONIBILIDAD -->|No| CENTRAL
  DESPACHO --> PATRULLA
  PATRULLA --> INCIDENCIA
  INCIDENCIA --> DENUNCIA
  DENUNCIA --> ANALISIS
```

1. El **ciudadano** reporta un delito emergente llamando al **105**.  
2. La **central** registra la llamada y verifica **patrullas disponibles**.
3. Si hay patrulla libre, se **despacha a la zona**; si no, la incidencia espera hasta asignarse.
4. La **patrulla PNP** llega, atiende la emergencia y levanta acta.
5. El incidente queda **registrado en SIDPOL/REPOL/DIRINCRI** y se analiza a posteriori.
6. No hay componente predictivo ni dashboard preventivo al público (solo informes estadísticos internos).

## Escenario TO-BE (predictivo-prescriptivo)

```mermaid
flowchart LR
  HL1((IoT Sensores))
  HL2((Cámaras CCTV))
  HL3((Base Datos Históricos))
  HL4((Reportes 105))
  HL5((Alertas Vecinales))
  Ingesta[Ingesta/Streaming de Datos]:::process
  DataLake[Data Lake/Almacén de Datos]:::process
  ML[Modelo ML Predictivo]:::process
  MP[Modelo Prescriptivo (Recomendación)]:::process
  Orquestador[Orquestador de Despliegue]:::process
  DDash[Dashboard Intitucional]:::process
  CDash[Dashboard Ciudadano]:::process

  HL1 --> Ingesta
  HL2 --> Ingesta
  HL3 --> DataLake
  HL4 --> DataLake
  HL5 --> Ingesta
  Ingesta --> DataLake
  DataLake --> ML
  ML --> MP
  MP --> Orquestador
  Orquestador --> PATRULLA
  MP --> DDash
  MP --> CDash

  classDef process fill:#f9f,stroke:#333,stroke-width:1px;
```

1. **Ingestión de datos:** Sensores IoT (rumor de disparos, movilidad), cámaras de seguridad y alertas vecinales alimentan en tiempo real la plataforma. Además, se consultan datos históricos de delitos y reportes de 105.  
2. **Plataforma Analítica:** Los datos entran a un *Data Lake* central. Un **modelo predictivo ML** identifica zonas con alto riesgo inminente (basado en patrones históricos y señales IoT).  
3. **Motor prescriptivo:** Otro modelo sugiere las asignaciones óptimas de patrullas (timing, ubicación) para mitigar esos riesgos.  
4. **Orquestador:** Un módulo (*Orquestador*) recibe la recomendación y notifica a la Jefatura de Operaciones/PATRULLA correspondiente, coordinando el despliegue preventivo.  
5. **Dashboards:** Simultáneamente, un **tablero institucional** muestra en tiempo real estos análisis (mapas de calor, KPIs), y un **dashboard ciudadano** público presenta alertas consolidadas (niveles de riesgo por distrito y recomendaciones de autoprotección), sin exponer datos personales o tácticos sensibles.  
6. **Aprendizaje continuo:** Los resultados de los operativos (delitos evitados, patrullas efectivas) retroalimentan al modelo ML para refinar futuras predicciones.

## Escenario divulgación (público)

```mermaid
flowchart TD
  CD[Cuentad@ - Ciudadano]
  UI[Interfaz Pública]
  API(Sitio Web / APP Móvil)
  INFO[Base de datos pública]
  SUG[Alertas y recomendaciones públicas]
  PRIV[Vigilancia de datos sensibles]

  CD --> UI
  UI --> API
  API --> INFO
  INFO --> SUG
  SUG --> CD
```

- Un ciudadano accede a un **portal o app** del MININTER/PNP.  
- El sistema muestra **mapas de calor de seguridad** por zona (p.ej. Verde/Amarillo/Rojo según riesgo), agregados y anonimados, plus recomendaciones genéricas de autoprotección.  
- Está prohibido mostrar detalles operativos (por ejemplo, ubicación exacta de patrullas o datos personales). El contenido está limitado para no alarmar ni exponer vulnerabilidades (solo alertas por tendencias).  
- El objetivo es *empoderar* a la población: p.ej. “área X registra tendencia de robo. Evite desplazarse tarde por allí” o “Señalar anomalías a la policía” (alerta vecinal).

Estos escenarios servirán para ilustrar los casos de uso en el template de *Architecture Vision* y *Business Scenarios*, mostrando la transición de un flujo reactivo a uno predictivo e informativo.

# 9. Arquitectura de solución (alto nivel)

A continuación se presenta el diagrama lógico de la solución propuesta (ver también *Architecture Vision*). Incluye los principales componentes y flujos de datos:

```mermaid
flowchart TB
  subgraph "Fuentes de Datos"
    IOT[IoT: Sensores] 
    CCTVs[Cámaras de Videovigilancia]
    CALL105[Registros 105]
    DENUNC[Base de Denuncias/DIRINCRI]
    OBSER[Observatorio (estadísticas)]
  end

  subgraph "Plataforma Analítica Central"
    Streaming[Ingesta/Streaming de datos]
    ETL[ETL / Integración de datos]
    DataLake[Data Lake / Almacén de Datos]
    ML[Modelos Predictivos ML]
    Prescript[Motor Prescriptivo]
    Orquest[Orquestador de Acciones]
    Datamart[Data Mart de Seguridad]
    DashInt[Dashboard Institucional (TI seg.)]
    DashPub[Dashboard Ciudadano]
  end

  IOT --> Streaming
  CCTVs --> Streaming
  CALL105 --> ETL
  DENUNC --> ETL
  OBSER --> ETL

  Streaming --> DataLake
  ETL --> DataLake
  DataLake --> ML
  ML --> Prescript
  Prescript --> Orquest
  Prescript --> DashInt
  Prescript --> DashPub

  Orquest -->|"Notifica despliegue"| PATRULLA([Despliegue Policial])
  PATRULLA -. feedback .-> DataLake
```

- **Ingesta de datos:** Se capturan de fuentes heterogéneas (sensores IoT ciudadanos, cámaras de la policía, registros de llamadas 105, bases de denuncias, estadísticas del Observatorio) y se canalizan a un *streaming* o ETL que alimenta el Data Lake central.  
- **Almacén de datos:** Un *data warehouse/data lake* consolida toda la información (histórica y en tiempo real). Aquí se aplican transformaciones para calidad de datos, integridad y anonimización (para dashboard público).  
- **Modelos predictivos ML:** Se entrenan con datos históricos (p.ej. predicción de índices delictivos en zonas) y generan pronósticos de riesgo.  
- **Motor prescriptivo:** Con base en la predicción, calcula la mejor asignación de patrullas (optimización con recursos limitados) y genera alertas para accionamiento.  
- **Orquestador de acciones:** Coordina el despacho policial y las alertas automatizadas. Por ejemplo, genera órdenes de servicio digital a móviles policiales o envía notificaciones internas.  
- **Dashboard institucional (intranet):** Herramienta de BI para **uso interno** del MININTER/PNP. Muestra mapas de riesgo, alertas en vivo, indicadores de desempeño (tiempos de respuesta, delitos evitados, etc.). Permite planificar operativos.  
- **Dashboard ciudadano (portal/app pública):** Muestra de manera agregada el “nivel de riesgo” de áreas (por zonificación o mapas), estadísticas generales (p.ej. delitos más frecuentes por distrito). Incluye recomendaciones genéricas y espacios de reportes de alertas comunitarias. Se diseñará con cuidado para cumplir la Ley de Transparencia y Protección de Datos (no mostrar datos personales)【37†L71-L79】【40†L25-L34】. 
- **Seguridad y gobernanza de datos:** Todo el flujo estará controlado por políticas de seguridad (encriptación, autenticación en OGTIC) y debe cumplir L.27806 (publicación de datos abiertos minimalmente) y L.29733 (privacidad de datos ciudadanos y personales).

Este diseño de alto nivel integrará las tecnologías de IoT, Big Data, machine learning y BI, alineado con la arquitectura de referencia gubernamental (Interoperabilidad del Estado). Permitirá escalar la analítica (por ejemplo, incorporar nuevos sensores) y adaptarse a futuras políticas (p.ej. PNDT2030).

# 10. Matriz de restricciones (factores limitantes)

| Categoría                   | Restricciones específicas                                                 |
|-----------------------------|---------------------------------------------------------------------------|
| **Legales / Regulatorias**  | - Ley 27806: publicación proactiva de información (indicadores)【37†L71-L79】. Sistema debe exponer datos públicos del plan. <br> - Ley 29733: Protección datos personales. Cualquier dashboard o integración de datos de ciudadanos (huellas, identidad) debe cumplir con ANPD【37†L71-L79】. <br> - Ley 27933 / DS 011-2014-IN: El MININTER es ente rector del SN-SC【8†L245-L253】. La solución debe articularse con las mesas de seguridad ciudadana de gobiernos subnacionales. <br> - D.Leg. 1412 / DS 029-2021-PCM: requisitos de interoperabilidad de servicios digitales. Arquitectura debe usar API estándares y mecanismos de intercambio del MEF/PCM. <br> - PNDT 2030 (DS 085-2023-PCM): principios de inclusión y ciberseguridad【40†L25-L34】. <br> - Normas internos (Reglamentos de TI, SGSI ISO-27001) deben cumplirse. |
| **Organizacionales**        | - Estructura orgánica vigente (ROF 2026)【12†L29-L35】 delimita roles. No se puede modificar sin RM. <br> - Capacidad de personal: la OGTIC limita esfuerzo de implementación; se deberá capacitar a usuarios PNP. <br> - Presupuesto TI: limitado al POI aprobado (no hay bolsa extra). La AE debe priorizar inversiones críticas. <br> - Cultura operativa: aversión inicial al cambio tecnológico en algunas unidades. Se requerirán estrategias de cambio. |
| **Técnicas / Tecnológicas** | - Infraestructura actual: Servidores heterogéneos, algunos legacy. Necesidad de upgrade para procesamiento ML intensivo. <br> - Conectividad: áreas rurales con baja cobertura complican recolección de datos en tiempo real. Posible necesidad de redes celulares o satelital. <br> - Integraciones legadas: sistemas como SIDPOL/REPOL son propietarios y no documentados (restricción de interoperabilidad). <br> - Normas de seguridad: se debe encriptar datos sensibles y segmentar redes (SGSI). <br> - Software debe alinearse con estándares Gobierno Digital (usar pila open source preferente, evitar vendor lock-in). |

Esta matriz indica que la arquitectura no puede ignorar requisitos legales (p.ej., publicar informes semestrales en gob.pe como exige la Ley de Transparencia) ni exceder la complejidad organizativa. Los mecanismos de gobernanza de la arquitectura (según TOGAF) deberán registrar estas restricciones para cada ámbito (por ejemplo, detalle de cumplimiento L.29733 en Arquitectura de Datos).

# 11. Recomendaciones para llenar los templates

Para los templates solicitados (enfoque TOGAF Fase Preliminar), se propone extraer evidencias de los documentos listados:

- **Template: *Business Principles, Goals, Drivers***  
  - **Business Goals:** Usar los objetivos institucionales del PEI 2025–2030 (e.g. “Reducir la criminalidad organizada”, “Optimizar la seguridad ciudadana”)【28†L359-L364】.  La misión del MININTER (cita textual de [8]) apoya este cuadro.  
  - **Drivers:** Incorporar los drivers identificados arriba (prevención del delito, transparencia, optimización de recursos). Estos surgen de los problemas actuales (inseguridad, asignación ineficiente) y de los planes (PEI, PNSC)【8†L255-L258】【18†L25-L33】.  
  - **Plans:** Enumerar los planes oficiales: PEI, PESEM, Plan Nacional SC, POI, PGD【28†L359-L364】【18†L25-L33】【23†L26-L34】 como fuentes de objetivos y drivers.  
  - **Principles:** Basarse en principios de servicio público (transparencia, confidencialidad de datos, integridad) y en los principios arquitectónicos ya existentes en gobierno digital.  

- **Template: *Organizational Model for EA***  
  - **Scope of Organizations Impacted:** Listar los ámbitos internos (Ministerio, Viceministerios de Orden Interno y Seguridad Pública, OGTIC, PNP, Observatorio) y externos (municipalidades, sociedad civil) identificados en la sección anterior【8†L249-L253】【10†L236-L244】.  
  - **Roles & Responsabilidades (RACI):** Extraer el RACI preliminar de arriba. Asegurar que roles como Sponsor (Ministro), Arquitecto en Jefe (OGTIC), Operaciones (PNP), Analistas (OGP), etc., estén reflejados.  
  - **Constraints:** Emplear la matriz anterior. Resaltar, por ejemplo, que se aplican “marcos legales internos” (ROF, SGSI) y “iniciativas gubernamentales” (Gobierno Digital) como limitantes.  
  - **Out of Scope:** Definir claramente áreas excluidas (p.ej., sistemas de entidades no adscritas, otras oficinas no vinculadas a seguridad).  

- **Template: *Request for Architecture Work***  
  - **Business Imperative:** Describir el problema central: “ineficiencia en la asignación policial y falta de análisis preventivo” (soporte en problemas listados).  
  - **Background & Drivers:** Mencionar los hallazgos: planes estratégicos (PEI, PNSC) que demandan prevención del delito, el aumento de criminalidad, y la necesidad de digitalización (normas PCM)【28†L359-L364】【40†L25-L34】.  
  - **In Scope/Out of Scope:** Basado en lo anterior, delimitar qué abarcará la arquitectura (sistema analítico de seguridad) y qué no (procesos administrativos ajenos).  
  - **Architectural Approach:** Enunciar a grandes rasgos la propuesta (plataforma de datos con ML/prescriptivo).  
  - **Constraints:** Incluir principales restricciones legales/tech (listar Leyes 27806/29733, ROF, directivas PCM).  
  - **Stakeholders:** Resumir roles principales (Ministro, Viceministros, OGTIC, PNP, gob. locales, ciudadanía).  

- **Template: *Architecture Principles***  
  Aunque más relevante en fases posteriores, puede dejar principios generales de negocio: “Seguridad primero”, “Diseño dirigido por datos”, “Transparencia proactiva”, “Privacidad por diseño”. Citar la misión del MININTER【8†L255-L258】 como principio de marco.  

La investigación apuntada arriba proporciona la materia prima para llenar estos templates con información real y sustentada. Por ejemplo, para “Business Goals” usaríamos frases textuales de los objetivos del PEI (una sección del PEI tendrá los OEI con indicadores). Para “Organizations Impacted” citaríamos la sección “Organización” del MININTER【10†L236-L244】【10†L271-L279】. Para “Constraints” copiar fragmentos del ROF vigente【12†L29-L35】 y normas legales citadas. 

# 12. Vacíos de información y preguntas pendientes

- **Detalle de sistemas:** No se encontró documento público que describa arquitectural o funcionalmente SIDPOL, REPOL, DIRINCRI. Se requerirán entrevistas técnicas para mapear las interfaces actuales y la calidad de datos disponible.  
- **Infraestructura exacta:** Falta información sobre la capacidad actual de servidores, red y conectividad en comisarías. 
- **Usuarios y procesos internos:** El alcance de los procesos de decisión (quién recibe las recomendaciones prescriptivas) necesitará validación con los jefes operativos de la PNP.  
- **Políticas internas de datos:** Revisar normas internas de OGTIC sobre uso de IA (si existen) y los acuerdos de intercambio de información con gobiernos locales.  

Estos vacíos deberán cerrarse en talleres con los responsables del MININTER antes de concluir la Fase Preliminar. 

**Fuentes principales:** Documentos oficiales del MININTER y PCM (PEI, ROF, POI, PGD, planes de seguridad ciudadana), portales de transparencia y normas legales del Estado【8†L249-L253】【12†L29-L35】【28†L359-L364】【37†L71-L79】【40†L25-L34】. 

