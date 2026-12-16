# Actividad práctica — Semana 51, Día 4: Inmutabilidad

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S51D4_INMUTABILIDAD.md`).

## 1. Modelo de amenazas

Un atacante obtiene credenciales de administrador del dominio y de la consola de la nube. Describe qué podría hacer contra los backups de una organización que solo tiene: snapshots del almacenamiento, una réplica en otro CPD y backups en un contenedor de objetos sin bloqueo. Explica por qué snapshots y réplicas no bastan y qué diferencia hay entre inmutabilidad y aislamiento.

## 2. Diseñar la arquitectura

Diseña una arquitectura de backups resistente a ransomware para una base PostgreSQL crítica y otra Oracle: copia inmutable (mecanismo y modo), copia aislada o fuera de línea para lo más crítico, separación de funciones, política de mínimo privilegio para el agente de backup y protección de WAL/redo, metadatos, autobackups y claves. Justifica cada elemento.

## 3. Modos y retención

a) Compara los modos governance y compliance: quién puede anular la retención, riesgo de error humano y caso de uso.
b) Elige la retención inmutable para un sistema con detección de intrusiones media de 20 días y backups completos semanales; justifica el valor.
c) Explica qué problemas aparecen si la retención de pgBackRest o RMAN no está alineada con el bloqueo.
d) Explica cómo se compatibiliza la retención inmutable con las obligaciones legales de borrado.
e) Indica qué requisito de creación del contenedor tiene el bloqueo de objetos.

## 4. Detección y recuperación limpia

a) Diseña señales de detección temprana de un ataque sobre los backups (por ejemplo, tasa de compresión anómala) y sobre los repositorios.
b) Describe una prueba periódica de que la inmutabilidad funciona realmente.
c) Describe la recuperación en un entorno limpio (*clean room*) y qué verificarías antes de reconectar los sistemas restaurados.
