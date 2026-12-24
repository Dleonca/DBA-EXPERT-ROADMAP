# Examen diario — Semana 53, Día 1: Bash avanzado

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 53, Día 1: *Bash avanzado*), `FUNDAMENTALS/S53D1_BASH_AVANZADO.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database, a través de sus clientes de línea de comandos.
- **Temas incluidos (nivel de comprensión y uso seguro):**
  - Orden de las expansiones y comillas.
  - Expansión de parámetros, pruebas y aritmética.
  - Arrays, redirecciones, subshells y códigos de salida.
  - Estructura de un script y validación de entradas.
  - `psql` y `sqlplus` desde scripts, credenciales y entorno.
  - Paralelismo limitado y límites de Bash.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Funciones → Semana 53, Día 2; `trap`, reintentos y modo estricto en detalle → Día 3; registro → Día 4; cron y timers → Día 5.
  - Python → Semana 54; integración continua → Semana 55; Ansible → Semana 56.
  - Linux básico, SQL, `pgbackrest` y Patroni se dan por conocidos.

---

## Sección teórica

1. ¿Qué dos procesos sufre una variable sin comillas y qué riesgo crean?

2. Diferencia comillas simples, comillas dobles y ausencia de comillas.

3. ¿Cuándo usarías `${var:-x}` y cuándo `${var:?mensaje}`?

4. ¿Por qué se pierde una variable modificada dentro de `comando | while read`?

5. ¿Qué ventaja tiene un array para construir los argumentos de un comando?

6. ¿Por qué conviene usar `-X` y `ON_ERROR_STOP=1` con `psql`?

7. ¿Por qué no debe aparecer una contraseña como argumento de un comando? Da la alternativa en cada motor.

8. ¿Por qué un script de Oracle puede funcionar en tu sesión y fallar desde un planificador?

9. ¿En qué casos dejarías Bash y usarías otra herramienta?

---

## Sección práctica

**Ejercicio 1. Predecir resultados.** Tienes `ruta="/backups/pg/erp_2026-12-15.dump"` y `base="${ruta##*/}"`. Indica el resultado:

a) `$base`
b) `${ruta%/*}`
c) `${ruta##*.}`
d) `${base%%_*}`
e) `${#base}`
f) Con `f=(uno "dos tres")`, ¿cuántos argumentos producen `"${f[@]}"` y `${f[@]}`?

**Ejercicio 2. Corregir errores.** Explica el riesgo y escribe la versión segura:

a) `rm -rf $DIR/*`
b) `for f in $(ls *.dump); do gzip $f; done`
c) `cd /backups/viejos; rm -f *.dump`
d) `psql -c "SELECT * FROM clientes WHERE nombre = '$1'"`
e) `sqlplus system/Clave123@ORCL @informe.sql`

**Ejercicio 3. Encontrar el fallo.**

```bash
total=0
psql -XAtc "SELECT datname FROM pg_database WHERE datallowconn" | while read db; do
  total=$((total + 1))
done
echo "Bases revisadas: $total"
```

a) ¿Qué imprime? Explica por qué.
b) Corrígelo con sustitución de procesos.
c) Corrígelo con `mapfile`, sin bucle para contar.
d) ¿Qué dos opciones faltan en `read` y qué evitan?
e) ¿Qué ocurre si falla `psql`? ¿Se nota en la primera versión?

**Ejercicio 4. Escribir consultas desde Bash.**

a) PostgreSQL: muestra las bases mayores que un umbral en GB. Pasa el umbral como variable de `psql` y separa las columnas con tabuladores.
b) Lee el resultado en un array y muéstralo alineado con `printf`.
c) Oracle: escribe el bloque que muestra los tablespaces por encima del 85 %, con salida limpia y código de error si falla el SQL.
d) Escribe la comprobación de que el umbral es un entero positivo.
e) ¿Por qué se escribe `<<'SQL'` con comillas? ¿Qué pasaría con `v$database` si no las tuviera?

**Ejercicio 5. Diseñar un script.** Debe comprobar si responden 30 servidores PostgreSQL, sin superar 5 conexiones simultáneas.

a) Escribe la cabecera y la configuración con valores por defecto.
b) Elige la estructura para guardar nombre, servidor y puerto.
c) Escribe la comprobación en paralelo limitada.
d) ¿Cómo devuelves un código de salida útil para la supervisión?
e) Un compañero propone analizar la tabla de texto de `patronictl list` con `cut`. ¿Qué recomiendas?
f) ¿Qué herramienta detecta errores habituales antes de ejecutar?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Separación en palabras y expansión de patrones; actúa sobre otros archivos o argumentos. |
| T2 | Literal; expande variables sin separar; expande, separa y busca archivos. |
| T3 | Valor opcional con alternativa; valor obligatorio que detiene el script. |
| T4 | El bucle se ejecuta en un subshell. |
| T5 | Conserva cada argumento, incluso con espacios. |
| T6 | Evita la configuración personal y detiene al primer error SQL. |
| T7 | Se ve en la lista de procesos; `.pgpass` y wallet o autenticación local. |
| T8 | Faltan `ORACLE_HOME`, `ORACLE_SID` o `PATH`. |
| T9 | Lógica compleja, muchos datos estructurados o configuración de muchos servidores. |
| P1 | a) `erp_2026-12-15.dump`. b) `/backups/pg`. c) `dump`. d) `erp`. e) 19. f) 2 y 3. |
| P2 | a) `"${DIR:?}"/*`, con `--`. b) Patrón directo, comillas y `nullglob`. c) Detenerse si falla `cd`. d) Inyección: variable de `psql` con `:'nombre'`, leída por la entrada estándar. e) Clave visible: wallet o autenticación local. |
| P3 | a) 0, por el subshell. b) `done < <(psql ...)`. c) `mapfile -t` y `${#array[@]}`. d) `IFS=` y `-r`: espacios y barras invertidas. e) Muestra el error, pero el script sigue e imprime 0. |
| P4 | a) `-X -A -t -F $'\t' -v umbral=...` y `:'umbral'::bigint`. b) `mapfile`, `IFS=$'\t' read -r` y `printf`. c) `WHENEVER SQLERROR` y `OSERROR`, `SET` y `DBA_TABLESPACE_USAGE_METRICS`. d) Expresión como `^[1-9][0-9]*$`. e) Evita expansiones: Bash sustituiría `$database` por su valor, normalmente vacío. |
| P5 | a) Shebang, uso, modo estricto y `: "${VAR:=valor}"`. b) Arrays asociativos o un archivo leído por líneas. c) `xargs -P 5` o `wait -n`, con el nombre como argumento. d) Distinto de 0 si alguno falla, tras revisar todos. e) JSON y `jq`. f) ShellCheck. |
