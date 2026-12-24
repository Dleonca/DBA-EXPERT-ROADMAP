# Examen diario — Semana 49, Día 3: ASM avanzado

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 49, Día 3: *ASM avanzado*), `FUNDAMENTALS/S49D3_ASM_AVANZADO.md`.
- **Motores involucrados:** Oracle Database (ASM).
- **Temas incluidos (nivel de diseño y operación):**
  - Reparto, redundancia y *failure groups*.
  - Espacio realmente utilizable.
  - Reequilibrado y potencia.
  - Fallo de disco, `disk_repair_time` y resincronización.
  - Instancia ASM, Flex ASM y recorrido de la E/S.
  - Atributos, vistas, `asmcmd` y seguridad.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Cache Fusion → Semana 49, Día 4; servicios y nodos → Día 5.
  - Fundamentos de ASM (Semana 34, Día 5) y *voting files* (Semana 49, Día 2) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué ASM no es un cuello de botella para la E/S de la base?

2. ¿Qué protege un *failure group* que no protege tener simplemente dos copias?

3. Compara las redundancias `EXTERNAL`, `NORMAL` y `HIGH`.

4. ¿Qué desencadena un reequilibrado?

5. ¿Qué diferencia hay entre resincronizar y reequilibrar?

6. ¿Qué significa un `USABLE_FILE_MB` negativo? ¿Se han perdido datos?

7. ¿Por qué los discos de un grupo deben ser parecidos?

8. ¿Qué cambia con Flex ASM cuando cae una instancia ASM?

9. ¿Por qué hay que ser prudente al subir `compatible.rdbms`?

---

## Sección práctica

**Ejercicio 1. Crear un grupo.** Hay dos cabinas con cuatro discos de 1 TB cada una.

a) Escribe la creación de `DATA` con redundancia normal, una cabina por *failure group*, AU de 4 MB y 8 horas de reparación.
b) ¿Qué ocurre si no declaras los *failure groups*?
c) ¿Qué ocurre si se pierde una cabina completa con tu diseño?
d) ¿Es suficiente este grupo para los *voting files*? Justifica.
e) ¿Cuándo elegirías `EXTERNAL`?

**Ejercicio 2. Calcular el espacio.** Grupo de redundancia normal.

```text
Total_MB   Free_MB   Req_mir_free_MB   Usable_file_MB
8388608    3145728   1048576           ?
```

a) Calcula `USABLE_FILE_MB`.
b) ¿Se puede crear un archivo de 1,5 TB conservando la protección?
c) Calcula el valor cuando `Free_MB` baje a 900.000.
d) ¿Qué riesgo hay en ese caso?
e) ¿Qué columna usarías en la alerta y por qué no `Free_MB`?

**Ejercicio 3. Atender un fallo.** A las 09:00 `DATA_B02` pasa a `OFFLINE`; `disk_repair_time` es de 8 horas.

a) ¿Sigue disponible la base? ¿Con qué protección?
b) A las 11:00 se arregla el cable. Escribe la orden. ¿Qué se copia?
c) ¿Qué habría ocurrido a las 17:00 sin reparación?
d) El proveedor dice que llegará a las 20:00 con un cable. ¿Qué puedes hacer antes de las 17:00?
e) El disco está averiado y aún figura en el grupo. Escribe la sustitución que evita un doble reequilibrado.

**Ejercicio 4. Ampliar.** Hay que añadir cuatro discos, dos por cabina.

a) Escribe una única operación con potencia 6.
b) ¿Por qué no añadirlos de uno en uno?
c) Escribe la consulta de seguimiento.
d) La estimación indica 90 minutos, pero la aplicación se ralentiza. ¿Qué haces?
e) Un compañero añade los cuatro en la cabina A. ¿Qué problema crea?

**Ejercicio 5. Diagnosticar y proteger.**

a) Un disco lento afecta a todo el grupo. Explica por qué y cómo lo encuentras.
b) Se lee un bloque dañado con redundancia normal. ¿Qué puede hacer ASM?
c) ¿Y con `EXTERNAL`?
d) Un administrador ejecuta por error `dd` sobre un disco. ¿Qué componente lo habría impedido?
e) ¿Qué privilegio administra ASM y por qué se separa de `SYSDBA`?
f) ¿Sustituye el espejo de ASM a RMAN? Da un ejemplo.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Entrega el mapa de *extents*; la base accede directamente a los discos. |
| T2 | Sitúa las copias en componentes que no fallan juntos. |
| T3 | Sin copia propia; dos copias; tres copias. |
| T4 | Añadir, eliminar o redimensionar discos. |
| T5 | Copia solo lo modificado durante la ausencia; redistribuye el grupo. |
| T6 | No hay espacio para rehacer la redundancia tras un fallo; no hay pérdida todavía. |
| T7 | El reparto uniforme queda limitado por el más lento o pequeño. |
| T8 | Las bases se conectan a otra instancia ASM. |
| T9 | No se puede reducir y deja fuera a bases más antiguas. |
| P1 | a) `CREATE DISKGROUP … NORMAL REDUNDANCY FAILGROUP … ATTRIBUTE`. b) Cada disco es un grupo: ambas copias pueden quedar en una cabina. c) Sigue con la otra copia, sin protección. d) No: requiere tres *failure groups*; un tercero de quórum. e) Cuando la cabina ya ofrece redundancia. |
| P2 | a) 1.048.576 MB. b) No: solo queda 1 TB utilizable. c) ≈ −74.288 MB. d) No podrá recuperar la protección si falla un *failure group*. e) `USABLE_FILE_MB`: descuenta espejo y reserva. |
| P3 | a) Sí; con una sola copia de los datos de ese disco. b) `ALTER DISKGROUP DATA ONLINE DISK DATA_B02`; solo lo modificado. c) Eliminación del disco y reequilibrado. d) Ampliar el plazo de reparación del disco, según la documentación. e) `REPLACE DISK … WITH …`. |
| P4 | a) `ADD FAILGROUP … ADD FAILGROUP … REBALANCE POWER 6`. b) Provoca varios movimientos. c) `V$ASM_OPERATION`. d) Reducir la potencia. e) Desequilibra: el espejo queda limitado por la cabina B. |
| P5 | a) Todos los archivos usan todos los discos; `V$ASM_DISK_IOSTAT`. b) Leer la otra copia y reparar. c) No tiene otra copia: cabina, réplica o RMAN. d) ASM Filter Driver. e) `SYSASM`; separación de funciones. f) No: un borrado se copia en ambos lados. |
