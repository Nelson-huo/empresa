
API Endpoints Documentation

Overview

The Enterprise Management API provides HTTP endpoints for managing company operations.

The API follows REST principles and uses HTTP methods to perform operations on application resources.

Authentication Endpoints

These endpoints handle user authentication.

Method| Endpoint| Description
POST| /auth/criar_conta| Register a new user
POST| /auth/login| Authenticate a user

Employee Management

The API provides endpoints for employee management.

These operations are protected and require the appropriate user permissions.

Department Management

The API provides endpoints for department management.

Certain operations require administrator permissions.

API Testing

The endpoints can be explored and tested using the interactive Swagger documentation.

http://127.0.0.1:8000/docs

HTTP Methods

Method| Purpose
GET| Retrieve resources
POST| Create resources
PUT| Update resources
PATCH| Partially update resources
DELETE| Delete resources
