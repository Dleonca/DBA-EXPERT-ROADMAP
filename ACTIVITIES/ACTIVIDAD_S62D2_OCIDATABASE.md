# Actividad práctica — Semana 62, Día 2: OCI Database

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S62D2_OCI_DATABASE.md`).

## 1. Elegir el servicio

Compara Base Database Service, Exadata Database Service, Autonomous Database y OCI Database with PostgreSQL en control, esfuerzo operativo, rendimiento y casos de uso. Elige el servicio para cada caso y justifica:

a) ERP Oracle que necesita parámetros específicos, acceso al SO y RAC.
b) Consolidación de 40 bases Oracle con alta carga analítica.
c) Nueva aplicación interna en Oracle con un equipo pequeño que quiere automatización máxima.
d) Aplicación PostgreSQL que se despliega en OCI.

## 2. Disponibilidad y protección de datos

Diseña la disponibilidad y la protección de datos de una base crítica en Base Database Service: Data Guard con asociación gestionada (y switchover), standby en otra región, backups automáticos y Autonomous Recovery Service. Explica cómo cambia el diseño en una región con un único dominio de disponibilidad (fault domains).

## 3. ¿Qué cambia para el DBA?

a) Explica qué no puede hacer un DBA en Autonomous Database (SYSDBA, SO, parámetros, tablespaces) y qué sigue siendo su responsabilidad.
b) Un DBA aplica un parche manualmente en un DB system con OPatch en lugar de usar las herramientas del servicio. Explica el riesgo y qué debió usar.
c) Explica cómo se conecta una aplicación a Autonomous Database con private endpoint.
d) Explica para qué usarías un clon refrescable.

## 4. Licencias, costes y seguridad

a) Explica la diferencia entre License Included y BYOL y cómo afectan la edición y las opciones disponibles (RAC, Active Data Guard).
b) Explica el impacto del autoescalado en el coste.
c) Diseña la seguridad: subredes privadas, NSG, private endpoints, Vault, Data Safe e IAM.
d) Explica qué opciones multicloud ofrece Oracle según el material.
