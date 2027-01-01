# Medical Journal System (JWT)

A REST API for a patient register, secured with JSON Web Tokens and role-based access.

| Role | Access |
| --- | --- |
| `ADMIN` (doctor) | Create, read, update and delete patients |
| `USER` | Read all patients |

The database also has a medical records table with sample data, but there are no endpoints for records yet.

Built with Java 21, Spring Boot 4, Spring Security, Spring Data JPA, jjwt and MySQL.

## Running

You need JDK 21 or newer and a running MySQL 8 server. The repository holds no database or token settings, so set them as environment variables:

```sh
export SPRING_DATASOURCE_URL='jdbc:mysql://localhost:3306/journal?createDatabaseIfNotExist=true'
export SPRING_DATASOURCE_USERNAME=root
export SPRING_DATASOURCE_PASSWORD=your-password
export SPRING_SQL_INIT_MODE=always
export JWT_SECRET="$(openssl rand -base64 32)"

./mvnw spring-boot:run
```

The API starts on http://localhost:8080.

> **Warning:** `SPRING_SQL_INIT_MODE=always` runs `schema.sql` and `data.sql` at every start, which **drops and recreates the tables**. Use a database made for this project.

## Test users

| Username | Password | Role |
| --- | --- | --- |
| `dr.svensson` | `1234` | `ADMIN` |
| `anna.andersson` | `1234` | `USER` |

## Using the API

Log in, then send the token with each request. Tokens are valid for one hour.

```sh
curl -X POST http://localhost:8080/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"dr.svensson","password":"1234"}'
# {"accessToken":"..."}

curl http://localhost:8080/api/admin/patients \
  -H 'Authorization: Bearer <accessToken>'
```

| Method | Path | Access |
| --- | --- | --- |
| `GET` | `/`, `/public/test` | Anyone |
| `POST` | `/auth/login` | Anyone |
| `GET` | `/api/user/patients`, `/api/user/patients/{id}` | `USER`, `ADMIN` |
| `GET`, `POST` | `/api/admin/patients` | `ADMIN` |
| `GET`, `PUT`, `DELETE` | `/api/admin/patients/{id}` | `ADMIN` |

A new patient needs all of these fields:

```json
{
  "firstName": "Test",
  "lastName": "Person",
  "personalNumber": "200001011234",
  "phoneNumber": "0700000000",
  "email": "test@example.com",
  "address": "Testgatan 1"
}
```

## Error responses

| Status | When |
| --- | --- |
| `400` | Invalid input |
| `401` | Missing, invalid or expired token, or wrong username or password |
| `403` | The role does not allow the request |
| `409` | Duplicate personal number |

## Known limitations

- An unknown patient ID returns `500`.
