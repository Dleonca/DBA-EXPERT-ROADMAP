# Examen diario — Semana 8, Día 4: Packages

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 8, Día 4: *Packages*), `FUNDAMENTALS/S8D4_PACKAGES.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo en la tabla de equivalencias final del material.
- **Temas incluidos (nivel de diseño y operación):**
  - Especificación y cuerpo; visibilidad pública y privada.
  - Sobrecarga y sus reglas (`PLS-00307`); sección de inicialización y sus riesgos.
  - Dos objetos en el diccionario; el cortafuegos de dependencias.
  - El paquete en memoria (shared pool frente a UGA); estado del paquete y su ciclo de vida.
  - `SERIALLY_REUSABLE`; tipos de paquete en SQL (12c+); paquetes suministrados (`STANDARD`, `DBMS_STANDARD`, `DBMS_SESSION`).
  - `ORA-04068` y las estrategias de mitigación; recompilar un paquete en uso (`library cache pin/lock`, `ORA-04021`).
  - Cursores de paquete; estado del paquete con pools de conexiones; orden de compilación en despliegues.
  - Patrones de diseño; diseño de la especificación; alternativas al estado de sesión (contextos, `SET_IDENTIFIER`).
  - Ofuscación (*wrap*); equivalencias en PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Triggers y excepciones (paquete de errores en detalle) → Semana 8, Día 5.
  - PL/SQL avanzado → Semana 12.
  - Instalación de catálogos y parches → Semana 18.
  - Usuarios, roles, contextos y VPD como seguridad → Semana 21; seguridad avanzada → Semanas 65 y 72.
  - Shared pool, UGA y large pool en profundidad → Semana 31.
  - Shared server frente a dedicated server en la práctica → Semana 18, Día 3; pools de conexiones → Semana 50.
  - Edition-Based Redefinition → Semana 71; migración Oracle→PostgreSQL → Mes 17.
  - No se pide escribir paquetes completos.

---

## Sección teórica

1. Explica la diferencia entre la especificación y el cuerpo de un paquete. ¿Puede existir un paquete sin cuerpo? ¿A qué nivel se define `AUTHID`?

2. Explica la visibilidad de los elementos según dónde se declaren y su persistencia. ¿Por qué se recomienda exponer subprogramas y no variables en la especificación?

3. Explica las reglas de sobrecarga en un paquete. ¿Por qué tipos de la misma familia o los valores por defecto pueden producir `PLS-00307`?

4. ¿Cuándo se ejecuta la sección de inicialización? Enumera sus usos y sus riesgos.

5. Explica el **cortafuegos de dependencias**. ¿Qué ocurre con las unidades dependientes al modificar solo el cuerpo y al modificar la especificación? ¿Por qué esto supone una gran diferencia frente a los subprogramas independientes?

6. Explica dónde residen el código compilado y el estado del paquete en memoria. ¿Por qué un paquete muy grande o con mucho estado puede ser un problema?

7. Define el **estado del paquete** y su ciclo de vida. ¿Es transaccional? ¿Cuándo se pierde? ¿Qué es un paquete sin estado?

8. Explica por qué aparece `ORA-04068` tras desplegar un paquete con estado. ¿Por qué es especialmente problemático con pools de conexiones? Enumera cuatro estrategias de mitigación.

9. ¿Qué ocurre al recompilar un paquete que otras sesiones están ejecutando? ¿Qué eventos de espera aparecen y qué error puede producirse?

---

## Sección práctica

**Ejercicio 1. Diseño de un paquete.** Debes crear `pkg_facturacion` con: un subprograma público para emitir facturas, una función pública para calcular impuestos con versiones para un importe y para un importe con tasa explícita, una función auxiliar interna de redondeo y una caché de tasas cargada al inicio.

a) Indica qué va en la especificación y qué en el cuerpo.
b) ¿Dónde ubicarías la caché de tasas y cómo se cargaría?
c) ¿Es válida la sobrecarga de la función de impuestos? ¿Qué riesgo habría con un parámetro opcional?
d) Este paquete se despliega con frecuencia. ¿Qué problema causará la caché y cómo rediseñarías el estado para evitarlo?
e) Si la caché ocupa 50 MB por sesión y hay 500 sesiones, ¿cuánta memoria consume? ¿Dónde reside?

**Ejercicio 2. Despliegues.** Analiza:

a) Se corrige un error en el cuerpo de `pkg_pedido` sin cambiar la especificación. ¿Se invalidan los procedimientos y vistas que lo usan?
b) Se añade un parámetro a un procedimiento público. ¿Qué se invalida?
c) Se añade un nuevo procedimiento público al final de la especificación. ¿Qué ocurre con el seguimiento de grano fino?
d) Describe el orden de despliegue recomendado entre tipos, especificaciones, cuerpos y recompilación.
e) Un trabajo nocturno lleva tres horas ejecutando un subprograma del paquete y se intenta desplegar una nueva versión. ¿Qué ocurre?

**Ejercicio 3. Diagnóstico de `ORA-04068`.** Tras desplegar un paquete a las 10:00, la aplicación (con un pool de 200 conexiones) registra cientos de errores `ORA-04068` en los minutos siguientes, y luego dejan de aparecer.

a) Explica la secuencia que produce el error y por qué desaparece.
b) ¿Por qué un paquete sin variables ni cursores a nivel de paquete no produciría el error?
c) Propón una solución de diseño y una operativa para el próximo despliegue.
d) ¿Qué mecanismo permitiría desplegar sin que las sesiones existentes fallen?

**Ejercicio 4. Estado de sesión y pools.** Analiza:

a) Un paquete guarda en una variable el "usuario actual" de la aplicación; con un pool de conexiones, un usuario ve datos de otro. ¿Por qué?
b) ¿Cómo debe limpiarse el estado al devolver la sesión al pool?
c) Compara variables de paquete, contextos de aplicación de sesión, contextos globales, tablas temporales y `SET_IDENTIFIER` según su alcance y si sobreviven a la recompilación.
d) Un cursor de paquete se abre en una llamada y se olvida cerrarlo en un manejador de excepciones. ¿Qué consecuencia tiene?
e) ¿Qué efecto tiene `PRAGMA SERIALLY_REUSABLE` sobre el estado y qué limitaciones tiene?

**Ejercicio 5. Patrones y migración.** Analiza:

a) Explica para qué sirven los paquetes de API, de acceso a tabla (TAPI), de constantes, de errores y de registro. ¿Qué riesgo tiene el TAPI?
b) Un proveedor entrega su paquete ofuscado con `wrap`. ¿Protege secretos? ¿Qué dificulta al DBA?
c) Se migra un paquete con estado, sobrecarga e inicialización a PostgreSQL. Indica el equivalente de: agrupación, elementos privados, sobrecarga, constantes, variables de sesión e inicialización.
d) ¿Qué extensión de PostgreSQL emula parte de los paquetes suministrados de Oracle?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | La especificación es la interfaz pública, solo declaraciones; el cuerpo es la implementación más los elementos privados y la inicialización. Puede existir solo especificación (tipos, constantes). `AUTHID` se define a nivel de paquete. |
| T2 | Especificación: público, durante la sesión. Cuerpo a nivel de paquete: privado, durante la sesión. Subprograma: durante la llamada. Las variables en el cuerpo se acceden con getters y setters, lo que da control y estabilidad. |
| T3 | Deben diferir en número, orden o familia de tipos, no solo en modo o nombre. La misma familia o los valores por defecto hacen que una llamada coincida con dos versiones. |
| T4 | Una vez por sesión, en la primera referencia a cualquier elemento. Usos: cargar referencias y valores de sesión. Riesgos: fallo de inicialización, sin `COMMIT` ni efectos laterales, coste en cada sesión nueva. |
| T5 | Los dependientes dependen de la especificación: cambiar el cuerpo no invalida nada; cambiar la especificación invalida el cuerpo y los dependientes. Con subprogramas independientes, cada cambio afecta a todos los llamantes. |
| T6 | Código en la shared pool, compartido; estado en la UGA (PGA en dedicated, SGA/large pool en shared). Se carga entero y el estado se multiplica por sesiones. |
| T7 | Variables y cursores a nivel de paquete por sesión: se crea en la primera referencia, persiste entre llamadas y transacciones, no es transaccional, se pierde al terminar la sesión, con `RESET_PACKAGE` o al recompilar. Sin estado = sin variables ni cursores (solo constantes literales). |
| T8 | Recompilar invalida el estado instanciado y cada sesión falla una vez antes de reinicializarse; un pool mantiene sesiones vivas durante días. Mitigación: paquetes sin estado, separar el estado, contextos, reintento, renovar el pool, EBR. |
| T9 | El DDL espera a las ejecuciones (*library cache pin*), las nuevas llamadas esperan al DDL (*library cache lock*): cola; `ORA-04021` por timeout. |
| P1 | a) Especificación: emitir y las dos sobrecargas de impuestos. Cuerpo: redondeo privado, caché e implementaciones. b) Colección privada en el cuerpo cargada en la inicialización. c) Sí, por número de parámetros; un parámetro opcional crearía ambigüedad. d) `ORA-04068`: separar la caché en un paquete estable, usar contexto global o `RESULT_CACHE`. e) 25 GB en la UGA. |
| P2 | a) No. b) La especificación, el cuerpo y los dependientes. c) No invalida a quien no usa el nuevo elemento. d) Tipos y especificaciones → cuerpos y procedimientos → `UTL_RECOMP`. e) El DDL espera o falla con `ORA-04021`: usar una ventana o EBR. |
| P3 | a) Recompilación, estado obsoleto, primera llamada de cada sesión falla y la siguiente reinicializa. b) No hay estado que descartar. c) Separar el estado o paquete sin estado; reintento en la aplicación o renovar el pool. d) EBR. |
| P4 | a) El estado persiste en la sesión del pool y se hereda entre peticiones. b) `RESET_PACKAGE` o `MODIFY_PACKAGE_STATE(REINITIALIZE)`, o no depender del estado. c) Paquete: sesión, no sobrevive. Contexto de sesión: sesión, sobrevive. Global: instancia, sobrevive. Tablas temporales: sesión o transacción, sobreviven. `SET_IDENTIFIER`: sesión, sobrevive. d) Queda abierto entre llamadas: fuga de cursores (`OPEN_CURSORS`) y estado incorrecto. e) El estado dura solo una llamada; ahorra memoria; no se puede usar desde triggers ni desde SQL en algunos contextos. |
| P5 | a) API: interfaz de negocio. TAPI: CRUD por tabla, con riesgo de procesamiento fila a fila. Constantes: sin estado. Errores: códigos uniformes. Registro: transacciones autónomas. b) No es cifrado y es reversible; dificulta el diagnóstico (aunque el SQL se ve en `V$SQL`). c) Esquema, esquema sin privilegios, funciones sobrecargadas, funciones IMMUTABLE o tablas, `SET app.x`/`current_setting` o tablas temporales, inicialización explícita o perezosa. d) `orafce`. |
