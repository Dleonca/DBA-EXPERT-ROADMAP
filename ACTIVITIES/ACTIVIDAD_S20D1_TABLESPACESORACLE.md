# Actividad práctica — Semana 20, Día 1: Tablespaces Oracle

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S20D1_TABLESPACES_ORACLE.md`).

1. **Diseñar los tablespaces de una aplicación.** Para la aplicación de facturación de una PDB, diseña los tablespaces: cuántos, para qué tipo de datos (tablas, índices, LOB, históricos), de qué tipo (*smallfile* o *bigfile*), con qué gestión de extensiones y de espacio de segmentos, si se cifran con TDE, y qué tablespace por defecto y temporal tendría el usuario propietario. Justifica cada decisión y explica por qué no se deben crear objetos de aplicación en `SYSTEM` o `SYSAUX`.

2. **Cuotas, estados y transporte.** Analiza y decide:
   - a) El usuario de la aplicación recibe un error al crear una tabla aunque el tablespace tiene espacio: explica la relación con las cuotas.
   - b) Los datos de facturación de hace más de 5 años no cambian: explica cómo y por qué pondrías su tablespace en solo lectura, y qué ventaja tiene para las copias.
   - c) Hay que llevar un tablespace de 2 TB a otra base sin exportar fila a fila: explica qué son los tablespaces transportables y qué requisitos tienen.
   - d) Explica qué significa poner un tablespace *offline* y cuándo lo harías.

3. **Ocupación y alertas.** Describe la consulta que mostraría la ocupación real de cada tablespace considerando el crecimiento automático de sus archivos (tamaño actual, máximo y espacio libre). Configura los umbrales de alerta del servidor para un tablespace crítico y explica cómo funciona la suspensión por falta de espacio (*resumable*) para que una carga larga no falle al llenarse un tablespace. Indica qué consumidores de `SYSAUX` revisarías si crece demasiado.

4. **Temporales, creación diferida y comparación.** Analiza y propone acción:
   - a) El tablespace temporal se llena durante los informes nocturnos: explica cómo identificarías qué sesiones y qué sentencias lo consumen.
   - b) Se crea una tabla pero no aparece ningún segmento: explica la creación diferida de segmentos.
   - c) Explica cómo se asigna espacio a un segmento que crece (extensiones en un tablespace gestionado localmente).
   - d) Compara el papel de los tablespaces en Oracle con el de PostgreSQL estudiado en la semana 17.
