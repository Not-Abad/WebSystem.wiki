# BD-04. Modelo Lógico (Notación Crow's Foot — MySQL 8.0 / Laravel)

Este modelo traduce el diagrama conceptual al esquema relacional normalizado hasta **Tercera Forma Normal (3FN)** optimizado para **MySQL 8.0 (`ENGINE=InnoDB`, `utf8mb4_unicode_ci`)** y las convenciones de **Laravel Eloquent** (`BIGINT UNSIGNED` en llaves primarias/foráneas y columnas `timestamps`).

---

## 1. Diagrama Lógico Crow's Foot

```mermaid
erDiagram
    ROLES ||--o{ USUARIOS : "id_rol"
    USUARIOS ||--o| ADMINISTRADORES : "id_usuario"
    USUARIOS ||--o| DOCENTES : "id_usuario"
    USUARIOS ||--o| ALUMNOS : "id_usuario"
    USUARIOS ||--o| TUTORES : "id_usuario"
    USUARIOS ||--o{ BITACORA_AUDITORIA : "id_usuario"

    PUESTOS_ADMINISTRATIVOS ||--o{ ADMINISTRADORES : "id_puesto"
    ADMINISTRADORES ||--o{ NOTICIAS : "id_administrador"
    ADMINISTRADORES ||--o{ DOCUMENTOS : "id_administrador"
    ADMINISTRADORES ||--o{ REPORTES_FINANCIEROS : "id_administrador"
    ADMINISTRADORES ||--o{ IMAGENES_GALERIA : "id_administrador"

    TUTORES ||--o{ ALUMNOS : "id_tutor"
    ESTADOS_ALUMNO ||--o{ ALUMNOS : "id_estado_alumno"
    PLANES_ESTUDIO ||--o{ ALUMNOS : "id_plan"
    SEMESTRES ||--o{ ALUMNOS : "id_semestre"
    CAPACITACIONES ||--o{ ALUMNOS : "id_capacitacion"
    AREAS_PROPEDEUTICAS ||--o{ ALUMNOS : "id_area_propedeutica"

    PLANES_ESTUDIO ||--o{ MATERIAS : "id_plan"
    SEMESTRES ||--o{ MATERIAS : "id_semestre"
    CAPACITACIONES ||--o{ MATERIAS : "id_capacitacion"
    AREAS_PROPEDEUTICAS ||--o{ MATERIAS : "id_area_propedeutica"
    CAPACITACIONES ||--o{ DOCENTES : "id_capacitacion"
    AREAS_PROPEDEUTICAS ||--o{ DOCENTES : "id_area_propedeutica"

    PERIODOS_ACADEMICOS ||--o{ GRUPOS : "id_periodo"
    SEMESTRES ||--o{ GRUPOS : "id_semestre"
    ALUMNOS ||--o{ INSCRIPCIONES_GRUPO : "id_alumno"
    GRUPOS ||--o{ INSCRIPCIONES_GRUPO : "id_grupo"

    MATERIAS ||--o{ CLASES : "id_materia"
    DOCENTES ||--o{ CLASES : "id_docente"
    GRUPOS ||--o{ CLASES : "id_grupo"
    PERIODOS_ACADEMICOS ||--o{ CLASES : "id_periodo"

    CLASES ||--|{ HORARIOS : "id_clase"
    CLASES ||--|{ CRITERIOS_EVALUACION : "id_clase"
    CRITERIOS_EVALUACION ||--o{ CALIFICACIONES : "id_criterio"
    ALUMNOS ||--o{ CALIFICACIONES : "id_alumno"

    ROLES {
        bigint id_rol PK
        varchar nombre UK
    }

    USUARIOS {
        bigint id_usuario PK
        bigint id_rol FK
        varchar username UK
        varchar password_hash
        tinyint is_active
        tinyint intentos_fallidos
        datetime bloqueado_hasta
        datetime ultimo_acceso
        varchar two_factor_hash
        timestamp created_at
        timestamp updated_at
    }

    PUESTOS_ADMINISTRATIVOS {
        bigint id_puesto PK
        varchar nombre UK
    }

    ADMINISTRADORES {
        bigint id_administrador PK
        bigint id_usuario FK
        bigint id_puesto FK
        varchar nombre
        varchar apellido_paterno
        varchar apellido_materno
        varchar matricula_rfc UK
        varchar correo_institucional UK
        tinyint is_active
        timestamp created_at
        timestamp updated_at
    }

    DOCENTES {
        bigint id_docente PK
        bigint id_usuario FK
        bigint id_capacitacion FK
        bigint id_area_propedeutica FK
        varchar nombre
        varchar apellido_paterno
        varchar apellido_materno
        varchar matricula_rfc UK
        varchar correo_institucional UK
        tinyint is_active
        timestamp created_at
        timestamp updated_at
    }

    TUTORES {
        bigint id_tutor PK
        bigint id_usuario FK
        varchar nombre
        varchar apellido_paterno
        varchar apellido_materno
        varchar telefono
        varchar correo UK
        varchar ine_ruta
        tinyint is_active
        timestamp created_at
        timestamp updated_at
    }

    ESTADOS_ALUMNO {
        bigint id_estado_alumno PK
        varchar nombre UK
    }

    PLANES_ESTUDIO {
        bigint id_plan PK
        varchar clave UK
        varchar nombre
        year anio_inicio
        tinyint is_active
    }

    SEMESTRES {
        bigint id_semestre PK
        tinyint numero_semestre UK
        varchar nombre
    }

    CAPACITACIONES {
        bigint id_capacitacion PK
        varchar nombre UK
        tinyint is_active
    }

    AREAS_PROPEDEUTICAS {
        bigint id_area_propedeutica PK
        varchar nombre UK
        tinyint is_active
    }

    ALUMNOS {
        bigint id_alumno PK
        bigint id_usuario FK
        bigint id_tutor FK
        bigint id_estado_alumno FK
        bigint id_plan FK
        bigint id_semestre FK
        bigint id_capacitacion FK
        bigint id_area_propedeutica FK
        varchar matricula UK
        varchar nombre
        varchar apellido_paterno
        varchar apellido_materno
        char curp UK
        varchar acta_nacimiento_ruta
        varchar boleta_secundaria_ruta
        varchar correo UK
        decimal promedio_general
        timestamp created_at
        timestamp updated_at
    }

    PERIODOS_ACADEMICOS {
        bigint id_periodo PK
        varchar clave UK
        date fecha_inicio
        date fecha_fin
        tinyint is_active
    }

    MATERIAS {
        bigint id_materia PK
        bigint id_plan FK
        bigint id_semestre FK
        bigint id_capacitacion FK
        bigint id_area_propedeutica FK
        varchar clave UK
        varchar nombre
        varchar tipo_materia
        tinyint horas_semana
        text descripcion
        text objetivo
        varchar programa_pdf_ruta
        tinyint is_active
    }

    GRUPOS {
        bigint id_grupo PK
        bigint id_periodo FK
        bigint id_semestre FK
        varchar nombre
        tinyint cupo_maximo
    }

    INSCRIPCIONES_GRUPO {
        bigint id_inscripcion PK
        bigint id_alumno FK
        bigint id_grupo FK
        date fecha_inscripcion
        varchar estatus
    }

    CLASES {
        bigint id_clase PK
        bigint id_materia FK
        bigint id_docente FK
        bigint id_grupo FK
        bigint id_periodo FK
        tinyint is_active
        timestamp created_at
        timestamp updated_at
    }

    HORARIOS {
        bigint id_horario PK
        bigint id_clase FK
        varchar dia_semana
        time hora_inicio
        time hora_fin
        varchar aula
    }

    CRITERIOS_EVALUACION {
        bigint id_criterio PK
        bigint id_clase FK
        tinyint parcial
        varchar nombre_rubro
        decimal porcentaje
    }

    CALIFICACIONES {
        bigint id_calificacion PK
        bigint id_criterio FK
        bigint id_alumno FK
        decimal puntaje_obtenido
        timestamp created_at
        timestamp updated_at
    }

    NOTICIAS {
        bigint id_noticia PK
        bigint id_administrador FK
        varchar titulo
        text contenido
        varchar imagen_portada_ruta
        datetime fecha_publicacion
        tinyint is_active
        timestamp created_at
        timestamp updated_at
    }

    DOCUMENTOS {
        bigint id_documento PK
        bigint id_administrador FK
        varchar titulo
        varchar categoria
        varchar archivo_ruta
        datetime fecha_subida
        tinyint is_active
        timestamp created_at
        timestamp updated_at
    }

    REPORTES_FINANCIEROS {
        bigint id_reporte PK
        bigint id_administrador FK
        varchar titulo
        tinyint mes
        year anio
        varchar archivo_pdf_ruta
        datetime fecha_publicacion
        tinyint is_active
        timestamp created_at
        timestamp updated_at
    }

    IMAGENES_GALERIA {
        bigint id_imagen PK
        bigint id_administrador FK
        varchar titulo
        varchar descripcion
        varchar imagen_ruta
        datetime fecha_subida
        tinyint is_active
        timestamp created_at
        timestamp updated_at
    }

    BITACORA_AUDITORIA {
        bigint id_bitacora PK
        bigint id_usuario FK
        varchar tabla_afectada
        bigint id_registro_afectado
        varchar accion
        text descripcion
        varchar ip_origen
        timestamp created_at
    }
```

---

## 2. Decisiones de Normalización y Adaptación a MySQL + Laravel

1. **Primera Forma Normal (1FN — Atomicidad):**
   * Todos los nombres de actores (`administradores`, `docentes`, `alumnos`, `tutores`) se separan en `nombre`, `apellido_paterno` y `apellido_materno`.
   * Los bloques de horario de una clase se almacenan como registros atómicos en `horarios` para validar cruces temporales mediante el *Query Builder* de Laravel.
2. **Segunda Forma Normal (2FN — Dependencia funcional completa):**
   * La relación muchos a muchos entre `alumnos` y `grupos` se descompone en `inscripciones_grupo` con índice único compuesto `UNIQUE (id_alumno, id_grupo)`.
   * En `calificaciones`, cada puntaje depende funcionalmente del par `(id_criterio, id_alumno)` (`UNIQUE (id_criterio, id_alumno)`).
3. **Tercera Forma Normal (3FN — Eliminación de dependencias transitivas):**
   * Los catálogos (`estados_alumno`, `puestos_administrativos`, `capacitaciones`, `areas_propedeuticas`, `planes_estudio` y `semestres`) se desacoplan en tablas independientes para evitar anomalías de actualización.
4. **Convenciones específicas de MySQL 8.0 + Laravel:**
   * **Llaves `BIGINT UNSIGNED`:** Todas las llaves primarias (`$table->bigIncrements('id_...')`) y foráneas (`$table->unsignedBigInteger('id_...')`) usan enteros largos sin signo de 64 bits para mantener compatibilidad estricta con el motor InnoDB de MySQL y los métodos estándar de migraciones de Laravel.
   * **`VARCHAR` + restricciones `CHECK` nativas de MySQL 8.0:** En lugar de columnas `ENUM` rígidas (que complican alteraciones de esquema con `Schema::table`), las columnas de dominio acotado (`tipo_materia`, `dia_semana`, `estatus`) se definen como `VARCHAR` acompañadas de restricciones `CHECK` (soportadas nativamente a partir de MySQL 8.0.16) y se mapean en Eloquent mediante *PHP Backed Enums* (`casts()`).
   * **Marcas de tiempo Eloquent (`timestamps`):** Las entidades transaccionales y de actores incluyen `created_at` y `updated_at` gestionadas automáticamente por Eloquent.

---

## 3. Políticas de Integridad Referencial (`ON UPDATE` / `ON DELETE`)

| Relación (Padre → Hijo) | `ON UPDATE` | `ON DELETE` | Justificación Técnica |
| :--- | :---: | :---: | :--- |
| `roles` → `usuarios` | `CASCADE` | `RESTRICT` | Impide eliminar un rol mientras existan usuarios vinculados. |
| `usuarios` → perfiles (`alumnos`, `docentes`, `administradores`, `tutores`) | `CASCADE` | `RESTRICT` | Protege el expediente académico y laboral; obliga a usar baja lógica (`is_active = 0`). |
| `usuarios` → `bitacora_auditoria` | `CASCADE` | `RESTRICT` | Garantiza que los registros de auditoría nunca queden huérfanos ni se pierdan al inhabilitar cuentas. |
| `tutores` / `estados_alumno` / `semestres` / `planes_estudio` → `alumnos` | `CASCADE` | `RESTRICT` | Impide borrar catálogos o tutores que tengan estudiantes asociados. |
| `materias` / `docentes` / `grupos` / `periodos_academicos` → `clases` | `CASCADE` | `RESTRICT` | Evita eliminar una materia, docente o grupo si ya tiene clases asignadas. |
| `clases` → `horarios` | `CASCADE` | `CASCADE` | Si se elimina una clase recién creada sin historial, sus bloques horarios asociados se limpian automáticamente. |
| `clases` → `criterios_evaluacion` | `CASCADE` | `RESTRICT` | Impide eliminar una clase si ya tiene criterios y calificaciones capturadas. |
| `criterios_evaluacion` / `alumnos` → `calificaciones` | `CASCADE` | `RESTRICT` | Protege la integridad de las calificaciones oficiales y boletas emitidas. |
| `administradores` → tablas CMS (`noticias`, `documentos`, `reportes_financieros`, `imagenes_galeria`) | `CASCADE` | `RESTRICT` | Conserva la autoría de las publicaciones institucionales aunque el administrador cause baja lógica. |