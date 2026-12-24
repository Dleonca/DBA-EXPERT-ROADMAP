# Examen diario — Semana 68, Día 1: Replicación geográfica

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 68, Día 1: *Replicación geográfica*), `FUNDAMENTALS/S68D1_REPLICACION_GEOGRAFICA.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y cálculo):**
  - Factores de la replicación a distancia.
  - Modos síncrono, asíncrono, retrasado y lógico.
  - Estrella, cascada y Far Sync.
  - Ancho de banda y retención de WAL o redo.
  - Cortes del enlace y supervisión.
  - Seguridad y ubicación de los datos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Patrones multirregión → Semana 68, Día 2; latencia en detalle → Día 3; quorum → Día 4; consenso → Día 5.
  - Costes y capacidad → Semana 71; cumplimiento y protección de datos en profundidad → Semana 72.
  - Replicación (Semanas 44 y 45), Data Guard (Semanas 47 y 48), RPO y RTO (Semana 51), TLS (Semana 65) y consistencia (Semana 67) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué la replicación síncrona suele ser mala idea entre regiones lejanas?

2. ¿Por qué el enlace se calcula con el pico y no con la media?

3. ¿Qué ventaja y qué riesgo tiene la cascada?

4. ¿Qué hace una instancia Far Sync en Oracle?

5. ¿De qué protege una réplica retrasada y qué no sustituye?

6. ¿Para qué sirve un archivo de WAL accesible desde la región remota?

7. ¿Qué riesgo tiene un slot de replicación sin límite?

8. ¿Qué diferencia hay entre retraso de transporte y de aplicación?

9. ¿Cuándo prefieres replicación lógica entre regiones?

---

## Sección práctica

**Ejercicio 1. Elegir el modo.** Indica una solución y su RPO aproximado:

a) Banco Oracle que no puede perder datos si cae su centro principal; la standby está a 1.500 km
b) Empresa PostgreSQL que acepta perder unos segundos
c) Sede pequeña con mala conexión que acepta perder una hora
d) Protección ante un `DELETE` erróneo descubierto en una hora
e) Otra región que solo puede recibir tablas sin datos personales

**Ejercicio 2. Calcular el enlace.** El WAL alcanza 25 MB/s en los picos y 4 MB/s de media.

a) Calcula el enlace en Mbit/s con margen 1,5 y compresión 2:1.
b) El enlace real es de 100 Mbit/s y no hay compresión. ¿Cuántos MB/s admite, sin contar pérdidas?
c) El pico dura 20 minutos. ¿Cuántos MB quedan pendientes?
d) Después vuelve la media. ¿Cuánto tarda en ponerse al día?
e) `max_slot_wal_keep_size` es de 10 GB. ¿Qué puede ocurrir?

**Ejercicio 3. Diseñar la topología.** Madrid tiene un primario y una réplica. Frankfurt necesita tres réplicas, una con 4 horas de retraso.

a) Dibuja una topología con una sola transferencia entre regiones.
b) Escribe los parámetros de la réplica retrasada en PostgreSQL.
c) ¿Qué ocurre en Frankfurt si falla su réplica de entrada? Propón una solución.
d) ¿Cómo proteges el tráfico entre regiones?
e) ¿Cómo creas la primera copia de 6 TB sin saturar el enlace?

**Ejercicio 4. Resolver un corte.** El enlace estuvo caído 14 horas.

a) El slot sigue siendo válido. ¿Qué ocurre al volver la red?
b) El slot fue invalidado, pero el archivo remoto está completo. ¿Qué haces?
c) No hay slot válido ni archivo. ¿Qué queda?
d) En Oracle faltan archivos de redo en la standby. ¿Qué intenta el sistema y qué opciones tienes si el primario ya los borró?
e) Escribe tres alertas que habrían avisado a tiempo.

**Ejercicio 5. Diagnosticar y decidir.**

a) La réplica recibe todo el WAL, pero aplica con 40 minutos de retraso. ¿Dónde buscas?
b) No recibe WAL a tiempo solo durante las copias nocturnas. Explica y corrige.
c) El primario no tiene actividad y el tablero indica 3 horas de retraso. ¿Es real?
d) Un compañero propone promover Frankfurt automáticamente cuando no responda Madrid. Responde.
e) La réplica remota tiene la cuarta parte de la CPU del primario. ¿Qué riesgo ves?
f) ¿Qué demuestra que el plan funciona de verdad?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Cada confirmación espera el viaje de ida y vuelta. |
| T2 | El retraso crece justo en los picos. |
| T3 | Menos tráfico y carga; dependencia de la réplica intermedia. |
| T4 | Recibe redo cerca en síncrono y lo reenvía lejos en asíncrono. |
| T5 | Errores lógicos recientes; no sustituye backup ni PITR. |
| T6 | Recuperarse de cortes largos sin reconstruir. |
| T7 | Llena el disco del primario. |
| T8 | Falta recibir; recibido y sin aplicar. |
| T9 | Subconjuntos, versiones distintas o datos que no deben salir. |
| P1 | a) Far Sync cercana, 0 si sobrevive. b) Asíncrona, segundos. c) Archivado frecuente, menos de una hora. d) Réplica retrasada más PITR. e) Lógica filtrada, segundos. |
| P2 | a) 150. b) 12,5. c) 15.000. d) Unos 29 minutos, a 8,5 MB/s. e) Slot invalidado: archivo o reconstrucción. |
| P3 | a) Réplica de Madrid a una de Frankfurt, y desde ella a las demás. b) Origen y `recovery_min_apply_delay = '4h'`. c) Las demás dejan de recibir: apuntar a otra fuente. d) TLS con verificación y enlace privado. e) Restaurar backup en la región o envío físico. |
| P4 | a) Se pone al día sola. b) Recuperar con `restore_command` y rehacer el slot. c) Reconstruir. d) Resolver el hueco; restaurarlos de backup o avanzar con `FROM SERVICE`. e) Retraso, WAL retenido, disco y archivado. |
| P5 | a) CPU, disco o conflictos de la réplica, no la red. b) Compiten por el enlace: limitar o mover copias. c) Puede ser falso: comparar LSN. d) Riesgo de dos primarios; decisión humana o tercer sitio. e) No soportará producción. f) Conmutación y vuelta ensayadas, con RPO y RTO medidos. |
