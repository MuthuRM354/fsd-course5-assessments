# FSD Course 5 Assessments

Coursework repository for Course 5 assessments completed as part of a Full Stack Developer (FSD) training program. Each subfolder is a standalone assessment submission.

> **Note:** Both assessment folders here are tracked as bare git submodule references (gitlinks with no corresponding entry in `.gitmodules`), so in this shallow clone the folders are present but empty on disk. The descriptions below are inferred from folder names, since the actual submission contents are not fetchable here.

## Contents

- `assessment-1-resident-repository/` — Backend assessment implementing a "resident" data repository/service (likely a Spring Boot REST service backed by a repository layer).
- `assessment-2-bus-service/` — Backend assessment implementing a "bus" service (likely a Spring Boot REST service).

## Tech Stack

- Java
- Build tooling for Maven/Gradle, per the repo's `.gitignore` (`target/`, `*.class`, `*.jar`, `.gradle/`)

## Running the exercises

Each folder is a standalone exercise, not part of a single build. In this clone the folders are empty placeholders (see note above); once populated with an actual submission:

- `cd <folder> && ./mvnw spring-boot:run` (or `mvn spring-boot:run` if no Maven wrapper is present)
