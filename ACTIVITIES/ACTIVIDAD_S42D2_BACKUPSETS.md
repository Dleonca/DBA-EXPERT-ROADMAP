# Actividad práctica — Semana 42, Día 2: Backup sets

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S42D2_BACKUP_SETS.md`).

## 1. Jerarquía y contenido

Explica la relación entre backup set, pieza de backup y canal, qué puede contener un backup set (y qué no se mezcla) y por qué solo RMAN puede restaurar su contenido. ¿Qué ocurre con un backup set si se pierde una de sus piezas y cómo lo detecta RMAN?

## 2. Multiplexación pensando en la restauración

Un backup con `FILESPERSET` alto y gran multiplexación es muy rápido, pero restaurar un único datafile dañado tarda horas. Explica por qué, cómo ajustarías `FILESPERSET` y la multiplexación, y cuándo usarías `SECTION SIZE` para datafiles grandes. Indica qué vista te ayudaría a saber si el cuello de botella del backup está en la lectura, en la escritura o en la CPU.

## 3. Compresión y cifrado

Para cada requisito, decide la opción y su implicación de licencia:

a) Reducir el tamaño de los backups en un servidor con CPU sobrada y red lenta hacia la nube.
b) Reducir el tamaño en un servidor con poca CPU libre durante la ventana de backup.
c) Cifrar los backups que se envían a un proveedor externo.
d) Aprovechar la omisión de bloques nunca usados en un tablespace casi vacío.

Explica también qué custodia de claves o contraseñas exige el cifrado y cómo probarías que la restauración cifrada funciona.

## 4. Varias copias y cadenas

a) Compara duplexing y `BACKUP BACKUPSET` para tener una copia en disco y otra en cinta.
b) Diseña un formato de nombres de piezas y una política de etiquetas para distinguir los backups semanales, diarios y de archived logs.
c) Una estrategia usa incrementales diferenciales de nivel 1 y se pierde el del miércoles. Explica qué parte de la cadena queda afectada y hasta cuándo.
