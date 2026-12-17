# Smart Medicine Refill

A full-stack medicine refill reminder project intended to help users keep track of medicines and plan refills. The repository currently contains project configuration and manifests; application functionality is not yet present in this checkout.

> **Project status:** In progress. The frontend and backend source directories still need to be added before the application can be built or run.

## Overview

The project is configured for a React frontend and a Spring Boot backend. The manifests suggest a Java 17 service with web, persistence, security, email, validation, database, and JWT dependencies. The intended application can be developed around medicine records, refill schedules, and reminder delivery, but those features are not implemented in the current repository snapshot.

## Technology stack

| Area | Configuration in this repository |
| --- | --- |
| Frontend | React with Create React App; development proxy points to `http://localhost:8080` |
| Backend | Spring Boot 3.2, Java 17, Maven |
| Data and services | Database, persistence, email, validation, security, and JWT dependencies are declared |

These details come from the project manifests. They describe the intended setup and do not indicate that the corresponding application code is already available.

## Repository contents

- `package.json` and `package-lock.json` define the frontend package configuration.
- `pom.xml` defines the backend dependencies and build configuration.
- `mvnw.cmd` is the Maven wrapper script for Windows.
- `init.sql` contains database setup notes and commented example statements.
- `.env.example` documents environment settings expected by the project.

The frontend `src/` folder and backend `src/main/` folder are not present yet.

## Getting started

The application cannot be started from the current checkout because its frontend and backend source code is missing. After those sources are added, update this section with the verified install, configuration, database, and run commands for each component.

For now, review the package and Maven manifests to understand the configured dependencies. Do not treat dependency declarations alone as a runnable application.

## Configuration and security

Use `.env.example` as a template for local configuration. Add real values only to an untracked local environment file, and never commit passwords, email credentials, database credentials, signing keys, or JWT secrets. If a real secret has been committed or shared, rotate it and remove it from the repository history as appropriate.

## Planned next steps

1. Add the frontend and backend source code.
2. Define the data model and database setup for medicines and refill schedules.
3. Implement and document the application features and reminder flow.
4. Add verified setup instructions and tests for the completed components.

## Repository

[View Smart Medicine Refill on GitHub](https://github.com/nithya-073/smart-medicine-refill-)
