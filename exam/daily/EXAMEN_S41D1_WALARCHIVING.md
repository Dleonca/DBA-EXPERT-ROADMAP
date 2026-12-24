# Examen diario — Semana 41, Día 1: WAL archiving

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 41, Día 1: *WAL archiving*), `FUNDAMENTALS/S41D1_WAL_ARCHIVING.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de administración profesional):**
  - Segmentos, nomenclatura y ciclo de vida del archivado.
  - Requisitos: completitud, durabilidad, no sobrescritura, separación y retención.
  - `archive_mode`, `archive_command`, `archive_library` y `archive_timeout`.
  - Consecuencias de un fallo sostenido.
  - Archivado en réplicas y por *streaming* con `pg_receivewal`.
  - Monitorización con `pg_stat_archiver`.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - PITR → Semana 41, Día 2; objetivos de recuperación → Día 3; validación → Día 4; recuperación ante fallos → Día 5.
  - Replicación síncrona en detalle → Semana 44; monitorización con Prometheus → Semana 60.
  - WAL (Semana 29) y copias físicas (Semana 40) se dan por conocidos.

---

## Sección teórica

1. ¿Qué momento del ciclo de vida de un segmento aprovecha el archivado? ¿Qué ocurre con el segmento mientras no se archiva?

2. ¿Cuál es el contrato entre PostgreSQL y `archive_command`? ¿Qué pasa si devuelve 0 sin haber guardado bien el archivo?

3. ¿Por qué un sistema con poca actividad puede tener un RPO peor que uno muy activo? ¿Cómo se acota?

4. ¿Por qué un único segmento perdido invalida todo lo posterior?

5. Un segmento ya existe en el destino. ¿Cuándo debe el comando devolver éxito y cuándo error?

6. ¿Qué ventaja tiene `archive_library` sobre `archive_command`? ¿Pueden usarse a la vez?

7. Diferencia `archive_mode = on` y `always` en una réplica.

8. ¿Qué aporta `pg_receivewal` frente al archivado por segmentos? ¿Qué coste tiene combinarlo con confirmación síncrona?

9. ¿Por qué hay que archivar también los archivos `.history`?

---

## Sección práctica

**Ejercicio 1. Evaluar comandos.** Indica los defectos de cada configuración:

a) `archive_command = 'cp %p /mnt/archivo/%f'`
b) `archive_command = 'cp %p /mnt/archivo/%f; exit 0'`
c) `archive_command = 'test ! -f /pgdata/archivo/%f && cp %p /pgdata/archivo/%f'`
d) `archive_command = '/bin/true'`, "mientras reparamos el servidor de copias".
e) Dos clústeres archivan en `/mnt/archivo/`, sin subdirectorios.
f) Propón una configuración adecuada para producción y justifícala.

**Ejercicio 2. Calcular el volumen y el RPO.** Un sistema con actividad mínima pero constante genera menos de un segmento por hora. Los segmentos son de 16 MB.

a) ¿Cuántos segmentos al día se archivan con `archive_timeout = 60` y cuánto ocupan sin comprimir?
b) Repite el cálculo con 300 segundos.
c) ¿Cuál es el RPO aproximado en cada caso?
d) ¿Y si no se configura el parámetro?
e) El negocio pide un RPO de pocos segundos. ¿Qué propones?

**Ejercicio 3. Resolver un archivado detenido.** Son las 11:30:

```text
last_archived_wal  = 000000010000000A0000003E   last_archived_time = 10:41
last_failed_wal    = 000000010000000A0000003F   last_failed_time   = 11:29
failed_count       = 412
```

El sistema genera 12 GB de WAL por hora y el volumen de `pg_wal` tenía 60 GB libres a las 10:41.

a) Interpreta la situación.
b) ¿Se están archivando los segmentos posteriores al `3F`?
c) ¿A qué hora se llenará el volumen? ¿Qué pasará entonces?
d) Ordena tus acciones.
e) Un compañero propone borrar los segmentos más antiguos de `pg_wal`. Responde.
f) ¿Cuál es el RPO real en este momento si se pierde el servidor?

**Ejercicio 4. Comprobar la continuidad y la retención.** El archivo contiene, entre otros, estos segmentos consecutivos en el listado:

```text
000000010000000A000000FE
000000010000000A000000FF
000000010000000B00000000
000000010000000B00000002
```

Las copias base son del día 1, el 8 y el 15.

a) ¿Hay un hueco entre el segundo y el tercero? ¿Y entre el tercero y el cuarto?
b) El hueco corresponde al día 9. ¿Hasta dónde se puede recuperar desde la copia del día 8?
c) ¿Se puede recuperar el día 12? ¿Y el día 16?
d) Se elimina la copia del día 1. ¿Qué WAL se puede borrar?
e) ¿Qué harías inmediatamente después de detectar un hueco nuevo?

**Ejercicio 5. Diseñar el archivado.**

a) Escribe la configuración con el módulo `basic_archive` y di qué parámetros exigen reinicio.
b) Escribe los dos comandos de `pg_receivewal` para crear un slot y recibir con compresión.
c) ¿Qué riesgo introduce el slot y cómo lo limitas?
d) Antes de un despliegue quieres que todo lo confirmado quede archivado. ¿Qué ejecutas y qué compruebas después?
e) Define cuatro alertas, con su umbral.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Entre completarse y reciclarse. Permanece en `pg_wal` como `.ready`. |
| T2 | Cero solo si quedó guardado de forma segura. Se recicla y se pierde: hueco permanente. |
| T3 | El segmento tarda en llenarse; `archive_timeout` fuerza el cambio. |
| T4 | La reaplicación es secuencial y no puede saltar registros. |
| T5 | Éxito si el contenido es idéntico; error si es distinto. |
| T6 | No lanza un proceso por segmento. No. |
| T7 | Con `on`, la réplica no archiva; con `always`, archiva lo que recibe. |
| T8 | Recibe también el segmento en curso. Más latencia, y las confirmaciones se bloquean si cae el receptor. |
| T9 | Registran dónde se bifurcó cada línea de tiempo; sin ellos no se puede recorrer. |
| P1 | a) Sobrescribe y no garantiza la durabilidad. b) Siempre devuelve éxito: pérdida silenciosa. c) En el mismo servidor. d) Descarta el WAL: hueco y copia base nueva obligatoria. e) Los nombres colisionan. f) Herramienta especializada o módulo, destino remoto, sincronización y separación por clúster. |
| P2 | a) 1.440; 23.040 MB (22,5 GB). b) 288; 4.608 MB (4,5 GB). c) Alrededor de 1 y 5 minutos. d) Horas. e) `pg_receivewal` o replicación, no reducir más el tiempo de espera. |
| P3 | a) Detenido desde las 10:41 en el `3F`. b) No: van en orden. c) 5 horas: hacia las 15:41; PANIC y parada. d) Mirar el error en el registro, reparar el destino, ampliar espacio si hace falta y vigilar los pendientes. e) No: pueden ser necesarios y no están archivados. f) Unos 49 minutos. |
| P4 | a) No: tras `FF` sigue `00` del siguiente grupo. Sí: falta `…0B00000001`. b) Hasta el segmento anterior al hueco. c) No, con ninguna copia; sí, desde la del día 15. d) El anterior al inicio de la copia del día 8. e) Nueva copia base e investigar la causa. |
| P5 | a) `archive_mode = on`, `archive_library` y `basic_archive.archive_directory`; `archive_mode` requiere reinicio. b) `--create-slot -S …` y después `-D … -S … --compress=…`. c) Retiene WAL si no se consume: `max_slot_wal_keep_size` y alerta. d) `pg_switch_wal()`; comprobar `last_archived_wal`. e) Fallos sin éxito posterior, pendientes, espacio, antigüedad o huecos, con umbral razonado. |
