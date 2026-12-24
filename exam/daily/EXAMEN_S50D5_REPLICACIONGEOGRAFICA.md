# Examen diario — Semana 50, Día 5: Replicación geográfica

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 50, Día 5: *Replicación geográfica*), `FUNDAMENTALS/S50D5_REPLICACION_GEOGRAFICA.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de diseño y procedimiento):**
  - Distancia, latencia y modo de replicación.
  - Patrones entre zonas y regiones.
  - *Standby cluster* de Patroni.
  - Decisión manual o automática.
  - Promoción, aislamiento, redirección y vuelta.
  - Ancho de banda y pérdida potencial.
  - Repositorios remotos y residencia de datos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Prueba de disponibilidad → Semana 50, Día 6 (no se evalúa).
  - Planes de desastre, inmutabilidad y simulacros completos → Semana 51; nube → Semanas 61 y 62; bases distribuidas → Semana 67.
  - Replicación (Semanas 44 y 45) y Patroni (Semana 46) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué no suele usarse replicación síncrona entre regiones lejanas?

2. Compara un despliegue en tres zonas cercanas y otro en dos regiones.

3. ¿Qué es un *standby leader* y de quién recibe los cambios?

4. ¿Por qué cada región tiene su propio etcd en un *standby cluster*?

5. ¿Por qué el cambio entre regiones suele requerir una decisión humana?

6. ¿Qué es el aislamiento del sitio original y qué ocurre si se olvida?

7. ¿Qué aporta un repositorio remoto si ya existe una réplica remota?

8. ¿Por qué el *failback* debe ser una operación planificada?

9. ¿Por qué recuperar la base no basta para recuperar el servicio?

---

## Sección práctica

**Ejercicio 1. Elegir el patrón.** Propón uno e indica pérdida y tiempo aproximados:

a) Pérdida cero ante la caída de una zona, con 1 ms entre zonas.
b) Pérdida de una región; se aceptan segundos de datos y 30 minutos de parada.
c) Archivo interno; se aceptan horas de parada y poco presupuesto.
d) Lecturas rápidas para usuarios de otro continente.
e) Escrituras simultáneas en dos regiones sobre los mismos clientes. ¿Qué respondes?

**Ejercicio 2. Calcular la latencia.** Un proceso hace 5.000 `COMMIT` en serie. La escritura local tarda 1 ms. Para simplificar, suma la ida y vuelta a la escritura local.

a) Calcula la duración con replicación asíncrona.
b) Calcula la duración con una réplica síncrona a 2 ms de ida y vuelta.
c) Calcula la duración con una réplica síncrona a 90 ms.
d) ¿Cambia la conclusión si hay 200 sesiones simultáneas? Explica.
e) ¿Qué configuración propones entre continentes?

**Ejercicio 3. Dimensionar el enlace.** El enlace transporta 25 MB/s. Cada noche se generan 60 MB/s de WAL durante 20 minutos; después, 5 MB/s.

a) Calcula el WAL pendiente al terminar el pico.
b) Si la región cae en ese momento, ¿cuántos minutos de cambios se pierden aproximadamente?
c) ¿Cuánto tarda en ponerse al día?
d) El objetivo es perder menos de 1 minuto. ¿Se cumple siempre? Propón dos medidas.
e) ¿Qué riesgo tiene el *slot* `dr_region_b` si el enlace se corta dos días?

**Ejercicio 4. Ejecutar la recuperación.** La región A no responde. El clúster `pg-erp-dr` está en B.

a) Ordena: redirigir, promover, declarar el desastre, aislar A, verificar la aplicación, estimar la pérdida, restablecer copias.
b) ¿Qué evidencias pides antes de declarar el desastre?
c) Escribe la orden de promoción y la comprobación.
d) ¿Cómo sabes que la promoción ha funcionado?
e) A vuelve a las seis horas y su primario arranca solo. ¿Qué peligro hay y cómo debió evitarse?
f) Describe la vuelta a A.

**Ejercicio 5. Revisar el diseño.** «Un solo etcd: dos miembros en A y uno en B. Cambio automático entre regiones. Copias solo en A. B tiene la mitad de capacidad. El DNS tiene un TTL de 24 horas».

a) ¿Qué ocurre con etcd si cae A?
b) ¿Qué peligro añade el cambio automático?
c) Señala los problemas de copias, capacidad y DNS.
d) Propón un diseño corregido.
e) Legal exige que los datos de clientes de la UE no salgan de ella. ¿Qué cambia? ¿Qué técnica permite copiar solo una parte?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Cada `COMMIT` espera al menos una ida y vuelta. |
| T2 | Síncrono y automático ante una zona; asíncrono y decidido ante una región. |
| T3 | Líder local del clúster remoto; recibe del clúster principal y reenvía. |
| T4 | Funciona sin la otra región y evita promociones por un corte de red. |
| T5 | Hay que confirmar la pérdida del sitio y aceptar la pérdida de datos. |
| T6 | Impedir que vuelva a aceptar escrituras; dos primarios. |
| T7 | Recuperar un punto anterior o reconstruir si la réplica se daña. |
| T8 | Hay que reconstruir, sincronizar y cortar en una ventana sin urgencia. |
| T9 | También se necesitan aplicación, identidad, secretos, DNS y acceso. |
| P1 | a) Tres zonas con réplica síncrona: 0 y menos de un minuto. b) *Standby cluster* asíncrono: segundos y minutos. c) Copias y WAL remotos: último WAL y horas. d) Réplicas de lectura locales, con retraso. e) Evitarlo o repartir la escritura: hay conflictos. |
| P2 | a) 5 s. b) 15 s. c) 455 s ≈ 7,6 min. d) Cada sesión sigue esperando; el total mejora por el paralelismo. e) Síncrona dentro de la región y asíncrona entre continentes. |
| P3 | a) 35 × 1.200 = 42.000 MB ≈ 42 GB. b) 42.000 / 60 = 700 s ≈ 12 min. c) 42.000 / 20 = 2.100 s = 35 min. d) No por la noche: más enlace, compresión o menos WAL en la carga. e) Retiene WAL y puede llenar el disco de A: límite y alerta. |
| P4 | a) Declarar, estimar, aislar, promover, redirigir, verificar y restablecer. b) Varias fuentes independientes, proveedor y tiempo previsto. c) `patronictl edit-config … standby_cluster=null` y `patronictl list`. d) Líder, nueva *timeline*, réplica conectada y escritura de prueba. e) Dos primarios; cortar rutas y arranque de A. f) Reconstruir A como *standby cluster*, ponerla al día y cambiar en una ventana. |
| P5 | a) Se pierde el quórum en B. b) Un corte de red puede causar dos primarios sin árbitro y aislamiento. c) Se pierden con el sitio; B se satura; los clientes tardan horas en cambiar. d) Un etcd por región, decisión autorizada, copia remota, capacidad suficiente y TTL bajo. e) La región de recuperación debe estar en la UE; publicación lógica con filtro de filas. |
