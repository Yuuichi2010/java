# Library Management System — Java

A library / book-store management desktop application written in Java. It uses a layered architecture (entities / DAO / service / presentation) and a MySQL database, with a Swing graphical interface (login window, management frames).

## Tech stack

- Java 11, Maven
- MySQL (MySQL Connector/J 8.0.33)
- Apache Commons DBCP2 connection pool (optional dependency)

## Project structure

```
src/main/java/
├── entities/       # Domain entities
├── data/           # DAO layer (database access, incl. DBConnection)
├── business/       # Service layer
├── presentation/   # UI: frames/ and models/
├── utils/          # Helpers
└── Main.java       # Entry point: checks the database connection, opens the login window
src/main/resources/
└── config.properties   # Database settings: db.url, db.username, db.password
database/           # MySQL scripts: Library_Management_System.sql, Library_Management_System - Data.sql
pom.xml             # Maven build (Java 11, fat jar via maven-assembly-plugin)
```

## How to run

Requires Java 11+, Maven and MySQL.

1. Import the scripts in `database/` into MySQL (`Library_Management_System.sql`, then `Library_Management_System - Data.sql`).
2. Edit `src/main/resources/config.properties` with your database connection (`db.url`, `db.username`, `db.password`).
3. Build:

```bash
mvn clean package
```

4. Run the packaged jar (built with all dependencies by the Maven Assembly plugin):

```bash
java -cp target/library-management-system-1.0-SNAPSHOT-jar-with-dependencies.jar Main
```

Note: `pom.xml` declares the manifest main class as `presentation.Main`, but the source tree's entry point is `Main.java` in the default package — the command above runs that class explicitly.














