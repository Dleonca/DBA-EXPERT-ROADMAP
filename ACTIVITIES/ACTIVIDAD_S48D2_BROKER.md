# Actividad práctica — Semana 48, Día 2: Broker

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S48D2_BROKER.md`).

## 1. El Broker como fuente de verdad

Un DBA cambia `LOG_ARCHIVE_DEST_2` con `ALTER SYSTEM` en una configuración gestionada por el Broker para "arreglar rápido" un problema de transporte. Explica qué consecuencias tiene, cómo detectarías la inconsistencia y cómo debió hacerse el cambio. Explica también qué componentes forman el Broker y qué parámetros necesita.

## 2. Crear y validar

Redacta el procedimiento para habilitar el Broker y crear una configuración con una primaria y dos standbys: parámetros, ubicación de los archivos de configuración (incluido el caso RAC), conectividad para reiniciar instancias detenidas, credenciales (`SYSDG` y wallet) y comprobación del estado. Indica qué revisa `VALIDATE DATABASE` y cuándo lo ejecutarías.

## 3. Transiciones con DGMGRL

a) Describe un switchover con el Broker y qué hace este de forma automática respecto al procedimiento con SQL*Plus.
b) Compara un failover completo con `FAILOVER ... IMMEDIATE`: pérdida de datos y efecto sobre otras standbys.
c) Tras el failover, explica cómo se hace el reinstate de la antigua primaria y qué requisito tiene.

## 4. Supervisión y diagnóstico

a) Diseña la supervisión basada en el estado del Broker: qué estados de configuración y de base generarían alerta y qué umbrales de retraso configurarías.
b) Un switchover falla y el mensaje no es claro. Indica qué registro del Broker revisarías.
c) Explica cómo documentarías o respaldarías la configuración del Broker para poder recrearla.
d) Explica qué relación tiene el Broker con Fast-Start Failover y con Enterprise Manager.
