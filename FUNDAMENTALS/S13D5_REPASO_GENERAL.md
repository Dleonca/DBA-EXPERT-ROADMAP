# Repaso general de la Etapa I

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** síntesis integradora de la **Etapa I — Fundamentos profesionales** (Semanas 1 a 13), que precede al examen de etapa y al laboratorio integrador ([S13D6](../ACTIVITIES/S13D6_LABORATORIO_INTEGRADOR.md)). No introduce temas nuevos ni repite el contenido de cada día: organiza lo estudiado en un **mapa**, recorre el **camino completo de una sentencia** desde la aplicación hasta el disco conectando todas las capas, identifica los **hilos transversales** (concurrencia, durabilidad, rendimiento, seguridad, operación), consolida la **comparación entre PostgreSQL y Oracle**, reúne los **principios** que se repiten a lo largo de la etapa y muestra, con escenarios explicativos, cómo se combinan los conocimientos para razonar sobre problemas reales. Cada apartado remite a los documentos de origen para el detalle. Motores de referencia: **PostgreSQL** 17/18 y **Oracle Database** 19c y 23ai/26ai.

---

## 1. Introducción

Durante trece semanas se han estudiado temas que, vistos uno a uno, parecen independientes: modelado entidad-relación, procesos del sistema operativo, DNS, MVCC, cursores, estadísticas. El trabajo real de un DBA, sin embargo, casi nunca afecta a un solo tema: una consulta lenta puede deberse al modelo de datos, a las estadísticas, a un bloqueo, a la memoria del servidor o a la red; una conexión que falla puede estar en el DNS, el cortafuegos, el listener, el certificado o `pg_hba.conf`; un dato perdido puede deberse a una caché de disco, a una réplica asíncrona o a un `NOLOGGING`.

El objetivo de este repaso es **conectar** los temas:

- Ver cómo cada capa estudiada participa en algo tan cotidiano como ejecutar una sentencia.
- Reconocer los **hilos** que atraviesan la etapa (por ejemplo, la durabilidad aparece en el sistema de archivos, en ACID, en la replicación y en las cargas masivas).
- Consolidar las **diferencias entre motores** que más importan en la práctica.
- Interiorizar los **principios** de trabajo que se repiten en todas las semanas.

---

## 2. Fundamentos y conceptos: mapa de la etapa

### 2.1. Mes 1 — Fundamentos de bases de datos y arquitectura

| Semana | Temas | Idea central |
| --- | --- | --- |
| 1 | [Rol del DBA](S1D1_ROLDBA.md), [tipos de DBMS](S1D2_DBMS_TYPES.md), [cliente-servidor](S1D3_ARQUITECTURA_CLIENTE_SERVIDOR.md), [OLTP y OLAP](S1D4_OLTP_OLAP.md), [ciclo de vida de los datos](S1D5_CICLO_VIDA_DATOS.md) | El DBA garantiza disponibilidad, integridad, rendimiento y seguridad de los datos a lo largo de todo su ciclo de vida; las cargas transaccionales y analíticas tienen necesidades opuestas |
| 2 | [Modelo ER](S2D1_MODELO_ER.md), [entidades y atributos](S2D2_ENTIDADES_ATRIBUTOS.md), [cardinalidad](S2D3_CARDINALIDAD_RELACIONES.md), [claves y restricciones](S2D4_CLAVES_RESTRICCIONES.md), [normalización](S2D5_NORMALIZACION_1FN_2FN_3FN_BCNF.md) | Un buen modelo evita anomalías y es la base de la integridad y del rendimiento |
| 3 | [Arquitectura de PostgreSQL](S3D1_PostgreSQL_Arquitectura.md), [de Oracle](S3D2_ORACLE_ARQUITECTURA.md), [instancia y base de datos](S3D3_INSTANCIA_BASEDATOS.md), [procesos y memoria](S3D4_PROCESOS_MEMORIA.md), [comparación](S3D5_COMPARACION_MOTORES.md) | Procesos, memoria compartida, archivos de datos y registro de transacciones: la misma idea con implementaciones distintas |
| 4 | [Tipos de datos](S4D1_TIPOS_DATOS.md), [integridad](S4D2_INTEGRIDAD.md), [DDL y DML](S4D3_DDL_DML.md), [restricciones](S4D4_RESTRICCIONES.md), [transacciones básicas](S4D5_TRANSACCIONES_BASICAS.md) | El esquema implementa el modelo; las restricciones y las transacciones garantizan la integridad |

### 2.2. Mes 2 — SQL avanzado y programación

| Semana | Temas | Idea central |
| --- | --- | --- |
| 5 | [JOIN](S5D1_JOIN_AVANZADOS.md), [subconsultas](S5D2_SUBCONSULTAS.md), [EXISTS y operadores](S5D3_EXISTS_OPERADORES.md), [CTE](S5D4_CTE.md), [consultas complejas](S5D5_CONSULTAS_COMPLEJAS.md) | Pensar en conjuntos; cuidar los NULL y la granularidad del resultado |
| 6 | [Funciones de ventana](S6D1_WINDOW_FUNCTIONS.md), [analíticas](S6D2_FUNCIONES_ANALITICAS.md), [recursivas](S6D3_CONSULTAS_RECURSIVAS.md), [vistas](S6D4_VISTAS.md), [vistas materializadas](S6D5_VISTAS_MATERIALIZADAS.md) | Cálculos sobre conjuntos ordenados sin perder el detalle; abstracción y precálculo |
| 7 | [Funciones PostgreSQL](S7D1_FUNCIONES_POSTGRESQL.md), [PL/pgSQL](S7D2_PLPGSQL.md), [procedimientos](S7D3_PROCEDIMIENTOS.md), [triggers](S7D4_TRIGGERS.md), [excepciones](S7D5_MANEJO_EXCEPCIONES.md) | La lógica en el servidor: volatilidad, seguridad, transacciones y subtransacciones |
| 8 | [PL/SQL](S8D1_PLSQL_ORACLE.md), [bloques anónimos](S8D2_BLOQUES_ANONIMOS.md), [procedimientos y funciones](S8D3_PROCEDURES_FUNCTIONS.md), [paquetes](S8D4_PACKAGES.md), [triggers y excepciones](S8D5_TRIGGERS_EXCEPCIONES.md) | El modelo de Oracle: paquetes, estado, dependencias, derechos del propietario |

### 2.3. Mes 3 — Sistemas operativos, redes y SQL profesional

| Semana | Temas | Idea central |
| --- | --- | --- |
| 9 | [Kernel](S9D1_LINUX_KERNEL.md), [procesos y servicios](S9D2_PROCESOS_SERVICIOS.md), [usuarios y permisos](S9D3_USUARIOS_PERMISOS.md), [sistema de archivos](S9D4_ARCHIVOS_FILESYSTEM.md), [memoria y CPU](S9D5_MEMORIA_CPU.md) | La base de datos es un conjunto de procesos que dependen del sistema operativo para memoria, E/S, CPU y seguridad |
| 10 | [TCP/IP](S10D1_TCP_IP.md), [DNS](S10D2_DNS.md), [puertos y sockets](S10D3_PUERTOS_SOCKETS.md), [SSH y cortafuegos](S10D4_SSH_FIREWALL.md), [TLS](S10D5_TLS_CERTIFICADOS.md) | Cada conexión atraviesa varias capas, y cada una puede fallar o ser atacada |
| 11 | [Transacciones](S11D1_TRANSACCIONES.md), [ACID](S11D2_ACID.md), [MVCC](S11D3_MVCC.md), [aislamiento](S11D4_AISLAMIENTO.md), [bloqueos](S11D5_LOCKS_DEADLOCKS.md) | Concurrencia y durabilidad: mecanismos concretos con costes y límites |
| 12 | [PL/pgSQL avanzado](S12D1_PLPGSQL_AVANZADO.md), [cursores](S12D2_CURSORES.md), [SQL dinámico](S12D3_SQL_DINAMICO.md), [PL/SQL avanzado](S12D4_PLSQL_AVANZADO.md), [procesamiento masivo](S12D5_BULK_PROCESSING.md) | El código de base de datos a escala profesional: rendimiento, seguridad, calidad |
| 13 | [SQL tuning](S13D1_SQL_TUNING_BASICO.md), [estadísticas](S13D2_ESTADISTICAS.md), [planes](S13D3_PLANES_EJECUCION.md), [transacciones complejas](S13D4_TRANSACCIONES_COMPLEJAS.md) | Medir, entender y mejorar el SQL y las transacciones con método |

---

## 3. Arquitectura y componentes: el camino completo de una sentencia

El recorrido de una consulta de una aplicación conecta prácticamente todos los temas de la etapa. Para cada paso se indica dónde se estudió.

```text
 Aplicación (pool de conexiones, controlador, ORM)
   │  1. Resolución del nombre del servidor ........................ DNS (S10D2)
   │  2. Conexión TCP al puerto; cortafuegos ........................ TCP/IP, puertos, firewall (S10D1, S10D3, S10D4)
   │  3. Saludo TLS y verificación del certificado .................. TLS (S10D5)
   ▼
 Servidor de base de datos
   │  4. Postmaster / listener acepta; proceso de servidor .......... Arquitectura, procesos (S3D1, S3D2, S3D4, S9D2)
   │  5. Autenticación y control de acceso (pg_hba.conf, usuarios) .. Usuarios y permisos (S9D3), TLS (S10D5)
   │  6. Análisis de la sentencia; cursor / sentencia preparada ..... Cursores (S12D2), SQL dinámico (S12D3)
   │  7. Optimización con estadísticas; elección del plan ........... Tuning, estadísticas, planes (S13D1–S13D3)
   │  8. Ejecución: instantánea MVCC, lecturas consistentes ......... MVCC, aislamiento (S11D3, S11D4)
   │  9. Acceso a páginas/bloques en la caché; E/S si no están ...... Memoria y CPU, sistema de archivos (S9D4, S9D5)
   │ 10. Escrituras: bloqueos de fila, nuevas versiones / undo ...... Bloqueos, MVCC (S11D5, S11D3)
   │ 11. Restricciones, disparadores, lógica en el servidor ......... Integridad, triggers, PL (S4, S7, S8)
   │ 12. COMMIT: WAL/redo sincronizado, réplica síncrona ............ ACID, transacciones (S11D1, S11D2)
   ▼
 Sistema operativo y almacenamiento
   │ 13. Caché de páginas del SO, fsync, sistema de archivos, discos  Sistema de archivos (S9D4)
   ▼
 Resultado devuelto en lotes de filas por la red ..................... Cursores (S12D2), TCP (S10D1)
```

Cada paso tiene sus **modos de fallo** característicos, que se recorren en la sección 6.

---

## 4. Funcionamiento interno: hilos transversales

### 4.1. Concurrencia

| Etapa | Contribución |
| --- | --- |
| Modelo y restricciones (S2, S4) | Los invariantes declarados son la defensa que no depende del código ni de la concurrencia |
| Transacciones básicas (S4D5) | Atomicidad, savepoints, primeras nociones de aislamiento |
| MVCC (S11D3) | Las lecturas no bloquean; cada sentencia ve una instantánea |
| Aislamiento (S11D4) | Qué anomalías permite cada nivel en cada motor; el sesgo de escritura |
| Bloqueos (S11D5) | Conflictos de escritura, colas, deadlocks, DDL en producción |
| Cursores y transacciones largas (S12D2, S11D1) | Instantáneas retenidas, horizonte de `VACUUM`, `ORA-01555` |
| Transacciones complejas (S13D4) | Patrones seguros, orden de bloqueo, idempotencia |

Hilo conductor: **la concurrencia se gestiona con restricciones, escrituras condicionales y orden de bloqueo; las transacciones cortas reducen todos los problemas**.

### 4.2. Durabilidad y recuperabilidad

| Etapa | Contribución |
| --- | --- |
| Ciclo de vida de los datos (S1D5) | Retención, archivado, copias |
| Arquitectura (S3) | WAL/redo, *checkpoints*, archivos de control |
| Sistema de archivos (S9D4) | `fsync`, cachés de escritura, montaje, espacio de `pg_wal` |
| ACID (S11D2) | Escritura anticipada, recuperación, páginas rotas, sumas de verificación, niveles de durabilidad configurables |
| Transacciones (S11D1) | Coste del `COMMIT`, replicación síncrona, ambigüedad del resultado |
| Procesamiento masivo (S12D5) | `NOLOGGING`, `UNLOGGED`: velocidad a cambio de recuperabilidad |

Hilo conductor: **"confirmado" significa algo distinto según la configuración y el hardware; durabilidad no es recuperabilidad**.

### 4.3. Rendimiento

| Etapa | Contribución |
| --- | --- |
| OLTP y OLAP (S1D4), normalización (S2D5) | Diseño adecuado a la carga |
| SQL avanzado (S5, S6) | Pensar en conjuntos; funciones de ventana en lugar de autouniones |
| Programación en el servidor (S7, S8, S12) | Cambios de contexto, procesamiento masivo, planes en caché |
| Sistema operativo (S9D5) | Memoria, *swap*, páginas enormes, CPU |
| Red (S10D1, S12D2) | Viajes de ida y vuelta, tamaño de lote |
| Transacciones (S11D1) | Latencia del `COMMIT`, confirmación agrupada |
| Tuning (S13) | Método, índices, estadísticas, planes |

Hilo conductor: **medir antes de cambiar; la mayor parte del tiempo se va en pocas sentencias; la eficiencia viene de hacer menos trabajo, no de hacerlo más rápido**.

### 4.4. Seguridad

| Etapa | Contribución |
| --- | --- |
| Rol del DBA (S1D1) | Responsabilidad sobre la confidencialidad e integridad |
| Usuarios y permisos del SO (S9D3) | Cuentas de servicio, `sudo`, SELinux, permisos de archivos |
| Red (S10D4, S10D5) | Cortafuegos, SSH endurecido, TLS con verificación |
| Programación (S7D1, S8D3, S12D3, S12D4) | `SECURITY DEFINER`, derechos del propietario, `search_path`, inyección SQL, ACL de red |

Hilo conductor: **defensa en profundidad y privilegios mínimos en cada capa**.

### 4.5. Operación

| Etapa | Contribución |
| --- | --- |
| Procesos y servicios (S9D2) | `systemd`, arranque, límites |
| Diagnóstico de red (S10) | Del síntoma a la capa |
| Bloqueos y transacciones largas (S11) | Árboles de bloqueo, tiempos máximos |
| Despliegues de código (S12D1, S12D4) | Migraciones, `CREATE OR REPLACE`, EBR |
| Estadísticas (S13D2) | Recopilación, preferencias, restauración |

Hilo conductor: **instrumentación permanente, cambios controlados y capacidad de vuelta atrás**.

---

## 5. Conceptos técnicos importantes

### 5.1. PostgreSQL frente a Oracle: las diferencias que más importan

| Ámbito | PostgreSQL | Oracle |
| --- | --- | --- |
| Arquitectura de procesos | Un proceso por conexión (*postmaster* + *backends*) | Procesos dedicados o compartidos; listener separado |
| Versiones de fila | En la tabla; `VACUUM` necesario | En el undo; `ORA-01555` posible |
| `ROLLBACK` | Instantáneo | Proporcional al trabajo |
| Error dentro de una transacción | Aborta la transacción | Revierte solo la sentencia |
| DDL | Transaccional | Confirma implícitamente |
| `SERIALIZABLE` | Serializable de verdad (SSI) | Aislamiento de instantánea |
| `SELECT` y bloqueos | `ACCESS SHARE`: un DDL en cola bloquea las lecturas | Sin bloqueos TM; el DDL falla con `ORA-00054` |
| Deadlock | Aborta la transacción víctima | Revierte la sentencia; la aplicación debe revertir |
| NULL en índices B-tree | Se indexan | Claves totalmente nulas no se indexan |
| Caché de planes | Por sesión (planes genéricos/personalizados) | Compartida (*library cache*); análisis completos con literales |
| Lenguaje de procedimientos | PL/pgSQL sin paquetes; funciones y procedimientos | PL/SQL con paquetes, estado de sesión, dependencias |
| Estadísticas | `ANALYZE` + autovacuum; sin historial (funciones de restauración en la 18) | `DBMS_STATS`, tarea automática, historial, pendientes, bloqueadas |
| Diagnóstico | `pg_stat_*`, `pg_stat_statements`, `auto_explain` | Vistas `V$`, trazas, Statspack; AWR/ASH/SQL Monitor con licencia |
| Control de acceso de red | `pg_hba.conf` | Comprobación de nodos válidos, servicios, listener |
| Cifrado de red | TLS (`sslmode`, `hostssl`) | TLS con wallets; cifrado nativo en retirada |

### 5.2. Principios que se repiten en toda la etapa

| Principio | Dónde aparece |
| --- | --- |
| **Declarar en la base lo que se pueda declarar** (tipos, restricciones, claves) | S2D4, S4D2, S4D4, S11D2, S13D4 |
| **Pensar en conjuntos**: una sentencia antes que un bucle | S5, S6, S7D2, S8D1, S12D5 |
| **Transacciones cortas**, sin esperas externas | S4D5, S11D1, S11D3, S11D5, S13D4 |
| **Variables de enlace** para todos los valores | S8D2, S12D2, S12D3, S13D1 |
| **Medir antes de cambiar** y verificar después | S9D5, S13D1, S13D3 |
| **Privilegios mínimos** y defensa en profundidad | S9D3, S10D4, S10D5, S7D1, S8D3, S12D3 |
| **Velocidad frente a seguridad de los datos**: decisión explícita | S11D2, S12D5 |
| **Conocer las diferencias** entre motores, no suponer que se comportan igual | Todos los documentos |
| **Instrumentar** el código y los procesos | S8D1, S12D4, S13D1 |
| **Cambios controlados** con vuelta atrás | S8D4, S12D1, S13D2 |

### 5.3. Errores frecuentes y su origen

| Síntoma | Capas implicadas (documentos) |
| --- | --- |
| La aplicación no conecta | DNS, cortafuegos, listener/`listen_addresses`, `pg_hba.conf`, TLS (S10) |
| Consultas lentas de repente | Estadísticas, plan genérico, regresión de plan (S13D2, S13D3, S12D1) |
| Tablas que crecen sin parar (PostgreSQL) | Horizonte retenido, autovacuum (S11D3) |
| `ORA-01555` | Undo insuficiente, cursores largos, *fetch across commit* (S11D3, S12D2) |
| Aplicación bloqueada | Transacción abandonada, DDL en cola (S11D5) |
| Datos duplicados | Reintentos sin idempotencia, comprobar-y-actuar (S11D1, S13D4) |
| Saldos o existencias negativos | Anomalías de aislamiento, falta de restricciones (S11D4, S13D4) |
| `ORA-01000` | Fugas de cursores (S12D2) |
| Servidor sin memoria o con *swap* | Configuración de memoria, colecciones sin límite (S9D5, S12D4) |
| Disco lleno de WAL | Archivado o ranuras de replicación, cargas masivas (S9D4, S11D1, S12D5) |
| Escalada de privilegios | SQL dinámico vulnerable con derechos del propietario (S12D3) |

---

## 6. Ejemplos ilustrativos: razonamiento integrado

Los siguientes escenarios son **explicativos**: muestran cómo se encadenan los conocimientos de distintas semanas para razonar sobre un problema. No son ejercicios.

### 6.1. "La pantalla de pedidos tarda 8 segundos desde ayer"

| Paso | Razonamiento | Origen |
| --- | --- | --- |
| 1 | ¿Es la base de datos? El tiempo de las sentencias de esa pantalla en `pg_stat_statements`/`V$SQLSTATS` muestra que una sentencia pasó de 3 ms a 2 s por ejecución | S13D1 |
| 2 | ¿Cambió el plan? `auto_explain` (o AWR) muestra un bucle anidado nuevo | S13D3 |
| 3 | ¿Por qué? El primer error de estimación está en el filtro por fecha: estima 1 fila, hay 40 000 | S13D3 |
| 4 | La fecha consultada es posterior al máximo de las estadísticas: la tabla creció tras una migración y no se ha analizado | S13D2 |
| 5 | Solución inmediata: `ANALYZE`; preventiva: umbral de análisis por tabla | S13D2 |
| 6 | Además, la pantalla ejecuta la sentencia 50 veces (N+1): proponer una consulta única | S13D1 |

### 6.2. "La aplicación nueva no puede conectarse a la base"

| Paso | Razonamiento | Origen |
| --- | --- | --- |
| 1 | `Name or service not known`: el nombre no resuelve → DNS (registro o búsqueda) | S10D2 |
| 2 | Resuelto el nombre, `Connection timed out`: los SYN no llegan → cortafuegos de red o grupo de seguridad (descarte) | S10D1, S10D4 |
| 3 | Abierta la regla, `no pg_hba.conf entry ... SSL off`: el cliente no usa TLS y solo hay reglas `hostssl` | S10D5 |
| 4 | Con `sslmode=verify-full`, `certificate verify failed`: falta la CA en el almacén del cliente | S10D5 |
| 5 | Conectada, `permission denied for table`: privilegios de objeto del rol | S9D3, S4 |

### 6.3. "Aparecieron pedidos con existencias negativas"

| Paso | Razonamiento | Origen |
| --- | --- | --- |
| 1 | El código lee las existencias, comprueba en la aplicación y después actualiza con el valor calculado: patrón comprobar-y-actuar en lectura confirmada | S11D4, S13D4 |
| 2 | Bajo carga, dos transacciones leen el mismo valor: actualización perdida | S11D4 |
| 3 | Corrección: escritura condicional (`existencias = existencias - n WHERE existencias >= n`) y restricción `CHECK (existencias >= 0)` como última defensa | S13D4, S4D4 |
| 4 | Prueba bajo concurrencia con verificación del invariante | S13D4 |

### 6.4. "El disco de PostgreSQL se llena durante la carga mensual"

| Paso | Razonamiento | Origen |
| --- | --- | --- |
| 1 | Lo que crece es `pg_wal`: el archivado no sigue el ritmo de generación de WAL de la carga | S9D4, S11D2 |
| 2 | La carga actualiza toda una tabla con `UPDATE` (versiones nuevas de cada fila, imágenes completas de página) | S11D3, S12D5 |
| 3 | Rediseño: crear y sustituir o particionar; cargar por lotes con pausas; medir el WAL con una muestra | S12D5 |
| 4 | Además, una ranura de replicación de una réplica caída retiene WAL: vigilar y limitar (`max_slot_wal_keep_size`) | S11D1, S11D3 |

### 6.5. "Un usuario de solo lectura pudo borrar datos"

| Paso | Razonamiento | Origen |
| --- | --- | --- |
| 1 | El usuario ejecutó un procedimiento con derechos del propietario que recibe un nombre de tabla | S8D3, S7D1 |
| 2 | El procedimiento concatena el parámetro en SQL dinámico sin validarlo: inyección por identificador | S12D3 |
| 3 | El propietario tenía privilegios amplios: escalada de privilegios | S12D3, S9D3 |
| 4 | Corrección: validación con `regclass`/`DBMS_ASSERT`, lista blanca, privilegios mínimos del propietario, revisión de todo el SQL dinámico (PL/Scope, `pg_proc`) | S12D3, S12D4 |

---

## 7. Enfoque profesional DBA

Al cerrar la Etapa I, el perfil profesional que se ha construido abarca:

- **Diseño**: modelar, normalizar y declarar la integridad; elegir tipos y restricciones adecuados en cada motor.
- **SQL y programación**: escribir consultas por conjuntos, funciones de ventana, vistas, y código de servidor seguro y eficiente en PL/pgSQL y PL/SQL.
- **Plataforma**: entender el sistema operativo y la red sobre los que funciona la base, y diagnosticar problemas que cruzan esas capas.
- **Concurrencia y durabilidad**: conocer los mecanismos reales de cada motor (MVCC, bloqueos, WAL/redo) y sus límites, y diseñar transacciones correctas bajo carga.
- **Rendimiento**: medir, leer planes, gestionar estadísticas e índices, y proponer cambios en el SQL y en las aplicaciones.
- **Criterio comparativo**: no trasladar supuestos de un motor al otro.

La Etapa II se apoya en estos fundamentos para la **administración profunda** de cada motor: instalación avanzada, configuración, memoria, conexiones, registros y ajuste del servidor.

---

## 8. Consideraciones técnicas

Los riesgos que más se han repetido a lo largo de la etapa, reunidos:

| Riesgo | Mitigación principal | Documentos |
| --- | --- | --- |
| Integridad confiada solo a la aplicación | Restricciones declaradas | S2D4, S4D4, S13D4 |
| Transacciones largas o abandonadas | Tiempos máximos, diseño de transacciones | S11D1, S11D3, S11D5 |
| Procesamiento fila a fila | Operaciones por conjuntos y lotes | S7D2, S8D1, S12D5 |
| Literales y SQL dinámico concatenado | Variables de enlace, validación de identificadores | S12D3 |
| Estadísticas obsoletas | Recopilación ajustada por tabla | S13D2 |
| Durabilidad debilitada sin saberlo | Revisión de `fsync`, cachés, `synchronous_commit`, `NOLOGGING` | S9D4, S11D2, S12D5 |
| Conexiones sin cifrar o sin verificar | TLS con verificación | S10D5 |
| Puertos expuestos y accesos SSH débiles | Cortafuegos y endurecimiento | S10D4 |
| Privilegios excesivos en código con derechos del propietario | Privilegios mínimos, revisión de código | S7D1, S8D3, S12D3 |
| Diferencias entre motores ignoradas | Comparación explícita en cada diseño | S3D5 y todos |

---

## 9. Resumen conceptual

- La Etapa I construye los **fundamentos profesionales** en tres bloques: **datos y arquitectura** (Mes 1), **SQL y programación** (Mes 2) y **plataforma, concurrencia y rendimiento** (Mes 3).
- Una sentencia recorre **todas las capas** estudiadas: DNS, TCP, cortafuegos, TLS, procesos del servidor, autenticación, análisis y optimización con estadísticas, MVCC, caché y E/S, bloqueos, restricciones y lógica del servidor, registro de transacciones y almacenamiento.
- Cinco **hilos transversales** atraviesan la etapa: **concurrencia** (restricciones, escrituras condicionales, transacciones cortas), **durabilidad** ("confirmado" depende de la configuración; durabilidad no es recuperabilidad), **rendimiento** (medir; menos trabajo), **seguridad** (defensa en profundidad, privilegios mínimos) y **operación** (instrumentación, cambios controlados).
- PostgreSQL y Oracle comparten conceptos pero difieren en implementaciones con consecuencias prácticas: versiones de fila, `ROLLBACK`, errores en transacciones, DDL, `SERIALIZABLE`, bloqueos de lectura, NULL en índices, caché de planes, paquetes, estadísticas, diagnóstico y licencias.
- Los **principios** recurrentes (declarar, pensar en conjuntos, transacciones cortas, variables de enlace, medir, privilegios mínimos, decisiones explícitas entre velocidad y seguridad, no suponer equivalencias entre motores) son la base del trabajo del DBA en las etapas siguientes.

---

## Referencias y documentación oficial

Las referencias detalladas se encuentran en cada documento de la etapa. Documentación general de referencia:

### PostgreSQL

- [PostgreSQL — Documentación oficial (versión actual)](https://www.postgresql.org/docs/current/)
- [PostgreSQL — Server Administration](https://www.postgresql.org/docs/current/admin.html)
- [PostgreSQL — Internals](https://www.postgresql.org/docs/current/internals.html)
- [PostgreSQL — Release Notes](https://www.postgresql.org/docs/release/)

### Oracle Database

- [Oracle Database 19c — Documentation Library](https://docs.oracle.com/en/database/oracle/oracle-database/19/)
- [Oracle Database 19c — Concepts](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/)
- [Oracle Database 23ai — Documentation Library](https://docs.oracle.com/en/database/oracle/oracle-database/23/)
- [Oracle Database — Licensing Information User Manual](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)
