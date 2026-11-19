# Wiki — Sistema Web Administrativo Escolar (EBA "Lic. Antonio María de Rivera")

Documentación técnica oficial del **Sistema Web de Gestión Académica y Portal Institucional** de la **Escuela de Bachilleres "Lic. Antonio María de Rivera" (Turno Vespertino)**. Aquí se concentra el análisis de requerimientos, las reglas de negocio, el modelado conceptual y lógico de la base de datos en **MySQL 8.0** y las convenciones para **Laravel**.

> [!NOTE]
> Si buscas instrucciones de instalación local, ejecución de migraciones (`php artisan migrate`) o estructura de carpetas del código fuente, consulta el archivo **[README.md](https://github.com/Not-Abad/WebSystem/blob/main/README.md)** en la raíz del repositorio.

---

## 1. Propósito y Alcance del Sistema

La plataforma digitaliza y centraliza el control académico y la difusión institucional del plantel, automatizando la estructuración de grupos y horarios sin empalmes, la gestión transparente de criterios de evaluación por parcial, el seguimiento de calificaciones y emisión de boletas, así como la administración del contenido público del portal web.

### Equipo de Desarrollo

| Integrante | Usuario GitHub |
| :--- | :--- |
| **Abad Romero Jesús** | `Not-Abad` | 
| **Trujillo Miranda Ian Said** | `SopaDePixel-dev` | 
| **Ramírez Bautista Axel Gerardo** | `A-G-R-B` | 

### Roles y Módulos Funcionales

| Rol | Módulos Habilitados | Responsabilidades Principales |
| :--- | :--- | :--- |
| **SuperUsuario** | Control de Personal, Auditoría Exclusiva, Configuración Global | Suspensión/activación de cuentas de `Administrador` y `Docente`, y acceso exclusivo para consultar, filtrar y exportar la bitácora de auditoría. |
| **Administrador** | Alumnos, Tutores, Grupos, Clases, Horarios, Catálogos, CMS | Gestión de planes de estudio, materias, grupos, asignación de cargas horarias sin solapamientos, alta/baja de alumnos y publicación de contenido en el portal web. |
| **Docente** | Criterios de Evaluación, Captura de Calificaciones, Horarios | Definición de ponderaciones por parcial (`100 %`), captura de calificaciones por rubro y consulta de su carga horaria asignada. |
| **Alumno** | Expediente Académico, Criterios, Calificaciones, Boletas | Consulta de horarios, criterios de evaluación por materia, calificaciones desglosadas por parcial y descarga de boletas semestrales. |
| **Tutor** | Seguimiento Académico del Tutorado, Boletas | Consulta del desempeño académico, estatus escolar y boletas de evaluación de los alumnos bajo su tutela. |

---

## 2. Arquitectura y Stack Tecnológico

El sistema implementa una arquitectura web MVC en **Laravel** respaldada por **MySQL 8.0** mediante el driver `mysql` y **Eloquent ORM**:

```mermaid
flowchart LR
    WEB[Vistas Blade / HTML5 + CSS3 + JS] --> CTRL[Controladores y FormRequests / Laravel]
    CTRL --> ELOQ[Modelos Eloquent ORM]
    ELOQ --> DB[(MySQL 8.0 / Driver mysql)]
```

* **Frontend / Vistas:** Blade, HTML5, CSS3, JavaScript.
* **Backend / Framework:** PHP + Laravel (Controladores, *Middleware* por rol, *FormRequests* y *Migrations*).
* **Motor de Base de Datos:** MySQL 8.0 (`ENGINE=InnoDB`, `CHARSET=utf8mb4`, `COLLATE=utf8mb4_unicode_ci`, conexión `.env` con `DB_CONNECTION=mysql`).
* **Control de Versiones:** Git + GitHub mediante *Issues*, ramas por funcionalidad y *Pull Requests*.

---

## 3. Índice de Documentación de Base de Datos

* **[BD-01. Análisis de Requerimientos](BD-01-Analisis-de-Requerimientos)** — Problemática del control académico manual, propósito, alcance y especificación narrativa de requerimientos por dominio.
* **[BD-02. Reglas de Negocio](BD-02-Reglas-de-Negocio)** — Restricciones del dominio escolar, reglas de especialidad por semestre, no solapamiento de horarios, ponderación al `100 %` y privilegios de auditoría.
* **[BD-03. Modelo Conceptual](BD-03-Modelo-Conceptual)** — Diagrama Entidad-Relación completo (integrando los módulos de usuarios, oferta educativa, horarios, evaluación y CMS) y definición de entidades[cite: 3, 4].
* **[BD-04. Modelo Lógico (Crow's Foot)](BD-04-Modelo-Logico-Crows-Foot)** — Esquema relacional normalizado en Tercera Forma Normal (3FN) adaptado a convenciones de migraciones de Laravel y políticas de integridad referencial en MySQL.
* **[BD-05. Diccionario de Datos](BD-05-Diccionario-de-Datos)** — Especificación física detallada en MySQL 8.0 (`BIGINT UNSIGNED`, `timestamps`, tipos y restricciones) para codificar las migraciones de Laravel.

---

## 4. Convenciones de Base de Datos y Laravel

1. **Migraciones como fuente de verdad:** Toda creación o alteración de tablas se versiona mediante archivos de migración de Laravel (`database/migrations/`), manteniendo sincronizado el diccionario de esta Wiki.
2. **Integridad histórica y auditoría:** Las cuentas de personal y alumnos no se eliminan físicamente (`DELETE`); se inhabilitan mediante `is_active = 0` o cambio de `id_estado_alumno`, registrando cada evento en `bitacora_auditoria`.
3. **Consistencia de llaves en MySQL InnoDB:** Todas las llaves primarias y foráneas utilizan `BIGINT UNSIGNED` (`bigIncrements` / `unsignedBigInteger`) para evitar errores de incompatibilidad de tipo (`errno 150` / `3780`) al crear restricciones `FOREIGN KEY` en MySQL.