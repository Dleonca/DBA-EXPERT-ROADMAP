# Examen diario — Semana 61, Día 3: Backups

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 61, Día 3: *Backups*), `FUNDAMENTALS/S61D3_BACKUPS.md`.
- **Motores involucrados:** PostgreSQL, Aurora PostgreSQL y Oracle Database en AWS.
- **Temas incluidos (nivel de estrategia y recuperación):**
  - Copias automáticas, instantáneas y copias lógicas.
  - Recuperación a un instante.
  - Borrado de instancias y conservación de copias.
  - Copias en otra región y otra cuenta.
  - Inmutabilidad y claves KMS.
  - Pruebas y tiempo real de recuperación.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Réplicas como recuperación → Semana 61, Día 4; alarmas → Día 5.
  - IAM en profundidad → Semana 62; cumplimiento → Semana 72.
  - PITR y RMAN (Semanas 41 a 43), planes de desastre (Semana 51), pruebas (Semana 52) y Bash (Semana 53) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre una copia automática y una instantánea manual?

2. ¿Qué crea una recuperación a un instante y qué debes hacer después?

3. ¿Qué es el último instante restaurable?

4. ¿Qué ocurre con las copias automáticas al borrar la instancia?

5. ¿Por qué una copia en la misma cuenta no basta?

6. ¿Qué diferencia hay entre los modos de gobernanza y cumplimiento de Vault Lock?

7. ¿Qué pasa si se pierde la clave KMS?

8. ¿Por qué una instancia recién restaurada puede ir lenta?

9. ¿Qué aporta una copia lógica si ya existen instantáneas?

---

## Sección práctica

**Ejercicio 1. Elegir el mecanismo.** Indica cuál usas:

a) Volver a ayer a las 16:42
b) Tener un punto seguro antes de un cambio
c) Conservar copias siete años
d) Proteger las copias de un administrador malicioso
e) Recuperar una sola tabla o cambiar de proveedor
f) Recuperar en otra región a un instante concreto

**Ejercicio 2. Recuperar datos borrados.** Se borró una tabla a las 11:42, hora de Madrid en invierno (UTC+1). La base siguió en uso hasta las 13:00. Las copias duran 14 días.

a) ¿Qué instante usas, en UTC?
b) Escribe la orden de recuperación, con red privada y aislada.
c) ¿Por qué no redirigirías la aplicación a la instancia restaurada?
d) Describe cómo devuelves los datos a producción.
e) El último instante restaurable es 10:36 UTC a las 10:43 UTC. ¿Qué implica?

**Ejercicio 3. Revisar una estrategia.** Producción tiene 7 días de copias automáticas. Las instantáneas manuales están en la misma cuenta y región, con la misma clave. Nadie ha probado una restauración.

a) Indica qué se pierde en tres casos: borrado de la instancia, desastre regional y cuenta comprometida.
b) Diseña cinco capas de protección.
c) ¿Qué configuración aplicas a la cuenta de copias?
d) ¿Por qué debes revisar bien la retención antes de que Vault Lock sea irrevocable?
e) Se detecta un error de datos de hace 20 días. ¿Qué cambias?

**Ejercicio 4. Medir la recuperación.** El RTO es de 2 horas. La decisión tarda 15 minutos, la restauración 55, el calentamiento 25, la configuración 10, la validación 15 y la redirección 10.

a) Calcula el tiempo total y compáralo con el RTO.
b) ¿Qué reducirías primero?
c) Un informe dice «se restaura en 55 minutos». ¿Qué corriges?
d) Diseña una prueba mensual automática en seis pasos.
e) El script se detiene durante la validación. ¿Qué queda activo y cómo lo evitas?

**Ejercicio 5. Resolver situaciones.**

a) Debes borrar una instancia que ya no se usa. Escribe tu lista de comprobación.
b) Hay que compartir con otra cuenta una instantánea cifrada con la clave gestionada por AWS. ¿Qué ocurre y qué haces?
c) `pg_dumpall` falla al leer contraseñas de roles. Explica y soluciona.
d) Un DBA de Oracle pide usar RMAN como siempre en RDS. ¿Qué le respondes?
e) La factura de copias crece cada mes. Da tres causas y una medida para cada una.
f) Define cuatro indicadores para el informe de copias.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Caduca y permite PITR; permanece hasta borrarla. |
| T2 | Una instancia nueva: configurar, validar y redirigir o copiar datos. |
| T3 | El punto más reciente que se puede recuperar. |
| T4 | Se eliminan, salvo que se conserven expresamente. |
| T5 | Un error o atacante puede borrar base y copias. |
| T6 | Admite excepciones con permiso; nadie puede acortarlo tras la gracia. |
| T7 | Las copias cifradas con ella son irrecuperables. |
| T8 | Los bloques se cargan al leerlos por primera vez. |
| T9 | Portabilidad, recuperación parcial e independencia del servicio. |
| P1 | a) PITR. b) Instantánea manual. c) AWS Backup con retención. d) Otra cuenta con Vault Lock. e) Copia lógica. f) Replicación de copias automáticas. |
| P2 | a) Poco antes de las 10:42 UTC. b) `restore-db-instance-to-point-in-time` con nombre nuevo, hora, subred y grupo aislados. c) Se perdería lo escrito desde entonces. d) Validar, exportar, cargar en tabla auxiliar y reinsertar con control. e) Aún no llega a las 10:41: esperar a que avance. |
| P3 | a) Copias automáticas; todo; todo. b) PITR, instantáneas, otra región, otra cuenta inmutable y copia lógica. c) Acceso mínimo, clave propia, bloqueo y avisos. d) Un error queda fijo, con su coste. e) Ampliar retención y conservar copias periódicas. |
| P4 | a) 130 minutos: 10 más que el objetivo. b) Decisión, pasos automáticos y calentamiento. c) Falta el resto del proceso. d) Restaurar, esperar, validar, medir, registrar y eliminar. e) La instancia de prueba: limpieza con `trap`. |
| P5 | a) Dependencias, dueño, instantánea final, copias conservadas, prueba y protección. b) No se puede: copiarla con clave propia y compartir ambas. c) RDS no permite leerlas: `--no-role-passwords` y redefinirlas. d) No hay acceso directo: servicio, `rdsadmin` y Data Pump. e) Manuales antiguas, retención y copias externas; caducidad y revisión. f) Desfase, retención, copia externa y última prueba. |
