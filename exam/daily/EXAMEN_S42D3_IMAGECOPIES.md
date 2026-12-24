# Examen diario — Semana 42, Día 3: Image copies

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 42, Día 3: *Image copies*), `FUNDAMENTALS/S42D3_IMAGE_COPIES.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de administración profesional):**
  - Características frente a los *backup sets*.
  - `RESTORE` frente a `SWITCH`.
  - Copias creadas fuera de RMAN y `BEGIN BACKUP`.
  - Copias actualizadas incrementalmente, con y sin ventana.
  - Vuelta a la ubicación original.
  - Espacio en la FRA, etiquetas y limitaciones.
  - Combinación con cinta.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - *Archived logs* → Semana 42, Día 4; catálogo → Día 5.
  - Escenarios completos de recuperación → Semana 43.
  - RMAN y *backup sets* (Semana 42, Días 1 y 2) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia el contenido de una copia imagen del de un *backup set*?

2. ¿Por qué `SWITCH` tarda segundos aunque el archivo ocupe 1 TB?

3. ¿Qué precio se paga al funcionar desde la copia tras un `SWITCH`?

4. ¿Puede existir una copia imagen de nivel 1? ¿Cómo se relacionan las incrementales con las copias?

5. ¿Por qué hace falta `BEGIN BACKUP` al copiar con herramientas del sistema y no con RMAN? ¿Qué efecto tiene en el redo?

6. Explica qué ocurre los días 1, 2 y 3 en una estrategia de copias actualizadas incrementalmente.

7. ¿Qué función tiene la etiqueta en esa estrategia? ¿Qué pasa si se cambia por error?

8. ¿Por qué la copia actualizada cada día no permite recuperar a un instante de hace cinco días?

9. ¿Por qué suele combinarse una copia imagen en disco con *backup sets* en cinta?

---

## Sección práctica

**Ejercicio 1. Comparar tiempos.** Se pierde un archivo de datos de 600 GB. La copia es de anoche. El disco restaura a 300 MB/s y aplicar el incremental y el redo cuesta 4 minutos. (1 GB = 1.000 MB.)

a) Calcula el tiempo con `RESTORE` y con `SWITCH`.
b) Repite el cálculo para una base de 6 TB con cuatro canales a 300 MB/s cada uno.
c) ¿De qué depende el tiempo con `SWITCH`?
d) La copia está en discos lentos y la aplicación es muy sensible a la latencia. ¿Qué decides?
e) ¿Qué copia debes hacer cuanto antes?

**Ejercicio 2. Ejecutar la recuperación.** El archivo 5, del tablespace `VENTAS`, ha desaparecido; la base sigue abierta.

a) Escribe los pasos con `SWITCH`.
b) ¿Qué cambia si el archivo pertenece a `SYSTEM`?
c) Escribe los pasos para volver a `+DATA` minimizando la interrupción.
d) ¿Qué alternativa existe desde la versión 12c para el paso anterior?
e) Escribe la secuencia si se pierden todos los archivos de datos, pero no el archivo de control.

**Ejercicio 3. Analizar el guion diario.**

```text
RUN {
  RECOVER COPY OF DATABASE WITH TAG 'OSS';
  BACKUP INCREMENTAL LEVEL 1 FOR RECOVER OF COPY WITH TAG 'OSS' DATABASE;
}
```

a) ¿Por qué aparece antes `RECOVER` que `BACKUP`?
b) El primer día no hay copia. ¿Qué produce cada línea?
c) Al terminar la ejecución del día 10, ¿a qué estado corresponde la copia y qué incremental existe?
d) Modifícalo para recuperar a cualquier punto de los últimos siete días.
e) ¿Qué falta en el guion para que esa recuperación sea posible?
f) Un operador escribe `TAG 'OSS2'` solo en la segunda línea. ¿Qué ocurrirá con el espacio?

**Ejercicio 4. Dimensionar la FRA.** Base de 2.000 GB, incrementales de 60 GB al día y 80 GB diarios de *archived logs*.

a) Estima el espacio para la estrategia diaria simple, conservando dos días de *archived logs* y un incremental.
b) Estima el espacio con la ventana de siete días.
c) Añade un margen del 20 % a ambas cifras.
d) ¿Qué ocurre si la FRA se llena?
e) Un responsable propone usar solo *backup sets* para ahorrar espacio. ¿Qué se gana y qué se pierde?

**Ejercicio 5. Evaluar situaciones.**

a) La cabina hace un *snapshot* de `VENTAS`. Escribe los pasos para que RMAN pueda utilizarlo.
b) `BEGIN BACKUP` quedó activo todo el día por error. ¿Qué síntoma verás?
c) Todas las copias imagen están en la misma cabina que los datos. ¿Qué riesgo queda y qué comando lo reduce?
d) Hace dos meses se hizo `SWITCH` y nunca se volvió. ¿Qué compruebas?
e) El departamento de seguridad exige que las copias estén cifradas. ¿Qué limitación encuentras y qué propones?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Todos los bloques, en el mismo formato, sin comprimir ni multiplexar. |
| T2 | Solo cambia la referencia en el archivo de control. |
| T3 | Depende del almacenamiento de copias y deja de tener ese respaldo. |
| T4 | No: solo nivel 0; las de nivel 1 son *backup sets* que se aplican a la copia. |
| T5 | Esas herramientas no conocen el bloque: hace falta su imagen completa en el redo, que aumenta. |
| T6 | Se crea la copia; después, la primera incremental; al tercer día se aplica y se crea otra. |
| T7 | Vincula incrementales y copia; no se aplican o aparece otra copia completa. |
| T8 | La copia solo avanza: su SCN ya es posterior a ese instante. |
| T9 | Recuperación rápida junto con retención larga y protección externa. |
| P1 | a) 2.000 s ≈ 33 min, más 4: unos 37 min; ≈ 4 min. b) 5.000 s ≈ 83 min, más la aplicación; ≈ el tiempo de aplicación. c) Del incremental y el redo pendientes. d) Valorar RTO y rendimiento: `SWITCH` temporal y traslado posterior, o restaurar. e) La del archivo que ahora está activo. |
| P2 | a) `OFFLINE`, `SWITCH DATAFILE 5 TO COPY`, `RECOVER DATAFILE 5` y `ONLINE`. b) La base debe estar montada. c) `BACKUP AS COPY … FORMAT '+DATA'`, `OFFLINE`, `SWITCH`, `RECOVER` y `ONLINE`. d) `ALTER DATABASE MOVE DATAFILE`. e) Montar, `SWITCH DATABASE TO COPY`, `RECOVER DATABASE` y abrir. |
| P3 | a) Aplica la incremental anterior antes de crear la nueva. b) Nada; una copia de nivel 0. c) El día 9; los cambios del 9 al 10. d) `RECOVER … UNTIL TIME 'SYSDATE-7'`. e) Copiar y conservar los *archived logs* y el archivo de control. f) Otra copia completa: se duplica y la primera deja de avanzar. |
| P4 | a) 2.000 + 60 + 160 = 2.220 GB. b) 2.000 + 420 + 560 = 2.980 GB, aproximadamente. c) 2.664 y 3.576 GB. d) Se detiene el archivado y puede parar la base. e) Mucho menos espacio, a cambio de restaurar todo el archivo. |
| P5 | a) `BEGIN BACKUP`, *snapshot*, `END BACKUP` y `CATALOG DATAFILECOPY`, con el *archived log* necesario. b) Más redo y más *archived logs*. c) Se pierden juntas: `BACKUP DEVICE TYPE SBT RECOVERY AREA` o copia de las copias. d) Rendimiento, redundancia, espacio y que exista otra copia válida. e) RMAN no las cifra: *backup sets* cifrados, o cifrado de los datos o del almacenamiento. |
