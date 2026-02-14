# Product Service Microservice

A RESTful microservice built with Spring Boot for managing products.

## Features
- CRUD operations for Product management
- H2 in-memory database
- Swagger UI for API documentation
- Spring Data JPA

## Technologies Used
- Java 17
- Spring Boot 3.x
- Spring Web
- Spring Data JPA
- H2 Database
- Springdoc OpenAPI

## Running the Application

mvn spring-boot:run

## Accessing Services
- Application: http://localhost:8080
- H2 Console: http://localhost:8080/h2-console
- Swagger UI: http://localhost:8080/swagger-ui.html

## API Endpoints
- POST /api/products - Create a product
- GET /api/products - Get all products
- GET /api/products/{id} - Get product by ID
- PUT /api/products/{id} - Update product
- DELETE /api/products/{id} - Delete product

## Author
[Your IT Number] - SLIIT