# Semana 41 · Día 4 — Backup y recuperación avanzada: Restore validation

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 10 — Backup y recuperación avanzada
> **Tema:** Restore validation (validación de restauraciones)
> **Motor:** PostgreSQL (referencia: versiones 16, 17 y 18; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

La **validación de restauraciones** es el conjunto de comprobaciones que demuestran, con evidencia, que un backup **puede restaurarse** y que el resultado es una base de datos **íntegra, completa y utilizable**, dentro del tiempo requerido. No basta con que el proceso de backup termine sin errores: se valida el **resultado de restaurarlo**.

### 1.2 Propósito

- Detectar **antes del incidente** que un backup está incompleto, corrupto o es irrestaurable.
- Verificar que la **cadena de WAL** permite llegar hasta donde se espera.
- **Medir el RTO real** y compararlo con el acordado.
- Comprobar que el **procedimiento** (runbook) funciona y que el equipo sabe ejecutarlo.
- Aportar **evidencia** para auditorías y requisitos normativos.

### 1.3 Importancia

Un principio clásico de la administración de sistemas: **"un backup que no se ha restaurado no es un backup, es una esperanza"**. Las causas por las que un backup falla al restaurarse son variadas y, sin validación, se descubren en el peor momento:

- El archivado de WAL estuvo fallando semanas y nadie lo detectó.
- El script de backup excluía un tablespace añadido después.
- Los archivos del backup se corrompieron en el almacenamiento.
- La clave de cifrado de los backups se perdió.
- La versión de PostgreSQL disponible para restaurar no coincide.
- La restauración tarda 14 horas cuando el RTO acordado es de 2.
- Los datos del origen ya estaban corruptos al respaldarse.

---

## 2. Fundamentos y conceptos

### 2.1 Niveles de validación

La validación es progresiva: cada nivel detecta problemas que el anterior no puede detectar.

| Nivel | Pregunta | Ejemplos de comprobación |
|---|---|---|
| **1. Ejecución del backup** | ¿El proceso terminó correctamente? | Código de salida, log, tamaño razonable, duración |
| **2. Integridad del backup** | ¿Los archivos están completos y sin alteraciones? | Manifiesto + `pg_verifybackup`, checksums de la herramienta, lectura del archivo de dump |
| **3. Continuidad del WAL** | ¿Está todo el WAL necesario? | Secuencia sin huecos desde el inicio del backup, archivos `.history` |
| **4. Restaurabilidad** | ¿Arranca un servidor con ese backup y alcanza la consistencia? | Restauración completa en un entorno aislado |
| **5. Integridad de los datos** | ¿Los datos y estructuras internas son correctos? | `amcheck`/`pg_amcheck`, checksums de página, lectura completa de tablas |
| **6. Completitud lógica** | ¿Están todos los objetos y datos esperados? | Recuento de objetos, filas en tablas críticas, comparación con el origen |
| **7. Funcionalidad** | ¿La aplicación funciona contra la base restaurada? | Pruebas funcionales o de humo |
| **8. Tiempo** | ¿Se cumple el RTO? | Duración medida de cada fase |
| **9. Procedimiento y personas** | ¿El equipo puede ejecutarlo según el runbook? | Simulacros |

Los niveles 1–3 se automatizan en **cada** backup; los niveles 4–8, en restauraciones **periódicas**; el nivel 9, en **simulacros** programados.

### 2.2 Validar el backup vs validar los datos

- **Validar el backup** comprueba que la copia es fiel al origen (no se corrompió al copiarla ni al almacenarla).
- **Validar los datos** comprueba que lo que se copió era correcto.

Un backup puede ser una copia perfecta de un clúster **ya corrupto**. Por eso la validación incluye comprobaciones sobre los datos restaurados (amcheck, checksums), que también sirven para detectar corrupción silenciosa en producción.

### 2.3 Tipos de corrupción a detectar

| Tipo | Ejemplo | Detección |
|---|---|---|
| **Del archivo de backup** | Un archivo truncado o alterado en el repositorio | Manifiesto, checksums de la herramienta |
| **De página física** | Bits alterados en un bloque de datos | Checksums de datos (`data_checksums`) |
| **Estructural de índices** | Un índice B-tree con claves desordenadas o que no corresponde a la tabla | `amcheck` (`bt_index_check`, `bt_index_parent_check`) |
| **Estructural de tablas** | Tuplas con cabeceras inválidas, referencias TOAST rotas | `amcheck` (`verify_heapam`) |
| **Lógica** | Datos incoherentes con las reglas de negocio | Consultas de validación propias |
| **Por collation** | Índices de texto inválidos tras cambiar la biblioteca de collations del sistema | `amcheck` sobre índices de texto |

### 2.4 Entorno de validación

La validación se realiza en un **entorno aislado**:

- Servidor (o contenedor/VM) independiente, con la **misma versión mayor** de PostgreSQL y bibliotecas compatibles.
- **Sin conexión** con producción: no debe archivar en el repositorio de producción, conectarse a primarios, consumir publicaciones lógicas ni ejecutar trabajos programados.
- Con **protección de datos** equivalente a producción: el backup restaurado contiene datos reales.
- Idealmente, con recursos comparables a los de recuperación real, para que la medición del RTO sea representativa.

---

## 3. Arquitectura y componentes

### 3.1 Herramientas nativas

| Herramienta | Función | Requisitos |
|---|---|---|
| **`pg_verifybackup`** (PG 13+) | Verifica un backup de `pg_basebackup` contra su manifiesto (archivos, tamaños, checksums) y el WAL necesario | Backup con manifiesto; formato tar soportado desde PG 18 |
| **`pg_waldump`** | Lee y decodifica WAL; detecta segmentos ilegibles | Misma versión mayor |
| **`pg_restore -l`** | Lee el TOC de un dump; confirma que el archivo es legible | Formatos custom/directory/tar |
| **`pg_checksums --check`** (PG 12+) | Verifica los checksums de todas las páginas de un clúster **detenido** | Clúster detenido y con checksums habilitados |
| **Extensión `amcheck`** | Funciones SQL para verificar índices B-tree y tablas (`verify_heapam`, PG 14+) | Extensión instalada en la base de datos |
| **`pg_amcheck`** (PG 14+) | Cliente que ejecuta las comprobaciones de `amcheck` sobre una o varias bases de datos | `amcheck` instalada (o `--install-missing`) |
| **`pg_controldata`** | Muestra el estado del clúster (`pg_control`) | Acceso al directorio de datos |

### 3.2 Herramientas de terceros

Las herramientas de backup especializadas suelen incluir verificación propia (por ejemplo, comprobación de checksums de todos los archivos del repositorio, verificación de la continuidad del WAL archivado), y algunas permiten automatizar restauraciones de prueba. Su uso no sustituye la restauración real, pero la complementa.

### 3.3 Componentes de un proceso automatizado de validación

```text
┌───────────────────┐   1. selecciona backup + WAL      ┌───────────────────────────┐
│ Orquestador       │ ─────────────────────────────────►│ Repositorio de backups    │
│ (cron, CI, Ansible│                                   └───────────────────────────┘
│  scripts)         │   2. provisiona entorno aislado   ┌───────────────────────────┐
│                   │ ─────────────────────────────────►│ Servidor de validación    │
│                   │   3. restaura + recupera          │  PostgreSQL misma versión │
│                   │   4. ejecuta comprobaciones       │  archive_mode = off       │
│                   │   5. mide tiempos                 │  sin acceso a producción  │
│                   │ ◄─────────────── resultados ──────│                           │
│                   │   6. destruye el entorno          └───────────────────────────┘
│                   │   7. informa / alerta
└───────────────────┘
```

---

## 4. Funcionamiento interno: proceso de validación paso a paso

### 4.1 Validación de un backup físico con PITR

1. **Seleccionar** el backup base a validar (por ejemplo, el más reciente, o uno aleatorio de la retención) y un **objetivo** de recuperación (por ejemplo, "el final del WAL disponible" o una hora concreta).
2. **Verificar el backup** antes de restaurarlo: `pg_verifybackup` o la verificación de la herramienta.
3. **Comprobar la continuidad del WAL** desde el inicio del backup hasta el objetivo (ver 5.3).
4. **Restaurar** en el entorno aislado: copiar archivos, colocar tablespaces, `backup_label` en su sitio.
5. **Aislar la configuración:** `archive_mode = off`, puerto distinto, `pg_hba.conf` restrictivo, sin `primary_conninfo`.
6. **Configurar la recuperación** (`restore_command`, objetivo, `recovery_target_action = 'promote'` o `pause`) y crear `recovery.signal`.
7. **Arrancar** y comprobar en el log: inicio del redo, punto de consistencia alcanzado, objetivo alcanzado, sin errores.
8. **Promover** (si se usó `pause`).
9. **Deshabilitar** elementos con efectos externos antes de abrir a pruebas: suscripciones lógicas, trabajos programados.
10. **Comprobar los datos**: amcheck/`pg_amcheck`, recuentos, consultas de validación, últimas transacciones esperadas.
11. **Ejecutar pruebas funcionales** si hay una batería disponible.
12. **Registrar tiempos** de cada fase y compararlos con el RTO.
13. **Destruir el entorno** de forma segura.
14. **Informar**: resultado, tiempos, incidencias, acciones correctivas.

### 4.2 Validación de un backup lógico

1. **Leer el TOC** (`pg_restore -l`): confirma que el archivo es legible y muestra su contenido.
2. **Restaurar** en una base de datos vacía de un servidor aislado (con los globales previamente restaurados), con `--exit-on-error` o revisando el informe de errores.
3. **Recolectar estadísticas** (`ANALYZE`) y ejecutar comprobaciones de completitud.
4. **Comparar** con el origen: número de objetos por tipo, recuentos de filas en tablas críticas, presencia de restricciones e índices.

### 4.3 Qué indica el log en una validación correcta

```text
LOG:  starting point-in-time recovery to 2026-12-17 06:00:00+00
LOG:  starting backup recovery with redo LSN A/3F000028, checkpoint LSN A/3F000060, on timeline ID 1
LOG:  restored log file "000000010000000A0000003F" from archive
LOG:  redo starts at A/3F000028
...
LOG:  completed backup recovery with redo LSN A/3F000028 and end LSN A/44000100
LOG:  consistent recovery state reached at A/44000100
...
LOG:  recovery stopping before commit of transaction 9301877, time 2026-12-17 06:00:00.418+00
LOG:  redo done at B/1200A3F8 system usage: CPU: user: 812.40 s, system: 95.12 s, elapsed: 1630.55 s
LOG:  selected new timeline ID: 2
LOG:  archive recovery complete
LOG:  database system is ready to accept connections
```

**Hitos a verificar:** inicio desde el LSN del `backup_label`, consistencia alcanzada, objetivo alcanzado (no "fin de WAL" inesperado), duración del redo (`elapsed`), nueva timeline, base de datos disponible. Los textos exactos varían entre versiones.

---

## 5. Conceptos técnicos importantes

### 5.1 `amcheck` y `pg_amcheck`

`amcheck` verifica invariantes estructurales:

| Función | Comprueba | Bloqueo |
|---|---|---|
| `bt_index_check(index, heapallindexed)` | Orden de claves en cada página B-tree; con `heapallindexed = true`, que cada tupla de la tabla tenga su entrada en el índice | `AccessShareLock` (compatible con uso normal) |
| `bt_index_parent_check(index, heapallindexed, rootdescend)` | Lo anterior más relaciones entre páginas padre e hijas | `ShareLock` (bloquea escrituras en la tabla) |
| `verify_heapam(relation, ...)` (PG 14+) | Cabeceras de tuplas, punteros, información de visibilidad, referencias TOAST | `AccessShareLock` |
| `gin_index_check` (PG 18+) | Estructura de índices GIN | — |

**`pg_amcheck`** ejecuta estas comprobaciones a escala (todas las tablas e índices de una o varias bases de datos, en paralelo con `-j`). En un entorno de validación aislado, las comprobaciones más estrictas (`--parent-check`, `--heapallindexed`) pueden ejecutarse sin preocuparse por el bloqueo de producción.

### 5.2 Checksums de datos

- Si el clúster tiene checksums, cualquier lectura de una página corrupta produce un error (`invalid page in block ...`) o una advertencia de checksum.
- `pg_basebackup` verifica checksums al copiar (S40D5).
- `pg_checksums --check` verifica todas las páginas de un clúster detenido (por ejemplo, el clúster restaurado antes de arrancarlo, o una copia).
- Leer todas las tablas (por ejemplo, con `pg_dump` hacia `/dev/null`) fuerza la lectura de todas sus páginas de datos y TOAST y activa la verificación de checksums de esas páginas, aunque no la de los índices.

### 5.3 Continuidad del WAL

Comprobar que no falta ningún segmento:

- Entre el **primer segmento** indicado en el `backup_label` (o en el manifiesto) y el **último** necesario para el objetivo, todos los nombres consecutivos deben existir en el archivo, para la timeline correspondiente.
- En los cambios de timeline, debe existir el archivo `.history` y el segmento parcial o de transición correspondiente.
- La prueba definitiva es la **recuperación**: si el proceso startup alcanza el objetivo, la cadena era completa hasta ese punto.

### 5.4 Comprobaciones lógicas

Ejemplos de comprobaciones que dependen del negocio:

- Recuentos de filas por tabla crítica frente a valores registrados en el origen en el momento del backup.
- Máximo de columnas de fecha o de identificadores (`max(creado_en)`, `max(id)`) coherente con el momento del objetivo.
- Sumas de control de datos clave (por ejemplo, saldos contables que deben cuadrar).
- Número de objetos por tipo y esquema (tablas, índices, funciones, restricciones) frente al catálogo de producción.
- Validación de restricciones (`NOT VALID` pendientes, claves foráneas).

### 5.5 Medición del RTO

| Fase | Medir |
|---|---|
| Obtención del backup del repositorio | Tiempo de transferencia (crítico con repositorios remotos o en la nube) |
| Restauración de archivos | Tiempo de copia/descompresión |
| Combinación de incrementales (PG 17+) | Tiempo de `pg_combinebackup` |
| Reaplicación de WAL | `elapsed` del redo en el log; volumen de WAL reaplicado |
| Comprobaciones mínimas antes de abrir | Tiempo de validación esencial |
| Total hasta servicio | Comparación con el RTO acordado |

El resultado alimenta decisiones: si el redo de 5 días de WAL tarda demasiado, se aumentará la frecuencia de backups base o se usarán incrementales.

### 5.6 Frecuencia y cobertura

| Validación | Frecuencia orientativa |
|---|---|
| Niveles 1–3 (ejecución, integridad, continuidad del WAL) | Cada backup |
| Restauración completa con PITR y comprobaciones automáticas | Semanal o mensual, según criticidad |
| `pg_amcheck` completo sobre la base restaurada | Con cada restauración de prueba |
| Pruebas funcionales con la aplicación | Periódicamente y tras cambios importantes |
| Simulacro con el equipo siguiendo el runbook | Semestral o anual |
| Validación de backups antiguos (de retención larga) | Muestreo periódico |

La validación debe abarcar **todos los clústeres** y **todos los tipos de backup**, no solo el sistema más importante.

---

## 6. Ejemplos ilustrativos

### 6.1 Verificación de un backup físico

```bash
pg_verifybackup /backups/fisicos/2026-12-16
```

```text
pg_verifybackup: error: "base/16384/24611" has size 8192 on disk but size 16384 in the manifest
pg_verifybackup: error: checksum mismatch for file "base/16384/24620"
```

**Interpretación:** dos archivos del backup no coinciden con lo que el servidor envió: uno con tamaño distinto y otro con contenido alterado. El backup **no es fiable**; hay que investigar el almacenamiento de backups y repetir el backup. Este tipo de fallo solo se descubre verificando.

### 6.2 Comprobar huecos en el archivo de WAL (ilustrativo)

```bash
# Lista los segmentos de la timeline 1 entre dos nombres y detecta saltos en la numeración
ls /archivo_wal/db01 | grep -E '^00000001[0-9A-F]{16}$' | sort > /tmp/segmentos.txt
python3 - /tmp/segmentos.txt <<'EOF'
import sys
segs = [l.strip() for l in open(sys.argv[1])]
def num(s):              # posición lineal del segmento (para segmentos de 16 MB)
    return int(s[8:16], 16) * 256 + int(s[16:24], 16)
for a, b in zip(segs, segs[1:]):
    if num(b) != num(a) + 1:
        print(f"Hueco entre {a} y {b}")
EOF
```

**Qué representa:** una comprobación simple de continuidad: con segmentos de 16 MB hay 256 segmentos por "log id", de modo que la posición lineal es `logid × 256 + segmento`. Es un ejemplo didáctico (no contempla timelines, compresión ni sufijos); las herramientas de backup y la recuperación real son la verificación definitiva.

### 6.3 Configuración de un clúster restaurado para validación

```ini
# postgresql.auto.conf del entorno de validación
port                   = 5499
archive_mode           = off
restore_command        = 'cp /mnt/repo_ro/archivo_wal/db01/%f %p'
recovery_target_time   = '2026-12-17 06:00:00+00'
recovery_target_action = 'promote'
primary_conninfo       = ''
```

```text
# pg_hba.conf del entorno de validación: solo conexiones locales del orquestador
local   all   postgres   peer
```

**Qué representa:** el clúster restaurado no archiva, no se conecta a ningún primario, no acepta conexiones externas y lee el archivo de WAL desde un montaje de **solo lectura** (para que un error no pueda alterar el repositorio de producción).

### 6.4 Neutralizar efectos externos tras la promoción

```sql
-- Suscripciones de replicación lógica: desactivar y desvincular del slot remoto
ALTER SUBSCRIPTION sub_inventario DISABLE;
ALTER SUBSCRIPTION sub_inventario SET (slot_name = NONE);

-- Trabajos programados con pg_cron (si se usa la extensión)
UPDATE cron.job SET active = false;
```

**Qué representa:** evitar que el clúster de validación consuma cambios de otros sistemas o ejecute tareas (envío de correos, integraciones). Lo ideal es que no tenga conectividad de red con esos sistemas; estas medidas son una capa adicional. Al ejecutarse tras la promoción, existe un breve intervalo en que podrían actuar: por eso el aislamiento de red es la protección principal.

### 6.5 Comprobación estructural con `pg_amcheck`

```bash
pg_amcheck -p 5499 -U postgres --all --install-missing \
           --heapallindexed --parent-check -j 8 --progress
```

```text
heap table "erp"."ventas"."pedidos", block 18231, offset 14:
    xmin 9301877 precedes relation freeze threshold 0:12000
btree index "erp"."ventas"."clientes_email_idx":
    ERROR:  item order invariant violated for index "clientes_email_idx"
```

**Interpretación:** se detectan dos problemas: una tupla con información de visibilidad incoherente en `pedidos` y un índice con claves desordenadas (síntoma típico de cambio de collation o de corrupción). Si el mismo problema existe en producción, el backup lo ha copiado fielmente: hay que investigar el origen. Las opciones `--parent-check` y `--heapallindexed` son exhaustivas y costosas; en el entorno aislado no afectan a nadie. Los mensajes reales varían según versión y tipo de problema.

### 6.6 Comprobaciones lógicas registradas en el origen

```sql
-- En producción, justo antes o al momento del backup: registrar valores de referencia
CREATE TABLE IF NOT EXISTS dba.referencia_backup (
    capturado_en timestamptz,
    tabla        text,
    filas        bigint,
    max_id       bigint
);

INSERT INTO dba.referencia_backup
SELECT now(), 'ventas.pedidos', count(*), max(id) FROM ventas.pedidos;
```

```sql
-- En el clúster restaurado: comparar
SELECT r.tabla, r.filas AS filas_origen, (SELECT count(*) FROM ventas.pedidos) AS filas_restauradas,
       r.max_id AS max_id_origen, (SELECT max(id) FROM ventas.pedidos) AS max_id_restaurado
FROM   dba.referencia_backup r
WHERE  r.tabla = 'ventas.pedidos'
ORDER  BY r.capturado_en DESC
LIMIT  1;
```

**Qué representa:** como la tabla de referencia forma parte de la base de datos respaldada, el clúster restaurado contiene los valores capturados en producción y puede compararlos con su propio contenido. Para un PITR a un instante posterior a la captura, los valores restaurados deben ser iguales o mayores; para una restauración del backup exacto, iguales. Es un ejemplo simple de cómo convertir "parece que está bien" en una comprobación objetiva.

### 6.7 Validación de un dump lógico

```bash
# 1. ¿El archivo es legible y contiene lo esperado?
pg_restore -l /backups/logicos/erp_2026-12-17.dump | grep -c 'TABLE DATA'

# 2. Restauración completa en entorno aislado, deteniéndose ante el primer error
createdb -p 5499 -U postgres -T template0 erp_validacion
pg_restore -p 5499 -U postgres -d erp_validacion -j 8 --exit-on-error \
           /backups/logicos/erp_2026-12-17.dump
echo "código de salida: $?"

# 3. Estadísticas y comprobaciones
vacuumdb -p 5499 -U postgres -d erp_validacion --analyze-only
```

**Qué representa:** el ciclo mínimo de validación de un backup lógico: legibilidad, restaurabilidad sin errores y preparación para las comprobaciones lógicas y funcionales.

### 6.8 Informe de validación (estructura)

```text
Validación de restauración — clúster db01 — 2026-12-17
Backup base:            2026-12-14 02:00 (pg_basebackup, 412 GB)
Objetivo:               2026-12-17 06:00:00+00 (PITR)
Integridad backup:      OK (pg_verifybackup)
Continuidad WAL:        OK (A/3F → B/12, 3.284 segmentos)
Restauración archivos:  38 min
Reaplicación WAL:       27 min (51 GB de WAL)
Consistencia:           alcanzada en A/44000100
pg_amcheck:             OK (0 problemas)
Comprobaciones lógicas: OK (12/12)
Pruebas funcionales:    OK (smoke test 24/24)
RTO medido:             1 h 21 min   (RTO acordado: 2 h) ✔
Incidencias:            ninguna
```

**Qué representa:** un informe con evidencia verificable. Acumulados en el tiempo, estos informes muestran tendencias (por ejemplo, el RTO crece con el volumen y se acerca al límite) y sirven como evidencia ante auditorías.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL | Oracle Database |
|---|---|---|
| Verificar backup sin restaurar | `pg_verifybackup`, verificación de la herramienta | RMAN `RESTORE ... VALIDATE`, `VALIDATE BACKUPSET` |
| Verificar bloques del backup | Checksums de página en `pg_basebackup`; manifiesto | RMAN comprueba bloques al respaldar y al validar (`CHECK LOGICAL`) |
| Verificar estructuras de la base | `amcheck` / `pg_amcheck` | `DBVERIFY` (`dbv`), `ANALYZE ... VALIDATE STRUCTURE`, RMAN `VALIDATE DATABASE` |
| Comprobar que la recuperación es posible | Restauración de prueba | `RESTORE DATABASE PREVIEW`, `RECOVER ... TEST` |
| Registro de corrupción | Errores en el log | `V$DATABASE_BLOCK_CORRUPTION` |

Oracle ofrece más comprobaciones integradas en RMAN sin restauración completa; en ambos motores, la prueba definitiva sigue siendo restaurar y abrir la base de datos.

---

## 8. Enfoque profesional DBA

- **Tratar la validación como parte de la estrategia de backup**, con la misma prioridad que el propio backup.
- **Automatizar** la verificación en cada backup y las restauraciones periódicas; alertar ante cualquier fallo.
- **Aislar rigurosamente** el entorno de validación: sin archivado hacia producción, sin conexiones a primarios ni publicadores, repositorio en solo lectura, sin trabajos programados.
- **Validar datos además de archivos:** `pg_amcheck`, checksums y comprobaciones lógicas.
- **Medir y registrar el RTO** en cada prueba; actuar cuando se acerque al límite.
- **Variar los escenarios:** backup más reciente, backup más antiguo de la retención, PITR a horas distintas, restauración desde el repositorio remoto (fuera del sitio).
- **Comprobar dependencias de la restauración:** binarios de la versión correcta, extensiones, claves de cifrado, credenciales de acceso al repositorio, documentación.
- **Realizar simulacros con personas**, no solo procesos automáticos.
- **Conservar evidencia** (informes) para auditorías y para la mejora continua.
- **Proteger los datos** del entorno de validación como si fuera producción, y eliminarlos al terminar.

---

## 9. Consideraciones técnicas

- **`pg_verifybackup` no valida la corrección de los datos**, solo la fidelidad de la copia.
- **`pg_checksums --check` requiere el clúster detenido**; sin checksums habilitados no aporta nada.
- **`bt_index_parent_check` bloquea escrituras**: en producción, preferir `bt_index_check`; en entornos aislados, usar las comprobaciones completas.
- **`amcheck` no cubre todos los tipos de índice** en todas las versiones (B-tree desde hace años; heap desde PG 14; GIN desde PG 18).
- **Un clúster restaurado con `archive_mode = on`** apuntando al mismo repositorio puede contaminar el archivo de producción.
- **Recursos del entorno de validación:** si son mucho menores que los de producción, el RTO medido no es representativo.
- **Restauraciones desde réplicas de almacenamiento local** no prueban la recuperación desde la copia fuera del sitio.
- **Coste:** las restauraciones completas de clústeres grandes consumen tiempo, almacenamiento y cómputo; se planifican y presupuestan.
- **Privacidad:** el entorno de validación contiene datos de producción.

---

## 10. Resumen conceptual

- Un backup solo está **validado** cuando se ha **restaurado** y el resultado se ha comprobado.
- La validación tiene niveles: ejecución, integridad del backup, continuidad del WAL, restaurabilidad, integridad de datos, completitud lógica, funcionalidad, tiempo y procedimiento.
- Herramientas clave: **`pg_verifybackup`**, **`pg_restore -l`**, **`pg_waldump`**, **`pg_checksums --check`**, **`amcheck`/`pg_amcheck`**, y la propia **recuperación**.
- **Validar el backup** (fidelidad) es distinto de **validar los datos** (corrección): un backup fiel puede contener datos corruptos.
- El entorno de validación debe estar **aislado** de producción y proteger los datos.
- Cada prueba debe **medir el RTO** y producir un **informe** con evidencia.
- Automatizar lo repetible y practicar lo humano (simulacros).

---

## 11. Referencias y documentación

- [pg_verifybackup](https://www.postgresql.org/docs/current/app-pgverifybackup.html)
- [amcheck](https://www.postgresql.org/docs/current/amcheck.html)
- [pg_amcheck](https://www.postgresql.org/docs/current/app-pgamcheck.html)
- [pg_checksums](https://www.postgresql.org/docs/current/app-pgchecksums.html)
- [Data Checksums](https://www.postgresql.org/docs/current/checksums.html)
- [pg_waldump](https://www.postgresql.org/docs/current/pgwaldump.html)
- [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html)
- [Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/current/continuous-archiving.html)
- [ALTER SUBSCRIPTION](https://www.postgresql.org/docs/current/sql-altersubscription.html)
- [Oracle Database 19c Backup and Recovery User's Guide — Validating Database Files and Backups](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/) (referencia comparativa)
