# Actividad práctica — Semana 55, Día 4: Gestión de scripts SQL

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S55D4_GESTION_DE_SCRIPTS_SQL.md`).

## 1. Tipos y enfoques

Clasifica cada script según los tipos del material (migración versionada, repetible, operativo, etc.) y decide cómo se gestiona:

a) Crear una tabla nueva para la aplicación.
b) Redefinir una vista o un procedimiento almacenado en cada despliegue.
c) Corregir el estado de 120 pedidos mal registrados por un error de la aplicación.
d) Conceder privilegios al rol de la aplicación sobre una tabla nueva.

Compara los enfoques de migración basados en versiones y basados en estado, y las herramientas principales del material.

## 2. Diseñar para producción

Reescribe en palabras una migración segura para PostgreSQL que debe añadir una columna obligatoria, un índice y una clave foránea a una tabla grande y muy concurrida: uso de `lock_timeout`, creación del índice en línea (y su separación en una migración no transaccional), clave foránea `NOT VALID` y validación posterior, relleno por lotes y vigilancia del WAL y del retraso de réplicas. Explica qué cambia en Oracle (DDL con commit implícito, `ddl_lock_timeout`, migraciones reejecutables).

## 3. Expand/contract

Se quiere renombrar la columna `telefono` a `telefono_movil` sin parada de la aplicación. Describe las fases del patrón expand/contract, qué versiones de aplicación conviven en cada fase y en qué momento se elimina la columna antigua.

## 4. Gobierno

a) Explica por qué una migración ya aplicada no debe modificarse y cómo se corrige un error en ella.
b) Diseña la separación de usuarios (migración frente a aplicación) y la gestión de privilegios en las migraciones.
c) Explica qué es una desviación (*drift*), cómo la detectarías en PostgreSQL y cómo la regularizarías.
d) Diseña el procedimiento controlado para un script operativo de corrección de datos (revisión, verificación previa, transacción, registro).
