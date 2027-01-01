# Employee Management System

A full-stack, RESTful **Employee Management System** built with **Java 27**, **Spring Boot 4.2.1**, **Spring Data JPA**, **Hibernate 7**, **MySQL 8**, **Bootstrap 5**, and vanilla **JavaScript**.

Designed as a clean, portfolio-ready Java Developer project featuring layered architecture, DTOs, Jakarta Bean Validation, duplicate email prevention (at both service and database constraint levels), centralized exception handling, automated unit/slice/integration tests, an importable Postman collection, and a responsive web dashboard.

> **Version Compatibility Note:** The requested stack pairs **Java 27** with Spring Boot. Because Spring Boot **3.5.x** officially supports up to **Java 25**, this project uses **Spring Boot 4.2.1** (powered by Spring Framework 7.1, Hibernate 7.4, Tomcat 11, and Jakarta EE 11), which is the first generation with full **Java 27** support.

---

## Features

- **Add Employee** — Creates a new employee record with full validation and duplicate email protection.
- **View All Employees** — Lists all employees ordered by ID with live KPI metrics (total employees, departments, average salary, total payroll).
- **View Employee by ID** — Fetches full details for a single employee via dedicated modal and REST endpoint.
- **Update Employee** — Edits existing details while preventing email collisions with other employees (keeping the employee's own email is allowed).
- **Delete Employee** — Removes a record with a confirmation modal and JSON confirmation payload.
- **Search Employee by Name** — Case-insensitive partial name search backed by `GET /api/employees/search?name=...`.
- **Department Filtering & Sorting** — Client-side department filtering, sortable table columns, and CSV export.
- **Validation & Error Handling** — Jakarta Validation annotations + `@RestControllerAdvice` global exception handler returning structured JSON errors.
- **Responsive Dashboard** — Modern Bootstrap 5 UI with mobile offcanvas navigation, inline field validation errors, toasts, and loading/empty/error states.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Language | Java 27 |
| Framework | Spring Boot 4.2.1 (Web MVC, Data JPA, Validation) |
| Build Tool | Apache Maven 3.10.2 (plus Maven Wrapper config) |
| ORM | Hibernate 7.4 / Spring Data JPA |
| Database | MySQL 8 / 8.4 (H2 used in test scope only for automated tests) |
| Frontend | HTML5, CSS3, Bootstrap 5.3, Bootstrap Icons, JavaScript (ES6+ Fetch API) |
| Testing | JUnit Jupiter, Mockito, MockMvc, Spring Boot Test |
| API Testing | Postman Collection v2.1 (`postman/Employee-Management-System.postman_collection.json`) |

---

## Project Structure

```text
employee-management-system/
├── database/
│   └── schema.sql                          # MySQL database, table, and optional sample seed data
├── postman/
│   └── Employee-Management-System.postman_collection.json
├── src/
│   ├── main/
│   │   ├── java/com/ems/
│   │   │   ├── EmployeeManagementSystemApplication.java
│   │   │   ├── controller/
│   │   │   │   └── EmployeeController.java
│   │   │   ├── dto/
│   │   │   │   └── EmployeeDTO.java
│   │   │   ├── entity/
│   │   │   │   └── Employee.java
│   │   │   ├── exception/
│   │   │   │   ├── DuplicateResourceException.java
│   │   │   │   ├── GlobalExceptionHandler.java
│   │   │   │   └── ResourceNotFoundException.java
│   │   │   ├── repository/
│   │   │   │   └── EmployeeRepository.java
│   │   │   └── service/
│   │   │       ├── EmployeeService.java
│   │   │       └── EmployeeServiceImpl.java
│   │   └── resources/
│   │       ├── application.properties
│   │       └── static/
│   │           ├── index.html
│   │           ├── css/styles.css
│   │           └── js/app.js
│   └── test/
│       ├── java/com/ems/
│       │   ├── EmployeeIntegrationTest.java
│       │   ├── controller/EmployeeControllerTest.java
│       │   ├── repository/EmployeeRepositoryTest.java
│       │   └── service/EmployeeServiceImplTest.java
│       └── resources/
│           └── application.properties      # H2 MySQL-mode test config
├── .env.example
├── .gitignore
├── mvnw / mvnw.cmd                         # Maven Wrapper scripts
├── pom.xml
└── README.md
```

---

## Employee Fields

| Field | Java Type | Column | Constraints |
| --- | --- | --- | --- |
| `id` | `Long` | `id` | Auto-generated primary key (`IDENTITY`) |
| `name` | `String` | `name` | Required, 2–100 chars |
| `email` | `String` | `email` | Required, valid email, max 150 chars, unique (`uk_employees_email`) |
| `phone` | `String` | `phone` | Required, 7–20 chars (`+`, digits, spaces, `-`, `()`) |
| `department` | `String` | `department` | Required, 2–80 chars |
| `designation` | `String` | `designation` | Required, 2–100 chars |
| `salary` | `BigDecimal` | `salary` | Required, `> 0`, up to 10 integer & 2 decimal digits |
| `joiningDate` | `LocalDate` | `joining_date` | Required, ISO format `YYYY-MM-DD`, cannot be in the future |

---

## MySQL 8 Database Setup

1. **Start MySQL Server** (Windows example using PowerShell):
   ```powershell
   Start-Service MySQL84
   ```
   *(If your service is named `MySQL80`, replace `MySQL84` with `MySQL80`.)*

2. **Create the database and table**:
   - **Option A — MySQL Workbench:** Open `database/schema.sql` and run it.
   - **Option B — MySQL CLI:**
     ```powershell
     mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS employee_db;"
     ```
     Or run the full schema script:
     ```powershell
     mysql -u root -p < database/schema.sql
     ```
   - Uncomment the sample `INSERT` block inside `database/schema.sql` if you want 5 starter employees.

3. **Set environment variables** (do **not** hardcode your password in `application.properties`):

   **Windows PowerShell:**
   ```powershell
   $env:DB_URL="jdbc:mysql://localhost:3306/employee_db?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC"
   $env:DB_USERNAME="root"
   $env:DB_PASSWORD="your_mysql_password"
   ```

   **macOS / Linux (bash/zsh):**
   ```bash
   export DB_URL="jdbc:mysql://localhost:3306/employee_db?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC"
   export DB_USERNAME="root"
   export DB_PASSWORD="your_mysql_password"
   ```

   All supported configuration variables (see `.env.example`):

   | Variable | Default | Purpose |
   | --- | --- | --- |
   | `SERVER_PORT` | `8080` | HTTP port |
   | `DB_URL` | `jdbc:mysql://localhost:3306/employee_db?...` | MySQL JDBC URL |
   | `DB_USERNAME` | `root` | MySQL username |
   | `DB_PASSWORD` | *(empty)* | MySQL password (set locally) |
   | `JPA_DDL_AUTO` | `update` | Hibernate schema strategy |
   | `JPA_SHOW_SQL` | `false` | Log SQL statements |

---

## Build, Test & Run (CLI)

### Run Automated Tests & Package
```powershell
mvn clean verify
```
*(Or use `./mvnw clean verify` on macOS/Linux or `.\mvnw.cmd clean verify` on Windows.)*

All **23 automated tests** (service unit tests, `@WebMvcTest` controller tests, `@DataJpaTest` repository tests, and full `@SpringBootTest` integration & static asset tests) run against an isolated in-memory **H2 database in MySQL compatibility mode** (`src/test/resources/application.properties`), so they pass cleanly even before starting MySQL.

### Run the Application (against MySQL 8)
```powershell
mvn spring-boot:run
```
Or run the packaged JAR:
```powershell
java -jar target/employee-management-system-1.0.0.jar
```

Open your browser at: **http://localhost:8080**

---

## Running in IntelliJ IDEA

1. **Open Project:** Launch IntelliJ IDEA → **File → Open...** → select this project folder (select `pom.xml` if prompted → **Open as Project**).
2. **Verify Project SDK:**
   - Go to **File → Project Structure → Project**.
   - Set **SDK** to **JDK 27** (`27.0.1.1`) and **Language level** to **27**.
3. **Reload Maven Project:**
   - Open the **Maven** tool window (right sidebar) and click the **Reload All Maven Projects** icon so dependencies download and index.
4. **Configure Environment Variables (Run Configuration):**
   - Go to **Run → Edit Configurations...**.
   - Select **Spring Boot → EmployeeManagementSystemApplication** (if missing, create one pointing to `com.ems.EmployeeManagementSystemApplication`).
   - Under **Environment variables**, add:
     ```text
     DB_USERNAME=root;DB_PASSWORD=your_mysql_password
     ```
     *(Optional: also set `DB_URL` if MySQL runs on a different host/port.)*
   - Click **Apply → OK**.
5. **Start MySQL 8** and make sure `employee_db` exists.
6. **Run:** Click the green **Run** button (▶) on `EmployeeManagementSystemApplication`.
7. **Verify:** Visit `http://localhost:8080` to use the dashboard or test the REST API in Postman.

---

## REST API Endpoints & Postman Testing

Import **`postman/Employee-Management-System.postman_collection.json`** directly into Postman (**File → Import**). It includes all 6 CRUD/search requests plus error-case checks (`400`, `404`, `409`).

Base URL: `http://localhost:8080/api/employees`

### 1. Add Employee — `POST /api/employees`
**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john.doe@company.com",
  "phone": "+1-555-0101",
  "department": "Engineering",
  "designation": "Senior Software Engineer",
  "salary": 95000.00,
  "joiningDate": "2023-04-15"
}
```
**Expected Response (`201 Created`):**
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john.doe@company.com",
  "phone": "+1-555-0101",
  "department": "Engineering",
  "designation": "Senior Software Engineer",
  "salary": 95000.00,
  "joiningDate": "2023-04-15"
}
```
Includes header: `Location: http://localhost:8080/api/employees/1`.

---

### 2. View All Employees — `GET /api/employees`
**Expected Response (`200 OK`):**
```json
[
  {
    "id": 1,
    "name": "John Doe",
    "email": "john.doe@company.com",
    "phone": "+1-555-0101",
    "department": "Engineering",
    "designation": "Senior Software Engineer",
    "salary": 95000.00,
    "joiningDate": "2023-04-15"
  }
]
```

---

### 3. View Employee by ID — `GET /api/employees/{id}`
Example: `GET http://localhost:8080/api/employees/1`

**Expected Response (`200 OK`):**
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john.doe@company.com",
  "phone": "+1-555-0101",
  "department": "Engineering",
  "designation": "Senior Software Engineer",
  "salary": 95000.00,
  "joiningDate": "2023-04-15"
}
```

---

### 4. Update Employee — `PUT /api/employees/{id}`
Example: `PUT http://localhost:8080/api/employees/1`

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john.doe@company.com",
  "phone": "+1-555-0199",
  "department": "Platform Engineering",
  "designation": "Staff Software Engineer",
  "salary": 115000.00,
  "joiningDate": "2023-04-15"
}
```
**Expected Response (`200 OK`):**
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john.doe@company.com",
  "phone": "+1-555-0199",
  "department": "Platform Engineering",
  "designation": "Staff Software Engineer",
  "salary": 115000.00,
  "joiningDate": "2023-04-15"
}
```

---

### 5. Search Employee by Name — `GET /api/employees/search?name=John`
Example: `GET http://localhost:8080/api/employees/search?name=John`

**Expected Response (`200 OK`):**
```json
[
  {
    "id": 1,
    "name": "John Doe",
    "email": "john.doe@company.com",
    "phone": "+1-555-0199",
    "department": "Platform Engineering",
    "designation": "Staff Software Engineer",
    "salary": 115000.00,
    "joiningDate": "2023-04-15"
  }
]
```

---

### 6. Delete Employee — `DELETE /api/employees/{id}`
Example: `DELETE http://localhost:8080/api/employees/1`

**Expected Response (`200 OK`):**
```json
{
  "message": "Employee deleted successfully",
  "id": 1
}
```

---

### Error Response Examples

**Duplicate Email (`409 Conflict`):**
```json
{
  "timestamp": "2027-01-01T11:30:00.123",
  "status": 409,
  "error": "Conflict",
  "message": "An employee with email 'john.doe@company.com' already exists.",
  "path": "/api/employees"
}
```

**Validation Failure (`400 Bad Request`):**
```json
{
  "timestamp": "2027-01-01T11:31:00.456",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed. Please review the highlighted fields.",
  "path": "/api/employees",
  "validationErrors": {
    "name": "Name is required",
    "email": "Please provide a valid email address",
    "salary": "Salary must be greater than zero",
    "joiningDate": "Joining date cannot be in the future"
  }
}
```

**Employee Not Found (`404 Not Found`):**
```json
{
  "timestamp": "2027-01-01T11:32:00.789",
  "status": 404,
  "error": "Not Found",
  "message": "Employee not found with id: '9999'",
  "path": "/api/employees/9999"
}
```

---

## Architecture Overview

```text
Browser (Bootstrap 5 + JS) / Postman
               │
               ▼
      EmployeeController          (REST endpoints, @Valid, HTTP status codes)
               │
               ▼
    EmployeeService / Impl        (Business rules, email normalization, duplicate checks)
               │
               ▼
       EmployeeRepository         (Spring Data JPA queries)
               │
               ▼
         MySQL 8 Database         (employee_db.employees with UNIQUE email constraint)
```
