# BD-01. Análisis de Requerimientos

## 1. Introducción

El presente documento establece la especificación técnica y el análisis de requerimientos de datos para el **Sistema Web de Gestión Académica y Portal Institucional** de la **Escuela de Bachilleres "Lic. Antonio María de Rivera" (Turno Vespertino)**.

En las instituciones de educación media superior, el control de la información académica representa un pilar operativo crítico. La administración escolar exige coordinar múltiples variables en tiempo real: desde la asignación de docentes a grupos y la estructuración de horarios sin solapamientos temporales, hasta la gestión transparente de ponderaciones de evaluación, el registro de calificaciones y la publicación de información oficial hacia la comunidad educativa.

---

## 2. Planteamiento de la Problemática

El manejo manual o fragmentado de los procesos académicos deriva en ineficiencias operativas y riesgos de integridad en la información, entre los cuales destacan:

* **Solapamiento de horarios:** Alta probabilidad de generar empalmes en la asignación horaria de docentes o grupos durante la confección manual de las cargas académicas.
* **Incompatibilidad en la carga curricular:** Dificultad para aplicar filtros estrictos que impidan que un estudiante curse materias de semestres superiores o de áreas propedéuticas/capacitaciones que no le corresponden.
* **Falta de estandarización en la evaluación:** Opacidad en la comunicación previa de las ponderaciones (exámenes, tareas, actividades en clase, proyectos, apuntes y participación) fijadas por los docentes para cada parcial y en la visualización desglosada de calificaciones por parte de los alumnos.
* **Simultaneidad con diferentes planes de estudios:** Necesidad de administrar distintos planes de estudio vigentes de forma simultánea entre diferentes generaciones de estudiantes.

---

## 3. Propósito del Sistema y del Documento

Para solucionar estas deficiencias, se proyecta el desarrollo de una plataforma web en **Laravel** orientada a roles (**SuperUsuario**, **Administrador**, **Docente**, **Alumno** y **Tutor**) respaldada por una base de datos relacional altamente normalizada en **MySQL 8.0**. La solución automatiza la validación de horarios respetando restricciones de cruce de horas, descentraliza la captura de criterios de evaluación y centraliza el expediente académico del alumno para la emisión dinámica de boletas y la gestión del portal institucional (CMS).

Este documento sirve como guía arquitectónica y marco de referencia técnico antes de generar las migraciones de Laravel (`php artisan make:migration`), garantizando que cada entidad y relación responda a una regla operativa verificable.

---

## 4. Alcance del Proyecto

El alcance del modelo abarca:
1. Seguridad y autenticación mediante usuarios, roles diferenciados, control de fuerza bruta y verificación de dos factores (2FA).
2. Gestión integral de expedientes de **Alumnos**, **Tutores**, **Docentes** y **Administradores** con sus catálogos de estatus y puestos.
3. Administración de la oferta educativa: **Planes de Estudio**, **Semestres (1.º a 6.º)**, **Periodos Académicos**, **Capacitaciones para el Trabajo**, **Áreas Propedéuticas** y **Materias** (incluyendo **Paraescolares**).
4. Confección de **Grupos**, inscripción de alumnos, asignación de **Clases** y bloques de **Horario** con validación estricta de no solapamiento.
5. Gestión de **Criterios de Evaluación** por clase y parcial, captura de **Calificaciones** ponderadas y generación de **Boletas** semestrales.
6. Administración del módulo **CMS** del portal institucional (avisos/noticias, documentos descargables, estados financieros mensuales y galería fotográfica).
7. Registro inalterable en **Bitácora de Auditoría** y control de privilegios exclusivos del **SuperUsuario**.

---

## 5. Enunciados de Requerimientos de Datos

### 5.1 Usuarios y Control de Acceso
* El sistema autentica a los usuarios mediante credenciales únicas cifradas.
* Existen **5 Roles** operativos: `SuperUsuario`, `Administrador`, `Docente`, `Alumno` y `Tutor`.
* Cada `Usuario` posee un identificador único, un único `Rol` asignado, un nombre de usuario único (`username`), contraseña cifrada (`password_hash`) y el atributo `is_active` para habilitar o suspender su acceso conservando su historial en bitácora.
* Para seguridad y prevención de intrusiones, cada cuenta almacena metadatos de sesión: contador de intentos fallidos (`intentos_fallidos`), marca de tiempo de bloqueo temporal (`bloqueado_hasta`), marca de tiempo del último inicio de sesión exitoso (`ultimo_acceso`) y un hash de autenticación de dos factores (`two_factor_hash`) para proteger las cuentas críticas.

### 5.2 Información del Tutor
* Cada `Tutor` cuenta con un identificador único y una única cuenta de `Usuario` (`1:1`) para consultar el seguimiento académico del estudiante.
* Se almacena su nombre, apellido paterno, apellido materno, número de teléfono, correo electrónico e identificación oficial INE (ruta a copia digitalizada), cumpliendo con los requisitos administrativos solicitados por la DGB.

### 5.3 Información del Alumno
* Existe un catálogo de **5 Estatus** posibles para el estudiante (`estados_alumno`): `preinscrito`, `activo`, `baja temporal`, `baja definitiva` y `graduado`, cada uno con identificador y nombre.
* Cada `Alumno` cuenta con un identificador único, una cuenta única de `Usuario` (`1:1`), nombre, apellido paterno, apellido materno, CURP único, documentación digitalizada (acta de nacimiento y boleta de calificaciones de secundaria), vínculo a su `Tutor`, `Semestre` que cursa (1.º a 6.º), `Plan de Estudios` al que pertenece, correo electrónico, promedio acumulado y su `Estatus`.
* Registra además su **Capacitación para el Trabajo** elegida (aplicable únicamente a partir de **4.º semestre**) y su **Área Propedéutica** elegida (aplicable únicamente a partir de **5.º semestre**).

### 5.4 Información del Docente
* Cada `Docente` cuenta con un identificador único y una única cuenta de `Usuario` (`1:1`).
* Se registra su nombre, apellido paterno, apellido materno, matrícula/RFC único, correo institucional y el atributo `is_active` para reflejar si continúa laborando en el plantel sin perder la trazabilidad histórica en bitácora.
* Opcionalmente vincula una **Capacitación para el Trabajo** y/o un **Área Propedéutica** afín a su perfil profesional.

### 5.5 Información del Administrador
* Existe un catálogo de **4 Puestos Administrativos** (`puestos_administrativos`): `secretaria`, `RRHH`, `subdirector` y `director`, cada uno con identificador y nombre.
* Cada `Administrador` cuenta con un identificador único, una cuenta única de `Usuario` (`1:1`), nombre, apellido paterno, apellido materno, matrícula/RFC único, correo institucional, su `Puesto Administrativo` y el atributo `is_active`.

### 5.6 Oferta Educativa y Catálogos Académicos Base
* **Planes de Estudio:** Permite coexistencia de múltiples planes curriculares vigentes entre distintas generaciones.
* **Capacitaciones para el Trabajo:** Catálogo con identificador y nombre (principales: `Informática`, `Turismo`, `Emprendimiento` y `Contabilidad`).
* **Áreas Propedéuticas:** Catálogo con identificador y nombre (ej. `Físico-Matemáticas`, `Químico-Biológicas`, `Económico-Administrativas`, `Humanidades y Ciencias Sociales`).
* **Materias Paraescolares:** Forman parte de la oferta académica con el formato estándar de materia, dirigidas a los alumnos de **2.º y 3.º semestre**.

### 5.7 Estructura Académica y Materias
* La oferta académica se organiza en **Semestres** (del 1.º al 6.º) y **Periodos Académicos** (ej. `2026-A`, `2026-B`).
* Cada `Materia` pertenece a un `Plan de Estudios` y a un `Semestre` específico, posee carga de horas asignadas, tipo de materia (`Basica`, `Paraescolar`, `Capacitacion`, `Propedeutica`), descripción general, objetivo y programa de estudios en PDF.
* A partir de **3.º semestre**, las materias pueden estar vinculadas a una `Capacitación para el Trabajo`, y a partir de **5.º semestre** a un `Área Propedéutica`.
* Un `Alumno` únicamente puede cursar materias correspondientes a su semestre y especialidad registrada; queda prohibida la inscripción en materias de semestres superiores.

### 5.8 Gestión de Grupos, Cargas Horarias y Restricciones de Horario
* El `Administrador` crea **Grupos** de clase (`1A`, `4D`, `6B`, etc.) asociados a un `Periodo Académico` y a un `Semestre`.
* El `Administrador` inscribe alumnos en sus grupos correspondientes mediante una relación muchos a muchos (`M:N`): un grupo contiene múltiples alumnos y un alumno puede pertenecer a distintos grupos a lo largo de diferentes periodos académicos.
* Para impartir una asignatura, el `Administrador` crea una **Clase** asociando una `Materia`, un `Docente`, un `Grupo` y un `Periodo Académico` activo.
* A cada `Clase` se le asignan uno o más bloques de **Horario** (`día de la semana`, `hora de inicio`, `hora de fin` y `aula` opcional).
* **Regla de No Solapamiento:** El sistema impide que un mismo `Docente` o un mismo `Grupo` tengan dos bloques de horario que se crucen o solapen en el mismo día y rango de horas dentro del mismo periodo.

### 5.9 Criterios de Evaluación, Calificaciones y Boletas
* Para cada `Clase` y periodo parcial (1.º, 2.º y 3.º parcial), el `Docente` define un conjunto de **Criterios de Evaluación** (porcentajes asignados a rubros como *examen*, *tareas*, *actividades en clase*, *proyectos*, *apuntes* y *participación*). La suma de los porcentajes de una clase en un parcial debe ser exactamente igual al **100 %**.
* El `Alumno` y su `Tutor` pueden visualizar los criterios de evaluación establecidos por el docente en cada materia.
* El `Docente` captura la **Calificación** de cada alumno por cada criterio/rubro definido. El sistema calcula automáticamente la calificación del parcial ponderando los puntajes según los porcentajes establecidos.
* El `Alumno` (y su `Tutor`) puede consultar las calificaciones desglosadas por parcial y descargar sus **Boletas oficiales** de evaluación por semestre.

### 5.10 Gestión de Contenido Web (CMS)
* El `Administrador` gestiona el contenido público del portal institucional mediante cuatro entidades de publicación:
  1. **Noticias / Avisos (`noticias`):** Comunicados oficiales dirigidos a la comunidad escolar.
  2. **Documentos Descargables (`documentos`):** Formatos institucionales, justificantes y reglamentos en PDF.
  3. **Reportes Financieros (`reportes_financieros`):** Estados financieros mensuales transparentes.
  4. **Galería Escolar (`imagenes_galeria`):** Fotografías de eventos y actividades del plantel.
* Cada elemento del CMS permite ser publicado, editado o inhabilitado (`is_active`) conservando trazabilidad de qué administrador lo gestionó.

### 5.11 Privilegios Especiales y Auditoría (SuperUsuario)
* **Control de Estado de Cuentas de Personal:** Únicamente el rol `SuperUsuario` posee permisos para suspender o desactivar (`is_active = FALSE`) cuentas de usuarios con rol `Administrador` o `Docente`. El `Administrador` convencional únicamente puede gestionar o inhabilitar cuentas pertenecientes a `Alumno` y `Tutor`.
* **Bitácora de Auditoría Inalterable:** El sistema registra de forma automática y transparente cada acción crítica realizada en la plataforma (altas, bajas lógicas, cambios de calificaciones, modificaciones de horarios, publicaciones CMS).
* **Exclusividad de Consulta:** La interfaz de consulta, filtrado y exportación de la `Bitácora de Auditoría` es de acceso exclusivo para el `SuperUsuario`. Ningún otro rol (incluidos los `Administradores`) puede visualizar, editar ni purgar dichos registros.