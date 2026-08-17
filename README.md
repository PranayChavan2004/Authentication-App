# 🔐 AuthApp — Secure Authentication & Authorization Backend

A production-oriented **Spring Boot authentication app** that provides secure JWT-based authentication, refresh-token rotation, OAuth2 login, role-based access control, user management and RESTful APIs.

Built as a hands-on backend project focused on real-world security patterns including **stateless authentication, JWT access/refresh tokens, secure HTTP-only cookies, OAuth2 integration, token revocation, layered architecture, validation and centralized exception handling**.

---

## 🚀 Features

- **JWT Authentication**
  Secure stateless authentication using short-lived access tokens and long-lived refresh tokens.

- **Refresh Token Rotation**
  Refresh tokens are stored in MySQL and rotated whenever a new access token is requested. Previous refresh tokens are revoked to reduce token reuse and replay risks.

- **Secure HTTP-Only Refresh Cookies**
  Refresh tokens can be stored in secure HTTP-only cookies with configurable `Secure`, `SameSite`, domain, and expiration settings.

- **Token Revocation & Logout**
  Refresh tokens are tracked using a unique JTI and can be revoked during logout or token rotation.

- **Google & GitHub OAuth2 Login**
  Supports OAuth2 authentication through Google and GitHub with backend success handling and user provisioning.

- **Role-Based Authorization**
  Supports role-based access control using Spring Security with roles such as `ADMIN` and `GUEST`.

- **User Management**
  Provides APIs for creating, retrieving, updating, and deleting users.

- **Password Security**
  User passwords are securely encoded using BCrypt through Spring Security.

- **JWT Security Filter**
  A custom `JwtAuthenticationFilter` validates bearer access tokens and establishes authenticated users in Spring Security's `SecurityContext`.

- **Input Validation**
  Uses Spring Boot validation for validating incoming request data.

- **Global Exception Handling**
  Centralized exception handling provides structured API error responses.

- **Swagger / OpenAPI**
  Interactive API documentation with JWT Bearer authentication support.

- **Environment-Based Configuration**
  Supports externalized configuration using environment variables and Spring profiles.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 3.5.7 |
| Security | Spring Security |
| Authentication | JWT, OAuth2 |
| JWT Library | JJWT 0.13.0 |
| Database | MySQL |
| Persistence | Spring Data JPA, Hibernate |
| Validation | Spring Boot Validation |
| API Documentation | SpringDoc OpenAPI / Swagger |
| Object Mapping | ModelMapper |
| Build Tool | Maven |
| Utilities | Lombok |

---
