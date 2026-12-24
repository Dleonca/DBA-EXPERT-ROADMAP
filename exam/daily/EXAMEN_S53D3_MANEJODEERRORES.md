# Examen diario — Semana 53, Día 3: Manejo de errores

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 53, Día 3: *Manejo de errores*), `FUNDAMENTALS/S53D3_MANEJO_DE_ERRORES.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database, a través de sus clientes de línea de comandos.
- **Temas incluidos (nivel de análisis y robustez):**
  - Códigos de salida.
  - Modo estricto y sus límites.
  - `trap`, limpieza y señales.
  - Clases de error y reintentos seguros.
  - Operaciones atómicas con archivos.
  - Detección de fallos en `psql`, `sqlplus`, RMAN y tuberías.
  - Mensajes útiles y depuración.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Niveles, formatos y destinos del registro → Semana 53, Día 4; cron, timers y `flock` en detalle → Día 5.
  - Excepciones en Python → Semana 54; alertas centralizadas → Semana 60.
  - Bash avanzado y funciones (Semana 53, Días 1 y 2) se dan por conocidos.

---

## Sección teórica

1. ¿Qué hace cada opción de `set -Eeuo pipefail`?

2. ¿Por qué `set -e` no sustituye la comprobación explícita de los pasos críticos?

3. ¿Por qué `local v=$(comando)` puede ocultar un fallo?

4. Diferencia `trap EXIT`, `trap ERR` y `trap TERM`.

5. ¿Qué ocurre con la limpieza si el proceso recibe `SIGKILL`? ¿Cómo se diseña un bloqueo que lo resista?

6. ¿Qué diferencia hay entre un error transitorio y uno permanente? ¿Cuál se reintenta?

7. ¿Por qué no se debe reintentar a ciegas una promoción o un `DELETE`?

8. ¿Por qué `sqlplus` puede terminar con 0 aunque el SQL falle?

9. ¿Por qué el archivo temporal debe estar en el mismo sistema de archivos que el definitivo?

---

## Sección práctica

**Ejercicio 1. Predecir el comportamiento.** Todos los scripts empiezan con `set -e`:

a) `f() { false; echo sigo; }; if f; then echo ok; fi`
b) `g() { local v=$(false); echo sigo; }; g`
c) `h() { local v; v=$(false); echo sigo; }; h`
d) `false | cat; echo sigo`, sin `pipefail`. ¿Y con `pipefail`?
e) Un script termina con código 137. ¿Qué ha ocurrido? ¿Y con 127?

**Ejercicio 2. Corregir una copia peligrosa.**

```bash
#!/bin/bash
pg_dump -d erp | gzip > /backups/erp.sql.gz
find /backups -name '*.gz' -mtime +7 -delete
echo "Copia correcta"
```

a) `pg_dump` falla a mitad. ¿Qué queda en disco y qué código devuelve el script?
b) ¿Qué ocurre si esto se repite durante ocho días?
c) Reescribe el script con temporal, verificación y cambio de nombre.
d) ¿Cuándo debe ejecutarse la purga?
e) ¿Cómo obtienes el código de cada comando de la tubería?

**Ejercicio 3. Revisar una función de reintentos.**

```bash
retry() {
  local intentos="$1" espera="$2"; shift 2
  local n=1 rc
  while true; do
    if "$@"; then return 0; fi
    rc=$?
    if (( n >= intentos )); then return "$rc"; fi
    sleep "$espera"; n=$((n + 1)); espera=$((espera * 2))
  done
}
```

a) El comando falla siempre con código 1. ¿Qué devuelve `retry` al final? Explica por qué.
b) ¿Qué consecuencia tiene en un script de copias?
c) Corrige la función.
d) Con `retry 5 2`, ¿cuántos segundos espera en total si todos los intentos fallan?
e) Añade un máximo de 60 segundos por espera. ¿Cuál es el total con `retry 7 2`?
f) Indica si reintentarías: `pg_isready`, un error de permisos, un *deadlock* y `DROP TABLE`.

**Ejercicio 4. Escribir la cabecera segura.**

a) Escribe la función de limpieza, que borre el directorio temporal y conserve el código original.
b) Escribe el `trap ERR` con línea y comando.
c) El script lanza un `pg_dump` en segundo plano y recibe `SIGTERM`. ¿Qué debe hacer?
d) Escribe un mensaje de error completo para una copia fallida de `pg-erp`.
e) ¿Por qué es peligroso activar `set -x` en producción?

**Ejercicio 5. Detectar fallos por motor.**

a) Escribe las dos opciones de `psql` y las dos órdenes de `sqlplus` que un script debe llevar para detectar errores y evitar configuraciones ajenas.
b) `psql` devuelve 2 o 3. ¿Qué significa cada código y qué harías?
c) RMAN devuelve 0, pero el log contiene `ORA-`. ¿Qué haces?
d) Hay que exportar tres bases y falla la segunda. Escribe un bucle que continúe y termine con error al final.
e) Define cinco códigos de salida propios y documéntalos.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Hereda `ERR`; termina ante errores; exige variables definidas; detecta fallos en toda la tubería. |
| T2 | No actúa en condiciones ni en funciones llamadas dentro de ellas. |
| T3 | El código que queda es el de `local`. |
| T4 | Siempre al terminar; al fallar un comando; al recibir la señal. |
| T5 | No se ejecuta; bloqueo del sistema que se libera al morir el proceso. |
| T6 | Puede desaparecer solo; no se arregla repitiendo. Se reintenta el transitorio. |
| T7 | Pudo haberse aplicado: hay que comprobar el estado. |
| T8 | Falta `WHENEVER SQLERROR`. |
| T9 | Solo ahí el cambio de nombre es atómico. |
| P1 | a) `sigo` y `ok`. b) `sigo`: el fallo se oculta. c) Termina con error, sin imprimir. d) Imprime `sigo`; con `pipefail` termina antes. e) `SIGKILL`; comando no encontrado. |
| P2 | a) Un archivo incompleto y código 0. b) La purga acaba borrando las copias buenas. c) Temporal junto al destino, comprobar código y contenido, y `mv`. d) Solo tras una copia verificada. e) `PIPESTATUS`, guardado inmediatamente. |
| P3 | a) 0: después de un `if` sin rama ejecutada, `$?` vale 0. b) Un fallo definitivo parece un éxito. c) `rc=0; "$@"` seguido de captura del código con `rc=$?` en caso de fallo, o capturarlo en `else`. d) 2 + 4 + 8 + 16 = 30. e) 2 + 4 + 8 + 16 + 32 + 60 = 122. f) Sí; no; sí, la transacción completa; no sin comprobar. |
| P4 | a) `local rc=$?` primero, comprobar el directorio, borrar y salir con `rc`. b) `LINENO` y `BASH_COMMAND`. c) Enviar la señal al hijo, esperar y salir. d) Qué, dónde, código, log y siguiente paso. e) Puede mostrar secretos. |
| P5 | a) `-X`, `ON_ERROR_STOP=1`, `WHENEVER SQLERROR` y `OSERROR`. b) Conexión fallida: puede reintentarse; error en el SQL: revisar. c) Revisar y avisar, distinguiendo mensajes informativos. d) Guardar las fallidas y salir con error. e) Códigos distintos y descritos en la cabecera. |
