# Smart Medicine Refill

Configuration and project manifests for a medicine refill reminder application. The repository metadata describes a React frontend and a Spring Boot backend.

## What is present

- `package.json` and `package-lock.json` describe a Create React App frontend with a development proxy targeting `http://localhost:8080`.
- `pom.xml` describes a Spring Boot 3.2 backend targeting Java 17, with web, persistence, security, mail, validation, database, and JWT dependencies.
- `init.sql` contains database setup notes and commented example schema and data statements.
- `.env.example` documents expected database, email, JWT, server, and development settings.

## Current status

The repository snapshot does not include the frontend `src/` directory or backend `src/main/` directory. The manifests alone are not enough to run the application; restore or add the source files and then follow the corresponding frontend and backend setup steps.

## Configuration and security

Use `.env.example` as a template for local settings. Keep real credentials and JWT secrets private. Remove any real secrets from tracked files and rotate them if they have been exposed.

## Repository

[GitHub repository](https://github.com/nithya-073/smart-medicine-refill-)
