# Examen diario — Semana 49, Día 5: Servicios y nodos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 49, Día 5: *Servicios y nodos*), `FUNDAMENTALS/S49D5_SERVICIOS_Y_NODOS.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de diseño y operación):**
  - Servicios: instancias preferidas y disponibles, papel y política.
  - Balanceo de conexiones y en ejecución.
  - FAN, TAF, Transaction Guard y Application Continuity.
  - Drenaje y mantenimiento por nodos.
  - Alta y baja de nodos.
  - Prioridad y supervisión por servicio.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Ejercicio de arquitectura RAC → Semana 49, Día 6 (no se evalúa).
  - Alta disponibilidad de PostgreSQL → Semana 50; planes de desastre → Semana 51; automatización → Semanas 53 a 56.
  - Clusterware y Cache Fusion (Semana 49, Días 2 y 4) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué conviene un servicio por cada carga y no el servicio por defecto?

2. Diferencia instancias preferidas y disponibles.

3. ¿Por qué un servicio no vuelve solo a su instancia preferida?

4. Compara `-clbgoal SHORT` y `LONG`. ¿Cuál usarías con un *pool* de conexiones persistentes?

5. ¿Qué ventaja tiene FAN sobre esperar un tiempo límite de red?

6. ¿Qué problema resuelve Transaction Guard?

7. ¿Qué diferencia hay entre TAF con `SELECT` y Application Continuity?

8. ¿Qué consigue el drenaje en un mantenimiento?

9. ¿Por qué hay que dimensionar para N−1 nodos?

---

## Sección práctica

**Ejercicio 1. Crear servicios.** RAC con `ORCL1` y `ORCL2`.

a) Crea `contab`, preferida en `ORCL1` y disponible en `ORCL2`, solo cuando la base sea primaria.
b) Añade drenaje de 120 segundos y continuidad de transacciones.
c) Crea `ecommerce` con la afinidad contraria.
d) Escribe el arranque y la comprobación.
e) ¿Por qué no usar el parámetro `SERVICE_NAMES`?

**Ejercicio 2. Seguir una conexión y un fallo.**

a) Describe el recorrido desde el nombre SCAN hasta la sesión.
b) `ORCL1` cae. ¿Qué ocurre con `contab`?
c) Una aplicación sin FAN tarda 10 minutos en reaccionar. Explica por qué y corrígelo.
d) Un pago se envió justo antes de la caída y la aplicación recibió un error. ¿Es seguro repetirlo? ¿Qué necesita?
e) `ORCL1` vuelve. Escribe la orden que devuelve el servicio. ¿Cuándo la ejecutas?

**Ejercicio 3. Planificar un parche.** Hay que aplicar un parche compatible con aplicación por nodos, sin parar el servicio.

a) Escribe los pasos para `racnode1`.
b) ¿Qué ocurre con las sesiones que siguen activas al terminar el drenaje?
c) Hay un informe de 40 minutos y el drenaje es de 2. Propón dos soluciones.
d) ¿Qué compruebas antes de pasar a `racnode2`?
e) ¿Qué ventaja ofrece instalar en un Oracle Home nuevo?

**Ejercicio 4. Comprobar la capacidad.** Tres nodos de 24 núcleos. `ecommerce` usa 14 en `ORCL1`, `contab` 10 en `ORCL2` e `informes` 12 en `ORCL3`.

a) Calcula el uso total y el porcentaje.
b) Cae `ORCL1` y `ecommerce` pasa a `ORCL2`. ¿Qué uso tiene ese nodo?
c) Cae `ORCL1` y `ecommerce` pasa a `ORCL3`. ¿Cabe?
d) ¿Qué instancia pondrías como disponible? ¿Qué añadirías para proteger `ecommerce`?
e) Escribe una consulta del número de sesiones por instancia y servicio.

**Ejercicio 5. Añadir y retirar nodos.** Se incorpora `racnode4`.

a) Ordena: añadir instancia, verificar con `cluvfy`, ampliar la infraestructura Grid, ajustar servicios, preparar el servidor, ampliar el Oracle Home.
b) ¿Qué necesita la nueva instancia dentro de la base?
c) Existe una *standby* de Data Guard. ¿Qué hay que añadir en ella?
d) El nodo está activo, pero no recibe conexiones de `ecommerce`. ¿Por qué? Escribe la corrección.
e) Enumera los pasos para retirar un nodo.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Permite ubicar, medir, priorizar y trasladar cada carga. |
| T2 | Funcionamiento normal; destino si falla la primera. |
| T3 | Para no provocar otra interrupción; se decide cuándo. |
| T4 | Según carga o según sesiones; `LONG`. |
| T5 | Avisa enseguida y el *pool* descarta las conexiones afectadas. |
| T6 | Saber si el último `COMMIT` se completó y evitar duplicados. |
| T7 | Reanuda consultas; repite también las llamadas en curso, incluidas transacciones. |
| T8 | Cerrar conexiones en momentos seguros, sin errores. |
| T9 | El resto debe soportar la carga durante un fallo o mantenimiento. |
| P1 | a) `srvctl add service … -preferred ORCL1 -available ORCL2 -role PRIMARY`. b) `-drain_timeout 120 -failovertype TRANSACTION -commit_outcome TRUE`. c) Preferida `ORCL2`, disponible `ORCL1`. d) `srvctl start service` y `srvctl status service`. e) Clusterware debe gestionarlos como recursos. |
| P2 | a) DNS, SCAN *listener*, *listener* local e instancia. b) Se inicia en `ORCL2`. c) Espera tiempos de TCP: FAN con un *pool* compatible y tiempos cortos. d) No sin saber el resultado: Transaction Guard. e) `srvctl relocate service`; en un momento tranquilo. |
| P3 | a) Drenar y detener la instancia, parar la pila, aplicar, arrancar y devolver servicios. b) Se cierran; con continuidad, se repiten si es posible. c) Mover el informe antes o programarlo fuera; o ampliar el drenaje. d) Clúster, instancia, servicios, parche y aplicación. e) Menos tiempo de parada y vuelta atrás sencilla. |
| P4 | a) 36 de 72: 50 %. b) 24 de 24: 100 %, sin margen. c) No: 26 de 24. d) `ORCL2`, limitando `contab` con Resource Manager, o ambas con reparto; más margen. e) `GV$SESSION` con `GROUP BY inst_id, service_name`. |
| P5 | a) Preparar, verificar, Grid, Oracle Home, instancia y servicios. b) Hilo de redo, undo y parámetros propios. c) *Standby redo logs* para el nuevo hilo. d) No figura en el servicio: `srvctl modify service … -modifyconfig` y arrancarlo allí. e) Mover servicios, eliminar instancia, software y nodo, y verificar. |
