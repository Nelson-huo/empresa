Authentication and Security

Overview

The Enterprise Management API implements an authentication and authorization system to protect resources and control user access.

Authentication Method

The application uses JSON Web Tokens (JWT) for user authentication.

JWT allows authenticated users to access protected API endpoints.

Password Security

User passwords are hashed before being stored in the database.

The application uses bcrypt for password hashing.

This helps protect user credentials.

User Authentication Flow

The authentication process follows these steps:

1. A user submits their login credentials.
2. The application verifies the submitted credentials.
3. If the credentials are valid, a JWT access token is generated.
4. The user sends the token when accessing protected endpoints.
5. The application verifies the token before granting access.

Authorization

The application uses role-based access control.

Administrator permissions are required to access certain restricted operations, including employee and department management.

Protected Routes

Protected endpoints require a valid authentication token.

The application verifies the token and identifies the authenticated user before allowing access.

Security Configuration

Sensitive configuration values are stored in environment variables.

The JWT secret key must remain private and must never be published in the repository.