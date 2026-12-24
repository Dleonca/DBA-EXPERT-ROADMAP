# Examen diario — Semana 61, Día 1: AWS RDS

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 61, Día 1: *AWS RDS*), `FUNDAMENTALS/S61D1_AWS_RDS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database en Amazon RDS.
- **Temas incluidos (nivel de fundamentos y administración):**
  - Reparto de responsabilidades.
  - Componentes, parámetros y almacenamiento.
  - Single-AZ y Multi-AZ.
  - Límites de administración en ambos motores.
  - Red, cifrado y credenciales.
  - Mantenimiento, costes y alternativas a RDS.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Aurora → Semana 61, Día 2; copias → Día 3; réplicas → Día 4; supervisión → Día 5.
  - Azure, OCI, IAM y redes en profundidad → Semana 62; Terraform → Semana 63; migraciones → Semana 64.
  - Administración de PostgreSQL y Oracle, alta disponibilidad y TLS se dan por conocidos.

---

## Sección teórica

1. ¿Qué gestiona AWS y qué sigue siendo trabajo del DBA?

2. ¿Por qué la aplicación usa el endpoint y no la IP?

3. ¿Qué diferencia hay entre Multi-AZ DB instance y Multi-AZ DB cluster?

4. ¿Por qué debes crear tu propio *parameter group*?

5. ¿Qué puede hacer el usuario maestro de PostgreSQL y qué no?

6. ¿Cómo realizas en RDS para Oracle una tarea que normalmente exige SYSDBA?

7. ¿Por qué debes decidir el cifrado antes de crear la instancia?

8. ¿Qué ventajas tiene la autenticación IAM frente a una contraseña?

9. ¿Cuándo no elegirías RDS?

---

## Sección práctica

**Ejercicio 1. Repartir responsabilidades.** Indica si lo resuelve AWS, el DBA o ambos:

a) Un disco físico falla
b) Falta un índice
c) Se aplica una versión menor
d) La base está abierta a internet
e) Una aplicación no reconecta tras un failover
f) Hay que comprobar que una copia se restaura

**Ejercicio 2. Elegir la plataforma.** Decide y justifica:

a) ERP PostgreSQL crítico, sin lecturas en el standby
b) PostgreSQL que necesita alta disponibilidad y también repartir lecturas
c) Extensión propia escrita en C
d) Oracle con acceso obligatorio al sistema operativo
e) Oracle RAC
f) Base de desarrollo usada ocho horas al día

**Ejercicio 3. Revisar una instancia de producción.**

```text
Clase: db.t4g.medium       Multi-AZ: no
Acceso público: sí         Origen permitido: 0.0.0.0/0
Cifrado: no                Protección contra borrado: no
Parameter group: el predeterminado
Aplicación: se conecta con el usuario maestro
```

a) Encuentra seis problemas y ordénalos por riesgo.
b) Propón la configuración correcta.
c) ¿Qué cambio no se puede activar directamente? Describe cómo lo haces.
d) Escribe el usuario de la aplicación con permisos mínimos.
e) ¿Qué haces primero si solo tienes una hora?

**Ejercicio 4. Aplicar cambios.**

a) Cambias `shared_preload_libraries` y no tiene efecto. ¿Qué compruebas y qué falta?
b) Intentas instalar una extensión y se rechaza. ¿Qué consultas?
c) Se asignaron 4 TB por error y solo se usan 300 GB. ¿Se puede reducir? ¿Qué opciones hay?
d) Escribe la orden que reinicia una instancia Multi-AZ forzando el failover.
e) Una actualización mayor exige poca parada. ¿Qué mecanismo propones y qué pruebas antes?

**Ejercicio 5. Analizar un failover.** La conmutación termina en 70 segundos. La aplicación sigue fallando 15 minutos.

a) Describe qué hizo RDS.
b) Da tres causas probables de la demora.
c) ¿Qué cambias en la aplicación?
d) ¿Qué puede aportar RDS Proxy?
e) Un compañero propone usar el standby de Multi-AZ DB instance para informes. Responde.
f) Indica cuatro componentes del coste mensual y una forma de reducirlo.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Infraestructura y servicio; diseño, accesos, rendimiento y pruebas. |
| T2 | La IP cambia tras un failover y el nombre se mantiene. |
| T3 | Un standby no legible; dos standbys legibles y cambio más rápido. |
| T4 | El predeterminado no se puede modificar. |
| T5 | Administra roles y extensiones permitidas; no es superusuario. |
| T6 | Con los procedimientos de `rdsadmin` u *option groups*. |
| T7 | No se activa después sobre la misma instancia. |
| T8 | Token temporal y permisos centralizados: no se guarda una clave fija. |
| T9 | Acceso al sistema, superusuario o funciones no admitidas. |
| P1 | a) AWS. b) DBA. c) Ambos. d) DBA. e) DBA y desarrollo. f) DBA. |
| P2 | a) Multi-AZ DB instance. b) Multi-AZ DB cluster. c) EC2 o Kubernetes. d) RDS Custom o EC2. e) Otra plataforma: RDS no lo admite. f) Single-AZ pequeña, con parada fuera de horario. |
| P3 | a) Exposición pública primero; después cuenta, cifrado, disponibilidad, borrado, clase y parámetros. b) Red privada, grupo limitado, Multi-AZ y clase adecuada. c) Cifrado: copiar la instantánea con clave y restaurar en otra instancia. d) Rol propio y permisos sobre sus objetos. e) Cerrar el acceso público y activar la protección. |
| P4 | a) `pending-reboot`: reiniciar en ventana. b) `rds.extensions` de esa versión. c) No directamente: migrar a una instancia menor. d) `reboot-db-instance` con `--force-failover`. e) Blue/Green; aplicación, extensiones, rendimiento y vuelta atrás. |
| P5 | a) Promovió el standby y cambió el DNS. b) IP o DNS en caché, conexiones muertas y falta de reintentos. c) Tiempos de espera, reconexión y TTL corto. d) Mantiene el pool y reduce la interrupción. e) No admite lecturas: réplica o Multi-AZ DB cluster. f) Instancia, disco, copias y tráfico; ajustar tamaño o reservar. |
