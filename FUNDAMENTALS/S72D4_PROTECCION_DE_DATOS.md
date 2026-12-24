# Semana 72 · Día 4 — DBA Senior: Protección de datos

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 17 — DBA Senior: gestión operativa y arquitectura empresarial
> **Tema:** Protección de datos personales y sensibles en las bases de datos: clasificación y descubrimiento, minimización, seudonimización y anonimización, enmascaramiento estático y dinámico, control de acceso fino (RLS/VPD), gestión de datos de prueba, retención y supresión, derechos de los interesados, linaje y evaluación de impacto
> **Tecnologías:** PostgreSQL 14–18 (RLS, privilegios de columna, vistas con `security_barrier`, `security_invoker` desde 15, pgcrypto, extensión PostgreSQL Anonymizer), Oracle Database 19c/23ai (VPD, Data Redaction —Advanced Security—, Data Masking and Subsetting, Label Security, Data Safe para descubrimiento y enmascaramiento, TSDP), herramientas de catálogo y gobierno del dato. Marco normativo de referencia: RGPD y leyes nacionales de protección de datos (día 3).

---

## 1. Introducción

### 1.1 Definición

La **protección de datos** abarca los principios, procesos y técnicas que garantizan que los **datos personales** (y otros datos sensibles) se tratan de forma lícita, limitada a sus fines, segura y respetando los derechos de las personas. En el ámbito técnico de las bases de datos, se traduce en saber **dónde están** esos datos, **quién y para qué** accede a ellos, **cuántos** se guardan y **durante cuánto tiempo**, y en aplicar técnicas que **reduzcan su exposición** (seudonimización, enmascaramiento, cifrado, control de acceso fino).

### 1.2 Propósito

- **Cumplir** las obligaciones de protección de datos (día 3) con controles demostrables.
- **Reducir el impacto** de una brecha: menos datos identificables y menos copias expuestas.
- **Habilitar usos legítimos** (pruebas, analítica, soporte) sin exponer datos reales.
- **Respetar los derechos** de las personas (acceso, rectificación, supresión, portabilidad, oposición).

### 1.3 Importancia y contexto

La seguridad (día 1) protege frente a accesos no autorizados; la protección de datos va más allá: incluso los accesos **autorizados** deben ser los mínimos necesarios, y los datos deben existir solo donde y cuando hacen falta. Una gran parte de la exposición real procede de **copias**: entornos de desarrollo con datos de producción, exportaciones a hojas de cálculo, DW con datos sin seudonimizar, volcados enviados a soporte. El DBA senior es clave porque controla esas copias y las herramientas para transformarlas.

---

## 2. Fundamentos y conceptos

### 2.1 Categorías de datos

| Categoría | Ejemplos | Tratamiento |
|---|---|---|
| **Datos personales** | Nombre, correo, teléfono, dirección, identificadores, IP, identificadores de dispositivo | Protección según la normativa |
| **Categorías especiales** | Salud, datos biométricos y genéticos, origen étnico, opiniones políticas, religión, orientación sexual | Protección reforzada; tratamiento restringido |
| **Datos de menores** | — | Protección reforzada |
| **Datos financieros y de pago** | Cuentas bancarias, tarjetas (PAN) | PCI DSS (día 3), tokenización |
| **Identificadores nacionales** | DNI/NIF, pasaporte, número de seguridad social | Alta sensibilidad |
| **Datos confidenciales de negocio** | Precios, contratos, propiedad intelectual | Política interna de clasificación |

Un dato es personal si identifica **o puede identificar** a una persona, directa o indirectamente (combinando atributos: código postal + fecha de nacimiento + sexo pueden identificar a muchas personas).

### 2.2 Principios aplicados a bases de datos

| Principio | Aplicación técnica |
|---|---|
| **Minimización** | No recoger ni guardar columnas innecesarias; no replicar datos personales a sistemas que no los necesitan |
| **Limitación de la finalidad** | Accesos y copias justificados por un fin concreto (roles por finalidad) |
| **Limitación del plazo de conservación** | Retención y eliminación/anonimización automatizadas (día 3) |
| **Exactitud** | Procesos de rectificación |
| **Integridad y confidencialidad** | Cifrado, control de accesos, auditoría, backups (día 1, S65) |
| **Protección desde el diseño y por defecto** | Seudonimización, enmascaramiento y mínimo acceso como configuración estándar |
| **Responsabilidad proactiva** | Inventario, registros, evaluaciones de impacto, evidencias |

### 2.3 Seudonimización y anonimización

| Técnica | Definición | ¿Siguen siendo datos personales? |
|---|---|---|
| **Seudonimización** | Sustituir identificadores por seudónimos de forma que no se pueda atribuir el dato a una persona **sin información adicional** guardada por separado (clave, tabla de correspondencia) | **Sí** (son reversibles con la información adicional); reducen el riesgo |
| **Anonimización** | Transformación **irreversible** que impide identificar a la persona por cualquier medio razonablemente probable | No, si es efectiva (difícil de garantizar) |

Técnicas de anonimización y su riesgo de reidentificación:

| Técnica | Ejemplo | Riesgo |
|---|---|---|
| Supresión | Eliminar la columna de nombre | Identificación por otros atributos |
| Generalización | Fecha de nacimiento → año; código postal → provincia | Grupos pequeños identificables |
| Agregación | Solo totales por grupo (con tamaño mínimo) | Bajo si los grupos son grandes |
| Perturbación / ruido | Añadir variación aleatoria a valores numéricos | Pérdida de precisión |
| Intercambio (*swapping*) | Intercambiar valores entre registros | Coherencia de los datos |
| k-anonimato, l-diversidad | Cada combinación de cuasi identificadores aparece al menos k veces | Ataques por diversidad baja |
| Privacidad diferencial | Ruido calibrado en consultas agregadas | Complejidad |

### 2.4 Enmascaramiento

| Tipo | Funcionamiento | Uso |
|---|---|---|
| **Estático** | Se crea una copia con los datos transformados de forma permanente | Entornos de desarrollo, pruebas, formación, terceros |
| **Dinámico** | Los datos se muestran transformados según quién consulta; los datos almacenados no cambian | Soporte, centros de atención, analistas con acceso parcial |

Técnicas: sustitución por valores ficticios realistas, enmascarado parcial (`****1234`), barajado, generalización, nulos, hash con clave (consistente entre tablas), cifrado con preservación de formato, tokenización.

Requisitos de un buen enmascaramiento para pruebas: **realismo** (formato y distribución), **consistencia referencial** (el mismo cliente enmascarado igual en todas las tablas), **determinismo** cuando se necesita repetir, **irreversibilidad** y **cobertura** (incluye texto libre, JSON, logs).

---

## 3. Arquitectura

### 3.1 Descubrimiento y clasificación

| Fuente | Método |
|---|---|
| Nombres de columnas | Patrones (`email`, `dni`, `iban`, `telefono`, `fecha_nac`) |
| Contenido | Muestreo con expresiones regulares y validaciones (IBAN, DNI con letra de control, tarjetas con Luhn) |
| Documentación | Diccionario de datos, comentarios (S71D5) |
| Propietarios | Validación por el propietario de los datos |
| Herramientas | Oracle Data Safe (descubrimiento de datos sensibles), herramientas de catálogo y gobierno del dato, escáneres DLP |

El resultado se registra en el **catálogo** (comentarios, etiquetas, `SECURITY LABEL` en PostgreSQL, TSDP en Oracle) y alimenta los controles: auditoría de lectura, enmascaramiento, retención.

### 3.2 Control de acceso fino

| Mecanismo | PostgreSQL | Oracle |
|---|---|---|
| Privilegios por columna | `GRANT SELECT (col1, col2) ON tabla` | `GRANT SELECT` sobre vistas; privilegios de columna para `INSERT/UPDATE` |
| Vistas de seguridad | Vistas con `security_barrier` (evitan filtraciones por funciones), `security_invoker` (15+) | Vistas, VPD |
| Seguridad a nivel de fila | **RLS** (`CREATE POLICY`) | **VPD** (`DBMS_RLS`), Real Application Security |
| Etiquetas de clasificación | `SECURITY LABEL` (con proveedor, p. ej. sepgsql o anon) | **Label Security** (OLS) |
| Redacción dinámica | Vistas, funciones, PostgreSQL Anonymizer (enmascaramiento dinámico) | **Data Redaction** (`DBMS_REDACT`) |
| Restricción de administradores | Separación de roles (S72D1) | Database Vault |

Precauciones: la RLS no se aplica a superusuarios ni a roles con `BYPASSRLS`, ni por defecto al propietario de la tabla (salvo `FORCE ROW LEVEL SECURITY`); la redacción dinámica protege la **presentación**, no impide inferencias mediante consultas con predicados (por ejemplo, `WHERE salario > 100000`), por lo que se combina con control de accesos.

### 3.3 Gestión de datos de prueba

```text
 Producción ──(extracción controlada)──► Zona segura de enmascaramiento ──► Copia enmascarada ──► Entornos no productivos
                                          (acceso restringido, auditada)     (verificada: sin datos reales)
 Alternativas: subconjunto (*subsetting*) coherente de los datos; datos sintéticos generados; mezcla de ambos
```

| Práctica | Motivo |
|---|---|
| Nunca restaurar producción sin enmascarar en no productivo | Los entornos no productivos tienen controles más débiles |
| Enmascarar antes de salir del perímetro de producción | El dato real no llega a la red de desarrollo |
| Verificación automática tras el enmascaramiento | Detectar columnas olvidadas (correos reales, IBAN válidos) |
| Subconjuntos | Menos datos, menos riesgo y menos coste |
| Datos sintéticos | Sin datos personales; útiles para pruebas de carga y desarrollo inicial |

### 3.4 Seudonimización en analítica

- El DW y los lagos de datos (S66, S69D5) rara vez necesitan identidades directas: sustituir identificadores por seudónimos (hash con clave secreta guardada fuera del DW) permite unir datos y hacer análisis sin exponer personas.
- La clave de seudonimización se gestiona como un secreto (S65D5), con acceso restringido para reidentificar solo cuando hay una finalidad legítima.

---

## 4. Funcionamiento interno

### 4.1 Derechos de los interesados

| Derecho | Implicación técnica |
|---|---|
| Acceso / portabilidad | Localizar todos los datos de una persona en todas las bases de datos y exportarlos en formato estructurado |
| Rectificación | Actualizar en el origen y propagar a réplicas y sistemas derivados |
| Supresión | Eliminar o anonimizar en origen, sistemas derivados y (según procedimiento) backups; respetar obligaciones de conservación |
| Limitación / oposición | Marcar registros para excluirlos de ciertos tratamientos |

Requisito previo: un **mapa de datos personales** (qué tablas y sistemas contienen datos de una persona, con qué clave) y procesos automatizables.

### 4.2 Supresión y backups

| Enfoque | Descripción |
|---|---|
| Caducidad natural | Los backups se conservan solo su periodo de retención; los datos suprimidos desaparecen al caducar |
| Registro de supresiones | Lista (seudonimizada) de supresiones aplicadas; tras una restauración, se vuelven a aplicar antes de usar los datos |
| Cifrado por persona (*crypto-shredding*) | Cifrar los datos de cada persona con su propia clave y eliminar la clave para hacerlos ilegibles en todas las copias (complejo; útil en algunos diseños) |

### 4.3 Linaje y copias

- Mapear los **flujos** de datos personales: origen, réplicas, replicación lógica, CDC, DW, exportaciones, integraciones, FDW (S69D4), logs y volcados.
- Cada copia hereda las obligaciones: clasificación, controles, retención.
- Los **logs** de la base de datos pueden contener datos personales (parámetros de consultas en `log_min_duration_statement`, errores con valores): limitar su contenido (`log_parameter_max_length` en PostgreSQL 13+) y su retención.
- Los **volcados de diagnóstico** enviados a soporte (S70D4) pueden contener datos: revisar antes de enviar.

### 4.4 Evaluación de impacto (EIPD/DPIA)

Para tratamientos con alto riesgo (datos a gran escala, categorías especiales, nuevas tecnologías), se realiza una evaluación de impacto. El DBA aporta: arquitectura y flujos de datos, controles técnicos, copias y retención, riesgos técnicos y medidas (seudonimización, cifrado, accesos, auditoría).

---

## 5. Conceptos técnicos importantes

### 5.1 Protección de datos desde el diseño: lista de comprobación para un nuevo esquema

- ¿Cada columna personal es necesaria para la finalidad?
- ¿Está clasificada (comentario/etiqueta) y documentada?
- ¿Quién necesita acceder a cada columna? (roles por finalidad, privilegios de columna, RLS)
- ¿Debe cifrarse o tokenizarse alguna columna?
- ¿Cuál es su plazo de conservación y cómo se elimina?
- ¿Se replica a otros sistemas? ¿Con qué transformación?
- ¿Cómo se enmascara para los entornos no productivos?
- ¿Se puede localizar y exportar/suprimir por persona?
- ¿Se audita la lectura de las columnas más sensibles?

### 5.2 Indicadores

| Indicador | Uso |
|---|---|
| % de bases de datos con datos personales clasificadas | Conocimiento del alcance |
| Entornos no productivos con datos reales sin enmascarar | Exposición (objetivo: cero) |
| Tablas con datos personales sin política de retención | Cumplimiento de la limitación del plazo |
| Tiempo de respuesta a solicitudes de derechos | Eficacia del proceso |
| Accesos a columnas sensibles revisados | Control de accesos |
| Copias/exportaciones de datos personales fuera de sistemas controlados | Riesgo de fuga |

### 5.3 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Copiar producción a desarrollo "temporalmente" | Exposición permanente de datos reales |
| Considerar anonimizados datos solo seudonimizados (hash sin clave de un correo) | Reidentificación trivial (diccionarios de correos) |
| Enmascarar columnas estructuradas y olvidar texto libre/JSON | Datos personales en comentarios, notas, documentos |
| Redacción dinámica como único control | Inferencia mediante predicados; exposición a quien tiene acceso directo |
| RLS sin `FORCE` con el propietario como usuario de la aplicación | Políticas no aplicadas |
| Retención indefinida | Mayor impacto ante brechas, incumplimiento |
| Logs con parámetros completos de consultas | Datos personales en los logs y en el SIEM |
| Volcados de producción enviados a terceros sin revisar | Transferencias no controladas |

### 5.4 Relación con otras prácticas

| Práctica | Relación |
|---|---|
| Seguridad (día 1) y cifrado (S65D1) | Confidencialidad e integridad |
| Cumplimiento (día 3) | Obligaciones legales que motivan los controles |
| Auditorías (día 2) | Verificación de los controles de privacidad |
| Riesgos (día 5) | Las evaluaciones de impacto son análisis de riesgos para las personas |
| Incidentes (S70D2) | Brechas de datos personales y su notificación |
| Documentación (S71D5) | Diccionario de datos y clasificación |

---

## 6. Ejemplos ilustrativos

### 6.1 Descubrimiento de columnas candidatas (PostgreSQL)

```sql
-- Por nombre de columna
SELECT table_schema, table_name, column_name, data_type
FROM   information_schema.columns
WHERE  table_schema NOT IN ('pg_catalog', 'information_schema')
  AND  column_name ~* '(email|correo|telef|movil|dni|nif|nie|pasaporte|iban|cuenta|tarjeta|nacim|direcc|domicilio|ip_)'
ORDER  BY 1, 2, 3;

-- Por contenido (muestra): correos electrónicos en columnas de texto de una tabla
SELECT count(*) FILTER (WHERE notas ~* '[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}') AS con_email,
       count(*) AS muestra
FROM   (SELECT notas FROM soporte.tickets TABLESAMPLE SYSTEM (1)) s;
```

**Qué representa:** un descubrimiento inicial por nombres y por contenido (incluido texto libre, donde suelen esconderse datos personales); los candidatos se validan con los propietarios y se registran en el catálogo.

### 6.2 RLS y privilegios de columna (PostgreSQL)

```sql
-- La aplicación de atención solo ve los clientes de su región y no las columnas sensibles
REVOKE ALL ON clientes FROM rol_atencion;
GRANT SELECT (cliente_id, nombre, ciudad, region, segmento) ON clientes TO rol_atencion;

ALTER TABLE clientes ENABLE ROW LEVEL SECURITY;
ALTER TABLE clientes FORCE ROW LEVEL SECURITY;              -- también para el propietario
CREATE POLICY clientes_por_region ON clientes FOR SELECT TO rol_atencion
  USING (region = current_setting('app.region', true));

-- Vista con datos parcialmente enmascarados para soporte (lo ejecuta un administrador)
-- La vista lee la tabla con los permisos de SU propietario: con FORCE, ese propietario también necesita una política
CREATE ROLE vista_soporte NOLOGIN;
GRANT SELECT (cliente_id, nombre, email, telefono) ON clientes TO vista_soporte;
CREATE POLICY clientes_vista_soporte ON clientes FOR SELECT TO vista_soporte USING (true);

CREATE VIEW soporte.clientes_v WITH (security_barrier) AS
SELECT cliente_id, nombre,
       regexp_replace(email, '^(.).*(@.*)$', '\1***\2') AS email_mascara,
       '*****' || right(telefono, 4)                    AS telefono_mascara
FROM   clientes;
GRANT USAGE, CREATE ON SCHEMA soporte TO vista_soporte;
ALTER VIEW soporte.clientes_v OWNER TO vista_soporte;
GRANT USAGE ON SCHEMA soporte TO rol_soporte;
GRANT SELECT ON soporte.clientes_v TO rol_soporte;
```

**Qué representa:** la combinación de mínimo acceso por columnas, filtrado por filas según el contexto de la sesión y una vista de enmascarado para soporte; `FORCE ROW LEVEL SECURITY` evita que el propietario de la tabla eluda las políticas, pero también le deja sin filas si ninguna política le corresponde: por eso la vista pertenece a un rol propio con acceso solo a las columnas necesarias, y los roles que escriben en la tabla necesitan sus propias políticas. La variable `app.region` la fija la aplicación en cada conexión (y no debe poder manipularla el usuario final).

### 6.3 Enmascaramiento con PostgreSQL Anonymizer

```sql
CREATE EXTENSION IF NOT EXISTS anon CASCADE;
-- (según la versión: SELECT anon.init(); para cargar los datos ficticios)

-- Reglas declarativas en el catálogo
SECURITY LABEL FOR anon ON COLUMN clientes.nombre   IS 'MASKED WITH FUNCTION anon.fake_first_name()';
SECURITY LABEL FOR anon ON COLUMN clientes.email    IS 'MASKED WITH FUNCTION anon.fake_email()';
SECURITY LABEL FOR anon ON COLUMN clientes.telefono IS 'MASKED WITH FUNCTION anon.partial(telefono, 0, $$*****$$, 4)';
SECURITY LABEL FOR anon ON COLUMN clientes.fecha_nacimiento
  IS 'MASKED WITH VALUE NULL';

-- Generalización: devuelve un rango (otro tipo de dato), así que se usa en una vista y no como regla de la columna
CREATE VIEW clientes_estadistica AS
SELECT segmento, anon.generalize_daterange(fecha_nacimiento, 'decade') AS decada_nacimiento FROM clientes;

-- a) Enmascaramiento dinámico para un rol
SECURITY LABEL FOR anon ON ROLE analista_externo IS 'MASKED';

-- b) Enmascaramiento estático de una copia destinada a pruebas (¡nunca en producción!)
SELECT anon.anonymize_database();
```

**Qué representa:** las reglas de enmascaramiento viven en el catálogo junto al esquema y se aplican de forma dinámica (un rol ve datos ficticios) o estática (una copia transformada para pruebas). PostgreSQL Anonymizer es una extensión de terceros: los nombres de las funciones y el procedimiento de activación cambian entre versiones (1.x y 2.x), y no está disponible en todos los servicios gestionados (S69D3).

### 6.4 Data Redaction y VPD (Oracle)

```sql
-- Redacción parcial del IBAN salvo para el rol de tesorería (Advanced Security)
BEGIN
  DBMS_REDACT.ADD_POLICY(
    object_schema       => 'FIN',
    object_name         => 'CUENTAS_CLIENTE',
    column_name         => 'IBAN',
    policy_name         => 'redact_iban',
    function_type       => DBMS_REDACT.PARTIAL,
    function_parameters => 'VVVVFVVVVFVVVVFVVVVFVVVVFVVVV,VVVV VVVV VVVV VVVV VVVV VVVV,*,5,24',
    expression          => 'SYS_CONTEXT(''SYS_SESSION_ROLES'',''TESORERIA'') = ''FALSE''');
END;
/

-- VPD: cada gestor ve solo los clientes de su oficina
CREATE OR REPLACE FUNCTION sec.pred_oficina (p_schema VARCHAR2, p_obj VARCHAR2) RETURN VARCHAR2 AS
BEGIN
  RETURN 'oficina_id = SYS_CONTEXT(''ctx_app'', ''oficina_id'')';
END;
/
BEGIN
  DBMS_RLS.ADD_POLICY(object_schema => 'FIN', object_name => 'CLIENTES', policy_name => 'vpd_oficina',
                      function_schema => 'SEC', policy_function => 'PRED_OFICINA', statement_types => 'SELECT,UPDATE,DELETE');
END;
/
```

**Qué representa:** en Oracle, la redacción dinámica transforma el valor devuelto según una expresión (aquí, si la sesión no tiene el rol de tesorería), y VPD añade un predicado a las consultas para limitar las filas. Data Redaction forma parte de Advanced Security (licencia); la cadena de formato de la redacción parcial es ilustrativa y depende del formato almacenado. Para copias de prueba, Oracle ofrece Data Masking and Subsetting (licencia) y Data Safe.

### 6.5 Seudonimización consistente para el DW

```sql
-- PostgreSQL (pgcrypto): seudónimo determinista con clave secreta (HMAC) — misma persona, mismo seudónimo
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- La clave se obtiene del gestor de secretos y se fija solo en la sesión del proceso de carga
-- SET app.clave_seudonimo = '...';   (nunca en el código ni en tablas accesibles)

SELECT encode(hmac(lower(email), current_setting('app.clave_seudonimo'), 'sha256'), 'hex') AS cliente_seudonimo,
       date_part('year', fecha_nacimiento)::int AS anio_nacimiento,
       left(codigo_postal, 2)                   AS provincia,
       segmento, fecha_alta
FROM   clientes;
```

**Qué representa:** el DW recibe un identificador estable para unir y analizar datos sin el correo real, más atributos generalizados; sin la clave, el seudónimo no puede revertirse por diccionario (a diferencia de un hash simple del correo). Los datos siguen siendo **seudonimizados** (personales) porque la organización conserva la clave: el DW mantiene controles, pero su exposición se reduce mucho.

---

## 7. Protección de datos en PostgreSQL y Oracle

| Necesidad | PostgreSQL | Oracle |
|---|---|---|
| Descubrimiento | Consultas al catálogo y muestreo; herramientas externas | Data Safe (descubrimiento), herramientas externas |
| Clasificación en el catálogo | `COMMENT`, `SECURITY LABEL` | `COMMENT`, TSDP, anotaciones (23ai), Label Security |
| Acceso por filas | RLS | VPD, Real Application Security, Label Security |
| Acceso por columnas | Privilegios de columna, vistas | Vistas, VPD a nivel de columna |
| Enmascaramiento dinámico | Vistas, PostgreSQL Anonymizer | **Data Redaction** (Advanced Security) |
| Enmascaramiento estático | PostgreSQL Anonymizer, scripts, herramientas externas | **Data Masking and Subsetting** (pack), Data Safe |
| Seudonimización / cifrado de columnas | pgcrypto, tokenización externa | `DBMS_CRYPTO`, TDE de columnas, tokenización externa |
| Limitar datos en logs | `log_parameter_max_length`, `log_min_duration_statement` con cuidado | Configuración de trazas y auditoría |

---

## 8. Enfoque profesional DBA

- **Descubrir y clasificar** los datos personales y sensibles de toda la plataforma, incluidas las copias.
- **Aplicar minimización** en esquemas, réplicas, DW e integraciones.
- **Controlar el acceso fino** (columnas, filas, redacción) según la finalidad, sin olvidar sus límites.
- **Gestionar los datos de prueba**: enmascaramiento verificado, subconjuntos, datos sintéticos; nunca producción sin enmascarar.
- **Seudonimizar** para analítica con claves gestionadas como secretos.
- **Implantar retención, supresión y derechos** de forma automatizable, también frente a backups.
- **Vigilar los canales de fuga**: logs, volcados, exportaciones, soporte externo.
- **Colaborar con el DPO** en evaluaciones de impacto y en la respuesta a brechas.

---

## 9. Consideraciones técnicas

- **Los datos seudonimizados** siguen siendo datos personales.
- **La anonimización efectiva** es difícil: evaluar el riesgo de reidentificación.
- **La RLS** no se aplica a superusuarios, roles con `BYPASSRLS` ni, por defecto, al propietario.
- **La redacción dinámica** no impide inferencias mediante predicados.
- **Data Redaction, Data Masking and Subsetting y Label Security** tienen requisitos de licencia en Oracle.
- **PostgreSQL Anonymizer** es una extensión de terceros con cambios entre versiones.

---

## 10. Resumen conceptual

- **Protección de datos**: saber dónde están, quién accede y para qué, cuántos se guardan y cuánto tiempo; reducir su exposición.
- **Categorías** (personales, especiales, financieros, identificadores) y **principios** (minimización, finalidad, conservación, confidencialidad, desde el diseño, responsabilidad proactiva).
- **Seudonimización** (reversible con información adicional) frente a **anonimización** (irreversible); técnicas y riesgo de reidentificación.
- **Enmascaramiento** estático y dinámico; **control de acceso fino** (columnas, RLS/VPD, redacción).
- **Datos de prueba** enmascarados, subconjuntos y sintéticos; **seudonimización** en analítica.
- **Derechos de los interesados**, **supresión y backups**, **linaje y copias**, **evaluaciones de impacto**.

---

## 11. Referencias y documentación

- [Reglamento (UE) 2016/679 — RGPD (arts. 5, 25, 32)](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [ENISA — Pseudonymisation techniques and best practices](https://www.enisa.europa.eu/publications/pseudonymisation-techniques-and-best-practices)
- Grupo de Trabajo del Artículo 29 — *Dictamen 05/2014 sobre técnicas de anonimización*
- [PostgreSQL — Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [PostgreSQL — pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html)
- [PostgreSQL Anonymizer](https://postgresql-anonymizer.readthedocs.io/)
- [Oracle Database Advanced Security Guide 19c — Data Redaction](https://docs.oracle.com/en/database/oracle/oracle-database/19/asoag/)
- [Oracle Database Security Guide 19c — Virtual Private Database](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/using-oracle-vpd-to-control-data-access.html)
