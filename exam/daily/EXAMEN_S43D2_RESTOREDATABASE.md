# Examen diario — Semana 43, Día 2: Restore database

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 43, Día 2: *Restore database*), `FUNDAMENTALS/S43D2_RESTORE_DATABASE.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de ejecución profesional):**
  - Objetos restaurables y estado necesario.
  - Selección automática de copias y conmutación entre ellas.
  - `PREVIEW` y `VALIDATE`.
  - Restauración completa, total desde cero y en otras rutas.
  - Tablespaces, PDB y restauración por red.
  - Rendimiento de la restauración.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Aplicación de redo en detalle → Semana 43, Día 3; objetivos `UNTIL` → Día 4; bloques → Día 5.
  - Administración de Data Guard → Semana 47; migración entre plataformas y Data Pump → Semana 64.
  - Escenarios de recuperación (Semana 43, Día 1) y RMAN (Semana 42) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué `RESTORE DATABASE` no deja la base lista para abrirse?

2. ¿Qué criterios usa RMAN para elegir una copia?

3. ¿Qué hace RMAN si la pieza elegida está dañada?

4. Diferencia `RESTORE … PREVIEW` y `RESTORE … VALIDATE`.

5. ¿Qué es la optimización de la restauración y cuándo usarías `FORCE`?

6. ¿Por qué es mejor usar una copia multiplexada del archivo de control que restaurarlo?

7. ¿Para qué sirven `SET NEWNAME` y `SWITCH DATAFILE ALL`? ¿Qué ocurre si se olvida el segundo?

8. ¿Qué ventaja tiene `RESTORE … FROM SERVICE`?

9. ¿Cuándo hay que usar `DUPLICATE` y no `RESTORE`?

---

## Sección práctica

**Ejercicio 1. Ordenar una recuperación total.** Se pierde todo el almacenamiento, incluidos *spfile*, archivo de control y *online redo*. Hay copias en `+RECO` con copia automática, no hay catálogo y el DBID es 2847561930.

a) Ordena: montar, `RESTORE DATABASE`, `SET DBID`, `RESTORE CONTROLFILE`, `CATALOG START WITH`, `RESTORE SPFILE`, `OPEN RESETLOGS`, `RECOVER DATABASE`, arrancar en `NOMOUNT`.
b) Escribe los comandos.
c) ¿Para qué sirve aquí `CATALOG START WITH`?
d) `RECOVER DATABASE` termina pidiendo un *archived log* desconocido. ¿Es un fallo?
e) ¿Qué transacciones se han perdido?
f) ¿Qué haces inmediatamente después de abrir?

**Ejercicio 2. Leer una previsualización.**

```text
recovery will be done up to SCN 92118830
Media recovery start SCN is 88231940
Recovery must be done beyond SCN 88239012 to clear datafile fuzziness
```

a) Explica las tres líneas.
b) ¿Qué pasaría si solo se aplicara redo hasta el SCN 88235000?
c) `PREVIEW` termina bien, pero `VALIDATE` falla en una pieza. ¿Por qué es posible?
d) ¿Qué comprobarías respecto a los *archived logs*?
e) ¿Con qué frecuencia ejecutarías `VALIDATE` y qué no sustituye?

**Ejercicio 3. Estimar la duración.** Una base ocupa 4 TB: un archivo de 2 TB y otros muchos que suman 2 TB. Hay cuatro canales a 250 MB/s cada uno. (1 TB = 1.000.000 MB.)

a) Calcula el tiempo ideal con reparto perfecto.
b) Calcula el tiempo real si la copia no es multisección.
c) ¿Qué canales quedan ociosos y desde cuándo?
d) ¿Qué cambiarías en la copia para acercarte a a)?
e) Las piezas están en una nube con 100 MB/s de ancho de banda total y ocupan 1 TB comprimidas. ¿Cuál es el nuevo límite?
f) ¿Qué opción reduce esta fase a segundos y con qué requisito?

**Ejercicio 4. Restaurar en otro servidor.** El servidor nuevo no tiene `+DATA`, sino `/u05/oradata/ORCL`.

a) Escribe el bloque `RUN`.
b) ¿Qué hay que revisar en el *spfile*?
c) ¿Qué ocurre con los temporales y con los *online redo logs*?
d) La restauración es solo una prueba. ¿Por qué no debes conectarla al catálogo de producción?
e) Las copias están ahora en `/mnt/copias`. ¿Cómo las conoce RMAN?

**Ejercicio 5. Restaurar una parte.** Escribe los comandos e indica quién se ve afectado:

a) El tablespace `VENTAS_HIST`, con la base abierta.
b) La PDB `PDB_VENTAS`, sin parar las demás.
c) El archivo 7, copiado desde la base en espera `prod_stby`.
d) Las secuencias 1201 a 1210 en `/tmp/arch`, para analizarlas.
e) Un compañero ejecuta `OFFLINE` normal en a) y falla. ¿Por qué se usa `OFFLINE IMMEDIATE`?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Los archivos quedan en el SCN de la copia y a menudo *fuzzy*: `ORA-01113` u `ORA-01194`. |
| T2 | La más reciente adecuada, disponible, de la *incarnation* correcta; prefiere copias imagen y disco. |
| T3 | Prueba otra copia o una anterior. |
| T4 | Muestra qué usaría; lee realmente las copias, sin escribir. |
| T5 | Omite archivos ya presentes y compatibles; cuando se sospecha de ellos. |
| T6 | Está actualizada: no exige `RESETLOGS`. |
| T7 | Nueva ubicación y actualización del archivo de control; seguiría apuntando a las rutas antiguas. |
| T8 | Copia archivos actuales por la red, sin copias previas. |
| T9 | Para un clon independiente con otro DBID. |
| P1 | a) `NOMOUNT`, `SET DBID`, `SPFILE`, `NOMOUNT` otra vez, `CONTROLFILE`, montar, `CATALOG`, `RESTORE`, `RECOVER` y `RESETLOGS`. b) Secuencia coherente con `FROM AUTOBACKUP`. c) Registra copias posteriores a la del archivo de control. d) No: es el final esperado al faltar el *online redo*. e) Las confirmadas solo en redo no archivado. f) Copia completa y verificación. |
| P2 | a) Final previsto, inicio del redo y mínimo para la consistencia. b) `ORA-01194`: no se podría abrir. c) `PREVIEW` consulta metadatos y no lee las piezas. d) Que existan y sean legibles desde el SCN inicial: `RESTORE ARCHIVELOG … VALIDATE`. e) Periódica, por ejemplo semanal; no sustituye una restauración real. |
| P3 | a) 4.000 s ≈ 67 min. b) 8.000 s ≈ 133 min: un canal para el archivo mayor. c) Los otros tres, tras unos 2.667 s (44 min). d) `SECTION SIZE` en la copia. e) La red: 10.000 s ≈ 167 min. f) `SWITCH` a copias imagen actuales en disco. |
| P4 | a) `SET NEWNAME FOR DATABASE TO '/u05/oradata/ORCL/%b'`, `RESTORE`, `SWITCH DATAFILE ALL` y `RECOVER`. b) Rutas de archivos de control, FRA y memoria. c) Se recrean; renombrar las rutas de redo antes de abrir. d) Tiene el mismo DBID y confundiría los registros. e) `CATALOG START WITH '/mnt/copias'`. |
| P5 | a) `OFFLINE IMMEDIATE`, `RESTORE`, `RECOVER` y `ONLINE`; quienes usan ese tablespace. b) `CLOSE`, `RESTORE`, `RECOVER` y `OPEN`; solo esa PDB. c) `RESTORE DATAFILE 7 FROM SERVICE prod_stby`, con *offline*, `RECOVER` y *online*. d) `SET ARCHIVELOG DESTINATION` y `RESTORE ARCHIVELOG FROM SEQUENCE … UNTIL SEQUENCE …`; nadie. e) El normal intenta un *checkpoint* sobre archivos inaccesibles. |
