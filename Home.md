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

### Security

- Spring Security for authentication and authorization
- Access rights validation in services
- Passwords are stored in hashed form
- Access to protected endpoints only for authenticated users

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

#### Controllers
Handle HTTP requests and return responses. Implemented as REST controllers.

- **AdsController** - manages ads and comments
  - `/ads` - CRUD operations for ads
  - `/ads/{id}/comments` - CRUD operations for comments
  - `/ads/{id}/image` - manages ad images

- **UsersController** - manages user data
  - `/users/me` - get and update user information
  - `/users/me/image` - update user avatar
  - `/users/set_password` - change password

- **AuthController** - authentication and registration
  - `/login` - user authentication
  - `/register` - register new user

#### Services
Contain the application's business logic. Implement interfaces that define the contract.

- **AdsService** - business logic for ads and comments management
- **UsersService** - business logic for user management
- **AuthService** - business logic for authentication and registration

#### Repositories
Provide data access through Spring Data JPA.

- **AdsRepository** - access to ad data
- **CommentRepository** - access to comment data
- **UserRepository** - access to user data

#### Entities
JPA entities representing database tables.

- **Ads** - advertisement
- **Comment** - comment on an advertisement
- **User** - user

#### DTO (Data Transfer Objects)
Objects for transferring data between application layers and in HTTP requests/responses.

- Models from `io.swagger.model` - used for API
- DTOs from `ru.skypro.homework.dto` - used for internal operations

#### Mappers
Convert between entities and DTOs.

- **AdsMapper** - converts between Ads entity and Ad/ExtendedAd DTO
- **CommentMapper** - converts between Comment entity and Comment/Comments DTO
- **UserMapper** - converts between User entity and User/UpdateUser DTO

#### File Storage

- Ad images and user avatars are stored on the file system
- Ad images: `images/` directory
- User avatars: `src/main/resources/images` directory
- Image paths are stored in the database

## 2. Getting Started
   - [See README](https://github.com/NicholasMuestras/example-for-graduate-work/blob/master/README.md)

## 3. API Documentation
   - Project has the Swagger UI integration
   - It use default Basic Auth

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
   - Our Team:
      - Team-lead: Nikolay
      - System analytic: Nikolay
      - Developer: Nikolay
      - QA engineer: Nikolay


## 9. Release Notes
   - Version history and Changelog:
      - 1.0.0-alpha

## 10. Todo
   - Add cache.
   - Make docker-compose config with frontend and backend parts.
   - To increase auto-tests covering.
   - To implement app version API handle.
   - To implement atifrod logic.


