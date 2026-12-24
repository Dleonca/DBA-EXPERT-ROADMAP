# Examen diario — Semana 41, Día 4: Restore validation

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 41, Día 4: *Restore validation*), `FUNDAMENTALS/S41D4_RESTORE_VALIDATION.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de validación profesional):**
  - Niveles de validación, de la ejecución al simulacro.
  - Validar la copia frente a validar los datos; tipos de corrupción.
  - Entorno aislado y neutralización de efectos externos.
  - `pg_verifybackup`, `pg_checksums`, `amcheck` y `pg_amcheck`.
  - Continuidad del WAL y comprobaciones lógicas.
  - Validación de volcados lógicos.
  - Medición del RTO, frecuencia, cobertura e informes.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Reparación de corrupción y otros fallos → Semana 41, Día 5.
  - Validación con RMAN → Semanas 42 y 43; auditoría de copias y *runbooks* → Semana 52; automatización → Semanas 53, 54 y 56.
  - PITR y objetivos (Semana 41, Días 2 y 3) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué un código de salida 0 no demuestra que una copia sirva?

2. Enumera los niveles de validación. ¿Cuáles aplicarías a cada copia y cuáles de forma periódica?

3. Diferencia validar la copia y validar los datos. Pon un ejemplo en el que la primera sea correcta y la segunda no.

4. ¿Qué detectan los *checksums* de página y qué solo detecta `amcheck`?

5. Compara `bt_index_check` y `bt_index_parent_check`. ¿Cuál no ejecutarías en producción en hora punta?

6. ¿Qué condiciones debe cumplir el entorno de validación?

7. ¿Cuál es la prueba definitiva de que la cadena de WAL está completa?

8. ¿Qué diferencia hay entre `pg_verifybackup` y `pg_checksums --check`?

9. ¿Por qué hay que medir el tiempo de cada fase y no solo el total?

---

## Sección práctica

**Ejercicio 1. Interpretar hallazgos.** Indica qué nivel lo detecta, qué significa y qué harías:

a) `pg_verifybackup: error: checksum mismatch for file "base/16384/24620"`.
b) `item order invariant violated for index "clientes_email_idx"` en la base restaurada en otro sistema operativo.
c) El mismo mensaje aparece también en producción.
d) El registro termina con `recovery ended before configured recovery target was reached`.
e) Todo es correcto, pero la última factura es de hace nueve días.
f) `pg_restore -l` funciona, pero la restauración falla al crear una extensión.

**Ejercicio 2. Preparar el entorno.** Hay que validar la copia de `db01` con un PITR a las 06:00 UTC.

a) Escribe los parámetros que aíslan el servidor restaurado y configuran la recuperación.
b) ¿Por qué montar el repositorio en modo de solo lectura?
c) El clúster tiene suscripciones lógicas y trabajos programados. ¿Qué haces y cuál es la protección principal?
d) ¿Qué cuatro hitos buscas en el registro?
e) ¿Qué obligación existe con los datos al terminar?

**Ejercicio 3. Comprobar el WAL y el contenido.** La recuperación necesita desde `000000010000000A000000FA` hasta `000000010000000B00000005`, con segmentos de 16 MB.

a) ¿Cuántos segmentos deben existir y cuánto ocupan?
b) En el archivo hay 11. ¿Qué concluyes?
c) Diseña una comprobación que compare filas e identificadores máximos con el origen.
d) La captura se hizo a las 02:00 y el objetivo es a las 06:00. ¿Qué resultado esperas? ¿Qué excepción cabe?
e) Propón otras tres comprobaciones lógicas para una base contable.

**Ejercicio 4. Medir el RTO.** Resultado de la última prueba:

| Fase | Duración |
| --- | --- |
| Transferencia y restauración | 100 min |
| Reaplicación de WAL | 60 min |
| Comprobaciones mínimas | 15 min |

El RTO acordado es de 180 minutos. El volumen crece un 4 % al mes; supón que solo afecta a la primera fase.

a) ¿Se cumple hoy? ¿Con qué margen?
b) ¿En qué mes dejará de cumplirse?
c) ¿Qué medida reduce la segunda fase? ¿Y la primera?
d) El servidor de pruebas tiene la mitad de CPU y de disco que el real. ¿Qué valor tiene la medida?
e) ¿Qué tiempos del incidente real no aparecen en la tabla?

**Ejercicio 5. Diseñar el programa de validación.** Una empresa tiene 12 clústeres, copias físicas diarias, volcados semanales y retención de un año para auditoría. Nunca ha restaurado nada.

a) Propón frecuencias por nivel y criticidad.
b) ¿Cómo seleccionas las copias que se van a probar, incluidas las antiguas?
c) Escribe el ciclo mínimo de validación de un volcado lógico.
d) Redacta la estructura del informe de validación.
e) El proceso automático lleva tres semanas fallando en silencio. ¿Qué control faltaba?
f) ¿Qué aporta un simulacro ejecutado por una persona que no escribió el procedimiento?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Solo indica que el proceso terminó: no integridad, contenido ni procedimiento. |
| T2 | Ejecución, integridad y WAL, siempre; restauración, datos, contenido, función y tiempo, periódicos; simulacro, programado. |
| T3 | Fidelidad al origen frente a corrección del contenido: copia perfecta de un índice corrupto. |
| T4 | Bytes alterados en disco; incoherencias estructurales en páginas con *checksum* válido. |
| T5 | La segunda comprueba también padres e hijos y bloquea escrituras. |
| T6 | Misma versión mayor, aislado, protegido y con recursos comparables. |
| T7 | Que la recuperación alcance el objetivo. |
| T8 | Archivos de una copia frente a su manifiesto; páginas de un clúster detenido. |
| T9 | Para saber qué fase limita y dónde actuar. |
| P1 | a) Integridad: copia no fiable, repetirla y revisar el almacenamiento. b) Datos: *collation* distinta; `REINDEX` o bibliotecas iguales. c) La corrupción está en el origen y se copia fielmente: investigar producción. d) WAL: hueco u objetivo inalcanzable. e) Completitud: origen equivocado, réplica retrasada o copia antigua. f) Restaurabilidad: falta la extensión en el destino. |
| P2 | a) `archive_mode = off`, puerto, `restore_command`, objetivo con zona, acción, `primary_conninfo` vacío y `pg_hba.conf` restrictivo. b) Un error no puede alterar el archivo de producción. c) Desactivarlos tras promover; el aislamiento de red. d) Inicio del *redo*, consistencia, objetivo alcanzado y base disponible. e) Destruirlos de forma segura: son reales. |
| P3 | a) 12; 192 MB. b) Falta uno: no se alcanza el objetivo. c) Tabla de referencia capturada en el origen y comparada tras restaurar. d) Igual o mayor; menos filas si hubo borrados legítimos. e) Saldos cuadrados, numeración sin saltos, claves huérfanas o fecha máxima. |
| P4 | a) Sí: 175 min, con 5 de margen. b) En el segundo: 179 y después 183 min. c) Copias base más frecuentes o incrementales; más velocidad, paralelismo o una réplica. d) Es orientativa, probablemente pesimista: hay que medir en un equipo comparable. e) Detección, decisión, aprovisionamiento y reconexión. |
| P5 | a) Niveles 1 a 3 en cada copia; restauración semanal o mensual según criticidad; simulacro semestral o anual. b) La reciente, otra al azar y muestreo de antiguas, en todos los clústeres. c) `pg_restore -l`, base vacía, `--exit-on-error`, `ANALYZE` y comprobaciones. d) Copia, objetivo, resultado por nivel, tiempos frente al RTO, incidencias y acciones. e) Alerta por ausencia de éxito reciente. f) Descubre pasos implícitos, accesos que faltan y dependencias de personas. |
