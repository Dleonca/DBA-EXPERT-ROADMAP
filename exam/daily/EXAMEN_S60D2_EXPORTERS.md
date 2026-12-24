# Examen diario — Semana 60, Día 2: Exporters

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 60, Día 2: *Exporters*), `FUNDAMENTALS/S60D2_EXPORTERS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño e impacto):**
  - Tipos de exporters y métricas nativas.
  - Usuario, permisos y límites.
  - Coste de la recolección y cardinalidad.
  - Métricas propias y de copias.
  - Comprobaciones externas.
  - Oracle y sus licencias.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Grafana → Semana 60, Día 3; Alertmanager → Día 4; logs → Día 5.
  - Supervisión de servicios en la nube → Semana 61.
  - Prometheus (Semana 60, Día 1), systemd y Bash (Semana 53), roles de PostgreSQL y contenedores (Semana 57) se dan por conocidos.

---

## Sección teórica

1. ¿Qué hace un exporter cada vez que Prometheus lo consulta?

2. ¿Por qué la frecuencia de recolección afecta a la base de datos?

3. ¿Qué diferencia hay entre `up` y `pg_up`?

4. ¿Por qué basta `pg_monitor` y no se usa un superusuario?

5. ¿Cuándo usas el *textfile collector* y cuándo un exporter SQL?

6. ¿Qué detecta blackbox_exporter que no detecta postgres_exporter?

7. ¿Por qué conviene instalar el exporter junto a la base?

8. ¿Por qué la antigüedad de la última copia necesita otra fuente?

9. ¿Qué riesgo de licencia hay con las métricas de Oracle?

---

## Sección práctica

**Ejercicio 1. Elegir la fuente.** Indica de dónde obtienes cada dato:

a) Uso de CPU del servidor
b) Clientes en espera en PgBouncer
c) Miembro líder de Patroni
d) Fin de un script de copia nocturna
e) Facturas pendientes de procesar
f) Acceso real al puerto del Service del primario

**Ejercicio 2. Preparar PostgreSQL.**

a) Escribe el usuario de supervisión, con permisos mínimos, tiempo máximo y límite de conexiones.
b) Escribe la cadena de conexión por socket local, con un nombre de aplicación reconocible.
c) ¿Qué regla de acceso necesita y qué ventaja tiene sobre una contraseña?
d) Un compañero ejecuta el exporter con `--dsn "password=..."`. Da dos riesgos.
e) ¿Quién debe poder leer `/metrics` y cómo lo limitas?

**Ejercicio 3. Evaluar el impacto.** Prometheus recoge cada 15 segundos. Un colector que calcula el tamaño de todas las tablas tarda 6 segundos.

a) ¿Qué porcentaje del tiempo está activa esa consulta?
b) Se añade un segundo Prometheus idéntico. ¿Qué ocurre?
c) Propón tres soluciones.
d) El tiempo máximo del exporter es de 10 segundos y una consulta tarda 12. ¿Qué debe ver el DBA?
e) Se activa `pg_stat_statements` sin límite. ¿Qué riesgo aparece y qué configuras?

**Ejercicio 4. Publicar una métrica de copia.**

a) Escribe una función Bash que publique la hora de la última copia correcta.
b) ¿Por qué escribes en un archivo temporal y después lo mueves?
c) Escribe la consulta que calcula las horas desde la última copia.
d) El script falla antes de publicar. ¿Qué muestra la métrica y por qué es útil?
e) ¿Qué ocurre si el servidor de copias desaparece por completo? ¿Cómo lo detectas?

**Ejercicio 5. Resolver situaciones.**

a) `up` vale 1 y `pg_up` vale 0. ¿Qué ocurre?
b) `up` vale 0, pero la aplicación funciona. ¿Qué revisas?
c) Los exporters muestran todo correcto y los clientes no conectan. ¿Qué te falta?
d) Tras actualizar a PostgreSQL 17, los paneles de checkpoints quedan vacíos. ¿Causa?
e) Escribe el usuario de supervisión de Oracle. ¿Qué vistas evitas sin Diagnostics Pack?
f) Escribe una métrica SQL propia y tres condiciones que debe cumplir su consulta.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Ejecuta consultas y las convierte en métricas. |
| T2 | Cada recolección ejecuta trabajo en la base. |
| T3 | Responde el exporter; responde PostgreSQL. |
| T4 | Permite leer estadísticas sin poder administrar. |
| T5 | Resultado de un script; valor obtenido por una consulta. |
| T6 | Red, DNS, balanceador y acceso real. |
| T7 | Mide la base y no la red; permite conexión local. |
| T8 | La base no conoce el resultado de la herramienta de copias. |
| T9 | AWR y ASH requieren Diagnostics Pack. |
| P1 | a) node_exporter. b) pgbouncer_exporter. c) `/metrics` de Patroni. d) *Textfile collector*. e) Exporter SQL. f) blackbox_exporter. |
| P2 | a) `LOGIN`, `pg_monitor`, `statement_timeout` y `CONNECTION LIMIT`. b) Directorio del socket, usuario, base y `application_name`. c) `peer` con mapa; no guarda secretos. d) Procesos visibles e historial. e) Solo Prometheus: cortafuegos y TLS o autenticación. |
| P3 | a) 40 %. b) Hasta el 80 % si no comparten resultado. c) Menor frecuencia, caché, desactivarlo o trabajo separado. d) Error de esa recolección y su duración, no «todo correcto». e) Muchas series cambiantes: limitar las principales y no exponer el texto. |
| P4 | a) Métrica con `HELP`, `TYPE`, etiquetas y fecha Unix. b) Evita leer un archivo incompleto. c) `time()` menos la métrica, dividido entre 3600. d) La última hora correcta: su antigüedad crece. e) La serie desaparece: `absent()` o inventario esperado. |
| P5 | a) Funciona el exporter, pero no llega a PostgreSQL. b) Servicio del exporter, puerto, red y certificados. c) Prueba externa del punto de entrada. d) Las columnas pasaron a `pg_stat_checkpointer`: actualizar exporter y consultas. e) `CREATE SESSION` y lectura concreta; evitar `DBA_HIST` y ASH. f) Barata, indexada, con límite de tiempo y sin datos personales. |
