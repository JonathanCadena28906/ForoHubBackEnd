# Diagrama de Base de Datos - ForoHub Backend

## Estructura de la Base de Datos

Este proyecto implementa una base de datos relacional para gestionar un foro de discusión. El enfoque principal está en la tabla **TOPICOS**, pero incluye tablas relacionadas para mantener la integridad referencial.

---

## Diagrama Entidad-Relación

```
┌─────────────────────┐
│      USUARIOS       │
├─────────────────────┤
│ id (PK)            │
│ nombre             │
│ email (UNIQUE)     │
│ contrasena         │
│ activo             │
└─────────────────────┘
         │
         │ 1
         │
         │
         │ N
         ▼
┌─────────────────────┐        N ┌─────────────────────┐
│      TOPICOS        │◄──────────│      CURSOS         │
├─────────────────────┤         1 ├─────────────────────┤
│ id (PK)            │           │ id (PK)            │
│ titulo             │           │ nombre             │
│ mensaje            │           │ categoria          │
│ fecha_creacion     │           │ activo             │
│ status             │           └─────────────────────┘
│ autor_id (FK)      │
│ curso_id (FK)      │
│ UNIQUE(titulo,     │
│        mensaje)    │
└─────────────────────┘
```

---

## Descripción de las Tablas

### 1. TOPICOS (Tabla Principal - Enfoque del Challenge)

La tabla **topicos** es el núcleo de la aplicación y almacena toda la información relacionada con las preguntas/tópicos del foro.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | BIGINT (PK, AUTO_INCREMENT) | Identificador único del tópico |
| `titulo` | VARCHAR(255) | Título del tópico |
| `mensaje` | TEXT | Contenido/descripción del tópico |
| `fecha_creacion` | DATETIME | Fecha y hora de creación |
| `status` | VARCHAR(50) | Estado del tópico (ENUM) |
| `autor_id` | BIGINT (FK) | Referencia al usuario autor |
| `curso_id` | BIGINT (FK) | Referencia al curso relacionado |

**Restricciones:**
- `UNIQUE(titulo, mensaje)`: Evita tópicos duplicados con el mismo título y mensaje
- `FK autor_id → usuarios.id`: Cada tópico debe tener un autor válido
- `FK curso_id → cursos.id`: Cada tópico debe estar asociado a un curso

**Estados del Tópico (StatusTopico):**
- `NO_RESPONDIDO`: El tópico aún no tiene respuestas
- `NO_SOLUCIONADO`: Tiene respuestas pero no está resuelto
- `SOLUCIONADO`: La pregunta fue respondida satisfactoriamente
- `CERRADO`: El tópico está cerrado y no acepta más respuestas

---

### 2. USUARIOS

Almacena la información de los usuarios del foro (autores de tópicos).

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | BIGINT (PK, AUTO_INCREMENT) | Identificador único del usuario |
| `nombre` | VARCHAR(100) | Nombre completo del usuario |
| `email` | VARCHAR(100) UNIQUE | Correo electrónico (único) |
| `contrasena` | VARCHAR(255) | Contraseña encriptada |
| `activo` | BOOLEAN | Estado del usuario (activo/inactivo) |

**Restricciones:**
- `UNIQUE(email)`: No puede haber dos usuarios con el mismo email

---

### 3. CURSOS

Almacena los cursos disponibles en la plataforma.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | BIGINT (PK, AUTO_INCREMENT) | Identificador único del curso |
| `nombre` | VARCHAR(100) | Nombre del curso |
| `categoria` | VARCHAR(100) | Categoría del curso (ej: Backend, Frontend) |
| `activo` | BOOLEAN | Estado del curso (activo/inactivo) |

---

## Relaciones

1. **Usuario → Tópico** (Uno a Muchos)
   - Un usuario puede crear múltiples tópicos
   - Cada tópico tiene exactamente un autor

2. **Curso → Tópico** (Uno a Muchos)
   - Un curso puede tener múltiples tópicos
   - Cada tópico está asociado a un curso específico

---

## Migración de Base de Datos

La estructura de la base de datos se crea automáticamente mediante **Flyway** al iniciar la aplicación.

**Archivo de migración:** `V1__create-tables-usuarios-cursos-topicos.sql`

Para ejecutar las migraciones manualmente:
```bash
mvn flyway:migrate
```

---

## Entidades JPA

Las entidades Java correspondientes están ubicadas en:

- `Challenge.ForoHubBackEnd.domain.topico.Topico`
- `Challenge.ForoHubBackEnd.domain.usuario.Usuario`
- `Challenge.ForoHubBackEnd.domain.curso.Curso`
- `Challenge.ForoHubBackEnd.domain.topico.StatusTopico` (Enum)

---

## Notas Importantes

✅ **Enfoque Principal:** La tabla `topicos` es el centro del challenge
✅ **Integridad Referencial:** Se mantiene mediante claves foráneas
✅ **Validación de Duplicados:** Constraint UNIQUE evita tópicos repetidos
✅ **Soft Delete:** Uso del campo `activo` para usuarios y cursos
✅ **Fechas:** Se usa `LocalDateTime` para fecha_creacion
✅ **ORM:** JPA/Hibernate para el mapeo objeto-relacional

---

