# Examen diario — Semana 57, Día 5: Compose

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 57, Día 5: *Compose*), `FUNDAMENTALS/S57D5_COMPOSE.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño de laboratorios):**
  - Servicios, redes, volúmenes y secretos.
  - Salud y orden de arranque.
  - Variables y combinación de archivos.
  - Recreación y conservación de datos.
  - Perfiles, uso en CI y límites.
  - Réplica y práctica de promoción.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - PostgreSQL y Oracle en contenedores → Semana 57, Día 6 (no se evalúa).
  - Kubernetes → Semana 58; operadores → Semana 59; supervisión → Semana 60.
  - Docker, imágenes, volúmenes y redes (Semana 57, Días 1 a 4), replicación (Semana 44) y migraciones (Semana 55) se dan por conocidos.

---

## Sección teórica

1. ¿Qué ventaja tiene Compose frente a varios comandos `docker run`?

2. ¿Qué diferencia hay entre `service_started` y `service_healthy`?

3. ¿Para qué sirve `service_completed_successfully`?

4. ¿Qué diferencia hay entre `.env` y `env_file`?

5. ¿Qué diferencia hay entre `stop`, `down` y `down -v`?

6. ¿Por qué se prefieren los secretos en archivo a las variables?

7. ¿Qué ocurre al ejecutar `up` dos veces sin cambios? ¿Y si cambia la imagen?

8. ¿Para qué sirven los perfiles?

9. ¿Por qué Compose no basta para una producción con alta disponibilidad?

---

## Sección práctica

**Ejercicio 1. Revisar un archivo.**

```yaml
services:
  db:
    image: postgres
    environment:
      POSTGRES_PASSWORD: Erp2026
    ports: ["5432:5432"]
  app:
    image: empresa/app:latest
    depends_on: [db]
    environment:
      DB_HOST: localhost
```

a) Encuentra siete problemas.
b) ¿Por qué `app` falla a veces al arrancar?
c) ¿Por qué `DB_HOST: localhost` no funciona?
d) Reescribe el archivo completo.
e) Escribe el comando que valida el resultado antes de usarlo.

**Ejercicio 2. Definir la salud.**

a) Escribe el `healthcheck` de un primario PostgreSQL.
b) Escribe el de una réplica, que confirme que está en recuperación.
c) ¿Demuestra ese control que la réplica recibe cambios? ¿Qué añadirías?
d) Con `interval: 5s`, `retries: 20` y `start_period: 30s`, ¿cuánto puede tardar aproximadamente en marcarse como no sano un servicio que nunca responde? Ignora la duración de cada prueba.
e) Oracle tarda ocho minutos en crear la base. ¿Qué ajustas?

**Ejercicio 3. Diseñar un laboratorio.** Necesitas un primario, una réplica, migraciones y PgBouncer.

a) Dibuja las dependencias y la condición de cada una.
b) Define redes, volúmenes y puertos publicados.
c) Escribe el servicio de migraciones.
d) La réplica solo debe hacer `pg_basebackup` la primera vez. ¿Qué condición usas?
e) ¿Por qué aparece `$$` en algunos comandos del archivo?
f) Añade Oracle como servicio opcional y escribe el comando que lo activa.

**Ejercicio 4. Predecir cambios.** Hay datos en un volumen con nombre. Indica qué ocurre:

a) Cambias `POSTGRES_PASSWORD` y ejecutas `up -d`.
b) Cambias la imagen de 17.1 a 17.2.
c) Cambias la imagen de 17.2 a 18.
d) Ejecutas `down` y después `up -d`.
e) Un compañero ejecuta `down -v` por error. ¿Qué se pierde y cómo reduces ese riesgo?
f) Cambias un script de `initdb` y reinicias.

**Ejercicio 5. Usar CI y practicar una promoción.**

a) Enumera cuatro diferencias entre el archivo del laboratorio y el de CI.
b) Escribe los comandos de CI: levantar, probar y destruir, aunque falle la prueba.
c) ¿Por qué `down -v` y tmpfs son aceptables en CI?
d) Detienes el primario y promueves la réplica. Escribe los comandos y la comprobación.
e) Alguien ejecuta después `docker compose up -d`. ¿Qué peligro aparece y qué debía hacerse con el antiguo primario?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Entorno completo, versionado y repetible. |
| T2 | Ha arrancado; supera la comprobación de salud. |
| T3 | Esperar a un trabajo que termina bien. |
| T4 | Sustituye valores en el archivo; carga variables en el contenedor. |
| T5 | Para; elimina contenedores y redes; elimina también los volúmenes. |
| T6 | Las variables se ven con `inspect` y `config`. |
| T7 | No cambia nada; recrea el servicio con sus volúmenes. |
| T8 | Activar servicios opcionales. |
| T9 | Un solo servidor y sin conmutación propia. |
| P1 | a) Imagen sin versión, `latest`, clave visible, puerto abierto, sin volumen con nombre, sin salud, dependencia simple, host incorrecto, sin tiempo de parada. b) PostgreSQL aún no acepta conexiones. c) Es el propio contenedor: usar `db`. d) Corrige todo lo anterior. e) `docker compose config --quiet`. |
| P2 | a) `pg_isready` con tiempos. b) `pg_is_in_recovery()` igual a `t`. c) No: `pg_stat_wal_receiver` o el retraso. d) Unos 130 s: 30 + 20 × 5. e) `start_period` mayor de ocho minutos. |
| P3 | a) Réplica y migraciones, primario sano; PgBouncer, migraciones terminadas. b) Red interna, un volumen por nodo y solo PgBouncer en `127.0.0.1`. c) Imagen fijada, montaje en lectura, dependencia y `restart: "no"`. d) Que no exista `PG_VERSION`. e) Evita que Compose sustituya la variable. f) `profiles` y `--profile oracle up -d`. |
| P4 | a) Se recrea, pero la clave no cambia. b) Arranca con los mismos datos. c) No arranca. d) Se conservan los datos. e) Todos los volúmenes del proyecto; copias, avisos y volúmenes externos. f) Nada: solo se usa con datos vacíos. |
| P5 | a) Datos efímeros, sin puertos, menos servicios y sin reinicio. b) `up -d --wait`, prueba y `down -v` garantizado con `trap` o un paso final. c) No hay datos que conservar. d) `stop`, `pg_promote()` y `pg_is_in_recovery()` igual a `f`. e) Dos primarios: mantenerlo parado y reconstruirlo como réplica con `pg_rewind` o copia nueva. |
