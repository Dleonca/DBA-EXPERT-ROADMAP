# Examen diario — Semana 48, Día 4: Protection modes

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 48, Día 4: *Protection modes*), `FUNDAMENTALS/S48D4_PROTECTION_MODES.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de decisión y diagnóstico):**
  - Maximum Performance, Maximum Availability y Maximum Protection.
  - Modo configurado y nivel efectivo.
  - Transporte exigido y Fast Sync.
  - Configuración con SQL y con el Broker.
  - Degradación y recuperación de la protección.
  - Coste en latencia y relación con FSFO.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Medición detallada del retraso → Semana 48, Día 5.
  - RAC → Semana 49; definición formal de RPO y RTO → Semana 51.
  - Transporte (Semana 47, Día 3), Broker y FSFO (Semana 48, Días 2 y 3) se dan por conocidos.

---

## Sección teórica

1. Compara los tres modos cuando la única *standby* deja de responder.

2. ¿Por qué Maximum Availability no garantiza pérdida cero en todo momento?

3. Diferencia `PROTECTION_MODE` y `PROTECTION_LEVEL`.

4. ¿Qué riesgo residual tiene Fast Sync?

5. ¿Por qué Maximum Protection necesita dos *standbys* síncronas en la práctica?

6. ¿Qué función cumple `NET_TIMEOUT` en Maximum Availability?

7. ¿Por qué el Broker puede rechazar un cambio de modo?

8. ¿Cómo influye el modo en Fast-Start Failover?

9. ¿Por qué la configuración debe ser simétrica en ambos miembros?

---

## Sección práctica

**Ejercicio 1. Elegir el modo.** Indica modo, transporte y topología:

a) Tienda en línea; puede perder unos segundos; *standby* a 1.200 km.
b) Sistema de pedidos; sin pérdida ante la caída de la primaria, pero debe seguir vendiendo si cae la *standby*; enlace de 1 ms.
c) Registro legal; es preferible parar antes que perder una operación.
d) Pérdida cero con la réplica a 900 km y sin pagar esa latencia.
e) Base de pruebas con una *standby*.

**Ejercicio 2. Calcular el coste.** La escritura local tarda 0,8 ms y la remota, 0,7 ms. La ida y vuelta es de 1,5 ms.

a) Calcula el tiempo de un `COMMIT` con `ASYNC`, Fast Sync y `SYNC AFFIRM`.
b) Un proceso hace 100.000 `COMMIT` en serie. ¿Cuánto tarda la confirmación en cada caso?
c) ¿Cómo reducirías ese tiempo sin cambiar el modo?
d) Con una ida y vuelta de 20 ms, ¿cuánto importa elegir Fast Sync?
e) ¿Qué evento comparas antes y después?

**Ejercicio 3. Diagnosticar.**

```text
PROTECTION_MODE       PROTECTION_LEVEL
MAXIMUM AVAILABILITY  RESYNCHRONIZATION
```

a) ¿Sigue funcionando la primaria?
b) ¿Qué ocurre con los datos si se pierde ahora?
c) ¿Puede actuar FSFO con pérdida cero?
d) ¿Qué vistas consultas y en qué orden?
e) ¿Hay que ejecutar algo para volver al nivel normal cuando se recupere el destino?
f) Define la alerta: condición, urgencia y mensaje.

**Ejercicio 4. Configurar con el Broker.** Primaria `ORCL_MAD`, local `ORCL_MAD2` y remota `ORCL_LIS`.

a) Escribe las propiedades para Fast Sync local y transporte asíncrono remoto.
b) Escribe el cambio a Maximum Availability.
c) ¿Por qué se configura también `ORCL_MAD`?
d) Se intenta Maximum Protection y aparece `ORA-16627`. Explica la causa.
e) ¿Qué cambiarías y qué añadirías antes de repetirlo?

**Ejercicio 5. Resolver una situación crítica.** Una base en Maximum Protection tiene una sola *standby* síncrona. Se avería y la primaria se detiene.

a) ¿Es un error de Oracle? Justifica.
b) ¿Qué dos opciones hay para volver al servicio?
c) ¿Quién debe decidir y qué riesgo acepta?
d) Escribe la orden SQL para pasar a Maximum Availability.
e) Propón un diseño que evite repetirlo.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Sigue igual; sigue tras el tiempo límite, sin protección; se detiene. |
| T2 | Si la *standby* no responde, confirma sin ella. |
| T3 | Lo configurado; lo que se cumple ahora. |
| T4 | Perder ambas antes de que la *standby* escriba en disco. |
| T5 | Con una sola, su fallo detiene la primaria. |
| T6 | Limita la espera antes de continuar sin ese destino. |
| T7 | Ningún miembro tiene el transporte que exige el modo. |
| T8 | Exige sincronización; o permite pérdida hasta un límite. |
| T9 | Tras cambiar de papel, la nueva primaria debe poder cumplir el modo. |
| P1 | a) Performance, `ASYNC`, remota. b) Availability, `SYNC` o Fast Sync, local. c) Protection, `SYNC AFFIRM`, dos síncronas. d) Availability con Far Sync cercana. e) Performance, `ASYNC`. |
| P2 | a) 0,8; 1,5; 2,2 ms. b) 80, 150 y 220 s. c) Agrupar cambios por `COMMIT`. d) Poco: 20 frente a 20,7 ms. e) `log file sync`. |
| P3 | a) Sí. b) Puede perderse lo no recibido. c) No: el objetivo no está sincronizado. d) `V$ARCHIVE_DEST_STATUS`, *alert log*, retraso y huecos. e) No: vuelve solo al sincronizarse. f) Modo distinto del nivel, inmediata, con destino y efecto. |
| P4 | a) `LogXptMode` en `FASTSYNC` para las locales y `ASYNC` para Lisboa. b) `EDIT CONFIGURATION SET PROTECTION MODE AS MaxAvailability`. c) Será *standby* tras un cambio. d) Fast Sync no cumple `SYNC AFFIRM`. e) Usar `SYNC` y añadir otra *standby* síncrona. |
| P5 | a) No: es lo que promete el modo. b) Recuperar una *standby* síncrona o bajar el modo. c) El responsable del negocio; posible pérdida mientras no haya réplica. d) `ALTER DATABASE SET STANDBY DATABASE TO MAXIMIZE AVAILABILITY`. e) Dos síncronas en ubicaciones independientes. |
