# Restaurant Service – Spring Boot REST API

## 📌 Project Overview

Restaurant Service is a Java-based backend application developed using Spring Boot. It provides REST APIs to manage restaurant information and associated food items.

The application uses Spring Data JPA for database operations and MySQL for data storage. It demonstrates RESTful web services, repository methods, and database integration.

## 🚀 Features

- Manage restaurant information.
- Manage food items associated with restaurants.
- Retrieve food items using Restaurant ID.
- Develop REST APIs using Spring Boot.
- Perform database operations using Spring Data JPA.
- Store and retrieve data from MySQL.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java | Backend Programming |
| Spring Boot | Application Development |
| Spring Data JPA | Database Operations |
| Hibernate | ORM |
| MySQL | Database |
| Maven | Dependency Management |
| Postman | API Testing |
| Eclipse IDE | Development |
| Git & GitHub | Version Control |

## 🏗️ Project Architecture

The application follows a layered architecture:

- **Entity Layer:** `Restaurant.java`, `FoodItems.java` – Represents database entities.
- **Repository Layer:** `RestaurantRepo`, `FooditemsRepo` – Handles database operations.
- **Controller Layer:** Handles HTTP requests and exposes REST APIs.


This method retrieves food items associated with a particular restaurant ID.

## 📡 API Endpoint

### Get Food Items by Restaurant ID

| Detail | Value |
|---|---|
| HTTP Method | GET |
| Endpoint | `/getAllFoodItems/{id}` |
| Path Variable | Restaurant ID |
| Response | List of Food Items |


## 🔄 Application Workflow

```mermaid
flowchart TD
    A([Start]) --> B[Spring Boot Application]
    B --> C[Client Sends HTTP Request]
    C --> D[Controller Layer]
    D --> E[Repository Layer]
    E --> F[Spring Data JPA]
    F --> G[(MySQL Database)]
    G --> H[Retrieve Data]
    H --> I[Return JSON Response]
    I --> J([End])
```

## 📚 Key Concepts Implemented

- Spring Boot and REST API development.
- Spring Data JPA and Hibernate.
- Entity and Repository implementation.
- `JpaRepository` and custom query methods.
- `@GetMapping` and `@PathVariable`.
- MySQL database connectivity.
- JSON response handling.

## 👩‍💻 Author

**Ambika Krishna Ullamgunta**

---

⭐ Feel free to explore the repository!
