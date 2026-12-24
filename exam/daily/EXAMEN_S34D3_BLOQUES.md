# Examen diario — Semana 34, Día 3: Bloques

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 34, Día 3: *Bloques*), `FUNDAMENTALS/S34D3_BLOQUES.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de comprensión interna):**
  - Capas del bloque: caché, transacción y datos; cola.
  - Directorio de filas, espacio libre y compactación.
  - Formato de fila, `NULL` y límite de 255 columnas por pieza.
  - Composición y variantes del `ROWID`.
  - Tamaño de bloque: criterios.
  - Bloques fracturados, escrituras perdidas y corrupción lógica.
  - Lectura guiada de un volcado.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Elección del bloque para insertar y divisiones de índice → Semana 34, Día 4; ASM → Día 5.
  - Estructura avanzada de índices → Semana 35.
  - Reparación de bloques con RMAN → Semanas 42 y 43.
  - ITL y limpieza diferida (Semana 33, Día 1) y migración de filas (Semana 25, Día 2) se dan por conocidos.

---

## Sección teórica

1. Enumera las capas de un bloque y la función de cada una.

2. ¿Qué es la cola del bloque y qué problema permite detectar?

3. ¿Por qué el directorio de filas permite mover una fila dentro del bloque sin cambiar su `ROWID`?

4. ¿Cómo se almacena un `NULL` intermedio y uno final? ¿Qué recomendación de diseño se deduce?

5. ¿Qué ocurre con una fila de 400 columnas informadas y qué efecto tiene?

6. Descompón un `ROWID` extendido. ¿Por qué los índices de tablas no particionadas pueden usar uno más corto?

7. Diferencia bloque fracturado, escritura perdida y corrupción lógica. ¿Qué mecanismo detecta cada uno?

8. ¿Por qué `BEGIN BACKUP` aumenta el *redo* y RMAN no necesita ese modo?

9. Compara dónde guardan Oracle y PostgreSQL la información de transacción dentro del bloque.

---

## Sección práctica

**Ejercicio 1. Leer un volcado.**

```text
 seg/obj: 0x158a3  csc: 0x05409e1a  itc: 2  typ: 1 - DATA
 Itl     Xid                    Uba                 Flag  Lck   Scn/Fsc
0x01  0x0005.00c.00000fb5  0x01401c8f.0214.02  --U-    1   scn 0x05409e2e
0x02  0x0000.000.00000000  0x00000000.0000.00  ----    0   fsc 0x00000000
ntab=1  nrow=9  avsp=0x1b08
tab 0, row 7
tl: 29 fb: --H-FL-- lb: 0x1  cc: 4
col 0: [2]  col 1: [9]  col 2: [4]  col 3: [7]
```

a) ¿Cuántas entradas de ITL y cuántas filas hay?
b) Convierte `seg/obj` a decimal. ¿Con qué columna del diccionario lo compararías?
c) ¿Está bloqueada la fila 7? ¿Sigue activa su transacción?
d) Comprueba que la longitud total de 29 bytes es correcta a partir de sus componentes.
e) ¿Qué significa `--H-FL--`?
f) ¿Cuánto espacio disponible queda, en bytes?

**Ejercicio 2. Calcular el espacio de las filas.** Una tabla tiene: `id NUMBER` (4 bytes de media), `fecha DATE`, `estado VARCHAR2` (8 bytes), `nota1`, `nota2` y `nota3`, casi siempre `NULL`. El bloque es de 8 KB; supón 8.000 bytes útiles y `PCTFREE 10` sobre ellos.

a) Calcula el tamaño de una fila con las tres notas al final (incluye el directorio).
b) ¿Y si las tres notas estuvieran antes de `estado`?
c) ¿Cuántas filas caben por bloque en cada caso?
d) ¿Cuánto espacio ahorra en una tabla de 500 millones de filas?
e) ¿Merece la pena recrear la tabla solo por esto?

**Ejercicio 3. Trabajar con `ROWID`.** Una traza indica una espera sobre el archivo relativo 7, bloque 4542, fila 7, objeto de datos 88227.

a) Escribe la sentencia que construya el `ROWID` y otra que lea la fila.
b) ¿Cómo obtendrías el camino inverso?
c) Un desarrollador guarda `ROWID` en una tabla como identificador permanente. Enumera tres operaciones que lo invalidarían.
d) ¿En qué se diferencia el `ROWID` en un tablespace *bigfile*?
e) ¿Es seguro usar un `ROWID` dentro de una misma transacción que ya bloqueó la fila?

**Ejercicio 4. Diagnosticar daños.** Indica el tipo de problema, cómo se detecta y cómo se previene:

a) `ORA-01578` tras un corte eléctrico en un servidor con caché de disco sin batería.
b) Un bloque con suma correcta, pero con un SCN anterior al que esperaba la *standby*.
c) `ORA-00600 [kdsgrp1]` al leer una fila a través de un índice.
d) Una copia hecha con `cp` de los archivos con la base abierta y sin modo de copia.
e) ¿Qué parámetros revisarías en los tres primeros casos y qué coste tienen?

**Ejercicio 5. Decidir.** Argumenta:

a) "Usemos bloques de 32 KB en toda la base OLTP: menos E/S."
b) "`INITRANS 50` en todas las tablas para evitar esperas." Calcula el espacio que consume por bloque respecto a 2.
c) "Una tabla con 600 columnas es normal en este sistema."
d) "Podemos volcar bloques en producción cuando algo vaya lento."
e) "La compresión de filas evita leer bloques, así que siempre conviene."

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Caché: identidad, SCN y suma; transacción: objeto e ITL; datos: directorios, espacio libre y filas. |
| T2 | Últimos 4 bytes que deben concordar con la cabecera: escrituras parciales. |
| T3 | El `ROWID` señala la entrada del directorio, que se actualiza con la nueva posición. |
| T4 | Un byte; nada. Colocar al final las columnas opcionales. |
| T5 | Se divide en piezas de 255 columnas como máximo: encadenamiento y más CPU. |
| T6 | Objeto de datos, archivo relativo, bloque y fila. El objeto está implícito. |
| T7 | Escritura a medias (cola o suma); escritura confirmada que no ocurrió (`DB_LOST_WRITE_PROTECT`); estructura incoherente (`DB_BLOCK_CHECKING`). |
| T8 | Registra el bloque completo en su primer cambio; RMAN detecta la fractura y vuelve a leer. |
| T9 | En la ITL, por transacción y bloque; en cada tupla. |
| P1 | a) 2 y 9. b) 88227; `DATA_OBJECT_ID`. c) El byte apunta a la ITL 1, pero está confirmada (`U`): falta la limpieza. d) 3 + 4 bytes de longitud + (2 + 9 + 4 + 7) = 29. e) Fila completa en una sola pieza. f) 6.920. |
| P2 | a) 3 + (1+4) + (1+7) + (1+8) = 25; 27 con el directorio. b) 3 más: 30. c) 7.200 / 27 ≈ 266 y 240. d) ≈ 1,5 GB en datos (≈ 1,88 y 2,08 millones de bloques: ≈ 1,6 GB). e) No por sí solo: aplicarlo al diseñar o al reorganizar por otro motivo. |
| P3 | a) `DBMS_ROWID.ROWID_CREATE(1, 88227, 7, 4542, 7)` y `SELECT … WHERE ROWID = …`. b) `ROWID_OBJECT`, `ROWID_RELATIVE_FNO`, `ROWID_BLOCK_NUMBER`, `ROWID_ROW_NUMBER`. c) `MOVE`, `SHRINK`, exportar e importar, cambio de partición. d) Archivo y bloque se combinan en 32 bits. e) Sí: la fila bloqueada no se mueve. |
| P4 | a) Fractura: suma de verificación; almacenamiento con escritura protegida. b) Escritura perdida: `DB_LOST_WRITE_PROTECT`. c) Incoherencia lógica entre índice y tabla: `DB_BLOCK_CHECKING`, validar estructuras y Soporte. d) Bloques fracturados: RMAN o modo de copia. e) `DB_BLOCK_CHECKSUM`, `DB_LOST_WRITE_PROTECT` y `DB_BLOCK_CHECKING`: CPU y algo de *redo*; el último, el más caro. |
| P5 | a) No: más contención y memoria por fila leída; 8 KB salvo medición. b) 48 × 24 = 1.152 bytes, ≈ 14 % del bloque: solo en tablas con el problema. c) No: filas en varias piezas; revisar el diseño. d) No: pruebas o Soporte; usar vistas. e) Depende: ahorra E/S a cambio de CPU y, según el tipo, de licencia. |
