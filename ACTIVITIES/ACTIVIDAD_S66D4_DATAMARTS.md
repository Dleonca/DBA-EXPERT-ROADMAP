# Actividad práctica — Semana 66, Día 4: Data Marts

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S66D4_DATA_MARTS.md`).

## 1. Tipos y dimensiones conformadas

Explica la diferencia entre marts dependientes, independientes e híbridos. Tres departamentos (ventas, finanzas y logística) tienen cada uno su mart independiente y en la reunión de dirección presentan cifras de "ventas del mes" distintas. Explica la causa y diseña una matriz de bus con los procesos de negocio y las dimensiones conformadas que resolvería el problema.

## 2. Implementación física y refresco

Para cada mart, elige la implementación (virtual con vistas, esquema con agregados materializados, base separada) y justifica:

a) Mart de ventas con consultas frecuentes sobre agregados mensuales.
b) Mart pequeño de recursos humanos con pocas consultas.
c) Mart para un equipo externo que necesita aislamiento total de recursos.

Diseña el refresco del mart a) integrado en la orquestación, con publicación atómica y una tabla de control de frescura, e indica qué limitación tienen las vistas materializadas de PostgreSQL.

## 3. Seguridad

Diseña la seguridad de un mart de ventas: roles por mart, vistas de negocio, seguridad por filas para que cada delegación vea solo su región (RLS en PostgreSQL o VPD en Oracle), ocultación de columnas sensibles y auditoría. Explica a quién no se aplica RLS, cómo debe protegerse el contexto del usuario y qué requisitos de licencia tienen VPD, Data Redaction y Label Security.

## 4. Rendimiento y gobierno

a) Una herramienta de BI genera consultas ineficientes con una cuenta compartida. Explica los problemas y cómo colaborarías con el equipo de BI.
b) Explica cómo optimizarías el mart (agregados, particionado, índices, estadísticas).
c) Explica qué aporta una capa semántica para el autoservicio y qué relación hay entre marts y data mesh.
d) Diseña el gobierno del ciclo de vida de los marts (catálogo, métricas comunes, uso medido, retirada).
