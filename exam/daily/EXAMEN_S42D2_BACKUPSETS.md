# Examen diario — Semana 42, Día 2: Backup sets

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 42, Día 2: *Backup sets*), `FUNDAMENTALS/S42D2_BACKUP_SETS.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de administración profesional):**
  - Conjunto lógico y pieza física.
  - Omisión de bloques no usados y compresión binaria.
  - Multiplexación y su efecto al restaurar.
  - Copias múltiples y copia de *backup sets*.
  - Nombres, tamaño de pieza y secciones.
  - Cifrado y custodia de claves.
  - Cuellos de botella; conservación a largo plazo.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Copias imagen en detalle → Semana 42, Día 3; *archived logs* → Día 4; catálogo → Día 5.
  - Recuperación completa → Semana 43; cifrado de datos en la base → Semanas 65 y 72.
  - Conceptos de RMAN (Semana 42, Día 1) se dan por conocidos.

---

## Sección teórica

1. Diferencia *backup set* y *backup piece*. ¿Qué relación numérica puede haber entre ellos?

2. ¿Puede un mismo *backup set* contener archivos de datos y *archived logs*?

3. ¿Por qué ocupa menos que los archivos de datos, incluso sin compresión binaria?

4. ¿Qué objetivo tenía la multiplexación y qué inconveniente presenta al restaurar un solo archivo?

5. Compara las compresiones `BASIC`, `LOW`, `MEDIUM` y `HIGH` en coste y licencia.

6. ¿Qué diferencia hay entre `BACKUP COPIES 2` y `BACKUP BACKUPSET`?

7. ¿Qué problema resuelve `SECTION SIZE`?

8. Compara el cifrado transparente, por contraseña y dual. ¿Qué ocurre si se pierde la clave?

9. ¿Qué hace RMAN si una pieza está dañada durante la restauración?

---

## Sección práctica

**Ejercicio 1. Calcular espacio.** Una base tiene 3 TB asignados y 1,2 TB usados. La compresión binaria consigue una ratio de 4 a 1.

a) Estima el tamaño del *backup set* sin comprimir y comprimido.
b) ¿Cuánto ocuparía una copia imagen?
c) El 50 % de los datos usados son documentos PDF en LOB. ¿Se mantendrá la ratio?
d) ¿Qué coste tiene la compresión al restaurar?
e) ¿Qué ocurre con los bloques omitidos al restaurar?

**Ejercicio 2. Calcular la multiplexación.** Un canal recibe 20 archivos de datos.

a) Calcula el nivel con `FILESPERSET 64` y `MAXOPENFILES 8`.
b) Repite el cálculo con `FILESPERSET 4` y con `FILESPERSET 1`.
c) ¿Cuántos conjuntos genera el canal con `FILESPERSET 4`?
d) Hay que restaurar a menudo un único archivo pequeño desde disco. ¿Qué valor eliges?
e) ¿Cambiaría tu respuesta si el destino fuera una cinta?

**Ejercicio 3. Paralelizar un archivo enorme.** Un tablespace *bigfile* tiene un archivo de 1.024 GB lleno. Cada canal procesa 200 MB/s y hay 4 canales configurados. (1 GB = 1.024 MB.)

a) ¿Cuánto tarda sin secciones? ¿Por qué no ayudan los otros tres canales?
b) ¿Cuántas secciones resultan con `SECTION SIZE 128G`?
c) Estima el nuevo tiempo.
d) ¿Qué condición debe cumplir el almacenamiento para que se logre?
e) Escribe el comando con *backup sets* comprimidos y etiqueta.

**Ejercicio 4. Interpretar un listado.**

```text
Key  TY LV S Device #Pieces #Copies Compressed Tag
3210 B  0  A DISK   1       1       YES        L0_SEMANAL
3225 B  1  A DISK   1       1       YES        L1_DIARIO
3230 B  A  A SBT    1       2       YES        ARCH_NOCHE
3231 B  F  X DISK   1       1       NO         TAG20261215T014530
```

a) Explica cada fila.
b) ¿Qué significa la `X` de la última y qué harías?
c) ¿Cuál probablemente es la última y por qué es importante?
d) Los SCN de *checkpoint* de los archivos del 3210 no coinciden. ¿Es un error?
e) `V$BACKUP_ASYNC_IO` muestra `long_waits` alto en la salida. ¿Cuál es el cuello de botella? ¿Y si los canales estuvieran siempre en CPU?

**Ejercicio 5. Decidir y corregir.**

a) `FORMAT '/backup/ORCL_%T'` en una copia con cuatro canales. ¿Qué problema tiene?
b) Hay que conservar durante siete años la copia del cierre anual, sin que la política la elimine. ¿Qué cláusula usas y qué incluye esa copia?
c) Diseña el recorrido de disco a cinta: 3 días en disco y 60 en cinta.
d) Una empresa envía una copia cifrada a un auditor que no debe tener acceso al *keystore*. ¿Qué modo eliges y cómo entregas la clave?
e) Se perdió el servidor y también el *keystore*, que solo se guardaba en él. ¿Qué se puede recuperar? ¿Qué control faltó?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Unidad lógica y archivo físico; una o varias piezas por conjunto. |
| T2 | No; el de datos sí admite archivo de control y *spfile*. |
| T3 | Omite bloques nunca usados y, con condiciones, los que ya no se usan. |
| T4 | Mantener ocupado el dispositivo de salida; hay que leer piezas con bloques de otros archivos. |
| T5 | De rápida a costosa; solo `BASIC` está incluida. |
| T6 | Escribe a la vez en varios destinos; copia después conjuntos existentes. |
| T7 | Un archivo muy grande procesado por un único canal. |
| T8 | *Keystore*, contraseña o cualquiera de ellos. La copia es irrecuperable. |
| T9 | Intenta otra copia o una anterior registrada. |
| P1 | a) ≈ 1,2 TB; ≈ 300 GB. b) 3 TB. c) No: los datos ya comprimidos apenas ganan. d) CPU para descomprimir. e) Se crean de nuevo vacíos y con formato. |
| P2 | a) 8. b) 4 y 1. c) 5. d) 1 o muy bajo. e) Más multiplexación para mantener el flujo continuo. |
| P3 | a) ≈ 5.243 s (87 min): un archivo lo procesa un canal. b) 8. c) ≈ 1.311 s (22 min). d) Entregar unos 800 MB/s de lectura y admitir la escritura. e) `BACKUP AS COMPRESSED BACKUPSET SECTION SIZE 128G TABLESPACE … TAG '…'`. |
| P4 | a) Nivel 0, nivel 1, *archived logs* en cinta con dos copias y completa sin comprimir. b) *Expired*: no se encontró; investigar, borrar el registro y repetir la copia. c) La copia automática del archivo de control y *spfile*: permite empezar una recuperación total. d) No: se copió abierta y el redo la hace coherente. e) El destino; la compresión o el cifrado. |
| P5 | a) Nombres repetidos: incluir `%U`. b) `KEEP UNTIL TIME`, o `KEEP FOREVER` con catálogo; incluye el redo necesario para ser consistente. c) Copia diaria a disco, `BACKUP BACKUPSET` a cinta y borrado con retención por dispositivo o antigüedad. d) Contraseña, enviada por un canal distinto. e) Solo las copias no cifradas o con contraseña; custodia externa de claves y prueba de restauración. |
