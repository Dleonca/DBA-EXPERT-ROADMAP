# Actividad práctica — Semana 6, Día 4: Vistas

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S6D4_VISTAS.md`).

**Esquema de la actividad:**

```text
paciente  (paciente_id PK, nombre, documento, fecha_nac, diagnostico, sede_id, telefono)
sede      (sede_id PK, nombre, ciudad)
```

1. **Vistas de seguridad.** Una clínica quiere que el personal de recepción vea nombre, sede y teléfono de los pacientes, pero no el documento ni el diagnóstico, y que cada recepcionista solo vea los pacientes de su sede. Diseña la vista o vistas necesarias y los privilegios a conceder. Explica, según el material, con qué permisos se ejecuta la vista en cada motor (propietario o invocador) y cómo podría un usuario filtrar datos ocultos a través de una vista mal diseñada en PostgreSQL, y qué opción lo evita (`security_barrier`).

2. **Vistas actualizables.** Para cada vista, decide si sería actualizable directamente en PostgreSQL y en Oracle, y justifica según las reglas del material:
   - a) Una vista con columnas de `paciente` filtrada por `sede_id = 3`.
   - b) Una vista que une `paciente` y `sede` para mostrar el nombre de la sede.
   - c) Una vista con el número de pacientes por sede (`GROUP BY`).
   - d) Una vista con `DISTINCT` sobre la ciudad de los pacientes.

   Para la vista a), explica qué permite hacer `WITH CHECK OPTION` y qué ocurriría sin ella si alguien inserta un paciente de la sede 5 a través de la vista. Para las vistas no actualizables, indica qué mecanismo permitiría aceptar DML sobre ellas.

3. **Vistas anidadas y rendimiento.** Un desarrollador construye la vista `v_reporte` sobre `v_pacientes_activos`, que a su vez se basa en `v_pacientes_sede`, y cada nivel añade joins. Explica cómo expande el motor una vista al consultarla, en qué casos una vista no se fusiona con la consulta principal y por qué las vistas anidadas suelen ocultar joins innecesarios. Describe cómo obtendrías la consulta real que se ejecuta para analizarla.

4. **Vistas y cambios de esquema.** La tabla `paciente` va a dividirse en dos (`paciente` y `paciente_clinico`) y hay aplicaciones antiguas que no pueden modificarse de inmediato. Explica cómo usarías una vista como capa de compatibilidad durante la transición. Después compara qué ocurre en cada motor cuando cambias el tipo de una columna usada por una vista: dependencias que bloquean el cambio en PostgreSQL frente a objetos que quedan inválidos en Oracle, y cómo comprobarías el estado de las vistas tras el despliegue.
