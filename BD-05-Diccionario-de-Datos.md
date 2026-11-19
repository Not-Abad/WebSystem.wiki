# BD-05. Diccionario de Datos (MySQL 8.0 + Laravel)

Especificación física de las **25 tablas** que conforman la base de datos `bachillerato_amr` en **MySQL 8.0** (`ENGINE=InnoDB`, `CHARSET=utf8mb4`, `COLLATE=utf8mb4_unicode_ci`), diseñada para implementarse directamente mediante migraciones de **Laravel** (`DB_CONNECTION=mysql`).

> [!IMPORTANT]
> **Estándar para Migraciones de Laravel con MySQL:**
> * En cada modelo Eloquent que utilice una llave primaria personalizada, declara `protected $primaryKey = 'id_nombre';` y `public $timestamps = false;` en las tablas catálogo que no incluyen `created_at` / `updated_at`.
> * Todas las llaves primarias y foráneas utilizan `BIGINT UNSIGNED` (`$table->bigIncrements(...)` y `$table->unsignedBigInteger(...)`) para cumplir con las comprobaciones estrictas de tipo en llaves foráneas de MySQL 8.0.

---

## 1. Módulo de Seguridad, Roles y Auditoría

### Tabla: `roles`
Catálogo maestro de perfiles de acceso del sistema (`$timestamps = false`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_rol` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_rol')` | `PK, AUTO_INCREMENT` | Identificador único del rol. |
| `nombre` | `VARCHAR(40)` | `$table->string('nombre', 40)` | `NOT NULL, UNIQUE` | Nombre del rol (`SuperUsuario`, `Administrador`, `Docente`, `Alumno`, `Tutor`)[cite: 3]. |
| `descripcion` | `VARCHAR(180)` | `$table->string('descripcion', 180)->nullable()` | `NULL` | Alcance general de los permisos asignados al rol. |

### Tabla: `usuarios`
Cuentas de autenticación y control de seguridad de sesión (`$timestamps = true`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_usuario` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_usuario')` | `PK, AUTO_INCREMENT` | Identificador único de la cuenta de usuario[cite: 3]. |
| `id_rol` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_rol')` | `FK (roles.id_rol), NOT NULL` | Rol único asignado al usuario dentro del sistema[cite: 3]. |
| `username` | `VARCHAR(60)` | `$table->string('username', 60)` | `NOT NULL, UNIQUE` | Nombre de usuario único para iniciar sesión[cite: 3]. |
| `password_hash` | `VARCHAR(255)` | `$table->string('password_hash', 255)` | `NOT NULL` | Contraseña cifrada mediante `Hash::make()`[cite: 3]. |
| `is_active` | `TINYINT(1)` | `$table->boolean('is_active')->default(true)` | `NOT NULL, DEFAULT 1` | Indica si la cuenta puede iniciar sesión (`1` = Activa, `0` = Suspendida)[cite: 3]. |
| `intentos_fallidos` | `TINYINT UNSIGNED` | `$table->unsignedTinyInteger('intentos_fallidos')->default(0)` | `NOT NULL, DEFAULT 0` | Contador de intentos fallidos consecutivos de acceso[cite: 3]. |
| `bloqueado_hasta` | `DATETIME` | `$table->dateTime('bloqueado_hasta')->nullable()` | `NULL` | Fecha y hora de expiración del bloqueo temporal por fuerza bruta[cite: 3]. |
| `ultimo_acceso` | `DATETIME` | `$table->dateTime('ultimo_acceso')->nullable()` | `NULL` | Marca de tiempo del último inicio de sesión exitoso[cite: 3]. |
| `two_factor_hash` | `VARCHAR(255)` | `$table->string('two_factor_hash', 255)->nullable()` | `NULL` | Hash/secreto de autenticación de dos factores (2FA) para cuentas críticas[cite: 3]. |
| `created_at` | `TIMESTAMP` | `$table->timestamps()` | `NULL` | Fecha y hora de creación de la cuenta. |
| `updated_at` | `TIMESTAMP` | `$table->timestamps()` | `NULL` | Fecha y hora de última actualización. |

### Tabla: `bitacora_auditoria`
Registro automático e inalterable de eventos críticos (consulta exclusiva para `SuperUsuario`, `UPDATED_AT = null`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_bitacora` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_bitacora')` | `PK, AUTO_INCREMENT` | Identificador secuencial único del evento registrado. |
| `id_usuario` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_usuario')` | `FK (usuarios.id_usuario), NOT NULL` | Usuario que ejecutó la acción auditada[cite: 3]. |
| `tabla_afectada` | `VARCHAR(60)` | `$table->string('tabla_afectada', 60)` | `NOT NULL` | Nombre de la entidad o tabla afectada. |
| `id_registro_afectado` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_registro_afectado')->nullable()` | `NULL` | Identificador del registro creado o modificado. |
| `accion` | `VARCHAR(40)` | `$table->string('accion', 40)` | `NOT NULL` | Tipo de acción (`INSERT`, `UPDATE`, `SUSPENSION`, `LOGIN`, `BLOQUEO`, `EXPORTACION`). |
| `descripcion` | `TEXT` | `$table->text('descripcion')` | `NOT NULL` | Detalle descriptivo inalterable del movimiento realizado[cite: 3]. |
| `ip_origen` | `VARCHAR(45)` | `$table->string('ip_origen', 45)->nullable()` | `NULL` | Dirección IPv4/IPv6 capturada mediante `$request->ip()`. |
| `created_at` | `TIMESTAMP` | `$table->timestamp('created_at')->useCurrent()` | `NOT NULL` | Fecha y hora exacta del evento. |

---

## 2. Módulo de Actores Institucionales

### Tabla: `puestos_administrativos`
Catálogo de cargos del personal administrativo (`$timestamps = false`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_puesto` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_puesto')` | `PK, AUTO_INCREMENT` | Identificador único del puesto administrativo[cite: 3]. |
| `nombre` | `VARCHAR(50)` | `$table->string('nombre', 50)` | `NOT NULL, UNIQUE` | Nombre del cargo (`secretaria`, `RRHH`, `subdirector`, `director`)[cite: 3]. |

### Tabla: `administradores`
Perfil del personal administrativo del plantel (`$timestamps = true`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_administrador` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_administrador')` | `PK, AUTO_INCREMENT` | Identificador único del administrador[cite: 3]. |
| `id_usuario` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_usuario')` | `FK (usuarios.id_usuario), NOT NULL, UNIQUE` | Cuenta única de acceso al sistema (`1:1`)[cite: 3]. |
| `id_puesto` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_puesto')` | `FK (puestos_administrativos.id_puesto), NOT NULL` | Cargo administrativo que desempeña[cite: 3]. |
| `nombre` | `VARCHAR(60)` | `$table->string('nombre', 60)` | `NOT NULL` | Nombre(s) de pila[cite: 3]. |
| `apellido_paterno` | `VARCHAR(60)` | `$table->string('apellido_paterno', 60)` | `NOT NULL` | Primer apellido[cite: 3]. |
| `apellido_materno` | `VARCHAR(60)` | `$table->string('apellido_materno', 60)->nullable()` | `NULL` | Segundo apellido[cite: 3]. |
| `matricula_rfc` | `VARCHAR(20)` | `$table->string('matricula_rfc', 20)` | `NOT NULL, UNIQUE` | Matrícula laboral o RFC único[cite: 3]. |
| `correo_institucional` | `VARCHAR(120)` | `$table->string('correo_institucional', 120)` | `NOT NULL, UNIQUE` | Correo electrónico institucional[cite: 3]. |
| `is_active` | `TINYINT(1)` | `$table->boolean('is_active')->default(true)` | `NOT NULL, DEFAULT 1` | Bandera de vigencia laboral (`1` = Activo, `0` = Baja)[cite: 3]. |
| `created_at` / `updated_at` | `TIMESTAMP` | `$table->timestamps()` | `NULL` | Marcas de tiempo gestionadas por Eloquent. |

### Tabla: `docentes`
Perfil del personal académico que imparte asignaturas (`$timestamps = true`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_docente` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_docente')` | `PK, AUTO_INCREMENT` | Identificador único del docente[cite: 3]. |
| `id_usuario` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_usuario')` | `FK (usuarios.id_usuario), NOT NULL, UNIQUE` | Cuenta única de acceso al sistema (`1:1`)[cite: 3]. |
| `id_capacitacion` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_capacitacion')->nullable()` | `FK (capacitaciones.id_capacitacion), NULL` | Capacitación para el trabajo afín (opcional)[cite: 3]. |
| `id_area_propedeutica` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_area_propedeutica')->nullable()` | `FK (areas_propedeuticas.id_area_propedeutica), NULL` | Área propedéutica afín (opcional)[cite: 3]. |
| `nombre` | `VARCHAR(60)` | `$table->string('nombre', 60)` | `NOT NULL` | Nombre(s) de pila[cite: 3]. |
| `apellido_paterno` | `VARCHAR(60)` | `$table->string('apellido_paterno', 60)` | `NOT NULL` | Primer apellido[cite: 3]. |
| `apellido_materno` | `VARCHAR(60)` | `$table->string('apellido_materno', 60)->nullable()` | `NULL` | Segundo apellido[cite: 3]. |
| `matricula_rfc` | `VARCHAR(20)` | `$table->string('matricula_rfc', 20)` | `NOT NULL, UNIQUE` | Matrícula laboral o RFC único del docente[cite: 3]. |
| `correo_institucional` | `VARCHAR(120)` | `$table->string('correo_institucional', 120)` | `NOT NULL, UNIQUE` | Correo electrónico institucional[cite: 3]. |
| `is_active` | `TINYINT(1)` | `$table->boolean('is_active')->default(true)` | `NOT NULL, DEFAULT 1` | Bandera de vigencia laboral (`1` = Laborando, `0` = Baja)[cite: 3]. |
| `created_at` / `updated_at` | `TIMESTAMP` | `$table->timestamps()` | `NULL` | Marcas de tiempo gestionadas por Eloquent. |

### Tabla: `tutores`
Representantes legales de los alumnos registrados ante la DGB (`$timestamps = true`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_tutor` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_tutor')` | `PK, AUTO_INCREMENT` | Identificador único del tutor[cite: 3]. |
| `id_usuario` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_usuario')` | `FK (usuarios.id_usuario), NOT NULL, UNIQUE` | Cuenta única de acceso al portal de consulta (`1:1`)[cite: 3]. |
| `nombre` | `VARCHAR(60)` | `$table->string('nombre', 60)` | `NOT NULL` | Nombre(s) de pila del tutor[cite: 3]. |
| `apellido_paterno` | `VARCHAR(60)` | `$table->string('apellido_paterno', 60)` | `NOT NULL` | Primer apellido[cite: 3]. |
| `apellido_materno` | `VARCHAR(60)` | `$table->string('apellido_materno', 60)->nullable()` | `NULL` | Segundo apellido[cite: 3]. |
| `telefono` | `VARCHAR(15)` | `$table->string('telefono', 15)` | `NOT NULL` | Número telefónico de contacto[cite: 3]. |
| `correo` | `VARCHAR(120)` | `$table->string('correo', 120)` | `NOT NULL, UNIQUE` | Correo electrónico del tutor[cite: 3]. |
| `ine_ruta` | `VARCHAR(255)` | `$table->string('ine_ruta', 255)` | `NOT NULL` | Ruta en `storage/app/private` al archivo digitalizado de la INE[cite: 3]. |
| `is_active` | `TINYINT(1)` | `$table->boolean('is_active')->default(true)` | `NOT NULL, DEFAULT 1` | Estado activo del tutor (`1` = Activo, `0` = Inactivo). |
| `created_at` / `updated_at` | `TIMESTAMP` | `$table->timestamps()` | `NULL` | Marcas de tiempo gestionadas por Eloquent. |

### Tabla: `estados_alumno`
Catálogo de situaciones escolares de los estudiantes (`$timestamps = false`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_estado_alumno` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_estado_alumno')` | `PK, AUTO_INCREMENT` | Identificador único del estatus[cite: 3]. |
| `nombre` | `VARCHAR(40)` | `$table->string('nombre', 40)` | `NOT NULL, UNIQUE` | Estatus (`preinscrito`, `activo`, `baja temporal`, `baja definitiva`, `graduado`)[cite: 3]. |

### Tabla: `alumnos`
Expediente general y académico de los estudiantes matriculados (`$timestamps = true`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_alumno` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_alumno')` | `PK, AUTO_INCREMENT` | Identificador único del estudiante[cite: 3]. |
| `id_usuario` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_usuario')` | `FK (usuarios.id_usuario), NOT NULL, UNIQUE` | Cuenta única de acceso al portal estudiantil (`1:1`)[cite: 3]. |
| `id_tutor` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_tutor')` | `FK (tutores.id_tutor), NOT NULL` | Tutor responsable registrado (requisito DGB)[cite: 3]. |
| `id_estado_alumno` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_estado_alumno')` | `FK (estados_alumno.id_estado_alumno), NOT NULL` | Estatus académico actual del alumno[cite: 3]. |
| `id_plan` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_plan')` | `FK (planes_estudio.id_plan), NOT NULL` | Plan de estudios asignado a la generación del alumno[cite: 3]. |
| `id_semestre` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_semestre')` | `FK (semestres.id_semestre), NOT NULL` | Semestre actual que cursa el estudiante (1.º a 6.º)[cite: 3]. |
| `id_capacitacion` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_capacitacion')->nullable()` | `FK (capacitaciones.id_capacitacion), NULL` | Capacitación elegida (solo aplica a partir de 4.º semestre)[cite: 3]. |
| `id_area_propedeutica` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_area_propedeutica')->nullable()` | `FK (areas_propedeuticas.id_area_propedeutica), NULL` | Área propedéutica elegida (solo aplica a partir de 5.º semestre)[cite: 3]. |
| `matricula` | `VARCHAR(25)` | `$table->string('matricula', 25)` | `NOT NULL, UNIQUE` | Matrícula escolar única del alumno. |
| `nombre` | `VARCHAR(60)` | `$table->string('nombre', 60)` | `NOT NULL` | Nombre(s) de pila[cite: 3]. |
| `apellido_paterno` | `VARCHAR(60)` | `$table->string('apellido_paterno', 60)` | `NOT NULL` | Primer apellido[cite: 3]. |
| `apellido_materno` | `VARCHAR(60)` | `$table->string('apellido_materno', 60)->nullable()` | `NULL` | Segundo apellido[cite: 3]. |
| `curp` | `CHAR(18)` | `$table->char('curp', 18)` | `NOT NULL, UNIQUE` | Clave Única de Registro de Población (18 caracteres exactos)[cite: 3]. |
| `acta_nacimiento_ruta` | `VARCHAR(255)` | `$table->string('acta_nacimiento_ruta', 255)` | `NOT NULL` | Ruta al archivo PDF/imagen del acta de nacimiento[cite: 3]. |
| `boleta_secundaria_ruta` | `VARCHAR(255)` | `$table->string('boleta_secundaria_ruta', 255)` | `NOT NULL` | Ruta al certificado o boleta de secundaria[cite: 3]. |
| `correo` | `VARCHAR(120)` | `$table->string('correo', 120)` | `NOT NULL, UNIQUE` | Correo electrónico del estudiante[cite: 3]. |
| `promedio_general` | `DECIMAL(4,2)` | `$table->decimal('promedio_general', 4, 2)->default(0.00)` | `NOT NULL, DEFAULT 0.00` | Promedio general acumulado del alumno[cite: 3]. |
| `created_at` / `updated_at` | `TIMESTAMP` | `$table->timestamps()` | `NULL` | Marcas de tiempo gestionadas por Eloquent. |

---

## 3. Módulo de Oferta Educativa y Catálogos Académicos

### Tabla: `planes_estudio`
Catálogo de planes curriculares vigentes entre generaciones (`$timestamps = false`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_plan` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_plan')` | `PK, AUTO_INCREMENT` | Identificador único del plan de estudios. |
| `clave` | `VARCHAR(30)` | `$table->string('clave', 30)` | `NOT NULL, UNIQUE` | Clave oficial del plan (ej. `DGB-2023`, `MCCEMS-2025`). |
| `nombre` | `VARCHAR(120)` | `$table->string('nombre', 120)` | `NOT NULL` | Nombre descriptivo del plan de estudios. |
| `anio_inicio` | `YEAR` | `$table->year('anio_inicio')` | `NOT NULL` | Año de entrada en vigor del plan. |
| `is_active` | `TINYINT(1)` | `$table->boolean('is_active')->default(true)` | `NOT NULL, DEFAULT 1` | Indica si el plan sigue activo para inscripciones. |

### Tabla: `semestres`
Catálogo de los seis niveles semestrales del bachillerato (`$timestamps = false`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_semestre` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_semestre')` | `PK, AUTO_INCREMENT` | Identificador único del semestre. |
| `numero_semestre` | `TINYINT UNSIGNED` | `$table->unsignedTinyInteger('numero_semestre')` | `NOT NULL, UNIQUE` | Número ordinal del semestre (`1` a `6`)[cite: 3]. |
| `nombre` | `VARCHAR(30)` | `$table->string('nombre', 30)` | `NOT NULL, UNIQUE` | Etiqueta legible (`Primer Semestre` ... `Sexto Semestre`). |

### Tabla: `periodos_academicos`
Catálogo de ciclos escolares semestrales (`$timestamps = false`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_periodo` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_periodo')` | `PK, AUTO_INCREMENT` | Identificador único del periodo académico. |
| `clave` | `VARCHAR(20)` | `$table->string('clave', 20)` | `NOT NULL, UNIQUE` | Clave del ciclo (ej. `2026-A`, `2026-B`)[cite: 3]. |
| `fecha_inicio` | `DATE` | `$table->date('fecha_inicio')` | `NOT NULL` | Fecha oficial de inicio de clases del periodo. |
| `fecha_fin` | `DATE` | `$table->date('fecha_fin')` | `NOT NULL` | Fecha oficial de cierre del periodo. |
| `is_active` | `TINYINT(1)` | `$table->boolean('is_active')->default(true)` | `NOT NULL, DEFAULT 1` | Indica cuál es el periodo operativo activo. |

### Tabla: `capacitaciones`
Catálogo de Capacitaciones para el Trabajo impartidas en el plantel (`$timestamps = false`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_capacitacion` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_capacitacion')` | `PK, AUTO_INCREMENT` | Identificador único de la capacitación[cite: 3]. |
| `nombre` | `VARCHAR(80)` | `$table->string('nombre', 80)` | `NOT NULL, UNIQUE` | Nombre (`Informática`, `Turismo`, `Emprendimiento`, `Contabilidad`)[cite: 3]. |
| `is_active` | `TINYINT(1)` | `$table->boolean('is_active')->default(true)` | `NOT NULL, DEFAULT 1` | Vigencia de la capacitación en la oferta educativa. |

### Tabla: `areas_propedeuticas`
Catálogo de Áreas Propedéuticas para formación terminal en 5.º y 6.º semestre (`$timestamps = false`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_area_propedeutica` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_area_propedeutica')` | `PK, AUTO_INCREMENT` | Identificador único del área propedéutica[cite: 3]. |
| `nombre` | `VARCHAR(100)` | `$table->string('nombre', 100)` | `NOT NULL, UNIQUE` | Nombre del área propedéutica[cite: 3]. |
| `is_active` | `TINYINT(1)` | `$table->boolean('is_active')->default(true)` | `NOT NULL, DEFAULT 1` | Vigencia del área en la oferta educativa. |

### Tabla: `materias`
Catálogo curricular de asignaturas básicas, paraescolares, de capacitación y propedéuticas (`$timestamps = false`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_materia` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_materia')` | `PK, AUTO_INCREMENT` | Identificador único de la materia. |
| `id_plan` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_plan')` | `FK (planes_estudio.id_plan), NOT NULL` | Plan de estudios al que pertenece la asignatura[cite: 3]. |
| `id_semestre` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_semestre')` | `FK (semestres.id_semestre), NOT NULL` | Semestre curricular en el que se cursa (1.º a 6.º)[cite: 3]. |
| `id_capacitacion` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_capacitacion')->nullable()` | `FK (capacitaciones.id_capacitacion), NULL` | Capacitación asociada (solo a partir de 3.º semestre)[cite: 3]. |
| `id_area_propedeutica` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_area_propedeutica')->nullable()` | `FK (areas_propedeuticas.id_area_propedeutica), NULL` | Área propedéutica asociada (solo en 5.º y 6.º semestre)[cite: 3]. |
| `clave` | `VARCHAR(25)` | `$table->string('clave', 25)` | `NOT NULL, UNIQUE` | Clave oficial de la asignatura ante DGB. |
| `nombre` | `VARCHAR(120)` | `$table->string('nombre', 120)` | `NOT NULL` | Nombre oficial de la materia. |
| `tipo_materia` | `VARCHAR(20)` | `$table->string('tipo_materia', 20)` | `NOT NULL, CHECK IN (...)` | Clasificación (`Basica`, `Paraescolar`, `Capacitacion`, `Propedeutica`)[cite: 3]. |
| `horas_semana` | `TINYINT UNSIGNED` | `$table->unsignedTinyInteger('horas_semana')` | `NOT NULL` | Carga horaria semanal asignada[cite: 3]. |
| `descripcion` | `TEXT` | `$table->text('descripcion')->nullable()` | `NULL` | Descripción general de la asignatura[cite: 3]. |
| `objetivo` | `TEXT` | `$table->text('objetivo')->nullable()` | `NULL` | Objetivo general de aprendizaje[cite: 3]. |
| `programa_pdf_ruta` | `VARCHAR(255)` | `$table->string('programa_pdf_ruta', 255)->nullable()` | `NULL` | Ruta al documento PDF del programa de estudios[cite: 3]. |
| `is_active` | `TINYINT(1)` | `$table->boolean('is_active')->default(true)` | `NOT NULL, DEFAULT 1` | Estado de vigencia de la asignatura. |

---

## 4. Módulo de Grupos, Cargas Horarias y Evaluación

### Tabla: `grupos`
Secciones escolares creadas por periodo académico y semestre (`$timestamps = false`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_grupo` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_grupo')` | `PK, AUTO_INCREMENT` | Identificador único del grupo. |
| `id_periodo` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_periodo')` | `FK (periodos_academicos.id_periodo), NOT NULL` | Periodo académico en el que opera el grupo[cite: 3]. |
| `id_semestre` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_semestre')` | `FK (semestres.id_semestre), NOT NULL` | Semestre al que corresponde el grupo[cite: 3]. |
| `nombre` | `VARCHAR(15)` | `$table->string('nombre', 15)` | `NOT NULL, UNIQUE (id_periodo, nombre)` | Nomenclatura del grupo (ej. `1A`, `4D`, `6B`)[cite: 3]. |
| `cupo_maximo` | `TINYINT UNSIGNED` | `$table->unsignedTinyInteger('cupo_maximo')->default(45)` | `NOT NULL, DEFAULT 45` | Capacidad máxima de estudiantes en el grupo. |

### Tabla: `inscripciones_grupo`
Tabla pivote ($M:N$) que vincula a los alumnos con sus grupos por periodo (`$timestamps = false`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_inscripcion` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_inscripcion')` | `PK, AUTO_INCREMENT` | Identificador único de la inscripción al grupo. |
| `id_alumno` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_alumno')` | `FK (alumnos.id_alumno), NOT NULL` | Estudiante inscrito[cite: 3]. |
| `id_grupo` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_grupo')` | `FK (grupos.id_grupo), NOT NULL, UNIQUE (id_alumno, id_grupo)` | Grupo asignado[cite: 3]. |
| `fecha_inscripcion` | `DATE` | `$table->date('fecha_inscripcion')` | `NOT NULL` | Fecha en la que el administrador asignó al alumno. |
| `estatus` | `VARCHAR(15)` | `$table->string('estatus', 15)->default('Inscrito')` | `NOT NULL, DEFAULT 'Inscrito'` | Estado de permanencia del alumno dentro del grupo (`Inscrito`, `Baja`). |

### Tabla: `clases`
Asignación operativa de una materia y un docente a un grupo en un periodo activo (`$timestamps = true`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_clase` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_clase')` | `PK, AUTO_INCREMENT` | Identificador único de la clase. |
| `id_materia` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_materia')` | `FK (materias.id_materia), NOT NULL` | Asignatura que se imparte[cite: 3]. |
| `id_docente` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_docente')` | `FK (docentes.id_docente), NOT NULL` | Docente titular asignado[cite: 3]. |
| `id_grupo` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_grupo')` | `FK (grupos.id_grupo), NOT NULL, UNIQUE (id_materia, id_grupo, id_periodo)` | Grupo que recibe la clase[cite: 3]. |
| `id_periodo` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_periodo')` | `FK (periodos_academicos.id_periodo), NOT NULL` | Periodo académico vigente[cite: 3]. |
| `is_active` | `TINYINT(1)` | `$table->boolean('is_active')->default(true)` | `NOT NULL, DEFAULT 1` | Estado operativo de la clase. |
| `created_at` / `updated_at` | `TIMESTAMP` | `$table->timestamps()` | `NULL` | Marcas de tiempo gestionadas por Eloquent. |

### Tabla: `horarios`
Bloques semanales de horario asignados a cada clase (`$timestamps = false`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_horario` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_horario')` | `PK, AUTO_INCREMENT` | Identificador único del bloque horario. |
| `id_clase` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_clase')` | `FK (clases.id_clase), NOT NULL` | Clase a la que pertenece el bloque horario[cite: 3]. |
| `dia_semana` | `VARCHAR(15)` | `$table->string('dia_semana', 15)` | `NOT NULL, CHECK IN (...)` | Día de la semana (`Lunes`, `Martes`, `Miercoles`, `Jueves`, `Viernes`)[cite: 3]. |
| `hora_inicio` | `TIME` | `$table->time('hora_inicio')` | `NOT NULL` | Hora de inicio del bloque (turno vespertino)[cite: 3]. |
| `hora_fin` | `TIME` | `$table->time('hora_fin')` | `NOT NULL, CHECK (hora_fin > hora_inicio)` | Hora de término del bloque[cite: 3]. |
| `aula` | `VARCHAR(30)` | `$table->string('aula', 30)->nullable()` | `NULL` | Aula o laboratorio asignado (opcional). |

### Tabla: `criterios_evaluacion`
Rubros y porcentajes definidos por el docente para cada clase y parcial (`$timestamps = false`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_criterio` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_criterio')` | `PK, AUTO_INCREMENT` | Identificador único del criterio de evaluación. |
| `id_clase` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_clase')` | `FK (clases.id_clase), NOT NULL` | Clase evaluada[cite: 3]. |
| `parcial` | `TINYINT UNSIGNED` | `$table->unsignedTinyInteger('parcial')` | `NOT NULL, CHECK (parcial IN (1,2,3))` | Número de parcial (`1`, `2` o `3`)[cite: 3]. |
| `nombre_rubro` | `VARCHAR(60)` | `$table->string('nombre_rubro', 60)` | `NOT NULL` | Nombre del rubro (`Examen`, `Tareas`, `Actividades`, `Proyectos`, `Apuntes`, `Participación`)[cite: 3]. |
| `porcentaje` | `DECIMAL(5,2)` | `$table->decimal('porcentaje', 5, 2)` | `NOT NULL` | Ponderación porcentual del rubro (suma por clase y parcial = `100.00`)[cite: 3]. |

### Tabla: `calificaciones`
Puntajes obtenidos por cada alumno en cada criterio de evaluación (`$timestamps = true`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_calificacion` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_calificacion')` | `PK, AUTO_INCREMENT` | Identificador único del registro de calificación. |
| `id_criterio` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_criterio')` | `FK (criterios_evaluacion.id_criterio), NOT NULL` | Rubro evaluado[cite: 3]. |
| `id_alumno` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_alumno')` | `FK (alumnos.id_alumno), NOT NULL, UNIQUE (id_criterio, id_alumno)` | Alumno evaluado[cite: 3]. |
| `puntaje_obtenido` | `DECIMAL(5,2)` | `$table->decimal('puntaje_obtenido', 5, 2)` | `NOT NULL, CHECK (puntaje_obtenido BETWEEN 0 AND 10)` | Calificación obtenida en el rubro (escala `0.00` a `10.00`)[cite: 3]. |
| `created_at` / `updated_at` | `TIMESTAMP` | `$table->timestamps()` | `NULL` | Fecha y hora de captura y última modificación. |

---

## 5. Módulo de Gestión de Contenido Web (CMS)

### Tabla: `noticias`
Avisos y comunicados oficiales publicados en el portal web institucional (`$timestamps = true`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_noticia` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_noticia')` | `PK, AUTO_INCREMENT` | Identificador único del aviso o noticia. |
| `id_administrador` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_administrador')` | `FK (administradores.id_administrador), NOT NULL` | Administrador que publicó o gestionó el aviso[cite: 3]. |
| `titulo` | `VARCHAR(160)` | `$table->string('titulo', 160)` | `NOT NULL` | Encabezado principal de la noticia. |
| `contenido` | `TEXT` | `$table->text('contenido')` | `NOT NULL` | Cuerpo completo del comunicado. |
| `imagen_portada_ruta` | `VARCHAR(255)` | `$table->string('imagen_portada_ruta', 255)->nullable()` | `NULL` | Ruta pública (`storage/noticias/...`) a la imagen ilustrativa. |
| `fecha_publicacion` | `DATETIME` | `$table->dateTime('fecha_publicacion')->useCurrent()` | `NOT NULL` | Fecha y hora de publicación en el portal. |
| `is_active` | `TINYINT(1)` | `$table->boolean('is_active')->default(true)` | `NOT NULL, DEFAULT 1` | Visibilidad pública (`1` = Publicado, `0` = Inhabilitado)[cite: 3]. |
| `created_at` / `updated_at` | `TIMESTAMP` | `$table->timestamps()` | `NULL` | Marcas de tiempo gestionadas por Eloquent. |

### Tabla: `documentos`
Formatos institucionales y justificantes descargables (`$timestamps = true`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_documento` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_documento')` | `PK, AUTO_INCREMENT` | Identificador único del documento descargable. |
| `id_administrador` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_administrador')` | `FK (administradores.id_administrador), NOT NULL` | Administrador responsable de subir el archivo[cite: 3]. |
| `titulo` | `VARCHAR(150)` | `$table->string('titulo', 150)` | `NOT NULL` | Nombre público del formato o documento. |
| `categoria` | `VARCHAR(60)` | `$table->string('categoria', 60)` | `NOT NULL` | Clasificación (`Justificantes`, `Formatos DGB`, `Reglamentos`, `Convocatorias`)[cite: 3]. |
| `archivo_ruta` | `VARCHAR(255)` | `$table->string('archivo_ruta', 255)` | `NOT NULL` | Ruta al archivo PDF/DOCX alojado en `storage/app/public`. |
| `fecha_subida` | `DATETIME` | `$table->dateTime('fecha_subida')->useCurrent()` | `NOT NULL` | Fecha y hora de carga del documento. |
| `is_active` | `TINYINT(1)` | `$table->boolean('is_active')->default(true)` | `NOT NULL, DEFAULT 1` | Visibilidad pública (`1` = Disponible, `0` = Inhabilitado)[cite: 3]. |
| `created_at` / `updated_at` | `TIMESTAMP` | `$table->timestamps()` | `NULL` | Marcas de tiempo gestionadas por Eloquent. |

### Tabla: `reportes_financieros`
Estados financieros mensuales publicados para transparencia institucional (`$timestamps = true`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_reporte` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_reporte')` | `PK, AUTO_INCREMENT` | Identificador único del reporte financiero. |
| `id_administrador` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_administrador')` | `FK (administradores.id_administrador), NOT NULL` | Administrador que publicó el estado financiero[cite: 3]. |
| `titulo` | `VARCHAR(150)` | `$table->string('titulo', 150)` | `NOT NULL` | Título descriptivo del reporte mensual. |
| `mes` | `TINYINT UNSIGNED` | `$table->unsignedTinyInteger('mes')` | `NOT NULL, CHECK (mes BETWEEN 1 AND 12)` | Mes reportado (`1` a `12`)[cite: 3]. |
| `anio` | `YEAR` | `$table->year('anio')` | `NOT NULL, UNIQUE (mes, anio)` | Año fiscal del reporte. |
| `archivo_pdf_ruta` | `VARCHAR(255)` | `$table->string('archivo_pdf_ruta', 255)` | `NOT NULL` | Ruta al estado financiero en formato PDF. |
| `fecha_publicacion` | `DATETIME` | `$table->dateTime('fecha_publicacion')->useCurrent()` | `NOT NULL` | Fecha y hora de publicación. |
| `is_active` | `TINYINT(1)` | `$table->boolean('is_active')->default(true)` | `NOT NULL, DEFAULT 1` | Visibilidad pública (`1` = Visible, `0` = Inhabilitado)[cite: 3]. |
| `created_at` / `updated_at` | `TIMESTAMP` | `$table->timestamps()` | `NULL` | Marcas de tiempo gestionadas por Eloquent. |

### Tabla: `imagenes_galeria`
Fotografías de actividades y eventos escolares en la galería del portal (`$timestamps = true`)[cite: 3].

| Columna | Tipo en MySQL | Método Laravel Migration | Restricciones | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `id_imagen` | `BIGINT UNSIGNED` | `$table->bigIncrements('id_imagen')` | `PK, AUTO_INCREMENT` | Identificador único de la fotografía. |
| `id_administrador` | `BIGINT UNSIGNED` | `$table->unsignedBigInteger('id_administrador')` | `FK (administradores.id_administrador), NOT NULL` | Administrador que gestionó la imagen[cite: 3]. |
| `titulo` | `VARCHAR(120)` | `$table->string('titulo', 120)` | `NOT NULL` | Título o pie de foto principal. |
| `descripcion` | `VARCHAR(255)` | `$table->string('descripcion', 255)->nullable()` | `NULL` | Breve descripción del evento capturado. |
| `imagen_ruta` | `VARCHAR(255)` | `$table->string('imagen_ruta', 255)` | `NOT NULL` | Ruta al archivo de imagen optimizado para web. |
| `fecha_subida` | `DATETIME` | `$table->dateTime('fecha_subida')->useCurrent()` | `NOT NULL` | Fecha y hora de carga en la galería. |
| `is_active` | `TINYINT(1)` | `$table->boolean('is_active')->default(true)` | `NOT NULL, DEFAULT 1` | Visibilidad en el portal (`1` = Publicada, `0` = Inhabilitada)[cite: 3]. |
| `created_at` / `updated_at` | `TIMESTAMP` | `$table->timestamps()` | `NULL` | Marcas de tiempo gestionadas por Eloquent. |