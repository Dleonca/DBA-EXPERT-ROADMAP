# Examen diario — Semana 48, Día 2: Broker

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 48, Día 2: *Broker*), `FUNDAMENTALS/S48D2_BROKER.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de administración):**
  - Configuración, miembros, propiedades y estados.
  - DMON, archivos de configuración y DGMGRL.
  - Creación, validación y supervisión.
  - *Switchover*, *failover* y reincorporación con el Broker.
  - Coherencia entre Broker y parámetros.
  - Seguridad de las conexiones.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Fast-Start Failover y Observer → Semana 48, Día 3; modos de protección → Día 4; análisis del retraso → Día 5.
  - RAC y Clusterware → Semana 49.
  - Cambio de papel con SQL (Semana 47, Día 5) se da por conocido.

---

## Sección teórica

1. ¿Qué ventajas ofrece el Broker frente a las órdenes SQL manuales?

2. ¿Qué hacen DMON y los archivos de configuración?

3. ¿Por qué se dice que el Broker es la fuente de verdad?

4. Diferencia una propiedad y un estado. Da un ejemplo de cada uno.

5. ¿Por qué el Broker necesita conectar con una instancia detenida?

6. ¿Qué comprueba `VALIDATE DATABASE` que no muestra `SHOW CONFIGURATION`?

7. Compara `FAILOVER TO` y `FAILOVER TO … IMMEDIATE`.

8. ¿Qué hace `REINSTATE DATABASE` y qué requisito tiene?

9. ¿Por qué se recomienda `SYSDG` y un *wallet*?

---

## Sección práctica

**Ejercicio 1. Crear la configuración.** Primaria `ORCL_MAD` y *standby* física `ORCL_BCN`.

a) Escribe los parámetros necesarios en cada miembro.
b) Escribe las órdenes de DGMGRL para crear, añadir y habilitar.
c) ¿Crea el Broker la *standby*? Justifica.
d) Escribe dos comprobaciones posteriores.
e) En RAC, ¿dónde se guardan los archivos de configuración?

**Ejercicio 2. Interpretar el estado.**

```text
Configuration - dg_erp
  Protection Mode: MaxPerformance
  ORCL_MAD - Primary database
    ORCL_BCN - Physical standby database
      Warning: ORA-16853: apply lag has exceeded specified threshold
Configuration Status: WARNING

Database - ORCL_BCN
  Intended State:  APPLY-ON
  Transport Lag:   0 seconds
  Apply Lag:       9 minutes
```

a) ¿Hay redo sin recibir?
b) ¿Qué significa `Intended State: APPLY-ON`? ¿Garantiza que se está aplicando?
c) ¿Qué propiedad ha provocado el aviso?
d) ¿Qué fuentes consultas para encontrar la causa?
e) ¿Harías ahora un *switchover* planificado?

**Ejercicio 3. Corregir una inconsistencia.**

```text
PROPERTY_NAME  MEMORY_VALUE  SPFILE_VALUE  BROKER_VALUE
LogXptMode     ASYNC         ASYNC         SYNC
```

a) ¿Qué ha ocurrido?
b) ¿Cuál es el valor que está actuando ahora? ¿Qué riesgo tiene?
c) Escribe la corrección para mantener `SYNC`.
d) Un DBA detiene la aplicación con SQL para un mantenimiento. ¿Qué debería haber escrito?
e) Redacta una norma de equipo de dos frases.

**Ejercicio 4. Cambiar los papeles.**

a) Escribe la validación y el *switchover*.
b) El cambio termina, pero `ORCL_MAD` no se reinicia como *standby*. ¿Qué causa buscas primero?
c) ¿Cómo completas la operación?
d) Días después se pierde la primaria. Escribe el *failover* recomendado y justifica la variante.
e) La antigua primaria vuelve. Escribe la orden. ¿Qué haces si no tenía Flashback?

**Ejercicio 5. Automatizar la vigilancia.**

a) Escribe un comando que muestre el estado sin entrar en DGMGRL de forma interactiva y sin contraseña en claro.
b) ¿Qué palabras buscas para decidir si está bien, en aviso o en error?
c) Escribe umbrales de 30 s para el transporte y 120 s para la aplicación.
d) ¿Qué dos registros consultas ante un error?
e) ¿Qué respaldarías de la propia configuración y por qué?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Gestión central, validación, supervisión y cambios coordinados en una orden. |
| T2 | Ejecuta y coordina en cada miembro; guardan la definición, sincronizada. |
| T3 | Genera los parámetros y puede sobrescribir los cambios externos. |
| T4 | Atributo configurable, `LogXptMode`; situación operativa, `APPLY-ON`. |
| T5 | Debe reiniciar la antigua primaria durante el cambio. |
| T6 | Preparación para cambiar de papel: *redo logs*, Flashback, archivos y parámetros. |
| T7 | Aplica todo lo recibido; lo omite, con más pérdida y posible daño a otras *standbys*. |
| T8 | Convierte la antigua primaria en *standby*; necesita Flashback Database. |
| T9 | Menos privilegios y ninguna contraseña a la vista. |
| P1 | a) `DG_BROKER_START = TRUE` y los dos archivos. b) `CREATE CONFIGURATION … PRIMARY DATABASE IS`, `ADD DATABASE`, `ENABLE CONFIGURATION`. c) No con estas órdenes: ya debe existir. d) `SHOW CONFIGURATION` y `VALIDATE DATABASE`. e) En almacenamiento compartido, como ASM. |
| P2 | a) No. b) Es el estado deseado; no lo garantiza. c) `ApplyLagThreshold`. d) Procesos, tasa de aplicación, huecos, *alert log* y registro del Broker. e) No hasta que se ponga al día. |
| P3 | a) Un cambio fuera del Broker. b) `ASYNC`: posible pérdida no prevista. c) `EDIT DATABASE … SET PROPERTY LogXptMode = 'SYNC'`. d) `EDIT DATABASE … SET STATE = 'APPLY-OFF'`. e) Todo cambio, por el Broker; revisar inconsistencias después. |
| P4 | a) `VALIDATE DATABASE ORCL_BCN` y `SWITCHOVER TO ORCL_BCN`. b) Servicio estático o conexión a la instancia detenida. c) Montarla manualmente y comprobar aplicación y configuración. d) `FAILOVER TO` completo: menor pérdida. e) `REINSTATE DATABASE ORCL_MAD`; reconstruirla. |
| P5 | a) `dgmgrl` con `/@alias`, *wallet* y `"show configuration"`. b) `SUCCESS`, `WARNING` y `ERROR`. c) `TransportLagThreshold = 30` y `ApplyLagThreshold = 120`. d) `drc<SID>.log` y *alert log*. e) Archivos de configuración o las órdenes que la recrean. |
