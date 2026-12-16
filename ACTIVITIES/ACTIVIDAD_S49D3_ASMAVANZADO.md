# Actividad práctica — Semana 49, Día 3: ASM avanzado

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S49D3_ASM_AVANZADO.md`).

## 1. Diseño de grupos de discos para RAC

Diseña los grupos de discos de un clúster RAC con dos cabinas de almacenamiento: separación DATA, RECO y grupo para OCR/voting, redundancia de cada grupo, *failure groups* alineados con las cabinas, tamaño homogéneo de discos y atributos principales. Justifica por qué no elegirías `EXTERNAL` en este diseño y qué ocurriría si se perdiera una cabina completa.

## 2. Fallos de discos

Para cada situación, explica el comportamiento de ASM y la acción del DBA:

a) Un disco queda offline 20 minutos por un fallo de una controladora y `disk_repair_time` es de 3,6 horas.
b) El mismo fallo dura 6 horas.
c) Un disco tiene un bloque corrupto en un grupo con redundancia normal.
d) Se pierden discos de más *failure groups* de los que tolera la redundancia.
e) Un disco averiado debe sustituirse definitivamente.

## 3. Espacio y reequilibrado

`USABLE_FILE_MB` es negativo en `+DATA`. Explica qué significa y qué riesgo hay. Después, diseña cómo añadirías capacidad a un grupo en producción: por qué agruparías los cambios en una sola operación, cómo controlarías la potencia del reequilibrado y cómo seguirías su avance.

## 4. Operación y seguridad

a) En un clúster extendido entre dos sitios, explica para qué sirven las lecturas preferentes por *failure group*.
b) Explica qué implican los atributos `compatible.*` y por qué no se pueden reducir.
c) Explica para qué sirven ACFS y ADVM.
d) Describe los privilegios separados de la administración de ASM y qué herramienta usarías para proteger los discos frente a escrituras ajenas.
e) Indica qué vistas y herramientas usarías para la supervisión diaria.
