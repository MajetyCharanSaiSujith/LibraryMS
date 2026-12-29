# Library Management System

React + Spring Boot + MySQL, with three roles: Admin, Librarian and Student.

## Requirements

Java 17+, Maven 3.9+, Node 20.19+ (or 22.12+), MySQL 8.

## Run it locally (PowerShell)

**Terminal 1: backend** (from `library-management-backend`)

```powershell
$env:DB_USERNAME = "root"
$env:DB_PASSWORD = "your-mysql-password"
mvn spring-boot:run "-Dspring-boot.run.profiles=demo"
```

The database `library_db` and its tables are created on first start.

**Terminal 2: frontend** (from `library-management-frontend`)

```powershell
npm install
npm run dev
```

Open <http://localhost:5173>.

## Demo accounts (`demo` profile only)

| Role | Email | Password |
|---|---|---|
| Admin | admin@library.test | Admin@123 |
| Librarian | librarian@library.test | Librarian@123 |
| Student | ravi@library.test (also meera@, john@) | Student@123 |

These passwords are public. For real use, start **without** the demo profile on an empty database, and set the first admin yourself:

```powershell
$env:ADMIN_EMAIL = "you@example.com"
$env:ADMIN_PASSWORD = "a-strong-password-1"
$env:JWT_SECRET = "at-least-32-random-characters-here"
mvn spring-boot:run
```

## Documentation

- [Phase 1: architecture, database and workflow](docs/PHASE-1-ARCHITECTURE.md)
- [Phases 2–10: what each part does, how to run and test it](docs/GUIDE.md)
- [REST requests to try](docs/api-tests.http)
