# Task Application

This project is a REST API application built with Java Spring Boot that implements JWT authentication with role-based access control for managing tasks.

## Features

- User authentication and authorization using JWT
- Role-based access control
- CRUD operations for tasks
- Logging with Logback

## Project Structure

```
task-application
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com
│   │   │       └── example
│   │   │           └── taskapplication
│   │   │               ├── TaskApplication.java
│   │   │               ├── config
│   │   │               │   └── SecurityConfig.java
│   │   │               ├── controller
│   │   │               │   └── TaskController.java
│   │   │               ├── model
│   │   │               │   └── Task.java
│   │   │               ├── repository
│   │   │               │   └── TaskRepository.java
│   │   │               ├── service
│   │   │               │   └── TaskService.java
│   │   │               └── util
│   │   │                   └── JwtUtil.java
│   │   └── resources
│   │       ├── application.properties
│   │       └── logback-spring.xml
├── pom.xml
└── README.md
```

## Setup Instructions

1. **Clone the repository:**
   ```
   git clone <repository-url>
   cd task-application
   ```

2. **Build the project:**
   ```
   mvn clean install
   ```

3. **Run the application:**
   ```
   mvn spring-boot:run
   ```

4. **Access the API:**
   The API will be available at `http://localhost:8080`.

## Usage

- **Authentication:**
  Use the `/auth/login` endpoint to obtain a JWT token by providing valid user credentials.

- **Task Management:**
  - Create a task: `POST /tasks`
  - Retrieve all tasks: `GET /tasks`
  - Retrieve a task by ID: `GET /tasks/{id}`
  - Update a task: `PUT /tasks/{id}`
  - Delete a task: `DELETE /tasks/{id}`

## Logging

The application uses Logback for logging. Configuration can be found in `src/main/resources/logback-spring.xml`.

## Dependencies

This project uses Maven for dependency management. The dependencies are specified in the `pom.xml` file.

## License

This project is licensed under the MIT License. See the LICENSE file for more details.