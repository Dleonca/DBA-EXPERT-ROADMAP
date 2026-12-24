# Examen diario — Semana 44, Día 5: Lag

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 44, Día 5: *Lag*), `FUNDAMENTALS/S44D5_LAG.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de medición y diagnóstico):**
  - Fases del retraso: envío, escritura, sincronización y aplicación.
  - Medida en bytes y en tiempo; interpretaciones engañosas.
  - Causas por fase y proceso `startup` como límite.
  - Relación con conflictos, *slots*, RPO y RTO.
  - Tabla de latido.
  - Umbrales, alertas y acciones correctoras.
  - Retraso en cascada y retraso intencionado.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Montaje de la réplica → Semana 44, Día 6 (no se evalúa).
  - Retraso en replicación lógica → Semana 45; umbrales de *failover* en Patroni → Semana 46.
  - Prometheus y Grafana → Semana 60.
  - *Streaming*, conflictos, *slots* y modo síncrono (Semana 44, Días 1 a 4) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia mide cada fase del retraso y qué recurso suele limitarla?

2. ¿Por qué conviene medir en bytes y en tiempo?

3. ¿Por qué `now() - pg_last_xact_replay_timestamp()` puede indicar un retraso falso?

4. ¿Qué miden `write_lag`, `flush_lag` y `replay_lag`, y qué no muestran?

5. ¿Por qué un *standby* con el mismo hardware puede no seguir el ritmo del primario?

6. ¿Qué parte del retraso afecta al RPO y cuál al RTO?

7. ¿Qué ventaja tiene una tabla de latido y qué requisito impone?

8. ¿Cómo influye `max_standby_streaming_delay` en la forma del retraso?

9. ¿Cómo se supervisa un *standby* con retraso intencionado?

---

## Sección práctica

**Ejercicio 1. Localizar la fase.**

```text
 name | pendiente_envio | pendiente_flush | pendiente_replay | flush_lag   | replay_lag
 db04 | 0 bytes         | 1840 kB         | 6312 MB          | 00:00:00.05 | 00:12:41
 db06 | 4100 MB         | 900 kB          | 300 kB           | 00:03:20    | 00:03:20
```

a) ¿Qué fase limita a cada *standby*?
b) Si el primario se pierde ahora, ¿qué *standby* perdería más datos?
c) ¿Qué tendría que hacer `db04` antes de abrirse como primario?
d) ¿Qué comprobarías a continuación en cada uno?
e) ¿Cuál es apto para alta disponibilidad?

**Ejercicio 2. Evitar conclusiones erróneas.**

a) Un *standby* muestra 25 minutos de retraso en tiempo; recibido y aplicado coinciden, y el primario no tiene actividad. Interpreta.
b) Otro muestra recibido y aplicado iguales, pero está desconectado desde ayer. ¿Qué dice la comparación y por qué engaña?
c) ¿Qué indica que `replay_lag` sea `NULL`?
d) Diseña el latido: tabla, actualización y consulta.
e) El latido devuelve −3 segundos. ¿Qué sospechas?

**Ejercicio 3. Calcular la recuperación.** Durante una carga masiva de 30 minutos, el primario genera 2,4 GB/min y el *standby* aplica 1,6 GB/min. Después, el primario genera 0,4 GB/min.

a) Calcula el retraso acumulado al terminar la carga.
b) ¿Cuánto tarda en ponerse al día?
c) ¿Cuánto WAL retiene como máximo el *slot*, si el *standby* recibe todo al instante? Justifica.
d) ¿Y si el límite estuviera en la red, con 1,6 GB/min de envío?
e) Propón dos cambios en la carga y uno en el *standby*.

**Ejercicio 4. Diagnosticar la aplicación lenta.** En `db04`:

```text
 backend_type | wait_event_type | wait_event
 startup      | IPC             | RecoveryConflictSnapshot
```

a) ¿Qué está esperando el proceso?
b) Escribe la consulta que localiza las sesiones más antiguas.
c) `max_standby_streaming_delay` vale `-1`. ¿Qué consecuencia tiene?
d) Ofrece una solución inmediata y dos permanentes.
e) En otro caso, `startup` usa el 100 % de un núcleo, sin conflictos. ¿Qué propones?
f) ¿Y si espera lecturas de disco?

**Ejercicio 5. Definir la vigilancia.** Hay un *standby* de alta disponibilidad, uno de informes y uno con 4 horas de retraso intencionado.

a) Propón umbrales para cada uno.
b) Escribe una consulta que distinga riesgo de pérdida y retraso de aplicación.
c) ¿Qué fallo no detecta esa consulta y cómo lo cubres?
d) Un *standby* en cascada va atrasado y el primario no lo muestra. ¿Dónde mides y cómo se compone el retraso?
e) Redacta un mensaje para negocio que explique un retraso de 12 minutos en los informes.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Diferencias entre posiciones consecutivas: red, disco del *standby* y proceso `startup`. |
| T2 | Volumen exacto y antigüedad comprensible; cada una engaña por separado. |
| T3 | Crece cuando el primario no genera transacciones. |
| T4 | Tiempo hasta la confirmación de WAL reciente; no el volumen pendiente. |
| T5 | Muchos procesos generan WAL y uno solo lo aplica. |
| T6 | Lo no recibido; lo recibido sin aplicar. |
| T7 | Mide el recorrido completo aun sin actividad; relojes sincronizados. |
| T8 | Crea escalones de espera hasta el límite y luego cancela. |
| T9 | Se vigila la recepción; el retraso de aplicación esperado es el configurado. |
| P1 | a) Aplicación; envío o red. b) `db06`: unos 4 GB. c) Aplicar unos 6,3 GB. d) Conflictos y `startup`; red y `walsender`. e) Ninguno en ese estado: uno alarga el RTO y el otro, el RPO. |
| P2 | a) Está al día. b) Solo que aplicó lo recibido; no conoce lo que falta: mirar `pg_stat_wal_receiver` o el primario. c) Sin actividad reciente y todo confirmado. d) Fila con `now()` cada pocos segundos y resta en el *standby*. e) Relojes desajustados. |
| P3 | a) 0,8 × 30 = 24 GB. b) 24 / 1,2 = 20 min. c) Muy poco: avanza con lo sincronizado, no con lo aplicado. d) Retendría esos 24 GB y habría riesgo de pérdida. e) Lotes menores u horario valle; más memoria, E/S o lectura anticipada. |
| P4 | a) Una consulta que necesita filas que el WAL elimina. b) `pg_stat_activity` ordenada por `xact_start`. c) Espera sin límite. d) Terminar la consulta; limitar la espera, separar informes o `hot_standby_feedback`. e) Reducir picos de WAL y usar CPU más rápida por núcleo. f) Más memoria, mejor disco y `recovery_prefetch`. |
| P5 | a) Segundos y pocos MB; decenas de minutos; recepción baja y unas 4 h de aplicación. b) Compara `flush_lsn` con el actual y `replay_lag` con un umbral. c) El *standby* ausente de la vista: comparar con una lista esperada. d) En el intermedio o con latido; suma de tramos. e) Antigüedad de los datos, sin pérdida, efecto, acción y hora estimada. |
