# Actividad práctica — Semana 70, Día 4: Escalamiento

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S70D4_ESCALAMIENTO.md`).

## 1. Disparadores

Para cada situación, indica si debe escalarse, a quién (nivel de soporte, otro equipo, proveedor, dirección) y según qué disparador (tiempo, severidad, conocimiento, autoridad, alcance):

a) Tras 40 minutos sin avances en un Sev 1, el DBA de guardia no encuentra la causa.
b) La recuperación requiere decidir si se acepta perder 5 minutos de datos.
c) El problema parece un error interno del motor (`ORA-00600`).
d) El incidente afecta también a la red del CPD.
e) Un Sev 3 se resuelve solo y nadie se entera.

## 2. Matriz y políticas

Diseña la matriz de escalamiento del equipo DBA (niveles, tiempos por severidad, contactos y suplentes) y una política de aviso automatizada como código. Explica qué ocurre si los contactos o rotaciones están desactualizados y cómo lo evitarías.

## 3. Escalar a un proveedor

Redacta el contenido inicial de una SR Sev 1 para Oracle Support: datos de identificación (CSI), versión y plataforma, impacto en el negocio, cronología, evidencias recogidas y acciones realizadas. Explica qué exige al cliente una SR Sev 1, cómo gestionarías la SR (enlace único, seguimiento activo) y qué diferencia hay con el soporte de PostgreSQL de la comunidad.

## 4. Escalamiento jerárquico y traspasos

a) Redacta un mensaje de escalamiento a la dirección que pida una decisión concreta con opciones cuantificadas.
b) Diseña el traspaso de turno durante un incidente de 14 horas: qué información debe incluir (incluidos los cambios temporales).
c) Explica cómo se desescala un incidente.
d) Enumera antipatrones de escalamiento y explica cómo promover una cultura en la que escalar sea lo normal.
