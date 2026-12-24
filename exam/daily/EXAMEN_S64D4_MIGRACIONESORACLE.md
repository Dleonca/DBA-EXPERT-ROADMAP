# Examen diario — Semana 64, Día 4: Migraciones Oracle

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 64, Día 4: *Migraciones Oracle*), `FUNDAMENTALS/S64D4_MIGRACIONES_ORACLE.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de planificación y elección):**
  - Cambios de versión, plataforma y arquitectura.
  - AutoUpgrade.
  - Data Guard, tablespaces transportables y métodos lógicos.
  - `COMPATIBLE` y vuelta atrás.
  - Juego de caracteres y zona horaria.
  - Rendimiento y destinos en la nube.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Data Pump en detalle → Semana 64, Día 5; Oracle a PostgreSQL → Día 6 (no se evalúa).
  - Gestión de cambios → Semana 71.
  - Multitenant, RMAN (Semanas 42 y 43), Data Guard y Broker (Semanas 47 y 48), planes SQL y OCI (Semana 62) se dan por conocidos.

---

## Sección teórica

1. ¿Qué es la *endianness* y por qué limita los métodos?

2. ¿Qué diferencia hay entre migración física y lógica en Oracle?

3. ¿Qué añade AutoUpgrade a los scripts manuales?

4. ¿Por qué no se cambia `COMPATIBLE` el mismo día?

5. ¿Por qué la duración de una actualización no depende sobre todo del tamaño?

6. ¿Qué ventaja da Data Guard para cambiar de servidor?

7. ¿Cómo reducen la parada los incrementales con tablespaces transportables?

8. ¿Por qué un texto puede ocupar más al pasar a AL32UTF8?

9. ¿Por qué Autonomous Database exige un método lógico?

---

## Sección práctica

**Ejercicio 1. Elegir el método.** Justifica cada elección:

a) 12.2 a 19c en el mismo servidor, con conversión a PDB
b) 19c de un servidor Linux a otro, con 10 minutos de parada
c) 15 TB de AIX a Linux, con 3 horas de parada
d) 60 GB hacia Autonomous Database, con un fin de semana
e) Parada casi nula entre plataformas distintas, con presupuesto
f) Cambio a AL32UTF8 de una base con textos antiguos

**Ejercicio 2. Preparar AutoUpgrade.**

a) Escribe una configuración que pase `FACT` de 12.2 a la PDB `FACTPDB`.
b) Escribe las órdenes de análisis y despliegue.
c) El análisis muestra componentes no válidos y poco espacio en `SYSTEM`. ¿Continúas?
d) ¿Qué protección crea la herramienta y cuándo deja de servirte?
e) ¿Qué copias y pruebas haces de todas formas?

**Ejercicio 3. Calcular y planificar.** Hay 8 TB (8.000.000 MB) y una red de 1 Gb/s, equivalente a 125 MB/s como máximo.

a) Calcula el tiempo mínimo de una copia completa.
b) ¿Esa copia tiene que ser parada con Data Guard? Explica.
c) Durante la copia se generan 20 MB/s de redo. ¿Qué ancho de banda queda para los datos?
d) Escribe los pasos del corte con el Broker.
e) ¿Cómo vuelves al servidor antiguo una hora después?

**Ejercicio 4. Resolver situaciones.**

a) Dos semanas después de actualizar y subir `COMPATIBLE`, se pide volver a 12.2. Responde.
b) Tras la actualización, cinco consultas críticas empeoran. ¿Qué habrías preparado y qué haces ahora?
c) Una columna `VARCHAR2(50 BYTE)` contiene 50 caracteres con muchas tildes. ¿Qué ocurre al convertir?
d) El destino tiene una versión de zona horaria anterior. ¿Qué riesgo hay?
e) El origen usa Partitioning y el destino es Standard Edition 2. ¿Qué detectas y cuándo?

**Ejercicio 5. Mover entre plataformas.** Usas XTTS con incrementales desde AIX a Linux.

a) Describe las tres fases y marca dónde empieza la parada.
b) ¿Qué se copia como archivo y qué como metadatos?
c) Escribe la orden que deja en solo lectura el tablespace `datos_fact`.
d) ¿Qué ocurre si una tabla necesaria está en un tablespace que no se mueve?
e) Define cinco comprobaciones antes de abrir el destino.
f) ¿Qué estadísticas recopilas después?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Orden de los bytes: los archivos pueden necesitar conversión. |
| T2 | Mueve bloques; extrae y vuelve a crear objetos y filas. |
| T3 | Comprobaciones, correcciones, reanudación y vuelta atrás. |
| T4 | Impide volver con *flashback* o *downgrade*. |
| T5 | Actualiza sobre todo el diccionario y los componentes. |
| T6 | Sincroniza sin parar y corta con *switchover*. |
| T7 | Solo queda el último cambio y los metadatos. |
| T8 | Una letra puede necesitar varios bytes. |
| T9 | No permite acceso a archivos ni al sistema. |
| P1 | a) AutoUpgrade. b) Data Guard y *switchover*. c) XTTS con incrementales. d) Data Pump. e) GoldenGate. f) DMU o migración lógica con análisis. |
| P2 | a) Homes, SID, CDB, PDB y restauración. b) Modos `analyze` y `deploy`. c) No: corregir y repetir. d) Restore point garantizado; no sirve tras subir `COMPATIBLE` ni si se elimina. e) Copia verificada, ensayo y prueba de aplicación. |
| P3 | a) 64.000 segundos: unas 17,8 horas. b) No: la standby se crea y se iguala con la base abierta. c) Unos 105 MB/s en teoría. d) Comprobar configuración y retraso, cerrar aplicaciones, `SWITCHOVER`, validar y redirigir. e) Otro *switchover*, si la antigua sigue sincronizada. |
| P4 | a) No es posible con vuelta directa: restaurar o migrar, con pérdida o traslado de cambios. b) *Baselines* y pruebas; cargar planes y corregir causa. c) Puede superar 50 bytes: ampliar o usar caracteres. d) Error o datos de hora no válidos: igualar o actualizar. e) Uso de opciones en la evaluación, antes de elegir. |
| P5 | a) Copia inicial, incrementales y solo lectura; la parada empieza en la tercera. b) Archivos de datos; definiciones y objetos. c) `ALTER TABLESPACE datos_fact READ ONLY`. d) El conjunto no es autónomo: incluir todas las dependencias. e) Objetos, recuentos, no válidos, permisos, archivos y aplicación. f) Diccionario, objetos fijos y las que falten de la aplicación. |
