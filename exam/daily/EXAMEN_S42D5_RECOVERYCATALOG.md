# Examen diario — Semana 42, Día 5: Recovery catalog

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 42, Día 5: *Recovery catalog*), `FUNDAMENTALS/S42D5_RECOVERY_CATALOG.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de administración profesional):**
  - Repositorio en el archivo de control frente a catálogo.
  - Registros reutilizables y resincronización.
  - DBID; creación, registro y mantenimiento.
  - Compatibilidad de versiones.
  - Scripts almacenados, catálogos virtuales e informes consolidados.
  - Protección del catálogo.
  - Recuperación del archivo de control con y sin catálogo.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Estrategia RMAN → Semana 42, Día 6 (no se evalúa).
  - Recuperación completa e *incarnations* en la práctica → Semana 43; Data Guard → Semanas 47 y 48; auditoría de copias → Semana 52.
  - RMAN y *archived logs* (Semana 42, Días 1 a 4) se dan por conocidos.

---

## Sección teórica

1. ¿Es obligatorio el catálogo? ¿Qué limitaciones tiene usar solo el archivo de control?

2. ¿Qué diferencia hay entre los registros reutilizables y los no reutilizables del archivo de control?

3. ¿Qué relación deben tener `CONTROL_FILE_RECORD_KEEP_TIME` y la retención, sin catálogo? ¿Y con él?

4. ¿Cuándo se resincroniza el catálogo automáticamente y cuándo hay que hacerlo a mano?

5. ¿Por qué hay que anotar el DBID de cada base fuera de ella?

6. ¿Qué relación deben cumplir la versión del catálogo y la del cliente RMAN?

7. ¿Qué ventaja y qué riesgo tiene un script global frente a scripts locales?

8. ¿Por qué el catálogo no debe ser un punto único de fallo de las copias?

9. ¿Qué funciones exigen catálogo? Nombra al menos tres.

---

## Sección práctica

**Ejercicio 1. Implantar el catálogo.** La organización tiene 25 bases de producción.

a) Escribe la creación del tablespace, el usuario y los permisos.
b) Escribe los comandos para crear el catálogo y registrar `PROD1`.
c) ¿Dónde ubicarías la base del catálogo?
d) ¿Cómo la copiarías y qué repositorio usarías para ello?
e) Tras actualizar los clientes de RMAN, aparece un error de versión. ¿Qué ejecutas?

**Ejercicio 2. Registros perdidos.** Una base sin catálogo tiene `RECOVERY WINDOW OF 30 DAYS` y `CONTROL_FILE_RECORD_KEEP_TIME = 7`. Hay que recuperar a hace 20 días. Los archivos de copia existen, pero RMAN no los encuentra.

a) Explica la causa.
b) ¿Cómo haces que RMAN los conozca de nuevo?
c) ¿Qué dos configuraciones habrían evitado el problema?
d) Con catálogo, las copias se ejecutaron 12 días sin conectarse a él. ¿Qué puede haber pasado?
e) ¿Qué valor propones para el parámetro en cada escenario?

**Ejercicio 3. Perder el archivo de control.** Se pierden todas las copias del archivo de control de `PROD1`.

a) Escribe los pasos para obtenerlo con catálogo.
b) Escríbelos sin catálogo, con copia automática activada.
c) No hay copia automática, pero conoces la ruta de una pieza que lo contiene. ¿Qué ejecutas?
d) Nadie anotó el DBID. ¿Dónde podrías encontrarlo?
e) ¿Cuál es el último recurso y qué información necesitarías?

**Ejercicio 4. Centralizar la operación.**

```text
BASE_DATOS INPUT_TYPE ULTIMO_FIN       ULTIMO_ESTADO
PROD1      ARCHIVELOG 18-DEC-26 07:04  COMPLETED
PROD1      DB INCR    18-DEC-26 01:22  COMPLETED
PROD2      ARCHIVELOG 17-DEC-26 23:05  FAILED
PROD2      DB INCR    16-DEC-26 01:40  COMPLETED
```

El informe es del 18 de diciembre a las 08:00.

a) ¿Qué alertas generarías y con qué prioridad?
b) ¿Qué riesgo inmediato tiene `PROD2` si falla el archivado de copias?
c) Existe `PROD3`, pero no aparece. ¿Qué dos explicaciones hay y cómo las distingues?
d) Escribe un script global parametrizado por nivel y su ejecución con nivel 0.
e) Alguien modifica ese script con un error. ¿Qué alcance tiene y qué control propones?

**Ejercicio 5. Evaluar situaciones.**

a) El catálogo no está disponible a la hora de la copia nocturna. ¿Se cancela? ¿Qué haces después?
b) El catálogo está en la misma cabina que las 25 bases. Valora el riesgo.
c) Se pierde el catálogo sin copia. ¿Qué se puede reconstruir y qué no?
d) Un proveedor administra solo dos bases. ¿Cómo le das acceso sin mostrarle las demás?
e) Auditoría exige conservar para siempre el cierre de 2026. Escribe el comando y sus requisitos.
f) Una empresa con una única base de 200 GB pregunta si necesita catálogo. Redacta tu recomendación.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | No. Historial limitado, sin scripts ni visión centralizada. |
| T2 | Copias y logs, que pueden sobrescribirse; estructura de la base, que se conserva. |
| T3 | Mayor que la ventana; mayor que el intervalo entre resincronizaciones. |
| T4 | Con comandos de RMAN conectados a ambos; `RESYNC CATALOG` tras trabajar sin conexión. |
| T5 | Hace falta para buscar la copia automática si no hay archivo de control ni catálogo. |
| T6 | El catálogo debe tener versión igual o superior. |
| T7 | Un cambio llega a todas las bases, también si es erróneo. |
| T8 | Las copias pueden ejecutarse con el archivo de control y sincronizarse después. |
| T9 | `KEEP FOREVER`, scripts almacenados, informes `RC_*`, historial largo o uso cruzado con Data Guard. |
| P1 | a) Tablespace, usuario con cuota y `RECOVERY_CATALOG_OWNER`. b) `CREATE CATALOG`, y `REGISTER DATABASE` conectado a ambos. c) En servidor y almacenamiento distintos. d) ARCHIVELOG y RMAN con su propio archivo de control. e) `UPGRADE CATALOG`, dos veces. |
| P2 | a) Los registros se sobrescribieron tras siete días. b) `CATALOG START WITH`, o una copia anterior del archivo de control. c) Un valor superior a 30, o un catálogo. d) Registros sobrescritos antes de resincronizar. e) Más de 30, con margen; más que la mayor desconexión prevista. |
| P3 | a) `STARTUP NOMOUNT`, `RESTORE CONTROLFILE` y montar; después, recuperar y abrir con `RESETLOGS`. b) Añadir `SET DBID` y `FROM AUTOBACKUP`. c) `RESTORE CONTROLFILE FROM '…'`. d) Registros de RMAN, nombres de las copias automáticas o documentación. e) `CREATE CONTROLFILE`, con archivos de datos, grupos de redo y juego de caracteres. |
| P4 | a) `PROD2`: fallo de *archived logs*, crítica; dos días sin incremental, alta. b) Se llena la FRA y se detiene la base; aumenta la pérdida posible. c) No registrada, o sin copias en el periodo: consultar `RC_DATABASE`. d) `CREATE GLOBAL SCRIPT … LEVEL &1 …` y `EXECUTE GLOBAL SCRIPT … USING 0`. e) Todas las que lo usan: versión controlada, prueba previa y despliegue gradual. |
| P5 | a) No: se ejecuta con `NOCATALOG` y luego `RESYNC CATALOG`. b) Un desastre elimina bases y catálogo. c) Lo que conserven los archivos de control; se pierden el historial antiguo y los scripts. d) Catálogo virtual privado con permisos por base. e) `BACKUP DATABASE … KEEP FOREVER RESTORE POINT …`; catálogo y destino fuera de la FRA. f) Puede bastar el archivo de control, con copia automática, retención de registros suficiente y DBID anotado. |
