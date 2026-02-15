E-Commerce Microservices Project
Project Description

This project is a Microservices-based E-Commerce Backend System developed using Spring Boot.
The application demonstrates how multiple backend services work together using an API Gateway and JWT Authentication.

In this system, users can register, login, and manage inventory items securely. All requests are handled through a central API Gateway.

Architecture
Client
   |
API Gateway (Port 5000)
   |
-------------------------------
|                             |
Auth Service            Inventory Service
(Port 5001)             (Port 5002)


Clients communicate only with the API Gateway.

Gateway forwards requests to respective services.

JWT token is validated before accessing protected APIs.

Technologies Used

Spring Boot

Spring Security

Spring Cloud Gateway

JWT Authentication

Spring Data JPA

MySQL Database

Swagger (API Testing)

Docker

Services
1. Auth Service (Port 5001)

Handles user authentication.

Features

User Registration

User Login

JWT Token Generation

Token Validation

APIs

POST /auth/register

POST /auth/login

GET /auth/validate

2. Inventory Service (Port 5002)

Manages inventory items.

Features

Add item

Update item

View items

Delete item (Admin only)

APIs

POST /inventory

GET /inventory

GET /inventory/{id}

PUT /inventory/{id}

DELETE /inventory/{id}

3. API Gateway (Port 5000)

Acts as the entry point for all requests.

Responsibilities

Routes requests to services

Validates JWT tokens

Blocks unauthorized access

Security

Passwords are stored using BCrypt hashing.

JWT token is required for protected APIs.

Only logged-in users can create or update items.

Only ADMIN users can delete items.

How to Run the Project
Step 1 – Create Databases

Create two MySQL databases:

smartshop_auth
smartshop_inventory

Step 2 – Run Services

Run each project using:

mvn spring-boot:run


Start services in this order:

Auth Service

Inventory Service

API Gateway

Testing Steps

Register a user using /auth/register

Login using /auth/login

Copy the JWT token received

Add token in header:

Authorization: Bearer <token>


Access inventory APIs through Gateway.

Swagger API Documentation

Auth Service:
http://localhost:5001/swagger-ui/index.html

Inventory Service:
http://localhost:5002/swagger-ui/index.html

Learning Outcomes

Understanding Microservices Architecture

API Gateway concept

JWT authentication

Role-based access control

Secure backend development
