# Semana 74 · Día 3 — Proyecto final: Dimensionamiento

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Fase del proyecto:** 3 de 5 de la semana de diseño (Requerimientos → Arquitectura → **Dimensionamiento** → Selección de motores → Diseño de seguridad)
> **Tipo de documento:** guía de proyecto aplicada al caso **Grupo Veltara** (empresa ficticia, S74D1). Las técnicas de cálculo se estudiaron en **S39D1** (planificación de capacidad) y **S71D3** (gestión de la capacidad); aquí se aplican al proyecto.

---

## 1. Objetivo de la fase

Traducir los **volúmenes, picos y crecimiento** (S74D1) y la **topología** (S74D2) en recursos concretos para cada base de datos: **almacenamiento, CPU, memoria, E/S, conexiones, red y backups**, con margen para picos y fallos, a un horizonte de **tres años**. El resultado es la base para el coste (S74D4), la implementación (S75) y las pruebas de carga y capacidad (S77D1, S77D4), que confirmarán o corregirán estas estimaciones.

El dimensionamiento de diseño es una **estimación razonada**: debe documentar sus supuestos, su incertidumbre y cómo se validará.

---

## 2. Entregables de la fase

| ID | Entregable | Contenido mínimo |
|---|---|---|
| E3.1 | **Modelo de carga** | Impulsores de negocio → operaciones de base de datos por sistema (media, pico de diseño) |
| E3.2 | **Estimación de almacenamiento** | Datos, índices, crecimiento, retención, holgura, WAL/redo, archivos temporales |
| E3.3 | **Estimación de cómputo y memoria** | CPU (núcleos/vCPU) y RAM por nodo, con objetivo de utilización y margen |
| E3.4 | **Estimación de E/S** | IOPS y rendimiento en pico; tipo de almacenamiento |
| E3.5 | **Conexiones y red** | Sesiones/pooling; ancho de banda de replicación, DR, CDC y backups |
| E3.6 | **Backups y DR** | Capacidad de repositorios; tiempos de restauración frente a RTO |
| E3.7 | **Tabla resumen de recursos** | Nodos y tamaños por sistema y ubicación |
| E3.8 | **Supuestos, incertidumbre y plan de validación** | Qué se comprobará en pruebas de carga (S77D1) |

---

## 3. Método paso a paso

### Paso 1 — Definir el pico de diseño

- **Pico de diseño** = el mayor de los picos relevantes en el horizonte (por ejemplo, la hora pico de Black Friday del año 3), no la media.
- Añadir los efectos de **fallo**: tras perder un nodo o una zona, los restantes deben soportar el pico (S71D3, N+1).

### Paso 2 — Construir el modelo de carga

```text
 Impulsor de negocio (pedidos/hora, tickets/día, búsquedas/s)
   × operaciones de base de datos por unidad de negocio (transacciones, filas escritas, consultas)
   = carga de base de datos (tps, filas/s, consultas/s)
```

Fuentes: métricas del sistema actual (AWR/ASH de VELCORE, `pg_stat_statements` si existe), trazas de la aplicación, prototipos y pruebas de carga tempranas.

### Paso 3 — Estimar el almacenamiento

```text
 Tamaño = Σ (filas × tamaño medio de fila) × (1 + factor de índices)
          × (1 + holgura por bloat/fragmentación/espacio libre)
          + retención en línea (particiones) + crecimiento a 3 años
          + WAL/redo retenido, temporales, archivos de la base de datos del sistema
```

### Paso 4 — Estimar CPU

Dos enfoques complementarios:

| Enfoque | Descripción |
|---|---|
| **Escalado desde lo medido** | Demanda de CPU medida en el sistema actual en su pico × factor de crecimiento × factor de incertidumbre (cambio de motor, de aplicación) |
| **Bottom-up** | Coste de CPU por operación (medido en un prototipo) × operaciones por segundo |

Después: dividir por el **objetivo de utilización en pico** (por ejemplo, ≤ 60 %) para mantener la latencia (S39D1: crecimiento no lineal de la cola).

### Paso 5 — Estimar memoria

- Mantener en memoria el **working set** (datos e índices calientes) para evitar E/S en el camino crítico.
- PostgreSQL: `shared_buffers` (~25 % de la RAM) + caché del SO + `work_mem` × operaciones concurrentes + mantenimiento.
- Oracle: SGA (buffer cache, shared pool) + PGA agregada.

### Paso 6 — Estimar E/S y red

- IOPS de escritura: commits (WAL/redo), checkpoints, vacuum/DBWR; de lectura: fallos de caché.
- Red: generación de WAL/redo en pico → replicación síncrona, standby remota, CDC; backups y restauraciones.

### Paso 7 — Backups y tiempos de restauración

- Capacidad de repositorios según política (completos, incrementales, WAL/archivados, retención, copias inmutables).
- **Tiempo de restauración** = tamaño / rendimiento de restauración + aplicación de logs; comparar con el RTO de los escenarios que dependan de restaurar.

### Paso 8 — Documentar supuestos y validar

- Cada cifra con su fuente o supuesto; incertidumbre explícita; plan de pruebas que la confirme.

---

## 4. Plantillas

### 4.1 Hoja de dimensionamiento por base de datos

```text
Base de datos:            [nombre] — ubicación [región/CPD]
Pico de diseño:           [operaciones/s, fuente]
Almacenamiento (año 3):   datos [GB] + índices [GB] + holgura [%] + retención/particiones [GB] = [GB]
CPU:                      demanda pico [núcleos] × incertidumbre [x] / utilización objetivo [%] = [vCPU] → clase [vCPU]
Memoria:                  working set [GB] → RAM [GB]
E/S:                      IOPS pico [n], rendimiento [MB/s] → volumen [tipo, IOPS aprovisionadas]
Conexiones:               sesiones de aplicación [n] → pooling → max_connections/procesos [n]
WAL/redo pico:            [MB/s] → replicación/DR [Mbit/s]
Backups:                  repositorio [TB]; restauración completa [h] frente a RTO [h]
Supuestos e incertidumbre:[lista]
Validación:               [prueba en S77]
```

### 4.2 Registro de supuestos

| ID | Supuesto | Fuente | Incertidumbre | Validación |
|---|---|---|---|---|
| SD-01 | ... | ... | ±% | Prueba S77D1 |

---

## 5. Ejemplo resuelto: dimensionamiento de Grupo Veltara

### 5.1 Supuestos principales (E3.8)

| ID | Supuesto | Fuente | Incertidumbre |
|---|---|---|---|
| SD-01 | Pico de diseño de pedidos: 22 000 pedidos en la hora pico del año 3 (Black Friday) | S74D1 §6.2 | ±15 % |
| SD-02 | Reparto de la actividad online: 70 % región UE (ES, PT), 30 % región LATAM (MX, CO) | Ventas online actuales por país | ±10 puntos |
| SD-03 | En el pico de Black Friday 2025, VELCORE procesó 15 000 pedidos/h con **14 núcleos ocupados** de 16 (saturado: parte de la demanda quedó en cola o se rechazó) | AWR de VELCORE | Medido |
| SD-04 | Demanda no atendida en el pico medido: +20 % | Pedidos rechazados y colas en ASH | ±10 % |
| SD-05 | Reparto de la CPU de VELCORE por dominio: pedidos 45 %, inventario 35 %, clientes 20 % | ASH por módulo/acción de la aplicación | ±5 puntos |
| SD-06 | Factor de incertidumbre por cambio de motor y reescritura de la aplicación: ×1,3 | Criterio del equipo; se validará en S77D1 | Alta |
| SD-07 | Equivalencia de cómputo: 1 núcleo físico del servidor actual ≈ 2 vCPU de la nube (hiperhilo) | Pruebas de referencia del proveedor y propias | ±20 % |
| SD-08 | Utilización objetivo de CPU en el pico de diseño: ≤ 60 % en el primario | S39D1 | — |
| SD-09 | Retención en línea: pedidos 3 años (resto archivado, S67D4); movimientos de inventario 90 días; tickets de TPV 30 días; movimientos de fidelización 3 años | Requerimientos y negocio | — |
| SD-10 | Holgura de almacenamiento: +30 % (bloat, espacio libre, operaciones de mantenimiento) | S39D1 | — |

### 5.2 Modelo de carga (E3.1, extracto)

| Sistema | Pico de diseño (año 3) | Carga de base de datos derivada |
|---|---|---|
| PED | 22 000 pedidos/h (UE 15 400; LATAM 6 600) | ~25 transacciones por pedido (carrito, reserva, pago, estados) → UE ~107 tps de escritura + lecturas de historial y estado |
| INV | 9 000 actualizaciones de existencias/s (UE 6 300; LATAM 2 700) | Actualizaciones cortas por fila (reservas, ventas de tienda, reposiciones) |
| CAT | 1 500 búsquedas/s + navegación | Consultas de texto completo y JSONB (S69D1–D2), mayoritariamente en réplicas |
| FID | 6 000 movimientos/min (100/s) | Inserciones y actualización de saldo |
| TPV | 3 × 1,4 M tickets/día en sábado de campaña; hora pico 12 % → ~140 tickets/s | ~840 filas/s (cabecera y líneas) |

### 5.3 Almacenamiento (E3.2)

| Base de datos | Cálculo resumido (año 3) | UE | LATAM |
|---|---|---|---|
| `pedidos` | ~5 KB por pedido (datos + índices); 36,7 M pedidos en 3 años + histórico migrado de 2 años (≈ 21 M) → ~290 GB; +30 % | **265 GB** | **113 GB** |
| `clientes` | 4,9 M clientes × ~10 KB (datos, direcciones, consentimientos, índices) ≈ 49 GB; +30 % | **45 GB** | **19 GB** |
| `inventario` | Existencias 45 M filas ≈ 14 GB + movimientos 8 M/día × 250 B × 90 días ≈ 180 GB; +30 % | **176 GB** | **76 GB** |
| `catalogo` | 450 000 variantes × ~4 KB JSONB + índices GIN/texto completo (×2,5) + precios ≈ 10 GB; +30 % | **13 GB** (réplicas en LATAM) | — |
| `fidelizacion` | 9 M movimientos/mes × 0,3 KB × 36 meses ≈ 97 GB + saldos; +30 % | **90 GB** | **38 GB** |
| `tpv-ingesta` | 1,4 M tickets/día × 2 KB × 30 días ≈ 84 GB (+índices) ≈ 110 GB; reparto 65/35; +30 % | **93 GB** | **50 GB** |
| `erp` (CPD) | 2,1 TB → 3,0 TB (S74D1) | 3,0 TB | — |
| `tar` (CPD) | 1,2 TB → 1,9 TB (crecimiento de tarjetas y movimientos) | 1,9 TB | — |
| `dwh` (CPD) | 14 TB → 26 TB (S74D1) | 26 TB | — |

Los volúmenes de las bases de datos en la nube son moderados: el reto del proyecto está en la **concurrencia, la disponibilidad y la latencia**, no en el tamaño. Se aprovisiona almacenamiento con el doble de la estimación del año 1 y ampliación en línea con alertas de "días hasta agotamiento" (S71D3).

### 5.4 CPU y memoria (E3.3)

```text
 Demanda de CPU de VELCORE en su pico (SD-03, SD-04): 14 núcleos × 1,2 = 16,8 núcleos para 15 000 pedidos/h
 Escalado al pico de diseño (SD-01): 16,8 × 22 000 / 15 000 = 24,6 núcleos (PED + INV + CLI, todas las regiones)
 Reparto por dominio (SD-05) y región (SD-02), incertidumbre ×1,3 (SD-06), 2 vCPU por núcleo (SD-07), utilización ≤ 60 % (SD-08):

   pedidos-eu:     24,6 × 0,45 × 0,70 = 7,7 núcleos × 1,3 × 2 / 0,6 = 33 vCPU  → clase 48 vCPU (32 sin margen suficiente)
   inventario-eu:  24,6 × 0,35 × 0,70 = 6,0 núcleos → 26 vCPU                 → clase 32 vCPU
   clientes-eu:    24,6 × 0,20 × 0,70 = 3,4 núcleos → 15 vCPU                 → clase 16 vCPU
   pedidos-latam:  24,6 × 0,45 × 0,30 = 3,3 núcleos → 14 vCPU                 → clase 16 vCPU
   inventario-latam: 2,6 núcleos → 11 vCPU                                     → clase 16 vCPU
   clientes-latam:   1,5 núcleos → 6,4 vCPU                                    → clase 8 vCPU
```

| Base de datos | Base del cálculo de CPU | vCPU / RAM por nodo | Justificación de la memoria |
|---|---|---|---|
| `pedidos-eu` | Escalado desde VELCORE | **48 / 192 GB** | Working set: pedidos de 90 días + índices ≈ 40 GB; caché amplia para picos |
| `inventario-eu` | Escalado desde VELCORE | **32 / 128 GB** | Existencias (14 GB) y movimientos recientes en memoria |
| `clientes-eu` | Escalado desde VELCORE | **16 / 64 GB** | Base de datos completa (45 GB) cabe en memoria |
| `catalogo` | Bottom-up: 1 500 búsquedas/s × ~5 ms CPU ≈ 7,5 núcleos repartidos en 4 nodos de lectura (2 en UE-1, 2 en MX-1) | **16 / 64 GB** | Base de datos completa en memoria |
| `fidelizacion-eu` | Bottom-up: 70 escrituras/s + consultas de saldo | **8 / 32 GB** | Saldos activos en memoria |
| `tpv-ingesta-eu` | Bottom-up: ~100 tickets/s (≈ 600 filas/s) | **8 / 32 GB** | Buffer de entrada |
| `pedidos-latam` | Escalado | **16 / 64 GB** | — |
| `inventario-latam` | Escalado | **16 / 64 GB** | — |
| `clientes-latam` | Escalado | **8 / 32 GB** | — |
| `fidelizacion-latam` / `tpv-ingesta-latam` | Bottom-up | **4 / 16 GB** cada una | — |

Cada nodo réplica tiene el mismo tamaño que el primario (debe poder asumir su papel tras un failover). Las consultas de solo lectura toleran consistencia eventual (historial de pedidos, catálogo) se dirigen a réplicas, lo que añade margen al primario.

### 5.5 Oracle en los CPD (E3.3)

| Sistema | Situación actual | Año 3 | Decisión |
|---|---|---|---|
| `tar` | 32 núcleos (2 × 16); AAS pico 9 | ×1,5 (tarjetas) → AAS 13,5 → al 60 %: 22,5 núcleos | **Servidores actuales suficientes** (primario CPD1 y standby CPD2 de 32 núcleos); standby de Barcelona **nueva**, de 16 núcleos (funcionamiento degradado aceptado en desastre regional, RTO 4 h; impacto en licencias, S74D4) |
| `erp` | 24 núcleos; AAS pico 8 (cierre mensual) | ×1,3 → AAS 10,4 → 17,3 núcleos | Servidores actuales suficientes |
| `dwh` | 32 núcleos; carga nocturna hasta las 05:30 (límite 06:00) | 26 TB, +86 % de volumen | Ampliar almacenamiento; optimizar cargas incrementales (CDC, S66D3) para recuperar margen; CPU revisable tras S77D1 |

### 5.6 E/S (E3.4)

| Base de datos | Estimación de pico | Aprovisionamiento |
|---|---|---|
| `inventario-eu` | 6 300 actualizaciones/s: commits agrupados en el WAL + checkpoints + vacuum → ~8 000–10 000 IOPS de escritura | Volumen SSD de **16 000 IOPS y 500 MB/s** |
| `pedidos-eu` | ~3 000–5 000 IOPS (mayoría de lecturas en caché) | 12 000 IOPS, 500 MB/s |
| Resto (nube) | < 3 000 IOPS | Volumen SSD de propósito general con margen (6 000 IOPS) |
| WAL | Volumen separado o del mismo tipo, latencia de fsync < 2 ms | Medir en S77D1 |

### 5.7 Conexiones y red (E3.5)

| Elemento | Estimación |
|---|---|
| Sesiones de aplicación (pedidos-eu) | ~60 instancias de servicio × 20 conexiones = 1 200 conexiones lógicas → pooler en modo transacción → **~150 conexiones** reales al servidor (`max_connections` 300, reservadas para administración) |
| WAL en pico (todas las bases de datos UE) | ~8 MB/s (inventario ~3,8 MB/s) |
| Replicación síncrona entre zonas | 8 MB/s ≈ 64 Mbit/s (incluida en la red de la región) |
| DR UE-1 → UE-2 | 64 Mbit/s × 1,5 de margen ≈ **100 Mbit/s** sostenidos (S68D1) |
| DR MX-1 → UE-2 | ~3 MB/s ≈ 24 Mbit/s × 1,5 ≈ **40 Mbit/s** |
| CDC nube → DW (CPD) | ~30 GB/día de eventos; picos < 50 Mbit/s → cabe holgadamente en los enlaces de 2 × 10 Gbps |
| Restauración del DW desde Barcelona | Limitada por el enlace (10 Gbps teóricos ≈ 1,2 GB/s) y por la E/S de destino |

### 5.8 Backups y tiempos de restauración (E3.6)

| Sistema | Política | Repositorio estimado | Restauración completa | RTO que depende de ella |
|---|---|---|---|---|
| Bases de datos UE (≈ 690 GB) | Completo semanal + diferencial diario + WAL continuo; retención 35 días; copia inmutable en otra región | ~3 TB por región de repositorio (comprimido) | ~1 h (paralela, 500 MB/s) | Error lógico (PITR); región ya cubierta por standby |
| `tar` (1,9 TB) | RMAN incremental (nivel 0 semanal, nivel 1 diario), archivados continuos; copia inmutable en Barcelona | ~5 TB | ~2 h | Error lógico |
| `erp` (3 TB) | Igual que `tar` | ~7,5 TB | ~3 h + aplicación de archivados | **Región: 8 h** → cumple con margen |
| `dwh` (26 TB) | Nivel 0 mensual + nivel 1 diario; retención 35 días; copia inmutable en Barcelona | ~65 TB | 26 TB a ~400 MB/s (8 canales) ≈ **18 h** | **CPD/región: 24 h** → cumple con poco margen: verificar en S77 |

Conclusión del análisis de restauración: el RTO del DW depende críticamente del rendimiento real de restauración; si las pruebas no alcanzan ~400 MB/s, la alternativa es una standby de Data Guard del DW en CPD2 (coste de licencias, S74D4).

### 5.9 Tabla resumen de recursos (E3.7)

| Ubicación | Base de datos | Nodos × (vCPU / RAM) | Almacenamiento por nodo (año 1 aprovisionado) |
|---|---|---|---|
| UE-1 | pedidos-eu | 3 × (48 / 192 GB) | 400 GB, 12 000 IOPS |
| UE-1 | inventario-eu | 3 × (32 / 128 GB) | 300 GB, 16 000 IOPS |
| UE-1 | clientes-eu | 3 × (16 / 64 GB) | 100 GB |
| UE-1 | catalogo (primario + 2 réplicas) | 3 × (16 / 64 GB) | 50 GB |
| UE-1 | fidelizacion-eu | 3 × (8 / 32 GB) | 150 GB |
| UE-1 | tpv-ingesta-eu | 3 × (8 / 32 GB) | 150 GB |
| MX-1 | pedidos-latam | 3 × (16 / 64 GB) | 200 GB |
| MX-1 | inventario-latam | 3 × (16 / 64 GB) | 150 GB |
| MX-1 | clientes-latam | 3 × (8 / 32 GB) | 50 GB |
| MX-1 | catalogo (réplicas de lectura) | 2 × (16 / 64 GB) | 50 GB |
| MX-1 | fidelizacion-latam, tpv-ingesta-latam | 3 × (4 / 16 GB) cada una | 80 GB |
| UE-2 (DR) | standby de cada base de datos UE y LATAM | 1 nodo por base de datos, mismo tamaño que el primario (se añaden réplicas tras un failover regional) | Igual que el primario |
| Todas | DCS de consenso | 3 nodos pequeños por región (2 vCPU / 4 GB, discos de baja latencia) | 20 GB |
| CPD1/CPD2 | tar, erp, dwh | Servidores actuales (32, 24, 32 núcleos) + standby de tar en Barcelona (16 núcleos, nuevo) | Según 5.3 |

Total aproximado en la nube: **~740 vCPU** (UE-1 ~384, MX-1 ~176, UE-2 ~176) más poolers y DCS. Alternativa de optimización (a decidir en S74D4 con el coste): **consolidar** clientes, fidelización e ingesta TPV de cada región en un único clúster con varias bases de datos (−30 % de nodos pequeños), a cambio de un mayor radio de impacto y ventanas de mantenimiento compartidas (S71D3).

### 5.10 Plan de validación (E3.8)

| Supuesto o cifra | Validación |
|---|---|
| CPU de pedidos-eu (SD-06, SD-07) | Prueba de carga del pico de diseño + 20 % en preproducción (S77D1) |
| IOPS de inventario-eu | Prueba de carga con 6 300 actualizaciones/s sostenidas 2 h (S77D1) |
| Comportamiento tras fallo de un nodo en pico | Prueba de fallos bajo carga (S77D2) |
| Rendimiento de restauración del DW (≥ 400 MB/s) | Prueba de restauración completa (S76D4/S77D2) |
| Retraso del DR UE-1 → UE-2 en pico (< 10 s) | Medición durante la prueba de carga (S77D1) |
| Crecimiento real frente a previsto | Revisión trimestral del plan de capacidad (S77D4, S71D3) |

---

## 6. Criterios de calidad de la fase

| Criterio | Comprobación |
|---|---|
| Basado en datos | Cifras derivadas de métricas actuales o prototipos, con fuente |
| Pico de diseño | Dimensionado para el pico del año 3, no para la media |
| Diseño para fallo | Las réplicas y el DR tienen capacidad para asumir la carga |
| Supuestos explícitos | Registro de supuestos con incertidumbre |
| Coherencia | Cifras consistentes con S74D1 (volúmenes) y S74D2 (topología) |
| RTO verificado | Tiempos de restauración comparados con los RTO que dependen de ellos |
| Validación prevista | Cada cifra crítica tiene una prueba asignada en S77 |
| Opciones de optimización | Alternativas de consolidación o ajuste identificadas para el análisis de coste |

---

## 7. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Dimensionar con la media o con el pico actual | Saturación en el pico futuro |
| Ignorar el margen para fallos | Failover que provoca saturación |
| Utilización objetivo cercana al 100 % | Latencias disparadas en picos (S39D1) |
| Olvidar índices, holgura, WAL/redo, temporales y backups | Almacenamiento insuficiente |
| No comprobar el tiempo de restauración | RTO incumplibles descubiertos en una crisis |
| Precisión falsa (cifras exactas sin incertidumbre) | Decisiones rígidas difíciles de corregir |
| No planificar la validación | Errores de dimensionamiento descubiertos en producción |
| Ignorar cuotas y límites del proveedor cloud | Imposibilidad de desplegar o de hacer failover (S71D3) |

---

## 8. Conexión con las siguientes fases

| Fase | Qué toma de esta |
|---|---|
| S74D4 Selección de motores | Recursos para el TCO y las licencias (núcleos Oracle, instancias en la nube) |
| S74D5 Diseño de seguridad | Repositorios de backup, enlaces y su protección |
| S75 Implementación | Tamaños, parámetros de memoria, almacenamiento, pooling |
| S76 HA, backups y recuperación | Repositorios, tiempos de restauración |
| S77 Pruebas de carga y capacidad | Plan de validación de las estimaciones |

---

## 9. Referencias del curso y documentación

- Planificación de capacidad (teoría de colas, leyes operacionales, proyecciones): S39D1
- CPU, RAM, E/S y cuellos de botella: S39D2–S39D5 · Gestión de la capacidad: S71D3
- Latencia y ancho de banda: S68D1, S68D3 · Costes: S71D4
- [PostgreSQL — Resource Consumption](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [Oracle Database Performance Tuning Guide 19c — Memory Configuration](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
