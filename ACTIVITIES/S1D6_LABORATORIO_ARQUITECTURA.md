# Laboratorio — Semana 1, Día 6: Laboratorio de arquitectura

> **Mes 1 — Fundamentos de bases de datos y arquitectura**
> Actividad de integración práctica. No introduce teoría nueva: aplica los temas de los Días 1 a 5 de la Semana 1 sobre un único caso.
> Tipo de actividad: **Laboratorio** (conceptual, sin instalación de motores).

---

## 1. Objetivo de la actividad

Al terminar este laboratorio debes entregar un **documento técnico de evaluación de arquitectura de datos** para una organización ficticia, en el que, actuando como el DBA responsable, demuestres que puedes:

1. Delimitar qué responsabilidades del rol DBA aplican al caso y cuáles quedan fuera de tu alcance (Día 1).
2. Clasificar cada necesidad de datos del caso según el tipo de DBMS más adecuado, justificando con criterios técnicos (Día 2).
3. Representar la arquitectura cliente-servidor del sistema, identificando capas, flujos de conexión y puntos de control (Día 3).
4. Distinguir las cargas transaccionales de las analíticas y proponer cómo separarlas o convivir (Día 4).
5. Trazar el ciclo de vida de los datos críticos del caso, con decisiones de retención, archivado y eliminación (Día 5).
6. Integrar todo lo anterior en una recomendación final coherente, donde las decisiones de cada sección no se contradigan entre sí.

La competencia verificable es: **un documento que otro DBA pueda leer y usar para entender la arquitectura de datos del caso, las decisiones tomadas y por qué se tomaron.**

---

## 2. Escenario de partida

**Organización:** *FarmaRed Andina*, cadena ficticia de farmacias con 140 sucursales en tres países, venta en línea y una aplicación móvil.

**Situación actual (lo que encuentras el día que llegas como DBA):**

- Cada sucursal tiene un **sistema de punto de venta (POS)** instalado localmente en un equipo de escritorio, que se conecta **directamente** a un servidor de base de datos central mediante credenciales embebidas en la aplicación. En horas pico se registran entre 40 y 60 ventas por minuto a nivel nacional en cada país.
- La **tienda en línea** y la **app móvil** fueron desarrolladas por un proveedor externo y usan una base de datos distinta a la del POS. El inventario entre ambos canales se sincroniza con un proceso nocturno, lo que provoca ventas en línea de productos ya agotados en tienda.
- El área de **farmacovigilancia y regulación** debe conservar las **recetas de medicamentos controlados** (incluye datos del paciente, del médico prescriptor y del producto dispensado) durante el período que exige la normativa sanitaria de cada país, y debe poder entregarlas ante una auditoría.
- El **programa de lealtad** guarda el historial de compras de cada cliente, sus preferencias y su consentimiento de uso de datos personales. Marketing quiere generar **recomendaciones de productos** basadas en "clientes que compraron X también compraron Y".
- La **gerencia comercial** ejecuta todos los lunes a las 9:00 a. m. reportes de ventas por región, categoría y mes **sobre la misma base de datos del POS**. Las sucursales reportan lentitud justamente en ese horario.
- Los **sensores de temperatura** de las neveras de medicamentos refrigerados envían una lectura cada 30 segundos por sucursal; hoy esas lecturas se guardan en archivos planos en cada local y nadie las consulta salvo cuando hay un reclamo.
- No existe una política documentada de **backup**, **retención** ni **eliminación** de datos. Hay registros de clientes de hace 12 años que nunca se han depurado.
- El equipo de TI está compuesto por desarrolladores, un administrador de sistemas operativos e infraestructura de red, y ahora tú como **primer DBA** de la empresa.

> Puedes **añadir supuestos** al escenario si los necesitas para tomar una decisión (por ejemplo, volúmenes, normativa aplicable o restricciones de presupuesto), siempre que los declares explícitamente en el entregable y sean coherentes con el caso.

---

## 3. Estructura del laboratorio

El entregable se organiza en **seis secciones**: una por cada tema de la semana y una de integración. Cada sección indica qué debes producir; **cómo** lo resuelves y **qué decides** es parte de tu trabajo.

### Sección A — Rol del DBA en FarmaRed Andina (Día 1)

Produce:

- Una delimitación del **alcance de tu rol** en esta organización: qué responsabilidades asumes tú, cuáles comparten otros perfiles del equipo (desarrollo, infraestructura, seguridad, negocio) y dónde están las fronteras. Debes reflejar el hecho de que eres el primer DBA y que la empresa tiene carencias concretas.
- Un **diagnóstico inicial** que relacione los problemas descritos en el escenario con las áreas de responsabilidad y los pilares del rol estudiados en el Día 1. Cada problema debe quedar vinculado al menos a un área.
- Una **priorización** de tus primeras acciones como DBA (qué atacas primero y por qué), argumentada en términos de riesgo para el negocio, no de preferencia personal.

### Sección B — Tipos de DBMS para cada necesidad de datos (Día 2)

Produce:

- Un **inventario de las necesidades de datos** del caso (debes identificarlas tú a partir del escenario; no se te entrega la lista).
- Para cada necesidad, una **clasificación razonada** del tipo de DBMS que consideras adecuado, apoyada en los criterios del Día 2 que correspondan (modelo de datos, consistencia, esquema, patrón de acceso, escalabilidad, etc.).
- Una reflexión sobre el **costo operativo** de tu propuesta: cuántas tecnologías distintas tendría que administrar un equipo con un solo DBA, y si eso cambia o matiza alguna de tus clasificaciones.

### Sección C — Arquitectura cliente-servidor (Día 3)

Produce:

- Un **diagrama de la arquitectura actual** (tal como la encontraste), identificando clientes, servidores, capas y canales de conexión.
- Un **diagrama de la arquitectura propuesta**, con el número de capas que tú decidas, y la justificación de ese diseño.
- Un análisis de los **riesgos de la arquitectura actual** relacionados con conexión, autenticación, exposición en red y escalabilidad de sesiones, y cómo los aborda tu propuesta.
- El **recorrido de una solicitud** de punta a punta en tu arquitectura propuesta (elige tú la operación: una venta, una consulta de inventario, una dispensación de receta, etc.), indicando qué componente interviene en cada paso.
- Cuando menciones mecanismos específicos de PostgreSQL u Oracle (listener, archivos de configuración de acceso, pooling, cifrado del canal), indica cuál consultaste en la documentación oficial y por qué es pertinente al caso.

### Sección D — Cargas OLTP y OLAP (Día 4)

Produce:

- Una **clasificación de las cargas de trabajo** del escenario como transaccionales, analíticas o híbridas, con la justificación de cada una según sus características (tipo de operación, volumen por operación, concurrencia, latencia esperada, frescura del dato requerida).
- Una **explicación técnica del problema de los lunes a las 9:00 a. m.**: qué está ocurriendo y por qué, usando los conceptos del Día 4.
- Una **propuesta de separación o convivencia** de las cargas, con su justificación y sus costos (por ejemplo, latencia del dato analítico, procesos de carga, duplicidad de almacenamiento).
- Un **boceto del modelo analítico** que usarías para las necesidades de gerencia comercial: identifica hechos, dimensiones y granularidad a nivel conceptual. No se pide el DDL.

### Sección E — Ciclo de vida de los datos (Día 5)

Produce:

- La selección de **al menos tres datos críticos** del caso de naturaleza distinta (por ejemplo, uno transaccional, uno regulado y uno de telemetría; la elección es tuya).
- Para cada uno, su **recorrido por las etapas del ciclo de vida** estudiadas en el Día 5, indicando en cada etapa dónde vive el dato (qué sistema o capa de tu arquitectura propuesta), quién accede a él y qué control aplica el DBA.
- Una **propuesta de política de retención, archivado y eliminación** para esos datos, incluyendo qué ocurre con los registros de clientes de hace 12 años. Las cifras de retención que propongas deben estar respaldadas por una fuente (normativa, documentación técnica o supuesto declarado), no inventadas sin fundamento.
- La relación entre esa política y la **estrategia de backup y recuperación** (RPO/RTO por tipo de dato), coherente con lo que hayas definido en la Sección A.

### Sección F — Integración y recomendación final

Produce:

- Una **vista unificada** (diagrama o tabla) donde se vea cómo se conectan las decisiones de las secciones B, C, D y E: qué DBMS soporta qué carga, en qué capa de la arquitectura vive, y qué etapas del ciclo de vida atraviesa su información.
- Una **verificación de coherencia**: identifica al menos dos tensiones o contradicciones que encontraste entre tus propias decisiones de secciones distintas y explica cómo las resolviste.
- Una **recomendación ejecutiva** de no más de una página, dirigida a la gerencia de TI de FarmaRed Andina, con las decisiones principales y los riesgos que quedan abiertos.

---

## 4. Lo que queda a tu cargo

Este laboratorio **no** te entrega:

- La lista de necesidades de datos, cargas o datos críticos: debes extraerlas tú del escenario.
- La arquitectura correcta, el tipo de DBMS correcto ni la política de retención correcta: hay más de una solución válida, y lo que se evalúa es la **calidad de la justificación** y la **coherencia** entre secciones.
- Los valores de RPO, RTO o plazos de retención: debes proponerlos y fundamentarlos.

Es responsabilidad tuya:

- **Investigar** en la documentación oficial de PostgreSQL y Oracle Database (y, si propones otros tipos de DBMS, en la documentación de esos productos) los conceptos que necesites para fundamentar tus decisiones. Cita la fuente en cada lugar donde la uses.
- **Tomar las decisiones** de diseño, clasificación y diagnóstico específicas del caso.
- **Redactar** el entregable final con tus propias palabras.

---

## 5. Qué NO debes hacer

- **No instales** PostgreSQL, Oracle ni ningún otro motor: este laboratorio es de análisis y diseño arquitectónico. La instalación corresponde a la Semana 3.
- **No escribas DDL, scripts SQL ni configuración ejecutable.** Si un concepto requiere mencionar un parámetro o archivo de configuración, nómbralo y explica su papel en tu decisión, sin entregar la configuración completa.
- **No copies** ejemplos, tablas ni diagramas de los documentos de estudio de los Días 1 a 5 (`FUNDAMENTALS/S1D1` a `S1D5`). Todo ejemplo debe estar adaptado a FarmaRed Andina.
- **No elijas productos o tecnologías por popularidad** ni sin un criterio explícito que lo justifique.
- **No te limites a enunciar** clasificaciones ("esto es OLTP", "esto va en un DBMS de documentos"): cada una debe venir acompañada del criterio que la sustenta.
- **No introduzcas temas de semanas posteriores** (modelado ER detallado, normalización, tuning, replicación avanzada) como eje de la solución. Puedes mencionarlos como trabajo futuro, sin desarrollarlos.
- **No trates las secciones como ejercicios aislados**: una decisión tomada en una sección debe respetarse en las demás.

---

## 6. Criterios de verificación (autoevaluación)

Antes de dar el entregable por terminado, comprueba que:

- [ ] Los cinco temas de la semana están representados **explícitamente** y cada uno se puede localizar en su sección.
- [ ] Todos los problemas del escenario quedan abordados en alguna sección; ninguno se ignora.
- [ ] Cada clasificación (tipo de DBMS, tipo de carga, etapa del ciclo de vida) está **justificada con el criterio correspondiente**, no solo enunciada.
- [ ] Los diagramas de arquitectura (actual y propuesta) son legibles por sí mismos: identifican componentes, capas y flujos sin necesidad de leer el texto.
- [ ] El recorrido de una solicitud es consistente con el diagrama de arquitectura propuesta.
- [ ] El diagnóstico del problema de los lunes se explica con conceptos de cargas de trabajo y contención, no con suposiciones genéricas ("el servidor es lento").
- [ ] Las cifras de retención, RPO y RTO tienen una fuente o un supuesto declarado.
- [ ] Los supuestos añadidos al escenario están listados en un solo lugar y son coherentes con el caso.
- [ ] La Sección F identifica tensiones reales entre decisiones y no se limita a repetir las secciones anteriores.
- [ ] Hay al menos una referencia a documentación oficial de PostgreSQL y una de Oracle Database, citadas donde se usan.
- [ ] Ningún ejemplo es copia de los documentos de estudio de la semana.
- [ ] El entregable no contiene scripts, DDL ni configuraciones ejecutables.
- [ ] La recomendación ejecutiva es comprensible para un lector no técnico y cabe en una página.

---

## 7. Formato de entrega

- **Formato:** Markdown (`.md`), coherente con el resto del material del plan de estudio.
- **Nombre del archivo de tu solución:** `S1D6_LABORATORIO_ARQUITECTURA_SOLUCION.md`.
- **Estructura mínima del documento:**
  1. Portada breve (título, fecha, autor).
  2. Supuestos declarados.
  3. Secciones A a F, con los mismos encabezados de este enunciado.
  4. Referencias y documentación consultada.
- **Diagramas:** en Markdown (Mermaid, ASCII o tablas) o como imagen enlazada en la carpeta `IMAGES/`. Cada diagrama debe tener un título y una breve leyenda.
- **Extensión orientativa:** la necesaria para justificar cada decisión; prioriza la precisión sobre el volumen.
