# Technical Stack

The versions below come from the project files. Spring Boot manages some
library versions, but the exact downloaded versions have not been checked.

| Technology | What it is used for | Version |
| --- | --- | --- |
| Java | Programming language | 25 |
| Spring Boot | Starts and configures the backend app | 4.2.0 |
| Maven Wrapper | Downloads and runs the project's chosen build tool | Maven 3.10.1; wrapper scripts 3.3.4 |
| Spring Modulith | Helps check that app feature areas stay separate | 2.2.0 |
| Spring MVC | Handles web requests | Managed by Spring Boot |
| Bean Validation | Checks request data | Managed by Spring Boot |
| Spring Data JPA and Hibernate | Connects Java data models to database tables and checks the links | Managed by Spring Boot |
| Flyway | Applies ordered database changes called migrations | Managed by Spring Boot |
| SQLite and Xerial JDBC | Stores data in a local file; JDBC lets Java connect to it | Version not pinned directly |
| Hibernate community dialect | Handles SQLite-specific database differences | Version managed by Spring Boot |
| Lombok | Generates some repeated Java code during compilation | Version managed by Spring Boot |
| Spring Boot Test / JUnit | Runs automated tests | Versions managed by Spring Boot |

The build also uses the Spring Boot Maven plugin and the Maven Compiler
Plugin. Spring Modulith core is present, but its optional database-backed event
registry is not. REST client, Spring Security, and Actuator libraries are not
included.

The project guide says to confirm that the Flyway libraries Maven downloads
include SQLite support before adding the first migration. That check has not
been run. See [pom.xml](../../pom.xml) and the
[Maven Wrapper settings](../../.mvn/wrapper/maven-wrapper.properties) for the
versions written in the repository.
