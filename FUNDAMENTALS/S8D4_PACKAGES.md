# Packages en Oracle

> **Mes 2 — SQL avanzado y programación de bases de datos.**
> **Alcance de este documento:** se estudian los **paquetes** (*packages*) de PL/SQL: su división en **especificación** y **cuerpo**, los elementos públicos y privados, la **sobrecarga**, la **sección de inicialización**, el **estado del paquete** en la sesión (dónde vive, cuándo se inicializa, cuándo se pierde y el error `ORA-04068`), `SERIALLY_REUSABLE`, la reducción de **invalidaciones** en cascada, el uso de tipos de paquete en SQL, y los patrones de diseño y operación habituales en sistemas empresariales. Los fundamentos de PL/SQL se estudiaron en [S8D1](S8D1_PLSQL_ORACLE.md); los bloques en [S8D2](S8D2_BLOQUES_ANONIMOS.md); los procedimientos y funciones (parámetros, `AUTHID`, funciones en SQL, transacciones autónomas) en [S8D3](S8D3_PROCEDURES_FUNCTIONS.md); triggers y excepciones en [S8D5](S8D5_TRIGGERS_EXCEPCIONES.md). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Un **paquete** es un objeto del esquema que **agrupa** elementos PL/SQL relacionados: procedimientos, funciones, tipos, constantes, variables, cursores y excepciones. Se compone de dos partes que se crean por separado:

- La **especificación** (*package specification*, `CREATE PACKAGE`): la **interfaz pública**. Declara lo que otros programas pueden usar.
- El **cuerpo** (*package body*, `CREATE PACKAGE BODY`): la **implementación**. Contiene el código de los subprogramas declarados en la especificación y, además, elementos **privados** que solo se usan dentro del paquete.

```sql
CREATE OR REPLACE PACKAGE ventas.pkg_pedido AS
    PROCEDURE registrar (p_cliente_id NUMBER, p_total NUMBER, p_pedido_id OUT NUMBER);
    FUNCTION  total_cliente (p_cliente_id NUMBER) RETURN NUMBER;
END pkg_pedido;
/

CREATE OR REPLACE PACKAGE BODY ventas.pkg_pedido AS
    PROCEDURE registrar (p_cliente_id NUMBER, p_total NUMBER, p_pedido_id OUT NUMBER) IS
    BEGIN
        -- implementación
    END registrar;

    FUNCTION total_cliente (p_cliente_id NUMBER) RETURN NUMBER IS
    BEGIN
        -- implementación
    END total_cliente;
END pkg_pedido;
/
```

Los paquetes son, en la práctica, la **forma estándar** de organizar el código PL/SQL en sistemas Oracle profesionales. La propia base de datos está construida sobre ellos: `DBMS_STATS`, `DBMS_SCHEDULER`, `DBMS_METADATA`, `UTL_FILE` y cientos más son paquetes, e incluso las funciones y tipos básicos del lenguaje (`TO_CHAR`, `NVL`, `VARCHAR2`) están declarados en el paquete **`STANDARD`**.

Ventajas de los paquetes frente a los subprogramas independientes ([S8D3](S8D3_PROCEDURES_FUNCTIONS.md)):

| Ventaja | Explicación |
| --- | --- |
| **Modularidad** | La lógica relacionada vive junta, con un nombre que la identifica (`pkg_facturacion`) |
| **Encapsulación** | Solo lo declarado en la especificación es visible; los detalles internos quedan ocultos y pueden cambiar sin afectar a quien usa el paquete |
| **Menos invalidaciones** | Cambiar el cuerpo **no invalida** a quienes dependen del paquete; solo los cambios en la especificación lo hacen |
| **Sobrecarga** | Varios subprogramas con el mismo nombre y distintos parámetros, imposible con subprogramas independientes |
| **Estado de sesión** | Variables y cursores del paquete persisten durante toda la sesión |
| **Rendimiento** | Al usar por primera vez cualquier elemento, el paquete completo se carga en memoria; las llamadas siguientes no requieren acceder al diccionario |
| **Gestión de privilegios** | Un solo `GRANT EXECUTE` sobre el paquete da acceso a toda su interfaz pública |

Para un DBA, los paquetes son importantes porque:

- Son la unidad de **despliegue** de la mayoría del código: su orden de compilación (especificación antes que cuerpo), su validez y su impacto en las sesiones activas son preocupaciones operativas diarias.
- El **estado de paquete** consume memoria de cada sesión y se pierde al recompilar, lo que produce el error **`ORA-04068`** en las aplicaciones en producción tras un despliegue: uno de los incidentes más característicos de Oracle.
- Los **paquetes suministrados** (`DBMS_*`, `UTL_*`) son la principal herramienta de administración.

---

## 2. Fundamentos y conceptos

### 2.1. Especificación del paquete

La especificación declara los elementos **públicos**:

```sql
CREATE [OR REPLACE] [EDITIONABLE | NONEDITIONABLE] PACKAGE [esquema.]nombre
    [AUTHID {DEFINER | CURRENT_USER}]
    [ACCESSIBLE BY (unidades)]
{IS | AS}
    -- tipos públicos
    TYPE t_resumen IS RECORD (...);
    -- constantes públicas
    c_iva CONSTANT NUMBER := 0.19;
    -- variables públicas (estado visible desde fuera; desaconsejadas)
    g_modo_depuracion BOOLEAN := FALSE;
    -- excepciones públicas
    e_saldo_insuficiente EXCEPTION;
    -- cursores públicos
    CURSOR c_pendientes RETURN pedido%ROWTYPE;
    -- cabeceras de subprogramas públicos
    PROCEDURE registrar (...);
    FUNCTION  calcular  (...) RETURN NUMBER;
END [nombre];
/
```

- Solo contiene **declaraciones**; no contiene código ejecutable (salvo las expresiones de inicialización de constantes y variables).
- Un paquete puede tener **solo especificación**, sin cuerpo, si únicamente declara tipos, constantes, variables y excepciones (por ejemplo, un paquete de constantes).
- El atributo `AUTHID` se define **a nivel de paquete** y se aplica a todos sus subprogramas ([S8D3](S8D3_PROCEDURES_FUNCTIONS.md), sección 3.1).

### 2.2. Cuerpo del paquete

```sql
CREATE [OR REPLACE] PACKAGE BODY [esquema.]nombre
{IS | AS}
    -- elementos privados: solo visibles dentro del cuerpo
    TYPE t_cache IS TABLE OF NUMBER INDEX BY VARCHAR2(30);
    g_cache t_cache;

    FUNCTION auxiliar (...) RETURN ... IS ... END;      -- subprograma privado

    -- implementación de los subprogramas públicos
    PROCEDURE registrar (...) IS ... END registrar;
    FUNCTION  calcular  (...) RETURN NUMBER IS ... END calcular;

[BEGIN
    -- sección de inicialización: se ejecuta una vez por sesión
    ...]
END [nombre];
/
```

- Cada subprograma declarado en la especificación debe implementarse en el cuerpo con una cabecera **idéntica** (mismos nombres, modos y tipos de parámetros).
- Los elementos declarados **solo en el cuerpo** son **privados**.
- Como en cualquier sección declarativa, cada elemento debe declararse **antes** de usarse; si dos subprogramas privados se llaman mutuamente, se usa una **declaración anticipada** (*forward declaration*).

### 2.3. Visibilidad: público frente a privado

| Elemento declarado en | Visible desde | Persistencia |
| --- | --- | --- |
| **Especificación** | El cuerpo del paquete y cualquier unidad con `EXECUTE` sobre el paquete (`paquete.elemento`) | Durante la sesión (variables y cursores) |
| **Cuerpo**, a nivel de paquete | Solo el cuerpo del paquete | Durante la sesión |
| **Dentro de un subprograma** | Solo ese subprograma | Durante cada llamada |

Desde fuera, los elementos públicos se referencian con el nombre del paquete: `ventas.pkg_pedido.registrar(...)`, `pkg_pedido.c_iva`.

La práctica recomendada es **exponer solo subprogramas** (y, si hace falta, tipos y constantes) en la especificación, y mantener las **variables en el cuerpo**, accesibles mediante subprogramas de lectura y escritura (*getters* y *setters*). Una variable pública puede ser modificada por cualquier código con acceso al paquete, lo que hace difícil razonar sobre su valor.

### 2.4. Sobrecarga

Dentro de un paquete pueden existir **varios subprogramas con el mismo nombre** si sus parámetros difieren en número, orden o **familia de tipos**:

```sql
CREATE OR REPLACE PACKAGE util.pkg_formato AS
    FUNCTION formatear (p_valor NUMBER)                    RETURN VARCHAR2;
    FUNCTION formatear (p_valor DATE)                      RETURN VARCHAR2;
    FUNCTION formatear (p_valor DATE, p_mascara VARCHAR2)  RETURN VARCHAR2;
END pkg_formato;
/
```

Reglas:

- Los parámetros deben diferir en algo más que el **modo** (`IN` frente a `OUT`) o el **nombre**.
- Tipos de la misma familia (`VARCHAR2` y `CHAR`, `NUMBER` y `INTEGER`) no permiten distinguir sobrecargas de forma fiable: la llamada puede resultar **ambigua** (`PLS-00307: too many declarations of ... match this call`).
- Los valores por defecto pueden crear ambigüedades: si una versión tiene un parámetro opcional, una llamada sin él puede coincidir con dos versiones.
- La sobrecarga solo es posible en paquetes y en subprogramas locales, no en subprogramas independientes.

La sobrecarga es muy usada en los paquetes suministrados: por ejemplo, `DBMS_OUTPUT.PUT_LINE` o los procedimientos de `DBMS_SQL` tienen versiones para distintos tipos de datos.

### 2.5. Sección de inicialización

El bloque `BEGIN ... END` opcional al final del cuerpo se ejecuta **una sola vez por sesión**, la primera vez que la sesión hace referencia a **cualquier** elemento del paquete (un subprograma, una variable o una constante). Se usa para:

- Cargar en memoria datos de referencia (parámetros, tablas de conversión) en colecciones privadas.
- Calcular valores que dependen de la sesión (usuario, idioma, contexto).
- Inicializar variables complejas.

Riesgos:

- Si la inicialización **falla**, la excepción se propaga a la llamada que la provocó y el paquete puede quedar sin inicializar en esa sesión; las llamadas siguientes reintentan o fallan según el caso. Una inicialización que depende de datos ausentes puede hacer que **todo el paquete** sea inutilizable.
- La inicialización se ejecuta con los privilegios del propietario y en la transacción de la sesión que la provoca; no debe hacer `COMMIT` ni modificaciones con efectos laterales.
- Una inicialización costosa se paga en **cada nueva sesión**: con aplicaciones que abren muchas sesiones cortas, puede tener un impacto notable.

---

## 3. Arquitectura y componentes

### 3.1. Dos objetos en el diccionario

La especificación y el cuerpo son **dos objetos distintos**:

| Objeto | `OBJECT_TYPE` en `DBA_OBJECTS` | Se crea con |
| --- | --- | --- |
| Especificación | `PACKAGE` | `CREATE PACKAGE` |
| Cuerpo | `PACKAGE BODY` | `CREATE PACKAGE BODY` |

Cada uno tiene su propio **estado** (`VALID`/`INVALID`), su código fuente en `DBA_SOURCE` (con `TYPE = 'PACKAGE'` o `'PACKAGE BODY'`) y sus errores en `DBA_ERRORS`. El cuerpo **depende** de la especificación; las demás unidades dependen **solo de la especificación**.

Comandos de compilación:

```sql
ALTER PACKAGE ventas.pkg_pedido COMPILE;                 -- especificación y cuerpo
ALTER PACKAGE ventas.pkg_pedido COMPILE SPECIFICATION;   -- solo la especificación
ALTER PACKAGE ventas.pkg_pedido COMPILE BODY;            -- solo el cuerpo
```

### 3.2. El cortafuegos de dependencias

Esta es la ventaja operativa más importante de los paquetes:

```text
   proc_A ──┐
   proc_B ──┼──► especificación de pkg_pedido ◄── cuerpo de pkg_pedido
   vista_C ─┘           (interfaz)                    (implementación)
```

- Las unidades que usan el paquete (`proc_A`, `proc_B`, `vista_C`) dependen de la **especificación**.
- Si se modifica **solo el cuerpo** (corregir un error, optimizar una consulta, añadir un subprograma privado), la especificación no cambia y **ninguna unidad dependiente se invalida**.
- Si se modifica la **especificación** (añadir un parámetro, cambiar un tipo, añadir un subprograma público), se invalidan el cuerpo y todas las unidades dependientes, que deberán recompilarse.

Desde 11g, el seguimiento de dependencias de grano fino ([S8D1](S8D1_PLSQL_ORACLE.md), sección 3.4) refina esto: añadir un elemento **al final** de la especificación no invalida a las unidades que no lo usan. Aun así, la recomendación es diseñar especificaciones **estables** y concentrar los cambios en los cuerpos.

Con subprogramas independientes, en cambio, cada `CREATE OR REPLACE` es un cambio de "interfaz" para todos sus llamantes. En sistemas grandes, la diferencia entre modificar un cuerpo de paquete (sin invalidaciones) y modificar un procedimiento independiente llamado desde cien sitios (cien invalidaciones y recompilaciones bajo carga) es la diferencia entre un despliegue tranquilo y un incidente.

### 3.3. El paquete en memoria

| Componente | Ubicación | Compartido |
| --- | --- | --- |
| **Código compilado** (especificación y cuerpo) | **Shared pool** (library cache), SGA | Sí, entre todas las sesiones |
| **Estado del paquete**: variables a nivel de paquete, cursores abiertos de paquete, colecciones | **UGA** (*User Global Area*) de la sesión | No: cada sesión tiene su propia copia |

La **UGA** está en la **PGA** del proceso servidor en la configuración habitual (*dedicated server*); en configuraciones de servidor compartido (*shared server*), está en la SGA (en el *large pool*, si está configurado), porque una sesión puede ser atendida por distintos procesos.

Al cargar un paquete:

1. La primera sesión que lo usa provoca su carga **completa** en la shared pool (no solo el subprograma llamado).
2. Cada sesión, en su primera referencia al paquete, **instancia** su estado en su UGA y ejecuta la sección de inicialización.
3. Las sesiones siguientes reutilizan el código ya cargado y crean su propio estado.

Consecuencias:

- Un paquete muy grande se carga **entero** aunque solo se use una función: conviene dividir los paquetes por responsabilidades.
- El estado del paquete multiplica su tamaño por el **número de sesiones**: una colección de 50 MB cargada en la inicialización, con 500 sesiones, son 25 GB de memoria de sesión.
- Los paquetes muy usados pueden **fijarse** en la shared pool con `DBMS_SHARED_POOL.KEEP` para evitar que se expulsen y recarguen bajo presión de memoria.

### 3.4. Estado del paquete y su ciclo de vida

El **estado del paquete** (*package state*) es el conjunto de valores de sus variables, constantes no literales y cursores **a nivel de paquete** (declarados fuera de cualquier subprograma, en la especificación o en el cuerpo) para una sesión. Características:

- Se crea en la **primera referencia** de la sesión al paquete.
- **Persiste entre llamadas** durante toda la sesión: una variable de paquete conserva su valor de una llamada a la siguiente, e incluso entre transacciones.
- **No es transaccional**: un `ROLLBACK` no restaura el valor anterior de una variable de paquete.
- Se **pierde** cuando termina la sesión, cuando se llama a `DBMS_SESSION.RESET_PACKAGE` (o `MODIFY_PACKAGE_STATE`), o cuando el paquete **se recompila** (sección 4.1).

Un paquete que no declara variables ni cursores a nivel de paquete (o solo constantes con valores literales) se considera **sin estado** (*stateless*).

### 3.5. Paquetes `SERIALLY_REUSABLE`

Con `PRAGMA SERIALLY_REUSABLE` (en la especificación y en el cuerpo), el estado del paquete **no** persiste durante la sesión, sino solo durante **una llamada al servidor** (por ejemplo, la ejecución de un bloque anónimo o de una sentencia). Al terminar la llamada, el estado se libera y la memoria puede reutilizarse.

- Reduce el consumo de memoria de sesión para paquetes con estructuras grandes que no necesitan persistir.
- El paquete no puede usarse desde triggers ni desde SQL en algunos contextos, y las variables se reinicializan en cada llamada (lo que puede sorprender a quien espera persistencia).

### 3.6. Tipos de paquete y su uso en SQL

Los tipos declarados en la especificación de un paquete (registros, colecciones) son tipos **PL/SQL**. Históricamente no podían usarse en SQL; desde **12c**:

- Una sentencia SQL estática dentro de PL/SQL puede consultar una **colección de tipo de paquete** con `TABLE()` (por ejemplo, un array asociativo indexado por `PLS_INTEGER`).
- Los parámetros de tipo de paquete pueden enlazarse desde PL/SQL en SQL dinámico.
- Los tipos de paquete pueden usarse como tipos de retorno de funciones *pipelined* ([S8D3](S8D3_PROCEDURES_FUNCTIONS.md), sección 4.5).

Para tipos que deben usarse ampliamente en SQL (columnas, parámetros desde aplicaciones), se siguen creando **tipos de esquema** (`CREATE TYPE`).

### 3.7. Paquetes suministrados por Oracle

| Paquete | Función |
| --- | --- |
| **`STANDARD`** | Declara los tipos, funciones y operadores básicos de PL/SQL (`VARCHAR2`, `TO_CHAR`, `NVL`, `SQLERRM`...); sus elementos se usan sin prefijo |
| **`DBMS_STANDARD`** | Elementos del lenguaje como `RAISE_APPLICATION_ERROR` y funciones de eventos de triggers |
| `DBMS_*` | Administración: estadísticas, planificación, metadatos, redefinición, espacio, recursos, seguridad, replicación... ([S8D1](S8D1_PLSQL_ORACLE.md), sección 5.4) |
| `UTL_*` | Utilidades: archivos, HTTP, correo, codificación, compresión |
| `DBMS_SESSION` | Estado de la sesión: roles, contextos, `RESET_PACKAGE`, `SLEEP` |

Los paquetes suministrados se instalan y actualizan con la base de datos (scripts de catálogo y parches); su código suele estar **ofuscado** (*wrapped*), y su especificación documenta la interfaz.

---

## 4. Funcionamiento interno

### 4.1. Recompilación y pérdida del estado: `ORA-04068`

Cuando un paquete **con estado** se recompila (por un `CREATE OR REPLACE PACKAGE BODY`, un `ALTER PACKAGE ... COMPILE`, o una recompilación automática tras una invalidación), el estado que cada sesión tenía instanciado queda **obsoleto**: corresponde a una versión del código que ya no existe.

La siguiente vez que una de esas sesiones intenta usar el paquete, Oracle:

1. Descarta el estado obsoleto de la sesión.
2. Lanza el error:

```text
ORA-04068: existing state of packages has been discarded
ORA-04061: existing state of package body "VENTAS.PKG_PEDIDO" has been invalidated
ORA-04065: not executed, altered or dropped package body "VENTAS.PKG_PEDIDO"
ORA-06508: PL/SQL: could not find program unit being called: "VENTAS.PKG_PEDIDO"
```

3. En la **siguiente** llamada, el paquete se reinicializa con la nueva versión y funciona con normalidad.

Es decir: tras desplegar una nueva versión de un paquete con estado, **cada sesión existente falla una vez** al usarlo. En aplicaciones con **pools de conexiones** (que mantienen sesiones abiertas durante días), un despliegue produce una oleada de errores `ORA-04068` en las peticiones de los usuarios.

Estrategias para evitarlo o mitigarlo:

| Estrategia | Funcionamiento |
| --- | --- |
| **Paquetes sin estado** | Si el paquete no tiene variables ni cursores a nivel de paquete (solo constantes literales y subprogramas), la recompilación **no** produce `ORA-04068`: no hay estado que descartar |
| **Separar el estado** | Mover las variables de estado a un paquete aparte, que casi nunca cambia; los paquetes con la lógica, que se despliegan con frecuencia, quedan sin estado |
| **Contextos de aplicación** | Guardar los datos de sesión en un **contexto** (`CREATE CONTEXT`, `DBMS_SESSION.SET_CONTEXT`, `SYS_CONTEXT`) en lugar de en variables de paquete; los contextos no se pierden al recompilar paquetes |
| **Reintento en la aplicación** | Capturar `ORA-04068` y repetir la llamada (la segunda vez funciona) |
| **Reiniciar el pool de conexiones** | Tras el despliegue, renovar las sesiones de la aplicación |
| **Redefinición basada en ediciones** (EBR) | Desplegar la nueva versión en una **edición** nueva; las sesiones existentes siguen usando la anterior y las nuevas usan la nueva, sin recompilar el código en uso |

### 4.2. Recompilar un paquete en uso

Además del problema del estado, recompilar un paquete que otras sesiones están **ejecutando** en ese momento requiere un bloqueo exclusivo sobre él en la library cache:

- El `CREATE OR REPLACE PACKAGE BODY` **espera** a que terminen las ejecuciones en curso (evento de espera *library cache pin*), mientras las nuevas llamadas al paquete esperan a su vez al DDL (*library cache lock*): se forma una cola que puede **paralizar** la aplicación durante segundos o minutos.
- Si la espera supera un límite, el DDL falla con `ORA-04021: timeout occurred while waiting to lock object`.
- Un paquete usado por un **proceso largo** (un trabajo nocturno que lleva horas dentro de un subprograma del paquete) no puede recompilarse hasta que ese proceso termine.

Por eso, en sistemas con alta disponibilidad, los despliegues de PL/SQL se hacen en **ventanas de mantenimiento**, con las sesiones de la aplicación detenidas, o mediante **EBR**.

### 4.3. Cursores de paquete

Un cursor declarado **a nivel de paquete** forma parte del estado: si se abre en una llamada, **sigue abierto** en la siguiente, hasta que se cierre explícitamente o termine la sesión. Esto permite, por ejemplo, recorrer un resultado grande en varias llamadas sucesivas, pero también provoca **fugas de cursores**: un cursor de paquete abierto y nunca cerrado consume un cursor de sesión (limitado por `OPEN_CURSORS`, con el error `ORA-01000: maximum open cursors exceeded`) y mantiene la lectura consistente de su consulta (con riesgo de `ORA-01555`).

Regla: cerrar siempre los cursores de paquete en el mismo flujo que los abre (incluidos los manejadores de excepciones), o usar cursores locales en los subprogramas.

### 4.4. El estado del paquete con pools de conexiones

Las aplicaciones modernas usan **pools de conexiones**: un conjunto de sesiones de base de datos que se reutilizan para atender peticiones de distintos usuarios de la aplicación. Con paquetes con estado, esto implica:

- Una petición puede **heredar** el estado que dejó la petición anterior en la misma sesión (por ejemplo, una variable "usuario actual" o "modo de depuración" de otro usuario): una fuente de errores y de **filtración de información** entre usuarios.
- Al devolver la sesión al pool, el estado debe **limpiarse** (`DBMS_SESSION.RESET_PACKAGE`, `DBMS_SESSION.MODIFY_PACKAGE_STATE(DBMS_SESSION.REINITIALIZE)`) o no depender de él.
- Los **contextos de aplicación** con alcance de sesión tienen el mismo problema (deben restablecerse en cada petición), pero los **contextos globales** y las técnicas de *client identifier* (`DBMS_SESSION.SET_IDENTIFIER`) están diseñados para estos escenarios.

### 4.5. Orden de compilación en los despliegues

Como el cuerpo depende de la especificación y otras unidades dependen de las especificaciones, el orden de despliegue habitual es:

1. **Tipos** de esquema y **especificaciones** de paquetes (de las que no dependen de otras primero).
2. **Cuerpos** de paquetes, procedimientos y funciones independientes, triggers.
3. Recompilación de los objetos que hayan quedado inválidos (`UTL_RECOMP`).

Si un cuerpo se compila antes que la especificación modificada de otro paquete que usa, quedará `INVALID` y se recompilará automáticamente más tarde (al usarse o en el paso 3). Los scripts de despliegue suelen separar los archivos de especificación (`.pks`) y de cuerpo (`.pkb`) precisamente para controlar este orden.

---

## 5. Conceptos técnicos importantes

### 5.1. Patrones de diseño con paquetes

| Patrón | Descripción |
| --- | --- |
| **Paquete de API** (*API package*) | Interfaz pública de un área de negocio (`pkg_facturacion`): las aplicaciones solo llaman a sus subprogramas; las tablas quedan ocultas tras `AUTHID DEFINER` ([S8D3](S8D3_PROCEDURES_FUNCTIONS.md), sección 5.2) |
| **Paquete de acceso a tabla** (*table API*, TAPI) | Un paquete por tabla con procedimientos de inserción, actualización, borrado y consulta; útil para centralizar validaciones y auditoría, aunque puede degenerar en procesamiento fila a fila |
| **Paquete de constantes** | Solo especificación, con constantes con nombre (códigos de estado, límites); sin estado, no produce `ORA-04068` |
| **Paquete de errores** | Excepciones con nombre y códigos de error de la aplicación, con un procedimiento para lanzarlos de forma uniforme ([S8D5](S8D5_TRIGGERS_EXCEPCIONES.md)) |
| **Paquete de registro** (*logging*) | Procedimientos de registro con transacciones autónomas y niveles de detalle ([S8D3](S8D3_PROCEDURES_FUNCTIONS.md), sección 6.5) |
| **Paquete de utilidades** | Funciones genéricas (formatos, conversiones, validaciones), habitualmente con `AUTHID CURRENT_USER` |

### 5.2. Diseño de la especificación

- Exponer **subprogramas**, no variables: el estado se gestiona dentro del cuerpo.
- Mantener la especificación **estable**: los cambios frecuentes deben ir al cuerpo.
- Añadir nuevos elementos **al final** de la especificación para minimizar invalidaciones (seguimiento de grano fino).
- Documentar cada subprograma público en la propia especificación (es lo que leen los demás desarrolladores y las herramientas).
- Usar tipos anclados (`%TYPE`) en los parámetros cuando representan columnas.
- Restringir con `ACCESSIBLE BY` los paquetes de uso interno que no deben llamarse directamente desde las aplicaciones.

### 5.3. Estado de sesión: alternativas a las variables de paquete

| Mecanismo | Alcance | Sobrevive a la recompilación de paquetes | Uso típico |
| --- | --- | --- | --- |
| Variables de paquete | Sesión | **No** (`ORA-04068`) | Cachés internas, configuración cargada al inicio |
| **Contexto de aplicación de sesión** (`CREATE CONTEXT ... USING paquete`) | Sesión | Sí | Atributos de seguridad del usuario (región, rol de negocio), políticas VPD |
| **Contexto global** (`ACCESSED GLOBALLY`) | Instancia, opcionalmente por identificador de cliente | Sí | Datos compartidos entre sesiones, aplicaciones con pools de conexiones |
| **Tablas temporales globales** o privadas | Sesión o transacción | Sí | Conjuntos de datos intermedios |
| `DBMS_SESSION.SET_IDENTIFIER` + `CLIENT_IDENTIFIER` | Sesión | Sí | Identificar al usuario final en pools de conexiones (auditoría, trazas) |

### 5.4. Ocultación del código

El código de un paquete puede **ofuscarse** (*wrap*) con la utilidad `wrap` o con `DBMS_DDL.WRAP`/`CREATE_WRAPPED`: `DBA_SOURCE` muestra un texto codificado en lugar del fuente. Es habitual en software comercial distribuido sobre Oracle, pero:

- **No** es cifrado: existen herramientas para revertirlo; no debe considerarse una medida de seguridad para proteger secretos.
- Normalmente se ofusca **solo el cuerpo**, dejando la especificación legible para documentar la interfaz.
- Dificulta el diagnóstico del DBA (no se ve el SQL que ejecuta el código, aunque sí aparece en `V$SQL`).

### 5.5. Paquetes en Oracle frente a PostgreSQL

PostgreSQL **no tiene paquetes**. Las técnicas habituales para emular sus funciones son:

| Función del paquete en Oracle | Equivalente en PostgreSQL |
| --- | --- |
| Agrupar subprogramas | Un **esquema** por "paquete" (`facturacion.registrar()`), o prefijos en los nombres |
| Elementos privados | Funciones en un esquema sin privilegios para los usuarios de la aplicación |
| Especificación separada del cuerpo | No existe; `CREATE OR REPLACE FUNCTION` con la misma firma no invalida nada (no hay estado de validez) |
| Sobrecarga | Funciones sobrecargadas (permitido en funciones independientes) |
| Constantes | Funciones `IMMUTABLE` que devuelven el valor, o tablas de parámetros |
| Variables de sesión | Parámetros de configuración personalizados (`SET app.variable = ...`, `current_setting('app.variable')`), tablas temporales |
| Sección de inicialización | No existe; inicialización explícita o perezosa en las funciones |
| Distribución versionada | **Extensiones** (`CREATE EXTENSION`), que sí agrupan objetos y versiones |
| Paquetes suministrados (`DBMS_*`) | Funciones del sistema y extensiones; la extensión **`orafce`** emula parte de los paquetes de Oracle (`DBMS_OUTPUT`, `UTL_FILE`, `DBMS_PIPE`...) |

La migración de paquetes con estado, sobrecarga extensa e inicialización es una de las partes más laboriosas de una migración de Oracle a PostgreSQL.

---

## 6. Ejemplos ilustrativos

### 6.1. Paquete completo con elementos públicos y privados

```sql
CREATE OR REPLACE PACKAGE ventas.pkg_pedido
AUTHID DEFINER
AS
    -- Excepciones públicas
    e_cliente_bloqueado EXCEPTION;
    PRAGMA EXCEPTION_INIT(e_cliente_bloqueado, -20010);

    -- Constantes públicas
    c_estado_nuevo    CONSTANT VARCHAR2(10) := 'NUEVO';
    c_estado_anulado  CONSTANT VARCHAR2(10) := 'ANULADO';

    -- Subprogramas públicos
    PROCEDURE registrar (
        p_cliente_id IN  ventas.cliente.cliente_id%TYPE,
        p_total      IN  ventas.pedido.total%TYPE,
        p_pedido_id  OUT ventas.pedido.pedido_id%TYPE);

    PROCEDURE anular (p_pedido_id IN ventas.pedido.pedido_id%TYPE, p_motivo IN VARCHAR2);

    FUNCTION total_cliente (p_cliente_id IN ventas.cliente.cliente_id%TYPE) RETURN NUMBER;
END pkg_pedido;
/

CREATE OR REPLACE PACKAGE BODY ventas.pkg_pedido
AS
    -- Subprograma privado
    PROCEDURE validar_cliente (p_cliente_id IN ventas.cliente.cliente_id%TYPE) IS
        v_estado ventas.cliente.estado%TYPE;
    BEGIN
        SELECT estado INTO v_estado
        FROM   ventas.cliente
        WHERE  cliente_id = p_cliente_id
        FOR UPDATE;

        IF v_estado = 'BLOQUEADO' THEN
            RAISE_APPLICATION_ERROR(-20010, 'Cliente ' || p_cliente_id || ' bloqueado');
        END IF;
    END validar_cliente;

    PROCEDURE registrar (
        p_cliente_id IN  ventas.cliente.cliente_id%TYPE,
        p_total      IN  ventas.pedido.total%TYPE,
        p_pedido_id  OUT ventas.pedido.pedido_id%TYPE) IS
    BEGIN
        validar_cliente(p_cliente_id);
        INSERT INTO ventas.pedido (cliente_id, total, estado, fecha)
        VALUES (p_cliente_id, p_total, c_estado_nuevo, SYSDATE)
        RETURNING pedido_id INTO p_pedido_id;
    END registrar;

    PROCEDURE anular (p_pedido_id IN ventas.pedido.pedido_id%TYPE, p_motivo IN VARCHAR2) IS
    BEGIN
        UPDATE ventas.pedido
        SET    estado = c_estado_anulado, motivo_anulacion = p_motivo
        WHERE  pedido_id = p_pedido_id
        AND    estado <> c_estado_anulado;

        IF SQL%ROWCOUNT = 0 THEN
            RAISE_APPLICATION_ERROR(-20020, 'Pedido ' || p_pedido_id || ' inexistente o ya anulado');
        END IF;
    END anular;

    FUNCTION total_cliente (p_cliente_id IN ventas.cliente.cliente_id%TYPE) RETURN NUMBER IS
        v_total NUMBER;
    BEGIN
        SELECT NVL(SUM(total), 0) INTO v_total
        FROM   ventas.pedido
        WHERE  cliente_id = p_cliente_id AND estado <> c_estado_anulado;
        RETURN v_total;
    END total_cliente;
END pkg_pedido;
/

GRANT EXECUTE ON ventas.pkg_pedido TO app_ventas;
```

Qué ilustra:

- `validar_cliente` es **privado**: no aparece en la especificación y solo se usa dentro del cuerpo.
- La excepción `e_cliente_bloqueado` está asociada al código `-20010`, de modo que quien llama puede capturarla por nombre (`WHEN ventas.pkg_pedido.e_cliente_bloqueado THEN ...`).
- Este paquete **no tiene estado** (solo constantes literales): recompilar su cuerpo no provocará `ORA-04068`.
- Corregir un error en `anular` modificando solo el cuerpo **no invalida** ninguna de las unidades que llaman al paquete.

### 6.2. Paquete con estado y sección de inicialización

```sql
CREATE OR REPLACE PACKAGE util.pkg_parametro AS
    FUNCTION valor (p_clave VARCHAR2) RETURN VARCHAR2;
    PROCEDURE recargar;
END pkg_parametro;
/

CREATE OR REPLACE PACKAGE BODY util.pkg_parametro AS
    TYPE t_mapa IS TABLE OF VARCHAR2(4000) INDEX BY VARCHAR2(100);
    g_parametros t_mapa;                           -- estado privado del paquete
    g_cargado_en TIMESTAMP;

    PROCEDURE recargar IS
    BEGIN
        g_parametros.DELETE;
        FOR r IN (SELECT clave, valor FROM util.parametro) LOOP
            g_parametros(r.clave) := r.valor;
        END LOOP;
        g_cargado_en := SYSTIMESTAMP;
    END recargar;

    FUNCTION valor (p_clave VARCHAR2) RETURN VARCHAR2 IS
    BEGIN
        IF g_parametros.EXISTS(p_clave) THEN
            RETURN g_parametros(p_clave);
        END IF;
        RETURN NULL;
    END valor;
BEGIN
    recargar;                                      -- se ejecuta una vez por sesión
END pkg_parametro;
/
```

- La tabla de parámetros se carga en una colección privada **una vez por sesión**, en la sección de inicialización; las llamadas a `valor` no acceden a la tabla.
- Inconvenientes que el DBA debe conocer: cada sesión tiene su propia copia (memoria × sesiones), los cambios en `util.parametro` no se ven hasta que la sesión llame a `recargar` o se reinicie, y recompilar el cuerpo provoca `ORA-04068` en todas las sesiones que ya habían usado el paquete.
- Alternativas: la **caché de resultados** de funciones (`RESULT_CACHE`, compartida entre sesiones e invalidada al confirmarse cambios en la tabla; [S8D3](S8D3_PROCEDURES_FUNCTIONS.md), sección 4.4) o un **contexto global**.

### 6.3. Sobrecarga

```sql
CREATE OR REPLACE PACKAGE util.pkg_log AS
    PROCEDURE info (p_mensaje VARCHAR2);
    PROCEDURE info (p_mensaje VARCHAR2, p_valor NUMBER);
    PROCEDURE info (p_mensaje VARCHAR2, p_valor DATE);
END pkg_log;
/

-- Uso
util.pkg_log.info('Proceso iniciado');
util.pkg_log.info('Filas procesadas', v_filas);
util.pkg_log.info('Fecha de corte', v_fecha);
```

Oracle elige la versión según el número y el tipo de los argumentos en tiempo de compilación. Una llamada `util.pkg_log.info('Total', NULL)` sería **ambigua** (NULL puede ser número o fecha) y produciría `PLS-00307`; se resuelve con un argumento tipado (`CAST(NULL AS NUMBER)`) o con notación con nombre si los parámetros tienen nombres distintos.

### 6.4. Detectar paquetes con estado

```sql
-- Paquetes que declaran variables (estado) a nivel de paquete, a partir de PL/Scope
-- (requiere compilar con PLSCOPE_SETTINGS = 'IDENTIFIERS:ALL')
SELECT DISTINCT i.owner, i.object_name
FROM   dba_identifiers i
WHERE  i.owner = 'VENTAS'
AND    i.object_type IN ('PACKAGE', 'PACKAGE BODY')
AND    i.type = 'VARIABLE'
AND    i.usage = 'DECLARATION'
AND    i.usage_context_id = 1;             -- declarada a nivel de paquete, no dentro de un subprograma
```

Conocer qué paquetes tienen estado permite **planificar los despliegues**: los cambios en paquetes sin estado pueden desplegarse con menos impacto; los de paquetes con estado requieren ventana, reinicio de pools o EBR. La condición sobre `usage_context_id` es una simplificación; en la práctica, conviene revisar también el código fuente.

### 6.5. Diagnóstico de esperas durante un despliegue

```sql
-- Sesiones bloqueadas por la recompilación de un paquete (o bloqueando la recompilación)
SELECT s.sid, s.serial#, s.username, s.program, s.event,
       s.blocking_session, s.seconds_in_wait, s.sql_id
FROM   v$session s
WHERE  s.event IN ('library cache lock', 'library cache pin')
ORDER  BY s.seconds_in_wait DESC;
```

Si el DDL de despliegue espera a sesiones que están ejecutando el paquete (*library cache pin*) y, a la vez, las nuevas llamadas esperan al DDL (*library cache lock*), la aplicación queda detenida. La decisión del DBA puede ser cancelar el despliegue (interrumpir la sesión que ejecuta el DDL) para liberar la aplicación y repetirlo en una ventana adecuada.

### 6.6. Limpiar el estado de paquetes en un pool de conexiones

```sql
-- Al devolver la conexión al pool (por ejemplo, desde el código de "limpieza" de la aplicación)
BEGIN
    DBMS_SESSION.MODIFY_PACKAGE_STATE(DBMS_SESSION.REINITIALIZE);   -- reinicia el estado de todos los paquetes
    DBMS_SESSION.CLEAR_IDENTIFIER;
END;
/
```

`REINITIALIZE` reinicia las variables a sus valores iniciales (volviendo a ejecutar las inicializaciones en el siguiente uso) sin liberar la memoria; `FREE_ALL_RESOURCES` además libera la memoria. Con las variables de paquete sin depender de quién usó la sesión antes, se evita la filtración de estado entre usuarios de la aplicación.

---

## 7. Enfoque profesional DBA

- **Promover los paquetes** como unidad de organización del código PL/SQL: modularidad, encapsulación, sobrecarga y, sobre todo, **menos invalidaciones** en los despliegues.
- **Gestionar el orden de despliegue:** tipos y especificaciones, después cuerpos, después recompilación de inválidos; separar `.pks` y `.pkb` en los repositorios; verificar que no quedan objetos inválidos.
- **Planificar el impacto en las sesiones activas:** identificar los paquetes con estado, prever `ORA-04068` (reinicio de pools, reintento en la aplicación), evitar recompilar paquetes en ejecución (esperas de *library cache*), y considerar **EBR** para despliegues sin interrupción.
- **Promover diseños sin estado:** paquetes de lógica sin variables, estado en paquetes separados y estables o en contextos de aplicación; caché de resultados en lugar de cachés por sesión.
- **Vigilar la memoria:** estado de paquetes multiplicado por el número de sesiones (UGA), tamaño de los paquetes en la shared pool, `ORA-04031`; fijar paquetes críticos con `DBMS_SHARED_POOL.KEEP` si es necesario.
- **Revisar los cursores de paquete** abiertos y no cerrados (`ORA-01000`, `V$OPEN_CURSOR`).
- **Asegurar la limpieza del estado** en aplicaciones con pools de conexiones.
- **Gestionar privilegios a nivel de paquete:** `EXECUTE` sobre las especificaciones de API, `ACCESSIBLE BY` para paquetes internos, `AUTHID` adecuado.
- **Conocer los paquetes suministrados** como herramienta principal de administración, y su documentación como referencia de la interfaz.
- **Planificar migraciones a PostgreSQL:** esquemas o extensiones en lugar de paquetes, variables de sesión mediante parámetros personalizados, eliminación de la dependencia del estado y de la inicialización.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Recompilar un paquete con estado en producción | `ORA-04068` en cada sesión que lo usaba | Paquetes sin estado, estado separado, reinicio de pools, reintento, EBR |
| Recompilar un paquete en ejecución | Esperas de *library cache pin/lock*; `ORA-04021`; aplicación detenida | Ventanas de mantenimiento, EBR |
| Cambios frecuentes en la especificación | Invalidación en cascada de dependientes | Especificaciones estables; cambios en el cuerpo; nuevos elementos al final |
| Cuerpo compilado antes que una especificación de la que depende | Cuerpo `INVALID` | Orden de despliegue; `UTL_RECOMP` al final |
| Variables públicas en la especificación | Estado modificable desde cualquier lugar | Variables privadas con subprogramas de acceso |
| Cachés grandes en variables de paquete | Memoria × número de sesiones | `RESULT_CACHE`, contextos globales, tablas |
| Sección de inicialización costosa o frágil | Coste en cada sesión; paquete inutilizable si falla | Inicialización ligera y robusta, o perezosa |
| Cursores de paquete sin cerrar | `ORA-01000`; consistencia de lectura prolongada (`ORA-01555`) | Cerrar siempre; preferir cursores locales |
| Estado de paquete con pools de conexiones | Estado heredado entre usuarios | Reinicializar al devolver la sesión; no depender del estado |
| Sobrecargas con tipos de la misma familia o valores por defecto | `PLS-00307` (llamadas ambiguas) | Diferencias claras en número o familia de tipos |
| `SERIALLY_REUSABLE` | Reinicialización en cada llamada; restricciones de uso | Usarlo solo cuando el estado no debe persistir |
| Paquetes enormes | Carga completa en la shared pool aunque se use una función | Dividir por responsabilidades |
| Código ofuscado (*wrap*) | Diagnóstico más difícil; no es seguridad real | Ofuscar solo el cuerpo y solo si es necesario |
| Migración a PostgreSQL | Sin paquetes, estado ni inicialización | Rediseño con esquemas, extensiones y parámetros de sesión |

---

## 9. Resumen conceptual

- Un **paquete** agrupa elementos PL/SQL relacionados y se compone de una **especificación** (interfaz pública, `CREATE PACKAGE`) y un **cuerpo** (implementación, `CREATE PACKAGE BODY`), que son dos objetos con estado de validez propio.
- Lo declarado en la especificación es **público**; lo declarado solo en el cuerpo es **privado**. La práctica recomendada es exponer subprogramas, no variables.
- Los paquetes permiten la **sobrecarga** de subprogramas, imposible con subprogramas independientes.
- Las unidades que usan un paquete dependen solo de su **especificación**: modificar el **cuerpo no las invalida**. Es la principal ventaja operativa de los paquetes en los despliegues.
- El **código** del paquete se carga completo en la **shared pool** y se comparte; el **estado** (variables y cursores a nivel de paquete) vive en la **UGA** de cada sesión, persiste durante la sesión y **no es transaccional**.
- La **sección de inicialización** se ejecuta una vez por sesión, en la primera referencia al paquete.
- Al **recompilar** un paquete con estado, las sesiones que lo usaban reciben **`ORA-04068`** una vez; se evita con paquetes **sin estado**, estado separado, contextos de aplicación, reintentos o **EBR**.
- Recompilar un paquete **en ejecución** provoca esperas de *library cache* que pueden detener la aplicación.
- `SERIALLY_REUSABLE` limita el estado a una llamada; los tipos de paquete pueden usarse en SQL desde 12c con restricciones.
- Oracle está construido sobre paquetes (`STANDARD`, `DBMS_*`, `UTL_*`), que son la herramienta principal del DBA.
- PostgreSQL no tiene paquetes: se emulan con esquemas, extensiones y parámetros de sesión, lo que hace de ellos uno de los puntos más laboriosos de una migración.

---

## Referencias y documentación oficial

- [Oracle Database 19c — PL/SQL Language Reference: PL/SQL Packages](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-packages.html)
- [Oracle Database 19c — PL/SQL Language Reference: CREATE PACKAGE Statement](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/CREATE-PACKAGE-statement.html)
- [Oracle Database 19c — PL/SQL Language Reference: CREATE PACKAGE BODY Statement](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/CREATE-PACKAGE-BODY-statement.html)
- [Oracle Database 19c — PL/SQL Language Reference: Package State](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-packages.html)
- [Oracle Database 19c — PL/SQL Language Reference: SERIALLY_REUSABLE Pragma](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/SERIALLY_REUSABLE-pragma.html)
- [Oracle Database 19c — PL/SQL Language Reference: Overloaded Subprograms](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-subprograms.html)
- [Oracle Database 19c — PL/SQL Language Reference: ALTER PACKAGE Statement](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/ALTER-PACKAGE-statement.html)
- [Oracle Database 19c — Development Guide: Schema Object Dependency](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/schema-object-dependency.html)
- [Oracle Database 19c — Development Guide: Edition-Based Redefinition](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/editions.html)
- [Oracle Database 19c — Security Guide: Using Application Contexts](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/using-application-contexts-to-retrieve-user-information.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_SESSION`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_SESSION.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_SHARED_POOL`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_SHARED_POOL.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_DDL` (wrap)](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_DDL.html)
- [Oracle Database 19c — PL/SQL Packages and Types Reference (paquetes suministrados)](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/index.html)
- [orafce — Funciones y paquetes de compatibilidad con Oracle para PostgreSQL](https://github.com/orafce/orafce)
