# Semana 77 · Día 4 — Proyecto final: Capacidad

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Fase del proyecto:** semana de verificación (Pruebas de carga → Pruebas de fallos → Auditoría → **Capacidad** → Documentación → hito Simulacro empresarial)
> **Tipo de documento:** guía de proyecto aplicada al caso **Grupo Veltara** (empresa ficticia, S74D1). Cierra el ciclo del dimensionamiento: compara las estimaciones de diseño (S74D3) con lo **medido** en las pruebas de carga (S77D1) y en las primeras semanas de producción de la oleada 2, y actualiza el **plan de capacidad** y el **coste** (S71D3, S71D4).

---

## 1. Objetivo de la fase

- **Validar o corregir** cada supuesto del dimensionamiento (SD-01 a SD-10 de S74D3) con datos reales.
- **Ajustar los recursos** (aumentar donde falta margen, reducir o consolidar donde sobra) con criterios de pico, fallo y coste.
- **Preparar los eventos críticos** del horizonte (oleadas 3–4, primer Black Friday en la nueva plataforma).
- **Actualizar el plan de capacidad** con fechas de agotamiento, disparadores, cuotas e indicadores.
- **Actualizar el coste** previsto con el consumo real y decidir los compromisos de uso.

---

## 2. Entregables de la fase

| ID | Entregable | Contenido |
|---|---|---|
| E4.1 | **Recalibración de supuestos** | Estimado frente a medido por supuesto; nuevo valor y su fuente |
| E4.2 | **Decisiones de dimensionamiento** | Por base de datos: mantener, ampliar, reducir, consolidar, con justificación |
| E4.3 | **Preparación de eventos críticos** | Plan de capacidad para Black Friday y para las oleadas 3–4 |
| E4.4 | **Plan de capacidad actualizado** | Días hasta agotamiento, disparadores, cuotas, riesgos |
| E4.5 | **Coste actualizado** | Consumo real frente a estimado; compromisos de uso; acciones FinOps |
| E4.6 | **Indicadores de capacidad** | KRI y paneles en la monitorización (S76D5) |

---

## 3. Método paso a paso

### Paso 1 — Reunir las mediciones

- Pruebas de carga (S77D1): CPU, E/S, memoria, WAL y latencias por base de datos a 100 %, 120 % y en saturación.
- Producción de la oleada 2: crecimiento real de datos, carga diaria y semanal, picos observados.
- Facturación de la nube y uso de los recursos (S71D4).

### Paso 2 — Comparar con los supuestos

Para cada supuesto: valor estimado, valor medido, desviación, causa probable y nuevo valor; si la desviación supera el umbral acordado (±20 %, S74D6 §5.5), replanificar.

### Paso 3 — Decidir los ajustes

| Situación | Decisión típica |
|---|---|
| Utilización en el pico de diseño > objetivo (60 %) | Ampliar, optimizar o separar carga |
| Utilización muy baja en el pico | Reducir tamaño (respetando memoria y margen para fallos) o consolidar |
| Límite de saturación cercano a picos excepcionales | Plan de escalado temporal antes del evento |
| Crecimiento de datos superior al previsto | Adelantar disparadores, revisar retención/archivado |

### Paso 4 — Preparar los eventos críticos

Calendario de eventos, capacidad necesaria con margen, acciones previas (escalado, congelación de cambios, pruebas) y cuotas del proveedor (S71D3).

### Paso 5 — Actualizar plan, coste e indicadores

Plan de capacidad trimestral (S71D3 §6.4), previsión de coste con el consumo real y compromisos de uso para la base estable (S71D4), indicadores en la monitorización.

---

## 4. Plantillas

### 4.1 Recalibración de un supuesto

| Supuesto | Estimado (S74D3) | Medido | Desviación | Causa | Nuevo valor | Acción |
|---|---|---|---|---|---|---|

### 4.2 Decisión de dimensionamiento

```text
Base de datos:      [nombre]
Medido en pico:     CPU [%] (de [vCPU]) · memoria (working set) [GB] · IOPS [n] · saturación a [%] del pico
Objetivo:           ≤ 60 % de CPU en el pico de diseño; margen para fallo de nodo/zona
Decisión:           mantener / ampliar a [..] / reducir a [..] / consolidar con [..]
Justificación:      [..]
Impacto en coste:   [€/mes]
Riesgo:             [..]
```

---

## 5. Ejemplo resuelto

### 5.1 Recalibración de supuestos (E4.1)

| Supuesto | Estimado | Medido | Desviación | Conclusión |
|---|---|---|---|---|
| SD-01 pico de diseño (22 000 pedidos/h) | — | Sin cambio en la previsión de negocio | — | Se mantiene |
| SD-02 reparto UE/LATAM 70/30 | 70/30 | 68/32 (ventas online del último trimestre) | +2 puntos LATAM | Dentro del margen; vigilar |
| SD-06 incertidumbre por cambio de motor (×1,3) | ×1,3 | CPU de `pedidos-eu` en el pico: 20,8 vCPU ocupadas (estimación sin margen de utilización: 20 vCPU) | +4 % | El factor era necesario: el consumo real equivale al estimado con el factor |
| SD-07 1 núcleo actual ≈ 2 vCPU | 2 | Coherente con las pruebas (no aislable por separado) | — | Se mantiene |
| CPU de `inventario-eu` | 15,6 vCPU ocupadas en el pico | 16,8 vCPU (tras la acción A-01 de S77D1) | +8 % | Dentro del objetivo (52 % de 32 vCPU) |
| IOPS de `inventario-eu` | 8 000–10 000 | 11 800 en el pico (14 200 al 120 %) | +18 % | Justifica la desviación DV-03 (20 000 IOPS) |
| WAL en pico (UE) | ~8 MB/s | 6,9 MB/s | −14 % | DR con margen (100 Mbit/s aprovisionados) |
| Crecimiento de `catalogo` | 13 GB año 3 | 11 GB tras la carga; +0,2 GB/mes | Menor | Se mantiene el aprovisionamiento |
| Crecimiento de `tpv-ingesta-eu` | 93 GB (30 días) | 71 GB (30 días, tiendas en producción al 100 %) | −24 % | Fuera del umbral: recalcular con el tamaño medio real de ticket (1,6 KB) |
| SD-04 demanda no atendida (+20 %) | +20 % | No medible directamente | — | Se conserva como margen |

### 5.2 Decisiones de dimensionamiento (E4.2)

| Base de datos | Medido en el pico de diseño | Decisión | Justificación |
|---|---|---|---|
| `pedidos-eu` (48 vCPU) | CPU 43 %; saturación al 210 % | **Mantener 48 vCPU** | Con 32 vCPU la utilización en el pico sería ~65 % (> 60 %) y el margen ante campañas excepcionales se reduciría |
| `inventario-eu` (32 vCPU) | CPU 52 %; saturación al 185 % | **Mantener** + plan de escalado temporal a 48 vCPU antes de Black Friday | Sistema más cercano a su límite (S77D1 A-01) |
| `clientes-eu` (16 vCPU) | CPU 31 % | Mantener | Memoria (base de datos completa en caché) más determinante que la CPU |
| `catalogo` (16 vCPU por nodo) | CPU de réplicas 24 % en el pico de búsquedas | **Reducir las réplicas de MX-1 a 8 vCPU / 64 GB** (misma memoria) | Base de datos pequeña y en memoria; CPU sobrante; las réplicas de UE-1 se mantienen (candidatas a líder). Ante la pérdida de UE-1 se promueve el standby cluster de UE-2 (mismo tamaño que el primario), no las réplicas de MX-1: se actualiza la matriz de resiliencia de S74D2 |
| `fidelizacion-eu` (8 vCPU) | CPU 18 % | Mantener | Latencia de saldo y crecimiento del programa |
| `tpv-ingesta-eu` (8 vCPU) | CPU 22 % en el pico de 140 tickets/s | **Reducir a 4 vCPU / 16 GB** | Utilización prevista ~44 % en el pico, dentro del objetivo |
| `fidelizacion-latam` + `tpv-ingesta-latam` (4 vCPU cada una) | CPU 9 % y 12 % | **Consolidar en un clúster `pg-servicios-latam`** (2 bases de datos, 3 nodos de 8 vCPU / 32 GB) | Menos nodos y operación; mismo propietario operativo; radio de impacto aceptado por los propietarios (S71D3 §4.4) |
| Standby clusters (UE-2) | — | Mantener tamaños iguales a los primarios | Requisito de capacidad tras una promoción regional |

### 5.3 Preparación del primer Black Friday en la nueva plataforma (E4.3)

```text
 Evento: Black Friday del año 2 (primer evento con pedidos, clientes e inventario migrados en las oleadas 3–4)
 Capacidad necesaria: pico de diseño (22 000 pedidos/h) con el objetivo ≤ 60 % de CPU; límite medido: inventario-eu al 185 %
 Acciones:
   T-6 semanas  Repetir la prueba de carga nominal con la plataforma completa tras las oleadas 3–4 (S77D1)
   T-4 semanas  Escalado temporal de inventario-eu a 48 vCPU / 192 GB (switchover nodo a nodo; ventana de cambio) → saturación prevista > 260 %
   T-4 semanas  Verificar cuotas de vCPU en UE-1 y UE-2 (incluida la promoción completa del DR: ~176 vCPU) → aumento solicitado y concedido
   T-2 semanas  Congelación de cambios no esenciales (S71D1); guardia reforzada; simulacro (S77D6)
   T+2 semanas  Volver inventario-eu a 32 vCPU tras el análisis del evento
 Contingencia: limitación de reservas por producto en la aplicación si se superara el 185 % antes del escalado
```

**Qué representa:** la gestión de la capacidad como gestión de plazos y eventos (S71D3): el sistema más cercano a su límite se escala temporalmente con antelación, se verifican las cuotas (incluidas las necesarias para el DR) y se combina con la congelación de cambios y el simulacro.

### 5.4 Plan de capacidad actualizado (E4.4, extracto)

| Recurso | Uso actual | Tendencia | Agotamiento previsto | Disparador | Estado |
|---|---|---|---|---|---|
| Almacenamiento `tpv-ingesta-eu` | 71 GB de 150 GB | Estable (retención 30 días) | No aplica | — | Verde |
| Almacenamiento `catalogo` | 11 GB de 50 GB | +0,2 GB/mes | > 10 años | — | Verde |
| Repositorio de backups UE-1 | 1,1 TB | +60 GB/semana hasta las oleadas 3–4 | Revisión tras la oleada 4 | 70 % | Verde |
| FRA del DWH | 74 % | +2 %/mes | 6 meses | 85 % | Ámbar → ampliación planificada |
| Cuota de vCPU en UE-2 | 210 de 400 (tras el aumento) | Promoción completa: +176 | Suficiente | 80 % | Verde |
| CPU `inventario-eu` en pico | 52 % | Crece con los pedidos (+15 %/año) | Año 3: ~60 % | 60 % en pico | Ámbar (vigilancia) |
| Edad de XID (todas) | < 200 millones | Vacuum al día | — | 1 000 millones | Verde |
| Licencias Oracle | Núcleos según S74D4 | Sin cambios | — | Cualquier ampliación de servidores | Verde |

### 5.5 Coste actualizado (E4.5, ilustrativo)

| Partida (mensual, nube, oleada 2) | Estimado | Real | Desviación | Acción |
|---|---|---|---|---|
| Cómputo de bases de datos | 100 % | 91 % | −9 % | Reducción adicional por las decisiones de §5.2 (−6 %) |
| Almacenamiento y IOPS | 100 % | 104 % | +4 % | IOPS de inventario (DV-03) |
| Backups (repositorios) | 100 % | 97 % | −3 % | — |
| Transferencia de datos | 100 % | **135 %** | +35 % | Replicación entre regiones y CDC hacia el CPD mayores de lo previsto → compresión del WAL ya activa; filtrar columnas no necesarias en el CDC; revisar el envío de réplicas de lectura del catálogo |
| **Total** | 100 % | 98 % | −2 % | — |

Compromisos de uso: reserva de un año para la **base estable** (primarios y réplicas de producción de la oleada 2 y, tras su estabilización, de las oleadas 3–4); los standby clusters y el escalado temporal de Black Friday permanecen bajo demanda (S71D4 §3.4).

### 5.6 Indicadores de capacidad (E4.6)

| KRI | Umbral | Panel / alerta |
|---|---|---|
| CPU en el pico semanal por primario | > 60 % | Panel de capacidad; revisión semanal |
| Días hasta agotamiento (almacenamiento, FRA, repositorios) | < 30 días | `AlmacenamientoDiasRestantes` (S76D5) |
| Uso de cuotas del proveedor | > 80 % | Panel de capacidad |
| Saturación medida frente al pico previsto | < 150 % | Informe tras cada prueba de carga |
| Desviación de la previsión | > ±20 % | Revisión trimestral del plan |
| Coste mensual frente a presupuesto | > +10 % | Informe FinOps |

---

## 6. Criterios de calidad de la fase

| Criterio | Comprobación |
|---|---|
| Supuestos validados | Cada supuesto con valor medido y conclusión |
| Decisiones justificadas | Ajustes con pico, fallo, memoria y coste considerados |
| Eventos preparados | Plan para Black Friday con acciones fechadas y cuotas verificadas |
| Plan actualizado | Fechas de agotamiento y disparadores revisados |
| Coste real | Comparación con lo estimado y acciones sobre las desviaciones |
| Indicadores activos | KRI en la monitorización |

---

## 7. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Reducir tamaños solo por la CPU media | Saturación en picos o pérdida de caché |
| Reducir réplicas candidatas a líder por debajo del primario | Failover hacia un nodo incapaz de soportar la carga |
| No revisar las cuotas antes de un evento o del DR | Escalado o promoción imposibles (S71D3) |
| Ignorar la transferencia de datos en el coste | Facturas por encima de lo previsto |
| No actualizar el plan con los datos reales | Decisiones sobre estimaciones obsoletas |
| Consolidar sin acuerdo de los propietarios | Radio de impacto no aceptado |

---

## 8. Conexión con el resto del proyecto

| Fase | Relación |
|---|---|
| S77D5 Documentación | Plan de capacidad y decisiones en la documentación final |
| S77D6 Simulacro empresarial | Escenario de campaña con la capacidad prevista |
| Oleadas 3–4 | Tamaños confirmados para pedidos, clientes e inventario |
| S78 Defensa | Demostración de que el dimensionamiento se validó con mediciones |

---

## 9. Referencias

- Planificación y gestión de la capacidad: S39D1, S71D3 · Costes: S71D4 · Dimensionamiento: S74D3 · Pruebas de carga: S77D1
- [FinOps Foundation — FinOps Framework](https://www.finops.org/framework/)
- [PostgreSQL — Monitoring Disk Usage](https://www.postgresql.org/docs/current/diskusage.html)
