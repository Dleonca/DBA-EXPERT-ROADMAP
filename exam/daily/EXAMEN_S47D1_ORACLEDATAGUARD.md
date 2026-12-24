# Examen diario — Semana 47, Día 1: Oracle Data Guard

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 47, Día 1: *Oracle Data Guard*), `FUNDAMENTALS/S47D1_ORACLE_DATA_GUARD.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de arquitectura):**
  - Papeles: primaria, *standby* física, lógica y *snapshot*; Far Sync.
  - Identidad de los miembros.
  - Servicios de transporte, aplicación y cambio de papel.
  - Procesos, *standby redo logs*, parámetros y vistas.
  - Active Data Guard y su licencia.
  - Requisitos y comparación con RAC, GoldenGate, Flashback y RMAN.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Creación de una *standby* → Semana 47, Día 2; transporte → Día 3; aplicación → Día 4; *switchover* → Día 5.
  - Broker, Fast-Start Failover y modos de protección en detalle → Semana 48; RAC → Semana 49.
  - Redo (Semana 33), RMAN (Semana 42) y recuperación (Semana 43) se dan por conocidos.

---

## Sección teórica

1. ¿Qué problema resuelve Data Guard que no resuelve una copia de seguridad?

2. Diferencia *standby* física, lógica y *snapshot*.

3. ¿Qué identificadores son iguales y cuál es distinto entre la primaria y su *standby* física?

4. Describe el recorrido del redo desde la primaria hasta los archivos de datos de la *standby*.

5. ¿Qué aportan los *standby redo logs* y por qué se crean también en la primaria?

6. ¿Qué se puede hacer con Active Data Guard que no se puede hacer sin esa licencia?

7. ¿Por qué se necesita `FORCE LOGGING`?

8. ¿Por qué RAC y Data Guard se complementan?

9. ¿Qué es un hueco de redo y por qué detiene la aplicación?

---

## Sección práctica

**Ejercicio 1. Elegir la solución.** Indica la más adecuada y por qué:

a) Incendio en el centro de datos principal.
b) Fallo de un servidor, con cambio en segundos y los mismos datos.
c) Una tabla borrada hace diez minutos.
d) Recuperar datos de hace ocho meses.
e) Enviar algunas tablas a otro motor de base de datos.
f) Probar una versión de la aplicación con datos reales sin perder la protección.

**Ejercicio 2. Interpretar el estado.**

```text
DB_UNIQUE_NAME DATABASE_ROLE    OPEN_MODE             PROTECTION_MODE     SWITCHOVER_STATUS
ORCL_MAD       PRIMARY          READ WRITE            MAXIMUM PERFORMANCE TO STANDBY
ORCL_BCN       PHYSICAL STANDBY READ ONLY WITH APPLY  MAXIMUM PERFORMANCE NOT ALLOWED
```

a) ¿Qué base recibe las escrituras?
b) ¿Qué licencia exige el modo de apertura de `ORCL_BCN`?
c) ¿Se garantiza no perder datos con ese modo de protección?
d) ¿Qué indica `TO STANDBY`?
e) ¿Qué columnas de `V$DATABASE` consultarías también antes de confiar en esta configuración?

**Ejercicio 3. Leer retrasos y procesos.**

```text
transport lag  +00 00:00:00
apply lag      +00 00:07:00

NAME  ACTION        SEQUENCE#
MRP0  WAIT_FOR_GAP       1501
rfs   IDLE               1520
```

a) ¿Se recibe el redo actual?
b) ¿Por qué no avanza la aplicación?
c) ¿Qué vista muestra lo que falta?
d) ¿Qué dos mecanismos deberían resolverlo automáticamente?
e) ¿Qué proceso recibe el redo y cuál coordina la aplicación?

**Ejercicio 4. Revisar los parámetros.** Explica el problema de cada caso:

a) Ambas bases tienen el mismo `DB_UNIQUE_NAME`.
b) Falta `ORCL_BCN` en `LOG_ARCHIVE_CONFIG`.
c) `STANDBY_FILE_MANAGEMENT = MANUAL` y se añade un archivo de datos.
d) `FAL_SERVER` está vacío en la *standby*.
e) Se cambió la contraseña de `SYS` solo en la primaria y el transporte falla.

**Ejercicio 5. Diseñar una propuesta.** Una empresa tiene la primaria en Madrid, genera picos de 60 MB/s de redo y quiere protección en Lisboa. Su enlace es de 200 Mbit/s y tiene Enterprise Edition, sin opciones.

a) ¿Es suficiente el enlace en los picos? Calcula.
b) ¿Qué transporte propones y qué pérdida puede haber?
c) El director quiere usar Lisboa para informes en tiempo real. Responde.
d) El servidor de Lisboa tiene la mitad de memoria y disco lento. ¿Qué riesgos hay?
e) ¿Se pueden eliminar las copias RMAN? Justifica.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Mantiene una copia casi al día que puede asumir el servicio rápidamente. |
| T2 | Copia de bloques; aplicación de SQL; física abierta temporalmente para escribir. |
| T3 | `DB_NAME` y DBID iguales; `DB_UNIQUE_NAME` distinto. |
| T4 | LGWR, transporte, RFS, *standby redo logs* y MRP. |
| T5 | Aplicación en tiempo real y menos pérdida; se usarán tras cambiar de papel. |
| T6 | Consultar mientras se aplica redo; reparar bloques automáticamente o usar Far Sync. |
| T7 | Las operaciones sin redo dejan bloques inválidos en la *standby*. |
| T8 | Uno cubre el fallo de un nodo; el otro, el de los datos o del sitio. |
| T9 | Redo no recibido; debe aplicarse en orden. |
| P1 | a) Data Guard. b) RAC. c) Flashback. d) RMAN con retención larga. e) GoldenGate o replicación lógica. f) *Snapshot standby*. |
| P2 | a) `ORCL_MAD`. b) Active Data Guard. c) No: transporte asíncrono. d) Puede iniciar un *switchover*. e) `FORCE_LOGGING`, `FLASHBACK_ON` y `PROTECTION_LEVEL`. |
| P3 | a) Sí. b) Falta al menos la secuencia 1501. c) `V$ARCHIVE_GAP`. d) Envío por la primaria y FAL. e) RFS y MRP0. |
| P4 | a) No se distinguen los miembros. b) El destino no pertenece a la configuración. c) Archivo `UNNAMED` y aplicación detenida. d) No puede pedir los logs que faltan. e) El archivo de contraseñas no coincide. |
| P5 | a) 60 MB/s = 480 Mbit/s: no. b) Asíncrono; todo el redo aún no enviado, que crecerá en los picos. c) Requiere Active Data Guard; sin ella, solo lectura con la aplicación detenida. d) Retraso y mal rendimiento si pasa a primaria. e) No: errores propagados y retención histórica. |
