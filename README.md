# E-Commerce Microservices Project

## 📌 Project Description

SmartShop is a **Microservices-based E-Commerce Backend System** developed using **Spring Boot**.  
The project demonstrates how multiple backend services communicate securely using an **API Gateway** and **JWT Authentication**.

Users can register, login, and manage inventory items through a centralized gateway.

---

## 🏗 Architecture

Client
|
API Gateway (Port 5000)
|
| |
Auth Service Inventory Service
(Port 5001) (Port 5002)


- Clients communicate only with the API Gateway.
- Gateway routes requests to internal services.
- JWT token validation happens at the gateway level.

---

## 🛠 Technologies Used

- Spring Boot
- Spring Security
- Spring Cloud Gateway
- JWT Authentication
- Spring Data JPA
- MySQL
- Swagger OpenAPI
- Docker
- Maven

---

## 🔐 Services

### 1️⃣ Auth Service (Port 5001)

Handles authentication and JWT generation.

#### Features
- User Registration
- User Login
- Password Hashing (BCrypt)
- JWT Token Generation
- Token Validation

#### APIs

| Method | Endpoint | Description |
|--------|---------|-------------|
| POST | `/auth/register` | Register user |
| POST | `/auth/login` | Login and generate token |
| GET | `/auth/validate` | Validate JWT token |

---

### 2️⃣ Inventory Service (Port 5002)

Manages inventory items.

#### Features
- Create item
- Update item
- View items
- Delete item (Admin only)

#### APIs

| Method | Endpoint | Description |
|--------|---------|-------------|
| POST | `/inventory` | Add item |
| GET | `/inventory` | Get all items |
| GET | `/inventory/{id}` | Get item by ID |
| PUT | `/inventory/{id}` | Update item |
| DELETE | `/inventory/{id}` | Delete item |

---

### 3️⃣ API Gateway (Port 5000)

Acts as the main entry point.

#### Responsibilities
- Request routing
- JWT validation
- Unauthorized access blocking
- Role-based authorization

#### Routing

| Gateway Path | Service |
|-------------|---------|
| `/auth/**` | Auth Service |
| `/inventory/**` | Inventory Service |

---

## 🔒 Security

- Passwords stored using BCrypt hashing.
- JWT token required for protected APIs.
- Only authenticated users can create/update items.
- Only ADMIN users can delete items.

---

## ▶️ How to Run the Project

### Step 1 — Create Databases

Create MySQL databases:

smartshop_auth
smartshop_inventory


---

### Step 2 — Run Services

Run each service individually:

```bash
mvn spring-boot:run
Start services in order:

Auth Service

Inventory Service

API Gateway

🧪 Testing Flow
Register user:

POST http://localhost:5000/auth/register
Login:

POST http://localhost:5000/auth/login
Copy JWT token from response.

Add header in requests:

Authorization: Bearer <JWT_TOKEN>
Access inventory APIs via Gateway.

📑 Swagger Documentation
Auth Service:

http://localhost:5001/swagger-ui/index.html
Inventory Service:

http://localhost:5002/swagger-ui/index.html
🎯 Learning Outcomes
Microservices Architecture

API Gateway pattern

JWT Authentication

Role-based access control

Secure backend design
