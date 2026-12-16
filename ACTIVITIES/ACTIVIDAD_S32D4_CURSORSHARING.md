# Actividad práctica — Semana 32, Día 4: Cursor sharing

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S32D4_CURSOR_SHARING.md`).

## 1. Los dos extremos

Explica con un ejemplo propio el problema de compartir poco (literales) y el de compartir demasiado (un plan para valores muy distintos) sobre una tabla `pedidos` donde el 95 % de las filas tiene `estado = 'CERRADO'` y el 0,1 % `estado = 'URGENTE'`. Explica qué papel tienen el *bind peeking* y los histogramas en este caso.

## 2. ACS en acción

Una consulta con variable de enlace sobre `estado` muestra un rendimiento errático: a veces 50 ms, a veces 3 minutos. Describe cómo evoluciona un cursor con compartición adaptativa (sensible, consciente, hijos nuevos), qué columnas de `V$SQL` y qué opción de `DBMS_XPLAN` consultarías, y qué opciones tienes si el valor raro no puede esperar a que ACS se adapte.

## 3. Explosión de hijos

Una sentencia tiene 1.200 hijos. `V$SQL_SHARED_CURSOR` indica diferencias en los enlaces y otras sesiones tienen parámetros de optimizador distintos. Diagnostica las causas (longitudes de cadena, tipos, entornos), sus efectos (esperas de *mutex*, memoria) y las correcciones en la aplicación y en la configuración.

## 4. `CURSOR_SHARING` y comparación

a) Evalúa `CURSOR_SHARING = FORCE` global y permanente frente a su uso en una sesión concreta como paliativo temporal.
b) Tras vaciar la *shared pool*, una consulta crítica empezó a usar un plan malo. Explica por qué y qué mecanismo habría evitado el problema.
c) Compara cómo resuelve PostgreSQL el plan según el valor (`plan_cache_mode`) frente al *bind peeking* y ACS de Oracle.
