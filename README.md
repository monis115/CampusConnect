# CampusConnect · Backend API

CampusConnect coordinates admissions across nine staff and student roles. Agents can track applicants, submit telex details, request visa stamping and follow document returns.

[Companion frontend](https://github.com/monis115/CompusConnect) · [Dependencies](pom.xml)

## Local Docker sandbox

Run from the repository root with Docker Compose v2. This is a disposable development configuration. Use fictional records only.

```sh
docker compose -f compose.local.yaml up --build
```

The API listens on http://localhost:8080. Start the companion frontend separately. MySQL runs on an internal network with local-only credentials. Mail delivery, scheduled reports and cloud storage are outside the sandbox. The existing deployment Dockerfile is unchanged.

[View the entity relationship map](docs/database.md)

Stop with `docker compose -f compose.local.yaml down -v` to discard sandbox data.

## How the application fits together

```mermaid
flowchart TD
  UI["Angular 20 portal"] -->|HTTP| API["Spring Boot 3.5.6 on Java 21"]
  API --> S["Agent and admissions services"]
  S --> J["Spring Data JPA"]
  J --> DB[("MySQL")]
```

## Run locally

Use JDK 21 and Maven 3.9. Review the [configuration](src/main/resources/application.properties) before startup. Use a disposable database and synthetic records only.

```sh
# Create an empty local MySQL database named campus_demo first.
export DATABASE_URL='jdbc:mysql://127.0.0.1:3306/campus_demo'
export DATABASE_USER='campus_demo'
export DATABASE_PASSWORD="${LOCAL_MYSQL_PASSWORD:?Set a local password first}"
export AWS_S3_ENABLED=false REPORT_SCHEDULER_ENABLED=false
export SPRING_MAIL_HOST=127.0.0.1 SPRING_MAIL_PORT=1025
export MAIL_USERNAME=demo MAIL_PASSWORD=demo
export ADMIN_EMAIL=admin@example.invalid REPORT_EMAIL=reports@example.invalid
export APP_BASE_URL=http://localhost:4200 CORS_ALLOWED_ORIGINS=http://localhost:4200
export SPRING_JPA_HIBERNATE_DDL_AUTO=update
mvn spring-boot:run
```

Use a local SMTP test server for email workflows. Cloud file operations require separate sandbox configuration.

## Agent API

[Controller source](src/main/java/com/cc/controller/AgentController.java) · [Postman collection](docs/local.postman_collection.json)

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/agents` | List agents |\n| GET | `/api/agents/pending` | Review pending registrations |\n| GET | `/api/agents/stats/{username}` | Inspect an agent’s activity |

## Selected entity relationship

```mermaid
erDiagram
    AGENT |o--o{ STUDENT : manages
```

The agent entity exposes a student collection mapped by the student’s agent field. See [Agent](src/main/java/com/cc/modals/Agent.java).

Import the collection and verify the local base URL before sending requests. The examples use GET only. Run `mvn test` with the same isolated configuration.
