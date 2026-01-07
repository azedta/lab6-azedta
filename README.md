# 🧮 Spring Boot REST Calculator + OpenAPI

A lightweight **Spring Boot** REST API that exposes calculator operations via clean HTTP endpoints, with **OpenAPI documentation** generated automatically.

This project focuses on API design fundamentals: consistent routing, predictable responses, and self-documenting endpoints.

---

## ✨ Features

- ➕ Add: `GET /calculator/add/{number1}/{number2}`
- ➖ Subtract: `GET /calculator/subtract/{number1}/{number2}`
- ✖️ Multiply: `GET /calculator/multiply/{number1}/{number2}`
- ➗ Divide: `GET /calculator/divide/{number1}/{number2}`
- 📚 Auto-generated **OpenAPI / Swagger** documentation

---

## 🛠 Tech Stack

- **Spring Boot**
- **Spring Web**
- **OpenAPI / Swagger (springdoc-openapi)**
- **Java or Kotlin** (depending on implementation)
- **Gradle or Maven**

---

## 🚀 Run Locally

### Gradle
```bash
./gradlew bootRun
```

### Maven
```bash
mvn spring-boot:run
```

App runs on: `http://localhost:8080`

---

## 📚 API Documentation

Once running, OpenAPI docs are available at one of these (depending on your setup):

- Swagger UI: `http://localhost:8080/swagger-ui.html`
- Swagger UI: `http://localhost:8080/swagger-ui/index.html`
- OpenAPI JSON: `http://localhost:8080/v3/api-docs`

---

## 🧪 Example Requests

```bash
curl http://localhost:8080/calculator/add/10/5
curl http://localhost:8080/calculator/subtract/10/5
curl http://localhost:8080/calculator/multiply/10/5
curl http://localhost:8080/calculator/divide/10/5
```

---

## 🧠 What This Project Demonstrates

- Designing clear REST endpoints
- Path variables & controller mapping
- API documentation as a first-class feature (OpenAPI)
- Foundation for validation and error handling

---

📌 *A clean REST service that’s easy to test, easy to document, and easy to extend.*
