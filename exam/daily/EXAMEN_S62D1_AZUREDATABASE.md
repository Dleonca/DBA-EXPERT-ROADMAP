# Examen diario — Semana 62, Día 1: Azure Database

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 62, Día 1: *Azure Database*), `FUNDAMENTALS/S62D1_AZURE_DATABASE.md`.
- **Motores involucrados:** PostgreSQL en Azure; Oracle Database@Azure a nivel conceptual.
- **Temas incluidos (nivel de fundamentos y administración):**
  - Componentes de Flexible Server.
  - Alta disponibilidad, réplicas y copias.
  - Modelos de red y autenticación.
  - Parámetros, extensiones y PgBouncer.
  - Supervisión.
  - Comparación con AWS y opciones para Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - OCI → Semana 62, Día 2; elección de servicios → Día 3; IAM en profundidad → Día 4; redes en profundidad → Día 5.
  - Terraform → Semana 63; sharding → Semana 67.
  - RDS y Aurora (Semana 61), replicación y PgBouncer se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre alta disponibilidad en la misma zona y con redundancia de zona?

2. ¿En qué se diferencia el standby de Azure del de Multi-AZ DB instance en RDS?

3. ¿Qué decisiones debes acertar al crear el servidor?

4. ¿Qué diferencia hay entre acceso privado con VNet y Private Endpoint?

5. ¿Qué pasos necesita una extensión antes de usarse?

6. ¿Qué diferencia hay entre una geo-réplica y una copia georredundante?

7. ¿Qué aportan los endpoints virtuales?

8. ¿Qué puede hacer `azure_pg_admin` y qué no?

9. ¿Qué es Oracle Database@Azure y cuándo lo elegirías?

---

## Sección práctica

**Ejercicio 1. Traducir de AWS a Azure.** Indica el equivalente y una diferencia:

a) RDS for PostgreSQL
b) Multi-AZ DB instance
c) RDS Proxy
d) *Parameter group*
e) Autenticación IAM
f) CloudWatch

**Ejercicio 2. Diseñar un servidor de producción.** El ERP necesita proteger una zona, recuperarse en otra región y no tener acceso desde internet.

a) Elige nivel de cómputo, disponibilidad, retención y red. Justifica.
b) Escribe la orden principal de creación, sin exponer la contraseña.
c) ¿Qué hace falta para que el nombre del servidor resuelva a su IP privada?
d) Se creó sin copias georredundantes y ya tiene datos. ¿Qué haces?
e) ¿Se puede reducir el almacenamiento de 1 TB a 200 GB? ¿Qué propones?

**Ejercicio 3. Resolver problemas.**

a) `CREATE EXTENSION pg_trgm` se rechaza. ¿Causa y solución?
b) `pg_stat_statements` se permitió, pero no recoge datos. ¿Qué falta?
c) Se activó PgBouncer y la aplicación sigue agotando conexiones. ¿Qué revisas?
d) Tras un failover, una aplicación no conecta durante 20 minutos. ¿Causa probable?
e) Un servidor *Burstable* va lento cada tarde con CPU aparentemente limitada. Explica.

**Ejercicio 4. Autenticar sin contraseñas.**

a) Describe cómo una aplicación entra con su identidad administrada.
b) Escribe el permiso que recibe dentro de PostgreSQL.
c) ¿Por qué usas un grupo y no una persona como administrador?
d) Un token deja de servir para conexiones nuevas. ¿Qué debe hacer el pool?
e) Tener una identidad de Entra, ¿da acceso automático a las tablas? Explica.

**Ejercicio 5. Recuperar y vigilar.**

a) La región principal cae. Compara promover la geo-réplica y hacer una geo-restauración.
b) Escribe la orden de promoción y tres comprobaciones posteriores.
c) Define cinco alertas para este servidor.
d) Escribe una consulta KQL que cuente errores graves cada cinco minutos.
e) ¿Dónde buscas las consultas lentas de ayer?
f) Una actualización mayor es necesaria. Compara hacerla en el mismo servidor y migrar a otro.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Protege del fallo del servidor; también del fallo de zona. |
| T2 | Usa replicación de PostgreSQL y almacenamiento propio; ninguno admite lecturas. |
| T3 | Red, redundancia de copias y cifrado con clave propia. |
| T4 | Servidor dentro de una subred delegada; IP privada hacia el servicio. |
| T5 | Permitirla, precargarla si hace falta y crearla. |
| T6 | Copia activa con segundos de retraso; restauración con pérdida de horas. |
| T7 | Cambiar de servidor sin tocar la cadena de conexión. |
| T8 | Administra lo permitido; no es superusuario. |
| T9 | Oracle en centros de Azure: funciones completas cerca de la aplicación. |
| P1 | a) Flexible Server. b) Redundancia de zona. c) PgBouncer integrado. d) Parámetros del servidor. e) Entra ID. f) Azure Monitor. Cada uno, con una diferencia válida. |
| P2 | a) Memoria optimizada o uso general, dos zonas, retención según política y acceso privado. b) `flexible-server create` con esas opciones y secreto externo. c) Zona DNS privada vinculada a la red. d) Crear o restaurar en otro servidor según lo admitido y migrar. e) No: migrar a uno menor. |
| P3 | a) No está en `azure.extensions`. b) Precarga y reinicio. c) Que use el puerto 6432 y el tamaño del pool. d) DNS o IP en caché y falta de reconexión. e) Agotó los créditos: cambiar de nivel u optimizar. |
| P4 | a) Pide un token y lo usa como contraseña. b) Rol asociado a la identidad y `GRANT` del rol de aplicación. c) Altas y bajas centralizadas. d) Pedir otro token al abrir conexiones. e) No: también necesita rol y permisos. |
| P5 | a) Réplica: más rápida y menos pérdida; copia: más lenta y barata. b) `replica promote`; escritura, copias y disponibilidad. c) Espacio, CPU, conexiones, retraso y disponibilidad. d) Filtrar niveles y `summarize` por `bin(5m)`. e) Query Store o Log Analytics. f) Más simple con parada; menos parada y más preparación. |
