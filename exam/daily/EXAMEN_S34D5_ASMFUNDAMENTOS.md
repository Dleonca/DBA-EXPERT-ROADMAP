# Examen diario — Semana 34, Día 5: ASM fundamentos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 34, Día 5: *ASM fundamentos*), `FUNDAMENTALS/S34D5_ASM_FUNDAMENTOS.md`.
- **Motores involucrados:** Oracle Database con ASM (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de fundamentos internos):**
  - Instancia ASM, procesos y relación con la base de datos.
  - Discos, grupos de discos y grupos de fallo.
  - Unidades de asignación, extensiones y reparto.
  - Redundancia y discos socios.
  - Reequilibrado; resincronización rápida.
  - Metadatos, atributos y compatibilidad; descubrimiento de discos.
  - *Flex ASM*, ADVM y ACFS (visión general).
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Benchmarking de almacenamiento → Semana 38; planificación de capacidad → Semana 39.
  - Copias de seguridad → Semana 42; RAC y Grid Infrastructure en profundidad → Semana 49.
  - Uso de `USABLE_FILE_MB` a nivel operativo (Semana 25, Día 3) se da por conocido.
  - No se evalúan `kfed` ni `amdu`, reservados a Soporte.

---

## Sección teórica

1. ¿Qué es una instancia ASM y en qué se diferencia de una instancia de base de datos?

2. ¿Por qué se dice que ASM no está en el camino de la E/S? ¿Cuándo interviene?

3. ¿Qué es un grupo de fallo y por qué debe reflejar la infraestructura real?

4. ¿Qué son la unidad de asignación y las extensiones variables, y qué problema resuelven estas últimas?

5. Compara redundancia externa, normal y alta: copias, protección y uso.

6. ¿Qué son los discos socios y qué riesgo reducen?

7. ¿Qué hace el reequilibrado, cuándo se lanza y qué controla la potencia?

8. ¿Qué diferencia hay entre un disco `OFFLINE` que vuelve a tiempo y uno que supera `DISK_REPAIR_TIME`?

9. ¿Por qué hay que ser prudente al aumentar `compatible.asm` y `compatible.rdbms`?

---

## Sección práctica

**Ejercicio 1. Localizar un bloque.** Un archivo de datos usa bloques de 8 KB y está en un grupo con AU de 4 MB (extensiones de una AU). Se necesita el bloque 10.000.

a) Calcula su posición en el archivo, en MB.
b) ¿En qué extensión lógica está (numerando desde 0) y con qué desplazamiento?
c) ¿De dónde obtiene la base la correspondencia con disco y AU?
d) El grupo tiene redundancia normal y la lectura devuelve un error. ¿Qué ocurre?
e) ¿Cuántas escrituras físicas genera modificar ese bloque? ¿Quién las hace?

**Ejercicio 2. Calcular capacidad.** `DATA` tiene 12 discos de 2 TB, redundancia normal, en tres grupos de fallo de 4 discos (uno por servidor de almacenamiento). `FREE_MB` equivale a 14 TB y `REQUIRED_MIRROR_FREE_MB`, a 8 TB.

a) Calcula `USABLE_FILE_MB` en TB.
b) ¿Por qué se reserva precisamente ese espacio?
c) ¿Cuántos TB de datos se almacenan ahora, sin contar las copias?
d) ¿Qué significa que `USABLE_FILE_MB` llegue a ser negativo? ¿Se detiene la base?
e) ¿Qué ocurriría si cada disco se hubiera dejado como su propio grupo de fallo y fallara un servidor?

**Ejercicio 3. Ampliar en línea.** Hay que añadir cuatro discos y retirar dos antiguos en `DATA`, sin parar las bases.

a) Enumera los pasos previos a tocar ASM.
b) ¿Qué estado de cabecera debe tener un disco nuevo? ¿Qué harías si aparece `MEMBER` o `FOREIGN`?
c) Escribe la sentencia y justifica que sea una sola.
d) ¿Cuándo puede desconectarse físicamente un disco retirado?
e) ¿Cómo sigues el avance y qué harías si la latencia de la aplicación se dispara?

**Ejercicio 4. Fallo de una controladora.** A las 03:00 un grupo de fallo completo de `DATA` (redundancia normal) queda fuera de línea. A las 05:00 se repone la controladora.

a) ¿Se detienen las bases? ¿De dónde leen?
b) ¿Qué hace el proceso MARK durante esas dos horas?
c) ¿Qué ejecutas a las 05:00 y cuánto trabajo implica?
d) ¿Qué habría pasado si la reparación tardara más que el tiempo configurado?
e) ¿Qué riesgo existe entre las 03:00 y las 05:00?
f) ¿Cómo cambiaría todo con redundancia externa?

**Ejercicio 5. Criticar diseños.** Señala el error y corrígelo:

a) Redundancia normal con dos grupos de fallo cuyos discos provienen de la misma cabina.
b) Un grupo con discos de 1 TB y de 8 TB, unos mecánicos y otros NVMe.
c) Catorce grupos de discos, uno por aplicación.
d) Un administrador del SO formatea `/dev/sdx` "porque no estaba montado".
e) `REBALANCE POWER 1024` a las 11:00 en producción.
f) "Con redundancia alta ya no necesitamos copias de seguridad."

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Instancia especial, sin base ni diccionario, que monta grupos de discos y gestiona sus metadatos. |
| T2 | La base obtiene el mapa de extensiones y accede directamente a los discos. Interviene al abrir, crear, ampliar o reequilibrar. |
| T3 | Discos que pueden fallar a la vez; las copias van a grupos distintos. Si no es real, un solo fallo puede perder ambas. |
| T4 | Unidad mínima de espacio en disco; en archivos enormes, extensiones de varias AU que acortan el mapa. |
| T5 | Una copia, protegida por la cabina; dos, tolera un grupo de fallo; tres, tolera dos. |
| T6 | Conjunto limitado de discos que comparten copias: un doble fallo solo pierde datos si son socios. |
| T7 | Mueve extensiones para repartirlas según el tamaño, tras cambios de discos. Velocidad frente a E/S. |
| T8 | Copia solo lo cambiado; se elimina del grupo y se reconstruye la redundancia por completo. |
| T9 | No puede reducirse: impediría usar software o bases de versiones anteriores. |
| P1 | a) 78,125 MB. b) Extensión 19, desplazamiento de 2,125 MB. c) Del mapa de extensiones en su SGA. d) Lee la copia secundaria y repara la primaria. e) Dos, una por copia: la propia base. |
| P2 | a) (14 − 8) / 2 = 3 TB. b) Para reconstruir las copias al perder un grupo de fallo (4 × 2 TB). c) (24 − 14) / 2 = 5 TB. d) No podría restaurarse la redundancia tras un fallo; la base sigue funcionando mientras quede espacio. e) Ambas copias podrían estar en el mismo servidor: pérdida de datos. |
| P3 | a) Presentar los discos a todos los nodos, permisos, nombres persistentes, mismo tamaño y rendimiento. b) `CANDIDATE` o `PROVISIONED`; detenerse y averiguar a quién pertenece. c) `ALTER DISKGROUP data ADD DISK … DROP DISK … REBALANCE POWER n`: un solo reequilibrado. d) Al terminar, cuando ya no figure en el grupo (no en `DROPPING`). e) `V$ASM_OPERATION`; bajar la potencia. |
| P4 | a) No: de las otras copias. b) Anota las extensiones que cambian. c) `ONLINE` de los discos del grupo de fallo: solo se copian los cambios. d) Se eliminan del grupo y se reequilibra todo, si hay espacio. e) Los datos afectados tienen una sola copia: otro fallo provocaría pérdida o el desmontaje. f) La pérdida de discos desmonta el grupo: la protección debe darla la cabina. |
| P5 | a) Dominio de fallo común: cabinas distintas. b) Reparto y rendimiento desiguales: separar por tipo y tamaño. c) Menos reparto y espacio aislado: `+DATA` y `+RECO`. d) Destruye un disco de ASM: identificar discos y protegerlos con nombres, permisos o AFD. e) Compite con la producción: potencia moderada y horario adecuado. f) No protege de borrados, corrupción lógica ni desastres. |
