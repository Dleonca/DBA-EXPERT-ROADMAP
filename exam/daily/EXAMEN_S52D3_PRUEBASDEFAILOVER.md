# Examen diario — Semana 52, Día 3: Pruebas de failover

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 52, Día 3: *Pruebas de failover*), `FUNDAMENTALS/S52D3_PRUEBAS_DE_FAILOVER.md`.
- **Motores involucrados:** PostgreSQL (Patroni) y Oracle Database (Data Guard y RAC).
- **Temas incluidos (nivel de experimentación y diagnóstico):**
  - Tipos de prueba y su riesgo.
  - Hipótesis, criterios de éxito y de parada.
  - Matriz de escenarios.
  - Instrumentación y métricas.
  - Pérdida de datos y unicidad del primario.
  - Reincorporación, vuelta y hallazgos habituales.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - *Runbooks* → Semana 52, Día 4; lecciones aprendidas → Día 5.
  - Automatización → Semanas 53 a 56; supervisión con Prometheus y Grafana → Semana 60.
  - Patroni (Semana 46), Data Guard y FSFO (Semanas 47 y 48), RAC (Semana 49) y PostgreSQL HA (Semana 50) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué un *switchover* correcto no demuestra que el *failover* funcione?

2. ¿Qué debe contener una buena hipótesis de prueba?

3. ¿Por qué el cliente de prueba debe usar la misma ruta que la aplicación?

4. ¿Cómo se mide la pérdida de datos con ese cliente?

5. ¿Cómo se demuestra que nunca hubo dos primarios?

6. ¿Por qué hay que probar también la caída del árbitro?

7. ¿Por qué se debe observar sin intervenir y, aun así, tener un criterio de parada?

8. ¿Qué pruebas harías en producción y cuáles solo en preproducción?

9. ¿Cuándo se considera terminada la prueba?

---

## Sección práctica

**Ejercicio 1. Predecir el resultado.** Di qué debe ocurrir:

a) PostgreSQL: el primario queda aislado de etcd y de las réplicas.
b) PostgreSQL: el proceso de Patroni se congela, pero PostgreSQL sigue activo.
c) Oracle: cae el *observer* y la primaria está sana.
d) Oracle: la standby síncrona cae en Maximum Availability.
e) RAC: cae la instancia preferida de un servicio.
f) PostgreSQL: cae la única réplica síncrona, con modo estricto.

**Ejercicio 2. Medir.** Se escribe una marca cada 0,5 segundos.

```text
10:00:00 apagado del primario          10:00:31 detección
10:00:36 promoción                     10:00:52 primera escritura correcta
10:02:10 la aplicación deja de dar errores
10:14:00 el nodo antiguo vuelve a ser réplica sincronizada
Última marca confirmada al cliente: 480     Última marca en el nuevo primario: 477
```

a) Calcula el tiempo de detección, el de promoción y la interrupción de escritura.
b) ¿Cuánto tiempo pasa entre la promoción y la primera escritura? ¿Qué componente revisas?
c) ¿Por qué la aplicación tardó más que el cliente de prueba?
d) Calcula las transacciones perdidas. ¿Qué indica sobre la replicación?
e) El objetivo era menos de 60 s y RPO 0. ¿Se cumple la hipótesis?
f) ¿Cuánto tiempo estuvo reducida la redundancia?

**Ejercicio 3. Diseñar un experimento.** Quieres probar la caída abrupta de una primaria Oracle con FSFO.

a) Escribe la hipótesis con valores medibles.
b) Enumera las comprobaciones previas.
c) Escribe los pasos, desde el inicio de la medición hasta la vuelta.
d) Define el criterio de parada y la reacción.
e) ¿Qué condición de FSFO puede impedir el *failover* aunque todo parezca sano?

**Ejercicio 4. Diagnosticar.** Da la causa probable y la corrección:

a) No hay *failover* y la réplica tenía mucho retraso.
b) La base cambió en 30 segundos; la aplicación siguió fallando 10 minutos.
c) El antiguo primario PostgreSQL no puede usar `pg_rewind`.
d) El *reinstate* de Oracle falla.
e) Un proceso nocturno se ejecuta en el nodo equivocado después del cambio.
f) En un muestreo por segundo aparecen `pg1` y `pg2` como primarios durante dos segundos.

**Ejercicio 5. Organizar una jornada de pruebas.**

a) Propón seis escenarios, tres por motor, ordenados de menor a mayor riesgo.
b) Asigna los roles necesarios.
c) Enumera cinco medidas de seguridad.
d) Un escenario falla: el *watchdog* no está configurado en `pg3`. Redacta el hallazgo y la acción.
e) El equipo quiere continuar con los demás escenarios. ¿Cuándo lo permites y cuándo no?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Es ordenado: no prueba detección, aislamiento ni pérdida abrupta. |
| T2 | Fallo, carga, resultado esperado, límites medibles y ausencia de dos primarios. |
| T3 | Incluye balanceador, pool y DNS. |
| T4 | Comparar marcas confirmadas con las presentes. |
| T5 | Muestreo continuo del rol de todos los nodos, con relojes sincronizados. |
| T6 | Su pérdida cambia o impide el *failover* automático. |
| T7 | Intervenir falsea el resultado; el criterio limita el daño. |
| T8 | Producción: cambios planificados; preproducción: fallos destructivos. |
| T9 | Al recuperar redundancia, verificar datos y registrar hallazgos. |
| P1 | a) Se degrada antes de que se promueva otro. b) El *watchdog* reinicia el nodo. c) Sigue activa, sin *failover* automático. d) Continúa con protección reducida. e) El servicio pasa a una disponible y se recupera su *thread*. f) Se bloquean las confirmaciones de escritura. |
| P2 | a) 31, 36 y 52 s. b) 16 s: chequeos del balanceador o pool. c) Conexiones antiguas, sin reintentos o DNS. d) 3, unos 1,5 s: asíncrona o síncrona degradada. e) No: cumple el tiempo, no el RPO. f) 14 min. |
| P3 | a) Umbral, interrupción máxima, RPO y rol único. b) Broker `SUCCESS`, FSFO listo, *observer*, sin retraso, Flashback y copias. c) Medir, `SHUTDOWN ABORT`, observar, comprobar datos, montar la antigua, *reinstate* y *switchover*. d) Límite de minutos y *failover* manual autorizado. e) Retraso superior al límite o standby no sincronizada, según el modo. |
| P4 | a) Supera el límite permitido: reducir retraso o revisar el límite. b) Pool o DNS: validar conexiones y reintentar. c) Faltan checksums o `wal_log_hints`, o WAL. d) Flashback desactivado o insuficiente: recrear la standby. e) Ligado al host: ligarlo al rol. f) Posible *split-brain* o desfase de muestreo: detener y analizar escrituras y logs. |
| P5 | a) Cambios planificados, caída de réplica, instancia, primario y aislamiento. b) Coordinador, operador, observador y responsable de aplicación. c) Aprobación, ventana, comunicación, copias y vuelta atrás. d) Riesgo, responsable, fecha y repetición. e) Sí, con el clúster sano y escenarios no relacionados; no, si queda inestable o sin explicación. |
