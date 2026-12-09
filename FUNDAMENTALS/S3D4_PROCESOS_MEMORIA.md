# Procesos y memoria en un RDBMS: PostgreSQL y Oracle Database

> **Alcance de este documento:** [S3D1 — Arquitectura de PostgreSQL](S3D1_PostgreSQL_Arquitectura.md) y [S3D2 — Arquitectura de Oracle Database](S3D2_ORACLE_ARQUITECTURA.md) ya describen, para cada motor por separado, sus procesos y áreas de memoria concretas (postmaster/backends, SGA/PGA, `shared_buffers`/`work_mem`, etc.). Este documento no repite ese inventario; se concentra en los **mecanismos subyacentes** que explican por qué cada motor se organiza así: el modelo de ejecución (procesos del sistema operativo), la relación entre memoria compartida y memoria privada, la coordinación entre procesos, y la interacción con la memoria del sistema operativo. Donde una comparación directa aporta valor, se incluye una tabla que remite a los procesos y áreas ya documentados en S3D1 y S3D2.

---

## 1. Introducción

Todo motor de base de datos relacional necesita resolver el mismo problema de fondo: **múltiples sesiones deben poder leer y modificar los mismos datos de forma concurrente, sin corromperlos, y haciendo el menor número posible de accesos a disco**, que es ordenes de magnitud más lento que acceder a memoria RAM. La solución a ese problema tiene dos componentes que están íntimamente ligados: un **modelo de procesos** (quién ejecuta el trabajo) y una **arquitectura de memoria** (dónde se guarda temporalmente la información que se reutiliza).

Estos dos componentes no son detalles de implementación secundarios: determinan directamente la capacidad de un servidor para escalar en número de conexiones, la latencia de las operaciones, el comportamiento ante picos de carga, y los límites de memoria que un DBA debe planificar antes de poner un sistema en producción. PostgreSQL y Oracle Database resuelven este problema con decisiones de diseño distintas —PostgreSQL con un modelo de **proceso por conexión** y memoria compartida relativamente simple; Oracle con un modelo más configurable (servidor dedicado o compartido) y una memoria compartida (SGA) con más subdivisión interna—, pero ambos comparten los mismos principios generales de ingeniería de sistemas: memoria compartida para datos comunes, memoria privada para trabajo de cada sesión, y mecanismos de sincronización para evitar que procesos concurrentes se interfieran entre sí.

Comprender estos principios generales, y después cómo cada motor los concreta, es lo que permite a un DBA razonar sobre un problema de rendimiento o de capacidad que no encaja exactamente en una lista de síntomas conocidos.

---

## 2. Fundamentos y conceptos

### 2.1. Proceso y memoria: dos decisiones de diseño relacionadas

Un **proceso** es una unidad de ejecución del sistema operativo con su propio espacio de memoria aislado por defecto. Para que varios procesos cooperen —por ejemplo, para que dos procesos backend de PostgreSQL vean la misma copia en caché de una página, o para que un proceso servidor y un background process de Oracle colaboren en un checkpoint— necesitan un mecanismo que les permita compartir memoria explícitamente, en lugar de depender de su memoria privada y aislada.

Los sistemas operativos tipo Unix/Linux —plataforma habitual de despliegue para ambos motores— ofrecen **memoria compartida (shared memory)** como mecanismo de IPC (*Inter-Process Communication*, comunicación entre procesos): un segmento de memoria que varios procesos pueden mapear simultáneamente en su propio espacio de direcciones, de modo que escribir en él desde un proceso es visible para los demás sin copiar datos.

Esto explica una decisión arquitectónica que comparten PostgreSQL y Oracle: ambos crean, al iniciar la instancia, **un único bloque de memoria compartida de tamaño fijo o semifijo** (la memoria compartida de PostgreSQL, que incluye `shared_buffers`; la SGA de Oracle), al que todos los procesos del motor se adhieren. Esa es la pieza que permite que un bloque de datos leído por un proceso esté disponible en memoria para que otro proceso lo reutilice sin volver a leerlo de disco.

### 2.2. Modelos de ejecución: proceso por conexión frente a servidor compartido

Existen, en términos generales de diseño de RDBMS, dos aproximaciones para atender conexiones de clientes:

| Modelo | Descripción general | Motor que lo usa como predeterminado |
|---|---|---|
| **Proceso (o hilo) dedicado por conexión** | Cada conexión obtiene una unidad de ejecución exclusiva durante toda su vida útil. Aísla sesiones entre sí, pero el consumo de recursos crece linealmente con el número de conexiones. | PostgreSQL (modelo de **backend por conexión**, documentado en S3D1 §2.3 y §3.3) |
| **Grupo de procesos compartido, con despachador (dispatcher)** | Un número limitado de procesos trabajadores atiende solicitudes de muchas sesiones, mediante colas y un proceso que reparte el trabajo entrante. Reduce el consumo de recursos por conexión inactiva, a cambio de mayor complejidad de coordinación. | Oracle, de forma **opcional**, mediante **Shared Server** (documentado en S3D2 §3.2.4); el modelo predeterminado en Oracle sigue siendo **Dedicated Server**, que también asigna un proceso por conexión |

**Punto clave que no debe pasarse por alto:** ninguno de los dos motores "obliga" a un único modelo de forma absoluta. PostgreSQL puede combinarse con un *pooler* externo (PgBouncer, Pgpool-II) que multiplexa muchas conexiones de cliente hacia menos conexiones reales de backend, logrando en la práctica un efecto parecido al de un servidor compartido, pero implementado fuera del proceso `postgres` mismo. Oracle, por su parte, ofrece Shared Server como alternativa nativa dentro del propio motor. La diferencia de fondo es **dónde vive esa capacidad de multiplexado**: integrada en el motor (Oracle) o delegada a una capa externa (PostgreSQL).

### 2.3. Memoria compartida frente a memoria privada

Independientemente del modelo de ejecución, todo proceso de un RDBMS necesita dos tipos de memoria:

- **Memoria compartida (shared memory):** contiene estructuras que deben ser consistentes y visibles para todos los procesos: la caché de bloques/páginas de datos, información sobre transacciones en curso, estructuras de bloqueo, y —en ambos motores— un área de trabajo donde se acumulan temporalmente los registros que describen cambios antes de escribirse en el log de transacciones (WAL en PostgreSQL, redo log buffer en Oracle).
- **Memoria privada (private memory):** contiene estructuras que solo necesita un proceso concreto: el estado de ejecución de la sentencia SQL que está procesando, las estructuras necesarias para ordenar o unir filas (`work_mem` en PostgreSQL; SQL Work Areas dentro de la PGA en Oracle), y el estado propio de su sesión.

Esta distinción no es una curiosidad de implementación: es la razón por la que **duplicar la memoria compartida no acelera automáticamente un sistema con muchas conexiones concurrentes**, mientras que **subestimar la memoria privada multiplicada por el número de sesiones activas** es una causa frecuente de agotamiento de memoria del servidor. Un DBA debe presupuestar ambas por separado, no tratarlas como un único número de "memoria de la base de datos".

### 2.4. Memoria del motor frente a memoria del sistema operativo

Ni PostgreSQL ni Oracle operan en el vacío: ambos se ejecutan sobre un sistema operativo que mantiene su **propia caché de páginas de archivos** (*page cache*, en Linux). Cuando un motor lee un bloque que no está en su caché interna (`shared_buffers` o el Database Buffer Cache), la lectura "física" que emite el motor puede, de todas formas, resolverse desde la caché del sistema operativo sin tocar el dispositivo de almacenamiento real.

Esto tiene una consecuencia práctica compartida por ambos motores: la memoria total disponible para "cachear datos" no es solo la que el DBA asigna explícitamente al motor (`shared_buffers` o SGA), sino esa asignación **más** la memoria que el sistema operativo deja libre para su propia caché de archivos. Dimensionar la memoria del motor sin dejar margen para la caché del sistema operativo suele producir peor rendimiento que un reparto equilibrado entre ambas.

---

## 3. Arquitectura y componentes

### 3.1. Correspondencia de componentes entre motores

La siguiente tabla no repite las descripciones ya detalladas en S3D1 y S3D2; alinea los componentes equivalentes para facilitar la traducción conceptual entre motores.

| Función | PostgreSQL (ver S3D1) | Oracle Database (ver S3D2) |
|---|---|---|
| Proceso supervisor de la instancia | `postgres` / postmaster | No existe un proceso único equivalente; el conjunto de background processes se inicia durante `STARTUP NOMOUNT` |
| Unidad de ejecución por conexión | Proceso backend dedicado | Proceso servidor (dedicado o compartido, según configuración) |
| Caché compartida de bloques/páginas de datos | `shared_buffers` | Database Buffer Cache (dentro de la SGA) |
| Área compartida para SQL/metadatos reutilizables | No existe un equivalente centralizado único; la reutilización de planes es más limitada y depende de *prepared statements* | Shared Pool (Library Cache + Data Dictionary Cache) |
| Buffer circular para el log de transacciones antes de escribirse en disco | WAL buffers | Redo Log Buffer |
| Memoria privada de una sesión/proceso | Memoria privada del backend (`work_mem`, `maintenance_work_mem`, etc.) | PGA (incluye SQL Work Areas); UGA según el modelo de servidor |
| Proceso que escribe páginas/bloques modificados a disco | Background writer (parcial) + checkpointer | DBWn (Database Writer) |
| Proceso que escribe el log de transacciones a disco | WAL writer | LGWR (Log Writer) |
| Proceso que coordina checkpoints | Checkpointer | CKPT |
| Mantenimiento automático de espacio/estadísticas | Autovacuum launcher/worker | No tiene equivalente directo: Oracle gestiona el espacio de forma distinta (ver nota más abajo) |

**Nota importante sobre el mantenimiento automático:** esta fila de la tabla ilustra un punto donde **no conviene forzar una equivalencia que no existe**. PostgreSQL necesita `autovacuum` porque su modelo de MVCC conserva versiones antiguas de filas dentro de la misma estructura de tabla, que deben limpiarse explícitamente. Oracle gestiona la consistencia de lectura mediante información de **undo** en tablespaces separados (ver S3D2 §4.3), un mecanismo distinto que no genera el mismo tipo de acumulación dentro de los bloques de la tabla ni requiere un proceso de limpieza equivalente a `autovacuum`. Tratar esto como "lo mismo con otro nombre" es un error conceptual frecuente.

### 3.2. Jerarquía de memoria dentro de cada motor

Ambos motores organizan su memoria en capas, aunque con distinta granularidad:

**PostgreSQL** separa principalmente en dos niveles: memoria compartida (un solo bloque que incluye `shared_buffers`, WAL buffers y estructuras de coordinación) y memoria privada por proceso backend. Dentro de la memoria privada, PostgreSQL no subdivide en "áreas" con nombre propio más allá de parámetros como `work_mem` o `temp_buffers`: son límites que acotan el uso, no regiones de memoria preasignadas con esa etiqueta.

**Oracle** subdivide la memoria compartida (SGA) en componentes con responsabilidades diferenciadas (Buffer Cache, Shared Pool, Redo Log Buffer, Large Pool, Java Pool, Streams Pool — ver S3D2 §3.1.1), y además distingue una tercera área, la **UGA (User Global Area)**, cuya ubicación física depende del modelo de conexión: dentro de la PGA en Dedicated Server, o dentro de la SGA en Shared Server (ver S3D2 §3.1.3). Esta subdivisión más granular refleja un diseño orientado a permitir ajustar y monitorizar cada componente por separado, consistente con el enfoque de Oracle de exponer parámetros y vistas dinámicas (`V$SGASTAT`, `V$PGASTAT`) para cada subárea.

---

## 4. Funcionamiento interno

### 4.1. Asignación de memoria al iniciar la instancia

En ambos motores, el grueso de la memoria compartida se reserva **al iniciar la instancia**, no de forma incremental a medida que se necesita:

- PostgreSQL reserva el segmento de memoria compartida (que incluye `shared_buffers`) cuando el proceso `postgres` arranca. Cambiar `shared_buffers` requiere reiniciar la instancia, porque el tamaño del segmento se fija en ese momento.
- Oracle, durante la etapa **NOMOUNT** (ver S3D2 §4.8), lee los parámetros de inicialización y asigna la SGA completa antes de montar o abrir la base de datos.

La diferencia relevante aparece en la **capacidad de redimensionar en caliente**: Oracle, mediante gestión automática de memoria (`SGA_TARGET`/`SGA_MAX_SIZE` para ASMM, o `MEMORY_TARGET` para AMM — ver S3D2 §3.1.4), puede reasignar memoria entre componentes de la SGA sin reiniciar la instancia, dentro de los límites máximos configurados. PostgreSQL, en cambio, no redimensiona `shared_buffers` en caliente: un cambio de ese parámetro exige reiniciar el servidor. Esta diferencia tiene una consecuencia operativa directa: en Oracle, un ajuste de memoria puede aplicarse sin interrumpir el servicio; en PostgreSQL, el mismo tipo de ajuste normalmente implica una ventana de reinicio.

### 4.2. Cómo coopera un proceso con la memoria compartida

El flujo general, común a ambos motores en su esencia, es:

1. Un proceso (backend de PostgreSQL, o proceso servidor de Oracle) necesita un bloque/página de datos para resolver una operación.
2. Comprueba si ese bloque ya está presente en la caché compartida (`shared_buffers` o Database Buffer Cache).
3. Si está presente, lo reutiliza directamente desde memoria compartida, sin acceder a disco.
4. Si no está presente, lo solicita al subsistema de almacenamiento (posiblemente resuelto por la caché del sistema operativo, como se explicó en 2.4) y lo incorpora a la caché compartida, lo que puede implicar desplazar otro bloque según el algoritmo de reemplazo del motor.
5. Antes de que un proceso pueda modificar una estructura compartida (por ejemplo, marcar un bloque como "sucio" o actualizar una entrada), debe adquirir un mecanismo de sincronización interno —genéricamente llamado **latch** o **lock interno** según el motor y el contexto— que evita que dos procesos modifiquen la misma estructura de memoria simultáneamente y la corrompan.

Este último punto (los mecanismos de sincronización internos) es distinto de los **bloqueos a nivel de fila o tabla** que un DBA observa en el contexto de transacciones de aplicación (como los que se estudian al hablar de concurrencia y aislamiento): aquí se trata de proteger las propias estructuras internas de memoria compartida del motor, una capa más baja e invisible para el usuario final, pero cuya contención excesiva (demasiados procesos esperando el mismo latch) es una causa real de degradación de rendimiento bajo alta concurrencia en ambos motores.

### 4.3. Creación y terminación de unidades de ejecución

Cuando llega una nueva conexión:

- **PostgreSQL:** el proceso principal (postmaster) crea un nuevo proceso del sistema operativo (`fork`, en sistemas Unix/Linux) dedicado a esa conexión. Crear un proceso tiene un costo de sistema operativo medible; esto es parte de por qué un *pooler* de conexiones (que reutiliza procesos backend ya creados para distintas conexiones de cliente) reduce esa sobrecarga en aplicaciones que abren y cierran conexiones con frecuencia.
- **Oracle con Dedicated Server:** el listener, al recibir la solicitud, hace que se cree un proceso servidor dedicado para esa sesión (el mecanismo exacto de creación depende de la plataforma y configuración de conexión).
- **Oracle con Shared Server:** no se crea un proceso nuevo por conexión; un *dispatcher* ya existente coloca la solicitud en una cola, y uno de los procesos servidor compartidos, ya en ejecución, la atiende cuando le corresponde.

Esta diferencia explica por qué Shared Server puede escalar a más sesiones concurrentes con el mismo número de procesos del sistema operativo: el costo de "atender una sesión más" no implica necesariamente crear una nueva unidad de ejecución del sistema operativo.

### 4.4. Interacción con la memoria virtual del sistema operativo

Un aspecto que ambos motores comparten, y que suele pasarse por alto en el diseño inicial de un servidor, es la relación entre la memoria que el motor cree tener asignada y la memoria física realmente disponible:

1. El sistema operativo asigna memoria virtual a los procesos; esa memoria no necesariamente está respaldada por RAM física hasta que se escribe en ella por primera vez.
2. Si la suma de la memoria compartida del motor, la memoria privada de todos los procesos activos, la caché de archivos del sistema operativo y el resto de procesos del servidor excede la RAM física disponible, el sistema operativo puede empezar a usar memoria de intercambio (**swap**), lo que introduce latencias de disco en operaciones que el motor asume que son de memoria.
3. En casos extremos, el **OOM killer** de Linux (el mecanismo que termina procesos para liberar memoria cuando el sistema se queda sin ella) puede terminar un proceso del motor de base de datos para proteger la estabilidad general del sistema operativo, con consecuencias potencialmente graves si el proceso terminado es crítico para la instancia.

Por esta razón, ambos motores recomiendan evitar el *overcommit* de memoria a nivel de sistema operativo para los procesos de la base de datos, y dimensionar la memoria compartida y privada dejando margen explícito, no solo en función de la RAM nominal del servidor.

---

## 5. Conceptos técnicos importantes

### 5.1. HugePages / memoria de páginas grandes

En Linux, la memoria se gestiona habitualmente en páginas de 4 KB. Para segmentos de memoria compartida grandes (la SGA de Oracle, o `shared_buffers` en PostgreSQL cuando es considerable), administrar millones de páginas pequeñas añade una sobrecarga de gestión en el sistema operativo (tablas de páginas más grandes, más entradas que trasladar entre memoria virtual y física).

**HugePages** permite usar páginas de memoria de mayor tamaño (por ejemplo, 2 MB en lugar de 4 KB en muchas configuraciones de Linux), reduciendo esa sobrecarga para segmentos grandes de memoria compartida. Oracle documenta explícitamente el uso de HugePages como práctica recomendada para instancias con SGA considerable en Linux. PostgreSQL también puede configurarse para usar HugePages (parámetro `huge_pages`) cuando `shared_buffers` es suficientemente grande como para que el beneficio sea apreciable.

Esto es un ejemplo de una consideración que **no es específica de un motor de base de datos**, sino del sistema operativo subyacente, y que un DBA debe evaluar igual al desplegar PostgreSQL u Oracle sobre Linux con memoria compartida de tamaño considerable.

### 5.2. Parámetros de kernel para memoria compartida e IPC

Antes de que un motor pueda reservar su segmento de memoria compartida, el sistema operativo debe permitírselo. En versiones y configuraciones donde se usa memoria compartida de tipo System V (tradicional en Unix), existen límites de kernel relevantes:

- `kernel.shmmax` / `kernel.shmall`: límites sobre el tamaño máximo de un segmento de memoria compartida y la cantidad total de memoria compartida del sistema.
- `kernel.sem`: parámetros de semáforos del sistema, otro mecanismo de IPC usado para coordinación entre procesos.

PostgreSQL, en versiones e instalaciones que dependen de memoria compartida System V (el comportamiento exacto depende de la plataforma y la versión), puede fallar al iniciar si estos límites son demasiado bajos para el `shared_buffers` configurado. Oracle, de forma análoga, documenta requisitos de kernel equivalentes para el tamaño de SGA previsto. En instalaciones modernas, ambos motores pueden apoyarse en mecanismos de memoria compartida POSIX o anónima que reducen la dependencia de estos límites clásicos, pero el DBA debe verificar, según la versión y plataforma exactas, qué mecanismo de memoria compartida usa su instalación y si los límites del sistema operativo son suficientes.

### 5.3. Afinidad NUMA

En servidores con varios sockets de CPU, la memoria física puede estar dividida en **nodos NUMA** (*Non-Uniform Memory Access*): cada CPU accede más rápido a la memoria "local" de su propio nodo que a la memoria asociada a otro socket.

Un segmento de memoria compartida grande (SGA u otra memoria compartida considerable) que se distribuye de forma subóptima entre nodos NUMA puede introducir latencia adicional cuando un proceso en un nodo accede a memoria física de otro. Tanto Oracle como PostgreSQL exponen guías de configuración relacionadas con NUMA en servidores de ese tipo (afinidad de procesos, interleaving de memoria), aunque los detalles concretos dependen de la versión del motor, del sistema operativo y del hardware. Este es otro ejemplo de una consideración de la capa de sistema operativo/hardware que afecta a ambos motores por igual, no una característica propia de uno de ellos.

### 5.4. Límites de procesos y descriptores a nivel de sistema operativo

Como cada conexión en el modelo de proceso dedicado (predeterminado en ambos motores, salvo que se use pooling o Shared Server) consume un proceso del sistema operativo, existen límites que deben coordinarse entre el motor y el sistema operativo:

- El número máximo de conexiones configurado en el motor (`max_connections` en PostgreSQL; `PROCESSES`/`SESSIONS` en Oracle) debe ser compatible con los límites del sistema operativo sobre número de procesos por usuario y número de descriptores de archivo abiertos simultáneamente (`ulimit -u`, `ulimit -n` en Linux).
- Si el límite del motor permite más procesos de los que el sistema operativo autoriza para el usuario con el que corre el servicio de base de datos, las conexiones pueden fallar con errores a nivel de sistema operativo en lugar de un rechazo controlado por el propio motor.

---

## 6. Ejemplos ilustrativos

Los siguientes ejemplos son explicativos, orientados a reconocer en el sistema operativo lo que ya se describió conceptualmente; no son una guía de ejecución ni una lista de comandos a reproducir paso a paso.

### 6.1. Observar procesos de PostgreSQL a nivel de sistema operativo

```bash
ps -ef | grep postgres
```

En un servidor PostgreSQL en ejecución, este tipo de listado permite distinguir el proceso principal (postmaster) de los procesos backend asociados a cada conexión activa, y de procesos auxiliares como el checkpointer o el autovacuum launcher — cada uno aparece como un proceso independiente del sistema operativo, consistente con el modelo descrito en la sección 2.2.

### 6.2. Observar procesos de Oracle a nivel de sistema operativo

```bash
ps -ef | grep ora_
```

En una instancia Oracle, los background processes suelen identificarse con un prefijo como `ora_dbw0_`, `ora_lgwr_`, `ora_ckpt_`, seguido del identificador de la instancia (`SID`), lo que permite relacionar directamente el nombre del proceso del sistema operativo con su función dentro de la arquitectura descrita en S3D2 §3.2.3.

### 6.3. Inspeccionar segmentos de memoria compartida de tipo System V

```bash
ipcs -m
```

Cuando un motor utiliza memoria compartida de tipo System V, este comando lista los segmentos existentes, su tamaño y el proceso propietario. Es una forma de verificar, a nivel de sistema operativo, que el segmento de memoria compartida reservado corresponde al tamaño esperado según la configuración del motor (`shared_buffers` o la SGA).

### 6.4. Diferencia conceptual reflejada en una métrica

Si se observa que `free -h` en Linux muestra poca memoria "libre" pero una cantidad considerable "disponible" (*available*), esto suele reflejar exactamente el principio descrito en la sección 2.4: buena parte de la memoria "usada" es en realidad caché de archivos del sistema operativo, que puede liberarse si un proceso —como un backend de PostgreSQL o un proceso servidor de Oracle— la necesita.

---

## 7. Enfoque profesional DBA

- **No confundir memoria asignada con memoria garantizada en caliente.** Un DBA debe saber, para el motor que administra, qué parámetros de memoria requieren reinicio y cuáles pueden ajustarse sin interrumpir el servicio (en Oracle, dentro de los límites de ASMM/AMM; en PostgreSQL, prácticamente ninguno de los relacionados con memoria compartida).
- **Dimensionar considerando el modelo de ejecución.** En PostgreSQL, antes de subir `max_connections` hay que evaluar cuántos procesos adicionales del sistema operativo soportará el servidor y si conviene, en su lugar, introducir un *pooler*. En Oracle, antes de añadir sesiones hay que decidir si el patrón de conexión (persistente y numeroso, o intermitente y masivo) justifica evaluar Shared Server en lugar de simplemente escalar Dedicated Server.
- **Separar presupuesto de memoria compartida y memoria privada.** Un error de dimensionamiento frecuente es calcular la memoria total del servidor considerando solo la memoria compartida (`shared_buffers` o SGA) y olvidar que la memoria privada (`work_mem` × operaciones concurrentes, o las SQL Work Areas dentro de PGA) puede multiplicarse por el número de sesiones activas y de operaciones por sesión.
- **Dejar margen para la caché del sistema operativo.** Asignar toda la RAM disponible a la memoria compartida del motor, sin dejar margen para la caché de archivos del sistema operativo y para el resto de procesos del servidor, generalmente degrada el rendimiento en lugar de mejorarlo.
- **Validar los límites del sistema operativo antes de un cambio de capacidad.** Aumentar `shared_buffers`, la SGA, `max_connections` o `PROCESSES` sin revisar los límites de kernel (memoria compartida, semáforos, `ulimit`) puede provocar que la instancia no inicie o que las conexiones fallen, incluso si la configuración del motor es, en sí misma, correcta.
- **Vigilar el uso de swap y el riesgo de OOM.** La aparición de actividad de swap en un servidor de base de datos es, casi siempre, una señal de que la memoria total configurada (compartida más privada estimada) excede la capacidad real del servidor, y debe tratarse como una alerta de capacidad, no como un parámetro a ignorar.
- **Entender qué comparación entre motores es válida y cuál no.** Trasladar un valor de `shared_buffers` validado en un servidor PostgreSQL como si fuera directamente un tamaño de SGA válido para Oracle (o viceversa) ignora que ambas arquitecturas de memoria tienen subdivisiones, comportamientos de redimensionado y patrones de uso distintos.

---

## 8. Consideraciones técnicas

- **El modelo de proceso por conexión no escala indefinidamente en ningún motor.** Tanto el Dedicated Server de Oracle como el modelo de backend de PostgreSQL consumen un proceso del sistema operativo por conexión activa; ambos ecosistemas han desarrollado soluciones para ese límite (Shared Server en Oracle; poolers externos como PgBouncer o Pgpool-II en PostgreSQL), pero ninguna es automática por defecto.
- **La capacidad de redimensionar memoria en caliente no es equivalente entre motores.** Oracle con ASMM/AMM puede reasignar memoria entre componentes de la SGA sin reiniciar; PostgreSQL requiere reinicio para cambios en `shared_buffers`. Esto afecta directamente la planificación de ventanas de mantenimiento.
- **El mantenimiento de versiones de filas no tiene equivalente directo entre motores.** El `autovacuum` de PostgreSQL y el mecanismo de undo de Oracle resuelven el mismo problema general (consistencia de lectura ante concurrencia) con estructuras y procesos completamente distintos; no deben tratarse como mecanismos intercambiables en la planificación de mantenimiento.
- **Las consideraciones de sistema operativo (HugePages, NUMA, límites de kernel, swap) son independientes del motor** y deben evaluarse para cualquier RDBMS que use memoria compartida de tamaño considerable, no solo para uno en particular.
- **Esta capa de arquitectura depende fuertemente de versión y plataforma.** Los mecanismos exactos de IPC utilizados (System V, POSIX, memoria anónima), los parámetros de gestión automática de memoria disponibles, y los valores predeterminados de kernel varían entre versiones de PostgreSQL, versiones de Oracle, distribuciones de Linux y otros sistemas operativos soportados. La documentación de la versión y plataforma exactas debe ser siempre la referencia final, no supuestos heredados de otra instalación.

---

## 9. Resumen conceptual

| Concepto | Idea central |
|---|---|
| Memoria compartida | Segmento de memoria accesible por varios procesos del motor; permite reutilizar datos en caché sin volver a leerlos de disco. |
| Memoria privada | Memoria exclusiva de un proceso/sesión; crece con operaciones de ordenamiento, hash y estado de sesión. |
| Proceso por conexión | Modelo predeterminado en PostgreSQL (backend) y en Oracle Dedicated Server; escala linealmente con el número de conexiones. |
| Servidor compartido | Modelo opcional de Oracle (Shared Server) donde dispatchers reparten solicitudes entre procesos trabajadores reutilizables. |
| Caché del sistema operativo | Caché de archivos independiente de la caché del motor; reduce lecturas físicas incluso cuando el motor reporta una lectura "física". |
| Latches / sincronización interna | Mecanismos que protegen las estructuras internas de memoria compartida frente a modificaciones concurrentes; distintos de los bloqueos de fila/tabla visibles a nivel de aplicación. |
| Redimensionado en caliente | Posible de forma acotada en Oracle (ASMM/AMM); no disponible para `shared_buffers` en PostgreSQL, que requiere reinicio. |
| HugePages | Páginas de memoria de mayor tamaño que reducen la sobrecarga de gestión para segmentos de memoria compartida grandes; aplicable a ambos motores sobre Linux. |
| NUMA | Topología de memoria en servidores multi-socket que puede introducir latencia si la memoria compartida se distribuye de forma subóptima entre nodos. |
| Swap y OOM | Señales de que la memoria total configurada (compartida + privada estimada) excede la capacidad física real del servidor; riesgo compartido por ambos motores. |
| autovacuum vs. undo | Mecanismos no equivalentes para resolver consistencia de lectura ante concurrencia; específicos de cada motor, no intercambiables conceptualmente. |

### Documentación oficial

- [PostgreSQL — Resource Consumption (Memory)](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [PostgreSQL — Managing Kernel Resources](https://www.postgresql.org/docs/current/kernel-resources.html)
- [PostgreSQL — Overview of PostgreSQL Internals](https://www.postgresql.org/docs/current/overview.html)
- [Oracle Database Concepts — Memory Architecture](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/memory-architecture.html)
- [Oracle Database Concepts — Process Architecture](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/process-architecture.html)
- [Oracle Database Administrator's Guide — Managing Memory](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-memory.html)
