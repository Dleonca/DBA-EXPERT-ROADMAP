# Examen diario — Semana 46, Día 5: Split-brain

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 46, Día 5: *Split-brain*), `FUNDAMENTALS/S46D5_SPLIT_BRAIN.md`.
- **Motores involucrados:** PostgreSQL gestionado con Patroni, etcd y HAProxy.
- **Temas incluidos (nivel de prevención y respuesta):**
  - Causas de tener dos primarios.
  - Consenso, liderazgo con caducidad y *fencing*.
  - Capas de protección de Patroni y *watchdog*.
  - Consistencia frente a disponibilidad; modo *failsafe*.
  - Clústeres en dos centros de datos.
  - Detección, aislamiento, conciliación y pruebas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Montaje del clúster → Semana 46, Día 6 (no se evalúa).
  - Protección en Data Guard y RAC → Semanas 48 y 49; planes de desastre → Semana 51; teoría de sistemas distribuidos → Semana 67.
  - Patroni, etcd, HAProxy y *failover* (Semana 46, Días 1 a 4) se dan por conocidos.

---

## Sección teórica

1. ¿Qué es el *split-brain* y por qué es peor que una interrupción?

2. ¿Por qué no se puede saber con certeza si un nodo está caído o solo inaccesible?

3. ¿Cómo evita el problema un liderazgo que caduca?

4. Diferencia STONITH, *watchdog* y cercado lógico.

5. ¿Qué fallo cubre el *watchdog* que no cubre la degradación del propio agente?

6. ¿Qué elige Patroni ante una partición: consistencia o disponibilidad?

7. ¿Por qué el modo *failsafe* exige el acuerdo de todos los miembros y no solo de la mayoría?

8. ¿Cómo limita los daños `synchronous_mode_strict`?

9. ¿Por qué no se debe usar `pg_promote()` en un clúster gestionado por Patroni?

---

## Sección práctica

**Ejercicio 1. Analizar una partición.** `pg1` (primario) y `etcd1` quedan separados de `pg2`, `pg3`, `etcd2` y `etcd3`.

a) ¿Qué lado conserva el quórum?
b) ¿Qué hace Patroni en `pg1`? ¿Y en `pg2`?
c) ¿Qué ocurre primero si los tiempos son correctos?
d) Una aplicación se conecta directamente a `pg1`. ¿Qué riesgo existe y durante cuánto tiempo?
e) ¿Qué cambia si `etcd2` estuviera en el lado de `pg1`?

**Ejercicio 2. Buscar el punto débil.** Indica qué puede fallar y cómo se corrige:

a) `watchdog: off` y el agente del primario se queda colgado.
b) `ttl = 20`, `loop_wait = 10`, `retry_timeout = 15`.
c) El balanceador comprueba solo el puerto 5432.
d) Un *script* propio promueve la réplica si falla un `ping`.
e) La máquina del primario se congela 60 segundos y luego continúa.
f) `watchdog: automatic` en un servidor donde nadie cargó el módulo.

**Ejercicio 3. Responder al incidente.**

```text
pg1: PRIMARIO|6
pg2: PRIMARIO|7
pg3: replica|7
```

a) ¿Qué indica esta salida?
b) ¿Cómo confirmas quién es el líder legítimo?
c) Escribe las primeras tres acciones, en orden.
d) Un compañero quiere ejecutar `pg_rewind` en `pg1` inmediatamente. Responde.
e) ¿Cómo localizas las transacciones que solo están en `pg1`?
f) ¿Quién decide qué datos se conservan?

**Ejercicio 4. Conciliar los datos.** La divergencia duró cuatro minutos. `pg1` recibió 60 pedidos y `pg2`, 900. Ambos generaron identificadores a partir del 50.001.

a) ¿Por qué no se pueden copiar directamente los pedidos de `pg1`?
b) Propón un procedimiento de conciliación.
c) ¿Qué comprobarías en sistemas externos, como pagos o correos?
d) ¿Cuándo se puede reincorporar `pg1`?
e) ¿Qué contendrá el informe posterior?

**Ejercicio 5. Diseñar para dos centros.** Hay dos miembros de etcd en A y uno en B.

a) Se corta el enlace entre ambos. ¿Qué pasa en cada centro?
b) Cae A. ¿Qué ocurre y por qué es correcto?
c) Un operador quiere promover B manualmente. ¿Qué debe garantizar antes?
d) ¿Qué cambia con un testigo en C, en distribución 1+1+1?
e) Propón tres pruebas con su resultado esperado.
f) Define una alerta que detecte dos primarios.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Dos nodos aceptan escrituras: historias distintas que hay que conciliar a mano. |
| T2 | La falta de respuesta es igual en ambos casos. |
| T3 | Quien no renueva deja de actuar antes de que otro pueda empezar. |
| T4 | Apagado externo; reinicio propio por temporizador; retirada del tráfico. |
| T5 | Un agente colgado que no puede degradarse. |
| T6 | Consistencia: puede quedar sin primario. |
| T7 | Un miembro que no responde podría estar en otro lado con otro líder. |
| T8 | Un primario aislado no puede confirmar transacciones. |
| T9 | Crea un primario sin clave de líder, fuera del consenso. |
| P1 | a) El de `pg2` y `pg3`. b) Se degrada; adquiere la clave y se promueve. c) La degradación. d) Escrituras que se perderán, hasta que `pg1` se degrade. e) `pg1` conserva el quórum y sigue; el otro lado no promueve. |
| P2 | a) Sigue escribiendo sin control: `required`. b) 40 supera 20: ajustar tiempos. c) Envía a cualquier nodo: usar `/primary`. d) Decide sin consenso: eliminarlo. e) Breve ventana de escrituras al volver: evitar pausas, *watchdog* del hipervisor, cierre de sesiones o modo síncrono. f) Funciona sin protección y sin avisar: cargarlo y usar `required`. |
| P3 | a) *Split-brain*, con líneas temporales distintas. b) `patronictl list` o la clave del DCS. c) Aislar o detener `pg1`, conservar una copia y averiguar el punto de separación. d) No: borraría las transacciones sin analizar. e) `.history` y `pg_waldump` desde ese LSN, o comparar una copia aislada. f) El negocio, con información del DBA. |
| P4 | a) Los identificadores chocan y hay dependencias. b) Extraer, validar, asignar claves nuevas, cargar por la vía de la aplicación y verificar. c) Operaciones ya cobradas, enviadas o duplicadas. d) Tras preservar y analizar sus datos. e) Cronología, causa, datos afectados, decisiones y medidas. |
| P5 | a) A mantiene el primario; B no promueve. b) B está en minoría: evita un segundo primario. c) Que A está realmente apagado o aislado, y aceptar la posible pérdida. d) El centro que contacte con C puede continuar. e) Aislar el primario, congelar el agente y detener la mayoría de etcd; nunca dos primarios. f) Más de un nodo con `pg_is_in_recovery() = false`, o más de uno activo en escritura. |
