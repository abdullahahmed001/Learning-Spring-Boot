# SpringDemo - Basic Spring Boot Server

This is a minimal Spring Boot application with a single endpoint.

## Prerequisites
- Java 17 or newer (matches pom.xml `java.version`)
- Maven 3.8+ (or your IDE's Maven support)

## How to run

Option 1: Run directly with Maven
```
mvn spring-boot:run
```

Option 2: Build a jar and run it
```
mvn clean package
java -jar target/SpringDemo-0.0.1-SNAPSHOT.jar
```

By default, the server starts on port 8080.

## Test the endpoint
- In a browser: http://localhost:8080/
- With curl:
```
curl http://localhost:8080/
```
Expected response:
```
Hello, Spring!
```

## Project structure
- Application entry point and controller: `src/main/java/SpringDemo/SpringDemoApplication.java`
- Legacy file kept intact: `SpringDemo/Demo.java`

## Notes
- The package name is `SpringDemo` (capital S) to match the folder path `src/main/java/SpringDemo` used here.
- You can change the port by setting `server.port=8081` in `src/main/resources/application.properties` (create the file if needed).
