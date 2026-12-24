# Examen diario — Semana 68, Día 2: Multi-region

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 68, Día 2: *Multi-region*), `FUNDAMENTALS/S68D2_MULTI_REGION.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de elección y diseño):**
  - Preguntas que definen la arquitectura.
  - Cinco patrones multirregión.
  - Enrutamiento global.
  - Conmutación y vuelta entre regiones.
  - Datos globales y regionales.
  - Conflictos, identificadores y pruebas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Latencia en detalle → Semana 68, Día 3; quorum → Día 4; consenso por dentro → Día 5.
  - Costes → Semana 71; cumplimiento → Semana 72.
  - Replicación lógica (Semana 45), Data Guard (Semanas 47 y 48), DR (Semana 51), Aurora (Semana 61), consistencia y sharding (Semana 67) y replicación geográfica (Semana 68, Día 1) se dan por conocidos.

---

## Sección teórica

1. ¿Qué tres cosas no se pueden tener a la vez para un mismo dato entre regiones?

2. ¿Qué diferencia hay entre activo–pasivo y lecturas globales?

3. ¿Qué es una «región propietaria» del dato?

4. ¿Por qué el activo–activo multilíder es tan delicado?

5. ¿Qué ofrece el consenso entre regiones y qué cuesta?

6. ¿Por qué la conmutación regional suele decidirla una persona?

7. ¿Qué diferencia hay entre *switchover* y *failover* regional?

8. ¿Qué limitación tiene el DNS para redirigir usuarios?

9. ¿Por qué hay que ensayar también la vuelta a la región original?

---

## Sección práctica

**Ejercicio 1. Elegir el patrón.** Justifica:

a) Empresa española que solo quiere sobrevivir a la pérdida de su región
b) Portal de noticias con lectores en tres continentes y redacción en Madrid
c) Tienda con clientes de la UE y EE. UU., cuyos datos deben quedarse en su región
d) Saldo de tarjetas regalo usable en cualquier región y sin perder datos
e) Preferencias de usuario editables en cualquier región, con conflictos muy raros

**Ejercicio 2. Diseñar una tienda mundial.** Clasifica cada dato, indica dónde se escribe y cómo llega a las demás regiones:

a) Pedidos
b) Catálogo y precios
c) Inventario de cada almacén
d) Informe de ventas mundial
e) Un cliente se muda de la UE a EE. UU. Escribe los pasos para mover sus datos.

**Ejercicio 3. Configurar activo–activo en PostgreSQL 16.** Dos regiones comparten `preferencias_usuario`.

a) Escribe la publicación y la suscripción de una región.
b) ¿Qué evita `origin = none`?
c) Ambas insertan la misma clave. ¿Qué ocurre con la suscripción?
d) ¿Cómo generas claves sin chocar?
e) Se añade una columna en una región. ¿Llega sola a la otra?

**Ejercicio 4. Conducir una pérdida de región.** Madrid no responde. Frankfurt tiene una copia con 12 segundos de retraso.

a) ¿Cómo distingues una caída de un corte de red?
b) Ordena: promover, aislar Madrid, redirigir, decidir, revisar pérdida, reconstruir.
c) ¿Qué puede pasar si no se aísla Madrid?
d) ¿Cuántos segundos de cambios se pueden perder? ¿Qué haces con ellos al recuperar Madrid?
e) Las aplicaciones siguen yendo a Madrid 10 minutos después. Da dos causas.

**Ejercicio 5. Revisar decisiones.**

a) La región pasiva tiene el 30 % de la capacidad. ¿Qué ocurrirá?
b) Frankfurt se promovió bien, pero la aplicación no arranca porque los secretos están en Madrid. ¿Qué se revisa?
c) Se propone consenso mundial para 5.000 pedidos por segundo que hoy se confirman en 3 ms. Responde.
d) Los backups de la UE se copian a EE. UU. ¿Qué problema puede haber?
e) Un usuario remoto guarda un dato y no lo ve al leer su réplica local. Propón una solución en PostgreSQL y otra en Oracle.
f) Define una prueba trimestral y sus medidas.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Escritura local rápida, RPO 0 y ausencia de conflictos. |
| T2 | Espera sin servir; réplicas que atienden lecturas locales. |
| T3 | La única que escribe ese dato. |
| T4 | Dos cambios pueden chocar y perderse. |
| T5 | RPO 0 y cambio automático; confirmación más lenta. |
| T6 | Un cambio innecesario puede perder datos o crear dos primarios. |
| T7 | Planificado y sin pérdida; urgente y con posible pérdida. |
| T8 | Los clientes guardan la respuesta anterior. |
| T9 | Es otra operación con riesgo de pérdida. |
| P1 | a) Activo–pasivo. b) Lecturas globales. c) Región propietaria. d) Consenso entre regiones. e) Multilíder con reglas. |
| P2 | a) Región del cliente, con DR en la misma jurisdicción. b) Región maestra y réplicas. c) Región del almacén. d) Cambios hacia un almacén de datos. e) Permiso legal, copiar, pausar, validar, cambiar directorio y borrar según plazo. |
| P3 | a) `CREATE PUBLICATION` y `CREATE SUBSCRIPTION` con `origin = none`. b) Que los cambios den vueltas. c) Se detiene hasta resolverlo. d) UUID o rangos por región. e) No: aplicar el cambio en ambas. |
| P4 | a) Sondas desde varios sitios externos. b) Decidir, aislar, promover, redirigir, revisar y reconstruir. c) Dos regiones escriben. d) Hasta unos 12; comparar y conciliar. e) DNS guardado, conexiones o direcciones fijas. |
| P5 | a) Se saturará. b) Dependencias ocultas: secretos, DNS, permisos e imágenes. c) Cada confirmación pagaría el viaje; escribir por región. d) Datos fuera de su jurisdicción. e) Comprobar LSN o ir al primario; `STANDBY_MAX_DATA_DELAY` o sincronizar sesión. f) Aislar región, conmutar y volver, con RPO, RTO y errores medidos. |
