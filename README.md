# Student Management System

A REST API for managing students and their courses, built with Java, Spring Boot, Spring Data JPA, and MySQL.

## Features

- Create, view, update, and delete student records
- Find a student by ID
- Search students by exact name, partial name, or email
- Retrieve students using pagination
- Retrieve students sorted by name
- View courses
- Add a course to a student
- Validate student names and email addresses
- Handle validation errors with a global exception handler
- Protect API endpoints with HTTP Basic Authentication

## Tech Stack

- **Language:** Java 21
- **Backend:** Spring Boot 4.1.1
- **Build tool:** Maven (Maven Wrapper included)
- **Database:** MySQL
- **Persistence:** Spring Data JPA / Hibernate
- **Validation:** Jakarta Bean Validation
- **Security:** Spring Security (HTTP Basic)

## Project Structure

```text
student-management/
├── src/
│   ├── main/
│   │   ├── java/com/example/ucs067/studentmanagement/
│   │   │   ├── config/
│   │   │   │   └── SecurityConfig.java
│   │   │   ├── controller/
│   │   │   │   └── HelloController.java
│   │   │   ├── exception/
│   │   │   │   └── GlobalExceptionHandler.java
│   │   │   ├── repository/
│   │   │   │   ├── CourseRepository.java
│   │   │   │   └── StudentRepository.java
│   │   │   ├── Course.java
│   │   │   ├── Student.java
│   │   │   └── StudentManagementApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── .mvn/
├── mvnw
├── mvnw.cmd
└── pom.xml
```

## Prerequisites

Make sure the following are installed:

- JDK 21
- MySQL Server
- Git (optional, for cloning the repository)

## Setup and Run

### 1. Clone the repository

```bash
git clone https://github.com/Sairam-1k/student-management.git
cd student-management
```

### 2. Create the MySQL database

Open MySQL and run:

```sql
CREATE DATABASE studentdb;
```

### 3. Configure database and security credentials

Set these environment variables before starting the application. Use your own MySQL username and password, and choose a strong application username and password.

**Windows PowerShell:**

```powershell
$env:SPRING_DATASOURCE_URL="jdbc:mysql://localhost:3306/studentdb"
$env:SPRING_DATASOURCE_USERNAME="your_mysql_username"
$env:SPRING_DATASOURCE_PASSWORD="your_mysql_password"
$env:SPRING_SECURITY_USER_NAME="your_app_username"
$env:SPRING_SECURITY_USER_PASSWORD="your_strong_app_password"
```

The application is configured to use port `8081`. Hibernate is configured with `ddl-auto=update`, so it updates the mapped database tables when the application starts.

> Do not commit real database or application passwords to GitHub. Keep credentials in environment variables or a local configuration file that is excluded from version control.

### 4. Run the application

On Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

On macOS/Linux:

```bash
./mvnw spring-boot:run
```

The application starts at:

```text
http://localhost:8081
```

## API Endpoints

All endpoints below use the base URL `http://localhost:8081`.

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| GET | `/hello` | Returns a welcome message | Not required |
| GET | `/student` | Returns a sample student | Required |
| GET | `/students` | Gets all students | Required |
| POST | `/students` | Creates a student | Required |
| GET | `/students/{id}` | Gets a student by ID | Required |
| PUT | `/students/{id}` | Updates a student | Required |
| DELETE | `/students/{id}` | Deletes a student | Required |
| GET | `/students/search/name/{name}` | Finds students by exact name | Required |
| GET | `/students/search/name/contains/{keyword}` | Finds students whose names contain a keyword | Required |
| GET | `/students/search/email/{email}` | Finds students by email | Required |
| GET | `/students/page` | Gets a paginated list of students | Required |
| GET | `/students/sort/name` | Gets students sorted by name | Required |
| GET | `/courses` | Gets all courses | Required |
| POST | `/students/{studentId}/courses` | Adds a course to a student | Required |

Protected endpoints use **HTTP Basic Authentication**. Supply the application username and password configured in your environment.

## Example Requests

### Create a student

**POST** `/students`

Request body:

```json
{
  "name": "Rahul",
  "email": "rahul@example.com"
}
```

### Get all students

**GET** `/students`

### Update a student

**PUT** `/students/1`

Request body:

```json
{
  "name": "Rahul Sharma",
  "email": "rahul.sharma@example.com"
}
```

### Delete a student

**DELETE** `/students/1`

### Add a course to a student

**POST** `/students/1/courses`

Request body:

```json
{
  "courseName": "Database Management Systems",
  "credits": 4
}
```

For protected requests, include HTTP Basic Authentication.

## Data Model

- A **Student** has an automatically generated ID, name, email, and a collection of courses.
- A **Course** has an automatically generated ID, course name, credit value, and a reference to its student.
- The relationship is one-to-many: one student can have multiple courses.

## Validation and Error Handling

- Student names cannot be blank.
- Student emails cannot be blank and must have a valid email format.
- Invalid request data returns HTTP `400 Bad Request` with field-level validation messages.
- Requests for student IDs that do not exist return HTTP `404 Not Found`.

## Running Tests

On Windows:

```powershell
.\mvnw.cmd test
```

On macOS/Linux:

```bash
./mvnw test
```

## Author

**Sairam**

---

If you find this project useful, feel free to explore the code and suggest improvements.
