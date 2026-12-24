# Examen diario — Semana 43, Día 5: Block media recovery

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 43, Día 5: *Block media recovery*), `FUNDAMENTALS/S43D5_BLOCK_MEDIA_RECOVERY.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de diagnóstico y reparación):**
  - Corrupción física, lógica y por `NOLOGGING`.
  - Mecanismos de detección y parámetros de protección.
  - Fuentes de bloques sanos y requisitos.
  - Procedimiento completo, del inventario a la verificación.
  - Identificación del segmento afectado.
  - Situaciones en las que no es posible y alternativas.
  - Relación con las copias y la base en espera.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Simulación de desastre → Semana 43, Día 6 (no se evalúa).
  - Configuración de Active Data Guard → Semanas 47 y 48.
  - Bloques y segmentos (Semana 34) y recuperación (Semana 43, Días 1 a 4) se dan por conocidos.

---

## Sección teórica

1. Diferencia la corrupción física y la lógica. ¿Cuál es el caso principal de esta técnica?

2. ¿Por qué no se puede reparar un bloque dañado por `NOLOGGING`?

3. ¿En qué orden busca RMAN un bloque sano y por qué prefiere los *flashback logs*?

4. ¿Por qué las incrementales de nivel 1 no sirven como fuente?

5. ¿Qué cuatro requisitos debe cumplir la base?

6. Compara recuperar un bloque y restaurar el archivo completo en disponibilidad y tiempo.

7. ¿Por qué una corrupción física del primario no suele llegar a la base en espera?

8. Diferencia `DB_BLOCK_CHECKSUM`, `DB_BLOCK_CHECKING` y `DB_LOST_WRITE_PROTECT`.

9. ¿Por qué hay que buscar la causa raíz aunque el bloque ya se haya reparado?

---

## Sección práctica

**Ejercicio 1. Responder al primer aviso.** Una consulta devuelve `ORA-01578: ORACLE data block corrupted (file # 7, block # 18231)`.

a) ¿Está inaccesible toda la tabla?
b) ¿Por qué no basta con reparar ese bloque inmediatamente? ¿Qué ejecutas antes?
c) Escribe la consulta que identifica el segmento.
d) No devuelve filas. ¿Qué significa?
e) ¿Qué comunicas al equipo de la aplicación?

**Ejercicio 2. Interpretar el inventario.**

```text
FILE#  BLOCK#  BLOCKS CORRUPTION_CHANGE# CORRUPTION_TYPE   Segmento
    7   18231       2                  0 CHECKSUM          PEDIDOS (TABLE)
    7  902114       1                  0 CORRUPT           PEDIDOS_FECHA_IDX (INDEX)
```

a) ¿Cuántos bloques hay dañados y cuáles son?
b) ¿Qué indica el valor 0 de la tercera columna numérica?
c) Propón la acción para cada segmento.
d) Escribe el comando para repararlos todos y el equivalente para los de la tabla.
e) ¿Cómo verificas el resultado?

**Ejercicio 3. Comparar alternativas.** El archivo 7 ocupa 400 GB y se restaura a 200 MB/s; aplicar su redo cuesta 9 minutos. La recuperación de los dos bloques cuesta 4 minutos. (1 GB = 1.000 MB.)

a) Calcula el tiempo de restaurar el archivo completo.
b) ¿Qué deja de estar disponible en cada caso?
c) ¿Por qué hay que leer varios días de redo aunque solo se reparen dos bloques?
d) Si hubiera 60.000 bloques dañados en ese archivo, ¿qué harías?
e) ¿Qué técnica reduciría a) casi por completo?

**Ejercicio 4. Decidir cuando no es posible.** Indica la causa y la mejor opción:

a) Los bloques pertenecen a una tabla cargada con `NOLOGGING`; la última copia es anterior a la carga y el archivo se ha restaurado.
b) Todas las copias de los últimos 30 días contienen el bloque dañado; existe una de hace 45 días y todos los *archived logs*.
c) Falta un *archived log* entre la copia sana y el presente.
d) La base es Standard Edition.
e) No existe ninguna fuente y hay que salvar el resto de la tabla. Explica qué hace `DBMS_REPAIR` y qué se pierde.

**Ejercicio 5. Prevenir y auditar.**

a) Una copia nocturna falla por un bloque corrupto. El operador añade `MAXCORRUPT 10` y todo termina bien. Valora la decisión.
b) `DB_BLOCK_CHECKSUM` está en `OFF` "por rendimiento". Responde.
c) Escribe la configuración preventiva y una validación semanal.
d) ¿Qué relación debe haber entre la frecuencia de validación y la retención de copias?
e) La corrupción reaparece cada mes en discos distintos. ¿Qué investigas?
f) ¿Qué añade Active Data Guard a este escenario y qué requiere?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Bloque irreconocible frente a bloque válido con contenido incoherente. La física. |
| T2 | El redo no contiene esos cambios. |
| T3 | *Flashback logs*, base en espera, copias imagen y *backup sets* de nivel 0 o completos; son más recientes y exigen menos redo. |
| T4 | Solo contienen bloques cambiados. |
| T5 | ARCHIVELOG, fuente sana, redo completo y Enterprise Edition; montada o abierta. |
| T6 | Solo faltan los bloques, minutos; archivo fuera de línea, según tamaño y redo. |
| T7 | El redo transporta cambios, no bloques dañados. |
| T8 | Integridad física al leer; coherencia lógica al modificar; escrituras confirmadas que no se guardaron. |
| T9 | Procede casi siempre de la capa inferior y se repetirá. |
| P1 | a) No: solo falla lo que necesite ese bloque. b) Puede haber más: `VALIDATE CHECK LOGICAL`. c) `DBA_EXTENTS` con `file_id` y el bloque entre `block_id` y `block_id + blocks - 1`. d) Espacio libre o bloque especial: sin acción inmediata. e) Qué consultas pueden fallar, plan y tiempo estimado. |
| P2 | a) Tres: 18231, 18232 y 902114. b) Corrupción física. c) Recuperar los bloques; reconstruir el índice o incluirlo. d) `RECOVER CORRUPTION LIST`; `RECOVER DATAFILE 7 BLOCK 18231, 18232`. e) `VALIDATE` y vista vacía. |
| P3 | a) 2.000 s ≈ 33 min, más 9: unos 42 min. b) Todo el archivo; solo esos bloques. c) Los cambios de esos bloques pueden estar en cualquier log posterior a la copia. d) Restaurar o conmutar el archivo completo. e) `SWITCH` a una copia imagen actualizada. |
| P4 | a) No hay redo: recargar o recrear los datos. b) Usar la de 45 días y todo el redo; que siga registrada en RMAN. c) No se puede llevar al presente: buscar el log u otra fuente, recuperar en auxiliar o asumir pérdida. d) No está disponible: restaurar el archivo. e) Marca y omite bloques: se pierden sus filas; extraer el resto y reconstruir. |
| P5 | a) Oculta el daño: esa copia no sirve como fuente y las sanas caducarán. b) Impide detectar corrupción; `TYPICAL` tiene bajo coste. c) `TYPICAL`, comprobación según pruebas, protección de escrituras y `FORCE LOGGING`; `BACKUP VALIDATE CHECK LOGICAL DATABASE ARCHIVELOG ALL`. d) Mucho más frecuente que la retención, para que quede una copia sana. e) Controladora, *firmware*, rutas, memoria o cabina común. f) Reparación automática entre ambas bases; licencia y base en espera con aplicación en tiempo real. |
