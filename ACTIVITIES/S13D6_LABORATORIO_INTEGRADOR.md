# Laboratorio — Semana 13, Día 6: Laboratorio integrador

> **Mes 3 — Sistemas operativos, redes y SQL profesional**
> Actividad de integración práctica. No introduce teoría nueva: aplica los temas de los Días 1 a 5 de la Semana 13 (SQL tuning básico, estadísticas, planes de ejecución, transacciones complejas y repaso general) y, a través del repaso, los de toda la Etapa I.
> Tipo de actividad: **Laboratorio práctico** sobre PostgreSQL y Oracle Database instalados (Semana 3).

---

## 1. Objetivo de la actividad

Al terminar este laboratorio debes entregar un **informe técnico de diagnóstico y optimización** de un sistema comercial ficticio, en el que, actuando como el DBA responsable, demuestres que puedes:

1. Aplicar un **método** de optimización: definir el problema y el objetivo, medir, localizar, entender, corregir y verificar (Día 1).
2. Diagnosticar y corregir problemas cuyo origen está en las **estadísticas** del optimizador (Día 2).
3. **Leer planes de ejecución** con estadísticas reales en ambos motores y localizar el origen de cada problema (Día 3).
4. **Diseñar, implementar y probar bajo concurrencia** una transacción compleja que mantenga sus invariantes (Día 4).
5. Relacionar los problemas encontrados con las **capas** estudiadas en la Etapa I (modelo, concurrencia, durabilidad, sistema operativo, red) cuando corresponda (Día 5).
6. Comparar el comportamiento de **PostgreSQL y Oracle** ante los mismos problemas, explicando las diferencias con los mecanismos de cada motor.

La competencia verificable es: **un informe que otro DBA pueda seguir paso a paso para reproducir tus mediciones, entender cada diagnóstico y verificar que cada corrección mejora lo que dice mejorar sin romper nada más.**

---

## 2. Escenario de partida

**Organización:** *Distribuidora Cóndor*, empresa ficticia de distribución mayorista de productos de ferretería con 6 almacenes, 1 200 vendedores y unos 40 000 clientes empresariales.

**Sistema:** una aplicación de pedidos y facturación con, al menos, estas entidades: clientes (con ciudad, departamento y región), vendedores, productos (con categoría y marca), inventario por almacén, pedidos, líneas de pedido, facturas con numeración consecutiva por serie, pagos y movimientos de inventario. Puedes reutilizar y ampliar el esquema que diseñaste en el proyecto del Mes 1 y el módulo del Mes 2.

**Volumen orientativo** (ajústalo a la capacidad de tu equipo y decláralo):

- Clientes: 40 000. Productos: 25 000. Pedidos: entre 2 y 5 millones, repartidos en 3 años. Líneas de pedido: entre 10 y 20 millones.
- La distribución **no es uniforme**: unos pocos clientes corporativos concentran gran parte de los pedidos; la mayoría de los pedidos está en estado "entregado" y una fracción pequeña en "pendiente"; la ciudad determina el departamento y la región; los pedidos de los últimos días son los más consultados.

**Lo que reportan los usuarios (el día que llegas):**

1. La **búsqueda de clientes** por correo electrónico y por nombre parcial es lenta en horas de mucho uso, aunque "cada búsqueda tarda poco".
2. La pantalla **"pedidos del cliente"** a veces responde al instante y a veces tarda varios segundos, según el cliente consultado.
3. El **informe diario de pedidos de hoy** por región fue rápido durante meses y empezó a ser muy lento después de la última carga de datos históricos.
4. Un **informe de ventas por ciudad y departamento** produce planes con estimaciones muy alejadas de la realidad.
5. La pantalla de **detalle de pedido** ejecuta muchas consultas por cada pedido mostrado.
6. Se han detectado **facturas con números duplicados**, **existencias negativas** en algunos almacenes y, en momentos de carga, errores de **deadlock** al emitir facturas.
7. Algunos pagos se registraron **dos veces** después de cortes de red entre la aplicación y la base de datos.

> Puedes **añadir supuestos** al escenario si los necesitas (por ejemplo, volúmenes, distribución de los datos, consultas exactas de la aplicación, hardware), siempre que los declares explícitamente y sean coherentes con el caso.

---

## 3. Estructura del laboratorio

El entregable se organiza en **siete secciones**. Cada sección indica qué debes producir; **cómo** lo resuelves y **qué decides** es parte de tu trabajo.

### Sección A — Preparación del entorno y de los datos

Produce:

- La descripción del **entorno** usado (versiones exactas de PostgreSQL y Oracle, sistema operativo, recursos del equipo, parámetros relevantes que hayas cambiado respecto a los valores por defecto).
- El **esquema** implementado en ambos motores, con las diferencias de tipos y restricciones entre ellos justificadas.
- Un **mecanismo de generación de datos** (escrito por ti) que reproduzca las distribuciones no uniformes descritas en el escenario, y una comprobación de que los datos generados las cumplen.
- La **instrumentación** activada en cada motor para el resto del laboratorio (qué extensiones, vistas, parámetros o herramientas usarás para medir) y la justificación de cada una. Si usas funcionalidades de Oracle sujetas a licencias adicionales, indica cuáles y por qué tu entorno lo permite, o usa alternativas que no las requieran.

### Sección B — Método y línea base (Día 1)

Produce:

- Para cada uno de los problemas 1 a 5 del escenario, una **definición del problema** y un **objetivo medible**.
- Las **consultas o cargas de trabajo** con las que reproduces cada problema (diseñadas por ti a partir de la descripción), y el modo en que las ejecutas para medir (número de ejecuciones, concurrencia, valores de los parámetros).
- Una **línea base** de mediciones antes de cualquier cambio, en ambos motores, con las métricas que consideres adecuadas (debes justificar la elección: tiempo total, tiempo por ejecución, lecturas lógicas, lecturas por fila, esperas, etc.).
- Una **priorización** de los problemas según su impacto medido, no según tu impresión inicial.

### Sección C — Estadísticas (Día 2)

Produce:

- Un **inventario del estado de las estadísticas** de las tablas principales en ambos motores (antigüedad, filas estimadas frente a reales, histogramas o valores frecuentes existentes).
- Para los problemas en los que intervengan las estadísticas (al menos los problemas 3 y 4), el **diagnóstico** que relaciona el síntoma con la característica concreta de los datos (por ejemplo, valores recientes fuera de rango, columnas correlacionadas, sesgo) y con la información que falta o es incorrecta en las estadísticas.
- Las **correcciones** aplicadas en cada motor, usando los mecanismos propios de cada uno, y la **verificación** de que las estimaciones mejoran.
- Una **propuesta de estrategia de estadísticas** para este sistema en producción (frecuencia, ajustes por tabla o columna, tratamiento de las cargas masivas, capacidad de vuelta atrás), diferenciada por motor.

### Sección D — Planes de ejecución (Día 3)

Produce:

- Para cada problema analizado, el **plan con estadísticas reales de ejecución** antes y después de la corrección, en ambos motores.
- La **lectura razonada** de cada plan: dónde se consume el tiempo o las lecturas, cuál es el primer paso en el que la estimación se separa de la realidad, qué decisión del optimizador se deriva de ese error, y cómo se distinguen en el plan las condiciones de acceso de los filtros.
- Para el problema 2, una explicación de por qué el mismo texto de sentencia puede usar planes distintos según el cliente, comprobada en cada motor con los mecanismos que correspondan (planes genéricos y personalizados, valores de enlace).
- Al menos un caso en el que el **plan estimado** y el **plan real** no coincidan o no basten para diagnosticar, y cómo lo detectaste.

### Sección E — Optimización (Días 1 a 3)

Produce:

- Las **correcciones** aplicadas a los problemas 1 a 5 (índices, reescrituras, cambios en el patrón de acceso de la aplicación, estadísticas u otras), con la justificación técnica de cada una y la **alternativa descartada** en al menos dos casos.
- Para cada corrección, la **medición posterior** con el mismo método que la línea base, y la comprobación de que el resultado de la sentencia no cambia.
- Una evaluación del **coste** de las correcciones (espacio, efecto en las escrituras, mantenimiento) y la comprobación de que no empeoran otras sentencias medidas.
- Las **diferencias entre motores** encontradas en esta sección (por ejemplo, en el tratamiento de NULL, de búsquedas por prefijo, de índices parciales o de expresiones) explicadas con los mecanismos de cada motor.

### Sección F — Transacción compleja: emisión de factura y registro de pagos (Día 4)

Produce:

- El **análisis** de los problemas 6 y 7: qué patrón de diseño de transacción los produce, qué invariantes se violan y en qué condiciones de concurrencia o de fallo.
- El **diseño** de la transacción de emisión de factura (que debe, como mínimo, validar el pedido y el crédito del cliente, descontar existencias, asignar un número de factura consecutivo sin huecos ni duplicados por serie y registrar la factura y sus líneas) y de la transacción de registro de pagos, indicando: invariantes y cómo se protegen, orden de las operaciones y de los bloqueos, nivel de aislamiento elegido, comportamiento ante reintentos e idempotencia, y dónde reside la lógica.
- La **implementación** en PL/pgSQL y en PL/SQL.
- Una **prueba bajo concurrencia** diseñada por ti (número de sesiones, duración, mezcla de operaciones, casos que provoquen conflictos y fallos simulados de conexión durante la confirmación), con la **verificación de los invariantes** al terminar y los recuentos de deadlocks, errores de serialización y reintentos.
- La **medición del rendimiento** de la transacción (transacciones por segundo, latencia) y el análisis de qué la limita, con una propuesta para mejorarla que no rompa los invariantes.

### Sección G — Integración y recomendaciones (Día 5)

Produce:

- Una **vista unificada** (tabla o diagrama) de los problemas del escenario, su causa raíz, la capa o capas de la Etapa I implicadas, la corrección aplicada y la mejora medida.
- Una **comparación** de PostgreSQL y Oracle a partir de lo observado en el laboratorio (no de lo leído): al menos cuatro diferencias de comportamiento que hayas comprobado, explicadas con los mecanismos de cada motor.
- La identificación de al menos **dos riesgos** que permanecen abiertos tras tus correcciones y cómo los vigilarías en producción (qué métrica, qué umbral, qué acción).
- Una **recomendación ejecutiva** de no más de una página para la gerencia de TI de Distribuidora Cóndor.

---

## 4. Lo que queda a tu cargo

Este laboratorio **no** te entrega:

- Las consultas exactas de la aplicación, el script de generación de datos ni los valores de los parámetros: debes diseñarlos a partir del escenario.
- Las causas de los problemas: el escenario describe síntomas; el diagnóstico es tu trabajo, y puede haber más de una causa para un mismo síntoma.
- Las correcciones correctas: hay varias soluciones válidas, y lo que se evalúa es la **calidad del diagnóstico**, la **medición** antes y después y la **coherencia** entre secciones.

Es responsabilidad tuya:

- **Investigar** en la documentación oficial de PostgreSQL y Oracle Database los mecanismos que necesites y **citar la fuente** donde la uses.
- **Reproducir** cada problema antes de corregirlo; una corrección sin un problema reproducido no cuenta como resultado.
- **Medir** con el mismo método antes y después, y declarar las condiciones (caché fría o caliente, número de repeticiones, concurrencia).
- **Redactar** el informe con tus propias palabras.

---

## 5. Qué NO debes hacer

- **No copies** consultas, planes, scripts ni tablas de los documentos de estudio de la Semana 13 (`FUNDAMENTALS/S13D1` a `S13D5`) ni de semanas anteriores: todo debe estar construido para Distribuidora Cóndor y obtenido en tu entorno.
- **No presentes planes ni cifras que no hayas obtenido** en tu entorno: cada plan y cada medición debe ser reproducible con lo que documentas.
- **No uses indicaciones** (*hints*), parámetros globales del optimizador ni bloqueos de estadísticas como **primera** solución. Si en algún caso los usas, justifica por qué las alternativas no bastaban y qué riesgo introduces.
- **No "resuelvas" los problemas de rendimiento con más memoria o desactivando mecanismos** de seguridad o durabilidad (`fsync`, registro de transacciones, restricciones) sin un análisis explícito de lo que se sacrifica.
- **No uses** funcionalidades de Oracle que requieren licencias adicionales sin declararlo.
- **No pruebes la transacción compleja solo con una sesión**: la Sección F exige concurrencia y fallos simulados.
- **No ejecutes** pruebas de carga ni cambios contra sistemas que no sean tu entorno de laboratorio.
- **No introduzcas temas de etapas posteriores** (configuración avanzada del servidor, replicación, copias de seguridad, alta disponibilidad) como eje de la solución; puedes mencionarlos como trabajo futuro.

---

## 6. Criterios de verificación (autoevaluación)

Antes de dar el entregable por terminado, comprueba que:

- [ ] Los siete problemas del escenario están abordados, y cada uno tiene un objetivo medible, una medición antes y otra después.
- [ ] Los datos generados reproducen las distribuciones no uniformes del escenario, y lo has comprobado.
- [ ] Cada diagnóstico se apoya en evidencia (mediciones, planes reales, estadísticas consultadas), no en suposiciones.
- [ ] En cada plan analizado identificas el primer paso donde la estimación se separa de la realidad y explicas por qué.
- [ ] Las correcciones de estadísticas usan los mecanismos propios de cada motor y se verifica que mejoran las estimaciones.
- [ ] Cada optimización indica su coste y la comprobación de que no empeora otras sentencias medidas.
- [ ] La transacción de factura protege sus invariantes con mecanismos declarativos donde es posible, y el orden de bloqueo está justificado.
- [ ] La transacción de pagos es idempotente, y lo demuestras con un fallo simulado durante la confirmación.
- [ ] La prueba de concurrencia incluye la verificación explícita de los invariantes al terminar.
- [ ] Las comparaciones entre PostgreSQL y Oracle se basan en comportamientos observados en tu entorno.
- [ ] Hay referencias a documentación oficial de ambos motores, citadas donde se usan.
- [ ] Los supuestos añadidos al escenario están listados en un solo lugar y son coherentes con el caso.
- [ ] La recomendación ejecutiva es comprensible para un lector no técnico y cabe en una página.

---

## 7. Formato de entrega

- **Formato:** Markdown (`.md`), coherente con el resto del material del plan de estudio.
- **Nombre del archivo de tu solución:** `S13D6_LABORATORIO_INTEGRADOR_SOLUCION.md`.
- **Estructura mínima del documento:**
  1. Portada breve (título, fecha, autor).
  2. Entorno y supuestos declarados.
  3. Secciones A a G, con los mismos encabezados de este enunciado.
  4. Anexos con los scripts (esquema, generación de datos, consultas de medición, rutinas, pruebas de concurrencia), en archivos separados enlazados desde el informe.
  5. Referencias y documentación consultada.
- **Planes y mediciones:** como bloques de texto copiados de tu entorno, indicando el motor, la versión y las condiciones de la medición.
- **Extensión orientativa:** la necesaria para que otro DBA pueda reproducir tu trabajo; prioriza la precisión y la reproducibilidad sobre el volumen.
