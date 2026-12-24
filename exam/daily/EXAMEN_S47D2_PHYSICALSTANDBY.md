# Examen diario — Semana 47, Día 2: Physical standby

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 47, Día 2: *Physical standby*), `FUNDAMENTALS/S47D2_PHYSICAL_STANDBY.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de implantación):**
  - Modos de apertura y licencia.
  - Preparación de la primaria y de la *standby*.
  - Creación con `DUPLICATE … FROM ACTIVE DATABASE` y alternativas.
  - *Standby redo logs*: tamaño y número.
  - *Snapshot standby*.
  - Archivos nuevos y operaciones que requieren atención.
  - Validación, rendimiento y copias desde la *standby*.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Atributos de transporte → Semana 47, Día 3; Redo Apply en detalle → Día 4; *switchover* → Día 5.
  - Broker → Semana 48; RAC → Semana 49.
  - Arquitectura de Data Guard (Semana 47, Día 1) y RMAN (Semana 42) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué no se pueden crear objetos propios en una *standby* física?

2. Compara `MOUNTED`, `READ ONLY` y `READ ONLY WITH APPLY`.

3. ¿Cómo consigue una *snapshot standby* descartar los cambios de prueba?

4. ¿Por qué un *failover* hacia una *snapshot standby* tarda más?

5. ¿Por qué hace falta un registro estático en el *listener* durante la creación?

6. ¿Qué ventaja tiene duplicar desde la base activa? ¿Cuándo es mejor usar copias existentes?

7. ¿Qué diferencia hay entre `STANDBY_FILE_MANAGEMENT` en `AUTO` y en `MANUAL`?

8. ¿Por qué las copias RMAN hechas en la *standby* sirven para la primaria?

9. ¿Qué cambios de la primaria no llegan por el redo?

---

## Sección práctica

**Ejercicio 1. Preparar la primaria.**

a) Escribe las órdenes para garantizar que todo cambio genere redo.
b) Hay 3 grupos de 2 GB en una instancia. ¿Cuántos *standby redo logs* creas y de qué tamaño?
c) ¿Y con RAC de dos hilos, con 3 grupos cada uno?
d) ¿Por qué se deja el destino remoto en `DEFER` al principio?
e) Enumera otros tres parámetros necesarios.

**Ejercicio 2. Crear la *standby*.**

a) Ordena: iniciar la aplicación, copiar el archivo de contraseñas, `DUPLICATE`, habilitar el destino, arrancar en `NOMOUNT`, configurar red y *listener*, preparar la primaria.
b) Escribe la orden `DUPLICATE` básica con los tres ajustes más importantes del *spfile*.
c) RMAN no puede conectar con la instancia auxiliar por la red. ¿Qué dos causas revisas primero?
d) ¿Cuándo es correcto `NOFILENAMECHECK`? ¿Qué peligro tendría en el mismo servidor?
e) Escribe el inicio de la aplicación y la comprobación.

**Ejercicio 3. Estimar la creación.** La base ocupa 8 TB y el enlace ofrece 110 MB/s reales. La primaria genera 15 GB de redo por hora y conserva los *archived logs* durante 12 horas. (1 TB = 1.000.000 MB.)

a) Calcula la duración de la copia.
b) ¿Cuánto redo se genera durante ese tiempo?
c) ¿Qué problema provoca la conservación de 12 horas?
d) Propón una solución para ese problema.
e) Propón una alternativa que no use la red para la copia principal.

**Ejercicio 4. Usar una *snapshot standby*.** Desarrollo necesita cinco horas de pruebas con escrituras.

a) Escribe la conversión y la vuelta.
b) ¿Se recibe redo durante las pruebas? ¿Se aplica?
c) La primaria genera 15 GB por hora y la *standby* aplica 60 GB por hora. ¿Cuánto redo se acumula y cuánto tarda en ponerse al día, si la primaria mantiene su ritmo?
d) ¿Qué espacio hay que vigilar?
e) ¿Qué riesgo comunicas al negocio antes de empezar?

**Ejercicio 5. Diagnosticar y validar.**

a) Aparece un archivo `UNNAMED00048`. ¿Qué ocurrió?
b) Hay bloques inválidos tras una carga. ¿Qué faltaba y qué vista lo confirma?
c) Se añadió memoria y se cambiaron parámetros solo en la primaria. ¿Qué puede ocurrir al cambiar de papel?
d) La base se abre en solo lectura y alguien reinicia la aplicación, sin licencia Active Data Guard. ¿Qué problema hay?
e) Escribe una lista de seis comprobaciones para dar por válida la *standby*.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Es una copia idéntica de bloques, sin escrituras locales. |
| T2 | Aplica sin consultas; consulta sin aplicar; ambas, con licencia adicional. |
| T3 | Con un punto de restauración garantizado y Flashback. |
| T4 | Debe volver a física y aplicar el redo acumulado. |
| T5 | El registro dinámico no ofrece un servicio utilizable en `NOMOUNT`. |
| T6 | No necesita copias intermedias; con bases muy grandes o red limitada. |
| T7 | Crea los archivos automáticamente; se detiene hasta que actúe el DBA. |
| T8 | Misma base y mismo DBID; conviene un catálogo compartido. |
| T9 | Parámetros, grupos de *online redo* y, según el caso, contraseñas o temporales. |
| P1 | a) ARCHIVELOG y `ALTER DATABASE FORCE LOGGING`. b) 4 de 2 GB. c) 8: cuatro por hilo. d) La *standby* aún no existe. e) `LOG_ARCHIVE_CONFIG`, `LOG_ARCHIVE_DEST_2`, `FAL_SERVER`, `STANDBY_FILE_MANAGEMENT` o `DB_UNIQUE_NAME`. |
| P2 | a) Primaria, red, contraseñas, `NOMOUNT`, `DUPLICATE`, aplicación y destino. b) `FOR STANDBY FROM ACTIVE DATABASE SPFILE SET db_unique_name … log_archive_dest_2 … fal_server`. c) Registro estático y archivo de contraseñas. d) Rutas iguales en otro servidor; en el mismo podría sobrescribir la primaria. e) `RECOVER MANAGED STANDBY DATABASE DISCONNECT`; `V$DATAGUARD_PROCESS` y retrasos. |
| P3 | a) ≈ 20 h. b) ≈ 300 GB. c) Pueden faltar logs al terminar: hueco. d) Conservarlos hasta aplicarse, con espacio suficiente en la FRA. e) Restaurar desde copias transportadas físicamente. |
| P4 | a) Cancelar, `CONVERT TO SNAPSHOT STANDBY` y abrir; montar, `CONVERT TO PHYSICAL STANDBY`, montar y aplicar. b) Sí; no. c) 75 GB; 75 / 45 ≈ 1 h 40 min. d) La FRA: *flashback logs* y redo recibido. e) Un *failover* tardaría más en ese periodo. |
| P5 | a) Gestión manual al añadir un archivo. b) `FORCE LOGGING`; `V$NONLOGGED_BLOCK`. c) Mal rendimiento o fallos: igualar parámetros. d) Se activa una función con licencia. e) Papel, recepción, aplicación, huecos, archivos, bloques, temporales y verificación de *switchover*. |
