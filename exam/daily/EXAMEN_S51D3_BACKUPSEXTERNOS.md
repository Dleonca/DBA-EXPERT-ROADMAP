# Examen diario — Semana 51, Día 3: Backups externos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 51, Día 3: *Backups externos*), `FUNDAMENTALS/S51D3_BACKUPS_EXTERNOS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y operación):**
  - Regla 3-2-1-1-0 y ubicaciones externas.
  - Separación administrativa y permisos mínimos.
  - Contenido necesario para restaurar.
  - pgBackRest, Barman, WAL-G y RMAN hacia destinos externos.
  - Transferencia, retención, claves y coste.
  - Verificación y medición de la restauración.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Bloqueo de objetos e inmutabilidad → Semana 51, Día 4; pruebas de desastre → Día 5.
  - Auditoría de copias → Semana 52; servicios de nube → Semanas 61 y 62; seguridad avanzada → Semanas 65 y 72.
  - Herramientas de copia (Semanas 40 a 42) y RPO y RTO (Semana 51, Día 1) se dan por conocidos.

---

## Sección teórica

1. Explica cada número de la regla 3-2-1-1-0.

2. ¿Por qué una copia en otra región, pero en la misma cuenta, puede ser insuficiente?

3. ¿Por qué conviene tener un repositorio local y otro externo?

4. ¿Qué ocurre si el repositorio externo solo contiene copias base?

5. ¿Por qué no debe guardarse la clave junto a la copia? ¿Y por qué no basta con esconderla?

6. ¿Qué elementos adicionales necesita una restauración de Oracle?

7. ¿Qué riesgo tiene una política de ciclo de vida del almacenamiento mal coordinada con la herramienta?

8. ¿Por qué el archivado asíncrono crea una ventana de pérdida?

9. ¿Por qué una clase de archivo profundo no conviene para las copias recientes?

---

## Sección práctica

**Ejercicio 1. Evaluar la estrategia.** Indica qué parte de 3-2-1-1-0 falla:

a) Producción y dos copias en la misma cabina.
b) Copia local y copia en la nube; la misma credencial puede borrar ambas.
c) Copia local, copia en otra región y cinta desconectada; nunca se ha restaurado.
d) Réplica física en otra región, sin copias.
e) Escribe una estrategia que cumpla la regla completa.

**Ejercicio 2. Calcular tiempos y coste.** La base tiene 6 TB. La subida es de 40 MB/s y la bajada, de 250 MB/s. La salida de datos cuesta 0,09 € por GB. (1 TB = 1.000 GB; 1 GB = 1.000 MB.)

a) Calcula la primera subida.
b) Propón dos formas de acelerarla.
c) Calcula la restauración.
d) Si los datos están en una clase que tarda 12 horas en liberarlos, ¿cuál es el tiempo total?
e) Calcula el coste de salida.
f) La cola de archivado tiene 5 GB pendientes y se generan 10 MB/s de WAL. ¿Qué antigüedad aproximada tiene la pérdida potencial?

**Ejercicio 3. Configurar.**

a) Escribe la configuración principal de pgBackRest con un repositorio local y otro S3 cifrado, con retención distinta.
b) Escribe la copia completa en el segundo repositorio y su verificación.
c) ¿Dónde pones la contraseña de cifrado?
d) En RMAN, escribe la copia de la FRA a SBT y la copia de los *archived logs* pendientes.
e) Escribe la configuración para que el control file también llegue a SBT.

**Ejercicio 4. Diagnosticar.** Explica el fallo y la prevención:

a) La restauración externa se detiene: falta un WAL de hace 20 días.
b) Los archivos se descargan, pero no se pueden descifrar.
c) RMAN no encuentra el control file y nadie conoce el DBID.
d) La restauración tardó 19 horas; el plan decía 4.
e) Un administrador borró por error el contenedor de copias.

**Ejercicio 5. Diseñar los permisos y la vigilancia.**

a) Define los permisos del servidor de producción sobre el repositorio.
b) ¿Quién administra la cuenta de copias?
c) Define cuatro alertas.
d) Escribe el plan de restauración de prueba: origen, destino, medidas y precauciones.
e) Lista todo lo que debe estar disponible fuera del sitio, sin contar los datos.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Tres copias, dos soportes, una externa, una inmutable o desconectada y cero errores. |
| T2 | La misma credencial o un error puede borrar todo. |
| T3 | Rapidez en lo habitual; protección ante desastres y ataques. |
| T4 | Solo se recupera hasta el final de esa copia; no hay PITR. |
| T5 | Quien obtenga la copia la descifra; si se pierde la clave, es inútil. |
| T6 | Control file, spfile, *archived logs*, DBID y *keystore*. |
| T7 | Borra WAL o copias que aún se necesitan. |
| T8 | Hay WAL confirmado localmente y todavía no enviado. |
| T9 | Puede tardar horas en estar disponible. |
| P1 | a) Soportes y ubicación externa. b) Aislamiento administrativo. c) Cero errores: falta probarla. d) No es copia: propaga errores. e) Local, externa con cuenta separada, protegida y restaurada periódicamente. |
| P2 | a) 150.000 s ≈ 41 h 40 min. b) Compresión, envío físico o más ancho de banda. c) 24.000 s = 6 h 40 min. d) 18 h 40 min. e) 540 €. f) 500 s ≈ 8 min. |
| P3 | a) `repo1-path`, `repo2-type=s3`, `repo2-cipher-type` y retenciones propias. b) `--repo=2 --type=full backup` y `verify`. c) Variable o archivo protegido, con custodia aparte. d) `BACKUP DEVICE TYPE SBT RECOVERY AREA` y `ARCHIVELOG ALL NOT BACKED UP 1 TIMES`. e) `CONTROLFILE AUTOBACKUP ON` y su formato para SBT. |
| P4 | a) Expiración mal alineada: coordinar y verificar continuidad. b) Clave perdida: custodia y prueba. c) Sin autobackup externo ni inventario. d) Velocidad supuesta: medir. e) Permisos excesivos: cuenta separada y borrado restringido. |
| P5 | a) Escribir y leer; no borrar ni cambiar políticas. b) Un equipo distinto, con autenticación fuerte. c) Copia fallida, WAL retrasado, borrado masivo y cambio de política. d) Repositorio externo, servidor aislado, tiempos y verificación, sin archivar en producción. e) Claves, configuración, procedimientos, inventario, contactos y acceso. |
