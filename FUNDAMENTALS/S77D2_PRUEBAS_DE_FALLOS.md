# Semana 77 · Día 2 — Proyecto final: Pruebas de fallos

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Fase del proyecto:** semana de verificación (Pruebas de carga → **Pruebas de fallos** → Auditoría → Capacidad → Documentación → hito Simulacro empresarial)
> **Tipo de documento:** guía de proyecto aplicada al caso **Grupo Veltara** (empresa ficticia, S74D1). Verifica formalmente la **matriz de resiliencia** (S74D2 §5.3) provocando fallos **bajo carga** (S77D1), incluidos fallos parciales y combinados que las pruebas funcionales de la semana 76 no cubrieron. Aplica las pruebas de failover (S52D3), DR (S51D5), quórum y consenso (S68D4–D5).

---

## 1. Objetivo de la fase

Comprobar que, ante cada fallo previsto, la plataforma **se comporta como se diseñó**: se recupera sola donde debe (nodo, zona, CPD de TAR), **no hace nada peligroso** donde no debe (particiones de red, pérdida de quórum: nunca dos primarios), permite la recuperación manual donde está prevista (región) y lo hace **dentro del RPO y RTO**; y que la organización **detecta, avisa y actúa** correctamente.

---

## 2. Entregables de la fase

| ID | Entregable | Contenido |
|---|---|---|
| E2.1 | **Catálogo de pruebas de fallos** | Fallo, hipótesis de comportamiento, método de inyección, criterios, riesgos de la prueba |
| E2.2 | **Plan de ejecución** | Entorno, carga, orden, ventanas, vuelta atrás de cada prueba, participantes |
| E2.3 | **Resultados** | Comportamiento observado, RPO/RTO medidos, alertas recibidas, desviaciones |
| E2.4 | **Hallazgos y acciones** | Defectos de diseño, configuración, runbooks o monitorización, con corrección |
| E2.5 | **Matriz de resiliencia verificada** | Matriz de S74D2 con los valores medidos |
| E2.6 | **Evaluación de riesgos pendientes** | RK-05 (RPO del ERP a Barcelona) y otros |

---

## 3. Método paso a paso

### Paso 1 — Formular hipótesis

Cada prueba parte de una hipótesis verificable (enfoque de ingeniería del caos): "Si se apaga el primario de `pedidos-eu` con 18 480 pedidos/h, Patroni promueve una réplica del quórum en < 45 s, sin pérdida de transacciones confirmadas, la API tiene < 0,5 % de errores durante < 60 s y la guardia recibe un aviso informativo".

### Paso 2 — Elegir el método de inyección

| Fallo | Método |
|---|---|
| Caída de proceso / nodo | `kill -9` del postmaster, parada abrupta de la VM (API del proveedor), apagado del servidor (CPD) |
| Pérdida de zona | Detención de todas las VM de una zona o reglas de red que aíslan la zona |
| Partición de red | Reglas de cortafuegos que separan un nodo o una zona del resto (en ambos sentidos o en uno) |
| Degradación | Latencia y pérdida de paquetes (`tc netem`), disco lento (limitación de E/S), CPU saturada |
| Pérdida de componentes auxiliares | Parada de miembros del DCS, poolers, observadores, balanceadores |
| Pérdida de región/CPD | Aislamiento completo de la región o del CPD (enlaces y servicios) |
| Errores humanos | Borrado de datos de prueba (cubierto por S76D4) |

### Paso 3 — Ejecutar con seguridad

- Entorno de **preproducción** con topología completa y carga de S77D1; pruebas seleccionadas también en **producción** en ventanas (switchovers, fallo de una réplica) cuando el riesgo es controlado.
- Cada prueba con **condición de aborto** y **vuelta atrás** (retirar la regla de red, arrancar la VM).
- Equipos de aplicación, DBA, red y guardia observando; escriba con cronología (S70D1).

### Paso 4 — Medir

RPO (transacciones confirmadas perdidas: comparar el contador de confirmaciones del generador con los datos tras el fallo), RTO (desde el fallo hasta el servicio restablecido para el usuario), errores visibles, alertas (cuáles, a quién, cuándo).

### Paso 5 — Corregir y repetir

Cada hallazgo se corrige en su origen (diseño, configuración, runbook, monitorización) y la prueba se repite.

---

## 4. Plantillas

### 4.1 Ficha de prueba de fallo

```text
ID / fallo:         [F-xx] — [descripción]
Hipótesis:          [comportamiento esperado con cifras]
Inyección:          [método exacto]
Carga:              [escenario de S77D1]
Aborto / vuelta atrás: [condición y acción]
Resultado:          detección [s] · acción automática [..] · RTO usuario [s] · RPO [transacciones] · errores [%]
Alertas:            [nombre → destinatario → tiempo]
Hipótesis:          Confirmada / Refutada
Hallazgos:          [..]
```

---

## 5. Catálogo de pruebas de Grupo Veltara (E2.1)

| ID | Fallo | Sistema | Hipótesis (resumen) |
|---|---|---|---|
| F-01 | Caída abrupta del primario | `pedidos-eu` | Failover automático < 45 s, RPO 0, errores API < 0,5 % durante < 60 s |
| F-02 | Pérdida de la zona b de UE-1 | Todos los clústeres de UE-1 | Failovers donde el líder estaba en b; quórum mantenido; servicio < 60 s |
| F-03 | Partición: el primario aislado del resto (incluido el DCS) | `inventario-eu` | El antiguo primario se degrada al expirar el TTL; nueva elección en la mayoría; **nunca dos primarios aceptando escrituras** |
| F-04 | Pérdida de 2 de 3 miembros del DCS | `catalogo` (UE-1) | Sin quórum en el DCS; con `failsafe_mode`, el primario sigue si ve a todos los miembros de Patroni; sin failovers |
| F-05 | Disco lento (latencia × 20) en una réplica del quórum | `pedidos-eu` | `ANY 1` confirma con la otra réplica: latencia de commit sin cambios relevantes |
| F-06 | Pérdida de la región UE-1 | Todos los de UE-1 | Sin failover automático; promoción manual en UE-2 en < 1 h; RPO = retraso (< 10 s) |
| F-07 | Corte eléctrico del servidor de TAR en CPD1 | TAR | FSFO a CPD2 < 2 min, RPO 0, reinstate automático |
| F-08 | Pérdida del observador maestro y, 10 min después, del primario de TAR | TAR | Un observador de respaldo asume; el failover se produce igualmente |
| F-09 | Partición CPD1 ↔ CPD2 con el observador viendo solo CPD2 | TAR | Primario de CPD1 aislado de observador y standby se detiene (`PmyShutdown`); failover a CPD2 |
| F-10 | Corte de los enlaces CPD ↔ nube durante 1 h | CDC al DW, lotes | Eventos acumulados en la plataforma de eventos; recuperación sin pérdida al restablecer |
| F-11 | Saturación de conexiones (fuga en una aplicación) | `fidelizacion-eu` | Límite por usuario en PgBouncer protege al resto; alerta `PgBouncerColaEspera` |
| F-12 | Retraso de la copia de archivados del ERP a Barcelona (RK-05) | ERP | Con `ARCHIVE_LAG_TARGET = 180` el RPO regional queda ≤ 3,5 min |

---

## 6. Ejemplo resuelto

### 6.1 F-03: partición del primario (prevención del split-brain)

```bash
# En el nodo primario de inventario-eu (zona a): aislarlo de las zonas b y c y del DCS, en ambos sentidos
iptables -I INPUT  -s 10.10.2.0/24 -j DROP;  iptables -I OUTPUT -d 10.10.2.0/24 -j DROP
iptables -I INPUT  -s 10.10.3.0/24 -j DROP;  iptables -I OUTPUT -d 10.10.3.0/24 -j DROP
# (el nodo sigue alcanzable desde la subred de poolers de su zona: es el caso peligroso)
# Vuelta atrás: iptables -D ... (mismas reglas) — ejecutar a los 5 minutos o ante condición de aborto
```

```text
 Cronología medida (carga 120 %):
 t+0 s     partición aplicada
 t+10 s    el primario aislado no puede renovar su clave en el DCS (reintentos)
 t+30 s    expira el TTL: Patroni en el nodo aislado DEGRADA PostgreSQL a solo lectura (sin failsafe: no ve a todos los miembros)
 t+31 s    la mayoría (zonas b y c) elige nuevo líder (réplica del quórum) → promoción
 t+35 s    el endpoint (comprobación /primary) apunta al nuevo líder
 t+0..30 s escrituras aceptadas por el antiguo primario: las confirmadas requieren quórum ANY 1 → sin réplica alcanzable, los
           commits ESPERAN (no se confirman) → 0 transacciones confirmadas fuera del nuevo líder
 Resultado: un único primario en todo momento con escrituras confirmadas ✔ · RPO 0 ✔ · errores API 0,9 % durante 38 s
```

**Qué representa:** la prueba más importante de la seguridad de la alta disponibilidad: el quórum de liderazgo (DCS) y el quórum de durabilidad (`ANY 1`) se refuerzan mutuamente: el primario aislado no puede confirmar transacciones (no hay réplica que confirme) y se degrada al perder su clave; la mayoría continúa (S68D4 §4.2). Hallazgo: los clientes conectados al antiguo primario esperaron hasta 30 s en sus commits → se ajustó el tiempo de espera de las transacciones de la aplicación.

### 6.2 F-04: pérdida de quórum del DCS

```text
 Acción: parada de etcd en las zonas b y c (queda 1 de 3 miembros → sin quórum)
 Esperado y observado:
  - El DCS no acepta escrituras; Patroni no puede renovar la clave del líder
  - failsafe_mode: el líder comprueba por la API de Patroni que ve a TODOS los miembros del clúster → mantiene el liderazgo ✔
  - Sin failovers; escrituras de la aplicación sin interrupción ✔
  - Alerta EtcdSinLider (critical) a la guardia en 1 min 10 s ✔
 Variante: pérdida del DCS + caída de una réplica → el líder ya no ve a todos los miembros → se degrada (comportamiento seguro, sin primario)
 → hallazgo documentado: con el DCS caído, cualquier otro fallo detiene las escrituras; el runbook RB-PG-09 prioriza restaurar el DCS
```

**Qué representa:** el comportamiento de `failsafe_mode` (S68D4 §3.3) verificado y su límite documentado: protege frente a la caída del DCS, pero no frente a un segundo fallo simultáneo.

### 6.3 F-09: partición entre CPD1 y CPD2 en TAR

```text
 Acción: corte del enlace CPD1 ↔ CPD2 y de CPD1 ↔ observador (nube); Barcelona alcanzable desde CPD2
 t+0 s     CPD1 (primario) pierde la standby SYNC y el observador
 t+0 s     Con FSFO activo, el primario no puede pasar a modo no sincronizado sin el acuerdo del observador:
           sin observador ni standby objetivo, sus commits quedan en espera (no se confirman autorizaciones sin copia)
 t+30 s    FastStartFailoverThreshold: el observador (que ve CPD2) inicia el failover a tar_cpd2
 t+31 s    tar_cpd1 se apaga (FastStartFailoverPmyShutdown) ✔
 t+44 s    tar_cpd2 primario; servicio tar_rw activo; Barcelona recibe redo de CPD2 ✔
 Restablecido el enlace: tar_cpd1 reincorporado automáticamente (reinstate) en 7 min ✔
 RPO: 0 transacciones confirmadas perdidas (comprobado contra el registro del generador de autorizaciones) ✔
```

**Qué representa:** la configuración de FSFO de S76D2 bajo el fallo más delicado (partición entre los dos sitios síncronos): el primario aislado no sigue aceptando autorizaciones que nadie más tiene, y el observador decide con la información de la mayoría (S68D4).

### 6.4 F-12: RPO regional del ERP (RK-05)

```text
 Situación inicial: ARCHIVE_LAG_TARGET = 300 s; copia a Barcelona cada 5 min → RPO regional medido 4 min 20 s (S76D4)
 Cambio: ARCHIVE_LAG_TARGET = 180 s; copia de archivados a Barcelona cada 2 min
 Prueba: aislamiento de Madrid (CPD1 y CPD2) en el momento más desfavorable del ciclo de copia
 Resultado: RPO 3 min 05 s ✔ (≤ 5 min con margen) · 480 archivados/día más (sin impacto apreciable)
 RK-05: CERRADO
```

**Qué representa:** un riesgo identificado en la integración (S76D6) se resuelve con un cambio medido y una prueba en el peor caso.

### 6.5 Resultados y matriz de resiliencia verificada (E2.3, E2.5)

| ID | Resultado medido | Objetivo | Hipótesis | Hallazgos |
|---|---|---|---|---|
| F-01 | Failover 27 s; RPO 0; errores 0,4 % durante 31 s | RTO 5 min, RPO 0 | ✔ | — |
| F-02 | 3 failovers; servicio en 34 s; quórum con 2 zonas | RTO 15 min | ✔ | Alertas agrupadas por zona ✔ |
| F-03 | Un único primario; RPO 0; 0,9 % errores 38 s | Sin split-brain | ✔ | Tiempo de espera de transacciones de la aplicación ajustado |
| F-04 | Sin failovers con DCS caído | Sin impacto | ✔ | Límite de `failsafe_mode` documentado |
| F-05 | Latencia de commit +0,3 ms | Sin impacto relevante | ✔ | — |
| F-06 | Promoción manual completa en 42 min (incluida la decisión); RPO 4 s | RTO 1 h, RPO ≤ 1 min | ✔ | Paso de redirección de DNS automatizado (−8 min) |
| F-07 | FSFO 46 s; RPO 0; reinstate 6 min | RTO 30 min, RPO 0 | ✔ | — |
| F-08 | Observador de respaldo maestro en 2 min; failover OK | Failover posible | ✔ | — |
| F-09 | Ver §6.3 | RPO 0, un primario | ✔ | — |
| F-10 | 1 h de eventos acumulados; DW al día 24 min después | Sin pérdida | ✔ | Ampliada la retención de la plataforma de eventos a 7 días |
| F-11 | Resto de servicios sin impacto | Aislamiento | ✔ | — |
| F-12 | RPO 3 min 05 s | ≤ 5 min | ✔ | RK-05 cerrado |

---

## 7. Criterios de calidad de la fase

| Criterio | Comprobación |
|---|---|
| Cobertura de la matriz | Todos los escenarios de S74D2 probados (nodo, zona/CPD, región, auxiliares, partición) |
| Bajo carga | Fallos inyectados con la carga de S77D1 |
| Seguridad del sistema | Demostrado que no hay dos primarios con escrituras confirmadas en particiones |
| RPO medido, no supuesto | Comparación con el registro de transacciones confirmadas del generador |
| Organización incluida | Alertas, guardia y runbooks evaluados |
| Hallazgos corregidos | Acciones aplicadas y pruebas repetidas |

---

## 8. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Probar solo caídas limpias (parada ordenada) | Fallos reales (particiones, degradación) sin probar |
| Probar sin carga | Tiempos y comportamientos irreales |
| Medir el RPO "por la ausencia de errores" | Pérdidas de datos no detectadas |
| No probar componentes auxiliares (DCS, observador, pooler) | Puntos únicos de fallo ocultos |
| No tener condición de aborto | Una prueba se convierte en un incidente |
| No repetir las pruebas tras los cambios | Regresiones de resiliencia |

---

## 9. Conexión con el resto del proyecto

| Fase | Relación |
|---|---|
| S77D3 Auditoría | Evidencias de pruebas de resiliencia (DORA, ISO 27001) |
| S77D5 Documentación | Runbooks corregidos |
| S77D6 Simulacro empresarial | Fallos combinados sin aviso con toda la organización |
| Operación | Programa periódico de pruebas (S52D3) |

---

## 10. Referencias

- Pruebas de failover y DR: S52D3, S51D5 · Quórum y consenso: S68D4–D5 · HA: S76D1–D2
- [Principles of Chaos Engineering](https://principlesofchaos.org/)
- [Patroni — DCS Failsafe Mode](https://patroni.readthedocs.io/en/latest/dcs_failsafe_mode.html)
- [Oracle Data Guard Broker 19c — Fast-Start Failover](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/)
