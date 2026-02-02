# Project's Wiki

## 1. Introduction

### Project overview and Key features and functionality

This is a backend for an advertisement service.
The system provides the following functionality:

__1. User Management:__

- User registration and authentication
- Password management
- Profile information management (first name, last name, phone)
- User avatar upload
- Role-based access control (USER, ADMIN)

__2. Advertisement Management:__

- Create, read, update, and delete advertisements
- Upload and update advertisement images
- View all advertisements
- View user's own advertisements

__3. Comment System:__

- Add comments to advertisements
- View comments for specific advertisements
- Edit and delete comments
- Key entities in the system:

__Users:__ Registered individuals who can post advertisements and comments

__Advertisements:__ Items or services being offered, with title, price, description, and image

__Comments:__ User feedback on specific advertisements

__Images:__ Associated with both user profiles and advertisements

The API supports standard CRUD operations for all main entities with proper authentication and authorization controls.

### System architecture diagram

```
+-------------------+     +-------------------+     +-------------------+
|                   |     |                   |     |                   |
|   Frontend        |     |   Controllers     |     |   Services        |
|  (React App)      |<--->|  (REST API)       |<--->|  (Business Logic) |
|                   |     |                   |     |                   |
+-------------------+     +-------------------+     +-------------------+
                                    |                        |
                                    v                        v
                          +-------------------+     +-------------------+
                          |                   |     |                   |
                          |   Repositories    |<--->|   Mappers         |
                          |  (Data Access)    |     |  (Entity<->DTO)   |
                          |                   |     |                   |
                          +-------------------+     +-------------------+
                                    |
                                    v
                          +-------------------+
                          |                   |
                          |   Database        |
                          |  (PostgreSQL)     |
                          |                   |
                          +-------------------+
```

## 2. Getting Started
   - [See README](https://github.com/NicholasMuestras/example-for-graduate-work/blob/master/README.md)
   - Configuration options (maintaining...)

## 3. API Documentation
   - Overview of available endpoints
   - Authentication and authorization
   - Request/response examples
   - Swagger UI integration

## 4. Technology Stack
- Java 11
- Spring Boot 2.7.15
- Spring Web MVC
- Spring Data JPA
- Spring Security
- PostgreSQL (primary database), H2 (for testing)
- Lombok
- OpenAPI 3 (springdoc-openapi-ui)
- Maven

## 5. Development Guide
   - Project structure
   - Database schema
   - Environment variables

## 6. Deployment
   - Production setup
   - Docker configuration (if applicable)
   - Database configuration

## 7. Troubleshooting
   - Known issues you can revise on this project's repository-issues part and [inside README](https://github.com/NicholasMuestras/example-for-graduate-work/blob/master/README.md).

## 8. Contribution Guide
   - How to contribute and Issue reporting 
      - Place send your PR or email to our team to n9056446438@gmail.com


## 9. Release Notes
   - Version history and Changelog:
      - 1.0.0-alpha

## 10. Todo
   - Add cache.
   - Make docker-compose config with frontend and backend parts.
   - To increase auto-tests covering.
   - To implement app version API handle.
   - To implement atifrod logic.


