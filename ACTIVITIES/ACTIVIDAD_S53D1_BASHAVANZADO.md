# Actividad práctica — Semana 53, Día 1: Bash avanzado

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S53D1_BASH_AVANZADO.md`).

## 1. Detectar errores clásicos

Revisa este fragmento de script (descrito línea a línea) y explica qué puede fallar en cada línea y cómo lo corregirías:

1. `DIR=/backups/$1` y luego `rm -rf $DIR/*`
2. `for f in $(ls /backups/*.dump); do ...`
3. `cat bases.txt | while read db; do TOTAL=$((TOTAL+1)); done; echo $TOTAL`
4. `psql -c "SELECT ... WHERE datname = '$DB'"` con `DB` recibido como argumento.
5. `PGPASSWORD=Secreta123 psql -h prod ...`

## 2. Cliente de base de datos en modo script

Diseña cómo invocarías `psql` y `sqlplus` desde un script para que: no lean archivos de configuración personales, fallen ante el primer error SQL, devuelvan un código de salida significativo y produzcan una salida estructurada fácil de procesar. Explica por qué preferirías tabuladores o JSON en lugar de analizar tablas de texto.

## 3. Estructuras de Bash

a) Explica qué ocurre en Bash al procesar una línea (orden de expansiones) y por qué las comillas son la principal fuente de errores.
b) Diseña un inventario de bases y puertos con un array asociativo e indica qué versión de Bash requiere.
c) Explica cómo validarías un nombre de base recibido como argumento antes de usarlo.
d) Diseña una ejecución en paralelo limitada a cuatro tareas simultáneas.

## 4. Elegir la herramienta

Para cada tarea, decide si la harías en Bash, en Python o con Ansible, y justifica según el material:

a) Comprobar cada 5 minutos que el servicio de PostgreSQL responde.
b) Generar un informe con datos de 80 bases y gráficos.
c) Configurar los parámetros del SO en 40 servidores de forma idempotente.
d) Envolver una llamada a RMAN con control de errores y registro.

Explica también por qué pasarías ShellCheck a todos los scripts.
