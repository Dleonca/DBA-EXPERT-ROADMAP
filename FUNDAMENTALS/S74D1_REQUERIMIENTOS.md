# Semana 74 · Día 1 — Proyecto final: Requerimientos

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Fase del proyecto:** 1 de 5 de la semana de diseño (Requerimientos → Arquitectura → Dimensionamiento → Selección de motores → Diseño de seguridad)
> **Tipo de documento:** guía de proyecto. Define el **caso común** (Grupo Veltara, empresa ficticia) que se usará durante todo el Mes 18, los entregables de esta fase, el método para obtenerlos y un ejemplo resuelto.
> **Proyecto final (calendario):** diseñar, implementar, probar y defender una infraestructura empresarial con PostgreSQL y Oracle, justificando por qué elegirías cada motor para diferentes necesidades.

---

## 1. Objetivo de la fase

Obtener y documentar los **requerimientos** que la infraestructura de bases de datos debe cumplir, de forma que todas las decisiones posteriores (arquitectura, dimensionamiento, elección de motor, seguridad, implementación y pruebas) puedan **justificarse y verificarse** contra ellos.

Al terminar esta fase se debe poder responder, para cada sistema:

- ¿Qué hace y para quién? (requerimientos funcionales y de datos)
- ¿Cuánto volumen y carga soporta hoy y en tres años?
- ¿Qué disponibilidad, rendimiento, durabilidad y recuperación necesita? (SLO, RPO, RTO)
- ¿Qué obligaciones de seguridad y cumplimiento aplican?
- ¿Qué restricciones existen (proveedores, licencias, presupuesto, personas, plazos)?

---

## 2. El caso común: Grupo Veltara (empresa ficticia)

> Grupo Veltara, sus sistemas, cifras y personas son **inventados** para este proyecto. Cualquier parecido con organizaciones reales es casual.

### 2.1 Perfil de la organización

| Aspecto | Descripción |
|---|---|
| Actividad | Distribución minorista omnicanal (tiendas físicas y comercio electrónico) de hogar, electrónica y moda |
| Sede | Madrid (España) |
| Países | España, Portugal, México y Colombia |
| Tiendas | 420 (España 260, Portugal 40, México 90, Colombia 30) y 6 almacenes logísticos |
| Canal online | Tienda web y aplicación móvil en los cuatro países |
| Filial financiera | **Veltara Finanzas**, establecimiento financiero de crédito con sede en España: tarjeta de crédito propia y financiación de compras |
| Empleados | ~14 000 (TI: 210; equipo de bases de datos: 6 DBA — 4 con experiencia principal en Oracle y 2 en PostgreSQL) |

### 2.2 Situación actual (*as-is*)

| Sistema actual | Tecnología | Problemas |
|---|---|---|
| **VELCORE**: monolito con pedidos online, clientes e inventario | Oracle Database 12.2 EE, instancia única + standby Data Guard en el CPD2 | Versión fuera de soporte; saturación en Black Friday (CPU > 95 %, pedidos rechazados en 2025); latencia de 130–180 ms para México y Colombia; aplicación propia difícil de evolucionar |
| **ERP financiero** (paquete de un fabricante: contabilidad, compras, tesorería) | Oracle Database 19c EE, Data Guard | Estable; el fabricante solo certifica Oracle Database |
| **Core de tarjeta y créditos** de Veltara Finanzas (paquete de un fabricante especializado) | Oracle Database 19c EE, Data Guard síncrono al CPD2 | Estable; sujeto a DORA; el fabricante certifica Oracle 19c y 23ai |
| **DW corporativo** | Oracle Database 12.2 EE con Partitioning, 14 TB | Versión fuera de soporte; cargas nocturnas que terminan cerca de las 06:00 |
| **Catálogo de productos** | Tablas dentro de VELCORE + motor de búsqueda externo | Duplicidad; sincronización por procesos nocturnos |
| **Fidelización** (puntos Veltara+) | Hojas de cálculo y tablas en VELCORE | Funcionalidad limitada; nuevo programa previsto |
| **Ventas de tienda (TPV)** | Ficheros nocturnos de cada tienda hacia VELCORE y el DW | Sin visión de ventas en tiempo casi real |

Infraestructura: dos CPD propios en Madrid (CPD1 y CPD2, a 25 km), un tercer emplazamiento en Barcelona usado solo para backups, y una cuenta en un proveedor de nube pública con regiones en la UE y en México (sin bases de datos todavía).

### 2.3 Motivaciones del proyecto

| ID | Motivación | Fuente |
|---|---|---|
| M1 | Eliminar versiones de Oracle fuera de soporte (VELCORE 12.2, DW 12.2) | Riesgo R-DB-02 tipo (S72D5) |
| M2 | Soportar el crecimiento y los picos (Black Friday ×6) sin rechazar pedidos | Incidente de noviembre de 2025 |
| M3 | Reducir la latencia de la experiencia online en México y Colombia | Dirección digital |
| M4 | Reducir el coste de licencias y soporte de bases de datos un 25 % en tres años | Dirección financiera |
| M5 | Cumplir DORA (Veltara Finanzas), RGPD y leyes de protección de datos de México y Colombia, PCI DSS | Cumplimiento |
| M6 | Habilitar nuevas capacidades: catálogo con búsqueda, fidelización en tiempo real, ventas de tienda casi en tiempo real | Negocio |

---

## 3. Entregables de la fase

| ID | Entregable | Contenido mínimo |
|---|---|---|
| E1.1 | **Mapa de interesados** | Quién aporta, valida y aprueba requerimientos por sistema |
| E1.2 | **Catálogo de sistemas en alcance** | Sistemas, función, propietario, criticidad, situación actual |
| E1.3 | **Requerimientos funcionales y de datos** | Por sistema: qué datos gestiona, operaciones principales, integraciones |
| E1.4 | **Requerimientos no funcionales** | Volumen, carga, crecimiento, SLO, RPO/RTO, latencia, concurrencia, retención |
| E1.5 | **Requerimientos de seguridad y cumplimiento** | Clasificación de datos, normas aplicables, controles exigidos |
| E1.6 | **Restricciones, supuestos y riesgos iniciales** | Certificaciones de fabricantes, licencias, presupuesto, equipo, plazos |
| E1.7 | **Matriz de trazabilidad** | Requerimiento → decisión de diseño → prueba (se completará en fases siguientes) |
| E1.8 | **Acta de validación** | Aprobación de los requerimientos por los propietarios |

---

## 4. Método paso a paso

### Paso 1 — Identificar interesados

| Rol | Qué aporta |
|---|---|
| Propietarios de negocio de cada sistema | Procesos, criticidad, horarios, coste de la indisponibilidad |
| Arquitectura empresarial | Estrategia tecnológica, estándares |
| Desarrollo / proveedores de aplicaciones | Patrones de acceso, certificaciones, dependencias |
| Seguridad (CISO), DPO, cumplimiento | Clasificación, normas, controles |
| Operaciones / DBA | Situación actual, incidentes, métricas, capacidades del equipo |
| Finanzas / compras | Presupuesto, licencias, contratos |

### Paso 2 — Recopilar información

| Técnica | Uso |
|---|---|
| Entrevistas estructuradas | Con cada propietario: procesos, picos, impacto de caídas |
| Análisis de métricas actuales | AWR/Statspack, `pg_stat_*`, monitorización: volumen, carga, crecimiento (S39D1, S71D3) |
| Revisión de incidentes y postmortems | Problemas recurrentes (S70D5) |
| Inventario técnico | Tamaños, versiones, dependencias, conexiones reales (S73D1) |
| Revisión documental | Contratos, certificaciones de fabricantes, políticas, BIA (análisis de impacto en el negocio) |
| Talleres | Priorización y resolución de conflictos entre requerimientos |

### Paso 3 — Formular requerimientos verificables

Un buen requerimiento es **específico, medible, justificado y verificable**:

| Débil | Verificable |
|---|---|
| "El sistema debe ser rápido" | "El 99 % de las transacciones de alta de pedido debe completarse en menos de 300 ms en el servidor de aplicaciones, con 22 000 pedidos/hora" |
| "Alta disponibilidad" | "Disponibilidad de escritura del 99,95 % mensual; RPO 0 ante la pérdida de un nodo; RTO ≤ 5 minutos" |
| "Debe ser seguro" | "Los datos personales se cifran en reposo y en tránsito (TLS 1.2+); los accesos administrativos requieren MFA y se auditan en el SIEM" |

Formato recomendado: identificador, enunciado, justificación (motivación o norma), prioridad (MoSCoW: *Must, Should, Could, Won't*), criterio de verificación, propietario.

### Paso 4 — Cuantificar volúmenes y crecimiento

- Métricas actuales (filas, tamaño, transacciones por segundo, sesiones, generación de redo/WAL).
- Impulsores de negocio (clientes, pedidos, tiendas) y su previsión a tres años.
- Picos: Black Friday, campaña de Navidad, rebajas, cierres contables.
- Retención: cuánto tiempo se conservan los datos en línea, archivados y en backups.

### Paso 5 — Derivar niveles de servicio

- A partir del **coste de la indisponibilidad** y de la **pérdida de datos tolerable** de cada proceso (S51D1, S67D3, S71D2).
- Distinguir fallo de un componente, de un CPD/zona y de una región.

### Paso 6 — Identificar obligaciones y restricciones

- Normas por tipo de dato y entidad (S72D3).
- Certificaciones de fabricantes de paquetes (condicionan el motor).
- Licencias existentes y su vigencia, presupuesto, conocimientos del equipo, plazos (fin de soporte).

### Paso 7 — Priorizar, resolver conflictos y validar

- Conflictos típicos: RPO 0 entre regiones frente a latencia (S68D3); coste frente a disponibilidad (S71D4).
- Decisiones del negocio registradas; validación formal (acta).

---

## 5. Plantillas

### 5.1 Ficha de requerimiento

```text
ID:              RNF-PED-03
Sistema:         Pedidos online
Tipo:            No funcional — disponibilidad
Enunciado:       Disponibilidad de escritura del 99,95 % mensual, medida con sondas sintéticas de alta de pedido.
Justificación:   M2; coste estimado de indisponibilidad 48 000 €/hora en temporada alta.
Prioridad:       Must
Verificación:    Pruebas de fallos (semana 77) + SLO medido en producción.
Propietario:     Directora de Negocio Digital
Estado:          Validado (acta E1.8)
```

### 5.2 Ficha de sistema

```text
Sistema / código:     [nombre] / [código]
Función:              [descripción breve]
Propietario negocio:  [rol]
Criticidad:           [alta / media / baja] — justificación
Usuarios y canales:   [quién lo usa y cómo]
Datos principales:    [entidades, clasificación]
Integraciones:        [sistemas de entrada y salida, mecanismo]
Volumen actual/3 años:[tamaño, filas clave, tps pico]
SLO / RPO / RTO:      [valores por escenario]
Retención:            [en línea, archivo, backups]
Normas aplicables:    [lista]
Restricciones:        [certificaciones, licencias, horarios]
```

### 5.3 Matriz de trazabilidad (se completa en las siguientes fases)

| Requerimiento | Decisión de diseño (S74) | Implementación (S75–S76) | Prueba (S77) | Estado |
|---|---|---|---|---|
| RNF-PED-03 | ADR de alta disponibilidad (S74D2) | Patroni 3 nodos (S76D1) | Prueba de fallo de nodo (S77D2) | Pendiente |

---

## 6. Ejemplo resuelto: requerimientos de Grupo Veltara

### 6.1 Catálogo de sistemas en alcance (E1.2)

| Código | Sistema (destino) | Función | Propietario | Criticidad |
|---|---|---|---|---|
| PED | Pedidos online | Carrito, pedidos, pagos (tokenizados), estados de envío | Dir. Negocio Digital | Alta |
| CLI | Clientes | Ficha de cliente, consentimientos, direcciones | Dir. Negocio Digital / DPO | Alta |
| INV | Inventario | Existencias por tienda y almacén, reservas | Dir. Operaciones | Alta |
| CAT | Catálogo y búsqueda | Productos, atributos variables, precios, búsqueda | Dir. Comercial | Media-alta |
| FID | Fidelización Veltara+ | Puntos, niveles, canjes | Dir. Marketing | Media |
| TPV | Ventas de tienda | Recepción casi en tiempo real de tickets de las 420 tiendas | Dir. Operaciones | Media-alta |
| ERP | ERP financiero (paquete) | Contabilidad, compras, tesorería | Dir. Financiera | Alta |
| TAR | Core de tarjeta y créditos (paquete) | Cuentas de tarjeta, movimientos, financiación | CEO Veltara Finanzas | Crítica |
| DWH | Data warehouse corporativo | Analítica de ventas, finanzas, riesgos | Dir. Datos | Media |

Los sistemas PED, CLI e INV sustituyen a VELCORE (Oracle 12.2); CAT, FID y TPV son nuevos o reconstruidos; ERP, TAR y DWH se mantienen funcionalmente.

### 6.2 Volumen y crecimiento (extracto de E1.4)

| Sistema | Métrica | Actual | Año 3 | Pico |
|---|---|---|---|---|
| PED | Pedidos online/día | 25 000 | 38 000 | Black Friday: 180 000/día; 22 000 pedidos en la hora pico |
| PED | Líneas por pedido | 3,4 | 3,4 | — |
| CLI | Clientes registrados (activos) | 3,2 M (1,5 M) | 4,9 M (2,3 M) | — |
| INV | Registros de existencias | 85 000 SKU × 426 ubicaciones ≈ 36 M | ≈ 45 M | 9 000 actualizaciones/s en reposiciones y pico de ventas |
| CAT | Productos (con variantes) | 85 000 (310 000) | 120 000 (450 000) | 1 500 búsquedas/s en Black Friday |
| FID | Movimientos de puntos/mes | — (nuevo) | 9 M | 6 000/min en campaña |
| TPV | Tickets/día | 1,1 M | 1,4 M | 3× en sábados de campaña |
| TAR | Tarjetas / movimientos/mes | 410 000 / 2,3 M | 600 000 / 3,5 M | Autorizaciones: 120/s en pico |
| ERP | Tamaño de base de datos | 2,1 TB | 3,0 TB | Cierre mensual |
| DWH | Tamaño | 14 TB | 26 TB | Carga nocturna 01:00–05:30 |

### 6.3 Niveles de servicio (extracto de E1.4)

| Sistema | Disponibilidad (SLO) | Latencia | RPO (nodo / CPD-zona / región) | RTO (nodo / CPD-zona / región) | Horario |
|---|---|---|---|---|---|
| PED | 99,95 % mensual | p99 alta de pedido < 300 ms (app) | 0 / 0 / ≤ 1 min | 5 min / 15 min / 1 h | 24×7 |
| CLI | 99,95 % | p99 lectura < 50 ms | 0 / 0 / ≤ 1 min | 5 min / 15 min / 1 h | 24×7 |
| INV | 99,9 % | p99 reserva < 100 ms | 0 / ≤ 30 s / ≤ 5 min | 5 min / 30 min / 2 h | 24×7 |
| CAT | 99,9 % | p95 búsqueda < 150 ms | ≤ 15 min (reconstruible) | 15 min / 30 min / 2 h | 24×7 |
| FID | 99,9 % | p99 consulta saldo < 100 ms | ≤ 1 min | 15 min / 30 min / 4 h | 24×7 |
| TPV | 99,5 % recepción (las tiendas almacenan y reenvían) | Ventas visibles < 5 min | ≤ 5 min | 30 min / 1 h / 8 h | 24×7 |
| ERP | 99,9 % (06:00–24:00) | Según el fabricante | ≤ 5 min | 30 min / 2 h / 8 h | Ampliado |
| TAR | **99,95 %** | Autorización p99 < 200 ms (BD) | **0 / 0 / ≤ 1 min** | 5 min / **30 min** / 4 h | 24×7 |
| DWH | 99,5 % | Informes p95 < 10 s | 24 h | 4 h / 8 h / 24 h | Datos listos a las 06:00 |

### 6.4 Requerimientos funcionales y de datos (extracto de E1.3)

| ID | Requerimiento | Prioridad |
|---|---|---|
| RF-PED-01 | Alta de pedido con reserva de inventario y pago tokenizado en una transacción de negocio consistente | Must |
| RF-PED-04 | Los pedidos de clientes de México y Colombia se registran en una plataforma situada en la región de la nube de México (latencia) | Must |
| RF-INV-02 | La reserva de existencias no puede vender más unidades de las disponibles (sin sobreventa) | Must |
| RF-CAT-01 | Atributos de producto variables por familia, sin cambios de esquema por cada nueva familia | Should |
| RF-CAT-02 | Búsqueda de texto con tolerancia a acentos y errores tipográficos en español y portugués | Must |
| RF-FID-01 | Saldo de puntos actualizado en menos de 1 minuto tras cada compra (online y tienda) | Should |
| RF-TPV-01 | Recepción continua de tickets con almacenamiento y reenvío en caso de corte de comunicaciones de la tienda | Must |
| RF-DWH-01 | El DW recibe cambios de PED, CLI, INV, FID y TPV con retraso ≤ 15 min en horario diurno | Should |
| RF-INT-01 | El ERP recibe diariamente los asientos de ventas (online y tienda) agregados por centro | Must |

### 6.5 Seguridad y cumplimiento (extracto de E1.5)

| Dato / sistema | Clasificación | Normas | Requerimientos clave |
|---|---|---|---|
| Datos de clientes (CLI, PED, FID) | Confidencial — datos personales | RGPD, leyes de protección de datos de México y Colombia, normativa portuguesa | Cifrado en reposo y tránsito; minimización; enmascaramiento en no producción; supresión y anonimización tras 6 años de inactividad; derechos de los interesados en ≤ 30 días |
| Pagos online (PED) | Confidencial | PCI DSS | Sin PAN en la base de datos (tokenización por la pasarela); fuera del alcance del entorno de titulares de tarjeta |
| Tarjeta y créditos (TAR) | Restringido | DORA, PCI DSS (entorno de titulares de tarjeta), RGPD, normativa bancaria | Segmentación; MFA; auditoría de accesos con revisión; RPO 0 ante pérdida de CPD; pruebas de resiliencia anuales; gestión de riesgo de terceros TIC |
| ERP | Confidencial — financiero | Normativa mercantil y fiscal; controles internos | Separación de funciones; trazabilidad de cambios; conservación 10 años |
| DWH | Confidencial (seudonimizado) | RGPD | Clientes seudonimizados (S72D4); acceso por roles |
| Todos | — | ISO/IEC 27001 (certificación del grupo) | Línea base CIS, parches en plazo, backups inmutables, auditoría al SIEM |

### 6.6 Restricciones y supuestos (E1.6)

| ID | Restricción / supuesto |
|---|---|
| RS-01 | El ERP y el core TAR son paquetes de fabricantes que **solo certifican Oracle Database** (TAR: 19c y 23ai) |
| RS-02 | Veltara dispone de licencias Oracle EE por procesador para los servidores actuales de ERP, TAR, VELCORE y DWH (con Partitioning en DWH y Diagnostics/Tuning Pack en ERP y TAR); sin Active Data Guard ni GoldenGate |
| RS-03 | Objetivo financiero: −25 % de coste de licencias y soporte de bases de datos en 3 años (M4) |
| RS-04 | Equipo de 6 DBA; se aprobará formación en PostgreSQL y 1 incorporación |
| RS-05 | Los CPD1 y CPD2 se mantienen; la estrategia de nube permite nuevos sistemas en la nube pública (UE y México) |
| RS-06 | VELCORE debe retirarse antes de noviembre del año 2 (antes de un segundo Black Friday en la plataforma antigua) |
| SU-01 | Las previsiones de negocio (tabla 6.2) son las aprobadas por la dirección en el plan estratégico |
| SU-02 | La pasarela de pago y el procesador de tarjetas son servicios externos que tokenizan los PAN |

### 6.7 Riesgos iniciales (para la gestión de riesgos, S72D5)

| ID | Riesgo inicial |
|---|---|
| RI-01 | Migración de VELCORE (Oracle → PostgreSQL) más compleja de lo estimado (código PL/SQL, semántica) |
| RI-02 | Experiencia limitada del equipo en PostgreSQL en producción |
| RI-03 | Latencia entre la nube y los CPD para integraciones síncronas (pedidos → ERP, TPV → FID) |
| RI-04 | Coste de la nube superior al previsto (transferencia de datos, alta disponibilidad) |
| RI-05 | Requisitos de DORA sobre proveedores TIC si TAR o sus dependencias se trasladan a la nube |

---

## 7. Criterios de calidad de la fase

| Criterio | Comprobación |
|---|---|
| Completitud | Todos los sistemas en alcance tienen ficha, volumen, SLO/RPO/RTO, clasificación y normas |
| Verificabilidad | Cada requerimiento no funcional tiene un criterio medible y una prueba prevista |
| Justificación | Cada requerimiento remite a una motivación, norma o decisión de negocio |
| Coherencia | Sin contradicciones (por ejemplo, RPO 0 entre regiones con latencia de 300 ms sin aceptar su coste) |
| Realismo | Volúmenes basados en métricas actuales y previsiones aprobadas |
| Escenarios de fallo | RPO/RTO distinguen nodo, CPD/zona y región |
| Validación | Acta firmada por los propietarios |
| Trazabilidad | Matriz creada y preparada para las fases siguientes |

---

## 8. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Copiar SLO "estándar" (99,99 % para todo) | Sobrecoste o compromisos imposibles |
| Usar volúmenes medios sin picos | Dimensionamiento insuficiente en Black Friday o cierres |
| Olvidar requerimientos operativos (backups, auditoría, retención) | Diseño incompleto |
| No registrar restricciones de fabricantes | Elegir un motor no certificado para un paquete |
| Requerimientos sin propietario | Nadie valida ni prioriza |
| Mezclar requerimientos con soluciones ("usar Patroni") | Se cierra el diseño antes de analizar alternativas |
| No distinguir fallos de nodo, CPD y región | RPO/RTO ambiguos e inverificables |

---

## 9. Conexión con las siguientes fases

| Fase | Qué toma de esta |
|---|---|
| S74D2 Arquitectura | Sistemas, integraciones, SLO/RPO/RTO por escenario, latencias, ubicación |
| S74D3 Dimensionamiento | Volúmenes, crecimiento, picos, retención |
| S74D4 Selección de motores | Requerimientos funcionales, restricciones de fabricantes, licencias, coste, equipo |
| S74D5 Diseño de seguridad | Clasificación, normas, requisitos de control |
| S75–S77 | Matriz de trazabilidad para implementar y probar |

---

## 10. Referencias del curso y documentación

- Planificación de capacidad: S39D1 · Gestión de la capacidad: S71D3
- RPO y RTO: S51D1 · Disponibilidad y SLO: S67D3, S71D2
- Arquitecturas multirregión y latencia: S68D2, S68D3
- Cumplimiento y protección de datos: S72D3, S72D4 · Gestión de riesgos: S72D5
- Migraciones críticas: S73D1
- ISO/IEC/IEEE 29148:2018 — *Systems and software engineering — Requirements engineering*
- [Google SRE Book — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
