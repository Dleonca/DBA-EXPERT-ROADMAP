# Actividad práctica — Semana 26, Día 1: Comparación de motores en producción

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S26D1_COMPARACION_PRODUCCION.md`).

## 1. Modos de fallo

Para cada síntoma, indica en qué motor es característico (PostgreSQL, Oracle o ambos), cuál es su causa típica y qué indicador de monitoreo lo anticiparía:

a) La base deja de aceptar escrituras para protegerse del agotamiento de identificadores de transacción.
b) Una consulta de informe de 6 horas falla con `ORA-01555`.
c) El directorio del registro de transacciones se llena porque un *slot* quedó inactivo.
d) La base se detiene porque el archivado no tiene espacio en la FRA.
e) Tras una actualización del SO, una clave única admite duplicados.
f) Una auditoría de licencias detecta el uso de una opción no contratada.

## 2. Hábitos que no se trasladan

Un equipo de DBA Oracle asume ahora también la administración de PostgreSQL, y viceversa. Para cada hábito, indica el sentido del traslado (de qué motor a cuál), el problema que causaría y la práctica correcta en el motor de destino:

a) "La base se mantiene sola."
b) Crear tablespaces para repartir la E/S.
c) Reconstruir índices cada mes.
d) Consultar cualquier vista de diagnóstico que haya disponible.
e) Editar la configuración directamente en el archivo de parámetros.
f) Matar procesos del motor desde el SO para "desbloquear".

## 3. Misma tarea, dos procedimientos

Elige una de las dos tareas comparadas en el material ("liberar espacio tras purgar el histórico" o "aplicar el parche trimestral") y redacta para cada motor una versión resumida del procedimiento (preparación, ejecución, verificación, prevención o tiempo de parada). Al final, explica por qué un procedimiento genérico común para ambos motores sería un error.

## 4. Operar ambos en una organización

Diseña cómo organizarías la operación de una empresa con 40 bases PostgreSQL y 15 Oracle: qué unificarías (monitoreo, cambios, registro de intervenciones…), qué especializarías, qué indicadores comunes y propios de cada motor incluirías en el panel de producción, y cómo prepararías la guardia para que una persona especializada en un solo motor no responda de forma errónea.
