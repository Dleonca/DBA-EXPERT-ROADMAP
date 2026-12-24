# Examen diario — Semana 53, Día 2: Funciones

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 53, Día 2: *Funciones*), `FUNDAMENTALS/S53D2_FUNCIONES.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database, a través de sus clientes de línea de comandos.
- **Temas incluidos (nivel de diseño y reutilización):**
  - Argumentos, ámbito y variables locales.
  - Formas de devolver resultados.
  - Separación entre datos y mensajes.
  - Bibliotecas comunes y su diseño.
  - `getopts` y modo simulación.
  - Funciones para PostgreSQL y Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - `trap`, reintentos y efectos de `set -e` → Semana 53, Día 3; registro completo → Día 4; bloqueos y programación → Día 5.
  - Python → Semana 54; control de versiones → Semana 55; contenedores para pruebas → Semana 57.
  - Bash avanzado (Semana 53, Día 1) se da por conocido.

---

## Sección teórica

1. ¿Qué ocurre si una función asigna una variable sin `local`?

2. ¿Qué mecanismo usarías para devolver éxito o fallo, un texto y un array?

3. ¿Por qué los mensajes deben ir a la salida de error?

4. ¿Qué diferencia hay entre `return` y `exit` dentro de una función?

5. ¿Qué ocurre con un `exit` dentro de `$(funcion)`?

6. ¿Qué diferencia hay entre `"$@"` y `"$*"`?

7. ¿Qué significa que Bash tenga ámbito dinámico y por qué puede confundir?

8. ¿Por qué una biblioteca no debe ejecutar acciones al cargarse?

9. ¿Por qué `run` debe recibir los argumentos separados y no una cadena para `eval`?

---

## Sección práctica

**Ejercicio 1. Predecir el resultado.**

```bash
n=1; rol="desconocido"
cambiar() { n=5; local rol="primario"; mostrar; }
mostrar() { echo "$rol"; }
cambiar
echo "$n $rol"
valor=$(n=9; echo "$n")
echo "$n $valor"
```

a) ¿Qué imprime cada línea?
b) ¿Qué variable se modificó sin querer?
c) ¿Por qué `mostrar` ve ese valor de `rol`?
d) Corrige las dos funciones para que no dependan de variables externas.

**Ejercicio 2. Encontrar errores.**

```bash
tamano_bd() {
  db=$1
  echo "Consultando $db..."
  psql -Atc "SELECT pg_database_size('$db')"
}
bytes=$(tamano_bd erp)
(( bytes > 1000000000 )) && echo "Grande"
```

a) ¿Por qué falla la comparación?
b) Encuentra otros tres defectos.
c) Reescribe la función.
d) Escribe el comentario de cabecera: argumentos, salida, código y ejemplo.
e) Escribe una llamada que distinga el fallo de la consulta de un tamaño pequeño.

**Ejercicio 3. Escribir la comprobación de rol.**

a) Escribe `pg_is_primary`, que devuelva 0 si es primario, 1 si es réplica y 2 si hay error.
b) ¿Por qué no basta con devolver 0 o 1?
c) Escribe `ora_role` y su uso para terminar sin error si la base no es primaria.
d) ¿Por qué se escapa el `$` de `v$database` si el *here-document* no lleva comillas?
e) ¿Qué riesgo tiene pasar a `ora_query` un texto escrito por el usuario?

**Ejercicio 4. Analizar argumentos y simular.** El script `purga.sh` acepta `-d días`, `-n` (simulación) y `-h`.

a) Escribe `parse_args` con `getopts`.
b) Incluye los casos de opción desconocida y valor ausente.
c) Valida que los días sean un entero entre 7 y 365.
d) Escribe `run` y úsala para borrar un archivo.
e) Un compañero escribe `run "rm -f $archivo"`. ¿Qué ocurre y cómo se corrige?

**Ejercicio 5. Diseñar una biblioteca.** Cinco scripts repiten las mismas llamadas a `psql`, `sqlplus` y los mensajes de error.

a) Propón ocho funciones con nombres por módulo.
b) Escribe la protección contra doble carga y explica su uso.
c) ¿Qué opciones encapsulas en las funciones de `psql` y `sqlplus`?
d) Una función se llama 20.000 veces con `$(...)` y es lenta. ¿Por qué y qué alternativa usas?
e) ¿Cómo probarías una función sin tocar producción?
f) Cambias el significado de un código de retorno. ¿Qué debes hacer antes de publicarlo?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Cambia la variable global con ese nombre. |
| T2 | Código de retorno; salida estándar; referencia por nombre. |
| T3 | `$(...)` captura la salida estándar y mezclaría mensajes con datos. |
| T4 | Vuelve a quien llama; termina el shell actual. |
| T5 | Solo termina el subshell. |
| T6 | Conserva los argumentos separados; los une en una cadena. |
| T7 | Una función ve las variables locales de quien la llama: dependencia oculta. |
| T8 | Cargarla debería ser seguro y predecible. |
| T9 | Evita problemas de comillas e inyección. |
| P1 | a) `primario`; `5 desconocido`; `5 9`. b) `n`. c) Por el ámbito dinámico. d) `local` y rol como argumento. |
| P2 | a) `bytes` incluye el mensaje. b) Sin `local`, SQL concatenado y sin `-X` ni `ON_ERROR_STOP`. c) Mensaje a stderr y variable de `psql` por entrada estándar. d) Los cuatro elementos. e) Comprobar el código de la asignación antes de comparar. |
| P3 | a) Tres resultados separados con `pg_is_in_recovery()`. b) Un error se confundiría con una réplica. c) Consultar `database_role`, limpiar espacios y `exit 0`. d) Bash intentaría expandirlo. e) Inyección con privilegios de `SYSDBA`: solo SQL constante o validado. |
| P4 | a) `local OPTIND` y `case`. b) `:` inicial y ramas `:` y `\?`. c) Expresión regular y rango. d) Registrar con `%q` o ejecutar `"$@"`; `rm -f --`. e) Busca un comando con todo ese nombre: pasar palabras separadas. |
| P5 | a) Registro, requisitos, consultas, roles, bloqueo, aviso y simulación. b) Variable centinela y `return`. c) Errores, formato, identificación y tiempo máximo. d) Crea un proceso cada vez: referencia por nombre. e) Bats o shUnit2 con datos controlados o instancia de prueba. f) Revisar los scripts que la usan, documentar y versionar. |
