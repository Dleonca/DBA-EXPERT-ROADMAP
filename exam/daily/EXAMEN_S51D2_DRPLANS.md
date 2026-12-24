# Examen diario — Semana 51, Día 2: DR plans

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 51, Día 2: *DR plans*), `FUNDAMENTALS/S51D2_DR_PLANS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de planificación):**
  - Continuidad del negocio, plan de recuperación y procedimientos.
  - Estrategias de recuperación.
  - Contenido del plan, inventario y orden de recuperación.
  - Criterios de activación y autoridad.
  - Fases, decisiones y particularidades del *ransomware*.
  - Disponibilidad, mantenimiento e indicadores del plan.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Copias externas → Semana 51, Día 3; inmutabilidad → Día 4; pruebas del plan → Día 5.
  - *Runbooks* en profundidad y lecciones aprendidas → Semana 52; automatización → Semanas 53 a 56.
  - RPO y RTO (Semana 51, Día 1), Data Guard (Semanas 47 y 48) y replicación geográfica (Semana 50, Día 5) se dan por conocidos.

---

## Sección teórica

1. Diferencia plan de continuidad, plan de recuperación y *runbook*.

2. Compara copia y restauración, *pilot light*, *warm standby* y activo-activo.

3. ¿Por qué se necesitan criterios de activación escritos y una persona con autoridad?

4. ¿Por qué la base de datos no es lo primero que se recupera?

5. ¿Dónde debe guardarse el plan y por qué?

6. ¿Por qué hay que inventariar el DBID, las claves y los nombres de configuración?

7. ¿Qué cambia en un *ransomware* respecto a la pérdida de un centro de datos?

8. ¿Por qué se registran las horas y decisiones durante el incidente?

9. ¿Qué cambios obligan a revisar el plan?

---

## Sección práctica

**Ejercicio 1. Elegir la estrategia.** Justifica según objetivos y coste:

a) RTO de 48 horas y RPO de 24 horas.
b) RTO de 2 horas y RPO de 5 minutos, con poco presupuesto para servidores.
c) RTO de 10 minutos y RPO de segundos.
d) RTO de segundos en varios continentes.
e) ¿Con qué solución de PostgreSQL y de Oracle construyes la opción c)?

**Ejercicio 2. Ordenar la recuperación.** Hay que recuperar: ERP, DNS e identidad, base `pg-erp`, etcd, procesos nocturnos, almacenamiento y supervisión.

a) Ordena los elementos.
b) ¿Por qué etcd va antes que `pg-erp`?
c) El gestor de secretos solo existe en el sitio perdido. ¿Qué consecuencia tiene?
d) Propón una solución preventiva.
e) Escribe seis datos del inventario de `pg-erp` y dos específicos de una base Oracle.

**Ejercicio 3. Tomar decisiones.** El RTO es de 60 minutos. A las 03:12 cae la región A. El proveedor estima dos horas. La réplica remota iba 8 segundos atrasada.

a) ¿Esperas o activas la región B? Justifica.
b) ¿Qué pérdida se acepta y quién la autoriza?
c) A las 03:25 el proveedor dice «quizá 20 minutos». ¿Cambia tu decisión? ¿Qué criterio escrito ayudaría?
d) ¿Qué haces con la región A antes de promover?
e) ¿Usas réplica o copia si la causa fuera un borrado masivo?

**Ejercicio 4. Mejorar un procedimiento.**

```text
1. Conectar al servidor y mirar si está bien.
2. Promover la réplica.
3. Avisar a Juan para cambiar el DNS.
4. Probar.
```

a) Encuentra seis defectos.
b) Reescribe el paso 1 y el paso 2 para PostgreSQL, con lugar, orden y resultado esperado.
c) Escribe el paso equivalente para Oracle con el Broker.
d) Añade un punto de decisión y una vuelta atrás.
e) ¿Quién debería validar el documento y cómo?

**Ejercicio 5. Analizar una ejecución.**

```text
03:12 cae la región A            03:27 se declara el desastre
03:31 inicia el procedimiento    03:41 clúster promovido
03:49 DNS actualizado            03:58 aplicación verificada
04:02 servicio restablecido
```

a) Calcula el RTA. ¿Se cumple un RTO de 60 minutos?
b) Calcula el tiempo hasta la declaración y su porcentaje.
c) ¿Qué falta por hacer después de las 04:02?
d) Propón dos mejoras concretas.
e) Define tres indicadores para el programa de recuperación.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Procesos de negocio; sistemas; pasos técnicos concretos. |
| T2 | Más preparación y coste reducen tiempo y pérdida. |
| T3 | Evitan la indecisión y las discusiones durante la crisis. |
| T4 | Depende de red, identidad, almacenamiento y servicios de apoyo. |
| T5 | Fuera de los sistemas afectados, con copia desconectada. |
| T6 | Sin ellos puede ser imposible localizar, descifrar o restaurar. |
| T7 | Réplicas y copias pueden estar afectadas: aislar, conservar evidencias y usar un entorno limpio. |
| T8 | Permiten medir, justificar y mejorar. |
| T9 | Arquitectura, sistemas, personas, versiones, pruebas e incidentes. |
| P1 | a) Copia y restauración. b) *Pilot light*. c) *Warm standby*. d) Activo-activo, con coste y conflictos. e) *Standby cluster* de Patroni; *standby* remota de Data Guard. |
| P2 | a) DNS e identidad, almacenamiento, etcd, `pg-erp`, ERP, procesos y supervisión, que puede adelantarse. b) Patroni lo necesita para elegir al líder. c) No hay credenciales ni claves: se bloquea todo. d) Replicarlo y tener acceso de emergencia. e) Versión, objetivos, ubicación, copias, dependencias y responsable; DBID y *keystore*. |
| P3 | a) Activar: dos horas superan el RTO. b) Unos 8 s; la autoridad designada. c) No sin confirmación; un límite de decisión y el tiempo ya consumido. d) Aislarla y cortar sus rutas. e) Copia con PITR: la réplica también lo recibió. |
| P4 | a) Sin autorización, lugar, orden, resultado, aislamiento, sustitutos ni tiempos. b) `patronictl list` y `edit-config` sin `standby_cluster`, con estado esperado. c) `SHOW CONFIGURATION` y `FAILOVER TO`. d) Si el retraso supera el límite, consultar; qué hacer si falla la promoción. e) Alguien que no lo escribió, ejecutándolo. |
| P5 | a) 50 min: sí. b) 15 min, el 30 %. c) Copias, réplica nueva, comunicación, informe y vuelta. d) Criterios más rápidos y DNS automatizado. e) Sistemas con objetivos, procedimientos revisados y pruebas cumplidas. |
