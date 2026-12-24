# Examen diario — Semana 72, Día 3: Cumplimiento

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 72, Día 3: *Cumplimiento*), `FUNDAMENTALS/S72D3_CUMPLIMIENTO.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de traducción de normas a controles):**
  - Normas frecuentes y sistemas afectados.
  - De la norma al control y a la evidencia.
  - Controles comunes y alcance.
  - Responsabilidad en la nube y residencia.
  - Retención, eliminación y bloqueo legal.
  - Comprobación continua y excepciones.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Seudonimización, enmascaramiento y derechos de las personas en detalle → Semana 72, Día 4.
  - Gestión de riesgos → Semana 72, Día 5.
  - Migraciones críticas → Semana 73.
  - DR (Semana 51), Terraform (Semana 63), cifrado y auditoría (Semana 65), incidentes y plazos de aviso (Semana 70), seguridad y auditorías (Semana 72, Días 1 y 2) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre cumplimiento y seguridad?

2. ¿Qué pasos hay entre una norma y una evidencia?

3. ¿Qué tipo de datos protegen el RGPD y PCI DSS?

4. ¿A qué tipo de organizaciones se dirige DORA?

5. ¿Por qué conviene tener un solo control para varias normas?

6. ¿Qué significa reducir el alcance? Pon un ejemplo.

7. ¿Por qué la certificación del proveedor de nube no certifica tu base?

8. ¿Qué es un bloqueo legal?

9. ¿Qué debe tener una excepción válida?

---

## Sección práctica

**Ejercicio 1. Identificar normas.** Indica qué ámbitos podrían afectar y con quién lo confirmas:

a) Un banco europeo guarda clientes y tarjetas
b) Una tienda guarda correos y direcciones, pero el pago lo hace un proveedor
c) Una empresa cotizada en EE. UU. usa Oracle para su contabilidad
d) Un hospital guarda historias clínicas
e) Un proveedor aloja sistemas de una administración pública española

**Ejercicio 2. Traducir requisitos.** Escribe política, control técnico y evidencia para:

a) Los datos sensibles se protegen durante la conexión
b) Solo accede quien lo necesita
c) Las acciones de administración quedan registradas
d) Se puede recuperar el servicio tras un desastre
e) Los datos no se guardan más tiempo del necesario

**Ejercicio 3. Aplicar retención.** Los clientes inactivos deben anonimizarse a los 6 años, salvo bloqueo legal. Los backups duran 35 días.

a) Escribe la condición de la consulta que elige a esos clientes.
b) ¿Por qué se hace por lotes?
c) ¿En qué otros cinco lugares puede quedar el dato?
d) Se restaura un backup de hace 20 días. ¿Qué debe ocurrir después?
e) Un cliente pide borrar sus datos, pero hay facturas que la ley obliga a conservar. ¿Qué propones?

**Ejercicio 4. Comprobar de forma continua.**

a) Escribe tres reglas que se evalúen antes de crear una base en la nube.
b) Escribe una consulta de PostgreSQL que muestre las conexiones remotas sin TLS.
c) ¿Qué vistas de Oracle consultas para ver el almacén de claves y los tablespaces cifrados?
d) ¿Qué pasa cuando una regla falla?
e) De 60 sistemas, 51 cumplen. Calcula el porcentaje y di qué otro dato necesita la dirección.

**Ejercicio 5. Decidir en casos difíciles.**

a) Un sistema antiguo no admite TLS. Escribe una excepción completa.
b) Se quiere poner la réplica de DR en otro país. ¿Qué preguntas haces?
c) Soporte pide un volcado con datos de clientes. ¿Qué haces?
d) Una tabla guarda el CVV de tarjetas ya autorizadas. ¿Qué respondes?
e) Alguien dice: «El proveedor es PCI DSS, así que nosotros también». Corrige.
f) Hay 9 excepciones y 5 han caducado. ¿Qué propones?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Demostrar obligaciones; proteger de verdad. Se apoyan, pero no son iguales. |
| T2 | Requisito, política, estándar, control y evidencia. |
| T3 | Datos personales; datos de tarjetas. |
| T4 | Entidades financieras y ciertos proveedores tecnológicos. |
| T5 | Evita duplicar trabajo y pruebas. |
| T6 | Menos sistemas con datos regulados: tokenización. |
| T7 | Cubre su parte, no tu configuración. |
| T8 | Suspende el borrado por un litigio o investigación. |
| T9 | Motivo, riesgo, controles, aprobación y caducidad. |
| P1 | a) RGPD, DORA, PCI DSS y retención. b) RGPD; revisar qué parte de PCI DSS queda. c) SOX. d) RGPD, categorías especiales y norma sanitaria. e) ENS. Confirmar siempre con legal o cumplimiento. |
| P2 | a) TLS obligatorio y conexiones. b) Roles, revisiones y listados. c) Auditoría enviada fuera y registros. d) RPO y RTO, copias y pruebas. e) Plazo, proceso automático e informe. |
| P3 | a) Actividad anterior a 6 años, no anonimizado y sin bloqueo. b) Menos bloqueos y retraso. c) Réplicas, backups, DW, pruebas, logs o exportaciones. d) Repetir borrados y anonimizaciones antes del uso. e) Conservar solo lo obligatorio, limitar su uso y confirmar con legal. |
| P4 | a) Sin acceso público, cifrado y retención mínima. b) `pg_stat_ssl` con `pg_stat_activity`. c) `V$ENCRYPTION_WALLET` y `DBA_TABLESPACES`. d) Bloquear, avisar o abrir excepción. e) 85 %; gravedad, antigüedad y plan. |
| P5 | a) Aislamiento, vigilancia, aprobación, fecha y salida. b) Jurisdicción, datos, claves, contrato y accesos. c) Minimizar, enmascarar y autorizar el envío. d) No se permite: dejar de guardarlo, eliminarlo de copias y avisar. e) Responsabilidad compartida. f) Revisar ya: cerrar, corregir o volver a aprobar. |
