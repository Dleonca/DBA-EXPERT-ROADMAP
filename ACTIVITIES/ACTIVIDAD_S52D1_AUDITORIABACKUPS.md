# Actividad práctica — Semana 52, Día 1: Auditoría de backups

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S52D1_AUDITORIA_DE_BACKUPS.md`).

## 1. Auditoría, supervisión y pruebas

Clasifica cada actividad como **auditoría**, **supervisión** o **prueba**, y explica qué aporta cada una que las otras no:

a) Alerta cuando un trabajo de backup falla.
b) Restauración trimestral de una base en un entorno aislado.
c) Revisión anual de que todas las bases del inventario cumplen la política de backups.
d) Revisión de quién tiene acceso al repositorio de backups.

## 2. Conciliación del inventario

Dispones de tres listas: el inventario oficial (CMDB) con 120 bases, la lista de lo que realmente existe en los servidores (125) y la lista de lo que conocen las herramientas de backup (pgBackRest y catálogo RMAN, 112). Describe cómo conciliarías las tres, qué tipos de discrepancias esperas encontrar y qué riesgo representa cada tipo. Explica por qué "el trabajo terminó OK" no basta como evidencia.

## 3. Lista de comprobación y muestreo

Diseña una lista de comprobación de auditoría con al menos ocho puntos que cubra las dimensiones del material (cobertura, antigüedad, archivado, retención, cifrado, copias externas e inmutables, pruebas, accesos). Explica cómo harías el muestreo en una organización con 400 bases y por qué el periodo auditado debe cubrir la continuidad y no solo el día de la auditoría.

## 4. Hallazgos e indicadores

a) Redacta un hallazgo completo (criterio, condición, evidencia, riesgo, recomendación y clasificación) a partir de esta situación: "tres bases Oracle de tier 1 no tienen backups de archived logs desde hace 9 días".
b) Define cuatro KPI del programa de backups y cómo los calcularías.
c) Diseña una auditoría continua automatizada de las comprobaciones técnicas.
d) Explica qué condiciones de independencia y de acceso (solo lectura) debe tener el auditor.
