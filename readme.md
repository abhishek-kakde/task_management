# 🚀 FastAPI PostgreSQL Production Project

A complete end-to-end backend project demonstrating how to build, test, containerize, and deploy a production-ready REST API using:

```text
Python
   ↓
SQL
   ↓
PostgreSQL
   ↓
FastAPI
   ↓
SQLAlchemy
   ↓
Authentication
   ↓
Docker
   ↓
pytest
   ↓
GitHub Actions
   ↓
Deployment
```

The project implements a simple **Task Management API** with:

* Python
* FastAPI
* PostgreSQL
* SQLAlchemy 2.x
* Pydantic
* JWT authentication
* Password hashing
* Docker & Docker Compose
* pytest
* GitHub Actions CI
* Database migrations with Alembic
* Production configuration
* Deployment-ready Docker image

---

# 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [Architecture](#-architecture)
3. [Features](#-features)
4. [Technology Stack](#-technology-stack)
5. [Project Structure](#-project-structure)
6. [Prerequisites](#-prerequisites)
7. [Create the Project](#-create-the-project)
8. [Environment Variables](#-environment-variables)
9. [Database Design](#-database-design)
10. [Application Configuration](#-application-configuration)
11. [SQLAlchemy Database Setup](#-sqlalchemy-database-setup)
12. [Models](#-models)
13. [Schemas](#-schemas)
14. [Authentication](#-authentication)
15. [API Routes](#-api-routes)
16. [Main Application](#-main-application)
17. [SQL Queries](#-sql-queries)
18. [Alembic Migrations](#-alembic-migrations)
19. [Running Locally](#-running-locally)
20. [API Documentation](#-api-documentation)
21. [Docker](#-docker)
22. [Testing with pytest](#-testing-with-pytest)
23. [GitHub Actions](#-github-actions)
24. [Production Deployment](#-production-deployment)
25. [Security Checklist](#-security-checklist)
26. [Useful Commands](#-useful-commands)
27. [Complete Request Flow](#-complete-request-flow)
28. [Future Improvements](#-future-improvements)

---

# 🎯 Project Overview

We will build a **Task Management REST API**.

Users can:

* Register
* Login
* Receive a JWT access token
* Create tasks
* View their tasks
* View an individual task
* Update tasks
* Delete tasks

Only authenticated users can access task endpoints.

---

# 🏗 Architecture

```text
                         ┌──────────────────┐
                         │      Client      │
                         │ Browser / Mobile │
                         └────────┬─────────┘
                                  │
                                  │ HTTP/JSON
                                  ▼
                         ┌──────────────────┐
                         │     FastAPI      │
                         │   REST API       │
                         └────────┬─────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │                           │
                    ▼                           ▼
             ┌──────────────┐           ┌──────────────┐
             │ Authentication│           │ API Routers  │
             │ JWT + bcrypt │           │ Tasks / Users│
             └──────┬───────┘           └──────┬───────┘
                    │                           │
                    └─────────────┬─────────────┘
                                  ▼
                         ┌──────────────────┐
                         │    SQLAlchemy    │
                         │       ORM        │
                         └────────┬─────────┘
                                  │
                                  │ SQL
                                  ▼
                         ┌──────────────────┐
                         │   PostgreSQL     │
                         │    Database      │
                         └──────────────────┘
```

Development and deployment:

```text
Developer
   │
   ▼
Git
   │
   ▼
GitHub
   │
   ▼
GitHub Actions
   │
   ├── Install dependencies
   ├── Run linting
   ├── Run pytest
   ├── Build Docker image
   │
   ▼
Docker Registry / Server
   │
   ▼
Production Container
   │
   ▼
FastAPI + PostgreSQL
```

---

# ✨ Features

## Authentication

* User registration
* Secure password hashing
* JWT access tokens
* Protected routes
* Token expiration
* Current-user dependency

## Tasks

* Create task
* List tasks
* Get task
* Update task
* Delete task

## Database

* PostgreSQL
* SQLAlchemy ORM
* Foreign key relationship
* Database indexes
* Alembic migrations

## Development

* Environment variables
* Docker Compose
* Automatic API documentation
* pytest test suite

## CI/CD

* GitHub Actions
* Automated tests
* Docker image build
* Production deployment workflow

---

# 🧰 Technology Stack

| Technology     | Purpose              |
| -------------- | -------------------- |
| Python         | Programming language |
| FastAPI        | REST API framework   |
| PostgreSQL     | Relational database  |
| SQLAlchemy     | ORM                  |
| Pydantic       | Validation           |
| python-jose    | JWT handling         |
| passlib/bcrypt | Password hashing     |
| Alembic        | Database migrations  |
| pytest         | Testing              |
| Docker         | Containerization     |
| Docker Compose | Local development    |
| GitHub Actions | CI/CD                |
| Uvicorn        | ASGI server          |

---

# 📁 Project Structure

```text
fastapi-task-api/
│
├── app/
│   ├── __init__.py
│   │
│   ├── main.py
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py
│   │   └── security.py
│   │
│   ├── db/
│   │   ├── __init__.py
│   │   ├── database.py
│   │   └── base.py
│   │
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   └── task.py
│   │
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── token.py
│   │   └── task.py
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   ├── deps.py
│   │   │
│   │   └── routes/
│   │       ├── __init__.py
│   │       ├── auth.py
│   │       ├── users.py
│   │       └── tasks.py
│   │
│   └── services/
│       ├── __init__.py
│       ├── auth.py
│       └── task.py
│
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_auth.py
│   └── test_tasks.py
│
├── alembic/
│   ├── versions/
│   ├── env.py
│   └── script.py.mako
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── .env.example
├── .gitignore
├── alembic.ini
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── pytest.ini
└── README.md
```

---

# 🔧 Prerequisites

Install:

```text
Python 3.12+
PostgreSQL 16+
Docker
Docker Compose
Git
```

Check:

```bash
python --version
docker --version
docker compose version
git --version
```

---

# 🚀 Create the Project

```bash
mkdir fastapi-task-api
cd fastapi-task-api

python -m venv .venv
```

Activate the environment.

### Linux/macOS

```bash
source .venv/bin/activate
```

### Windows

```powershell
.venv\Scripts\activate
```

---

# 📦 requirements.txt

Create:

```text
requirements.txt
```

with:

```text
fastapi
uvicorn[standard]
sqlalchemy
psycopg[binary]
pydantic
pydantic-settings
python-jose[cryptography]
passlib[bcrypt]
alembic
python-multipart

pytest
httpx
```

Install:

```bash
pip install -r requirements.txt
```

---

# 🔐 Environment Variables

Create:

```text
.env
```

Example:

```env
APP_NAME=FastAPI Task API
ENVIRONMENT=development

DATABASE_URL=postgresql+psycopg://postgres:postgres@localhost:5432/taskdb

SECRET_KEY=change-this-to-a-long-random-secret
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

Create `.env.example`:

```env
APP_NAME=FastAPI Task API
ENVIRONMENT=development

DATABASE_URL=postgresql+psycopg://postgres:postgres@localhost:5432/taskdb

SECRET_KEY=your-secret-key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

Never commit `.env` to Git.

---

# ⚙️ Application Configuration

Create:

```text
app/core/config.py
```

```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    app_name: str = "FastAPI Task API"
    environment: str = "development"

    database_url: str

    secret_key: str
    algorithm: str = "HS256"
    access_token_expire_minutes: int = 30

    model_config = SettingsConfigDict(
        env_file=".env",
        extra="ignore",
    )


settings = Settings()
```

---

# 🗄 PostgreSQL

The database will be:

```text
Database: taskdb
User: postgres
Password: postgres
Host: localhost
Port: 5432
```

SQL connection:

```text
postgresql://postgres:postgres@localhost:5432/taskdb
```

SQLAlchemy connection:

# 🚀 FastAPI PostgreSQL Production Project

A complete end-to-end backend project demonstrating how to build, test, containerize, and deploy a production-ready REST API using:

```text
Python
   ↓
SQL
   ↓
PostgreSQL
   ↓
FastAPI
   ↓
SQLAlchemy
   ↓
Authentication
   ↓
Docker
   ↓
pytest
   ↓
GitHub Actions
   ↓
Deployment
```

The project implements a simple **Task Management API** with:

* Python
* FastAPI
* PostgreSQL
* SQLAlchemy 2.x
* Pydantic
* JWT authentication
* Password hashing
* Docker & Docker Compose
* pytest
* GitHub Actions CI
* Database migrations with Alembic
* Production configuration
* Deployment-ready Docker image
3. [Features](#-features)
4. [Technology Stack](#-technology-stack)
5. [Project Structure](#-project-structure)
6. [Prerequisites](#-prerequisites)
8. [Environment Variables](#-environment-variables)
9. [Database Design](#-database-design)
13. [Schemas](#-schemas)
14. [Authentication](#-authentication)
16. [Main Application](#-main-application)
17. [SQL Queries](#-sql-queries)
19. [Running Locally](#-running-locally)
21. [Docker](#-docker)
24. [Production Deployment](#-production-deployment)
26. [Useful Commands](#-useful-commands)
27. [Complete Request Flow](#-complete-request-flow)
28. [Future Improvements](#-future-improvements)

---

# 🎯 Project Overview

* Register
* Receive a JWT access token
* Update tasks
* Delete tasks

Only authenticated users can access task endpoints.

---

# 🏗 Architecture
                         ┌──────────────────┐
                         │      Client      │
                                  │
                                  │ HTTP/JSON
                                  ▼
                    ▼                           ▼
             │ JWT + bcrypt │           │ Tasks / Users│
             └──────┬───────┘           └──────┬───────┘
                    └─────────────┬─────────────┘
                         │    SQLAlchemy    │
                         │       ORM        │
                                  │
                         ┌──────────────────┐
                         │    Database      │
                         └──────────────────┘
```

Development and deployment:

Developer
   │
   ▼
   │
GitHub
   │
   │
   ├── Install dependencies
   ├── Run linting
   ├── Run pytest
   │
   ▼
Docker Registry / Server
   │
Production Container
   │
   ▼
FastAPI + PostgreSQL

---

# ✨ Features


* User registration
* Secure password hashing
* JWT access tokens
* Protected routes
* Token expiration

## Tasks

* Create task
* List tasks
* Get task
* Update task

## Database

* PostgreSQL
* SQLAlchemy ORM
* Foreign key relationship
* Database indexes
* Alembic migrations

## Development

* Environment variables
* Automatic API documentation
* pytest test suite

## CI/CD

* GitHub Actions
* Automated tests
* Docker image build
* Production deployment workflow

---
# 🧰 Technology Stack

| Technology     | Purpose              |
| -------------- | -------------------- |
| Python         | Programming language |
| FastAPI        | REST API framework   |
| PostgreSQL     | Relational database  |
| SQLAlchemy     | ORM                  |
| Pydantic       | Validation           |
| python-jose    | JWT handling         |
| passlib/bcrypt | Password hashing     |
| Alembic        | Database migrations  |
| pytest         | Testing              |
| Docker         | Containerization     |
| Docker Compose | Local development    |
| GitHub Actions | CI/CD                |
| Uvicorn        | ASGI server          |

---

# 📁 Project Structure

```text
fastapi-task-api/
│
├── app/
│   ├── __init__.py
│   │
│   ├── main.py
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py
│   │   └── security.py
│   │
│   ├── db/
│   │   ├── __init__.py
│   │   ├── database.py
│   │   └── base.py
│   │
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   └── task.py
│   │
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── token.py
│   │   └── task.py
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   ├── deps.py
│   │   │
│   │   └── routes/
│   │       ├── __init__.py
│   │       ├── auth.py
│   │       ├── users.py
│   │       └── tasks.py
│   │
│   └── services/
│       ├── __init__.py
│       ├── auth.py
│       └── task.py
│
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_auth.py
│   └── test_tasks.py
│
├── alembic/
│   ├── versions/
│   ├── env.py
│   └── script.py.mako
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── .env.example
├── .gitignore
├── alembic.ini
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── pytest.ini
└── README.md
```

---

# 🔧 Prerequisites

Install:

```text
Python 3.12+
PostgreSQL 16+
Docker
Docker Compose
Git
```

Check:

```bash
python --version
docker --version
docker compose version
git --version
```

---

# 🚀 Create the Project

```bash
mkdir fastapi-task-api
cd fastapi-task-api

python -m venv .venv
```

Activate the environment.

### Linux/macOS

```bash
source .venv/bin/activate
```

### Windows

```powershell
.venv\Scripts\activate
```

---

# 📦 requirements.txt

Create:

```text
requirements.txt
```

with:

```text
fastapi
uvicorn[standard]
sqlalchemy
psycopg[binary]
pydantic
pydantic-settings
python-jose[cryptography]
passlib[bcrypt]
alembic
python-multipart

pytest
httpx
```

Install:

```bash
pip install -r requirements.txt
```

---

# 🔐 Environment Variables

Create:

```text
.env
```

Example:

```env
APP_NAME=FastAPI Task API
ENVIRONMENT=development

DATABASE_URL=postgresql+psycopg://postgres:postgres@localhost:5432/taskdb

SECRET_KEY=change-this-to-a-long-random-secret
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

Create `.env.example`:

```env
APP_NAME=FastAPI Task API
ENVIRONMENT=development

DATABASE_URL=postgresql+psycopg://postgres:postgres@localhost:5432/taskdb

SECRET_KEY=your-secret-key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

Never commit `.env` to Git.

---

# ⚙️ Application Configuration

Create:

```text
app/core/config.py
```

```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    app_name: str = "FastAPI Task API"
    environment: str = "development"

    database_url: str

    secret_key: str
    algorithm: str = "HS256"
    access_token_expire_minutes: int = 30

    model_config = SettingsConfigDict(
        env_file=".env",
        extra="ignore",
    )


settings = Settings()
```

---

# 🗄 PostgreSQL

The database will be:

```text
Database: taskdb
User: postgres
Password: postgres
Host: localhost
Port: 5432
```

SQL connection:

```text
postgresql://postgres:postgres@localhost:5432/taskdb
```

SQLAlchemy connection:

```text
postgresql+psycopg://postgres:postgres@localhost:5432/taskdb
```

---

# 🔌 SQLAlchemy Database Setup

Create:

```text
app/db/database.py
```

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import DeclarativeBase, sessionmaker

from app.core.config import settings


engine = create_engine(
    settings.database_url,
    pool_pre_ping=True,
)

SessionLocal = sessionmaker(
    bind=engine,
    autoflush=False,
    autocommit=False,
)


class Base(DeclarativeBase):
    pass


def get_db():
    db = SessionLocal()

    try:
        yield db
    finally:
        db.close()
```

---

# 🧱 Database Base

Create:

```text
app/db/base.py
```

```python
from app.db.database import Base

from app.models.user import User
from app.models.task import Task

__all__ = [
    "Base",
    "User",
    "Task",
]
```

---

# 👤 User Model

Create:

```text
app/models/user.py
```

```python
from datetime import datetime

from sqlalchemy import DateTime, String, func
from sqlalchemy.orm import Mapped, mapped_column, relationship

from app.db.database import Base


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(
        primary_key=True,
        index=True,
    )

    email: Mapped[str] = mapped_column(
        String(255),
        unique=True,
        index=True,
        nullable=False,
    )

    hashed_password: Mapped[str] = mapped_column(
        String(255),
        nullable=False,
    )

    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        server_default=func.now(),
        nullable=False,
    )

    tasks = relationship(
        "Task",
        back_populates="owner",
        cascade="all, delete-orphan",
    )
```

---

# 📝 Task Model

Create:

```text
app/models/task.py
```

```python
from datetime import datetime

from sqlalchemy import Boolean, DateTime, ForeignKey, String, Text, func
from sqlalchemy.orm import Mapped, mapped_column, relationship

from app.db.database import Base


class Task(Base):
    __tablename__ = "tasks"

    id: Mapped[int] = mapped_column(
        primary_key=True,
        index=True,
    )

    title: Mapped[str] = mapped_column(
        String(255),
        nullable=False,
    )

    description: Mapped[str | None] = mapped_column(
        Text,
        nullable=True,
    )

    completed: Mapped[bool] = mapped_column(
        Boolean,
        default=False,
        nullable=False,
    )

    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        server_default=func.now(),
        nullable=False,
    )

    owner_id: Mapped[int] = mapped_column(
        ForeignKey("users.id", ondelete="CASCADE"),
        nullable=False,
        index=True,
    )

    owner = relationship(
        "User",
        back_populates="tasks",
    )
```

---

# 📐 Database Relationship

```text
users
----------------
id PK
email UNIQUE
hashed_password
created_at
        │
        │ 1
        │
        │
        │ N
        ▼
tasks
----------------
id PK
title
description
completed
created_at
owner_id FK
```

One user can have many tasks.

---

# 📦 Pydantic Schemas

## User Schemas

Create:

```text
app/schemas/user.py
```

```python
from datetime import datetime

from pydantic import BaseModel, ConfigDict, EmailStr


class UserCreate(BaseModel):
    email: EmailStr
    password: str


class UserResponse(BaseModel):
    id: int
    email: EmailStr
    created_at: datetime

    model_config = ConfigDict(
        from_attributes=True,
    )
```

---

# 🔑 Token Schema

Create:

```text
app/schemas/token.py
```

```python
from pydantic import BaseModel


class Token(BaseModel):
    access_token: str
    token_type: str
```

---

# 📝 Task Schemas

Create:

```text
app/schemas/task.py
```

```python
from datetime import datetime

from pydantic import BaseModel, ConfigDict


class TaskCreate(BaseModel):
    title: str
    description: str | None = None


class TaskUpdate(BaseModel):
    title: str | None = None
    description: str | None = None
    completed: bool | None = None


class TaskResponse(BaseModel):
    id: int
    title: str
    description: str | None
    completed: bool
    created_at: datetime
    owner_id: int

    model_config = ConfigDict(
        from_attributes=True,
    )
```

---

# 🔐 Authentication

Authentication flow:

```text
POST /auth/register
        │
        ▼
Password
        │
        ▼
Hash password
        │
        ▼
Save user
        │
        ▼
PostgreSQL


POST /auth/login
        │
        ▼
Verify password
        │
        ▼
Generate JWT
        │
        ▼
Return access_token
        │
        ▼
Client
```

---

# 🔒 Security Functions

Create:

```text
app/core/security.py
```

```python
from datetime import datetime, timedelta, timezone

from jose import JWTError, jwt
from passlib.context import CryptContext

from app.core.config import settings


pwd_context = CryptContext(
    schemes=["bcrypt"],
    deprecated="auto",
)


def hash_password(password: str) -> str:
    return pwd_context.hash(password)


def verify_password(
    plain_password: str,
    hashed_password: str,
) -> bool:
    return pwd_context.verify(
        plain_password,
        hashed_password,
    )


def create_access_token(
    subject: str,
    expires_delta: timedelta | None = None,
) -> str:

    if expires_delta:
        expire = datetime.now(timezone.utc) + expires_delta
    else:
        expire = datetime.now(timezone.utc) + timedelta(
            minutes=settings.access_token_expire_minutes
        )

    payload = {
        "sub": subject,
        "exp": expire,
    }

    return jwt.encode(
        payload,
        settings.secret_key,
        algorithm=settings.algorithm,
    )


def decode_access_token(token: str) -> str | None:

    try:
        payload = jwt.decode(
            token,
            settings.secret_key,
            algorithms=[settings.algorithm],
        )

        subject = payload.get("sub")

        if subject is None:
            return None

        return subject

    except JWTError:
        return None
```

---

# 🔑 Authentication Service

Create:

```text
app/services/auth.py
```

```python
from sqlalchemy import select
from sqlalchemy.orm import Session

from app.core.security import (
    create_access_token,
    hash_password,
    verify_password,
)
from app.models.user import User


def get_user_by_email(
    db: Session,
    email: str,
) -> User | None:

    statement = select(User).where(
        User.email == email
    )

    return db.scalar(statement)


def create_user(
    db: Session,
    email: str,
    password: str,
) -> User:

    user = User(
        email=email,
        hashed_password=hash_password(password),
    )

    db.add(user)
    db.commit()
    db.refresh(user)

    return user


def authenticate_user(
    db: Session,
    email: str,
    password: str,
) -> User | None:

    user = get_user_by_email(
        db,
        email,
    )

    if not user:
        return None

    if not verify_password(
        password,
        user.hashed_password,
    ):
        return None

    return user


def create_token_for_user(
    user: User,
) -> str:

    return create_access_token(
        subject=str(user.id)
    )
```

---

# 🧩 Dependencies

Create:

```text
app/api/deps.py
```

```python
from typing import Annotated

from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
from sqlalchemy.orm import Session

from app.core.security import decode_access_token
from app.db.database import get_db
from app.models.user import User
from app.services.auth import get_user_by_email


oauth2_scheme = OAuth2PasswordBearer(
    tokenUrl="/auth/login"
)


def get_current_user(
    token: Annotated[
        str,
        Depends(oauth2_scheme),
    ],
    db: Annotated[
        Session,
        Depends(get_db),
    ],
) -> User:

    user_id = decode_access_token(token)

    if user_id is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid or expired token",
            headers={
                "WWW-Authenticate": "Bearer"
            },
        )

    try:
        user_id_int = int(user_id)
    except ValueError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid token",
        )

    user = db.get(User, user_id_int)

    if user is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="User not found",
        )

    return user
```

---

# 👤 Authentication Routes

Create:

```text
app/api/routes/auth.py
```

```python
from typing import Annotated

from fastapi import APIRouter, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordRequestForm
from sqlalchemy.orm import Session

from app.db.database import get_db
from app.schemas.token import Token
from app.schemas.user import UserCreate, UserResponse
from app.services.auth import (
    authenticate_user,
    create_token_for_user,
    create_user,
    get_user_by_email,
)


router = APIRouter(
    prefix="/auth",
    tags=["Authentication"],
)


@router.post(
    "/register",
    response_model=UserResponse,
    status_code=status.HTTP_201_CREATED,
)
def register(
    user_data: UserCreate,
    db: Annotated[Session, Depends(get_db)],
):

    existing_user = get_user_by_email(
        db,
        user_data.email,
    )

    if existing_user:
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT,
            detail="Email already registered",
        )

    return create_user(
        db,
        user_data.email,
        user_data.password,
    )


@router.post(
    "/login",
    response_model=Token,
)
def login(
    form_data: Annotated[
        OAuth2PasswordRequestForm,
        Depends(),
    ],
    db: Annotated[Session, Depends(get_db)],
):

    user = authenticate_user(
        db,
        form_data.username,
        form_data.password,
    )

    if user is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Incorrect email or password",
            headers={
                "WWW-Authenticate": "Bearer"
            },
        )

    token = create_token_for_user(user)

    return {
        "access_token": token,
        "token_type": "bearer",
    }
```

---

# 👤 User Routes

Create:

```text
app/api/routes/users.py
```

```python
from typing import Annotated

from fastapi import APIRouter, Depends

from app.api.deps import get_current_user
from app.models.user import User
from app.schemas.user import UserResponse


router = APIRouter(
    prefix="/users",
    tags=["Users"],
)


@router.get(
    "/me",
    response_model=UserResponse,
)
def get_me(
    current_user: Annotated[
        User,
        Depends(get_current_user),
    ],
):

    return current_user
```

---

# 📝 Task Service

Create:

```text
app/services/task.py
```

```python
from sqlalchemy import select
from sqlalchemy.orm import Session

from app.models.task import Task
from app.schemas.task import TaskCreate, TaskUpdate


def create_task(
    db: Session,
    task_data: TaskCreate,
    owner_id: int,
) -> Task:

    task = Task(
        title=task_data.title,
        description=task_data.description,
        owner_id=owner_id,
    )

    db.add(task)
    db.commit()
    db.refresh(task)

    return task


def get_tasks(
    db: Session,
    owner_id: int,
) -> list[Task]:

    statement = (
        select(Task)
        .where(Task.owner_id == owner_id)
        .order_by(Task.id.desc())
    )

    return list(db.scalars(statement).all())


def get_task(
    db: Session,
    task_id: int,
    owner_id: int,
) -> Task | None:

    statement = select(Task).where(
        Task.id == task_id,
        Task.owner_id == owner_id,
    )

    return db.scalar(statement)


def update_task(
    db: Session,
    task: Task,
    task_data: TaskUpdate,
) -> Task:

    updates = task_data.model_dump(
        exclude_unset=True
    )

    for field, value in updates.items():
        setattr(task, field, value)

    db.commit()
    db.refresh(task)

    return task


def delete_task(
    db: Session,
    task: Task,
) -> None:

    db.delete(task)
    db.commit()
```

---

# 📝 Task Routes

Create:

```text
app/api/routes/tasks.py
```

```python
from typing import Annotated

from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.orm import Session

from app.api.deps import get_current_user
from app.db.database import get_db
from app.models.user import User
from app.schemas.task import (
    TaskCreate,
    TaskResponse,
    TaskUpdate,
)
from app.services.task import (
    create_task,
    delete_task,
    get_task,
    get_tasks,
    update_task,
)


router = APIRouter(
    prefix="/tasks",
    tags=["Tasks"],
)


@router.post(
    "/",
    response_model=TaskResponse,
    status_code=status.HTTP_201_CREATED,
)
def create(
    task_data: TaskCreate,
    db: Annotated[Session, Depends(get_db)],
    current_user: Annotated[
        User,
        Depends(get_current_user),
    ],
):

    return create_task(
        db,
        task_data,
        current_user.id,
    )


@router.get(
    "/",
    response_model=list[TaskResponse],
)
def list_tasks(
    db: Annotated[Session, Depends(get_db)],
    current_user: Annotated[
        User,
        Depends(get_current_user),
    ],
):

    return get_tasks(
        db,
        current_user.id,
    )


@router.get(
    "/{task_id}",
    response_model=TaskResponse,
)
def get_single_task(
    task_id: int,
    db: Annotated[Session, Depends(get_db)],
    current_user: Annotated[
        User,
        Depends(get_current_user),
    ],
):

    task = get_task(
        db,
        task_id,
        current_user.id,
    )

    if task is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Task not found",
        )

    return task


@router.patch(
    "/{task_id}",
    response_model=TaskResponse,
)
def update(
    task_id: int,
    task_data: TaskUpdate,
    db: Annotated[Session, Depends(get_db)],
    current_user: Annotated[
        User,
        Depends(get_current_user),
    ],
):

    task = get_task(
        db,
        task_id,
        current_user.id,
    )

    if task is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Task not found",
        )

    return update_task(
        db,
        task,
        task_data,
    )


@router.delete(
    "/{task_id}",
    status_code=status.HTTP_204_NO_CONTENT,
)
def delete(
    task_id: int,
    db: Annotated[Session, Depends(get_db)],
    current_user: Annotated[
        User,
        Depends(get_current_user),
    ],
):

    task = get_task(
        db,
        task_id,
        current_user.id,
    )

    if task is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Task not found",
        )

    delete_task(db, task)
```

---

# 🚀 Main FastAPI Application

Create:

```text
app/main.py
```

```python
from fastapi import FastAPI

from app.api.routes import auth, tasks, users
from app.core.config import settings


app = FastAPI(
    title=settings.app_name,
    version="1.0.0",
    description="Production-ready Task Management API",
)


app.include_router(auth.router)
app.include_router(users.router)
app.include_router(tasks.router)


@app.get("/health")
def health_check():
    return {
        "status": "ok",
        "environment": settings.environment,
    }
```

Create:

```text
app/api/routes/__init__.py
```

```python
```

---

# 🗃 SQL

Although SQLAlchemy handles most database operations, understanding the underlying SQL is important.

## Create Database

```sql
CREATE DATABASE taskdb;
```

## Users Table

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    hashed_password VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

## Tasks Table

```sql
CREATE TABLE tasks (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    completed BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,
    owner_id INTEGER NOT NULL,
    CONSTRAINT fk_tasks_owner
        FOREIGN KEY (owner_id)
        REFERENCES users(id)
        ON DELETE CASCADE
);
```

---

# 🔍 Useful SQL Queries

## Get users

```sql
SELECT *
FROM users;
```

## Get tasks

```sql
SELECT *
FROM tasks;
```

## Get tasks for a user

```sql
SELECT *
FROM tasks
WHERE owner_id = 1;
```

## Get completed tasks

```sql
SELECT *
FROM tasks
WHERE completed = TRUE;
```

## Join users and tasks

```sql
SELECT
    users.email,
    tasks.title,
    tasks.completed
FROM users
JOIN tasks
    ON users.id = tasks.owner_id;
```

---

# 🧬 Alembic Migrations

Alembic should be used instead of manually changing production databases.

Initialize:

```bash
alembic init alembic
```

Edit:

```text
alembic/env.py
```

Add:

```python
from app.core.config import settings
from app.db.base import Base

target_metadata = Base.metadata

config.set_main_option(
    "sqlalchemy.url",
    settings.database_url,
)
```

The important part is:

```python
target_metadata = Base.metadata
```

---

# Create Migration

```bash
alembic revision --autogenerate -m "create users and tasks tables"
```

Apply migration:

```bash
alembic upgrade head
```

Check current migration:

```bash
alembic current
```

Rollback:

```bash
alembic downgrade -1
```

---

# ▶️ Running Locally Without Docker

Start PostgreSQL locally.

Create database:

```sql
CREATE DATABASE taskdb;
```

Create `.env`:

```env
DATABASE_URL=postgresql+psycopg://postgres:postgres@localhost:5432/taskdb
SECRET_KEY=development-secret-key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

Run migration:

```bash
alembic upgrade head
```

Start FastAPI:

```bash
uvicorn app.main:app --reload
```

The API will be available at:

```text
http://localhost:8000
```

---

# 📚 API Documentation

FastAPI automatically provides Swagger documentation.

Open:

```text
http://localhost:8000/docs
```

Alternative documentation:

```text
http://localhost:8000/redoc
```

---

# 🔌 API Endpoints

| Method | Endpoint         | Authentication |
| ------ | ---------------- | -------------- |
| GET    | `/health`        | No             |
| POST   | `/auth/register` | No             |
| POST   | `/auth/login`    | No             |
| GET    | `/users/me`      | Yes            |
| POST   | `/tasks/`        | Yes            |
| GET    | `/tasks/`        | Yes            |
| GET    | `/tasks/{id}`    | Yes            |
| PATCH  | `/tasks/{id}`    | Yes            |
| DELETE | `/tasks/{id}`    | Yes            |

---

# 🧪 Register User

Request:

```http
POST /auth/register
Content-Type: application/json
```

```json
{
  "email": "user@example.com",
  "password": "strongpassword123"
}
```

Response:

```json
{
  "id": 1,
  "email": "user@example.com",
  "created_at": "2026-08-10T10:00:00Z"
}
```

---

# 🔑 Login

The login endpoint uses OAuth2 form data.

```http
POST /auth/login
Content-Type: application/x-www-form-urlencoded
```

```text
username=user@example.com
password=strongpassword123
```

Response:

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "token_type": "bearer"
}
```

---

# 🔐 Authenticated Request

Send:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Example:

```bash
curl \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  http://localhost:8000/users/me
```

---

# ➕ Create Task

```http
POST /tasks/
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json
```

```json
{
  "title": "Learn FastAPI",
  "description": "Build a production-ready API"
}
```

Response:

```json
{
  "id": 1,
  "title": "Learn FastAPI",
  "description": "Build a production-ready API",
  "completed": false,
  "created_at": "2026-08-10T10:00:00Z",
  "owner_id": 1
}
```

---

# 📋 Get Tasks

```http
GET /tasks/
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Response:

```json
[
  {
    "id": 1,
    "title": "Learn FastAPI",
    "description": "Build a production-ready API",
    "completed": false,
    "created_at": "2026-08-10T10:00:00Z",
    "owner_id": 1
  }
]
```

---

# ✏️ Update Task

```http
PATCH /tasks/1
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json
```

```json
{
  "completed": true
}
```

---

# 🗑 Delete Task

```http
DELETE /tasks/1
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Expected:

```text
204 No Content
```

---

# 🐳 Docker

Docker allows the entire application to run consistently across environments.

Architecture:

```text
Docker Compose
│
├── API Container
│     └── FastAPI
│
└── PostgreSQL Container
      └── PostgreSQL
```

---

# 🐳 Dockerfile

Create:

```text
Dockerfile
```

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
       curl \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

RUN pip install --no-cache-dir \
    -r requirements.txt

COPY . .

EXPOSE 8000

CMD [
    "uvicorn",
    "app.main:app",
    "--host",
    "0.0.0.0",
    "--port",
    "8000"
]
```

---

# 🐘 Docker Compose

Create:

```text
docker-compose.yml
```

```yaml
services:

  db:
    image: postgres:16
    container_name: task-postgres

    environment:
      POSTGRES_DB: taskdb
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres

    ports:
      - "5432:5432"

    volumes:
      - postgres_data:/var/lib/postgresql/data

    healthcheck:
      test:
        [
          "CMD-SHELL",
          "pg_isready -U postgres -d taskdb"
        ]
      interval: 5s
      timeout: 5s
      retries: 10


  api:
    build: .

    container_name: task-api

    environment:
      APP_NAME: FastAPI Task API
      ENVIRONMENT: development

      DATABASE_URL: postgresql+psycopg://postgres:postgres@db:5432/taskdb

      SECRET_KEY: change-this-secret
      ALGORITHM: HS256
      ACCESS_TOKEN_EXPIRE_MINUTES: 30

    ports:
      - "8000:8000"

    depends_on:
      db:
        condition: service_healthy

    volumes:
      - .:/app


volumes:
  postgres_data:
```

---

# ▶️ Run with Docker

Build:

```bash
docker compose build
```

Start:

```bash
docker compose up
```

Run in background:

```bash
docker compose up -d
```

View logs:

```bash
docker compose logs -f
```

Stop:

```bash
docker compose down
```

Stop and remove database volume:

```bash
docker compose down -v
```

---

# 🧬 Run Alembic Inside Docker

Once the containers are running:

```bash
docker compose exec api alembic upgrade head
```

Now the database schema is ready.

---

# 🧪 Testing with pytest

Tests should verify:

```text
API
 ↓
Authentication
 ↓
Database
 ↓
Authorization
 ↓
CRUD
```

Create:

```text
pytest.ini
```

```ini
[pytest]
testpaths = tests
```

---

# 🧪 Test Configuration

Create:

```text
tests/conftest.py
```

```python
import os

os.environ["DATABASE_URL"] = (
    "sqlite+pysqlite:///:memory:"
)
os.environ["SECRET_KEY"] = "test-secret-key"
os.environ["ALGORITHM"] = "HS256"

import pytest

from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from sqlalchemy.pool import StaticPool

from app.db.database import Base, get_db
from app.main import app


engine = create_engine(
    "sqlite+pysqlite:///:memory:",
    connect_args={
        "check_same_thread": False,
    },
    poolclass=StaticPool,
)

TestingSessionLocal = sessionmaker(
    bind=engine,
    autoflush=False,
    autocommit=False,
)


@pytest.fixture()
def db():
    Base.metadata.create_all(bind=engine)

    session = TestingSessionLocal()

    try:
        yield session
    finally:
        session.close()
        Base.metadata.drop_all(bind=engine)


@pytest.fixture()
def client(db):

    def override_get_db():
        yield db

    app.dependency_overrides[get_db] = override_get_db

    with TestClient(app) as test_client:
        yield test_client

    app.dependency_overrides.clear()
```

---

# 🧪 Authentication Tests

Create:

```text
tests/test_auth.py
```

```python
def test_register(client):

    response = client.post(
        "/auth/register",
        json={
            "email": "test@example.com",
            "password": "password123",
        },
    )

    assert response.status_code == 201

    data = response.json()

    assert data["email"] == "test@example.com"
    assert "id" in data
    assert "hashed_password" not in data


def test_duplicate_registration(client):

    payload = {
        "email": "test@example.com",
        "password": "password123",
    }

    first = client.post(
        "/auth/register",
        json=payload,
    )

    second = client.post(
        "/auth/register",
        json=payload,
    )

    assert first.status_code == 201
    assert second.status_code == 409


def test_login(client):

    client.post(
        "/auth/register",
        json={
            "email": "test@example.com",
            "password": "password123",
        },
    )

    response = client.post(
        "/auth/login",
        data={
            "username": "test@example.com",
            "password": "password123",
        },
    )

    assert response.status_code == 200

    data = response.json()

    assert "access_token" in data
    assert data["token_type"] == "bearer"
```

---

# 🧪 Task Tests

Create:

```text
tests/test_tasks.py
```

```python
def get_token(client):

    client.post(
        "/auth/register",
        json={
            "email": "test@example.com",
            "password": "password123",
        },
    )

    response = client.post(
        "/auth/login",
        data={
            "username": "test@example.com",
            "password": "password123",
        },
    )

    return response.json()["access_token"]


def test_tasks_require_authentication(client):

    response = client.get("/tasks/")

    assert response.status_code == 401


def test_create_task(client):

    token = get_token(client)

    response = client.post(
        "/tasks/",
        headers={
            "Authorization": f"Bearer {token}"
        },
        json={
            "title": "Learn pytest",
            "description": "Write API tests",
        },
    )

    assert response.status_code == 201

    data = response.json()

    assert data["title"] == "Learn pytest"
    assert data["completed"] is False


def test_list_tasks(client):

    token = get_token(client)

    headers = {
        "Authorization": f"Bearer {token}"
    }

    client.post(
        "/tasks/",
        headers=headers,
        json={
            "title": "Task 1",
        },
    )

    client.post(
        "/tasks/",
        headers=headers,
        json={
            "title": "Task 2",
        },
    )

    response = client.get(
        "/tasks/",
        headers=headers,
    )

    assert response.status_code == 200

    tasks = response.json()

    assert len(tasks) == 2


def test_update_task(client):

    token = get_token(client)

    headers = {
        "Authorization": f"Bearer {token}"
    }

    create_response = client.post(
        "/tasks/",
        headers=headers,
        json={
            "title": "Original title",
        },
    )

    task_id = create_response.json()["id"]

    response = client.patch(
        f"/tasks/{task_id}",
        headers=headers,
        json={
            "title": "Updated title",
            "completed": True,
        },
    )

    assert response.status_code == 200

    data = response.json()

    assert data["title"] == "Updated title"
    assert data["completed"] is True


def test_delete_task(client):

    token = get_token(client)

    headers = {
        "Authorization": f"Bearer {token}"
    }

    create_response = client.post(
        "/tasks/",
        headers=headers,
        json={
            "title": "Delete me",
        },
    )

    task_id = create_response.json()["id"]

    response = client.delete(
        f"/tasks/{task_id}",
        headers=headers,
    )

    assert response.status_code == 204
```

---

# ▶️ Run Tests

Run all tests:

```bash
pytest
```

Verbose:

```bash
pytest -v
```

Specific test:

```bash
pytest tests/test_auth.py
```

Run with coverage if installed:

```bash
pip install pytest-cov
pytest --cov=app
```

---

# 🔄 GitHub Actions

Create:

```text
.github/workflows/ci.yml
```

```yaml
name: CI

on:
  push:
    branches:
      - main
      - develop

  pull_request:
    branches:
      - main

jobs:

  test:

    runs-on: ubuntu-latest

    services:

      postgres:
        image: postgres:16

        env:
          POSTGRES_DB: testdb
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres

        ports:
          - 5432:5432

        options: >-
          --health-cmd="pg_isready -U postgres -d testdb"
          --health-interval=10s
          --health-timeout=5s
          --health-retries=5

    steps:

      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run tests
        env:
          DATABASE_URL: postgresql+psycopg://postgres:postgres@localhost:5432/testdb
          SECRET_KEY: github-actions-test-secret
          ALGORITHM: HS256
          ACCESS_TOKEN_EXPIRE_MINUTES: 30
        run: |
          pytest -v

      - name: Build Docker image
        run: |
          docker build -t fastapi-task-api .
```

---

# 🔁 CI Pipeline

Whenever code is pushed:

```text
git push
     │
     ▼
GitHub
     │
     ▼
GitHub Actions
     │
     ├── Checkout
     │
     ├── Install Python
     │
     ├── Install dependencies
     │
     ├── Start PostgreSQL
     │
     ├── Run pytest
     │
     └── Build Docker image
             │
             ▼
          SUCCESS ✅
```

If tests fail:

```text
pytest ❌
   │
   ▼
GitHub Action fails
   │
   ▼
Deployment should NOT continue
```

---

# 🐳 Production Dockerfile

For production, avoid development bind mounts and use a non-root user.

Example:

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

RUN useradd \
    --create-home \
    --shell /bin/bash \
    appuser

COPY requirements.txt .

RUN pip install --no-cache-dir \
    -r requirements.txt

COPY app ./app
COPY alembic ./alembic
COPY alembic.ini .

RUN chown -R appuser:appuser /app

USER appuser

EXPOSE 8000

CMD [
    "uvicorn",
    "app.main:app",
    "--host",
    "0.0.0.0",
    "--port",
    "8000"
]
```

---

# ☁️ Deployment Architecture

A production deployment can look like:

```text
                    Internet
                       │
                       ▼
                ┌──────────────┐
                │ Load Balancer│
                └──────┬───────┘
                       │
             ┌─────────┴─────────┐
             │                   │
             ▼                   ▼
       ┌───────────┐       ┌───────────┐
       │ FastAPI   │       │ FastAPI   │
       │ Container │       │ Container │
       └─────┬─────┘       └─────┬─────┘
             │                   │
             └─────────┬─────────┘
                       │
                       ▼
                ┌──────────────┐
                │ PostgreSQL   │
                │   Database   │
                └──────────────┘
```

Possible deployment platforms include:

* AWS
* Azure
* Google Cloud
* DigitalOcean
* Railway
* Render
* Fly.io
* Kubernetes
* A Linux VPS

The exact deployment commands depend on the platform.

---

# 🌐 Generic VPS Deployment

On a Linux server:

```bash
git clone <YOUR_REPOSITORY_URL>

cd fastapi-task-api
```

Create production environment:

```bash
nano .env
```

Example:

```env
APP_NAME=FastAPI Task API
ENVIRONMENT=production

DATABASE_URL=postgresql+psycopg://postgres:YOUR_PASSWORD@db:5432/taskdb

SECRET_KEY=YOUR_LONG_RANDOM_SECRET

ALGORITHM=HS256

ACCESS_TOKEN_EXPIRE_MINUTES=30
```

Build:

```bash
docker compose build
```

Start:

```bash
docker compose up -d
```

Run migrations:

```bash
docker compose exec api alembic upgrade head
```

Check:

```bash
docker compose ps
```

Logs:

```bash
docker compose logs -f api
```

---

# 🔐 Production Environment Variables

Never hard-code production secrets.

Use:

```env
DATABASE_URL=...
SECRET_KEY=...
```

Do not commit:

```text
.env
```

Add to `.gitignore`.

---

# 🚫 .gitignore

Create:

```text
.gitignore
```

```gitignore
# Python
__pycache__/
*.py[cod]
*.pyo

# Virtual environment
.venv/
venv/
env/

# Environment
.env
.env.*

# Testing
.pytest_cache/
.coverage
htmlcov/

# IDE
.vscode/
.idea/

# OS
.DS_Store

# Build
dist/
build/
*.egg-info/

# Docker
docker-compose.override.yml
```

---

# 🛡 Security Checklist

Before deploying to production:

* [ ] Use a strong `SECRET_KEY`
* [ ] Never commit `.env`
* [ ] Use HTTPS
* [ ] Use strong PostgreSQL credentials
* [ ] Use managed PostgreSQL or secure database hosting
* [ ] Restrict database network access
* [ ] Enable database backups
* [ ] Configure CORS explicitly
* [ ] Add rate limiting
* [ ] Validate all input
* [ ] Keep dependencies updated
* [ ] Run containers as non-root
* [ ] Use short-lived access tokens
* [ ] Consider refresh tokens
* [ ] Add logging
* [ ] Add monitoring
* [ ] Add health checks
* [ ] Run migrations as part of deployment
* [ ] Never expose PostgreSQL publicly unless required

---

# 🌍 CORS

If a frontend is added later, configure CORS.

Example:

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "https://your-frontend.com",
    ],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PATCH", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
)
```

Avoid using:

```python
allow_origins=["*"]
```

for a production application that uses credentials.

---

# ❤️ Health Check

The API includes:

```http
GET /health
```

Response:

```json
{
  "status": "ok",
  "environment": "production"
}
```

This endpoint can be used by:

* Docker
* Load balancers
* Kubernetes
* Monitoring systems
* Deployment platforms

---

# 📊 Complete Project Flow

A request to create a task goes through the complete stack:

```text
Client
  │
  │ POST /tasks/
  │ Authorization: Bearer JWT
  ▼
FastAPI
  │
  ▼
Authentication Dependency
  │
  ├── Decode JWT
  ├── Find user
  └── Validate token
  │
  ▼
API Router
  │
  ▼
Pydantic Validation
  │
  ▼
Service Layer
  │
  ▼
SQLAlchemy
  │
  ▼
SQL
  │
  ▼
PostgreSQL
  │
  ▼
SQLAlchemy
  │
  ▼
FastAPI Response
  │
  ▼
JSON
  │
  ▼
Client
```

---

# 🔄 Authentication Flow

```text
                 REGISTER
                    │
                    ▼
             Email + Password
                    │
                    ▼
             Password Hashing
                    │
                    ▼
               PostgreSQL
                    │
                    ▼
                  User
```

Login:

```text
                  LOGIN
                    │
                    ▼
             Email + Password
                    │
                    ▼
             Find User in DB
                    │
                    ▼
            Verify Password
                    │
                    ▼
              Create JWT
                    │
                    ▼
             Access Token
                    │
                    ▼
                 Client
```

Protected request:

```text
Client
  │
  │ Authorization: Bearer JWT
  ▼
FastAPI
  │
  ▼
Decode JWT
  │
  ▼
Get User
  │
  ▼
Authorize
  │
  ▼
Endpoint
```

---

# 🧪 Testing Flow

```text
pytest
  │
  ├── Authentication Tests
  │
  ├── Authorization Tests
  │
  ├── User Tests
  │
  ├── Task Creation Tests
  │
  ├── Task Read Tests
  │
  ├── Task Update Tests
  │
  └── Task Delete Tests
```

---

# 🔁 Git Workflow

Create repository:

```bash
git init
```

Add files:

```bash
git add .
```

Commit:

```bash
git commit -m "Initial FastAPI project"
```

Add remote:

```bash
git remote add origin <YOUR_REPOSITORY_URL>
```

Push:

```bash
git branch -M main
git push -u origin main
```

Normal development:

```bash
git checkout -b feature/task-api

git add .

git commit -m "Add task CRUD API"

git push origin feature/task-api
```

Open a Pull Request.

GitHub Actions runs:

```text
Tests
  ↓
Build
  ↓
Review
  ↓
Merge
  ↓
Deployment
```

---

# 🚀 Recommended Production CI/CD Flow

For a mature project, use:

```text
Developer
    │
    ▼
Feature Branch
    │
    ▼
Pull Request
    │
    ▼
GitHub Actions
    │
    ├── Lint
    ├── Unit Tests
    ├── Integration Tests
    ├── Security Checks
    └── Docker Build
    │
    ▼
Merge to main
    │
    ▼
Build Production Image
    │
    ▼
Push Image to Registry
    │
    ▼
Deploy
    │
    ▼
Run Database Migration
    │
    ▼
Health Check
    │
    ▼
Production ✅
```

---

# 📦 Final Project Structure

After completing the project, your repository should look like:

```text
fastapi-task-api/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── alembic/
│   ├── versions/
│   │   └── <migration>.py
│   ├── env.py
│   ├── README
│   └── script.py.mako
│
├── app/
│   ├── __init__.py
│   ├── main.py
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   ├── deps.py
│   │   │
│   │   └── routes/
│   │       ├── __init__.py
│   │       ├── auth.py
│   │       ├── tasks.py
│   │       └── users.py
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py
│   │   └── security.py
│   │
│   ├── db/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   └── database.py
│   │
│   ├── models/
│   │   ├── __init__.py
│   │   ├── task.py
│   │   └── user.py
│   │
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── task.py
│   │   ├── token.py
│   │   └── user.py
│   │
│   └── services/
│       ├── __init__.py
│       ├── auth.py
│       └── task.py
│
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_auth.py
│   └── test_tasks.py
│
├── .env
├── .env.example
├── .gitignore
├── alembic.ini
├── Dockerfile
├── docker-compose.yml
├── pytest.ini
├── requirements.txt
└── README.md
```

---

# 🏁 One-Command Development Setup

After cloning the repository:

```bash
git clone <YOUR_REPOSITORY_URL>

cd fastapi-task-api

cp .env.example .env

docker compose up -d --build

docker compose exec api alembic upgrade head
```

Then open:

```text
http://localhost:8000/docs
```

---

# 🎓 What You Learn From This Project

This project covers the complete backend development lifecycle:

```text
1. Python
      ↓
2. Virtual Environments
      ↓
3. SQL
      ↓
4. PostgreSQL
      ↓
5. Database Design
      ↓
6. SQLAlchemy ORM
      ↓
7. FastAPI
      ↓
8. REST APIs
      ↓
9. Pydantic Validation
      ↓
10. JWT Authentication
      ↓
11. Authorization
      ↓
12. Alembic Migrations
      ↓
13. pytest
      ↓
14. Docker
      ↓
15. Docker Compose
      ↓
16. Git
      ↓
17. GitHub
      ↓
18. GitHub Actions
      ↓
19. CI/CD
      ↓
20. Production Deployment
```

---

# 🚀 Future Improvements

Once the base project is working, the following features can be added.

## Authentication

* Refresh tokens
* Password reset
* Email verification
* Role-based access control
* OAuth2 / Google login
* Account lockout
* Token revocation

## API

* Pagination
* Filtering
* Sorting
* Search
* API versioning
* Rate limiting

## Database

* PostgreSQL integration tests
* Connection pooling configuration
* Read replicas
* Database backups
* Advanced indexing

## Testing

* Integration tests
* Test coverage requirements
* Factory fixtures
* Mocking external services
* Load testing

## DevOps

* Docker image registry
* Automated production deployment
* Nginx reverse proxy
* HTTPS
* Prometheus
* Grafana
* Centralized logging
* Kubernetes

---

# ⭐ Final Architecture

The completed system can be visualized as:

```text
                         ┌───────────────┐
                         │    Client     │
                         └───────┬───────┘
                                 │
                                 ▼
                         ┌───────────────┐
                         │    FastAPI    │
                         │      API      │
                         └───────┬───────┘
                                 │
                  ┌──────────────┼──────────────┐
                  │              │              │
                  ▼              ▼              ▼
             Authentication   Routers       Validation
                  │              │              │
                  └──────────────┼──────────────┘
                                 │
                                 ▼
                         ┌───────────────┐
                         │   Services    │
                         └───────┬───────┘
                                 │
                                 ▼
                         ┌───────────────┐
                         │  SQLAlchemy   │
                         │      ORM      │
                         └───────┬───────┘
                                 │
                                 │ SQL
                                 ▼
                         ┌───────────────┐
                         │  PostgreSQL   │
                         └───────────────┘


       ┌─────────────────────────────────────────────┐
       │                 DevOps                      │
       │                                             │
       │ Docker → pytest → GitHub → Actions → CI/CD │
       │                                             │
       └─────────────────────────────────────────────┘
```

---

# 📌 Summary

This project provides a complete foundation for building a modern Python backend.

The final technology pipeline is:

```text
                    PYTHON
                       ↓
                      SQL
                       ↓
                  POSTGRESQL
                       ↓
                    FASTAPI
                       ↓
                  SQLALCHEMY
                       ↓
              JWT AUTHENTICATION
                       ↓
                    ALEMBIC
                       ↓
                    DOCKER
                       ↓
                    PYTEST
                       ↓
                GITHUB ACTIONS
                       ↓
                    CI / CD
                       ↓
                  DEPLOYMENT
                       ↓
                PRODUCTION API
```

The most important principle is to keep the responsibilities separated:

```text
Routes
  ↓
Services
  ↓
SQLAlchemy
  ↓
PostgreSQL
```

while authentication and configuration remain reusable infrastructure:

```text
FastAPI
 ├── Authentication
 ├── Configuration
 ├── Database
 ├── API Routes
 ├── Services
 └── Models
```

This structure gives you a clean foundation that can grow from a learning project into a production backend.

* Docker Compose
* Delete task
* Current-user dependency
## Authentication
```
   ▼
   ├── Build Docker image
   ▼
GitHub Actions
   ▼
Git
```text
                         │   PostgreSQL     │
                                  ▼
                                  │ SQL
                         └────────┬─────────┘
                                  ▼
                         ┌──────────────────┐
                    │                           │
             │ Authentication│           │ API Routers  │
             ┌──────────────┐           ┌──────────────┐
                    ┌─────────────┴─────────────┐
                    │                           │
                                  │
                         └────────┬─────────┘
                         │     FastAPI      │
                         │   REST API       │
                         ┌──────────────────┐
                         │ Browser / Mobile │
                         └────────┬─────────┘

```text
* View an individual task
* View their tasks
* Create tasks
* Login
We will build a **Task Management REST API**.

Users can:

25. [Security Checklist](#-security-checklist)
22. [Testing with pytest](#-testing-with-pytest)
23. [GitHub Actions](#-github-actions)
20. [API Documentation](#-api-documentation)
18. [Alembic Migrations](#-alembic-migrations)
15. [API Routes](#-api-routes)
12. [Models](#-models)
10. [Application Configuration](#-application-configuration)
11. [SQLAlchemy Database Setup](#-sqlalchemy-database-setup)
7. [Create the Project](#-create-the-project)
1. [Project Overview](#-project-overview)
2. [Architecture](#-architecture)


---

