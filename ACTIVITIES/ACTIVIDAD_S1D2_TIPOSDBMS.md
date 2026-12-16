 # Actividad práctica — Semana 1, Día 2: Tipos de DBMS

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S1D2_DBMS_TYPES.md`).

1. **Clasificación de necesidades.** Para cada una de las siguientes necesidades, elige el tipo de DBMS que consideras más adecuado según la clasificación del material. Justifica tu elección en 2 líneas, usando dos criterios: el modelo de datos y el patrón de consulta esperado. En al menos uno de los casos, decide si bastaría con un RDBMS extendido (por ejemplo, con JSONB) en lugar de un motor especializado, y explica por qué.
   - a) Registrar las lecturas de temperatura que envían 5 000 sensores cada 10 segundos y consultar promedios por hora.
   - b) Gestionar el saldo de las cuentas de una cooperativa de ahorro y las transferencias entre ellas.
   - c) Detectar si dos cuentas nuevas comparten teléfono, dirección o dispositivo con cuentas marcadas como fraudulentas, aunque sea de forma indirecta.
   - d) Guardar el carrito de compra temporal de cada visitante de una tienda en línea durante 30 minutos.
   - e) Mantener la ficha de productos de una ferretería, donde cada categoría tiene atributos muy distintos (tornillos, pinturas, herramientas eléctricas).
   - f) Almacenar millones de eventos de clics por minuto de una aplicación usada en varios países, con prioridad en que el sistema siga aceptando escrituras aunque falle la comunicación entre centros de datos.

2. **Mismo negocio, tres modelos.** Toma la idea "un estudiante se inscribe en varios cursos, y cada curso tiene un profesor". Represéntala de tres formas, con un esquema breve en Markdown (sin escribir consultas completas): como tablas relacionales (indicando claves primarias y foráneas), como uno o varios documentos, y como nodos y relaciones de un grafo. Después decide qué representación usarías para cada una de estas dos necesidades y justifícalo: (a) obtener de una sola vez toda la información de un estudiante para mostrar su perfil; (b) encontrar qué estudiantes comparten al menos un curso con los compañeros de curso de un estudiante dado.

3. **ACID o BASE.** Elige una organización (real o ficticia) e identifica tres operaciones que maneje. Para cada una, decide si debe ejecutarse con garantías ACID o si puede tolerar consistencia eventual (BASE). Justifica tu decisión indicando qué consecuencia concreta tendría para el negocio que, durante unos segundos, dos réplicas mostraran valores distintos para esa operación, y qué tendría que hacer la aplicación si eligieras BASE.

4. **Persistencia políglota con criterio.** Para la organización del punto 3, propón una arquitectura que combine como máximo tres tipos de DBMS, asignando a cada uno la parte de los datos que gestionaría. Luego actúa como revisor crítico de tu propia propuesta: elige uno de los motores que añadiste y decide si realmente se justifica o si podrías cubrir esa necesidad con el motor relacional principal. Apoya tu decisión en al menos dos de los criterios de la sección "Enfoque profesional DBA" del material (por ejemplo, capacidad operativa del equipo, costos, riesgo de sobreingeniería, requisitos de consistencia).
