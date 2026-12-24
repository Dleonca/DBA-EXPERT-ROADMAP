# Examen diario — Semana 54, Día 4: Reportes

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 54, Día 4: *Reportes*), `FUNDAMENTALS/S54D4_REPORTES.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de análisis y comunicación):**
  - Tipos de reporte y audiencia.
  - Repositorio histórico y recolección robusta.
  - Umbrales, tendencias y proyecciones.
  - HTML con Jinja2, Excel, gráficos y correo.
  - Reportes frente a paneles.
  - Licencias de Oracle, seguridad y retención.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - API de administración → Semana 54, Día 5.
  - Prometheus y Grafana → Semana 60; análisis OLAP → Semana 66; seguridad avanzada → Semanas 65 y 72.
  - psycopg y python-oracledb (Semana 54, Días 2 y 3) y planificación de capacidad (Semana 39) se dan por conocidos.

---

## Sección teórica

1. ¿Qué cambia entre un reporte para dirección y uno para el equipo técnico?

2. ¿Por qué se necesita un repositorio histórico si los catálogos ya tienen los datos?

3. ¿Por qué se separan recolección, análisis y presentación?

4. ¿Qué debe ocurrir si una instancia no responde?

5. ¿Qué diferencia hay entre un reporte y un panel?

6. ¿Por qué los umbrales deben estar en la configuración y aparecer en el reporte?

7. ¿Qué protege el escapado automático de Jinja2?

8. ¿Qué problema de licencia puede causar un reporte de rendimiento de Oracle?

9. ¿Por qué se debe mostrar la hora de recogida y no solo la de creación?

---

## Sección práctica

**Ejercicio 1. Proyectar el llenado.** Los criterios son: espacio, ámbar desde el 75 % y rojo por encima del 90 %; días hasta el llenado, ámbar de 30 a 90 y rojo por debajo de 30.

```text
Objeto    Usado GB   Máximo GB   Crecimiento GB/día
ERP       780        1.000       4
CRM       640        800         0,5
FACT      450        500         10
BI        300        500         -1
```

a) Calcula el porcentaje usado y los días restantes de cada objeto.
b) Asigna el color; si hay dos indicadores, vale el peor.
c) ¿Qué objeto es el más urgente? ¿Lo habrías visto solo con el porcentaje?
d) ¿Qué muestras en BI?
e) Da dos situaciones en las que una recta produce una mala previsión.

**Ejercicio 2. Escribir el SQL del repositorio.** La tabla es `metricas(instancia, objeto, fecha, usado_bytes, max_bytes)`, con una fila por día.

a) Escribe la inserción que se puede repetir el mismo día sin duplicar.
b) Escribe el crecimiento diario estimado en los últimos 90 días.
c) Añade un mínimo de 14 observaciones y explica por qué.
d) Escribe el crecimiento respecto a hace siete días.
e) ¿Qué ocurre si el proceso no recogió datos durante un fin de semana?

**Ejercicio 3. Revisar un recolector.**

```python
for i in instancias:
    conn = psycopg.connect(i.dsn)
    for db, tam in conn.execute("SELECT datname, pg_database_size(datname) FROM pg_database"):
        repo.execute("INSERT INTO metricas VALUES (%s, %s, now(), %s, NULL)", (i.nombre, db, tam))
```

a) Encuentra cinco debilidades.
b) Reescribe el bucle para continuar ante un fallo y registrarlo.
c) ¿Qué límites y privilegios usas?
d) ¿Cómo aparece una instancia fallida en el reporte?
e) Indica el origen equivalente del tamaño en Oracle y el cuidado con las unidades.

**Ejercicio 4. Diseñar el reporte diario de copias.**

a) Escribe la función del semáforo: menos de 26 h, de 26 a 48 h, y 48 h o más o sin copia.
b) Ordena las filas para que lo urgente aparezca primero.
c) Escribe el fragmento Jinja2 de la tabla y el aviso de instancias sin datos.
d) Escribe el asunto y tres líneas de resumen para el correo.
e) El archivo adjunto ocupa 60 MB. ¿Qué haces?
f) ¿De dónde salen los datos de copias en cada motor?

**Ejercicio 5. Resolver problemas.**

a) El reporte del lunes está todo en verde, pero faltan tres instancias.
b) El gráfico falla en el servidor porque no hay pantalla.
c) Excel rechaza las fechas con zona horaria.
d) El reporte de rendimiento usa `DBA_HIST_SQLSTAT` y la empresa no tiene Diagnostics Pack.
e) Seguridad encuentra en un correo la lista de administradores y parches pendientes.
f) La directora recibe 40 páginas diarias y no las lee. Propón otra entrega.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Resumen, riesgos y decisiones; detalle para actuar. |
| T2 | Casi siempre muestran el presente y dependen de que la base responda. |
| T3 | Permite reutilizar y regenerar sin volver a consultar. |
| T4 | Continuar con las demás y mostrarla sin datos. |
| T5 | Documento conservable; vista interactiva del momento. |
| T6 | Se cambian sin tocar código y permiten entender el color. |
| T7 | Que un valor rompa el documento o introduzca código. |
| T8 | AWR y ASH exigen Diagnostics Pack. |
| T9 | Los datos pueden ser antiguos aunque el documento sea nuevo. |
| P1 | a) ERP 78 %, 55 días; CRM 80 %, 320; FACT 90 %, 5; BI 60 %, sin llenado. b) Ámbar; ámbar por espacio; rojo por días; verde. c) FACT; no, el 90 % aún sería ámbar. d) Sin previsión: no crece. e) Carga estacional, purga, migración o crecimiento acelerado. |
| P2 | a) `ON CONFLICT (...) DO UPDATE`, con clave única. b) `regr_slope` sobre días. c) `HAVING count(*) >= 14`: evita previsiones con pocos datos. d) Unión por fecha menos 7 días. e) La regresión usa la fecha real; `lag` por fila compararía mal. |
| P3 | a) Sin límite, sin captura, sin cierre, no repetible, sin columnas ni zona controlada. b) `try` por instancia y tabla de errores. c) Tiempo de conexión y sentencia; solo lectura. d) Destacada como sin datos, no en verde. e) `DBA_TABLESPACE_USAGE_METRICS`; está en bloques. |
| P4 | a) `None` o 48 h o más es rojo. b) Orden fijo por gravedad. c) Bucle, clase de color y lista condicional. d) Cantidad en rojo, afectadas y acción. e) Resumen y enlace protegido. f) `pgbackrest info` y `V$RMAN_BACKUP_JOB_DETAILS` o el catálogo. |
| P5 | a) Comparar con el inventario y mostrar ausentes. b) Backend `Agg`. c) Convertir de forma explícita y quitar la zona. d) Retirarlo y usar Statspack o vistas permitidas. e) Restringir la difusión y usar un lugar protegido. f) Una página de excepciones y tendencias, menos frecuente. |
