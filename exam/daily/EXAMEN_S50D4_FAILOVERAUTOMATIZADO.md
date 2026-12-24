# Examen diario — Semana 50, Día 4: Failover automatizado

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 50, Día 4: *Failover automatizado*), `FUNDAMENTALS/S50D4_FAILOVER_AUTOMATIZADO.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de integración):**
  - Cadena completa, desde la detección hasta la notificación.
  - *Callbacks* de Patroni y `vip-manager`.
  - Elementos periféricos: copias, tareas y suscripciones.
  - Riesgos de la automatización.
  - Desglose del tiempo de recuperación.
  - Reintentos, códigos de error e idempotencia.
  - Pruebas y medición de la interrupción.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Cambio entre regiones → Semana 50, Día 5.
  - Pruebas y *runbooks* formales → Semana 52; Bash → Semana 53; Ansible → Semana 56.
  - *Failover* de Patroni y *split-brain* (Semana 46) y PgBouncer (Semana 50, Día 3) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué la promoción de la réplica no significa que el servicio esté recuperado?

2. ¿Qué restablecen los pasos posteriores a la reconexión de la aplicación?

3. ¿Qué tres propiedades debe tener un *callback* y por qué?

4. ¿Por qué la VIP debe seguir la clave del líder y no la opinión del propio nodo?

5. ¿Qué es el *flapping* y cómo se detiene?

6. ¿Por qué hay que reintentar con espera creciente y una parte aleatoria?

7. ¿Qué significa que una operación sea idempotente? Da un ejemplo.

8. ¿Por qué conviene una copia completa tras el cambio de *timeline*?

9. ¿Qué diferencia hay entre el tiempo que informa Patroni y el que percibe el usuario?

---

## Sección práctica

**Ejercicio 1. Reconstruir la cadena.**

```text
10:00:00  pg1 pierde la alimentación
10:00:29  expira la clave del líder
10:00:31  pg2 adquiere la clave
10:00:33  pg2 termina la promoción
10:00:34  la VIP se asigna a pg2
10:00:38  primera escritura correcta de la aplicación
14:20:00  pg1 vuelve como réplica
```

a) Calcula detección, promoción y tiempo total percibido.
b) ¿Qué fase domina?
c) ¿Cómo la reducirías y qué riesgo asumes?
d) ¿Durante qué periodo hubo menos protección?
e) ¿Qué comprobarías sobre la réplica síncrona y las copias?

**Ejercicio 2. Revisar un *callback*.**

```bash
#!/bin/bash
curl -X POST "https://avisos.example/hook?token=ABC123" -d "nuevo primario"
psql -h pgb1 -p 6432 -c "RECONNECT erp;"
/opt/scripts/backup_completo.sh
```

a) Encuentra cinco problemas.
b) ¿Qué ocurre si el servicio de avisos no responde?
c) Reescribe la estructura principal, con comprobación del papel.
d) ¿Dónde guardarías el *token*?
e) ¿Qué harías con la copia completa?

**Ejercicio 3. Decidir los reintentos.** Indica si se reintenta y cómo:

a) `08006`, error de conexión.
b) `25006`, transacción de solo lectura.
c) `23505`, clave duplicada.
d) `40001`, fallo de serialización.
e) Se pierde la conexión durante el `COMMIT` de un pago.
f) Escribe un `INSERT` que pueda repetirse sin duplicar el pago.

**Ejercicio 4. Atender los elementos periféricos.** Tras el cambio de `pg1` a `pg2` se observa lo siguiente. Indica causa y corrección:

a) La tarea de facturación se ejecuta en `pg1` y `pg2`.
b) La alerta de retraso sigue consultando `pg1` como primario.
c) No hay WAL nuevo en el repositorio.
d) La suscripción lógica se ha detenido.
e) `pg1` vuelve, pero no consigue unirse.

**Ejercicio 5. Medir y proteger.**

a) Diseña un cliente que mida la interrupción por la ruta real. ¿Qué registra?
b) ¿Cómo demuestras que no se perdió ninguna escritura confirmada?
c) Define cinco pruebas y el resultado esperado de cada una.
d) Tras el cambio, `pg2` se queda sin memoria por la misma consulta que tumbó `pg1`. ¿Qué haces?
e) Define cuatro alertas posteriores a un *failover*.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Faltan enrutamiento, conexiones y reconexión de la aplicación. |
| T2 | La capacidad de resistir otro fallo. |
| T3 | Rápido, repetible y tolerante a errores: no debe bloquear la alta disponibilidad. |
| T4 | El consenso decide quién es primario; un nodo aislado puede equivocarse. |
| T5 | Cambios repetidos por la misma causa; pausar, corregir y reanudar. |
| T6 | Evita que todos los clientes saturen a la vez al nuevo primario. |
| T7 | Repetirla produce el mismo resultado, por ejemplo con una clave única de operación. |
| T8 | Simplifica la recuperación y parte de la nueva historia. |
| T9 | Falta incluir rutas, conexiones y reintentos. |
| P1 | a) ≈ 29 a 31 s; ≈ 2 s; 38 s. b) La detección. c) Bajar `ttl`; más cambios innecesarios. d) Hasta que volvió `pg1`, a las 14:20. e) Que `pg3` sea síncrona y que se archive y copie la nueva *timeline*. |
| P2 | a) Sin comprobar papel, sin límites, secuencial, *token* a la vista, sin registro y con una copia larga. b) Se queda esperando. c) `if` del papel, `timeout`, segundo plano, registro y `exit 0`. d) En un gestor de secretos o variable protegida. e) Lanzarla aparte, con el planificador. |
| P3 | a) Sí, tras reconectar. b) Sí, contra la ruta de escritura. c) No: error lógico. d) Sí, toda la transacción. e) Resultado desconocido: comprobar o usar una clave de operación. f) `INSERT … ON CONFLICT (clave_operacion) DO NOTHING`. |
| P4 | a) No comprueba el papel: `pg_is_in_recovery()` o ruta de escritura. b) Vigila el nombre: seguir el papel. c) Archivado no configurado igual: corregir y revisar `pg_stat_archiver`. d) Falta el *slot* en `pg2`: sincronizarlo o reconstruir la suscripción. e) Historias divergentes: `pg_rewind` o `patronictl reinit`. |
| P5 | a) Escrituras periódicas con hora y resultado. b) Comparar las confirmadas con las filas existentes. c) Caída, aislamiento, quórum, agente y saturación, con resultado medible. d) Pausar la automatización, frenar la consulta y corregir la causa. e) Cambio de líder, falta de síncrona, nodo no reincorporado y copia pendiente. |
