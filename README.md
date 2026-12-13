# Enterprise Management API
Enterprise Management API

A RESTful API developed with Python and FastAPI to manage company operations, employees, and departments.

This project demonstrates backend development skills, database management, authentication, authorization, and API architecture.

Technologies Used

- Python — Backend programming language.
- FastAPI — Framework for building REST APIs.
- SQLAlchemy — Object Relational Mapper (ORM) for database operations.
- SQLite — Relational database.
- Alembic — Database schema migrations.
- JWT (JSON Web Tokens) — Authentication and authorization.
- Pydantic — Data validation and serialization.
- Git and GitHub — Version control and project hosting.

Features

Authentication and Security

- User registration and login.
- JWT-based authentication.
- Password hashing.
- Protected API endpoints.
- Token-based access control.

Employee Management

- Employee management.
- Access to protected employee operations.
- Administrator permissions.

Department Management

- Department management.
- Integration between employees and departments.
- Administrator-only access to restricted operations.

Database Management

- SQLAlchemy ORM integration.
- Relational database structure.
- Alembic database migrations.

Access Control

- User authentication.
- Administrator role management.
- Protected routes based on user permissions.

Project Structure

The project follows a modular architecture to separate responsibilities and improve code organization.

empresa/
│
├── auth_roteador/
├── dependencias/
├── migrations/
├── modelos/
├── order_roteador/
├── principal/
├── schemas/
├── security/
│
├── alembic.ini
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt

Installation and Setup

1. Clone the repository

git clone YOUR_GITHUB_REPOSITORY_URL

2. Navigate to the project directory

cd empresa

3. Create a virtual environment

python -m venv .venv

4. Activate the virtual environment

Windows:

.venv\Scripts\activate

5. Install dependencies

pip install -r requirements.txt

6. Configure environment variables

Create a ".env" file in the project directory.

Example:

SECRET_KEY=your_secret_key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

Use your own secret key. Never publish your real credentials on GitHub.

7. Run the application

uvicorn principal:app --reload

Check the application import path if your FastAPI instance is located in a different module.

API Documentation

FastAPI automatically generates interactive API documentation.

After starting the application, access:

Swagger UI:

http://127.0.0.1:8000/docs

ReDoc:

http://127.0.0.1:8000/redoc

These interfaces allow developers to explore and test API endpoints.

Database Migrations

This project uses Alembic to manage database schema changes.

Alembic helps maintain database structure as the application evolves.

Security

Security is an important part of this project.

The API implements:

- Password hashing.
- JWT authentication.
- Protected endpoints.
- Role-based access control.
- Environment variables for sensitive configuration.

Learning Objectives

This project was developed to strengthen practical backend development skills, including:

- Building REST APIs with FastAPI.
- Working with relational databases.
- Implementing authentication and authorization.
- Organizing a modular backend application.
- Managing database migrations.
- Developing secure backend services.

Future Improvements

Possible future improvements include:

- Automated testing with Pytest.
- Docker containerization.
- PostgreSQL integration.
- Improved API monitoring.
- Deployment to a cloud platform.

Author

Nelson

Backend Python Developer

GitHub: YOUR_GITHUB_USERNAME

License

This project is distributed under the license included in this repository.
