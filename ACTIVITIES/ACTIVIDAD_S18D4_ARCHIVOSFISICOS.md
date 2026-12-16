# Actividad práctica — Semana 18, Día 4: Archivos físicos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S18D4_ARCHIVOS_FISICOS.md`).

1. **Clasificar los archivos.** Clasifica cada archivo como de la base de datos, de la instancia y configuración, de diagnóstico, de auditoría o de recuperación, e indica en qué fase del arranque se lee por primera vez (`NOMOUNT`, `MOUNT`, `OPEN`) o si no interviene en el arranque:
   - a) SPFILE.
   - b) Archivos de control.
   - c) Archivos de datos.
   - d) Grupos de *redo* en línea.
   - e) *Redo* archivado.
   - f) Archivo de contraseñas.
   - g) Registro de alertas.
   - h) *Wallet* de TDE.
   - i) Copias de seguridad en la FRA.

2. **Consecuencias de la pérdida de cada archivo.** Para cada pérdida, indica si la instancia sigue funcionando, qué error o comportamiento verías y cómo se recupera, según el material:
   - a) Una de las tres copias multiplexadas del archivo de control.
   - b) Un archivo de datos de un tablespace de aplicación.
   - c) Un archivo de datos de `SYSTEM`.
   - d) Un miembro de un grupo de *redo* que tiene otro miembro sano.
   - e) Un archivo temporal.
   - f) El *wallet* de TDE.

3. **Proteger los archivos críticos.** Diseña la disposición física de una base en sistema de archivos según OFA: dónde irían las copias del archivo de control, los miembros de los grupos de *redo*, los archivos de datos, la FRA y el ADR, en qué discos o volúmenes, y por qué. Explica qué aportan ASM y OMF a esa disposición y qué cambia en la nomenclatura de los archivos.

4. **Espacio de los archivos auxiliares e inventario.** Analiza y propone acción:
   - a) La FRA se acerca al 95 %: explica cómo verías qué tipo de archivo la ocupa y qué ocurriría si se llena con la base en `ARCHIVELOG`.
   - b) El ADR acumula gigabytes de trazas: explica cómo lo gestionarías con `adrci` y las políticas de retención.
   - c) Describe la consulta de inventario de todos los archivos de la base y sus ubicaciones configuradas.
   - d) Compara los archivos de Oracle con los de PostgreSQL (archivo de control frente a `pg_control`, *redo* frente a WAL, SPFILE frente a `postgresql.conf`).
