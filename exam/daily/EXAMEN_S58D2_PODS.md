# Examen diario — Semana 58, Día 2: Pods

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 58, Día 2: *Pods*), `FUNDAMENTALS/S58D2_PODS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de configuración y diagnóstico):**
  - Contenedores principales, de inicio, auxiliares y efímeros.
  - Ciclo de vida y reinicios.
  - *Probes* de arranque, disponibilidad y vida.
  - Recursos y clases de calidad.
  - Memoria compartida, seguridad y parada.
  - Particularidades de Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Services → Semana 58, Día 3; Persistent Volumes → Día 4; Secrets → Día 5.
  - Operadores → Semana 59; métricas y Prometheus → Semana 60.
  - Kubernetes básico (Semana 58, Día 1), Docker (Semana 57) y memoria de PostgreSQL se dan por conocidos.

---

## Sección teórica

1. ¿Qué comparten los contenedores de un mismo Pod?

2. ¿Qué diferencia hay entre un contenedor de inicio y un *sidecar*?

3. ¿Qué ocurre cuando falla cada una de las tres *probes*?

4. ¿Por qué una *liveness* agresiva puede empeorar una caída?

5. ¿Qué diferencia hay entre `requests` y `limits`?

6. ¿Qué ocurre al superar el límite de CPU y qué ocurre al superar el de memoria?

7. ¿Qué exige la clase Guaranteed?

8. ¿Qué pasos sigue la parada de un Pod?

9. ¿Para qué sirve un contenedor efímero de depuración?

---

## Sección práctica

**Ejercicio 1. Revisar una configuración.**

```yaml
containers:
  - name: postgres
    image: postgres:latest
    args: ["-c", "shared_buffers=3GB", "-c", "max_connections=500"]
    resources:
      requests: { memory: 1Gi }
      limits:   { memory: 4Gi, cpu: 500m }
    livenessProbe:
      exec: { command: ["pg_isready"] }
      periodSeconds: 5
      timeoutSeconds: 1
      failureThreshold: 2
```

a) Encuentra siete problemas.
b) ¿Qué clase de calidad tiene?
c) ¿Cuánto tarda aproximadamente en reiniciarse si PostgreSQL deja de responder?
d) PostgreSQL necesita 12 minutos de recuperación. Describe lo que ocurre.
e) Reescribe los recursos y las *probes*.

**Ejercicio 2. Calcular.**

a) Con `periodSeconds: 10`, ¿qué `failureThreshold` cubre 45 minutos de recuperación?
b) Un contenedor tiene 4 GiB de límite, 1 GiB de `shared_buffers`, 100 conexiones con 16 MB de `work_mem` usado una vez y 1 GiB de `/dev/shm` lleno. Calcula el uso aproximado.
c) ¿Qué memoria falta en ese cálculo?
d) `preStop` tarda 150 segundos y el periodo de gracia es de 120. ¿Qué ocurre?
e) Propón un valor correcto y justifícalo.

**Ejercicio 3. Escribir comprobaciones.** Para una réplica:

a) Escribe la *startupProbe*.
b) Escribe la *readinessProbe*, que falle si no acepta consultas.
c) Añade a la idea de disponibilidad un límite de retraso de 30 segundos. ¿Qué cuidado tienes si el primario no recibe escrituras?
d) Escribe una *livenessProbe* prudente.
e) ¿Por qué no se debe reiniciar una réplica solo porque va retrasada?

**Ejercicio 4. Preparar una réplica.**

a) Escribe un contenedor de inicio que use `pg_basebackup` solo si no hay datos.
b) La copia se interrumpe a la mitad. ¿Qué queda y qué ocurre al reintentar?
c) Escribe el contexto de seguridad: usuario 999, sin `root` y sin escalado.
d) Un volumen con millones de archivos tarda 20 minutos en montarse. ¿Qué campo revisas?
e) Escribe el volumen en memoria para `/dev/shm`.

**Ejercicio 5. Diagnosticar.**

a) `Last State: Terminated, Reason: OOMKilled`. Escribe los comandos y dos soluciones.
b) Hay picos de latencia sin errores y el límite de CPU es bajo. ¿Qué ocurre?
c) Un Pod Oracle se reinicia siempre a los cinco minutos de su primera creación. ¿Causa probable?
d) Aparece `ImagePullBackOff` con una imagen de Oracle. Da dos causas.
e) El exportador de métricas falla y todo el Pod deja de estar listo. ¿Por qué y qué decides?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Red y, si se configuran, volúmenes; el mismo nodo. |
| T2 | Termina antes del principal; lo acompaña. |
| T3 | Reinicio si se agota; retirada del tráfico; reinicio. |
| T4 | Interrumpe la recuperación una y otra vez. |
| T5 | Reserva para planificar; máximo permitido. |
| T6 | Se frena; se termina. |
| T7 | CPU y memoria con reserva igual al límite en todos los contenedores. |
| T8 | Retirar del tráfico, `preStop`, señal y `SIGKILL` al agotar el plazo. |
| T9 | Investigar con herramientas ausentes, sin reiniciar. |
| P1 | a) `latest`, reserva baja, búferes altos, muchas conexiones, CPU limitada, *liveness* agresiva, sin *startup* ni *readiness*, sin `/dev/shm` ni parada. b) Burstable. c) Unos 10 s, más el tiempo de la prueba. d) Reinicios que no dejan terminar. e) Reserva igual al límite, *startup* amplia y *liveness* prudente. |
| P2 | a) 270. b) 1 + 1,6 + 1: unos 3,6 GiB. c) Procesos, catálogo, mantenimiento, caché y más operaciones. d) `SIGKILL` a los 120 s, sin terminar bien. e) Más de 150 s, por ejemplo 180 o 240: incluye `preStop`. |
| P3 | a) `pg_isready` con margen. b) `psql` con `SELECT 1` y tiempo límite. c) Comparar WAL recibido y aplicado: el reloj crece sin escrituras. d) Periodos largos y varios fallos. e) El reinicio no recupera el retraso y puede aumentarlo. |
| P4 | a) Comprobar `PG_VERSION`, copiar y usar `-R`. b) Puede quedar un directorio parcial: copiar en uno temporal o limpiar de forma controlada. c) `runAsUser`, `runAsNonRoot` y `allowPrivilegeEscalation: false`. d) `fsGroupChangePolicy: OnRootMismatch`. e) `emptyDir` con `medium: Memory` y límite. |
| P5 | a) `describe`, `logs --previous` y `top`; bajar parámetros o subir el límite. b) Freno de CPU. c) *Probe* que no cubre la creación. d) Credenciales, licencia, nombre o descarga lenta. e) El Pod exige todos los contenedores listos: revisar esa *probe* o separar el exportador. |
