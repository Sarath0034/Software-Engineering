# Employee Management System

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-Microservices-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-JWT-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-20-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Supported-2496ED?style=for-the-badge&logo=docker&logoColor=white)

A full-stack **Employee Management System** built on a **microservices architecture** using **Spring Boot**, **Spring Cloud**, **Angular 20**, **JWT Authentication**, **MySQL**, **Redis**, and **Docker**.

This project demonstrates enterprise-grade backend architecture with centralized API routing, dynamic service discovery, role-based authentication, caching, analytics APIs, file management, and a responsive Angular frontend.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Microservices & Ports](#microservices--ports)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [API Endpoints](#api-endpoints)
- [Getting Started](#getting-started)
- [Useful URLs](#useful-urls)
- [Future Enhancements](#future-enhancements)
- [Repository](#repository)
- [Author](#author)

---

## Architecture Overview

All client requests from the Angular frontend are routed through the **API Gateway**, which handles authentication validation, CORS configuration, and dynamic routing via **Eureka Discovery Server**.

```text
                Angular Frontend (4200)
                           |
                           v
                  API Gateway (8080)
                           |
  +------------+-----------+-----------+------------+
  |            |           |           |            |
  v            v           v           v            v
Auth       Employee    Analytics     File        Eureka
Service    Service     Service       Service     Server
(8081)     (8082)      (8083)        (8084)      (8761)
```

---

## Microservices & Ports

| Service | Port | Description |
| :--- | :---: | :--- |
| **API Gateway** | `8080` | Centralized routing, JWT validation, request forwarding, and CORS |
| **Eureka Server** | `8761` | Service registry, discovery, and load balancing |
| **Auth Service** | `8081` | User registration, login, and JWT token issuance |
| **Employee Service** | `8082` | Employee CRUD, search, pagination, sorting, filtering, and Redis caching |
| **Analytics Service** | `8083` | Department-wise and total employee headcount metrics |
| **File Service** | `8084` | File upload, download, and storage APIs |
| **Angular Frontend** | `4200` | Responsive web client built with Angular 20 & Bootstrap |

---

## Key Features

### Authentication & Security
- User registration and login authentication
- Stateless JWT token generation and validation
- Role-based authentication and secured API endpoints

### Employee Management
- Full CRUD operations (Create, Read, Update, Delete)
- Server-side search, pagination, sorting, and filtering
- Bulk employee upload support
- Redis caching for optimized read performance

### Analytics & Reporting
- Total employee count
- Department breakdowns (IT, HR, Non-IT)

### File Management
- Upload and download endpoints
- Dedicated file storage microservice

### Infrastructure & Discovery
- Centralized API Gateway routing and CORS handling
- Dynamic service registration and discovery via Eureka
- Containerized deployment support with Docker & Docker Compose

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Java 17, Spring Boot, Spring Security, JWT, Spring Cloud Gateway, Eureka Discovery, Spring Data JPA, Hibernate, Maven |
| **Database & Cache** | MySQL, Redis |
| **Frontend** | Angular 20, TypeScript, Bootstrap, RxJS, Angular Router, Reactive Forms |
| **DevOps & Tools** | Docker, Docker Compose, Swagger / OpenAPI, Git, GitHub, Postman, Eclipse IDE, VS Code |

---

## API Endpoints

### Auth Service
| Method | Endpoint | Description |
| :---: | :--- | :--- |
| `POST` | `/auth/register` | Register a new user |
| `POST` | `/auth/login` | Authenticate user and return JWT token |

### Employee Service
| Method | Endpoint | Description |
| :---: | :--- | :--- |
| `GET` | `/employees` | Retrieve all employees (supports pagination, sorting, filtering) |
| `POST` | `/employees` | Add a new employee |
| `PUT` | `/employees/{id}` | Update an existing employee by ID |
| `DELETE` | `/employees/{id}` | Delete an employee by ID |

### Analytics Service
| Method | Endpoint | Description |
| :---: | :--- | :--- |
| `GET` | `/analytics/totalEmployees` | Get total employee count |
| `GET` | `/analytics/totalIT` | Get IT department employee count |
| `GET` | `/analytics/totalHR` | Get HR department employee count |
| `GET` | `/analytics/totalNonIT` | Get Non-IT department employee count |

### File Service
| Method | Endpoint | Description |
| :---: | :--- | :--- |
| `POST` | `/files/upload` | Upload a file |

---

## Getting Started

### Prerequisites

- **Java 17** & **Maven**
- **Node.js** & **Angular CLI**
- **MySQL**
- **Docker** (for Redis and containerized setup)

### 1. Clone the Repository

```bash
git clone https://github.com/Sarath0034/Software-Engineering.git
cd Software-Engineering/employee-management-system-master/employee-management-system-master
```

### 2. Start Redis Cache

```bash
docker run -d -p 6379:6379 redis
```

### 3. Run the Backend Microservices

Start the services in the following order:

1. **Eureka Server** — Run `EurekaServerApplication`
2. **Auth Service** — Run `AuthServiceApplication`
3. **Employee Service** — Run `EmployeeServiceApplication`
4. **Analytics Service** — Run `AnalyticsServiceApplication`
5. **File Service** — Run `FileServiceApplication`
6. **API Gateway** — Run `ApiGatewayApplication`

### 4. Run the Angular Frontend

```bash
npm install
ng serve
```

### 5. Run with Docker Compose (Optional)

To build and launch all services using Docker:

```bash
docker-compose up --build
```

---

## Useful URLs

- **Angular Frontend:** `http://localhost:4200`
- **API Gateway:** `http://localhost:8080`
- **Eureka Dashboard:** `http://localhost:8761`

---

## Future Enhancements

- [ ] Apache Kafka integration for event-driven communication
- [ ] Automated CI/CD pipeline
- [ ] Kubernetes deployment manifests
- [ ] Enhanced Role-Based Access Control (RBAC)
- [ ] Email notification service
- [ ] Centralized monitoring and logging
- [ ] Comprehensive unit and integration testing
- [ ] Performance optimization

---

## Repository

[View Source Code on GitHub](https://github.com/Sarath0034/Software-Engineering/tree/main/employee-management-system-master/employee-management-system-master)

---

## Author

**Sarath**