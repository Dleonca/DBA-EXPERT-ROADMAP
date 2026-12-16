# Actividad práctica — Semana 71, Día 5: Documentación

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S71D5_DOCUMENTACION.md`).

## 1. Tipos y catálogo

Explica los cuatro tipos de documentación del marco Diátaxis y clasifica cada documento: guía de alta de una nueva base de datos, explicación de la arquitectura de alta disponibilidad, runbook de failover, referencia de parámetros estándar, tutorial para nuevos DBA, ADR sobre la elección de Patroni. Después, diseña el catálogo de documentos de la plataforma con su audiencia, lugar canónico y propietario.

## 2. Documentar decisiones y servicios

a) Redacta (en estructura) un ADR sobre la decisión de usar CloudNativePG en lugar de un servicio gestionado: contexto, decisión, alternativas, consecuencias y estado.
b) Diseña una ficha de servicio para la base de datos del ERP con los campos esenciales y los enlaces a runbooks, paneles y alertas.
c) Explica por qué un documento incorrecto es más peligroso que la ausencia de documento.

## 3. Generada frente a escrita

Decide qué documentación generarías automáticamente y cuál escribirías a mano, y justifica: inventario de bases y versiones, diagrama de topología, diccionario de datos, procedimiento de restauración, explicación de por qué se eligió una arquitectura. Diseña cómo documentarías el significado y la clasificación de los datos con comentarios en el catálogo en PostgreSQL y en Oracle (incluidas las anotaciones de 23ai) y cómo extraerías el diccionario.

## 4. Mantener viva la documentación

a) Diseña la documentación como código: revisión, historial, publicación y comprobaciones automáticas.
b) Define cómo se mantiene viva: definición de terminado, revisiones periódicas, corrección tras incidentes y retirada de lo obsoleto.
c) Explica cómo garantizarías el acceso a los runbooks aunque falle la plataforma que documentan, y cómo protegerías la información sensible.
d) Define indicadores de la documentación y enumera errores frecuentes del material.
