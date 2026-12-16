# Actividad práctica — Semana 57, Día 4: Redes

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S57D4_REDES.md`).

## 1. Bridge por defecto o red definida

Un laboratorio con un primario y una réplica en la red bridge por defecto no consigue que la réplica conecte al primario por su nombre. Explica la causa, las diferencias entre la red bridge por defecto y una red definida por el usuario, y por qué nunca conectarías por la IP del contenedor.

## 2. Topología de un laboratorio de HA

Diseña las redes de un laboratorio con PostgreSQL (primario y dos réplicas), etcd de tres nodos, HAProxy y una aplicación de prueba: redes segmentadas por función, cuáles serían `--internal`, subredes explícitas (y por qué pueden chocar con redes corporativas), y qué puertos publicarías y en qué interfaz.

## 3. Exposición y cortafuegos

Un DBA publica `-p 5432:5432` en un servidor con cortafuegos que bloquea el puerto 5432 desde Internet, pero el puerto resulta accesible desde fuera. Explica por qué ocurre, cómo restringirías el acceso con la cadena `DOCKER-USER` y cómo verificarías la exposición desde el exterior. Explica qué riesgo tiene publicar sin especificar la IP.

## 4. Base de datos dentro de la red

a) Diseña las reglas de `pg_hba.conf` para una red de contenedores y explica qué cambia si hay NAT.
b) Explica por qué el DNS round-robin no sirve para distinguir el primario.
c) Explica el problema de Oracle al devolver direcciones internas del contenedor en las redirecciones del listener.
d) Describe cómo diagnosticarías un problema de conectividad con un contenedor auxiliar en la misma red.
e) Explica cuándo usarías el modo de red `host` y qué implica.
