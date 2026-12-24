# Examen diario — Semana 49, Día 2: Clusterware

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 49, Día 2: *Clusterware*), `FUNDAMENTALS/S49D2_CLUSTERWARE.md`.
- **Motores involucrados:** Oracle Database (Grid Infrastructure).
- **Temas incluidos (nivel de administración y diagnóstico):**
  - Latidos de red y de disco; `misscount` y `disktimeout`.
  - *Voting files* y resolución de particiones.
  - Expulsión y aislamiento de nodos.
  - OCR, OLR y sus copias.
  - Pila de procesos, recursos y arranque.
  - `crsctl`, diagnóstico y Oracle Restart.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - ASM en detalle → Semana 49, Día 3; Cache Fusion → Día 4; diseño de servicios y cambio de nodos → Día 5.
  - Arquitectura de RAC (Semana 49, Día 1) y *split-brain* (Semana 46, Día 5) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué Clusterware usa dos latidos distintos?

2. ¿Por qué el número de *voting files* es impar?

3. ¿Qué criterio decide qué nodos sobreviven a una partición?

4. ¿Por qué es necesario expulsar un nodo que parece muerto?

5. Diferencia OCR, OLR y *voting files*.

6. ¿Qué funciones tienen OHASD, OCSSD y CRSD?

7. ¿Qué diferencia hay entre `Target` y `State`?

8. ¿Qué recursos pueden reubicarse y cuáles no?

9. ¿Qué ofrece Oracle Restart en un servidor único?

---

## Sección práctica

**Ejercicio 1. Predecir el resultado.** Hay tres *voting files*, salvo que se indique otra cosa.

a) Dos nodos; se corta la red privada y ambos ven los discos.
b) Tres nodos; el nodo 1 queda aislado de los nodos 2 y 3.
c) Un nodo pierde el acceso a un *voting file*.
d) Un nodo pierde el acceso a dos *voting files* durante más de `disktimeout`.
e) Un proceso de la instancia falla, pero el nodo está sano.

**Ejercicio 2. Interpretar los recursos.**

```text
Name                 Target   State         Server     Details
ora.orcl.db  1       ONLINE   ONLINE        racnode1   Open
ora.orcl.db  2       ONLINE   OFFLINE       racnode2   Instance Shutdown
ora.orcl.erp_rw.svc  ONLINE   ONLINE        racnode1   STABLE
ora.racnode2.vip     ONLINE   ONLINE        racnode2   STABLE
ora.informes.svc     OFFLINE  OFFLINE
```

a) ¿Qué recurso necesita atención?
b) ¿Hay que preocuparse por `ora.informes.svc`?
c) ¿Ha caído el nodo `racnode2`? ¿Cómo lo deduces?
d) ¿Por qué no aparece la instancia 2 en `racnode1`?
e) Escribe tres órdenes o fuentes para seguir investigando.

**Ejercicio 3. Analizar una expulsión.**

```text
03:14:02 Network communication with node racnode2 missing for 50% of timeout interval
03:14:09 Network communication with node racnode2 missing for 75% of timeout interval
03:14:17 Node racnode2 is being evicted
03:14:19 CSSD Reconfiguration complete. Active nodes are racnode1
```

a) Con `misscount` de 30 s, ¿a qué hora aproximada se perdió el último latido?
b) ¿Qué hipótesis planteas? Da tres.
c) ¿Qué evidencia buscas para cada una?
d) ¿Por qué no es buena idea subir `misscount` a 120 s como primera respuesta?
e) ¿Qué medida de red reduciría el riesgo?

**Ejercicio 4. Proteger la configuración.**

a) Escribe las órdenes para comprobar el OCR, ver sus copias y crear una manual.
b) ¿Cuándo harías la copia manual?
c) El OCR está dañado. Describe la recuperación.
d) ¿Por qué hay que detener la pila en todos los nodos?
e) Un nodo no arranca su pila y los demás sí. ¿Qué repositorio local revisas?

**Ejercicio 5. Operar el clúster.** Hay que cambiar una tarjeta de red de `racnode1`.

a) Escribe la comprobación del estado de todos los nodos.
b) Escribe la parada y el arranque de la pila en ese nodo. ¿Con qué usuario?
c) ¿Qué diferencia hay con `crsctl stop cluster -all`?
d) ¿Qué compruebas al terminar?
e) El arranque falla: OCSSD funciona, pero CRSD no. ¿Qué dependencia revisas?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Distinguir un nodo muerto de un fallo de la red privada. |
| T2 | Siempre puede haber una mayoría clara. |
| T3 | Más nodos; en empate, el número menor, con otros criterios en versiones recientes. |
| T4 | Podría seguir escribiendo en el almacenamiento compartido. |
| T5 | Recursos del clúster; datos locales de arranque; latidos y quórum. |
| T6 | Arranca la pila; controla la pertenencia; gestiona los recursos. |
| T7 | Estado deseado y estado real. |
| T8 | VIP, SCAN y servicios; no las instancias ligadas a su nodo. |
| T9 | Reinicio y gestión automática de recursos sin clúster. |
| P1 | a) Sobrevive uno, normalmente el de número menor. b) Sobreviven 2 y 3. c) Sigue: conserva la mayoría. d) Se expulsa. e) Se intenta reiniciar la instancia, sin expulsar el nodo. |
| P2 | a) La instancia 2. b) No: se desea detenida. c) No parece: su VIP sigue en él. d) Está asignada a su nodo. e) `srvctl status database`, *alert log* de la instancia y registros de los agentes. |
| P3 | a) Hacia las 03:13:47. b) Red privada, saturación del nodo o servidor colgado. c) Errores de interfaz, métricas de CHM y registros del sistema. d) Oculta la causa y retrasa la reacción; solo con indicación de soporte. e) Interfaces privadas redundantes con HAIP o *bonding*. |
| P4 | a) `ocrcheck`, `ocrconfig -showbackup` y `ocrconfig -manualbackup`. b) Antes de cambios en el clúster. c) Parar la pila, restaurar con `ocrconfig -restore`, arrancar y comprobar. d) Es compartido: nadie debe usarlo mientras. e) OLR. |
| P5 | a) `crsctl check cluster -all`. b) `crsctl stop crs` y `crsctl start crs`, como root. c) Afecta a todos los nodos. d) Clúster, recursos, instancia, red privada y servicios. e) ASM y el acceso al OCR. |
