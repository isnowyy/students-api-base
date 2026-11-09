# students-api-base — CRUD de estudiantes con Spring Data JPA

**Entrega:** Nicolás Naranjo

CRUD de estudiantes con **Spring Boot**, **Spring Data JPA** y **MySQL** (guía 02-01 «Estudiantes
JPA»). Es el punto de partida del Módulo 03 (DTO y estructura de controladores).

Tres capas con la capa de negocio **desacoplada**: el controlador conoce la interfaz
`StudentService` y Spring le entrega `StudentServiceImpl`.

```text
@RestController ─▶ StudentService ─▶ StudentServiceImpl ─▶ StudentJpaRepository ─▶ Hibernate ─▶ MySQL
 HTTP / JSON       (interfaz)        @Service · reglas      Spring Data lo genera    genera el SQL   la base
```

## Tecnologías

- Java 21 (compila también con versiones superiores; probado con JDK 26)
- Spring Boot 4.1.2 con Maven (Maven Wrapper incluido)
- Spring Web, Spring Data JPA, Validation y MySQL Driver
- MySQL 8 o superior (probado con MySQL 9.7)

## Cómo ejecutarlo

```bash
./mvnw spring-boot:run
```

En Windows: `mvnw.cmd spring-boot:run`. La API queda en `http://localhost:8080`.

La base `academia` **se crea sola** (`createDatabaseIfNotExist=true`). Por defecto la conexión usa
los valores de la guía (`localhost:3306`, `root`/`root`). Si tu MySQL usa otros, se cambian con
variables de entorno, sin tocar el código ni subir la clave:

| Variable | Valor por defecto |
|---|---|
| `DB_URL` | `jdbc:mysql://localhost:3306/academia?createDatabaseIfNotExist=true` |
| `DB_USER` | `root` |
| `DB_PASSWORD` | `root` |

```bash
DB_PASSWORD='tu-clave' ./mvnw spring-boot:run
```

> ⚠️ `ddl-auto=create` borra y recrea la tabla en cada arranque (sirve para el taller, no para producción).

## Estructura

```text
src/main/java/com/academy
├── AcademyApplication.java
├── presentation
│   └── controller
│       └── StudentController.java        (@RestController, inyecta la interfaz StudentService)
├── business
│   ├── service
│   │   └── StudentService.java           (interfaz: el contrato)
│   └── impl
│       └── StudentServiceImpl.java       (@Service, @Transactional: las reglas)
└── persistence
    ├── entity
    │   ├── StudentStatus.java            (enum ACTIVE / INACTIVE)
    │   └── StudentEntity.java            (@Entity + validaciones)
    └── repository
        └── StudentJpaRepository.java     (JpaRepository + métodos derivados)
```

## Endpoints

| Método | Ruta | Respuesta |
|---|---|---|
| `GET` | `/api/students?name=&page=&size=` | `200` con un arreglo (filtra por nombre, paginado) |
| `GET` | `/api/students/{id}` | `200` · `404` |
| `GET` | `/api/students/by-email?email=` | `200` · `404` (sin distinguir mayúsculas) |
| `POST` | `/api/students` | `201` · `409` si el correo existe · `400` si los datos son inválidos |
| `PUT` | `/api/students/{id}` | `200` · `404` si no existe · `409` si el correo lo usa otro |
| `DELETE` | `/api/students/{id}` | `204` · `404` |

## Reglas del negocio (`StudentServiceImpl`)

| Regla | Dónde |
|---|---|
| El correo no puede repetirse, sin importar mayúsculas | `create` (`existsByEmailIgnoreCase`), `update` (`existsByEmailIgnoreCaseAndIdNot`) |
| El `id` que envíe el cliente se descarta al crear | `create` construye la entidad con `id = null` |
| Solo se reemplaza o borra lo que existe | `update`, `delete` (`existsById`) |

## Evidencia de las pruebas

Tabla que crea Hibernate (las validaciones también llegan al DDL: `check` de la edad y `varchar(100)`):

```text
Hibernate: create table student (age integer not null check ((age<=99) and (age>=16)), id bigint not null auto_increment, name varchar(100) not null, email varchar(255) not null, status enum ('ACTIVE','INACTIVE') not null, primary key (id))
Hibernate: alter table student add constraint UKfe0i52si7ybu0wjedj6motiim unique (email)
```

```bash
curl -i -X POST localhost:8080/api/students -H 'Content-Type: application/json' \
  -d '{"name":"Ana","age":20,"email":"ana@x.com","status":"ACTIVE"}'
curl -i "localhost:8080/api/students?name=an&page=0&size=5"
curl -i localhost:8080/api/students/1
curl -i -X PUT localhost:8080/api/students/1 -H 'Content-Type: application/json' \
  -d '{"name":"Ana M","age":21,"email":"ana@x.com","status":"INACTIVE"}'
curl -i -X DELETE localhost:8080/api/students/1
```

| Petición | Respuesta obtenida |
|---|---|
| `POST` con datos válidos | `201` · `{"id":1,"name":"Ana","age":20,"email":"ana@x.com","status":"ACTIVE"}` |
| `POST` con el mismo correo en mayúsculas (`ANA@x.com`) | `409` |
| `POST` con `name` de 1 letra, `age` 5 y correo inválido | `400` |
| `GET /api/students?name=an&page=0&size=5` | `200` · `[{"id":1,"name":"Ana",…}]` |
| `GET /api/students/1` | `200` |
| `GET /api/students/by-email?email=ANA@x.com` | `200` |
| `GET /api/students/99` | `404` |
| `PUT /api/students/1` con estado `INACTIVE` | `200` · `{"id":1,"name":"Ana M","age":21,"email":"ana@x.com","status":"INACTIVE"}` |
| `DELETE /api/students/1` (primera vez · segunda) | `204` · `404` |
| `PUT /api/students/99` | `404` |
| `PUT` de un estudiante con el correo de otro | `409` |
| `POST` con `"id":500` en el JSON | `201` con el `id` que asignó MySQL, no `500` |
