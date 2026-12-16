# Actividad práctica — Semana 51, Día 1: RPO y RTO

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S51D1_RPO_Y_RTO.md`).

## 1. Objetivos por escenario

El responsable de negocio de un sistema de facturación dice: "queremos RPO 0 y RTO 0". Explica por qué esa petición es ambigua y poco realista, y construye una ficha de objetivos con RPO y RTO **por escenario** (caída del servidor, pérdida del CPD, error lógico, ransomware), relacionándola con el análisis de impacto en el negocio (BIA), el tier del sistema y la curva de coste.

## 2. Del objetivo a la arquitectura

Para cada combinación de objetivos, indica qué mecanismos técnicos determinan el RPO y el RTO en PostgreSQL y en Oracle:

a) RPO 0 y RTO de minutos ante la caída del servidor.
b) RPO de 15 minutos y RTO de 4 horas ante la pérdida del CPD.
c) RPO de 1 hora y RTO de 8 horas ante un error lógico.

## 3. Medir lo real

a) Explica la diferencia entre RPO y RPA, y entre RTO y RTA.
b) Describe cómo medirías el RPA continuamente en PostgreSQL y en Oracle.
c) Estima el RTO de restauración de una base de 8 TB con un throughput de restauración de 500 MB/s y 3 horas de WAL/redo que aplicar a una tasa medida; explica qué factores harían crecer ese valor (tamaño, antigüedad del backup base, parte humana).

## 4. Errores de concepto

Explica por qué cada afirmación es incorrecta o incompleta:

a) "Con replicación síncrona tenemos RPO 0, así que estamos protegidos frente a todo."
b) "El RTO es lo que tarda el comando de restauración."
c) "Cada sistema puede tener sus propios objetivos sin coordinarlos con los demás."
d) "Si nunca lo hemos probado, asumimos que cumplimos el RTO del contrato."
