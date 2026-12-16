# Actividad práctica — Semana 42, Día 3: Image copies

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S42D3_IMAGE_COPIES.md`).

## 1. Backup set o image copy

Para cada requisito, elige backup set o image copy y justifica con la comparación del material:

a) RTO de minutos ante la pérdida de un datafile.
b) Retención de un año en cinta.
c) Backups cifrados con RMAN.
d) Espacio en disco muy limitado.
e) Recuperación tras perder un tablespace de 2 TB sin restaurar bytes.

## 2. Restaurar frente a `SWITCH`

Se pierde el datafile 7 (500 GB) en producción y existe una image copy en la FRA actualizada anoche. Describe el procedimiento con `SWITCH` paso a paso, explica por qué es más rápido que restaurar, qué deja de ser la copia tras el `SWITCH`, qué harías inmediatamente después y cómo volverías a la ubicación original. Indica qué cambia si el datafile perdido pertenece a `SYSTEM` o al tablespace de *undo*.

## 3. Estrategia incrementalmente actualizada

Explica cómo funciona la estrategia incrementalmente actualizada (`RECOVER COPY` + incremental de nivel 1 con etiqueta) y diseña una variante con una ventana de recuperación de 7 días. Indica qué ocurre si las etiquetas no son consistentes entre ejecuciones, por qué la copia "solo avanza" y qué papel tiene Block Change Tracking.

## 4. Riesgos y protección

a) Dimensiona cualitativamente la FRA para esta estrategia: qué componentes ocupa.
b) Las image copies no están cifradas por RMAN. Indica cómo protegerías su contenido.
c) Un administrador copió los datafiles con el SO fuera de RMAN. Explica qué requisitos tenía esa copia y cómo la registrarías.
d) Diseña cómo combinarías image copies en disco con backup sets en SBT para retención larga.
