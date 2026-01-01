# Library Management System – REST API

A Spring Boot RESTful API for managing books in a library system.
This project demonstrates clean backend architecture using Spring Boot, JPA, validation, pagination, and Swagger documentation.

---

##  Tech Stack

- Java 17
- Spring Boot
- Spring Data JPA
- H2 In-Memory Database
- Maven
- Swagger (OpenAPI)

---

##  Features

- Add a new book
- Get all books (with pagination & sorting)
- Get book by ID
- Input validation
- Global exception handling
- Swagger API documentation

---

##  API Endpoints

| Method | Endpoint | Description |
|------|----------|-------------|
| POST | /books | Add a new book |
| GET | /books | Get all books (pagination & sorting) |
| GET | /books/{id} | Get book by ID |

---
## ️ H2 Database Console

- URL: http://localhost:8080/h2-console
- JDBC URL: jdbc:h2:mem:librarydb
- Username: sa
- Password: (leave blank)
---

## How to Run the Project
1. Clone the repository
   git clone https://github.com/PrabhasV7/library-management-api.git
2. Open in IntelliJ IDEA
   1. Open IntelliJ IDEA
   2. Click Open
   3. Select the project folder
3. Run the application
   
    - LibraryManagementApplication.java
4. Open Swagger UI
   - http://localhost:8080/swagger-ui/index.html

    You can test all APIs directly from Swagger.
---
## Future Enhancements
- User authentication using Spring Security + JWT
- Role-based access (ADMIN / USER)
- Integration with MySQL or PostgreSQL
- Unit and integration testing (JUnit, Mockito)
---
Sample Request (POST /books)

```json
{
  "title": "Clean Code",
  "author": "Robert C. Martin",
  "isbn": "9780132350884"
}
