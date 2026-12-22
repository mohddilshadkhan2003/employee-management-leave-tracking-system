---
name: employee-management-leave-tracking-system
description: Maintain and extend this Java 8, Spring Boot 2.7, Spring JDBC, MySQL, and vanilla JavaScript employee and leave management application.
---

# Employee Management & Leave Tracking System

Use this skill when working in this repository.

## Repository Overview

- The backend is Spring Boot 2.7.18 with Java 8-compatible source and bytecode.
- Persistence uses Spring JDBC (`JdbcTemplate`) and MySQL.
- Static HTML, CSS, and JavaScript are served from `src/main/resources/static`.
- Database initialization is managed by `src/main/resources/schema.sql`.
- REST endpoints are under `/api`.

## Working Guidelines

- Preserve Java 8 compatibility. Do not introduce APIs or language features added after Java 8.
- Keep controller, service, repository, model, DTO, and exception handling responsibilities separated.
- Use `JdbcTemplate` patterns that match the existing repositories.
- Use environment variables for database and server configuration; do not commit credentials or secrets.
- Preserve `/api` route behavior and update the README API overview when endpoints change.
- Keep frontend behavior framework-free unless the repository adopts a frontend framework deliberately.
- Treat the demo login and browser-side role routing as non-production security controls; do not present them as secure authorization.
- Do not expose or document sample credentials as production-ready configuration.

## Validation

Run the smallest relevant checks, then use the Maven verification command for repository changes:

```bash
mvn clean verify
```

For Docker or configuration changes, also verify the relevant Compose configuration and startup behavior without committing environment secrets.
