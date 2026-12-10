# 📘 Assignment: Building REST APIs with FastAPI

## 🎯 Objective

Build a small REST API with FastAPI, using route handlers and Pydantic models to accept, validate, and return data. Practice the HTTP methods and status codes used in common API operations.

## 📝 Tasks

### 🛠️ Create Your First API Routes

#### Description
Create a FastAPI application for a small book catalog. Add a health-check route and a route that returns the current list of books.

#### Requirements
Completed program should:

- Create a FastAPI application in `main.py`.
- Return `{"status": "ok"}` from `GET /`.
- Return a JSON list of books from `GET /books`; an empty list is acceptable at first.
- Start the application with Uvicorn and confirm the routes work in the interactive API docs at `/docs`.

### 🛠️ Add Books with Validated Requests

#### Description
Define a Pydantic model for book details and use it to create a book through a `POST /books` route.

#### Requirements
Completed program should:

- Define a request model with a non-empty `title`, a non-empty `author`, and a `year` between 1 and the current year.
- Accept the model as the request body for `POST /books`.
- Add the new book to the in-memory collection and return it as JSON.
- Return HTTP `201 Created` when a book is added successfully.
- Verify that invalid or missing fields produce FastAPI's validation error response.

### 🛠️ Complete the Book CRUD Routes

#### Description
Add routes to retrieve, update, and delete a book by its ID. Use an in-memory collection; data does not need to persist after the server stops.

#### Requirements
Completed program should:

- Assign each created book a unique integer ID.
- Implement `GET /books/{book_id}` to return one matching book.
- Implement `PUT /books/{book_id}` to update a matching book's title, author, and year.
- Implement `DELETE /books/{book_id}` to remove a matching book.
- Return HTTP `404 Not Found` when a requested ID does not exist.
- Verify successful create, read, update, and delete requests using `/docs` or an HTTP client.
