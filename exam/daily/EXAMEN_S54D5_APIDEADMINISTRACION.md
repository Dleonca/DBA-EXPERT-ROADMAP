# Examen diario — Semana 54, Día 5: API de administración

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 54, Día 5: *API de administración*), `FUNDAMENTALS/S54D5_API_DE_ADMINISTRACION.md`.
- **Motores involucrados:** PostgreSQL (Patroni) y Oracle Database (ORDS).
- **Temas incluidos (nivel de integración y diseño):**
  - Métodos HTTP, códigos e idempotencia.
  - Autenticación y autorización.
  - API de Patroni y Database API de ORDS.
  - Clientes robustos y reintentos.
  - Operaciones asíncronas, bloqueos y conflictos.
  - Diseño, seguridad y auditoría de una API propia.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Construcción de herramientas propias → Semana 54, Día 6 (no se evalúa).
  - Kubernetes y operadores → Semanas 58 y 59; Prometheus → Semana 60; API de las nubes e IAM → Semanas 61 y 62.
  - Python, psycopg, python-oracledb y reportes (Semana 54, Días 1 a 4), Patroni y *runbooks* se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre un método seguro y uno idempotente?

2. ¿Por qué es peligroso reintentar un `POST` de *switchover*?

3. Diferencia los códigos 401, 403, 404, 409 y 503.

4. ¿Por qué una copia bajo demanda responde 202 y no 200?

5. ¿Para qué sirve una clave de idempotencia?

6. ¿Diferencia entre autenticación y autorización?

7. ¿Por qué una API de administración no debe tener una operación «ejecutar SQL»?

8. ¿Por qué se protegen los `POST` de Patroni aunque HAProxy use la misma API?

9. ¿Qué ventaja tiene leer del repositorio DBA y no de producción? ¿Qué inconveniente?

---

## Sección práctica

**Ejercicio 1. Elegir método, ruta y código.**

a) Leer el estado del clúster `pg-erp`.
b) Pedir una copia de `pg-erp`, que tardará dos horas.
c) Consultar el avance de esa copia.
d) Pedir otra copia mientras la primera sigue activa.
e) Un usuario con rol lector pide un *switchover*.
f) Se solicita una instancia que no existe.

**Ejercicio 2. Usar la API de Patroni.**

a) ¿Qué ruta usas para saber si un nodo es primario y qué responde en cada caso?
b) ¿Qué rutas dan los miembros y el historial de cambios?
c) Escribe una función Python que devuelva el primario entre tres nodos, aunque uno no responda.
d) Enumera las comprobaciones antes de llamar a `/switchover`.
e) La llamada agota el tiempo máximo. ¿Qué haces?

**Ejercicio 3. Corregir un cliente.**

```python
import requests
while True:
    r = requests.post("https://db01:8008/switchover", verify=False,
                      auth=("admin", "Clave123"), json={"leader": "pg1", "candidate": "pg2"})
    if r.status_code == 200:
        break
```

a) Encuentra seis problemas.
b) ¿Qué puede ocurrir en el clúster con ese bucle?
c) Reescríbelo de forma segura, con modo simulación.
d) ¿Qué errores y métodos sí reintentarías, y cómo?
e) Una API responde 429 con `Retry-After: 30`. ¿Qué hace un buen cliente?

**Ejercicio 4. Diseñar la petición de copia.**

a) Define el cuerpo de la petición y sus validaciones.
b) Escribe la secuencia desde la petición hasta el resultado.
c) Dos usuarios piden la copia en el mismo instante; ambos comprueban que no hay ninguna activa. ¿Qué ocurre y cómo lo evitas en PostgreSQL?
d) El cliente repite la petición con la misma clave. ¿Qué respondes?
e) El trabajador muere a mitad. ¿Cómo se detecta y qué ocurre con el estado `EN_CURSO`?

**Ejercicio 5. Asegurar la API.**

a) Define tres roles y qué puede hacer cada uno en desarrollo y en producción.
b) Enumera los datos que registras en la auditoría.
c) Una excepción muestra al cliente la cadena de conexión. ¿Cómo lo corriges?
d) Un equipo quiere refrescar su base de pruebas. ¿Qué controles pones sobre origen, destino y datos?
e) Hay que permitir cambios de parámetros. Diseña los límites y la vuelta atrás.
f) Un campo de la respuesta debe cambiar de significado. ¿Cómo lo publicas?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | No modifica; repetirlo deja el mismo resultado. |
| T2 | Pudo haberse ejecutado y se repetiría sobre otro estado. |
| T3 | Sin identidad; sin permiso; no existe; conflicto; no disponible. |
| T4 | Solo se ha aceptado: el trabajo sigue después. |
| T5 | Devuelve el primer resultado y no duplica la acción. |
| T6 | Quién es; qué puede hacer. |
| T7 | Anula los límites y facilita daños o robo de datos. |
| T8 | Las lecturas comprueban salud; las acciones cambian el clúster. |
| T9 | No carga producción y funciona si cae; los datos pueden estar atrasados. |
| P1 | a) `GET`, 200. b) `POST`, 202 con identificador. c) `GET` del trabajo, 200. d) 409. e) 403. f) 404. |
| P2 | a) `/primary`: 200 si es líder, 503 si no. b) `/cluster` y `/history`. c) Tiempo máximo, captura por nodo y `None` si no hay ninguno. d) Clúster sano, líder correcto, candidato apto, retraso bajo y autorización. e) Consultar el estado antes de decidir; no repetir a ciegas. |
| P3 | a) `verify=False`, clave escrita, sin `timeout`, bucle sin límite, sin comprobaciones ni tratamiento de errores. b) Peticiones repetidas o cambios inesperados. c) CA interna, secreto externo, comprobaciones y una sola llamada. d) Errores transitorios en métodos idempotentes, con límite y espera creciente. e) Esperar al menos 30 s. |
| P4 | a) Tipo de una lista y motivo con longitud. b) Validar, autorizar, encolar, 202, ejecutar y consultar. c) Dos trabajos: índice único parcial sobre activos o bloqueo asesor, en una transacción. d) El trabajo original, sin crear otro. e) Latido y tiempo máximo; marcarlo para revisión y comprobar la copia real antes de repetir. |
| P5 | a) Lector, operador y administrador, con más control en producción. b) Identidad, operación, parámetros sin secretos, hora, resultado y correlación. c) Mensaje general y detalle interno sin clave; cambiar la credencial. d) Destino nunca productivo, propietario autorizado, datos protegidos y bloqueo. e) Lista permitida, rangos, valor anterior, aprobación y registro. f) Nueva versión, aviso y convivencia temporal. |
