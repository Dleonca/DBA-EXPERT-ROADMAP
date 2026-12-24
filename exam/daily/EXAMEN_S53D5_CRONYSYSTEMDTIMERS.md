# Examen diario — Semana 53, Día 5: Cron y systemd timers

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 53, Día 5: *Cron y systemd timers*), `FUNDAMENTALS/S53D5_CRON_Y_SYSTEMD_TIMERS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de programación fiable):**
  - Sintaxis y entorno de cron.
  - Servicios y timers de systemd.
  - Solapamientos, tareas perdidas y tiempo máximo.
  - Ejecución según el rol en alta disponibilidad.
  - Alertas, observación y seguridad.
  - Planificadores del sistema y de la base de datos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Laboratorio de automatización → Semana 53, Día 6 (no se evalúa).
  - Versionado de la configuración → Semana 55; despliegue con Ansible → Semana 56; supervisión → Semana 60.
  - Bash, errores y registro (Semana 53, Días 1 a 4), Patroni y Data Guard se dan por conocidos.

---

## Sección teórica

1. ¿Por qué una tarea puede funcionar a mano y fallar en cron?

2. ¿Qué dos unidades forman una tarea de systemd y qué define cada una?

3. ¿Qué ventajas tiene un timer frente a cron? Da cuatro.

4. ¿Qué hacen `Persistent=true` y `RandomizedDelaySec=`?

5. ¿Por qué `flock` es más seguro que un archivo `.pid`?

6. ¿Por qué se evitan las tareas entre las 02:00 y las 03:00?

7. ¿Por qué la comprobación de que la base responde no debe programarse dentro de ella?

8. ¿Cómo haces que una tarea siga al primario tras un *failover*?

9. ¿Por qué un script programado no debe poder modificarlo cualquier usuario?

---

## Sección práctica

**Ejercicio 1. Interpretar y escribir horarios.**

a) `15 1 * * 0`
b) `*/20 8-18 * * 1-5`. ¿Cuántas veces se ejecuta cada día laborable?
c) `0 4 1 * 1`. ¿Cuándo se ejecuta exactamente?
d) Escribe en cron: de lunes a viernes a las 06:30.
e) Escribe el equivalente en `OnCalendar` y el comando para validarlo.

**Ejercicio 2. Diagnosticar una tarea.**

```text
# crontab del usuario oracle
0 2 * * * backup_ora.sh > /logs/backup_$(date +%F).log
```

a) Encuentra cinco problemas.
b) Reescríbela como línea de cron segura.
c) ¿Cómo la probarías con un entorno parecido al de cron?
d) Un día tarda 26 horas. ¿Qué ocurre y qué lo evita?
e) El servidor estuvo apagado a esa hora. ¿Se ejecuta después?

**Ejercicio 3. Crear un timer.** La copia incremental de `pg-erp` va de lunes a sábado a la 01:15.

a) Escribe el servicio: usuario, comando, tiempo máximo, prioridad y aviso de fallo.
b) Escribe el timer, con recuperación y retraso aleatorio.
c) Escribe los comandos para activarlo, ejecutarlo a mano y ver su registro.
d) La copia completa y la incremental usan dos instancias distintas, `backup-pg@full` y `backup-pg@incr`. ¿Impide systemd que coincidan? Propón una solución.
e) ¿Qué cambia para una copia RMAN? Escribe las variables necesarias.

**Ejercicio 4. Programar en alta disponibilidad.** El clúster Patroni tiene tres nodos. La purga nocturna solo debe ejecutarse en el primario.

a) ¿Dónde programas la tarea?
b) Escribe la comprobación inicial y sus tres resultados.
c) ¿Con qué código termina una réplica y por qué?
d) Explica el fallo de `if ! pg_is_primary; then rc=$?; fi`.
e) ¿Cómo lo resolverías en Oracle con Data Guard?

**Ejercicio 5. Elegir y controlar.**

a) Elige el planificador: copia con pgBackRest, refresco de una vista materializada, purga con PL/SQL, comprobación de que Oracle responde.
b) Cuarenta servidores inician su copia a la 01:00 y saturan el repositorio. ¿Qué haces?
c) Escribe los comandos que muestran la próxima ejecución, el último resultado y las unidades fallidas.
d) Un servidor nuevo se instaló sin sus timers y nadie lo notó en un mes. Propón una prevención y una detección.
e) Enumera cinco datos del inventario de tareas.
f) Un servicio con `ProtectSystem=strict` ya no puede escribir la copia. ¿Qué falta?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Entorno mínimo: otro `PATH`, otro shell y sin perfil. |
| T2 | El servicio define qué y cómo; el timer, cuándo. |
| T3 | Journal, no solapa la misma unidad, límites, dependencias, recuperación o aviso de fallo. |
| T4 | Ejecuta al arrancar lo perdido; reparte los inicios. |
| T5 | El sistema lo libera aunque el proceso muera de golpe. |
| T6 | El cambio de hora puede duplicarlas u omitirlas. |
| T7 | Si cae la base, también cae quien debía avisar. |
| T8 | Programarla en todos y comprobar el rol al empezar. |
| T9 | Permitiría ejecutar código con los permisos del usuario de la tarea. |
| P1 | a) Domingos a la 01:15. b) Cada 20 min de 08:00 a 18:40: 33 veces. c) El día 1 y todos los lunes, a las 04:00. d) `30 6 * * 1-5`. e) `Mon..Fri *-*-* 06:30:00`; `systemd-analyze calendar`. |
| P2 | a) `%` sin escapar, ruta relativa, sin entorno Oracle, errores no guardados, sin bloqueo y hora delicada. b) `flock -n`, ruta absoluta, `\%F`, `2>&1`, entorno explícito y otra hora. c) `env -i`, como `oracle`. d) Se solapa; `flock` y tiempo máximo. e) No con cron por sí solo. |
| P3 | a) `Type=oneshot`, `User=postgres`, `ExecStart`, `TimeoutStartSec`, `Nice` y `OnFailure`. b) `OnCalendar=Mon..Sat *-*-* 01:15:00`, `Persistent`, `RandomizedDelaySec` y `WantedBy=timers.target`. c) `daemon-reload`, `enable --now`, `start` y `journalctl -u`. d) No, son unidades distintas: un bloqueo común. e) Usuario `oracle`; `ORACLE_SID`, `ORACLE_HOME` y `PATH`. |
| P4 | a) En los tres. b) Primario continúa; réplica termina; error avisa. c) 0: no actuar es lo esperado. d) La negación deja `$?` en 0: capturar el código directamente. e) Comprobar `DATABASE_ROLE` o usar servicios por rol con el Scheduler. |
| P5 | a) systemd; `pg_cron`; `DBMS_SCHEDULER`; sistema, mejor desde fuera. b) Retraso aleatorio y horarios escalonados. c) `list-timers`, `status` y `systemctl --failed`. d) Despliegue automático y alerta por ausencia. e) Tarea, servidor, horario, responsable, usuario o procedimiento. f) `ReadWritePaths=` con las rutas necesarias. |
