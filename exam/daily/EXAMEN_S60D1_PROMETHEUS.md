# Examen diario — Semana 60, Día 1: Prometheus

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 60, Día 1: *Prometheus*), `FUNDAMENTALS/S60D1_PROMETHEUS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database (métricas).
- **Temas incluidos (nivel de fundamentos y consulta):**
  - Series, etiquetas y tipos de métricas.
  - Recolección, descubrimiento y etiquetas de contexto.
  - PromQL básico y previsiones.
  - Cardinalidad, retención y volumen.
  - Reglas de registro y estados de una alerta.
  - Elección de métricas y seguridad.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Exporters → Semana 60, Día 2; Grafana → Día 3; Alertmanager → Día 4; logs → Día 5.
  - Supervisión en AWS → Semana 61; SLA y SLO → Semana 71.
  - Vistas estadísticas de PostgreSQL, Ansible (Semana 56) y Kubernetes (Semana 58) se dan por conocidos.

---

## Sección teórica

1. ¿Qué identifica de forma única a una serie temporal?

2. ¿Qué diferencia hay entre un *counter* y un *gauge*? Da un ejemplo de base de datos.

3. ¿Por qué no se muestra el valor bruto de un *counter*?

4. ¿Qué ventajas tiene que Prometheus consulte a los objetivos?

5. ¿Qué diferencia hay entre `up == 0` y `absent()`?

6. ¿Qué es la cardinalidad y qué etiqueta nunca usarías?

7. ¿Qué ganas con una regla de registro?

8. ¿Por qué puede no verse un pico de cinco segundos?

9. ¿Qué métricas eliges con USE y cuáles con RED para una base de datos?

---

## Sección práctica

**Ejercicio 1. Clasificar y consultar.** Indica el tipo y la función PromQL adecuada:

a) Transacciones confirmadas
b) Conexiones activas
c) Interbloqueos en la última hora
d) Bytes libres en el disco
e) Duración de las consultas, por intervalos
f) Un *counter* pasa de 1.200.000 a 1.290.000 en cinco minutos. Calcula la tasa por segundo.

**Ejercicio 2. Escribir consultas.**

a) Transacciones por segundo de cada clúster.
b) Porcentaje de conexiones usadas en cada instancia.
c) Porcentaje de aciertos de caché de la base `erp`.
d) Comparación de la carga actual con la de hace una semana.
e) Espacio previsto dentro de cuatro horas, según las últimas seis.

**Ejercicio 3. Corregir errores.** Indica el problema y la solución:

a) `rate(pg_stat_activity_count[5m])`
b) `rate(pg_stat_database_xact_commit[30s])`, con recolección cada 30 segundos
c) `pg_stat_database_deadlocks > 0`, usada como alerta de «hay interbloqueos ahora»
d) `sum(pg_replication_lag_seconds)`, para conocer la peor réplica
e) Una métrica con las etiquetas `pid`, `query` y `client_ip`

**Ejercicio 4. Calcular el tamaño.**

a) Hay 500.000 series, recolección cada 30 segundos, 15 días de retención y 1,5 bytes por muestra. Calcula el espacio aproximado.
b) Se activan 12 métricas por tabla en 40 instancias con 5.000 tablas cada una. ¿Cuántas series se añaden?
c) ¿Qué efecto tiene eso y qué propones?
d) Necesitas tendencias de 18 meses. ¿Qué arquitectura usas?
e) ¿Dos Prometheus iguales se replican entre sí? ¿Qué aportan?

**Ejercicio 5. Configurar y proteger.**

a) Escribe una configuración que recoja PostgreSQL y el sistema desde archivos de objetivos.
b) Escribe el archivo de objetivos de un clúster de tres nodos, con dos etiquetas de contexto.
c) ¿Cómo evitas que esa lista sea distinta del inventario?
d) Escribe una regla que avise cuando PostgreSQL no responde durante dos minutos. Explica sus tres estados.
e) Un disco tiene 120 GB libres y pierde 5 GB por hora. ¿Salta una alerta que prevé cuatro horas? ¿Cuándo se llena?
f) Indica dos medidas para proteger `/metrics` y una para vigilar al propio Prometheus.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Nombre y conjunto completo de etiquetas. |
| T2 | Solo crece, salvo reinicio: transacciones; sube y baja: conexiones. |
| T3 | Depende del tiempo encendido: interesa el ritmo. |
| T4 | Controla la frecuencia y detecta objetivos caídos. |
| T5 | El objetivo existe y falla; la serie ya no existe. |
| T6 | Número de series; PID, texto o identificadores ilimitados. |
| T7 | Consultas rápidas y una sola definición. |
| T8 | Solo se toman muestras cada cierto tiempo. |
| T9 | Recursos y saturación; carga, errores y duración. |
| P1 | a) *Counter*, `rate`. b) *Gauge*, valor directo. c) *Counter*, `increase`. d) *Gauge*, `predict_linear`. e) Histograma, `histogram_quantile`. f) 300. |
| P2 | a) `sum by (cluster)` de `rate`. b) Conexiones entre `max_connections`, por instancia. c) Aciertos entre aciertos más lecturas, con tasas. d) `offset 1w`. e) `predict_linear(...[6h], 4*3600)`. |
| P3 | a) Es un *gauge*: valor o `avg_over_time`. b) Rango corto: al menos cuatro intervalos. c) Es acumulado: usar `increase`. d) Usar `max`. e) Cardinalidad sin límite y datos sensibles: retirarlas. |
| P4 | a) Unos 32,4 GB, con margen adicional. b) 2,4 millones. c) Mucha memoria y consultas lentas: limitar tablas o agregarlas. d) `remote_write` a un almacén de largo plazo. e) No: tolerancia a fallos y deduplicación posterior. |
| P5 | a) Dos trabajos con `file_sd_configs`. b) Objetivos con puertos y etiquetas. c) Generarla con Ansible. d) `pg_up == 0` y `for: 2m`; inactiva, pendiente y activa. e) No: quedarían 100 GB; en unas 24 h. f) Red limitada y TLS o autenticación; alerta siempre activa hacia un servicio externo. |
