# Actividad práctica — Semana 72, Día 4: Protección de datos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S72D4_PROTECCION_DE_DATOS.md`).

## 1. Descubrir y clasificar

Diseña el descubrimiento y la clasificación de datos personales y sensibles en una plataforma con 80 bases PostgreSQL y Oracle: cómo encontrarías columnas candidatas, qué categorías de datos usarías, dónde registrarías la clasificación y cómo incluirías las copias (réplicas, DW, entornos de prueba, exportaciones).

## 2. Seudonimización, anonimización y enmascaramiento

Distingue seudonimización, anonimización y enmascaramiento (estático y dinámico). Para cada necesidad, elige la técnica y justifica:

a) El DW necesita unir datos de clientes de varios sistemas sin ver su identidad.
b) El entorno de pruebas necesita datos realistas de producción.
c) El servicio de atención ve los últimos cuatro dígitos de la tarjeta.
d) Se publican estadísticas agregadas para un estudio externo.

Explica por qué los datos seudonimizados siguen siendo datos personales y por qué la anonimización efectiva es difícil.

## 3. Control de acceso fino

a) Diseña privilegios de columna y RLS en PostgreSQL para que cada sucursal vea solo sus clientes y nadie salvo un rol autorizado vea el documento de identidad. Explica a quién no se aplica la RLS.
b) Diseña el equivalente en Oracle con Data Redaction y VPD, e indica sus requisitos de licencia.
c) Explica por qué la redacción dinámica no impide inferencias mediante predicados.

## 4. Derechos, supresión y diseño

a) Explica cómo atenderías el derecho de supresión de un cliente considerando réplicas, DW y backups.
b) Diseña la gestión de datos de prueba (enmascaramiento verificado, subconjuntos, datos sintéticos).
c) Enumera los canales de fuga que vigilarías (logs, volcados, exportaciones, soporte externo).
d) Aplica la lista de comprobación de protección de datos desde el diseño a un nuevo esquema de fidelización de clientes.
e) Explica cuándo participarías en una evaluación de impacto (EIPD/DPIA) y qué aportaría el DBA.
