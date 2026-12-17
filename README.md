# Kursach

A small educational web project built with **Spring Boot** (Maven, Java 10, Spring Boot 2.0.5).

## About the project

A simple web application with a message feed (a mini blog / message board) that supports user registration and authentication.

## Tech stack

- Spring MVC + FreeMarker (page templates)
- Spring Security (authentication and roles)
- Spring Data JPA + PostgreSQL
- Flyway (database migrations)
- Maven

## Key features

- User registration and login (`/registration`, `/login`)
- Viewing and adding messages on `/main` (text + tag)
- Filtering messages by tag
- Viewing and editing a user's messages (`/user-message/{user}`)
- User profile with password change (`/user/profile`)
- User and role management (admin only, `/user`)

## Structure

- `src/main/java/com/example/kursach/` — Java code (controllers, domain models, repositories, services, configuration)
- `src/main/resources/templates/` — FreeMarker page templates
