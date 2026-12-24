# Examen diario — Semana 62, Día 2: OCI Database

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 62, Día 2: *OCI Database*), `FUNDAMENTALS/S62D2_OCI_DATABASE.md`.
- **Motores involucrados:** Oracle Database en OCI; PostgreSQL gestionado a nivel conceptual.
- **Temas incluidos (nivel de fundamentos y elección):**
  - Organización de OCI y dominios de fallo.
  - Base Database, Exadata y Autonomous Database.
  - Data Guard y copias gestionadas.
  - Parches, escalado y herramientas.
  - Conexión, clones y licencias.
  - Presencia en otras nubes.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Elección general de servicios → Semana 62, Día 3; IAM → Día 4; redes → Día 5.
  - Terraform → Semana 63; migraciones y Data Pump → Semana 64.
  - RMAN, Data Guard y Broker, RAC y ASM, multitenant y SQL de Oracle se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre región, dominio de disponibilidad y dominio de fallo?

2. ¿Qué control conserva el DBA en Base Database Service?

3. ¿Qué tareas desaparecen en Autonomous Database y cuáles permanecen?

4. ¿Cuándo elegirías Exadata Database Service?

5. ¿Por qué conviene usar `dbaascli` para las tareas que gestiona el servicio?

6. ¿Qué aporta Autonomous Recovery Service frente a una copia diaria?

7. ¿Qué diferencia hay entre License Included y BYOL?

8. ¿Qué diferencia hay entre mTLS con wallet y TLS sin wallet?

9. ¿Qué es un clon actualizable y para qué sirve?

---

## Sección práctica

**Ejercicio 1. Elegir el servicio.** Decide y justifica:

a) Oracle 19c con scripts del sistema operativo y SYSDBA
b) Aplicación nueva, equipo pequeño y carga variable
c) Consolidar 60 bases críticas con RAC
d) Datos que no pueden salir del centro propio, con Exadata gestionado
e) Aplicación en Azure que necesita Oracle cerca
f) Base PostgreSQL gestionada en OCI

**Ejercicio 2. Diseñar facturación en Fráncfort.** Se exige no perder datos ante la caída de un dominio de disponibilidad y tener recuperación en otra región.

a) Dibuja primaria, standbys y dominios.
b) Elige el modo de protección y transporte de cada standby.
c) ¿Qué ocurre con la primaria si la standby síncrona deja de responder en Maximum Availability?
d) ¿Cómo cambias el diseño en una región con un solo dominio de disponibilidad?
e) Un corte borra una tabla en ambas standbys. ¿Con qué recuperas?

**Ejercicio 3. Operar Base Database.**

a) Describe cómo aplicas una actualización trimestral, con comprobaciones y vuelta atrás.
b) ¿Cómo reduces la parada en RAC?
c) Un DBA cambia a mano la configuración de RMAN y OCI muestra errores. Explica.
d) Escribe la secuencia para comprobar Data Guard con el Broker antes de un *switchover*.
e) Después de un *failover*, ¿qué haces con la antigua primaria?

**Ejercicio 4. Adaptarse a Autonomous.** Responde a cada petición:

a) «Entro por SSH y cambio un parámetro.»
b) «Creo un tablespace para esta aplicación.»
c) «Los informes usan el servicio `atperp_tpurgent`.»
d) «Aplicamos los parches el próximo trimestre.»
e) «Con autoescalado ya no hace falta revisar las consultas.»
f) Escribe tres comprobaciones si la aplicación no conecta por TLS.

**Ejercicio 5. Proteger y controlar el coste.**

a) Autonomous está accesible desde cualquier IP. Propón dos cambios.
b) Un script incluye la contraseña de `ADMIN`. Corrígelo.
c) Los informes saturan producción. Compara un clon actualizable y un servicio de baja prioridad.
d) La factura mensual sube con autoescalado. ¿Qué revisas?
e) La empresa ya tiene licencias Enterprise con soporte. ¿Qué modelo analizas y qué debes confirmar?
f) Elige qué herramienta usas para: seguridad de usuarios, rendimiento de Autonomous y capacidad de una flota.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Zona geográfica; centro independiente; grupo de hardware dentro de él. |
| T2 | Sistema operativo, SYSDBA y momento de los parches. |
| T3 | Instalación, parches y copias; datos, accesos, consultas y coste. |
| T4 | Cargas grandes o críticas, RAC y consolidación. |
| T5 | Mantiene coherente la información del servicio. |
| T6 | Protege redo en tiempo real y valida: menor pérdida. |
| T7 | Licencia en el precio; licencias propias con soporte. |
| T8 | Certificado del cliente; solo del servidor, con acceso de red limitado. |
| T9 | Copia de lectura que se actualiza: informes o pruebas. |
| P1 | a) Base Database. b) Autonomous Serverless. c) Exadata Dedicated. d) Exadata Cloud@Customer. e) Oracle Database@Azure. f) OCI Database with PostgreSQL. |
| P2 | a) Dos dominios en Fráncfort y standby en otra región. b) Local SYNC y Maximum Availability; remota ASYNC. c) Continúa sin esa protección hasta recuperarla. d) Distintos dominios de fallo; otra región para desastre. e) Flashback o copia a un instante anterior. |
| P3 | a) Comprobación previa, copia, pruebas, standby, ventana y plan de reversión. b) Nodo por nodo. c) La automatización ya no coincide con la realidad: volver al servicio. d) Configuración, bases, retrasos y `VALIDATE DATABASE`. e) Reincorporarla con *reinstate* o recrearla. |
| P4 | a) No hay SSH: solo parámetros permitidos. b) Lo gestiona el servicio. c) Usar `low` o `medium`. d) Son automáticos en ventana: probar antes. e) Una mala consulta aumenta el coste. f) Cadena o alias, ACL o red, y modo mTLS. |
| P5 | a) Endpoint privado, o ACL limitada. b) Leerla de Vault o usar identidad; cambiar la expuesta. c) Aísla con coste y datos atrasados; más simple, pero comparte recursos. d) Consumo por hora, consultas, límite y base. e) BYOL: edición, soporte y equivalencia. f) Data Safe, Performance Hub y Ops Insights. |
