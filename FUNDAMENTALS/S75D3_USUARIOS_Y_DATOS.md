# Semana 75 · Día 3 — Proyecto final: Usuarios y datos

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Fase del proyecto:** semana de implementación (PostgreSQL producción → Oracle producción → **Usuarios y datos** → Rendimiento → Automatización → hito de Implementación)
> **Tipo de documento:** guía de proyecto aplicada al caso **Grupo Veltara** (empresa ficticia, S74D1), conforme al diseño técnico (S74D6) y al diseño de seguridad (S74D5). Las técnicas de migración y validación se estudiaron en **S64** y **S73**.

---

## 1. Objetivo de la fase

Poner en servicio los **usuarios, roles, esquemas y datos** de las bases de datos implantadas en la oleada 2 (catálogo, fidelización e ingesta TPV en PostgreSQL) y dejar preparada la migración de los dominios de VELCORE (oleadas 3–4):

- implantar el **modelo de identidades y accesos** de S74D5 en PostgreSQL y Oracle, con credenciales gestionadas;
- crear los **esquemas** mediante migraciones versionadas;
- **cargar los datos iniciales** (catálogo desde VELCORE, saldos iniciales de fidelización) con validación;
- aplicar la **protección de datos** (RLS, enmascaramiento para entornos no productivos);
- completar la **prueba de concepto** de conversión de VELCORE que fundamenta las oleadas 3–4.

---

## 2. Entregables de la fase

| ID | Entregable | Contenido |
|---|---|---|
| E3.1 | **Roles y cuentas implantados** | Roles funcionales, cuentas de servicio, cuentas nominales, privilegiadas vía PAM, en ambos motores |
| E3.2 | **Integración con el gestor de secretos** | Credenciales de aplicación rotadas automáticamente (o dinámicas) |
| E3.3 | **Esquemas versionados** | Migraciones en el repositorio, aplicadas por la canalización (S75D5) |
| E3.4 | **Datos iniciales cargados y validados** | Catálogo y fidelización con informe de validación (S73D3) |
| E3.5 | **Controles de protección de datos** | RLS, privilegios de columna, comentarios de clasificación, enmascaramiento de copias |
| E3.6 | **Prueba de concepto de VELCORE** | Conversión de esquema y código de un dominio, estimación de esfuerzo, riesgos |
| E3.7 | **Primera revisión de accesos** | Evidencia de que los accesos implantados coinciden con lo aprobado |

---

## 3. Método paso a paso

### Paso 1 — Implantar el modelo de roles

Según S74D5 §5.4: propietario de esquema sin inicio de sesión, roles funcionales de lectura/escritura, una cuenta por servicio de aplicación con privilegios mínimos, cuentas nominales para personas vinculadas al directorio, roles operativos y privilegiados solo mediante PAM. Todo **como código** (migraciones o roles de Ansible), no a mano.

### Paso 2 — Conectar con el gestor de secretos

- Las aplicaciones obtienen sus credenciales del gestor de secretos al arrancar (o credenciales dinámicas de vida limitada).
- Rotación automatizada y probada (la aplicación debe tolerarla sin caída).
- Ninguna contraseña en repositorios, imágenes o variables visibles (S65D5).

### Paso 3 — Crear los esquemas con migraciones

- Migraciones versionadas (Flyway/Liquibase/Sqitch) revisadas por pares y por el DBA, ejecutadas por la canalización con el rol propietario (S71D1).
- Incluyen comentarios de clasificación de datos en el catálogo (S71D5).

### Paso 4 — Cargar y validar los datos iniciales

- Extracción del origen (VELCORE), transformación al nuevo modelo, carga en una tabla de *staging* y paso a las tablas finales en una transacción (S69D5).
- Validación por niveles: recuentos, agregados, hashes por bloques de las tablas críticas, muestreo y validación de negocio (S73D3).

### Paso 5 — Aplicar la protección de datos

- RLS y privilegios de columna para los usos con acceso parcial (S72D4).
- Proceso automatizado de **copias enmascaradas** para preproducción y pruebas, con verificación posterior.

### Paso 6 — Prueba de concepto de la migración de VELCORE

- Elegir el dominio más representativo (inventario: mucha lógica en PL/SQL).
- Evaluar con Ora2Pg, convertir esquema y código, probar funcionalmente y medir el rendimiento; estimar el esfuerzo total y ajustar el plan de las oleadas 3–4 (S73D1).

---

## 4. Plantillas

### 4.1 Matriz de accesos de una base de datos

| Rol / cuenta | Tipo | Privilegios | Autenticación | Aprobado por | Revisión |
|---|---|---|---|---|---|
| `<dominio>_propietario` | Propietario (sin login) | Propietario de los objetos | — | Arquitectura | — |
| `app_<servicio>` | Servicio | Rol `<dominio>_escritura` | SCRAM; secreto rotado | Propietario del sistema | Semestral |
| `<persona>` | Nominal | Rol operativo | Directorio + MFA vía PAM | Responsable DBA | Trimestral |

### 4.2 Informe de validación de carga

```text
Carga:            [origen] → [destino], fecha, responsable
Tablas:           [n] · filas origen / destino por tabla
Agregados:        [sumas, mín/máx, nulos] iguales: sí/no
Hashes por bloque:[tablas críticas] bloques distintos: [n] → análisis
Muestreo:         [n filas] sin diferencias
Validación negocio: [usuarios clave, casos]
Diferencias:      [lista con clasificación y resolución]
Conclusión:       Aceptada / Rechazada
```

---

## 5. Decisiones de implantación en Grupo Veltara

| Tema | Decisión |
|---|---|
| Credenciales de aplicación | Gestor de secretos con **credenciales dinámicas** para PostgreSQL (vida de 24 h, renovación automática); rotación trimestral para las cuentas de servicio de Oracle |
| Personas en PostgreSQL | Autenticación de las cuentas nominales contra el directorio corporativo (LDAP con TLS) solo desde la subred de PAM |
| Personas en Oracle | Cuentas nominales gestionadas centralmente; privilegios administrativos específicos (`SYSBACKUP`, `SYSDG`, `SYSKM`) |
| Catálogo | Carga inicial desde las tablas de productos de VELCORE mediante `oracle_fdw` (S69D4); desde la puesta en marcha, el catálogo nuevo es el **maestro** y VELCORE recibe los cambios de productos por sincronización hasta su retirada (oleada 5) |
| Fidelización | Saldos iniciales importados desde las hojas y tablas actuales con conciliación de saldos totales por país y validación del área de Marketing |
| Entornos no productivos | Copias de producción solo a través de la canalización de enmascaramiento (PostgreSQL Anonymizer en el entorno intermedio aislado; S72D4) |

---

## 6. Ejemplo resuelto

### 6.1 Roles del catálogo como migración versionada (PostgreSQL)

```sql
-- V001__roles_catalogo.sql (ejecutada por la canalización con un rol administrativo de despliegue)
DO $$
BEGIN
  IF NOT EXISTS (SELECT FROM pg_roles WHERE rolname = 'catalogo_propietario') THEN
    CREATE ROLE catalogo_propietario NOLOGIN;
  END IF;
  IF NOT EXISTS (SELECT FROM pg_roles WHERE rolname = 'catalogo_lectura') THEN
    CREATE ROLE catalogo_lectura NOLOGIN;
  END IF;
  IF NOT EXISTS (SELECT FROM pg_roles WHERE rolname = 'catalogo_escritura') THEN
    CREATE ROLE catalogo_escritura NOLOGIN;
  END IF;
END $$;

CREATE SCHEMA IF NOT EXISTS catalogo AUTHORIZATION catalogo_propietario;
REVOKE ALL ON SCHEMA public FROM PUBLIC;
GRANT USAGE ON SCHEMA catalogo TO catalogo_lectura, catalogo_escritura;
ALTER DEFAULT PRIVILEGES FOR ROLE catalogo_propietario IN SCHEMA catalogo
  GRANT SELECT ON TABLES TO catalogo_lectura;
ALTER DEFAULT PRIVILEGES FOR ROLE catalogo_propietario IN SCHEMA catalogo
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO catalogo_escritura;
ALTER DEFAULT PRIVILEGES FOR ROLE catalogo_propietario IN SCHEMA catalogo
  GRANT USAGE, SELECT ON SEQUENCES TO catalogo_escritura;
```

**Qué representa:** el modelo de S74D5 implantado de forma idempotente y versionada: propietario sin inicio de sesión, roles funcionales y privilegios por defecto para los objetos futuros. Las cuentas concretas de las aplicaciones (`app_catalogo_web`, `app_catalogo_admin`) las crea el gestor de secretos como credenciales dinámicas miembros de estos roles.

### 6.2 Credenciales dinámicas desde el gestor de secretos (ejemplo conceptual)

```hcl
# Rol del motor de secretos de base de datos para la web del catálogo (sintaxis de ejemplo de un gestor de secretos)
creation_statements = [
  "CREATE ROLE \"{{name}}\" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}' IN ROLE catalogo_lectura;",
  "ALTER ROLE \"{{name}}\" SET statement_timeout = '5s';"
]
revocation_statements = [ "DROP ROLE IF EXISTS \"{{name}}\";" ]
default_ttl = "24h"
max_ttl     = "72h"
```

**Qué representa:** cada instancia de la aplicación recibe un usuario propio de vida limitada, con privilegios heredados del rol funcional; si una credencial se filtra, caduca sola, y la auditoría identifica la instancia concreta. El pooler debe autenticar a estos usuarios (consulta de autenticación, S75D1 §6.4) y el número de roles creados debe vigilarse.

### 6.3 Esquema del catálogo con clasificación y protección

```sql
-- V002__catalogo_productos.sql
SET ROLE catalogo_propietario;

CREATE TABLE catalogo.productos (
  producto_id  bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  sku          text NOT NULL UNIQUE,
  familia      text NOT NULL,
  nombre       text NOT NULL,
  descripcion  text,
  atributos    jsonb NOT NULL DEFAULT '{}' CHECK (jsonb_typeof(atributos) = 'object'),
  activo       boolean NOT NULL DEFAULT true,
  actualizado  timestamptz NOT NULL DEFAULT now(),
  busqueda     tsvector GENERATED ALWAYS AS (
                 setweight(to_tsvector('catalogo.es_sin_acentos', coalesce(nombre, '')), 'A') ||
                 setweight(to_tsvector('catalogo.es_sin_acentos', coalesce(descripcion, '')), 'C')) STORED
);
CREATE TABLE catalogo.precios (
  sku text NOT NULL REFERENCES catalogo.productos (sku),
  pais char(2) NOT NULL, precio numeric(12,2) NOT NULL, vigente_desde date NOT NULL,
  PRIMARY KEY (sku, pais, vigente_desde));

COMMENT ON TABLE catalogo.productos IS 'Maestro de productos. Clasificación: Interno. Propietario: Dirección Comercial.';
RESET ROLE;
```

**Qué representa:** el esquema del catálogo con atributos variables en JSONB y búsqueda de texto completo almacenada (S69D1–D2); la configuración de búsqueda `catalogo.es_sin_acentos` (con `unaccent`) se crea en una migración previa. Los índices GIN se tratan en S75D4. El catálogo no contiene datos personales (clasificación "Interno", S74D5).

### 6.4 Carga inicial del catálogo desde VELCORE con `oracle_fdw`

```sql
-- En una base de datos de staging (no en producción), con acceso de solo lectura a VELCORE
CREATE EXTENSION IF NOT EXISTS oracle_fdw;
CREATE SERVER velcore FOREIGN DATA WRAPPER oracle_fdw OPTIONS (dbserver '//velcore-scan:1521/VELCORE', prefetch '1000');
CREATE USER MAPPING FOR migrador SERVER velcore OPTIONS (user 'MIG_LECTOR', password '********');
IMPORT FOREIGN SCHEMA "VELCORE" LIMIT TO ("PRODUCTOS", "PRODUCTO_ATRIBUTOS") FROM SERVER velcore INTO ora;

-- Transformación: atributos en filas (modelo EAV de VELCORE) → objeto JSONB por producto
INSERT INTO staging.productos (sku, familia, nombre, descripcion, atributos, activo)
SELECT p.sku, p.familia, p.nombre, p.descripcion,
       coalesce(jsonb_object_agg(a.nombre_atributo, a.valor) FILTER (WHERE a.nombre_atributo IS NOT NULL), '{}'),
       p.estado = 'A'
FROM   ora.productos p
LEFT   JOIN ora.producto_atributos a ON a.producto_id = p.producto_id
GROUP  BY p.sku, p.familia, p.nombre, p.descripcion, p.estado;
```

**Qué representa:** la carga aprovecha `oracle_fdw` para leer de VELCORE con filtros delegados y transforma el modelo EAV antiguo en un documento JSONB por producto; los datos pasan por staging y se validan antes de copiarse a producción (exportación/importación con `COPY` o replicación lógica desde staging). Los valores de los atributos se cargan como texto; una migración posterior tipa los atributos numéricos según el diccionario de familias (S69D1 §5.2). La contraseña se muestra enmascarada.

### 6.5 Validación de la carga (resumen del informe)

```text
 Carga del catálogo VELCORE → pg-catalogo-eu — Ensayo 2
 Productos: origen 309 874 / destino 309 874          ✔
 Precios:   origen 1 214 560 / destino 1 214 560       ✔  · suma de precios por país igual (4 países) ✔
 Atributos: 2 731 405 filas EAV → 309 874 documentos; recuento de claves JSONB = filas EAV con valor ✔
 Hash por bloques (sku, nombre, precio vigente): 0 bloques distintos ✔
 Muestreo de 500 productos revisado por Comercial: 2 incidencias de formato de medidas → corrección en la transformación (no en los datos)
 Búsqueda: 40 consultas de referencia de Comercial con resultados aceptados (con tolerancia a acentos y errores) ✔
 Conclusión: ACEPTADA para la carga de producción
```

**Qué representa:** la validación de S73D3 aplicada: recuentos, agregados, verificación de la transformación EAV → JSONB, hashes por bloques, muestreo con negocio y prueba funcional de la búsqueda; las incidencias se corrigen en el proceso de transformación para que la carga de producción sea repetible.

### 6.6 RLS y enmascaramiento para la fidelización

```sql
-- Centro de atención: solo clientes del país de la sesión; sin columnas de contacto completas
ALTER TABLE fidelizacion.socios ENABLE ROW LEVEL SECURITY;
ALTER TABLE fidelizacion.socios FORCE ROW LEVEL SECURITY;
CREATE POLICY socios_por_pais ON fidelizacion.socios FOR SELECT TO fidelizacion_atencion
  USING (pais = current_setting('app.pais', true));
GRANT SELECT (socio_id, nombre, pais, nivel, saldo_puntos) ON fidelizacion.socios TO fidelizacion_atencion;

COMMENT ON COLUMN fidelizacion.socios.email IS '[DATO PERSONAL] Contacto. Enmascarar en no producción.';
```

```bash
# Canalización de copia enmascarada para preproducción (pasos)
# 1) Restaurar el backup de producción en el entorno intermedio aislado (acceso restringido, auditado)
# 2) Aplicar las reglas de enmascaramiento declaradas (SECURITY LABEL ... 'MASKED WITH ...') y anonimizar
# 3) Verificación automática: ningún email con dominio real, ningún teléfono válido, recuentos coherentes
# 4) Exportar la copia enmascarada a preproducción; destruir la restauración intermedia
```

**Qué representa:** los controles de S74D5 aplicados a la fidelización: filtrado por país y columnas mínimas para el centro de atención, clasificación en el catálogo y un proceso automatizado y verificado para que ningún dato personal real llegue a preproducción (S72D4).

### 6.7 Prueba de concepto de VELCORE (resultados)

```text
 Dominio piloto: inventario (VELCORE, Oracle 12.2)
 Evaluación Ora2Pg: 46 tablas, 18 paquetes PL/SQL (9 400 líneas), 31 disparadores, 12 vistas; nivel de migración "B" (código con reescritura manual)
 Conversión: tipos NUMBER sin precisión → numeric/bigint según uso; DATE → timestamp(0); cadenas vacías → NULL (decisión documentada)
             Paquetes con variables de paquete → funciones + tabla de contexto; AUTONOMOUS_TRANSACTION (registro de errores) → registro asíncrono
 Pruebas: 212 casos funcionales superados de 220 (8 defectos en conversión de fechas y redondeos → corregidos)
 Rendimiento: reserva de existencias p99 4,1 ms (VELCORE: 6,8 ms) con 2 000 reservas/s en preproducción
 Estimación: 38 jornadas por dominio similar; total oleadas 3–4 ≈ 140 jornadas DBA + desarrollo → plan S74D6 viable con 2 personas adicionales en el T4 del año 1
 Riesgo RK-01: rebajado de ALTO a MEDIO
```

**Qué representa:** la prueba de concepto convierte un riesgo abstracto (RI-01, RK-01) en datos: esfuerzo real por dominio, problemas de conversión típicos (S73D1 §3.3) y una primera medida de rendimiento, que ajusta el plan de las oleadas 3–4.

### 6.8 Roles en Oracle (DWH)

```sql
CREATE ROLE dwh_ventas_lectura;
GRANT SELECT ON dwh.v_ventas_diarias_seud TO dwh_ventas_lectura;      -- vistas seudonimizadas (S74D5)
GRANT SELECT ON dwh.v_clientes_seud       TO dwh_ventas_lectura;
CREATE USER ana_ruiz IDENTIFIED GLOBALLY AS 'CN=ana.ruiz,OU=Analitica,DC=veltara,DC=internal' PROFILE perfil_personas;
GRANT CREATE SESSION, dwh_ventas_lectura TO ana_ruiz;
```

**Qué representa:** los analistas acceden al DW con cuentas nominales autenticadas centralmente (usuarios globales con integración de directorio) y solo a vistas seudonimizadas; la sintaxis exacta depende del método de integración con el directorio elegido (CMU, Kerberos u otros).

---

## 7. Criterios de calidad de la fase

| Criterio | Comprobación |
|---|---|
| Modelo de accesos conforme | Matriz de accesos implantada = aprobada (primera revisión, E3.7) |
| Sin secretos expuestos | Credenciales solo en el gestor de secretos; rotación probada |
| Esquemas versionados | Todo objeto creado por migraciones del repositorio |
| Datos validados | Informes de validación aceptados, con negocio |
| Protección de datos activa | RLS, privilegios de columna, clasificación y enmascaramiento verificados |
| Migración fundamentada | Prueba de concepto con esfuerzo, riesgos y rendimiento medidos |

---

## 8. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Crear roles y permisos a mano en producción | Desviaciones y falta de trazabilidad |
| Aplicaciones conectadas con el propietario del esquema | Mínimo privilegio roto; RLS eludida |
| Cargar directamente en tablas finales | Datos inválidos en producción |
| Corregir datos en lugar del proceso de transformación | Errores repetidos en la siguiente carga |
| Copiar producción a preproducción "una vez" sin enmascarar | Exposición de datos personales (S72D4) |
| Saltarse la prueba de concepto de VELCORE | Plan de migración sin base real |

---

## 9. Conexión con el resto del proyecto

| Fase | Relación |
|---|---|
| S75D4 Rendimiento | Índices y ajuste sobre los esquemas y datos cargados |
| S75D5 Automatización | Migraciones y roles ejecutados por la canalización |
| S76 | Backups y recuperación de los datos cargados |
| S77D3 Auditoría | Revisión de accesos, protección de datos y evidencias |
| Oleadas 3–4 | Migración de VELCORE con el método validado |

---

## 10. Referencias

- Seguridad de roles y protección de datos: S72D1, S72D4 · Secretos: S65D5 · FDW: S69D4 · JSONB y texto completo: S69D1–D2
- Migraciones y validación: S64D1, S73D1, S73D3 · Gestión de cambios: S71D1
- [PostgreSQL — Database Roles](https://www.postgresql.org/docs/current/user-manag.html)
- [PostgreSQL — Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [oracle_fdw](https://github.com/laurenz/oracle_fdw) · [Ora2Pg](https://ora2pg.darold.net/documentation.html)
- [Oracle Database Security Guide 19c — Managing Security for Oracle Database Users](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/)
