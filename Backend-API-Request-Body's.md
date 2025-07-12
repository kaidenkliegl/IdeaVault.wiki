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
| GET            | /api/notebooks      | { "name": "Personal" }
| POST           | /api/notebooks      | { "name": "Updated Name" }
| GET            | /api/notebooks/:id  | _No request body_
| PUT            | /api/notebooks/:id  | _No request body_
| DELETE         | /api/notebooks/:id  | _No request body_



## Notes
| Method         | Endpoint                             | Request Body Example
|----------------|--------------------------------------|---------------------------------------------|
| GET            | /api/notebooks/:notebookId/notes     | { "title": "New Note", "content": "This is my note" }
| POST           | /api/notebooks/:notebookId/notes     | { "title": "Updated", "content": "Updated content" }
| GET            | /api/notes/:id                       | _No request body_
| PUT            | /api/notes/:id                       | _No request body_
| DELETE         | /api/notes/:id                       | _No request body_



## Tasks
| Method         | Endpoint                             | Request Body Example
|----------------|--------------------------------------|--------------------------------------------------------|
| GET            | /api/tasks                           | { "content": "Call Bob" }
| POST           | /api/notes/:noteId/tasks             | { "content": "Call Alice", "is_complete": true }
| PUT            | /api/tasks/:id                       | _No request body_
| DELETE         | /api/tasks/:id                       | _No request body_




## Tags
| Method         | Endpoint                             | Request Body Example
|----------------|--------------------------------------|------------------------------------------|
| GET            | /api/tags                            | { "name": "work" }
| POST           | /api/tags                            | { "name": "personal" }
| PUT            | /api/tags/:id                        | _No request body_
| DELETE         | /api/tags/:id                        | _No request body_




## Tagging notes
| Method         | Endpoint                             | Request Body Example
|----------------|--------------------------------------|-------------------------------------------|
| POST           | /api/notes/:noteId/tags/:tagId       | _No request body_
| DELETE         | /api/notes/:noteId/tags/:tagId       | _No request body_
