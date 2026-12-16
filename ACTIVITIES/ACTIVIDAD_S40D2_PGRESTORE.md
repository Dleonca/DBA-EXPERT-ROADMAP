# Actividad práctica — Semana 40, Día 2: pg_restore

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S40D2_PG_RESTORE.md`).

## 1. Preparar el destino

Vas a restaurar un dump en formato custom en un servidor nuevo. Enumera los requisitos previos que comprobarías (roles, tablespaces, extensiones, versión del binario, espacio, parámetros) y qué ocurrirá con los objetos si falta alguno de ellos. Describe también la configuración temporal que aplicarías para acelerar una restauración grande y qué debes restablecer al terminar.

## 2. Errores que pasan desapercibidos

Una restauración termina con `pg_restore: warning: errors ignored on restore: 37` y el equipo declara "restauración completa". Explica:

- Qué hace `pg_restore` por defecto ante un error.
- Qué diferencia hay entre `--exit-on-error`, `--single-transaction` y `--transaction-size`.
- Qué errores podrían ser aceptables al restaurar en otro entorno y cuáles serían graves (por ejemplo, en claves primarias o índices únicos).
- Cómo validarías el resultado.

## 3. Recuperar una tabla borrada

Ayer se ejecutó por error `DROP TABLE facturacion.notas_credito`. Tienes el dump completo de anoche en formato custom. Diseña el procedimiento para recuperar la tabla **con** sus índices, restricciones y permisos, sin afectar al resto de la base de producción. Explica por qué `pg_restore -t` no basta y cómo usarías una lista TOC. Indica por qué restaurarías primero en una base auxiliar.

## 4. Casos y comparación

a) Restaurar solo datos en tablas existentes con claves foráneas: qué problemas aparecen y qué riesgo tiene `--disable-triggers`.
b) Un dump plain: ¿con qué se carga y qué opciones de `pg_restore` se pierden?
c) Restaurar con `--clean` y `-j 8` sobre la base equivocada: qué comprobarías antes y qué limitaciones tiene `-j`.
d) Un dump de 30 minutos tarda 4 horas en restaurarse. ¿Qué implica para el RTO y qué medirías?
e) Compara `pg_restore` con `impdp` de Oracle.
