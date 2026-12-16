# Semana 77 · Día 1 — Proyecto final: Pruebas de carga

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Fase del proyecto:** semana de verificación (**Pruebas de carga** → Pruebas de fallos → Auditoría → Capacidad → Documentación → hito Simulacro empresarial)
> **Tipo de documento:** guía de proyecto aplicada al caso **Grupo Veltara** (empresa ficticia, S74D1). Ejecuta la estrategia de pruebas del diseño técnico (S74D6 §5.5) y valida el dimensionamiento (S74D3 §5.10) con la plataforma integrada (S76D6).

---

## 1. Objetivo de la fase

Demostrar con mediciones que la plataforma **soporta la carga del pico de diseño con margen** y cumple los objetivos de rendimiento, y descubrir **dónde y cómo se satura** antes de que lo descubra un Black Friday:

- **carga nominal**: pico de diseño del año 3 + 20 % (S74D6), con los SLO cumplidos;
- **resistencia**: carga sostenida durante horas sin degradación (bloat, crecimiento de WAL, fugas);
- **estrés**: aumento progresivo hasta la saturación para conocer el límite y el comportamiento;
- **picos**: ráfagas bruscas (apertura de una campaña);
- **efectos secundarios**: retraso del DR, CDC, backups durante la carga.

Los sistemas de pedidos, clientes e inventario aún no están en producción (oleadas 3–4): se prueban en **preproducción con tamaños de producción y datos sintéticos del volumen del año 3**, antes de su migración y antes del primer Black Friday en la nueva plataforma (S74D6 §5.4).

---

## 2. Entregables de la fase

| ID | Entregable | Contenido |
|---|---|---|
| E1.1 | **Plan de pruebas de carga** | Objetivos, escenarios, modelo de carga, entorno, datos, criterios de aceptación |
| E1.2 | **Entorno y datos de prueba** | Clústeres con tamaños de producción, datos sintéticos del año 3, generadores de carga |
| E1.3 | **Scripts de carga** | A nivel de aplicación (API) y de base de datos (transacciones críticas) |
| E1.4 | **Resultados por escenario** | Rendimiento, latencias por percentil, recursos, esperas, efectos secundarios |
| E1.5 | **Análisis de cuellos de botella** | Dónde se satura y por qué (S39, S70D3) |
| E1.6 | **Acciones y repeticiones** | Ajustes aplicados y nueva medición |
| E1.7 | **Conclusión de aceptación** | Cumplimiento de criterios; datos para la capacidad (S77D4) |

---

## 3. Método paso a paso

### Paso 1 — Definir el modelo de carga

- A partir de S74D3 §5.2: mezcla de operaciones (navegación, búsqueda, carrito, alta de pedido, reservas, consultas de saldo, tickets) con sus proporciones y ritmos en la hora pico.
- **Pico de diseño + 20 %**: por ejemplo, 26 400 pedidos/hora en total (18 480 en UE, 7 920 en LATAM) y 7 560 actualizaciones de inventario/s en UE.

### Paso 2 — Preparar entorno y datos

| Elemento | Requisito |
|---|---|
| Entorno | Mismos tamaños, topología (3 zonas, quórum, DR) y configuración que producción |
| Datos | Volumen del año 3 (S74D3 §5.3), distribuciones realistas (productos estrella, clientes muy activos), sin datos personales reales (S72D4) |
| Caché | Condiciones de producción (caliente tras un periodo de calentamiento) |
| Generadores | Suficientes para no ser el cuello de botella; en la misma región que las aplicaciones |
| Observación | Monitorización de producción (S76D5) + muestreo de esperas, `pg_stat_statements`, AWR donde proceda |

### Paso 3 — Escribir los scripts

- **Nivel de aplicación** (por ejemplo, k6, JMeter, Gatling): recorridos de usuario completos contra las API; miden lo que percibe el usuario.
- **Nivel de base de datos** (pgbench con scripts propios; HammerDB/Swingbench para Oracle): transacciones críticas aisladas; útiles para aislar la base de datos y para el estrés.

### Paso 4 — Ejecutar los escenarios

| Escenario | Perfil | Duración |
|---|---|---|
| Línea base | 50 % del pico | 30 min |
| Nominal | Rampa hasta el 120 % del pico de diseño | 1 h sostenida |
| Resistencia (*soak*) | 100 % del pico | 8 h |
| Pico (*spike*) | De 30 % a 150 % en 1 min | 15 min |
| Estrés | Incrementos del 20 % cada 10 min hasta la saturación | Hasta degradación |
| Combinado | 120 % + backup completo + switchover planificado | 1 h |

### Paso 5 — Analizar

- Comparar con los criterios; identificar el primer recurso que se satura (CPU, E/S, bloqueos, conexiones, WAL, red) con el método USE y el tiempo de base de datos (S70D3).
- Un cambio a la vez; repetir el escenario tras cada ajuste.

### Paso 6 — Concluir

Aceptación o acciones con fecha; datos medidos para recalibrar el dimensionamiento (S77D4).

---

## 4. Plantillas

### 4.1 Ficha de resultado de un escenario

```text
Escenario:         [nominal 120 %] — fecha — versión de la plataforma
Carga aplicada:    [operaciones/s por tipo] (objetivo [..])
Latencias:         [p50 / p95 / p99 por operación] (objetivos [..])
Errores:           [%] por tipo
Recursos (primario): CPU [%] · E/S [IOPS, latencia] · memoria · conexiones · WAL [MB/s]
Esperas principales: [eventos]
Efectos secundarios: retraso de réplicas [s] · DR [s] · CDC [min] · backups
Conclusión:        Cumple / No cumple — cuello de botella [..]
Acciones:          [..]
```

---

## 5. Criterios de aceptación de Grupo Veltara (de S74D1, S74D3, S74D6)

| Métrica | Criterio a 120 % del pico de diseño |
|---|---|
| Alta de pedido (API) | p99 < 300 ms; errores < 0,1 % |
| Alta de pedido (base de datos) | p99 < 25 ms |
| Reserva de inventario (BD) | p99 < 10 ms |
| Búsqueda del catálogo (BD) | p95 < 40 ms |
| Consulta de saldo de puntos (BD) | p99 < 5 ms |
| CPU del primario | ≤ 60 % en el pico de diseño (100 %); ≤ 75 % al 120 % |
| Retraso del DR (UE-1 → UE-2) | < 10 s |
| Retraso del CDC al DW | ≤ 15 min |
| Resistencia (8 h) | Sin degradación de latencia > 10 % entre la primera y la última hora; bloat estable |

---

## 6. Ejemplo resuelto

### 6.1 Script de pgbench para la reserva de inventario

```text
-- reserva.sql  (pgbench -f reserva.sql): distribución sesgada hacia productos populares
\set sku_rank random_zipfian(1, 85000, 1.1)
\set ubicacion random(1, 300)
\set cantidad random(1, 3)
BEGIN;
UPDATE inventario.existencias
   SET disponible = disponible - :cantidad, reservado = reservado + :cantidad, actualizado = now()
 WHERE sku = 'SKU' || lpad(:sku_rank::text, 6, '0') AND ubicacion = :ubicacion AND disponible >= :cantidad;
INSERT INTO inventario.movimientos (momento, sku, ubicacion, cantidad, tipo)
VALUES (now(), 'SKU' || lpad(:sku_rank::text, 6, '0'), :ubicacion, -:cantidad, 'RESERVA');
END;
```

```bash
# 7 560 transacciones/s objetivo (UE, 120 %): limitación de ritmo y latencia por percentil
pgbench -h pgbouncer-inventario-eu.preprod -p 6432 -U app_carga -d inventario \
  -f reserva.sql -c 200 -j 16 -T 3600 -R 7560 -P 30 --latency-limit=10 -r --log --sampling-rate=0.01
```

**Qué representa:** la transacción más caliente de la plataforma con una distribución Zipf (unos pocos productos concentran la mayoría de las reservas, como ocurre en una campaña), a ritmo fijo (`-R`) para medir latencias realistas en lugar de saturar sin control, a través del pooler como lo harán las aplicaciones; `--latency-limit` cuenta las transacciones que superan 10 ms. Los SKU y ubicaciones corresponden a los datos sintéticos de la prueba.

### 6.2 Escenario de aplicación (k6, extracto)

```javascript
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  scenarios: {
    pedidos_eu: { executor: 'ramping-arrival-rate', startRate: 1, timeUnit: '1s', preAllocatedVUs: 500, maxVUs: 3000,
                  stages: [ { target: 3, duration: '10m' }, { target: 5.1, duration: '10m' }, { target: 5.1, duration: '60m' } ] },
  },
  thresholds: {
    'http_req_duration{tipo:alta_pedido}': ['p(99)<300'],
    'http_req_failed{tipo:alta_pedido}':   ['rate<0.001'],
  },
};

export default function () {
  const r = http.post('https://api-pedidos.preprod.veltara.internal/v1/pedidos', JSON.stringify(nuevoPedido()),
                      { headers: { 'Content-Type': 'application/json' }, tags: { tipo: 'alta_pedido' } });
  check(r, { 'creado': (res) => res.status === 201 });
}
```

**Qué representa:** la prueba de lo que percibe el usuario: llegada de pedidos a ritmo controlado hasta 5,1 pedidos/s en UE (18 480 pedidos/h, 120 % del pico de diseño), con umbrales que convierten los criterios de aceptación en un resultado automático de aprobado/suspendido. `nuevoPedido()` genera pedidos sintéticos (función auxiliar no mostrada); el escenario completo incluye navegación, búsqueda y carrito en sus proporciones.

### 6.3 Resultados (E1.4, extracto)

| Escenario | Métrica | Resultado | Criterio | Estado |
|---|---|---|---|---|
| Nominal 120 % | Alta de pedido API p99 | 214 ms | < 300 ms | ✔ |
| Nominal 120 % | Alta de pedido BD p99 | 13,8 ms | < 25 ms | ✔ |
| Nominal 120 % | Reserva BD p99 | 4,6 ms (0,3 % > 10 ms) | < 10 ms | ✔ |
| Nominal 120 % | Búsqueda BD p95 | 19 ms | < 40 ms | ✔ |
| Nominal 120 % | CPU `pedidos-eu` (48 vCPU) | 52 % | ≤ 75 % | ✔ |
| Nominal 120 % | CPU `inventario-eu` (32 vCPU) | 71 % | ≤ 75 % | ✔ (margen escaso) |
| Nominal 120 % | IOPS `inventario-eu` | 14 200 (de 20 000) | — | ✔ |
| Nominal 120 % | Retraso DR UE-2 | 3–6 s | < 10 s | ✔ |
| Resistencia 8 h | Variación p99 reserva | +4 % | < 10 % | ✔ |
| Pico 150 % en 1 min | Errores API | 0,6 % durante 40 s (cola del pooler) | < 0,1 % | ✘ → acción A-02 |
| Estrés | Saturación de `inventario-eu` | 165 % del pico (CPU 95 %, esperas en `LWLock:WALWrite`) | Conocer el límite | Informativo |
| Estrés | Saturación de `pedidos-eu` | 210 % del pico | Conocer el límite | Informativo |
| Combinado | Backup completo + switchover | p99 alta de pedido 260 ms durante el backup; switchover 7 s sin errores | — | ✔ |

### 6.4 Análisis de cuellos de botella y acciones (E1.5, E1.6)

| ID | Hallazgo | Causa | Acción | Resultado tras repetir |
|---|---|---|---|---|
| A-01 | `inventario-eu` es el primer sistema en saturarse (165 % del pico); CPU 71 % al 120 % | Contención en productos estrella (filas calientes) y escritura de WAL en commits muy frecuentes | Agrupar las reservas de un mismo pedido en una sola transacción (menos commits); `wal_buffers` y `commit_delay` probados (sin mejora significativa: descartado) | CPU 63 % al 120 %; saturación al 185 % |
| A-02 | Errores en la ráfaga del 150 % | `default_pool_size` de PgBouncer agotado: los clientes esperaron más que el tiempo de espera de la aplicación | Aumentar `default_pool_size` de 40 a 60 y `max_db_connections` de 120 a 160 (el servidor tenía margen); tiempo de espera de la aplicación de 2 a 5 s con reintento | 0,02 % de errores en la ráfaga ✔ |
| A-03 | p99 de alta de pedido +20 % durante el backup completo | Backup tomado de una réplica del quórum: su E/S aumenta la latencia de confirmación síncrona | Backups desde la réplica que **no** está en ese momento en el quórum (con `ANY 1` basta una réplica rápida); prueba repetida | +6 % durante el backup ✔ |

### 6.5 Conclusión (E1.7)

```text
 PRUEBAS DE CARGA — CONCLUSIÓN
 Criterios de aceptación: CUMPLIDOS tras las acciones A-01 a A-03 (repeticiones documentadas)
 Límite medido: inventario-eu se satura al 185 % del pico de diseño; pedidos-eu al 210 %
 Datos para la capacidad (S77D4): CPU por pedido y por reserva medidos; IOPS reales; WAL en pico 6,9 MB/s (UE)
 Riesgo residual: productos "estrella" en campañas excepcionales (> 185 %) → plan de contingencia: limitar reservas por
 producto en la aplicación y escalar verticalmente inventario-eu antes de campañas extraordinarias
```

---

## 7. Criterios de calidad de la fase

| Criterio | Comprobación |
|---|---|
| Modelo de carga realista | Mezcla y distribuciones basadas en S74D3 y en datos reales (Zipf en productos) |
| Entorno representativo | Tamaños, topología, datos y caché como en producción |
| Criterios previos | Aceptación definida antes de ejecutar |
| Escenarios completos | Nominal, resistencia, pico, estrés y combinado |
| Análisis de causa | Cuellos de botella identificados con datos |
| Repetición tras ajustes | Cada acción medida de nuevo |
| Datos para capacidad | Mediciones entregadas a S77D4 |

---

## 8. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Datos pequeños o uniformes | Caché irreal y sin filas calientes: resultados optimistas |
| Saturar sin controlar el ritmo | Latencias sin significado; no se mide el comportamiento al ritmo objetivo |
| Generadores de carga como cuello de botella | Conclusiones falsas |
| Probar sin el pooler o sin réplicas síncronas | Condiciones distintas a producción |
| Medir solo medias | Ocultar la latencia de cola (S68D3) |
| Ignorar backups, DR y CDC durante la carga | Sorpresas en producción |
| Repetir sin cambiar una sola variable | No se sabe qué funcionó |

---

## 9. Conexión con el resto del proyecto

| Fase | Relación |
|---|---|
| S77D2 Pruebas de fallos | Fallos provocados bajo esta carga |
| S77D4 Capacidad | Recalibración de los supuestos con estas mediciones |
| S77D6 Simulacro empresarial | Carga de campaña como base del simulacro |
| Oleadas 3–4 | Configuración ajustada (A-01 a A-03) antes de la migración |

---

## 10. Referencias

- Capacidad y cuellos de botella: S39 · Latencia y percentiles: S68D3 · Diagnóstico: S70D3 · Rendimiento: S75D4
- [PostgreSQL — pgbench](https://www.postgresql.org/docs/current/pgbench.html)
- [Grafana k6 — documentación](https://grafana.com/docs/k6/latest/)
- [HammerDB — documentación](https://www.hammerdb.com/docs/)
- [PgBouncer — Configuration](https://www.pgbouncer.org/config.html)
