# Examen diario — Semana 66, Día 3: Data Warehouse

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 66, Día 3: *Data Warehouse*), `FUNDAMENTALS/S66D3_DATA_WAREHOUSE.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de arquitectura y carga):**
  - Enfoques y capas.
  - ETL, ELT y captura de cambios.
  - Cargas masivas e incrementales.
  - Intercambio de particiones.
  - Orquestación, calidad e historia.
  - Copias y recuperación.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Data Marts → Semana 66, Día 4; estrella y dimensiones de cambio lento → Día 5.
  - Sistemas distribuidos → Semana 67; datos externos → Semana 69; costes → Semana 71.
  - Replicación lógica (Semana 45), planificación de tareas (Semana 53), Git (Semana 55), OLTP y OLAP (Semana 66, Días 1 y 2) se dan por conocidos.

---

## Sección teórica

1. ¿Para qué sirve un Data Warehouse si ya existe una réplica del OLTP?

2. ¿Qué diferencia hay entre los enfoques de Inmon y Kimball?

3. ¿Qué función tiene cada capa: aterrizaje, integración y presentación?

4. ¿Qué diferencia hay entre ETL y ELT?

5. ¿Por qué una marca de fecha no detecta los borrados?

6. ¿Qué ventaja tiene leer los cambios desde el WAL o el redo?

7. ¿Qué significa que una carga sea idempotente?

8. ¿Por qué se conservan los datos tal como llegaron?

9. ¿Qué riesgo tiene cargar con `NOLOGGING` o en tablas `UNLOGGED`?

---

## Sección práctica

**Ejercicio 1. Elegir la extracción.** Justifica:

a) Tabla de 40 países que cambia una vez al año
b) Pedidos de un OLTP crítico, con borrados y datos cada 5 minutos
c) Tabla con columna `actualizado` fiable, sin borrados y carga diaria
d) Aplicación externa que solo ofrece una API
e) ¿Qué vigilas en PostgreSQL si el lector de cambios se detiene?

**Ejercicio 2. Cargar una partición en PostgreSQL.** `dw.hechos_ventas` está particionada por `fecha`. Hay que cargar el 15 de diciembre de 2026.

a) Escribe la creación de una tabla aparte y la carga del CSV.
b) Escribe la restricción que evita revisar todas las filas al adjuntarla.
c) Escribe la orden que la adjunta.
d) ¿Qué haces con índices y estadísticas, y en qué momento?
e) Se descubre un error en ese día. ¿Cómo lo sustituyes con poco impacto?

**Ejercicio 3. Aplicar cambios.** `staging.pedidos_cambios` llega cada hora.

a) Escribe un `MERGE` de PostgreSQL que inserte pedidos nuevos y actualice solo si el cambio es más reciente.
b) El mismo lote se ejecuta dos veces. Explica el resultado.
c) Un pedido aparece tres veces en el lote. ¿Qué problema hay y cómo preparas el origen?
d) Llega un borrado. ¿Lo eliminas del Data Warehouse? Explica las opciones.
e) Escribe tres pruebas de calidad antes de publicar.

**Ejercicio 4. Planificar la noche.** La carga empieza a las 04:00. Las extracciones A (40 minutos) y B (60) van en paralelo. Después van la transformación (50), los agregados (30) y las pruebas (10). Los datos deben estar listos a las 07:00.

a) ¿A qué hora termina? ¿Qué margen queda?
b) ¿Qué ruta decide la duración?
c) B tarda 100 minutos. ¿Se cumple el plazo?
d) Reducir A a 20 minutos, ¿ayuda? Explica.
e) Fallan los agregados. ¿Qué repites y qué ven los usuarios mientras tanto?

**Ejercicio 5. Diseñar y recuperar.** Hay un ERP en Oracle, una tienda en PostgreSQL y ficheros de proveedores.

a) Dibuja el flujo hasta los informes, con todas las capas.
b) ¿Qué columnas personales excluyes y en qué punto?
c) El cliente 55 del ERP es `C-0055` en la tienda. ¿Dónde lo resuelves?
d) Se perdió una partición cargada con `NOLOGGING`. ¿Qué dos vías de recuperación debían existir?
e) Oracle funciona con Data Guard y `FORCE LOGGING`. ¿Qué cambia en la carga?
f) Los informes de «ventas netas» no coinciden entre dos áreas. ¿Qué falta?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Integra fuentes, guarda historia y prepara datos para análisis. |
| T2 | Núcleo normalizado; modelos dimensionales integrados. |
| T3 | Recibir sin cambios; limpiar y unir; facilitar consultas. |
| T4 | Transformar antes de cargar; dentro del destino. |
| T5 | La fila ya no existe para ser leída. |
| T6 | Captura todo en orden con poco impacto. |
| T7 | Repetirla deja el mismo resultado. |
| T8 | Permiten procesar de nuevo tras un error. |
| T9 | No se recuperan desde el WAL o el redo. |
| P1 | a) Completa. b) Captura desde logs. c) Incremental por fecha. d) Lotes por API. e) WAL retenido por el slot. |
| P2 | a) `CREATE TABLE ... LIKE` y `COPY` o `\copy`. b) `CHECK` del día, límite superior excluido. c) `ATTACH PARTITION ... FROM ... TO`. d) Tras cargar y antes de adjuntar. e) Construir otra, separar la anterior y adjuntar. |
| P3 | a) Clave, condición por fecha, actualizar e insertar. b) No duplica ni retrocede. c) Falla por filas repetidas: quedarse con la última. d) Marcar como borrado, eliminar o anonimizar según necesidad y ley. e) Únicos, no nulos, recuentos o referencias. |
| P4 | a) 06:30; 30 minutos. b) B, transformación, agregados y pruebas. c) No: termina a las 07:10. d) No: B decide. e) Agregados y pasos siguientes; los últimos datos correctos. |
| P5 | a) Fuentes, captura, aterrizaje, integración, presentación e informes. b) Las innecesarias, desde la extracción. c) Integración, con correspondencia de claves. d) Copia tras cargar o repetir desde datos originales. e) Se genera redo pese a `NOLOGGING`: prever tiempo y espacio. f) Una definición común de la métrica. |
