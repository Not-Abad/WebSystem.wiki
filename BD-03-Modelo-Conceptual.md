# BD-03. Modelo Conceptual (Entidad-Relación)

Este modelo conceptual completa y unifica todas las entidades derivadas del análisis de requerimientos de la **Escuela de Bachilleres "Lic. Antonio María de Rivera"**, integrando los módulos de **Seguridad y Usuarios**, **Oferta Educativa**, **Control Escolar y Horarios**, **Evaluación** y **Gestión de Contenido Web (CMS)** para su posterior implementación en **MySQL 8.0 + Laravel**[cite: 3, 4].

---

## 1. Diagrama Entidad-Relación Conceptual

```mermaid
erDiagram
    ROL ||--o{ USUARIO : "asigna permisos a"
    USUARIO ||--o| ADMINISTRADOR : "es perfil de"
    USUARIO ||--o| DOCENTE : "es perfil de"
    USUARIO ||--o| ALUMNO : "es perfil de"
    USUARIO ||--o| TUTOR : "es perfil de"
    USUARIO ||--o{ BITACORA_AUDITORIA : "genera eventos en"

    PUESTO_ADMINISTRATIVO ||--o{ ADMINISTRADOR : "clasifica a"
    ADMINISTRADOR ||--o{ NOTICIA : "publica"
    ADMINISTRADOR ||--o{ DOCUMENTO : "sube"
    ADMINISTRADOR ||--o{ REPORTE_FINANCIERO : "publica"
    ADMINISTRADOR ||--o{ IMAGEN_GALERIA : "gestiona"

    TUTOR ||--o{ ALUMNO : "representa a"
    ESTADO_ALUMNO ||--o{ ALUMNO : "determina estatus de"
    PLAN_ESTUDIOS ||--o{ ALUMNO : "rige trayectoria de"
    SEMESTRE ||--o{ ALUMNO : "ubica nivel de"
    CAPACITACION ||--o{ ALUMNO : "especializa (4to+)"
    AREA_PROPEDEUTICA ||--o{ ALUMNO : "orienta (5to+)"

    PLAN_ESTUDIOS ||--o{ MATERIA : "contiene"
    SEMESTRE ||--o{ MATERIA : "ubica"
    CAPACITACION ||--o{ MATERIA : "clasifica (3ro+)"
    AREA_PROPEDEUTICA ||--o{ MATERIA : "clasifica (5to+)"
    CAPACITACION ||--o{ DOCENTE : "afín a"
    AREA_PROPEDEUTICA ||--o{ DOCENTE : "afín a"

    PERIODO_ACADEMICO ||--o{ GRUPO : "organiza"
    SEMESTRE ||--o{ GRUPO : "corresponde a"
    ALUMNO }o--o{ GRUPO : "inscrito en"

    MATERIA ||--o{ CLASE : "impartida en"
    DOCENTE ||--o{ CLASE : "imparte"
    GRUPO ||--o{ CLASE : "recibe"
    PERIODO_ACADEMICO ||--o{ CLASE : "vigente en"

    CLASE ||--|{ HORARIO : "tiene bloques de"
    CLASE ||--|{ CRITERIO_EVALUACION : "define"
    CRITERIO_EVALUACION ||--o{ CALIFICACION : "evalúa mediante"
    ALUMNO ||--o{ CALIFICACION : "obtiene"
```

---

## 2. Definición Conceptual de Entidades

| Módulo | Entidad | Descripción Conceptual |
| :--- | :--- | :--- |
| **Seguridad y Roles** | **ROL** | Perfil de acceso (`SuperUsuario`, `Administrador`, `Docente`, `Alumno`, `Tutor`). |
| | **USUARIO** | Cuenta de autenticación con credenciales cifradas, control de intentos fallidos y 2FA. |
| | **BITACORA_AUDITORIA** | Registro inalterable de auditoría exclusivo para consulta del `SuperUsuario`. |
| **Actores Institucionales** | **PUESTO_ADMINISTRATIVO** | Catálogo de cargos administrativos (`secretaria`, `RRHH`, `subdirector`, `director`). |
| | **ADMINISTRADOR** | Personal administrativo encargado de la operación escolar y publicación en el CMS. |
| | **DOCENTE** | Profesor que imparte clases, define criterios de evaluación y captura calificaciones. |
| | **TUTOR** | Padre de familia o representante legal del alumno registrado ante la DGB. |
| | **ALUMNO** | Estudiante matriculado en el bachillerato con historial académico y expediente digital. |
| | **ESTADO_ALUMNO** | Situación escolar del alumno (`preinscrito`, `activo`, `baja temporal`, `baja definitiva`, `graduado`). |
| **Oferta Educativa** | **PLAN_ESTUDIOS** | Estructura curricular vigente para una o más generaciones de estudiantes. |
| | **SEMESTRE** | Nivel académico secuencial del `1.º` al `6.º` semestre. |
| | **PERIODO_ACADEMICO** | Ciclo escolar semestral (ej. `2026-A`, `2026-B`). |
| | **CAPACITACION** | Formación para el trabajo (`Informática`, `Turismo`, `Emprendimiento`, `Contabilidad`). |
| | **AREA_PROPEDEUTICA** | Área de preparación propedéutica para educación superior en 5.º y 6.º semestre. |
| | **MATERIA** | Asignatura básica, paraescolar, de capacitación o propedéutica con programa en PDF. |
| **Operación Escolar** | **GRUPO** | Sección escolar (ej. `1A`, `4D`, `6B`) que agrupa alumnos en un semestre y periodo. |
| | **CLASE** | Instancia operativa de una materia impartida por un docente a un grupo en un periodo. |
| | **HORARIO** | Bloque semanal (`día`, `hora_inicio`, `hora_fin`) asignado a una clase sin solapamientos. |
| **Evaluación** | **CRITERIO_EVALUACION** | Rubro ponderado por clase y parcial cuya suma totaliza el `100 %`. |
| | **CALIFICACION** | Puntaje obtenido por un alumno en cada criterio de evaluación de una clase. |
| **Portal Web (CMS)** | **NOTICIA** | Avisos y comunicados oficiales publicados en el portal web institucional. |
| | **DOCUMENTO** | Formatos, justificantes y archivos descargables para la comunidad escolar. |
| | **REPORTE_FINANCIERO** | Estados financieros mensuales publicados para transparencia institucional. |
| | **IMAGEN_GALERIA** | Fotografías de actividades escolares organizadas en la galería del portal. |