# Actividad práctica — Semana 40, Día 3: Backups selectivos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S40D3_BACKUPS_SELECTIVOS.md`).

## 1. ¿Legítimo o peligroso?

Clasifica cada diseño como **caso de uso legítimo** o **riesgo**, y justifica según el material:

a) Dump completo excluyendo los datos de las tablas de logs y colas, conservando su estructura.
b) Backup "solo de las tablas importantes" como única protección de la base.
c) Dump cada hora de las tablas de configuración, además del backup completo diario.
d) Dump de la partición de 2019 antes de desconectarla y eliminarla, sin probar su restauración.
e) Backup físico "solo de la base `ventas`" del clúster.
f) Copia de producción a desarrollo excluyendo los datos de la tabla de clientes.

## 2. Dependencias y consistencia

Se respaldan con tres ejecuciones distintas de `pg_dump -t` las tablas `pedidos`, `lineas_pedido` y `clientes`. Al restaurarlas en otro entorno, faltan un tipo enumerado, una función usada en un valor por defecto y, además, hay líneas de pedido cuyo pedido no existe. Explica las dos causas (dependencias no arrastradas e inconsistencia temporal) y cómo las resolverías (incluido el uso de un snapshot exportado y `--snapshot`).

## 3. Control de riesgos

Diseña los controles para que un backup selectivo basado en patrones no deje fuera objetos nuevos ni seleccione algo distinto de lo esperado: uso de `--strict-names`, revisión del contenido con `pg_restore -l`, reglas versionadas en un archivo `--filter` (17+), tratamiento de mayúsculas, comillas y comodines en la shell, y prueba de restauración.

## 4. Particiones, privacidad y RPO/RTO

a) Explica cómo respaldarías una tabla particionada con todas sus particiones y por qué la tabla raíz por sí sola no contiene datos.
b) Diseña el refresco de un entorno de pruebas cumpliendo la normativa de protección de datos, con las técnicas del material.
c) Explica cómo un backup selectivo puede mejorar el RPO de ciertas tablas y el RTO de la base, y qué condición debe cumplirse para los datos excluidos.
d) Compara las opciones de exportación selectiva de Oracle con las de PostgreSQL.
