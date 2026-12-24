# Examen diario — Semana 54, Día 1: Python para DBA

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 54, Día 1: *Python para DBA*), `FUNDAMENTALS/S54D1_PYTHON_PARA_DBA.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de estructura y uso seguro):**
  - Elección entre Bash y Python.
  - Entornos virtuales y versiones fijas.
  - Interfaz común de los controladores.
  - Organización por capas, configuración y secretos.
  - Excepciones, gestores de contexto y comandos externos.
  - Registro, fechas, tipos, paralelismo y pruebas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - psycopg → Semana 54, Día 2; python-oracledb → Día 3; reportes → Día 4; API → Día 5.
  - Versionado → Semana 55; despliegue con Ansible → Semana 56; contenedores → Semana 57.
  - Bash, errores, registro y planificación (Semana 53) se dan por conocidos.

---

## Sección teórica

1. ¿Cuándo elegirías Bash y cuándo Python?

2. ¿Por qué no se instalan paquetes en el Python del sistema?

3. ¿Qué aportan un entorno virtual y un archivo con versiones fijas?

4. ¿Qué partes comparten los controladores que siguen DB-API 2.0? Da una diferencia entre los dos motores.

5. ¿Por qué se separa la lógica del acceso a los datos?

6. ¿Dónde se capturan las excepciones concretas y dónde una general?

7. ¿Qué garantiza `with` y a qué se parece en Bash?

8. ¿Por qué `subprocess.run` debe recibir una lista y no usar `shell=True`?

9. ¿Por qué se usan fechas con zona horaria y `Decimal` para importes?

---

## Sección práctica

**Ejercicio 1. Elegir la herramienta.** Justifica Bash o Python:

a) Ejecutar una copia y comprobar su código de salida.
b) Comparar 200 bases de ambos motores y crear un Excel.
c) Borrar archivos de log con más de 30 días.
d) Consultar una API, combinar su JSON con una consulta y decidir.
e) Un script de Bash ya tiene 400 líneas y seis arrays asociativos.

**Ejercicio 2. Corregir el código.**

```python
import subprocess, yaml
CLAVE = "Prod2026!"
inv = yaml.load(open("inventario.yaml"))
for s in inv["stanzas"]:
    try:
        r = subprocess.run("pgbackrest --stanza=" + s + " info", shell=True)
        print("OK", s)
    except:
        pass
```

a) Encuentra siete defectos.
b) ¿Por qué imprime `OK` aunque `pgbackrest` falle?
c) Reescribe la llamada con las opciones correctas.
d) Reescribe el tratamiento de errores.
e) ¿De dónde debe salir la contraseña?

**Ejercicio 3. Escribir una comprobación.** La herramienta avisa si la última copia tiene más de 26 horas.

a) Escribe `evaluar_antiguedad(ultimo, ahora, max_horas)`, que devuelva `OK` o `CRITICO`, también si no hay copia.
b) ¿Por qué recibe `ahora` como argumento?
c) Escribe tres pruebas con `pytest`, incluido el límite exacto.
d) `ultimo` no tiene zona y `ahora` sí. ¿Qué ocurre?
e) Escribe el `main` con `argparse`: *stanza*, máximo de horas y código de salida.

**Ejercicio 4. Trabajar en paralelo.** Hay 120 servidores; cada comprobación tarda 3 segundos.

a) Calcula el tiempo en serie y con 8 hilos.
b) Escribe el esquema con `ThreadPoolExecutor`.
c) ¿Cómo evitas que un servidor caído detenga el resto?
d) ¿Pueden compartir los hilos una conexión?
e) Un compañero propone 120 hilos. ¿Qué respondes?

**Ejercicio 5. Organizar el proyecto.**

a) Dibuja la estructura de directorios y explica cada módulo.
b) Escribe los comandos para crear el entorno e instalar las dependencias.
c) Escribe un inventario YAML con una instancia de cada motor, sin secretos.
d) Escribe la `dataclass` de PostgreSQL y explica qué ocurre si aparece un campo desconocido.
e) ¿Cómo se ejecuta desde un timer con el intérprete correcto y dónde queda el registro?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Encadenar comandos sencillos; lógica, datos, API o pruebas. |
| T2 | Lo usa el sistema operativo y podría dañarse. |
| T3 | Aislamiento y el mismo resultado en todos los servidores. |
| T4 | Conexión, cursor, ejecución, lectura y transacciones; cambian los marcadores. |
| T5 | Permite probarla sin bases reales y reutilizarla. |
| T6 | Donde se sabe responder; en el nivel superior, para registrar y salir. |
| T7 | Libera el recurso siempre; `trap EXIT`. |
| T8 | Evita inyección y problemas de comillas. |
| T9 | Evitan comparaciones erróneas y redondeos. |
| P1 | a) Bash. b) Python. c) Bash o `logrotate`. d) Python. e) Migrar a Python por partes, con pruebas. |
| P2 | a) Clave escrita, `yaml.load`, archivo sin cerrar, `shell=True`, sin `check`, sin `timeout`, `except` vacío o sin registro. b) Sin `check=True`, un código distinto de 0 no lanza excepción. c) Lista, `capture_output`, `text`, `check` y `timeout`. d) `CalledProcessError`, `TimeoutExpired` y registro, contando fallos. e) Gestor de secretos o entorno protegido. |
| P3 | a) `None` es crítico; compara con `timedelta`. b) Hace la prueba repetible. c) Reciente, antigua y ausente o límite, con criterio definido para 26 h exactas. d) `TypeError` al restar o comparar. e) `sys.exit(main())` con 0 o distinto de 0. |
| P4 | a) 360 s; 120 / 8 = 15 rondas, unos 45 s. b) `submit` y `as_completed`. c) Capturar el error en cada tarea y devolverlo. d) No: una por hilo o un pool. e) Puede saturar red y cliente; aumentar con medidas. |
| P5 | a) CLI, configuración, registro, acceso, comprobaciones, reportes y pruebas. b) `python3 -m venv` y `pip install -r` con el intérprete del entorno. c) Nombre, servidor o DSN, entorno y nivel. d) Error al crearla: detecta fallos pronto. e) Ruta completa al Python del entorno; stderr llega al journal. |
