# Actividad práctica — Semana 47, Día 3: Redo transport

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S47D3_REDO_TRANSPORT.md`).

## 1. SYNC, ASYNC y AFFIRM

Explica qué espera un commit en la primaria con transporte `SYNC AFFIRM`, `SYNC NOAFFIRM` y `ASYNC`, y qué RPO ofrece cada uno. Para cada destino, elige la combinación y justifica:

a) Standby en el mismo CPD con latencia de 0,3 ms.
b) Standby a 1.200 km con latencia de 25 ms.
c) Far Sync a 20 km que reenvía a una standby a 1.200 km.

## 2. Dimensionar la red

La primaria genera de media 15 MB/s de redo, pero en el cierre de mes alcanza 90 MB/s durante dos horas. El enlace con el sitio remoto es de 400 Mbit/s. Calcula si el enlace soporta el pico, explica qué pasa con el retraso de transporte y el RPO real con transporte asíncrono si no lo soporta, y qué medidas del material propondrías (compresión con su licencia, Far Sync, ampliación de la red).

## 3. Interrupción y huecos

Durante un corte de red de 3 horas, un script de limpieza borra archived logs que todavía no se habían enviado a la standby. Explica qué ocurre al restablecerse la red, por qué FAL no puede resolver ese hueco, qué política de RMAN lo habría evitado y qué alternativa queda para actualizar la standby. Explica también el papel de `NET_TIMEOUT` y `REOPEN` durante la interrupción.

## 4. Configuración robusta

a) Diseña los destinos `LOG_ARCHIVE_DEST_n` de una primaria con una standby local síncrona y una remota asíncrona, usando `VALID_FOR` para que los cambios de rol no requieran modificar parámetros.
b) Indica qué eventos de espera relacionados con el transporte vigilarías y qué significan.
c) Explica cómo configurarías una cascada desde una standby.
d) Indica qué supervisión y alertas mantendrías sobre los destinos.
