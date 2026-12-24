# Examen diario — Semana 52, Día 2: Pruebas de restauración

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 52, Día 2: *Pruebas de restauración*), `FUNDAMENTALS/S52D2_PRUEBAS_DE_RESTAURACION.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y análisis):**
  - Tipos de restauración que deben probarse.
  - Frecuencia, rotación y profundidad de la verificación.
  - Entorno aislado y protección de los datos.
  - Bases de datos muy grandes.
  - Medición de RTA y RPA, referencias y resultados.
  - Restauración selectiva, clones y recuperación de tablas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Pruebas de *failover* → Semana 52, Día 3; *runbooks* → Día 4; lecciones aprendidas → Día 5.
  - Automatización con Bash y Ansible → Semanas 53 y 56; Data Pump y migraciones → Semana 64.
  - Restauración y PITR (Semanas 40 a 43) y pruebas de desastre (Semana 51, Día 5) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué una copia verificada puede no ser restaurable?

2. ¿Por qué no basta con probar la restauración completa?

3. ¿Por qué se debe variar la copia y el punto de recuperación en cada prueba?

4. Explica los cuatro niveles de verificación.

5. ¿Por qué el entorno de prueba solo debe tener permiso de lectura sobre el repositorio?

6. ¿Qué demuestra `RESTORE DATABASE VALIDATE` y qué no?

7. ¿Por qué una prueba que no se ejecutó debe generar una alerta?

8. ¿Qué referencias permiten saber si los datos restaurados son los esperados?

9. ¿Por qué el entorno debe destruirse al terminar?

---

## Sección práctica

**Ejercicio 1. Elegir la prueba.** Indica el tipo de restauración y la técnica en cada motor:

a) Alguien borró una tabla.
b) Se perdió el servidor completo.
c) Un *ransomware* afectó a producción y al repositorio local.
d) Una de las cinco aplicaciones del mismo clúster o CDB tiene datos incorrectos.
e) Se perdieron los archivos de configuración o el control file.

**Ejercicio 2. Estimar una base grande.** La base tiene 20 TB. Una restauración parcial de 1 TB tardó 25 minutos. Hay 120 GB de logs, que se aplican a 50 MB/s. El RTO es de 8 horas. (1 TB = 1.000.000 MB.)

a) Calcula la velocidad de restauración.
b) Estima la restauración completa.
c) Calcula la aplicación de logs.
d) ¿Se cumple el RTO?
e) ¿Por qué esta estimación puede ser errónea? Da tres razones.
f) Propón un programa de pruebas razonable para esta base.

**Ejercicio 3. Analizar resultados.**

```text
FACT (Oracle), objetivo de RTA: 120 min
  Obtener claves 12 · Restaurar 61 · Aplicar redo 49 · Verificar 20
Objetivo PITR: 23:00:00     Último latido presente: 22:59:52
pg-crm (PostgreSQL): última prueba correcta hace 48 días; máximo permitido, 35
```

a) Calcula el RTA de FACT. ¿Qué resultado registras?
b) ¿Qué fases atacarías y cómo?
c) Interpreta el resultado del latido, si se escribe cada 10 segundos.
d) ¿Qué haces con `pg-crm`?
e) Escribe una consulta que encuentre los sistemas críticos sin prueba correcta en 35 días. Tienes `inventario(sistema, tier)` y `pruebas(sistema, inicio, resultado)`.

**Ejercicio 4. Preparar los comandos.**

a) pgBackRest: restaura solo la base `erp`, desde el segundo repositorio y a una hora concreta, sin archivar.
b) ¿Qué ocurre con las demás bases del clúster restaurado?
c) RMAN: crea un clon desde copias en un directorio, sin conectarte al origen.
d) RMAN: recupera una tabla solo hasta el archivo de exportación, sin importarla.
e) Escribe cinco comprobaciones posteriores, de distintos niveles.

**Ejercicio 5. Resolver fallos.** Explica por qué no se detectó antes y cómo se evita:

a) El servidor no arranca: falta una extensión.
b) Los índices de texto dan resultados incorrectos en el servidor nuevo.
c) La copia no se puede descifrar.
d) Un entorno restaurado hace seis meses sigue encendido con datos de clientes.
e) La prueba falla dos veces seguidas y el responsable propone esperar a la del mes siguiente.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Pueden faltar claves, binarios, logs, permisos o rutas. |
| T2 | Cada incidente necesita un procedimiento distinto. |
| T3 | Descubre huecos en toda la retención, no solo en la última copia. |
| T4 | Arranque; estructura; contenido; funcionamiento de la aplicación. |
| T5 | Evita que un error de la prueba dañe las copias. |
| T6 | Que las copias se leen y están íntegras; no la recuperación completa ni el tiempo. |
| T7 | La falta de evidencia puede ocultar un problema. |
| T8 | Recuentos, huellas, latido y totales de negocio. |
| T9 | Contiene datos reales, consume recursos y se olvida con facilidad. |
| P1 | a) PITR auxiliar y extracción, o copia lógica; Flashback o `RECOVER TABLE`. b) Completa en otro host. c) Copia inmutable en entorno limpio. d) `--db-include` en auxiliar; PITR de la PDB. e) Copia de configuración; autobackup. |
| P2 | a) ≈ 667 MB/s. b) 500 min = 8 h 20 min. c) 2.400 s = 40 min. d) No: unas 9 h, sin contar otras fases. e) Red, paralelismo, caché, tipo de archivos o carga distintos. f) Validaciones frecuentes, parciales periódicas y una completa semestral o trimestral. |
| P3 | a) 142 min: éxito fuera de objetivo por 22. b) Más canales e incrementales más frecuentes; claves preparadas. c) Coherente: 8 s, menos que el intervalo. d) Probarla ya y averiguar por qué no se hizo. e) `NOT EXISTS` con tier 0 y 1, resultado correcto y fecha. |
| P4 | a) `--repo=2 --db-include=erp --type=time --target=... --archive-mode=off restore`. b) No son utilizables. c) `DUPLICATE DATABASE ... BACKUP LOCATION`, con auxiliar en `NOMOUNT`. d) `RECOVER TABLE ... NOTABLEIMPORT`, con destinos y punto. e) Apertura, estructura, recuentos, latido y prueba de aplicación. |
| P5 | a) La copia no incluye binarios: inventariar e instalar. b) Collation distinta: igualar versiones o reindexar. c) Clave no disponible: probar la custodia. d) Falta de destrucción automática: borrar de forma segura y revisar. e) No: es un incidente que debe investigarse de inmediato. |
