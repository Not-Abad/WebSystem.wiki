# BD-02. Reglas de Negocio

Las siguientes reglas definen las restricciones operativas, de seguridad y de integridad referencial que **MySQL 8.0** (mediante restricciones `UNIQUE`, `FOREIGN KEY` y `CHECK`) y **Laravel** (mediante *FormRequests*, *Policies* y *Observers* de Eloquent) deben garantizar en todo momento.

---

## 1. Seguridad, Roles y Privilegios Especiales

* **RN-01 (Unicidad y cifrado de credenciales):** No pueden existir dos usuarios con el mismo `username`. Toda contraseña debe almacenarse cifrada mediante `Hash::make()` (BCrypt/Argon2 en Laravel), nunca en texto plano.
* **RN-02 (Asignación única de rol):** Cada cuenta en `usuarios` pertenece estrictamente a uno de los 5 roles definidos: `SuperUsuario`, `Administrador`, `Docente`, `Alumno` o `Tutor`.
* **RN-03 (Mitigación de fuerza bruta y 2FA):** Al acumular 5 intentos fallidos consecutivos de inicio de sesión (`intentos_fallidos`), la cuenta se bloquea temporalmente (`bloqueado_hasta`). Las cuentas con privilegios críticos (`SuperUsuario` y `Administrador`) soportan verificación de dos factores mediante `two_factor_hash`.
* **RN-04 (Jerarquía en suspensión de cuentas):** Únicamente el rol `SuperUsuario` puede desactivar (`is_active = 0`) o reactivar cuentas vinculadas a `Administrador` o `Docente`. El rol `Administrador` solo puede habilitar o deshabilitar cuentas de `Alumno` y `Tutor`.
* **RN-05 (Exclusividad e inmutabilidad de la Bitácora):** La tabla `bitacora_auditoria` funciona en modo de solo inserción (`APPEND-ONLY`); ningún usuario (ni siquiera el `SuperUsuario`) puede modificar o eliminar registros históricos. La visualización y exportación de la bitácora es exclusiva del `SuperUsuario`.

---

## 2. Alumnos, Tutores y Personal

* **RN-06 (Integridad de identidad nacional y laboral):** La `CURP` de cada alumno y la `matrícula/RFC` de cada docente y administrador deben ser únicos en todo el sistema (`UNIQUE`).
* **RN-07 (Vínculo obligatorio de Tutor DGB):** Todo alumno registrado debe estar asociado a un `Tutor` válido (`id_tutor NOT NULL`), quien dispone de su propia cuenta de usuario para seguimiento académico. Un mismo tutor puede representar a más de un alumno (hermanos en el plantel).
* **RN-08 (Restricción semestral de Capacitación para el Trabajo):** Un alumno solo puede tener asignada una `Capacitación para el Trabajo` (`id_capacitacion`) cuando cursa del **4.º al 6.º semestre**. Para alumnos de 1.º a 3.º semestre, este atributo debe permanecer en `NULL`.
* **RN-09 (Restricción semestral de Área Propedéutica):** Un alumno solo puede tener asignada un `Área Propedéutica` (`id_area_propedeutica`) cuando cursa **5.º o 6.º semestre**. Para alumnos de 1.º a 4.º semestre, este atributo debe permanecer en `NULL`.
* **RN-10 (Borrado lógico de actores):** Ningún alumno, tutor, docente o administrador puede ser eliminado físicamente de la base de datos. Los alumnos cambian su `id_estado_alumno` (`baja temporal`, `baja definitiva`, `graduado`) y el personal/tutores cambian `is_active = 0`.

---

## 3. Oferta Educativa, Grupos y Horarios

* **RN-11 (Correspondencia curricular de materias):** Las materias vinculadas a una `Capacitación para el Trabajo` solo pueden pertenecer a semestres del **3.º al 6.º**; las vinculadas a un `Área Propedéutica` solo pueden pertenecer a **5.º o 6.º semestre**; y las materias **Paraescolares** se imparten únicamente en **2.º y 3.º semestre**.
* **RN-12 (Prohibición de adelanto curricular):** Un alumno inscrito en un semestre $S$ no puede ser asignado a un grupo ni cursar materias correspondientes a un semestre mayor ($> S$).
* **RN-13 (Inscripción única por periodo):** Un alumno activo solo puede estar inscrito en un `Grupo` por cada `Periodo Académico` activo.
* **RN-14 (Unicidad de Clase):** Dentro de un mismo `Periodo Académico`, no puede asignarse dos veces la misma `Materia` al mismo `Grupo` (`UNIQUE (id_materia, id_grupo, id_periodo)`).
* **RN-15 (Regla de No Solapamiento de Horarios):** Dentro de un mismo `Periodo Académico`, el sistema prohíbe registrar o editar un bloque de `Horario` si:
  1. El **Docente** de la clase ya tiene otro bloque asignado el mismo día de la semana cuyo intervalo `[hora_inicio, hora_fin)` se cruce con el nuevo horario.
  2. El **Grupo** de la clase ya tiene otro bloque asignado el mismo día de la semana cuyo intervalo `[hora_inicio, hora_fin)` se cruce con el nuevo horario.
* **RN-16 (Coherencia de bloques horarios):** En todo registro de `horarios`, `hora_fin` debe ser estrictamente mayor que `hora_inicio` (`CHECK (hora_fin > hora_inicio)` aplicado de forma nativa en MySQL 8.0).

---

## 4. Evaluación, Calificaciones y Portal CMS

* **RN-17 (Suma exacta del 100 % en Criterios de Evaluación):** Para una misma `Clase` y un mismo número de `parcial`, la suma de los porcentajes de todos los criterios registrados (`examen`, `tareas`, `proyectos`, `participación`, etc.) debe ser exactamente igual a `100.00 %` antes de habilitar la captura de calificaciones.
* **RN-18 (Rango válido de calificaciones):** Toda calificación capturada por rubro (`puntaje_obtenido`) debe encontrarse dentro de la escala normativa de `0.00` a `10.00` (`CHECK (puntaje_obtenido >= 0.00 AND puntaje_obtenido <= 10.00)` en MySQL 8.0), calculándose la nota final del parcial mediante promedio ponderado.
* **RN-19 (Solo alumnos inscritos en clase):** Únicamente los alumnos inscritos en el `Grupo` asociado a una `Clase` pueden recibir calificaciones en dicha asignatura.
* **RN-20 (Trazabilidad y vigencia del CMS):** Toda publicación en `noticias`, `documentos`, `reportes_financieros` e `imagenes_galeria` debe registrar obligatoriamente el `id_administrador` responsable y gestionarse mediante `is_active` para publicar u ocultar contenido en el portal público sin perder el archivo histórico.