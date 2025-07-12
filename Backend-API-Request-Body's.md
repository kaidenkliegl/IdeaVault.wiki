---
## Authentication 
| Method         | Endpoint                 | Request Body Example
|----------------|--------------------------|----------------------------------------------------|
| POST           | /api/auth/signup         | { "email": "user@email.com", "username": "JohnDoe", "password": "secret" }
| POST           | /api/auth/login          | { "email": "user@email.com", "password": "secret" }
| POST           | /api/auth/logout         | _No request body_
| GET            | /api/auth/me             | _No request body_



## Notebooks
| Method         | Endpoint            | Request Body Example
|----------------|---------------------|-------------------------------------------|
| GET            | /api/notebooks      | _No request body_
| POST           | /api/notebooks      | { "name": "Personal" }
| GET            | /api/notebooks/:id  | _No request body_
| PUT            | /api/notebooks/:id  | { "name": "Updated Name" }
| DELETE         | /api/notebooks/:id  | _No request body_



## Notes
| Method         | Endpoint                             | Request Body Example
|----------------|--------------------------------------|---------------------------------------------|
| GET            | /api/notebooks/:notebookId/notes     | _No request body_
| POST           | /api/notebooks/:notebookId/notes     | { "title": "New Note", "content": "This is my note" }
| GET            | /api/notes/:id                       | _No request body_
| PUT            | /api/notes/:id                       |  { "title": "Updated", "content": "Updated content" }
| DELETE         | /api/notes/:id                       | _No request body_



## Tasks
| Method         | Endpoint                             | Request Body Example
|----------------|--------------------------------------|--------------------------------------------------------|
| GET            | /api/tasks                           | _No request body_
| POST           | /api/notes/:noteId/tasks             | { "content": "Call Bob" }
| PUT            | /api/tasks/:id                       | { "content": "Call Alice", "is_complete": true }
| DELETE         | /api/tasks/:id                       | _No request body_




## Tags
| Method         | Endpoint                             | Request Body Example
|----------------|--------------------------------------|------------------------------------------|
| GET            | /api/tags                            | _No request body_
| POST           | /api/tags                            | { "name": "work" }
| PUT            | /api/tags/:id                        | { "name": "personal" }
| DELETE         | /api/tags/:id                        | _No request body_




## Tagging notes
| Method         | Endpoint                             | Request Body Example
|----------------|--------------------------------------|-------------------------------------------|
| POST           | /api/notes/:noteId/tags/:tagId       | _No request body_
| DELETE         | /api/notes/:noteId/tags/:tagId       | _No request body_

---

# *Bonus Features*
## Filtering and Searching
| Method         | Endpoint                                | Expected Response Example (JSON)
|----------------|-----------------------------------------|-------------------------------------|
| GET            | /api/notes?tag=...&notenook=...         | _No request body_(uses query params)
| GET            | /api/notes/search?q=...                 | _No request body_(uses query params)
---
## Things to note
- GET routes never have a request body; use query parameters for any filters or search options.
- POST and PUT routes require a JSON request body—see each endpoint’s documentation for required fields.
- All routes require authentication; include credentials/cookies as needed.
- Always use JSON format for request and response bodies unless otherwise specified.
- On errors, return a JSON object with an error or message field and an appropriate HTTP status code (e.g., 400, 401, 404)
- For lists, return arrays under a plural key (e.g., "notes": [...]).
- For single resources, return an object under a singular key (e.g., "note": {...}).

