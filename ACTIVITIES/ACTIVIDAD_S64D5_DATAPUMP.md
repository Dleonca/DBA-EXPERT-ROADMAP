# Actividad práctica — Semana 64, Día 5: Data Pump

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S64D5_DATA_PUMP.md`).

## 1. Usos y límites

Clasifica cada uso como **adecuado** o **no adecuado** para Data Pump y justifica:

a) Backup diario de una base de producción con recuperación a un instante.
b) Refrescar el esquema de pruebas con datos de producción enmascarados.
c) Extraer el DDL de un esquema sin importar datos.
d) Migrar esquemas a Autonomous Database desde Object Storage.
e) Copiar una base de 20 TB entre plataformas con distinta *endianness* en la menor parada posible.

## 2. Exportación consistente y rápida

Diseña una exportación de tres esquemas de una base en producción en caliente: consistencia con `FLASHBACK_TIME` o `FLASHBACK_SCN` (y su dependencia del undo), paralelismo con varios archivos (`%U`), métricas (`METRICS`, `LOGTIME`), exclusión de estadísticas y archivo de parámetros. Explica qué ocurre si se omite `FLASHBACK_*`.

## 3. Importación con transformaciones

Diseña una importación en otra base que: cambie el nombre de un esquema, mueva los objetos a otro tablespace, elimine los atributos de almacenamiento, enmascare columnas sensibles y sea lo más rápida posible. Explica qué fases tiene la importación, qué harías con las estadísticas y por qué `DISABLE_ARCHIVE_LOGGING` no tiene efecto con `FORCE LOGGING`.

## 4. Operación y seguridad

a) Explica dónde se escriben los archivos de volcado (objeto DIRECTORY) y qué privilegios necesitas.
b) Describe cómo supervisarías, detendrías y reanudarías un trabajo en curso, y qué harías con tablas maestras huérfanas.
c) Explica cómo importarías por red sin archivos de volcado y qué limitaciones tiene.
d) Explica la compatibilidad entre versiones (`VERSION`), la zona horaria y el juego de caracteres.
e) Diseña la protección de los volcados y explica qué opciones requieren licencias adicionales.
