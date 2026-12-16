# Actividad práctica — Semana 54, Día 1: Python para DBA

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S54D1_PYTHON_PARA_DBA.md`).

## 1. Organizar una herramienta

Vas a construir `dbacheck`, una herramienta que lee un inventario YAML de 120 bases, comprueba su estado en paralelo y genera un resumen. Diseña la organización del proyecto (estructura de directorios), las capas del programa (CLI, configuración, lógica, datos, salida), el entorno virtual y la fijación de dependencias, la gestión de secretos y la forma de desplegarla. Explica por qué no instalarías nada en el Python del sistema.

## 2. Revisar código peligroso

Explica el riesgo de cada práctica y la alternativa del material:

a) `subprocess.run(f"pg_dump {base} > {archivo}", shell=True)` con `base` recibida como argumento.
b) `yaml.load(open("inventario.yml"))`.
c) Guardar importes de facturación como `float`.
d) Comparar fechas sin zona horaria entre servidores de distintos países.
e) Compartir una única conexión a la base entre 10 hilos.
f) Usar `print` para todo el registro de la herramienta.

## 3. Excepciones y recursos

Diseña el tratamiento de errores de la herramienta: qué excepciones capturarías y dónde, cómo usarías gestores de contexto para conexiones y archivos, qué opciones (`check`, `timeout`) usarías al invocar comandos externos y qué código de salida devolvería la herramienta en cada caso.

## 4. Calidad y pruebas

a) Explica qué lógica de la herramienta probarías con pruebas unitarias y cómo la separarías de las llamadas a la base de datos.
b) Indica qué herramientas de calidad del código aplicarías.
c) Explica cuándo seguirías usando Bash en lugar de Python según la comparación del material.
d) Describe la interfaz DB-API 2.0 y por qué facilita trabajar con distintos controladores.
