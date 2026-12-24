# Examen diario — Semana 53, Día 4: Logging

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 53, Día 4: *Logging*), `FUNDAMENTALS/S53D4_LOGGING.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y diagnóstico):**
  - Niveles de severidad y contenido de un evento.
  - Texto libre y registros estructurados.
  - Archivos, syslog, journald y tabla de ejecuciones.
  - Identificador de ejecución y correlación con la base.
  - Duración, rotación y retención.
  - Protección de secretos y detección de ausencias.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Programación con cron y timers → Semana 53, Día 5.
  - Registro en Python → Semana 54; plataformas centralizadas y alertas → Semana 60.
  - Bash, funciones y manejo de errores (Semana 53, Días 1 a 3) se dan por conocidos.

---

## Sección teórica

1. Diferencia INFO, WARN y ERROR con un ejemplo de copias para cada uno.

2. ¿Qué campos debe tener un evento para poder correlacionarlo?

3. ¿Qué ventaja tiene el formato clave=valor frente al texto libre? ¿Y JSON?

4. ¿Para qué sirve el identificador de ejecución?

5. ¿Por qué la hora debe incluir la zona o estar en UTC?

6. ¿Qué no debe registrarse nunca?

7. ¿Por qué buscar errores en el log no basta para saber que las copias funcionan?

8. ¿Por qué se registra la duración aunque todo termine bien?

9. ¿Qué riesgo tiene `copytruncate` al rotar?

---

## Sección práctica

**Ejercicio 1. Mejorar mensajes.** Reescribe cada uno con nivel, campos y mensaje:

a) `Hecho`
b) `Error en la base`
c) `Reintentando...`
d) `Poco disco`
e) `Conectando con postgresql://admin:Clave123@db01/erp`

**Ejercicio 2. Analizar un registro.**

```text
2026-12-15T02:00:03+0100 db01 backup.sh[4821] INFO  run=A1 stanza=pg-erp msg="Inicio"
2026-12-15T02:00:04+0100 db01 backup.sh[4822] INFO  run=B7 stanza=pg-crm msg="Inicio"
2026-12-15T02:20:40+0100 db01 backup.sh[4822] WARN  run=B7 intento=1/3 msg="Repositorio sin respuesta"
2026-12-15T02:21:14+0100 db01 backup.sh[4822] ERROR run=B7 codigo=56 msg="Backup fallido"
2026-12-15T03:32:03+0100 db01 backup.sh[4821] INFO  run=A1 duracion_s=5520 msg="Fin correcto"
```

a) Agrupa los eventos por ejecución y resume cada una.
b) Comprueba si la duración de A1 coincide con las horas.
c) Las últimas diez copias de `pg-erp` tardaron unos 45 minutos. ¿Qué concluyes?
d) ¿Qué falta en el mensaje de ERROR para investigar?
e) Un log de PostgreSQL está en UTC. ¿Qué intervalo revisas para la ejecución B7?

**Ejercicio 3. Escribir las funciones.**

a) Escribe `log_info` y `log_error`, con hora ISO 8601, servidor, PID, nivel e identificador.
b) Añade el filtrado por nivel mínimo.
c) Escribe `step`, que ejecute un comando, mida su duración y conserve su código.
d) Escribe el envío a syslog de un error con la etiqueta `backup_pg`.
e) ¿Por qué las funciones escriben en la salida de error?

**Ejercicio 4. Relacionar con la base de datos.**

a) Escribe cómo identificar la ejecución en PostgreSQL y dónde se ve.
b) Escribe el equivalente en Oracle y dónde se ve.
c) Escribe una consulta sobre `programacion(script, objeto)` y `ejecuciones(script, objeto, fin, estado)` que muestre las tareas sin éxito en 26 horas, incluidas las que nunca se ejecutaron.
d) La base donde se guarda el resumen no responde. ¿Debe fallar la copia?
e) Una ejecución lleva dos días en estado `EN_CURSO`. Da dos explicaciones y una mejora.

**Ejercicio 5. Diseñar los destinos y la retención.** Hay 40 servidores. La auditoría exige conservar durante un año la evidencia de las copias; el diagnóstico necesita 90 días.

a) Elige el destino del detalle, de la centralización y del resumen.
b) Escribe la configuración de rotación diaria de 90 días, con compresión y permisos restringidos.
c) ¿Cómo cumples el año sin guardar todo el detalle?
d) Tras un reinicio desaparece el journal. ¿Cuál es la causa y la solución?
e) Escribe la consulta de `journalctl` que muestra los errores de `backup-pg.service` desde ayer.
f) Un operador activó `set -x` y la clave aparece en el log. ¿Qué haces?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Hito normal; anomalía que permite seguir; operación fallida. |
| T2 | Hora con zona, servidor, script, PID, nivel, ejecución y objeto. |
| T3 | Fácil de buscar y leer; JSON es mejor para plataformas automáticas. |
| T4 | Agrupa todos los eventos y los enlaza con la base. |
| T5 | Permite comparar servidores y evita dudas en el cambio de hora. |
| T6 | Contraseñas, claves, cadenas con credenciales y datos personales. |
| T7 | Si la tarea no se ejecuta, no aparece ningún error. |
| T8 | Descubre degradaciones antes del fallo. |
| T9 | Puede perder líneas escritas durante la copia. |
| P1 | a) INFO con objeto, duración y tamaño. b) ERROR con base, paso y código. c) WARN con servidor e intento. d) WARN con ruta y porcentaje. e) Sin credencial: servidor y base; cambiar la clave expuesta. |
| P2 | a) A1 correcta; B7 falla tras un reintento registrado. b) Sí: 1 h 32 min = 5.520 s. c) El doble: investigar carga, red, tamaño o repositorio. d) Objeto, log de la herramienta y causa. e) De 01:00 a 01:21 UTC, con margen. |
| P3 | a) `date`, `hostname`, `$$` y `RUN_ID`. b) Valores numéricos por nivel. c) `SECONDS`, captura del código y `return`. d) `logger -t backup_pg -p local3.err`. e) No contaminan los datos capturados. |
| P4 | a) `PGAPPNAME`; `pg_stat_activity` y log con `%a`. b) `DBMS_APPLICATION_INFO`; `V$SESSION`, ASH y AWR. c) `LEFT JOIN`, máximo de `fin` con estado OK y valor nulo tratado como ausente. d) No: seguir con archivo o journal y avisar. e) Muerte brusca o bloqueo; límite de tiempo y revisión de ejecuciones antiguas. |
| P5 | a) Journal o archivo; syslog o agente; tabla. b) `daily`, `rotate 90`, `compress` y `create 0640`. c) Conservar un año el resumen y los informes. d) Almacenamiento volátil: hacerlo persistente. e) `journalctl -u backup-pg.service --since yesterday -p err`. f) Cambiar la clave, limitar y limpiar las copias del log y desactivar la traza. |
