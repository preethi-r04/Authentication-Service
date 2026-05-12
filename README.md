# Auth Service

A secure and scalable authentication microservice built using Spring Boot and Spring Security.

## Tech Stack

- Java Spring Boot
- Spring Security
- JWT Authentication
- OAuth2 (Google Login)
- MySQL
- Redis
- RabbitMQ
- Eureka Discovery
- API Gateway
- Swagger / OpenAPI
- Docker

---

## Features

### Authentication
- User Registration
- User Login
- JWT Access Token Generation
- Refresh Token Support
- Logout Functionality
- BCrypt Password Encryption

### Authorization
- Role-Based Access Control (USER / ADMIN)
- Protected APIs using JWT
- Spring Security Integration

### OAuth2
- Google OAuth2 Login
- Automatic User Creation after Google Login
- JWT Generation for OAuth Users

### Redis Integration
- JWT Blacklist Management
- Token Revocation Support
- Immediate Logout Invalidation

### RabbitMQ Integration
- User Registration Event Publishing
- Messaging Configuration using Topic Exchange

### API & Documentation
- Swagger/OpenAPI Documentation
- Global Exception Handling
- DTO Validation

---

## Main APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register User |
| POST | `/api/auth/login` | Login User |
| POST | `/api/auth/refresh` | Refresh JWT Token |
| POST | `/api/auth/logout` | Logout User |
| GET | `/api/auth/me` | Get Current User |
| GET | `/api/auth/user` | USER Protected API |
| GET | `/api/auth/admin` | ADMIN Protected API |

---

## Security Flow

1. User logs in using credentials or Google OAuth2
2. JWT access token is generated
3. Token is sent in Authorization header
4. JWT filter validates token for protected APIs
5. Redis blacklist validates revoked tokens
6. Spring Security authorizes requests based on roles

---

## Running Services

- MySQL
- Redis
- RabbitMQ
- Auth Service

---

## Future Improvements

- Docker Compose Setup
- API Gateway JWT Validation
- CI/CD Integration
- Production Environment Configuration