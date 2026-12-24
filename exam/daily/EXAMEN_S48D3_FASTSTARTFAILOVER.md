# Examen diario — Semana 48, Día 3: Fast-start failover

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 48, Día 3: *Fast-start failover*), `FUNDAMENTALS/S48D3_FAST_START_FAILOVER.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de diseño y operación):**
  - Participantes y regla de dos de tres.
  - Requisitos y propiedades de FSFO.
  - Pérdida cero y pérdida acotada.
  - Observer: ubicación y disponibilidad.
  - Primaria aislada y reincorporación automática.
  - Condiciones configurables, pruebas y mantenimiento.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Modos de protección en detalle → Semana 48, Día 4; medición del retraso → Día 5.
  - RAC → Semana 49; planes de desastre → Semana 51.
  - Broker (Semana 48, Día 2) y *split-brain* (Semana 46, Día 5) se dan por conocidos.

---

## Sección teórica

1. ¿Qué papel tiene el Observer? ¿Quién ejecuta realmente el cambio?

2. Explica la regla de dos de tres.

3. ¿Por qué se detiene una primaria aislada?

4. Compara FSFO con pérdida cero y con pérdida acotada.

5. ¿Por qué conviene un tercer sitio para el Observer?

6. ¿Qué efecto tiene reducir `FastStartFailoverThreshold`?

7. ¿Por qué un `SHUTDOWN IMMEDIATE` no provoca el cambio y un `SHUTDOWN ABORT` sí?

8. ¿Qué necesita la reincorporación automática?

9. ¿Qué riesgo introduce `ObserverOverride = TRUE`?

---

## Sección práctica

**Ejercicio 1. Predecir el resultado.** FSFO está activo, con pérdida cero y valores por defecto. La *standby* estaba sincronizada.

a) Se corta la red entre el Observer y la primaria; la *standby* la sigue viendo.
b) Cae el servidor de la primaria.
c) La primaria pierde contacto con el Observer y con la *standby*, que sí se ven entre sí.
d) Cae el único Observer. Una hora después cae la primaria.
e) Cae la *standby*. Diez minutos después cae la primaria.
f) Se ejecuta `SHUTDOWN IMMEDIATE` en la primaria.

**Ejercicio 2. Configurar.**

a) Escribe las órdenes para el objetivo mutuo, un umbral de 30 s y la activación.
b) Escribe el arranque del Observer en segundo plano, con *wallet* y registro.
c) ¿Por qué el objetivo debe ser mutuo?
d) ¿Qué debe estar activo en ambas bases para la reincorporación?
e) Escribe la comprobación. ¿Qué cuatro datos revisas?

**Ejercicio 3. Calcular la interrupción.** Umbral de 30 s, aplicación pendiente de 5 s, conversión y apertura de 10 s y reconexión de clientes de 5 s.

a) Calcula la interrupción total.
b) Con un umbral de 10 s, ¿cuánto se reduce?
c) La red sufre cortes de hasta 15 s dos veces al mes. ¿Aceptas ese umbral?
d) Propón un valor y justifica.
e) ¿Cómo podrías comprobarlo antes de activar el cambio real?

**Ejercicio 4. Analizar un incidente.**

```text
Fast-Start Failover: Enabled in Potential Data Loss Mode
  Lag Limit:      30 seconds
  Active Target:  ORCL_LIS
  Observer:       obs1 (master)
ORCL_LIS - Transport Lag: 48 seconds
```

La primaria cae en ese momento.

a) ¿Se produce el cambio automático? ¿Por qué?
b) ¿Qué decisión queda en manos de las personas?
c) Escribe la orden si deciden continuar. ¿Qué pérdida aproximada aceptan?
d) ¿Basta con subir el límite a 300 s? ¿Qué implica?
e) Propón dos mejoras que ataquen la causa.

**Ejercicio 5. Diseñar y probar.** Hay dos sitios propios, Madrid y Barcelona, y una cuenta en la nube.

a) ¿Dónde colocas los Observers? ¿Cuántos?
b) El Observer está en Madrid, junto a la primaria. ¿Qué ocurre si cae Madrid?
c) Define cuatro pruebas y su resultado esperado.
d) Escribe el procedimiento para un mantenimiento de red. ¿Qué olvido es peligroso?
e) La aplicación quiere llamar a `DBMS_DG.INITIATE_FS_FAILOVER` ante cualquier error. Responde.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Vigila y ordena; lo ejecuta el Broker. |
| T2 | Dos participantes deben coincidir en que la primaria no está disponible. |
| T3 | La *standby* puede haberse promovido: evita dos primarias. |
| T4 | Exige sincronización; admite un retraso hasta el límite fijado. |
| T5 | La caída de un sitio no debe eliminar a la vez al árbitro. |
| T6 | Cambio más rápido y más riesgo de cambios innecesarios. |
| T7 | Parada ordenada y conocida; se comporta como un fallo. |
| T8 | Flashback Database con registros suficientes y contacto con la configuración. |
| T9 | Cambiar solo por la visión del Observer aunque la primaria siga activa. |
| P1 | a) No cambia. b) Cambia tras el umbral. c) La primaria se bloquea y se detiene; la *standby* se promueve. d) No cambia: sin Observer. e) No cambia: el objetivo no está disponible. f) No cambia. |
| P2 | a) `FastStartFailoverTarget` en ambas, `FastStartFailoverThreshold = 30` y `ENABLE FAST_START FAILOVER`. b) `START OBSERVER … IN BACKGROUND` con archivo, registro e identificador. c) Para seguir protegido tras el cambio. d) Flashback Database. e) `SHOW FAST_START FAILOVER`: modo, objetivo válido, Observer y umbral. |
| P3 | a) 50 s. b) 20 s: queda en 30 s. c) No: cortes de 15 s lo activarían. d) Superior a 15 s con margen, por ejemplo 30 s. e) Modo de solo observación, si la versión lo ofrece. |
| P4 | a) No: 48 s superan el límite. b) Perder datos o recuperar la primaria. c) `FAILOVER TO ORCL_LIS`; unos 48 s. d) Permite cambios con hasta 300 s de pérdida: decide el negocio. e) Más ancho de banda, menos redo o una réplica cercana. |
| P5 | a) Maestro en la nube y otros de respaldo, hasta tres. b) Puede no haber cambio automático. c) Caída, aislamiento, corte parcial, Observer o retraso, con su resultado. d) Deshabilitar, intervenir, habilitar y comprobar; no volver a habilitarlo. e) No: solo ante condiciones graves y confirmadas. |
