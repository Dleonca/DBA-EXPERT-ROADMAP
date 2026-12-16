# Actividad práctica — Semana 23, Día 1: Diccionario Oracle

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S23D1_DICCIONARIO_ORACLE.md`).

## 1. Familias de vistas

Un *script* de inventario escrito por un desarrollador usa `ALL_TABLES` y devuelve 120 tablas; el mismo *script* ejecutado por el DBA devuelve 410. Otro *script* consulta `CDB_OBJECTS` conectado a la PDB `PDB_COMPRAS` y "solo ve una PDB".

Explica la causa de cada diferencia, qué familia de vistas (`USER_`, `ALL_`, `DBA_`, `CDB_`) y desde qué contenedor ejecutarías cada inventario, y qué filtro usarías para excluir los objetos mantenidos por Oracle.

## 2. Pregunta → vista

Para cada pregunta, indica la vista o vistas del diccionario que consultarías:

a) ¿Qué objetos quedaron inválidos y con qué error?
b) ¿Qué índices están inutilizables?
c) ¿Qué restricciones están deshabilitadas o no validadas?
d) ¿Qué parches de SQL se aplicaron y qué componentes no están en estado válido?
e) ¿A qué bases remotas apuntan los enlaces de base de datos existentes?

## 3. Después de aplicar un parche

Tras aplicar un parche trimestral, la aplicación de nóminas falla al llamar a un paquete. Diseña la secuencia de revisión post-parche (qué vistas consultas, qué *script* ejecutas, qué estadísticas mantienes) y explica qué significa el concepto de "objeto inválido" y por qué no tiene equivalente directo en PostgreSQL.

## 4. Diagnóstico de malas prácticas

Clasifica cada situación como **riesgo de seguridad**, **riesgo de rendimiento** o **riesgo de corrupción/soporte**, y propone la alternativa del material:

a) Se concede el rol `DBA` a la cuenta del monitoreo para que pueda leer el diccionario.
b) Un consultor actualiza una fila de `SYS.OBJ$` para "corregir" un nombre.
c) Las consultas del monitoreo a las vistas `V$` tardan minutos y nunca se han recopilado estadísticas de objetos fijos.
d) Una aplicación crea y elimina tablas cada pocos segundos y aparecen esperas de `row cache lock`.
e) El DDL de las tablas se documenta copiándolo a mano en una wiki.
