
Database Documentation

Overview

The Enterprise Management API uses SQLite as its relational database.

SQLAlchemy is used as the Object Relational Mapper (ORM) to interact with the database.

Database Management

The application uses SQLAlchemy to:

- Define database models.
- Perform database operations.
- Manage data relationships.
- Interact with database tables.

Database Migrations

Alembic is used to manage database schema migrations.

Migrations allow database structures to evolve while keeping track of changes.

Database Models

The application uses database models to represent its main entities.

These models define how application data is structured and stored.

Data Management

The API uses database operations to manage company information, employees, and departments.

Database Technology

- SQLite: Relational database.
- SQLAlchemy: Database ORM.
- Alembic: Database migration management.
