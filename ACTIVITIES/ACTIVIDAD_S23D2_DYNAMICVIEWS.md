# Actividad práctica — Semana 23, Día 2: Dynamic Views

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S23D2_VISTAS_DINAMICAS.md`).

## 1. Método de tiempo

Los usuarios dicen que "la base va lenta desde las 11:00". Ordena y justifica los pasos que darías con las vistas dinámicas siguiendo el método del material (cuánto trabajo hay, en qué se gasta el tiempo, qué sentencias, qué sesiones), indicando para cada paso qué vista usarías y por qué trabajarías con diferencias entre dos instantes o con métricas ya calculadas.

## 2. Interpretar esperas

Una consulta a `V$SYSTEM_EVENT` desde el arranque (hace 40 días) muestra como primer evento uno de la clase `Idle`, seguido de `db file sequential read` y `log file sync`. Un compañero propone empezar a optimizar el primero de la lista.

Explica qué errores contiene ese razonamiento (clase `Idle`, acumulados desde el arranque, relación con el DB time) y cómo decidirías qué espera merece atención.

## 3. Consultar sin hacer daño

Para cada situación, decide si es correcta y, si no, qué cambiarías:

a) El monitoreo consulta `V$SQL` cada 10 segundos para obtener las sentencias más costosas.
b) En un RAC de tres nodos, se usa `V$SESSION` para contar las sesiones activas del clúster.
c) Se busca en `V$SQL` una sentencia que se ejecutó hace tres semanas.
d) Se consulta `V$ACTIVE_SESSION_HISTORY` en una base sin el paquete de diagnóstico licenciado.
e) Se une `V$SESSION` con `V$SQL` y otras dos vistas y se toman los valores como una foto exacta y simultánea.

## 4. Elegir la vista

Para cada necesidad, indica la vista dinámica adecuada y qué columna o dato mirarías:

a) Saber si el número de procesos se acerca al límite configurado.
b) Estimar cuánto falta a una operación de larga duración.
c) Conocer las sesiones activas medias del último minuto.
d) Ver qué sesión bloquea a otra.
e) Saber si la PGA está bajo presión.

Para cada una, indica qué equivalente tendrías (o no tendrías) en PostgreSQL según la tabla comparativa del material.
