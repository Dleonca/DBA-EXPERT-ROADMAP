# Examen diario — Semana 47, Día 5: Switchover

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 47, Día 5: *Switchover*), `FUNDAMENTALS/S47D5_SWITCHOVER.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de planificación y ejecución):**
  - *Switchover* frente a *failover*.
  - Requisitos y verificación previa.
  - Procedimiento con SQL y funcionamiento interno.
  - Servicios por papel y conexión de los clientes.
  - Errores habituales y elementos externos.
  - *Failover* manual y reincorporación como contraste.
  - Parches con interrupción mínima y pruebas periódicas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Montaje básico → Semana 47, Día 6 (no se evalúa).
  - Broker, Fast-Start Failover y modos de protección → Semana 48; servicios en RAC → Semana 49; pruebas de desastre → Semana 51.
  - Transporte y aplicación (Semana 47, Días 3 y 4) se dan por conocidos.

---

## Sección teórica

1. Compara *switchover* y *failover* en motivo, pérdida de datos e *incarnation*.

2. ¿Qué es el marcador de fin de redo y qué garantiza?

3. ¿Qué hace `SWITCHOVER TO … VERIFY` y qué no hace?

4. ¿Por qué hacen falta *standby redo logs* en ambas bases?

5. ¿Qué ventaja tiene un servicio asociado al papel frente a una dirección fija?

6. ¿Por qué `VALID_FOR` evita cambiar parámetros tras el cambio?

7. ¿Por qué la antigua primaria necesita Flashback Database tras un *failover*?

8. ¿Cómo reduce la interrupción un parche *Standby-First*?

9. ¿Por qué conviene trabajar unos días desde el sitio secundario, y no solo cambiar y volver?

---

## Sección práctica

**Ejercicio 1. Decidir si se puede empezar.** Indica si continúas, y qué corriges:

a) `transport lag` 0 y `apply lag` 0.
b) `V$ARCHIVE_GAP` devuelve una fila.
c) `VERIFY` avisa de que la primaria no tiene *standby redo logs*.
d) La *standby* no tiene archivos temporales.
e) La *standby* tiene `SWITCHOVER_STATUS = NOT ALLOWED` y la primaria, `TO STANDBY`, en 19c.
f) La *standby* tiene un tercio de la memoria de la primaria.

**Ejercicio 2. Ejecutar el cambio.** De `ORCL_MAD` a `ORCL_BCN`.

a) Escribe el procedimiento completo con SQL e indica dónde se ejecuta cada orden.
b) ¿Qué ocurre con las sesiones de usuario?
c) Escribe la comprobación final en ambas bases.
d) ¿Cómo confirmas que el redo viaja ahora en sentido contrario?
e) El proceso falla a mitad. ¿Qué consultas y qué no debes hacer?

**Ejercicio 3. Resolver los clientes.** Tras el cambio, la mitad de las aplicaciones no conecta.

a) Unas usan `HOST=db-mad` y el servicio `ORCL_MAD`. Explica el fallo.
b) Escribe un descriptor que funcione antes y después.
c) ¿Cómo se consigue que `erp_rw` solo exista en la primaria?
d) Un proceso externo se ejecuta dos veces, una en cada sitio. Escribe una protección.
e) Enumera cinco elementos externos que revisarías.

**Ejercicio 4. Afrontar un *failover*.** `ORCL_MAD` se pierde a las 14:00. `ORCL_BCN` tenía `transport lag` de 25 s y `apply finish time` de 90 s.

a) ¿Cuántos datos se pierden, como máximo aproximado?
b) ¿Cuánto añade la aplicación pendiente a la interrupción?
c) Escribe las órdenes.
d) A las 18:00 vuelve `ORCL_MAD`. ¿Por qué no puede abrirse como primaria?
e) Escribe su reincorporación. ¿De dónde sale el SCN?
f) No tenía Flashback. ¿Qué queda por hacer?

**Ejercicio 5. Planificar una ventana.** Hay que aplicar un parche certificado como *Standby-First*. El negocio admite dos cortes de cinco minutos.

a) Ordena los pasos, con la vuelta al sitio original.
b) ¿Cuántos cortes hay y cuándo?
c) ¿En qué momento se ejecuta la parte SQL del parche?
d) Define dos criterios para cancelar.
e) Redacta el aviso al negocio en tres frases.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Planificado, sin pérdida y sin nueva; por fallo, posible pérdida y nueva. |
| T2 | Indica que no habrá más redo: la *standby* termina en el mismo estado. |
| T3 | Comprueba y avisa; no cambia papeles ni corrige. |
| T4 | Cada una será *standby* en algún momento. |
| T5 | El servicio sigue a la primaria, esté donde esté. |
| T6 | Cada destino se activa solo según el papel actual. |
| T7 | Debe retroceder al punto en que las historias se separaron. |
| T8 | Se parchea cada sitio como *standby*; solo se corta al cambiar. |
| T9 | Se validan capacidad, tareas, copias, integraciones y personas en uso real. |
| P1 | a) Continuar. b) Parar y resolver el hueco. c) Crearlos antes. d) Añadirlos. e) Normal: se inicia desde la primaria. f) No sin valorar la capacidad. |
| P2 | a) `VERIFY` y `SWITCHOVER TO` en `ORCL_MAD`; `OPEN` en `ORCL_BCN`; montar `ORCL_MAD` y aplicar. b) Se desconectan. c) Papel y modo en `V$DATABASE`. d) Destino válido en la nueva primaria y retrasos en la nueva *standby*. e) *Alert logs* de ambas; no abrir ni forzar un *failover* sin conocer el estado. |
| P3 | a) Apuntan a un sitio y servicio fijos. b) Dos direcciones, `FAILOVER=ON`, tiempos cortos y servicio `erp_rw`. c) `srvctl add service … -role PRIMARY` en ambas. d) Comprobar `DATABASE_ROLE = 'PRIMARY'`. e) Tareas, copias, supervisión, enlaces, *keystore* o integraciones. |
| P4 | a) Unos 25 s de transacciones. b) Unos 90 s. c) Cancelar, `FAILOVER TO ORCL_BCN` y `OPEN`. d) Hay otra primaria con nueva historia. e) `FLASHBACK DATABASE TO SCN`, convertir, montar y aplicar; `STANDBY_BECAME_PRIMARY_SCN` en la nueva primaria. f) Reconstruirla. |
| P5 | a) Parchear la *standby*, cambiar, parchear la antigua primaria, parte SQL y volver. b) Dos: uno en cada cambio. c) Cuando ambos sitios tengan el parche, en la primaria. d) Retraso, huecos o fallo del parche o de la verificación. e) Fecha, efecto y duración, y contacto o plan de vuelta. |
