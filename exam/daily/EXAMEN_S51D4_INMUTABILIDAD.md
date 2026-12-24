# Examen diario — Semana 51, Día 4: Inmutabilidad

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 51, Día 4: *Inmutabilidad*), `FUNDAMENTALS/S51D4_INMUTABILIDAD.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño defensivo):**
  - Amenazas que detiene y que no detiene una copia inmutable.
  - Inmutabilidad y aislamiento.
  - Bloqueo de objetos: *governance*, *compliance* y retención legal.
  - Retención del bloqueo y de la herramienta.
  - Separación de funciones, claves y metadatos.
  - Entorno limpio, detección temprana y comprobación.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Programa de pruebas de desastre → Semana 51, Día 5; auditoría de copias → Semana 52.
  - Servicios de nube e IAM → Semanas 61 y 62; seguridad avanzada → Semanas 65 y 72.
  - Copias externas (Semana 51, Día 3) y planes de recuperación (Semana 51, Día 2) se dan por conocidos.

---

## Sección teórica

1. ¿Qué garantiza una copia inmutable y qué no garantiza sobre su contenido?

2. Diferencia inmutabilidad, aislamiento físico y aislamiento lógico.

3. Compara los modos *governance* y *compliance*.

4. ¿Por qué un *compliance* demasiado largo también es un riesgo?

5. ¿Por qué las réplicas y los *snapshots* corrientes no bastan frente a un atacante?

6. ¿Cómo debe elegirse la duración del bloqueo?

7. ¿Por qué las claves de cifrado forman parte del modelo de amenazas?

8. ¿Qué es un entorno limpio y por qué no se restaura directamente en producción?

9. ¿Por qué un cambio brusco en la compresión de las copias puede ser una señal de ataque?

---

## Sección práctica

**Ejercicio 1. Evaluar amenazas.** Hay copias externas con *compliance* de 35 días. ¿Protegen? Matiza:

a) Un atacante usa la credencial del agente de copias.
b) El administrador de la cuenta intenta borrar el contenedor.
c) Un empleado borró una tabla hace 10 días.
d) El atacante alteró datos hace 50 días y se descubre hoy.
e) El atacante destruye la clave de cifrado.

**Ejercicio 2. Calcular la retención.** Hay una copia completa diaria de 500 GB. La intrusión fue el 1 de marzo y se detectó el 29 de marzo.

a) ¿Cuántos días estuvo dentro el atacante?
b) Con un bloqueo de 14 días, ¿de qué fecha es la copia protegida más antigua el día 29? ¿Sirve?
c) ¿Y con 35 días?
d) Calcula el almacenamiento aproximado para 35 días, sin deduplicación.
e) Propón una combinación más económica que conserve puntos antiguos.

**Ejercicio 3. Alinear las retenciones.** Indica el resultado y la corrección:

a) Bloqueo de 35 días; la herramienta expira a los 14.
b) Bloqueo de 35 días; pgBackRest conserva seis copias completas semanales.
c) Bloqueo de 7 días; la herramienta conserva 60.
d) `DELETE OBSOLETE` de RMAN falla en varias piezas. ¿Es una avería?
e) Se bloquean las copias base, pero no el WAL. ¿Qué puede hacer el atacante?

**Ejercicio 4. Revisar la configuración.**

```text
Contenedor en la cuenta de producción. Versionado: activado. Object Lock: GOVERNANCE, 10 días.
Agente: PutObject, GetObject, DeleteObject, PutLifecycleConfiguration, BypassGovernanceRetention.
Clave de cifrado: archivo en el servidor de base de datos.
```

a) Encuentra cinco debilidades.
b) Escribe la lista de permisos que dejarías al agente.
c) ¿Qué permisos denegarías de forma explícita?
d) ¿Cuándo aceptarías conceder `DeleteObject`?
e) Describe la prueba que demuestra que el bloqueo funciona y el resultado esperado.

**Ejercicio 5. Responder a un ataque.** Se cifran los servidores y desaparece el repositorio local. Existe el repositorio inmutable.

a) Ordena: restaurar en entorno limpio, elegir el punto, aislar, analizar el contenido, reconectar, conservar evidencias.
b) ¿Quién decide el punto de recuperación y con qué información?
c) ¿Qué revisas en PostgreSQL y en Oracle antes de reconectar? Da cinco elementos.
d) ¿Qué credenciales usas?
e) Un cliente ejerció su derecho de supresión la semana anterior y reaparece en la copia. ¿Qué haces?
f) Define tres alertas que habrían avisado antes.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | No se modifica ni borra durante el plazo; puede contener datos ya dañados. |
| T2 | No alterable; desconectada; separada en cuenta, red y credenciales. |
| T3 | Un permiso especial puede anularlo; nadie puede hasta que venza. |
| T4 | Coste inevitable y conflicto con obligaciones de borrado. |
| T5 | Propagan los cambios o puede borrarlos un administrador. |
| T6 | Mayor que el tiempo probable de detección, según coste y normativa. |
| T7 | Sin ellas, una copia intacta no se puede leer. |
| T8 | Red y sistemas verificados y aislados; evita reinfectar. |
| T9 | Los datos cifrados apenas se comprimen. |
| P1 | a) Sí, no puede borrar lo bloqueado. b) Sí, durante el plazo. c) Sí, si hay copia y WAL anteriores. d) No necesariamente: todas pueden ser posteriores. e) No: hay que custodiar y proteger la clave. |
| P2 | a) 28. b) 15 de marzo; no, es posterior a la intrusión. c) 22 de febrero: sí, hay copias anteriores. d) 17,5 TB. e) Incrementales y copias semanales o mensuales con retención más larga. |
| P3 | a) Errores al borrar y espacio ocupado: alinear. b) Correcto: conserva unos 42 días. c) Solo protege 7 días: ampliar el bloqueo. d) No, si siguen protegidas: coordinar políticas. e) Impedir la recuperación hasta un punto e incluso la coherencia: proteger ambos. |
| P4 | a) Misma cuenta, modo anulable, plazo corto, permisos excesivos y clave local. b) `PutObject`, `GetObject` y `ListBucket`. c) Cambios de retención, bloqueo, política, ciclo de vida y borrado del contenedor. d) Para expirar objetos ya no protegidos, con bloqueo activo. e) Intentar borrar una versión protegida: acceso denegado. |
| P5 | a) Aislar, conservar evidencias, elegir, restaurar, analizar y reconectar. b) Seguridad y negocio, con análisis del inicio y pérdida estimada. c) Usuarios, privilegios, funciones, tareas, datos y configuración. d) Nuevas o de emergencia, no las de producción. e) Repetir la supresión y documentarla. f) Borrados, cambios de política, pico de redo o caída de compresión. |
