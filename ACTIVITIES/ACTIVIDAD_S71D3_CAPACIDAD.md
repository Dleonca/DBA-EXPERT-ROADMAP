# Actividad práctica — Semana 71, Día 3: Capacidad

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S71D3_CAPACIDAD.md`).

## 1. Niveles de capacidad

Explica los niveles de la gestión de la capacidad (negocio, servicio, componentes) y traduce este supuesto de negocio a recursos: "el próximo año duplicaremos los pedidos y abriremos dos países nuevos". Indica qué recursos de la plataforma de bases de datos revisarías (CPU, memoria, almacenamiento, IOPS, conexiones, WAL/redo, red, licencias, cuotas de la nube, contadores) y cómo estimarías cada uno.

## 2. Disparadores y plazos

Un volumen de datos se llenará en 75 días al ritmo actual; ampliar el almacenamiento on-premise requiere 45 días de compra e instalación, y el margen acordado es de 15 días. Calcula el disparador según la fórmula del material, explica qué ocurre si se ignora el plazo de aprovisionamiento y diseña un panel de flota que priorice por días hasta agotamiento.

## 3. Gestión de la demanda y diseño para fallo

a) Antes de ampliar, enumera las medidas de gestión de la demanda del material (optimización, separación de cargas, ciclo de vida de los datos, limitación).
b) Explica cómo dimensionarías para picos y para fallo (N+1, región de DR, cuotas).
c) Diseña una prueba de capacidad que incluya un fallo bajo carga.
d) Explica qué riesgos aporta la consolidación y cómo afecta al radio de impacto.

## 4. Nube, contadores y plan

a) Explica los límites de la elasticidad en la nube (cuotas, tiempos entre modificaciones, almacenamiento no reducible) y cómo configurarías límites y alertas del autoescalado.
b) Enumera contadores que se agotan en PostgreSQL y cómo los vigilarías.
c) Redacta el resumen de un plan de capacidad trimestral con supuestos de negocio, riesgos y opciones con coste.
d) Explica qué limitaciones tienen las proyecciones lineales y qué herramientas de Oracle requieren licencia.
