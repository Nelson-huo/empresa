Project Architecture

Overview

The Enterprise Management API is organized using a modular architecture. The project separates responsibilities into different modules to improve code organization, maintainability, and scalability.

Project Organization

The application is divided into modules, each responsible for a specific part of the system.

Main Modules

- auth_roteador: Handles authentication-related API routes.
- dependencias: Contains application dependencies.
- migrations: Manages database schema migrations using Alembic.
- modelos: Defines database models using SQLAlchemy.
- order_roteador: Contains order-related API routes.
- principal: Contains the main application module.
- schemas: Defines data validation and serialization schemas.
- security: Handles authentication and security logic.

Architecture Goals

- Separation of responsibilities.
- Code reusability.
- Maintainability.
- Organized backend development.
- Easier application evolution.
