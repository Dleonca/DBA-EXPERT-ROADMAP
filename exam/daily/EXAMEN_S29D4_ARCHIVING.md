# Examen diario — Semana 29, Día 4: Archiving

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 29, Día 4: *Archiving*), `FUNDAMENTALS/S29D4_ARCHIVING.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión interna, diseño y diagnóstico):**
  - Ciclo del archivador (`.ready`, `.done`) y sus reintentos.
  - Contrato del archivado: durabilidad, no sobrescribir, idempotencia.
  - `archive_command` frente a `archive_library`; `archive_mode`; `archive_timeout`.
  - Archivos especiales (`.history`, `.partial`, `.backup`).
  - Capacidad del archivado; retención en `pg_wal` y en el archivo.
  - Parámetros del lado de la restauración (función).
  - Fallos, verificación y vigilancia.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Reproducción, líneas temporales y PITR → Semana 29, Día 5.
  - Implantación de copias y de PITR con herramientas → Semanas 40 y 41.
  - Archivado en Oracle y RMAN → Semanas 33 y 42.
  - *Streaming* y *slots* en detalle → Semana 44; pruebas de restauración → Semana 52.
  - Almacenamiento en la nube → Semana 61.

---

## Sección teórica

1. Describe el recorrido de un segmento desde que se llena hasta que puede reciclarse.

2. ¿Qué hace el archivador cuando falla un segmento? ¿Por qué no continúa con el siguiente?

3. Enumera los requisitos de un comando de archivado correcto y el desastre que evita cada uno.

4. ¿Por qué `cp %p /archivo/%f` no es adecuado en producción?

5. Compara `archive_command` y `archive_library`.

6. ¿Para qué sirven los archivos `.history` y `.partial`?

7. ¿Qué diferencia hay entre `archive_mode = on` y `always`? ¿Por qué conviene activarlo desde el principio?

8. ¿Qué aporta `archive_timeout`, qué coste tiene y qué alternativa ofrece una menor pérdida de datos?

9. ¿Por qué nunca se deben borrar segmentos de `pg_wal` a mano?

---

## Sección práctica

**Ejercicio 1. Evaluar comandos.** Indica los defectos y sus consecuencias:

a) `cp %p /archivo/%f`
b) `test ! -f /archivo/%f && cp %p /archivo/%f`
c) `rsync %p servidor:/archivo/%f || true`
d) `/bin/true`, en un servidor de producción desde hace seis meses.
e) `scp %p servidor:/archivo/%f`, compartido por dos servidores clonados.
f) Describe cómo debería comportarse un comando correcto cuando el archivo ya existe.

**Ejercicio 2. Calcular la capacidad.** Un servidor genera 40 MB/s de WAL durante la carga nocturna. El comando tarda 0,6 s por segmento de 16 MB, ejecutados de uno en uno. `pg_wal` tiene 200 GB libres.

a) ¿Cuántos MB/s se archivan?
b) ¿A qué ritmo se acumula WAL?
c) ¿En cuánto tiempo se llenaría el volumen?
d) La carga dura tres horas. ¿Se produce la parada? ¿Cuánto WAL queda pendiente y cuánto se tarda en ponerse al día si después se generan 5 MB/s?
e) ¿Qué ocurre con la pérdida máxima de datos durante ese retraso?
f) Propón dos mejoras.

**Ejercicio 3. Diagnosticar.** `pg_stat_archiver` muestra `last_archived_time` de hace 26 horas, `failed_count = 5.210`, y hay 9.400 archivos `.ready`. El volumen de `pg_wal` está al 83 %.

a) ¿Qué ha ocurrido y cuánto WAL hay pendiente aproximadamente?
b) ¿Dónde encontrarías la causa exacta?
c) Ordena las acciones.
d) ¿Qué pasará si el volumen llega al 100 %?
e) Un compañero sugiere usar `/bin/true` temporalmente "para vaciar". ¿Qué consecuencia tiene y qué habría que hacer después?
f) ¿Qué alertas habrían avisado el primer día?

**Ejercicio 4. Diseñar.** Un sistema de facturación con poca actividad nocturna debe perder como máximo 5 minutos de datos si se destruye el servidor.

a) ¿Qué `archive_timeout` propondrías y por qué no garantiza por sí solo exactamente ese objetivo?
b) Calcula el espacio diario máximo sin comprimir con `archive_timeout = 60s` si hubiera actividad constante pero mínima.
c) ¿Qué alternativa reduciría la pérdida a segundos?
d) ¿Cuánto tiempo conservarías el WAL en el archivo y de qué depende?
e) ¿Dónde guardarías el archivo y por qué no en el mismo servidor?

**Ejercicio 5. Verificar.** Argumenta:

a) "No hay errores en el registro, así que el archivo es válido."
b) "Conservamos 90 días de WAL y una copia base de hace 7 días: podemos recuperar cualquier momento de los 90 días."
c) "Si falta un segmento, se recupera con los siguientes."
d) "Tras activar `archive_mode` basta con recargar la configuración."
e) Diseña una comprobación mensual que demuestre que el archivo sirve.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Lleno → `.ready` → comando o módulo → éxito → `.done` → reciclado tras el siguiente *checkpoint*, si nada más lo retiene. |
| T2 | Reintenta el mismo y espera tras varios fallos. La cadena debe ser continua: un hueco la inutiliza a partir de ahí. |
| T3 | Éxito solo si es duradero (huecos); no sobrescribir contenido distinto (destruir el archivo bueno); aceptar un duplicado idéntico (bloqueo tras una caída); devolver error ante cualquier fallo; rapidez. |
| T4 | No sincroniza, sobrescribe y no verifica. |
| T5 | Un proceso por segmento frente a un módulo cargado en el archivador, sin ese coste (15+). No pueden usarse a la vez. |
| T6 | Historia de las bifurcaciones, necesaria para seguir la línea correcta; último segmento incompleto de la línea antigua, sin colisión de nombres. |
| T7 | Solo el primario frente a también las réplicas. Cambiarlo exige reinicio; el comando se recarga. |
| T8 | Limita el WAL sin archivar con poca actividad; archiva segmentos completos casi vacíos. *Streaming* o `pg_receivewal`. |
| T9 | Pueden ser imprescindibles para la recuperación tras caída y se rompe la cadena del archivo. |
| P1 | a) Sin durabilidad ni protección. b) No sobrescribe, pero no sincroniza; una copia parcial bloquea los reintentos. c) El `true` final oculta los fallos: huecos. d) No hay archivo: ni PITR ni copias en caliente válidas sin otro medio. e) Se sobrescriben mutuamente. f) Comparar: idéntico, éxito; distinto, error. |
| P2 | a) ≈ 26,7. b) ≈ 13,3 MB/s. c) 204.800 / 13,3 ≈ 15.360 s ≈ 4,3 h. d) No: ≈ 144.000 MB (141 GB) pendientes; con un margen de 21,7 MB/s, ≈ 6.650 s ≈ 1,8 h. e) Aumenta: lo no archivado se perdería con el servidor. f) Archivado paralelo o asíncrono, compresión, módulo, mejor destino. |
| P3 | a) Archivado detenido; 9.400 × 16 MB ≈ 147 GB. b) Registro del servidor y orden fallida. c) Leer la causa → vigilar o ampliar espacio → corregir → comprobar que bajan los `.ready` → verificar el archivo. d) `PANIC` y parada. e) Rompe la cadena: sin PITR hasta una nueva copia base inmediata. f) Antigüedad del último archivado, fallos, número de `.ready`, ocupación. |
| P4 | a) P. ej., 2–4 minutos: hay que sumar el tiempo de archivado y los posibles fallos. b) 1.440 × 16 MB ≈ 22,5 GB. c) Replicación o `pg_receivewal` con *slot*. d) Según la ventana exigida y la copia base más antigua conservada. e) Otro servidor o ubicación, para sobrevivir a la pérdida del primero. |
| P5 | a) Incorrecta: puede haber huecos o falta de sincronización. b) Incorrecta: solo desde el final de la copia base disponible, 7 días. c) Incorrecta: la recuperación se detiene en el hueco. d) Incorrecta: reinicio. e) Restaurar la copia en otro servidor hasta un instante concreto, comprobar datos, medir tiempos y documentar. |
