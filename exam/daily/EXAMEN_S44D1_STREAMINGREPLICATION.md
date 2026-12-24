# Examen diario — Semana 44, Día 1: Streaming replication

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 44, Día 1: *Streaming replication*), `FUNDAMENTALS/S44D1_STREAMING_REPLICATION.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de implantación y diagnóstico):**
  - Envío de archivos frente a *streaming*.
  - Procesos `walsender`, `walreceiver` y `startup`.
  - Parámetros del primario y del *standby*.
  - Creación, arranque y reconexión de un *standby*.
  - Conservación del WAL y error por WAL eliminado.
  - Replicación en cascada, seguridad y compatibilidad.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Promoción y conflictos → Semana 44, Día 2; *slots* en detalle → Día 3; modo síncrono → Día 4; análisis del retraso → Día 5.
  - Replicación lógica → Semana 45; Patroni → Semana 46; Data Guard → Semana 47.
  - WAL (Semana 33), `pg_basebackup` (Semana 40) y archivado (Semana 41) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué el *streaming* reduce el retraso frente al envío de archivos? ¿Pueden combinarse?

2. Describe el recorrido de un registro de WAL desde el primario hasta que es visible en el *standby*.

3. ¿Por qué no se puede replicar una sola base de datos con este método?

4. ¿Qué función tienen `standby.signal` y `primary_conninfo`?

5. ¿Cuándo empieza un *standby* a aceptar consultas durante su arranque?

6. ¿Qué diferencia hay entre `sent_lsn`, `write_lsn`, `flush_lsn` y `replay_lsn`?

7. Compara `wal_keep_size`, los *slots* y el archivo de WAL para tolerar una desconexión.

8. ¿Qué ventaja y qué limitación tiene la replicación en cascada?

9. ¿Por qué importa que ambos servidores tengan reglas de ordenación (*collations*) compatibles?

---

## Sección práctica

**Ejercicio 1. Implantar un *standby*.** Primario `10.0.2.20` y *standby* `10.0.2.21`.

a) Crea el rol y la línea de `pg_hba.conf`, con conexión cifrada obligatoria.
b) Escribe el `pg_basebackup` que cree un *slot* y deje configurado el *standby*.
c) ¿Qué archivos o parámetros genera `-R`?
d) ¿Dónde guardas la contraseña?
e) Escribe una comprobación en cada servidor.

**Ejercicio 2. Interpretar el estado.**

```text
 application_name | state     | sync_state | sent_lsn   | flush_lsn  | replay_lsn
 db02             | streaming | async      | B/4F2A1C88 | B/4F2A1C88 | B/4F2A1B10
```

a) ¿Qué WAL ha recibido y sincronizado `db02`? ¿Y aplicado?
b) Calcula en bytes lo pendiente de aplicar.
c) ¿Es un estado sano?
d) El *standby* `db04` replica desde `db02`. ¿Por qué no aparece aquí y dónde lo buscas?
e) ¿Qué conclusión sacas si la vista no devuelve ninguna fila?

**Ejercicio 3. Resolver una desconexión.** `wal_keep_size = 2GB`, sin *slot* ni archivo. El primario genera 16 MB de WAL por minuto. El *standby* estuvo apagado cinco horas y muestra:

```text
ERROR: requested WAL segment 000000010000000B00000012 has already been removed
```

a) ¿Cuánto tiempo de desconexión garantiza esa configuración, aproximadamente?
b) ¿Cuánto WAL se generó durante la parada?
c) ¿Qué hay que hacer ahora?
d) Si existiera un archivo de WAL completo, ¿qué parámetro lo resolvería y qué ocurriría después?
e) Propón una configuración que tolere un fin de semana e indica su riesgo.

**Ejercicio 4. Diagnosticar configuraciones.** Indica la causa probable y la corrección:

a) `no pg_hba.conf entry for replication connection`, aunque existe una línea con `all` en la columna de base de datos.
b) El servidor nuevo arranca, pero acepta escrituras.
c) El *standby* se detiene con un aviso de que `max_connections` es menor que en el primario.
d) El primario tiene PostgreSQL 17 y el *standby*, PostgreSQL 16.
e) El sexto receptor no conecta; `max_wal_senders` vale 5.

**Ejercicio 5. Diseñar la topología.** Hay un centro de datos principal y otro remoto con un enlace limitado. En el remoto se necesitan un servidor de recuperación y otro de informes.

a) Dibuja una topología que envíe el WAL una sola vez por el enlace.
b) ¿Qué configuración necesita el servidor intermedio?
c) ¿Qué ocurre con el de informes si cae el intermedio?
d) ¿Cómo proteges el tráfico y por qué?
e) ¿En qué orden actualizas los servidores a una nueva versión menor?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Envía registros según se escriben, no segmentos completos. Sí: el archivo sirve de respaldo. |
| T2 | `walsender`, red, `walreceiver` que escribe y sincroniza, y `startup` que aplica. |
| T3 | El WAL es físico y común a todo el clúster. |
| T4 | Arrancar como *standby* e indicar a qué origen conectarse. |
| T5 | Al alcanzar el punto de consistencia, con `hot_standby = on`. |
| T6 | Enviado, escrito, sincronizado y aplicado. |
| T7 | Cantidad fija; retención exacta con riesgo de disco; depende de la conservación del archivo. |
| T8 | Descarga el primario y la red; es asíncrona y depende del intermedio. |
| T9 | Los índices de texto podrían no ser válidos en el *standby*. |
| P1 | a) Rol con `REPLICATION`; `hostssl replication … 10.0.2.21/32 scram-sha-256`. b) `-X stream -C -S … -R` con destino vacío. c) `standby.signal`, `primary_conninfo` y `primary_slot_name`. d) `.pgpass` protegido. e) `pg_stat_replication`; `pg_is_in_recovery()` o `pg_stat_wal_receiver`. |
| P2 | a) Todo lo enviado; hasta `B/4F2A1B10`. b) 376 (hex 178). c) Sí. d) El primario solo ve sus conexiones directas; en `db02`. e) No hay receptores conectados. |
| P3 | a) 2.048 / 16 = 128 min. b) 4.800 MB (≈ 4,7 GB). c) Reconstruir con `pg_basebackup`, al no haber otra fuente. d) `restore_command`; se pone al día y vuelve al *streaming*. e) *Slot* con límite y archivo, o tamaño calculado (≥ 45 GB en 48 h); consumo de disco. |
| P4 | a) `all` no incluye `replication`: línea específica. b) Falta `standby.signal`: ya es independiente y hay que rehacerlo. c) Igualar o superar el valor del primario y reiniciar. d) Exige la misma versión mayor. e) Aumentarlo, contando también las copias; requiere reinicio. |
| P5 | a) Primario → recuperación remota → informes. b) `hot_standby`, `max_wal_senders` y entrada `replication`. c) Deja de recibir WAL hasta que vuelva o se apunte a otro origen. d) TLS con verificación: el WAL contiene los datos. e) Primero los *standbys* y después el primario. |
