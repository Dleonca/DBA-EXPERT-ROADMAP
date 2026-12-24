# Examen diario — Semana 49, Día 4: Cache Fusion

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 49, Día 4: *Cache Fusion*), `FUNDAMENTALS/S49D4_CACHE_FUSION.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel interno y de diagnóstico):**
  - Coherencia entre cachés; GCS, GES y GRD.
  - Bloques actuales, consistentes y *past images*.
  - Transferencias de dos y tres vías y concesiones.
  - Eventos `gc` y métricas.
  - Red privada.
  - Bloques calientes, secuencias e índices.
  - Reasignación de maestros y recuperación.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Administración de servicios y nodos → Semana 49, Día 5.
  - Particionamiento en general → Semana 68.
  - Lectura consistente y undo (Semana 33) y esperas (Semanas 33 y 39) se dan por conocidos.

---

## Sección teórica

1. ¿Qué problema aparecería si cada instancia modificara su copia de un bloque sin coordinación?

2. Diferencia un bloque actual, uno de lectura consistente y una *past image*.

3. ¿Qué función tiene la instancia maestra de un recurso?

4. ¿Por qué una transferencia nunca necesita más de tres saltos, aunque haya ocho nodos?

5. ¿Por qué el redo lento de una instancia perjudica a otra?

6. Diferencia `gc buffer busy acquire` y `gc buffer busy release`.

7. ¿Qué indica `gc cr block lost`?

8. ¿Qué ventaja ofrece la reasignación dinámica de maestros?

9. ¿Por qué la recuperación tras un fallo se limita a algunos bloques?

---

## Sección práctica

**Ejercicio 1. Seguir un bloque.** Clúster de tres instancias.

a) `ORCL1` pide un bloque para modificar. `ORCL3` es maestra y `ORCL2` lo tiene modificado. Describe los pasos.
b) ¿Es de dos o tres vías?
c) ¿Qué debe hacer `ORCL2` antes de enviarlo si su redo no está escrito?
d) ¿Qué conserva `ORCL2`?
e) Nadie tiene el bloque en memoria. ¿Qué ocurre y qué evento aparece?

**Ejercicio 2. Clasificar los síntomas.** Indica si la causa apunta a la aplicación, a la red, a la carga del nodo o al redo:

a) Millones de `gc current block 2-way`, con 0,3 ms de media.
b) `gc cr block lost` creciente.
c) `gc current block congested`, con la CPU remota al 98 %.
d) `gc current block busy` y `log file parallel write` alto en la otra instancia.
e) `gc buffer busy acquire` y `release` sobre un mismo índice.

**Ejercicio 3. Medir la red.**

```text
INST_ID  gc cr blocks received  gc cr block receive time  gc blocks lost
      1             12.000.000                   720.000               0
      2              9.500.000                 4.750.000          18.400
```

El tiempo está en centésimas de segundo.

a) Calcula la media en milisegundos de cada instancia.
b) ¿Cuál tiene el problema?
c) ¿Qué revisas en la red? Da cuatro puntos.
d) ¿Por qué conviene comparar dos momentos en lugar de usar los valores acumulados?
e) La MTU es 9000 en los servidores y 1500 en el conmutador. ¿Qué puede ocurrir?

**Ejercicio 4. Eliminar un punto caliente.** `PEDIDOS_PK` se alimenta de una secuencia. Dos instancias insertan a la vez. La secuencia tiene `CACHE 20 ORDER`.

a) ¿Por qué todas las inserciones llegan al mismo bloque?
b) Escribe una consulta que confirme el objeto afectado.
c) Escribe el ajuste de la secuencia. ¿Qué garantía se pierde?
d) Da dos soluciones para el índice e indica un inconveniente de cada una.
e) ¿Qué solución elegirías si no se puede cambiar el modelo este mes?

**Ejercicio 5. Decidir.** Tras pasar de una instancia a RAC de dos nodos, el cierre contable tarda un 40 % más. La clase *Cluster* supone el 45 % del tiempo de base de datos. La red está sana.

a) ¿Es un fallo de RAC? Explica.
b) ¿Mejoraría con un tercer nodo?
c) ¿Qué cambio pruebas primero?
d) ¿Cómo mides el resultado?
e) El cambio reduce las esperas, pero cae el nodo que atendía el cierre. ¿Qué ocurre?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Cambios perdidos o datos corruptos. |
| T2 | Versión más reciente; versión en un SCN anterior; copia guardada tras ceder el bloque. |
| T3 | Conoce quién tiene el recurso y en qué modo. |
| T4 | Solo intervienen solicitante, maestra y poseedora. |
| T5 | El redo debe escribirse antes de enviar el bloque modificado. |
| T6 | Otra sesión local ya lo pide; lo espera otra instancia. |
| T7 | Pérdidas en la red privada. |
| T8 | Acceso local a los datos usados sobre todo por una instancia. |
| T9 | El directorio y las *past images* indican cuáles estaban afectados. |
| P1 | a) Petición a la maestra, reenvío, envío del bloque y confirmación. b) Tres vías. c) Escribir el redo. d) Una *past image*. e) Concesión para leer del disco: `gc current grant 2-way`. |
| P2 | a) Aplicación: demasiado intercambio. b) Red. c) Carga del nodo. d) Redo. e) Aplicación: bloque caliente. |
| P3 | a) 0,6 ms y 5 ms. b) La 2, con pérdidas. c) MTU, errores, saturación, tarjetas o memoria UDP. d) Se acumulan desde el arranque y ocultan cambios. e) Descartes o fragmentación: pérdidas y retrasos. |
| P4 | a) Los valores crecientes van a la última hoja del índice. b) `GV$ACTIVE_SESSION_HISTORY` con `DBA_OBJECTS`, para eventos `gc`. c) `CACHE 1000 NOORDER`; el orden entre instancias. d) Hash, clave inversa o secuencia escalable; peor en rangos o claves mayores. e) Ajustar la secuencia y concentrar las inserciones en una instancia. |
| P5 | a) No: la carga comparte bloques entre instancias. b) Probablemente no; puede empeorar. c) Dirigir el cierre a una instancia mediante un servicio. d) Duración, esperas *Cluster* y bloques transferidos, antes y después. e) Se traslada al otro nodo; continúa con menos capacidad. |
