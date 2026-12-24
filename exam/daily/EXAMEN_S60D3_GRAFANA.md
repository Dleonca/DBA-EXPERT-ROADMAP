# Examen diario — Semana 60, Día 3: Grafana

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 60, Día 3: *Grafana*), `FUNDAMENTALS/S60D3_GRAFANA.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño de paneles):**
  - Fuentes, paneles y visualizaciones.
  - Variables y navegación por niveles.
  - Unidades, umbrales y anotaciones.
  - Rendimiento de los paneles.
  - Paneles como código.
  - Repositorio DBA y seguridad.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Alertmanager → Semana 60, Día 4; logs y LogQL → Día 5.
  - Terraform → Semana 63; SLO y capacidad en la gestión → Semana 71.
  - Prometheus y exporters (Semana 60, Días 1 y 2), Git (Semana 55), repositorio DBA e informes (Semana 54) se dan por conocidos.

---

## Sección teórica

1. ¿Qué pregunta debe responder un panel de visión general y cuál uno de detalle?

2. ¿Para qué sirven las variables encadenadas?

3. ¿Por qué se recomienda `$__rate_interval`?

4. ¿Cuándo usas un valor único, una serie temporal, una tabla y un *state timeline*?

5. ¿Por qué el promedio de latencia puede engañar?

6. ¿Qué aportan las anotaciones?

7. ¿Por qué guardar los paneles en Git?

8. ¿Por qué no conviene consultar las bases de producción directamente desde Grafana?

9. ¿Qué puede hacer quien tiene permiso para editar paneles?

---

## Sección práctica

**Ejercicio 1. Elegir la visualización.** Indica el tipo de panel y la unidad:

a) Horas desde la última copia
b) Transacciones por segundo de tres instancias
c) Rol de cada nodo durante el día
d) Lista de 60 bases con versión y tamaño
e) Distribución de la latencia
f) Espacio libre de ocho servidores, comparado

**Ejercicio 2. Diseñar un panel de clúster.**

a) Define ocho paneles y la pregunta que responde cada uno.
b) Ordénalos y justifica los tres primeros.
c) Escribe las variables de entorno, clúster e instancia.
d) Escribe las consultas de transacciones por segundo y de instancias activas, con variables.
e) Define los umbrales de copia para una política diaria y justifícalos.

**Ejercicio 3. Mejorar un panel existente.** Tiene 64 gráficos, 200 líneas en uno de ellos, colores distintos para el mismo estado, 30 días de rango y tarda 40 segundos.

a) Encuentra cinco problemas.
b) Propón cinco mejoras.
c) ¿Qué trasladas a reglas de registro?
d) Una gráfica muestra 350 conexiones. ¿Qué falta para saber si es un problema?
e) Los picos desaparecen al ampliar el rango a 30 días. ¿Por qué?

**Ejercicio 4. Desplegar como código.**

a) Escribe la fuente de datos Prometheus aprovisionada, con intervalo de 30 segundos.
b) Escribe la del repositorio DBA, sin contraseña en el archivo.
c) Alguien corrige un panel en la interfaz y el cambio desaparece al día siguiente. Explica.
d) Importas un panel de la comunidad y varios gráficos salen vacíos. Da tres causas.
e) Grafana tendrá dos copias. ¿Qué base interna usas y qué respaldas?

**Ejercicio 5. Investigar e informar.**

a) La latencia sube a las 11:05. ¿Qué superpones en el gráfico para acotar la causa?
b) Escribe una consulta SQL que muestre las bases sin prueba de restauración correcta en 90 días.
c) Un panel usa `'$entorno'` dentro de una consulta SQL. ¿Qué riesgo hay y cómo lo reduces?
d) El equipo del ERP solo debe ver su clúster. ¿Basta con ocultar carpetas? Justifica.
e) Dirección pide «un panel con todo». Propón un diseño y explica tu decisión.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Si hay un problema y dónde; qué ocurre exactamente. |
| T2 | Un mismo panel para cada entorno, clúster e instancia. |
| T3 | Se adapta al zoom y cubre varios intervalos. |
| T4 | Estado actual; evolución; listado; cambios de estado. |
| T5 | Oculta los casos lentos: percentiles y máximos. |
| T6 | Relacionan cambios y eventos con las métricas. |
| T7 | Revisión, historial y el mismo resultado en cada entorno. |
| T8 | Carga imprevisible y permisos excesivos. |
| T9 | Ejecutar consultas arbitrarias con la cuenta de la fuente. |
| P1 | a) Valor único, horas. b) Serie temporal, operaciones por segundo. c) *State timeline*. d) Tabla, bytes. e) Mapa de calor, segundos. f) Barras, bytes. |
| P2 | a) Disponibilidad, rol, carga, conexiones, retraso, WAL, copias y espacio. b) Primero estado y riesgo. c) `label_values` encadenados. d) `rate` con `$__rate_interval`; suma de `pg_up` entre su recuento. e) Por ejemplo, 26 y 48 horas: margen y una copia perdida. |
| P3 | a) Demasiados gráficos y líneas, incoherencia, rango y lentitud. b) Niveles, `topk`, tablas, estilos y rango corto. c) Cálculos caros y repetidos. d) El límite y la tendencia normal. e) Cada punto resume más tiempo: usar máximos. |
| P4 | a) `type: prometheus` y `timeInterval: 30s`. b) Usuario de lectura, TLS y `secureJsonData` desde variable. c) El archivo versionado lo sobrescribe: cambiar Git. d) Nombres, etiquetas o versión del exporter. e) PostgreSQL compartido; copia de esa base y archivos en Git. |
| P5 | a) Despliegues, cambios de primario, CPU, E/S, bloqueos y carga. b) Unir instancias y última prueba, incluidas las que no tienen ninguna. c) Inyección: valores controlados, formato seguro y usuario limitado. d) No: también hay que restringir la fuente y la edición. e) Resumen breve con enlaces al detalle. |
