# Java Practice

A restaurant REST API that started as a Software Development Security course
assignment. I'm taking it further to practice Java and Clean Architecture, which
I've previously implemented in Go.

## Tech stack

- Java 25
- Spring Boot 4.1 (Web MVC, Data JPA)
- H2 in-memory database
- Maven (wrapper included)
- Bruno for API testing

## Getting started

You need JDK 25. Maven does not need to be installed.

1. Create `restaurant/src/main/resources/.env`. Git ignores this file.

   ```properties
   SPRING_DATASOURCE_URL=jdbc:h2:mem:restaurant
   SPRING_DATASOURCE_DRIVER=org.h2.Driver
   SPRING_DATASOURCE_USERNAME=<username>
   SPRING_DATASOURCE_PASSWORD=<password>
   SPRING_JPA_HIBERNATE_DIALECT=org.hibernate.dialect.H2Dialect
   ```

2. Run the app:

   ```bash
   cd restaurant
   ./mvnw spring-boot:run
   ```

3. The API is at `http://localhost:8090/api/restaurants`. The database console is
   at `http://localhost:8090/h2-console`; log in with the JDBC URL, username and
   password from your `.env`.

## Project structure

```text
.
├── api-collection/          Bruno requests
└── restaurant/              Spring Boot backend
    └── src/main/java/ku/restaurant/
        ├── controller/      HTTP requests and responses
        ├── service/         Business logic
        ├── repository/      Database access
        └── entity/          Objects stored in the database
```

The backend currently uses a layered architecture. Refactoring it toward Clean
Architecture is a goal for after the labs.
