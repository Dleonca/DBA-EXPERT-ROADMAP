# Actividad práctica — Semana 41, Día 4: Restore validation

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S41D4_RESTORE_VALIDATION.md`).

## 1. Niveles de validación

Ordena los niveles de validación del material de menor a mayor confianza y, para cada uno, indica qué herramienta o comprobación usarías y qué **no** demuestra. Explica en particular la diferencia entre validar el backup (fidelidad de la copia) y validar los datos (corrección).

## 2. Diseñar el proceso automatizado

Diseña un proceso automatizado de validación mensual de un backup físico con PITR para una base crítica de 4 TB: componentes, entorno (y cómo lo aislarías), restauración desde el repositorio remoto, punto de recuperación, comprobaciones estructurales (`pg_amcheck`, checksums), comprobaciones lógicas registradas en el origen, medición del RTO, alertas e informe final. Justifica la frecuencia y la variación de escenarios.

## 3. Aislamiento

Tras restaurar un clúster de validación, ocurrió lo siguiente: el clúster empezó a archivar WAL en el repositorio de producción, una suscripción lógica se conectó al publicador de producción y un trabajo programado envió correos a clientes. Explica el riesgo de cada efecto y qué configuración o pasos de neutralización habrían evitado cada uno.

## 4. Limitaciones de las herramientas

Para cada afirmación, indica si es correcta y corrígela si no lo es:

a) "`pg_verifybackup` correcto garantiza que los datos no están corruptos."
b) "`pg_checksums --check` puede ejecutarse con el clúster en marcha."
c) "`bt_index_parent_check` es seguro en producción en cualquier momento."
d) "Si la restauración tarda 40 minutos en un servidor de validación con la mitad de recursos, el RTO real es de 40 minutos."
e) "Restaurar desde la copia local de la cabina prueba que la copia fuera del sitio sirve."
