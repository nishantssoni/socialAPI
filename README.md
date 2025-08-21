# socialAPI

A RESTful API built with FastAPI and PostgreSQL that allows users to create, read, update, and delete posts, as well as vote on them.

## Features

- **User Authentication:** Secure user authentication using JWT tokens.
- **Post Management:** Full CRUD (Create, Read, Update, Delete) functionality for posts.
- **Voting System:** Users can vote on posts.
- **Database Integration:** Uses SQLAlchemy ORM to interact with a PostgreSQL database.
- **Containerized:** The application is fully containerized using Docker and Docker Compose for easy setup and deployment.

## Technology Stack

- **Backend:** Python, FastAPI
- **Database:** PostgreSQL
- **ORM:** SQLAlchemy
- **Authentication:** python-jose, passlib
- **Validation:** Pydantic

## Getting Started

### Prerequisites

- Docker and Docker Compose installed on your local machine.

### Installation and Running the Application

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/your-username/socialAPI.git
    cd socialAPI
    ```

2.  **Create a `.env` file:**

    Create a `.env` file in the root directory of the project and add the following environment variables. You can copy the example below and replace the values with your own.

    ```env
    DATABASE_HOSTNAME=postgres
    DATABASE_PORT=5432
    DATABASE_PASSWORD=your_database_password
    DATABASE_USERNAME=your_database_username
    DATABASE_NAME=your_database_name
    SECRET_KEY=your_secret_key
    ALGORITHM=HS256
    ACCESS_TOKEN_EXPIRE_MINUTES=30
    ```

3.  **Run the application with Docker Compose:**

    ```bash
    docker-compose up -d
    ```

    The application will be running at `http://localhost:8000`.

## API Endpoints

The base URL for all endpoints is `http://localhost:8000`.

### Authentication

- **Login:** `POST /auth/login`
  - Authenticates a user and returns a JWT token.

### Users

- **Create User:** `POST /users`
  - Creates a new user.
- **Get User:** `GET /users/{id}`
  - Retrieves a user by their ID.

### Posts

- **Get All Posts:** `GET /posts`
  - Retrieves all posts.
- **Get Post by ID:** `GET /posts/{id}`
  - Retrieves a specific post by its ID.
- **Create Post:** `POST /posts`
  - Creates a new post. Requires authentication.
- **Update Post:** `PUT /posts/{id}`
  - Updates a post by its ID. Requires authentication and ownership of the post.
- **Delete Post:** `DELETE /posts/{id}`
  - Deletes a post by its ID. Requires authentication and ownership of the post.

### Votes

- **Vote on a Post:** `POST /vote`
  - Allows a user to vote on a post. Requires authentication.
  The request body should be in the following format:
    ```json
    {
        "post_id": 1,
        "dir": 1
    }
    ```
    - `dir`: 1 to vote, 0 to remove the vote.
