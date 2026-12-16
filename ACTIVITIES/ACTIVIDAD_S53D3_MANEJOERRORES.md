# Actividad práctica — Semana 53, Día 3: Manejo de errores

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S53D3_MANEJO_DE_ERRORES.md`).

## 1. Modo estricto y sus trampas

Explica qué hace cada opción de `set -Eeuo pipefail` y por qué, aun así, estos casos no detienen el script o lo detienen indebidamente:

a) `if comprobar_espacio; then ...` donde la función falla internamente.
b) `local salida=$(comando_que_falla)`.
c) `zcat backup.gz | head -n 5` con `pipefail`.
d) Un comando con `|| true` añadido "para que no moleste".

## 2. Clasificar y reaccionar

Para cada error de un script de backup nocturno, clasifícalo (transitorio, permanente, de configuración, de datos) y decide la reacción (reintentar con espera, abortar, continuar con otras tareas y fallar al final):

a) Timeout de red al subir el backup al repositorio externo.
b) La base indicada no existe.
c) Disco de destino lleno.
d) Una de diez bases falla mientras las otras nueve terminan bien.
e) Error de autenticación del rol de backup.

Explica por qué solo se reintentan operaciones idempotentes.

## 3. Limpieza, señales y atomicidad

Diseña la cabecera de un script que genera un dump: `trap EXIT` para limpiar temporales, `trap ERR` para registrar el contexto (línea, comando, código), manejo de `SIGINT`/`SIGTERM` y procesos hijos. Explica cómo harías atómico el resultado (temporal, verificación, renombrado) y por qué `SIGKILL` exige diseñar recursos que se liberen solos.

## 4. Clientes de base de datos y diagnóstico

a) Explica cómo detectarías errores en `psql`, `sqlplus` y RMAN desde un script (opciones y códigos de salida).
b) Enumera fallos silenciosos frecuentes y cómo evitarlos.
c) Explica qué riesgo tiene activar `set -x` para depurar un script que maneja credenciales.
d) Redacta tres mensajes de error útiles según los criterios del material.
