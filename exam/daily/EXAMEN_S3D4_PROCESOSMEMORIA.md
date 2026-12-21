# Examen diario — Semana 3, Día 4: Procesos y memoria

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 3, Día 4: *Procesos y memoria*), `FUNDAMENTALS/S3D4_PROCESOS_MEMORIA.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database, en comparación conceptual, sobre Linux como sistema operativo de referencia.
- **Temas incluidos (nivel conceptual y comparativo):**
  - La memoria compartida como mecanismo de IPC y por qué ambos motores crean un único segmento al iniciar.
  - Proceso dedicado por conexión frente a servidor compartido con dispatcher; dónde vive el multiplexado (motor o pooler externo).
  - Memoria compartida frente a privada, y memoria del motor frente a la caché del sistema operativo.
  - Correspondencia de componentes entre motores y la falsa equivalencia entre autovacuum y undo.
  - Jerarquía de memoria de cada motor.
  - Asignación al iniciar y redimensionado en caliente (ASMM/AMM frente a reinicio para `shared_buffers`).
  - Cooperación con la caché compartida y latches o sincronización interna frente a bloqueos de fila.
  - Creación de unidades de ejecución por conexión.
  - Memoria virtual, swap y OOM killer.
  - HugePages, parámetros de kernel (`shmmax`, `shmall`, `sem`), NUMA y límites `ulimit`, solo a nivel conceptual.
  - Lectura de los ejemplos (`ps`, `ipcs`, `free`); no se pide ejecutarlos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Comparación general de motores → Semana 3, Día 5.
  - Linux: procesos, servicios, memoria y CPU en la práctica → Semana 9.
  - MVCC, locks y deadlocks → Semana 11.
  - Instalación y requisitos de kernel en la práctica → Semanas 14 y 18.
  - Parámetros de memoria y conexiones de PostgreSQL (ajuste) → Semana 15.
  - SGA y PGA en la práctica → Semana 18; parámetros Oracle → Semana 19.
  - Internals: buffer manager y memory contexts → Semana 27; SGA, shared pool y PGA en profundidad → Semana 31.
  - Latches y waits → Semana 33; capacity planning de RAM → Semana 39.
  - PgBouncer → Semana 50.
  - No se pide calcular valores ni modificar parámetros.

---

## Sección teórica

1. ¿Por qué los procesos del motor necesitan memoria compartida para cooperar? Explica qué problema resuelve el segmento único que PostgreSQL y Oracle crean al iniciar la instancia.

2. Compara el modelo de **proceso dedicado por conexión** con el de **grupo de procesos compartido con dispatcher**. ¿Qué modelo usa cada motor por defecto y dónde vive la capacidad de multiplexado en cada uno?

3. Explica por qué duplicar la memoria compartida no acelera automáticamente un sistema con muchas conexiones, y por qué subestimar la memoria privada es una causa frecuente de agotamiento de memoria.

4. ¿Por qué la memoria disponible para cachear datos no es solo `shared_buffers` o la SGA? ¿Qué ocurre si se asigna toda la RAM al motor?

5. El material advierte que autovacuum y undo no son "lo mismo con otro nombre". Explica por qué.

6. Compara la jerarquía de memoria de PostgreSQL y la de Oracle. ¿Qué significa que `work_mem` sea un límite y no una región preasignada?

7. Explica la diferencia en la capacidad de **redimensionar memoria en caliente** entre ambos motores y su consecuencia operativa.

8. Explica qué son los **latches** o la sincronización interna y en qué se diferencian de los bloqueos de fila o tabla que se observan en las transacciones.

9. Explica la relación entre memoria virtual, swap y el OOM killer. ¿Por qué la aparición de swap debe tratarse como una alerta de capacidad?

---

## Sección práctica

**Ejercicio 1. Correspondencia de componentes.** Para cada función, indica el componente de PostgreSQL y el de Oracle, y señala dónde no existe un equivalente directo:

a) Proceso supervisor de la instancia.
b) Caché compartida de bloques o páginas.
c) Área compartida para SQL y metadatos reutilizables.
d) Buffer del log de transacciones.
e) Memoria privada de una sesión.
f) Escritura de bloques modificados a disco.
g) Escritura del log de transacciones.
h) Mantenimiento automático de versiones de filas.

**Ejercicio 2. Presupuesto de memoria.** Un servidor tiene 64 GB de RAM. Un administrador propone asignar 60 GB a la memoria compartida del motor y subir el límite de conexiones a 1.500 "porque hay memoria de sobra".

a) Identifica los errores conceptuales de la propuesta.
b) Enumera las componentes que deben presupuestarse por separado según el material.
c) Explica qué síntomas del sistema operativo aparecerían si la propuesta se aplica y qué riesgo extremo existe.
*(No se pide calcular valores concretos.)*

**Ejercicio 3. Ventanas de mantenimiento.** Debes aumentar la caché de datos en dos servidores de producción, uno PostgreSQL y otro Oracle con ASMM.

a) Explica cuál de ellos requiere una ventana de reinicio y por qué.
b) ¿Qué límite debe respetarse en Oracle para redimensionar sin reinicio?
c) ¿Qué validaciones del sistema operativo deben hacerse antes del cambio en ambos?

**Ejercicio 4. Diagnóstico de situaciones.** Indica la causa probable según el material y qué debería revisar el DBA:

a) Tras aumentar `shared_buffers`, PostgreSQL no inicia y el error menciona memoria compartida.
b) Al aumentar `max_connections`, algunas conexiones fallan con errores del sistema operativo y no con un rechazo del motor.
c) `free -h` muestra poca memoria "libre" pero bastante "disponible", y alguien quiere reiniciar el servidor "para liberar memoria".
d) Una aplicación abre y cierra miles de conexiones por minuto contra PostgreSQL, con alto consumo de CPU de sistema.
e) En un servidor con dos sockets, una instancia con una SGA muy grande tiene latencias de memoria irregulares.

**Ejercicio 5. Observación en el sistema operativo.** Explica qué esperarías ver y qué concepto ilustra cada caso:

a) Un listado de procesos `postgres` en un servidor con 15 conexiones activas.
b) Un listado de procesos `ora_` en un servidor Oracle con su SID.
c) La salida de `ipcs -m` cuando el motor usa memoria compartida System V.
d) ¿Por qué el material considera HugePages una consideración del sistema operativo y no de un motor concreto?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Cada proceso tiene memoria aislada. La memoria compartida (IPC) permite que todos vean la misma caché sin copiar datos, y que un bloque leído por un proceso se reutilice por otro. |
| T2 | Dedicado: aislamiento, coste lineal. Compartido: menos procesos y más coordinación. PostgreSQL usa backend por conexión, con poolers externos. Oracle usa Dedicated por defecto, con Shared Server nativo opcional. |
| T3 | La memoria compartida es una sola. La privada se multiplica por sesiones y operaciones: hay que presupuestarlas por separado. |
| T4 | La caché del sistema operativo también cachea archivos. Sin margen para ella y para otros procesos, el rendimiento empeora. |
| T5 | PostgreSQL guarda las versiones en la propia tabla y necesita limpieza. Oracle usa undo en tablespaces separados. Son mecanismos distintos. |
| T6 | PostgreSQL: compartida y privada, con parámetros que acotan el uso. Oracle: SGA subdividida, PGA y UGA según el modelo, monitorizables por separado. |
| T7 | Oracle reasigna entre componentes con ASMM/AMM dentro de los máximos. PostgreSQL necesita reiniciar para cambiar `shared_buffers`, lo que implica planificar ventanas. |
| T8 | Los latches protegen las estructuras internas de memoria compartida; son de una capa más baja e invisibles para el usuario. Su contención degrada el rendimiento. Los bloqueos de fila son transaccionales. |
| T9 | La memoria virtual no está respaldada hasta usarse. Si el total excede la RAM, aparece swap con latencia de disco y, en el extremo, el OOM killer termina procesos críticos. |
| P1 | a) postmaster / no hay proceso único en Oracle. b) `shared_buffers` / buffer cache. c) Sin equivalente centralizado en PG / shared pool. d) WAL buffers / redo log buffer. e) Memoria privada del backend / PGA (UGA). f) Bgwriter y checkpointer / DBWn. g) WAL writer / LGWR. h) Autovacuum / sin equivalente directo (undo). |
| P2a | No deja margen para la caché del sistema operativo ni para la memoria privada. Más conexiones implican más procesos. |
| P2b | Compartida, privada (multiplicada por sesiones y operaciones), caché del sistema operativo y resto de procesos. |
| P2c | Swap y latencias; el OOM killer podría terminar procesos del motor. |
| P3a | PostgreSQL: el tamaño del segmento se fija al arrancar. |
| P3b | `SGA_MAX_SIZE` (o el máximo de AMM). |
| P3c | Límites de kernel (memoria compartida, semáforos), HugePages y margen de RAM. |
| P4a | Límites de kernel `shmmax`/`shmall` (System V) insuficientes; depende de la versión y la plataforma. |
| P4b | `ulimit -u` o `ulimit -n` del usuario del servicio. |
| P4c | Es caché del sistema operativo liberable; no hace falta reiniciar. |
| P4d | Coste de `fork` por conexión; usar un pooler. |
| P4e | Distribución NUMA subóptima; revisar afinidad o interleaving según las guías. |
| P5 | a) postmaster, 15 backends y auxiliares como procesos independientes. b) `ora_dbw0_SID`, `ora_lgwr_SID`…, relacionables con su función. c) El segmento con su tamaño y propietario, comparable con la configuración. d) Depende del sistema operativo y del tamaño del segmento compartido, y aplica a ambos motores. |
