# Actividad práctica — Semana 22, Día 1: Catálogos PostgreSQL

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S22D1_CATALOGOS_POSTGRESQL.md`).

## 1. ¿Dónde lo buscarías?

Para cada pregunta de un auditor, indica qué catálogo(s) `pg_*`, vista del sistema o función de información usarías, y justifica en una línea por qué no recurrirías a `information_schema` (o por qué sí):

a) ¿Qué tablas del esquema `facturacion` no tienen clave primaria?
b) ¿Qué funciones se ejecutan con los privilegios de su propietario y no tienen `search_path` fijado?
c) ¿Qué índices quedaron inválidos tras una creación concurrente interrumpida?
d) ¿Qué extensiones instaladas tienen una versión más reciente disponible?
e) Una herramienta de terceros que debe funcionar igual en PostgreSQL y en otro motor necesita listar columnas y tipos.

## 2. Compartido o por base

Un DBA conectado a la base `logistica` intenta averiguar: los roles existentes, las bases de datos del clúster, las tablas de la base `ventas` y los tablespaces. Clasifica cada consulta según el catálogo implicado sea **compartido** o **por base**, y explica cuál de ellas no podrá resolver desde su conexión actual y por qué.

## 3. Antes del `DROP`

El equipo de desarrollo pide eliminar la tabla `clientes_legacy` y cambiar el tipo de una columna de `pedidos`. Describe, sin escribir la consulta completa:

- Qué información consultarías en los catálogos antes de aprobar el cambio y en qué catálogo está.
- Qué riesgo tiene unir objetos por nombre en lugar de usar `regclass`/OID en esa revisión.
- Qué ocurrirá con los objetos dependientes si se usa `DROP ... CASCADE` y por qué lo evitarías.

## 4. Diagnóstico: el catálogo que crece

Una aplicación de informes crea decenas de tablas temporales en cada sesión. Con el tiempo, el DDL y la planificación de consultas se vuelven más lentos, y `pg_attribute` ocupa varios GB. Además, un desarrollador guardó una clave de API dentro del código de una función "porque nadie más puede verla".

Diagnostica ambos problemas a partir del material: qué está ocurriendo, por qué, y qué propondrías al equipo en cada caso.
