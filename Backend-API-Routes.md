# Backend API Routes

---
## Authentication 
| Method         | Endpoint                 | Description              |
|----------------|--------------------------|--------------------------|
| POST           | /api/auth/signup         | Register a new user      |
| POST           | /api/auth/login          | Log in a user            |
| POST           | /api/authlogout          | Logout of current user   |
| GET            | api/auth/me              | Get session user         |



## Notebooks
| Method         | Endpoint            | Description                             |
|----------------|---------------------|-----------------------------------------|
| GET            | /api/notebooks      | List all notebooks for current user     |
| POST           | /api/notebooks      | Create a new notebook                   |
| GET            | /api/notebooks/:id  | Get one notebook with notes             |
| PUT            | /api/notebooks/:id  | Update notebook name                    |
| DELETE         | /api/notebooks/:id  | Delete a notebook                       |



## Notes
| Method         | Endpoint                             | Description                         |
|----------------|--------------------------------------|-----------------------------------  |
| GET            | /api/notebooks/:notebookId/notes     | List all notes for current user     |
| POST           | /api/notebooks/:notebookId/notes     | Create a new note within notebook   |
| GET            | /api/notes/:id                       | Get a single note with (tasks/tags) |
| PUT            | /api/notes/:id                       | Update note (title/name)            |
| DELETE         | /api/notes/:id                       | Delete a note                       |



## Tasks
| Method         | Endpoint                             | Description                         |
|----------------|--------------------------------------|-----------------------------------  |
| GET            | /api/tasks                           | List all tasks for current user     |
| POST           | /api/notes/:noteId/tasks             | Create a new task for note          |
| PUT            | /api/tasks/:id                       | Update a task (content/status       |
| DELETE         | /api/tasks/:id                       | Delete a task                       |




## Tags
| Method         | Endpoint                             | Description                         |
|----------------|--------------------------------------|-----------------------------------  |
| GET            | /api/tags                            | List all tags for current user      |
| POST           | /api/tags                            | Create a new tag                    |
| PUT            | /api/tags/:id                        | Update tag name                     |
| DELETE         | /api/tags/:id                        | Delete a tag                        |




## Tagging notes
| Method         | Endpoint                             | Description                         |
|----------------|--------------------------------------|-----------------------------------  |
| POST           | /api/notes/:noteId/tags/:tagId       | Add tag to note                     |
| DELETE         | /api/notes/:noteId/tags/:tagId       | Remove tag from note                |


---
# *Bonus Features*
## Filtering and Searching
| Method         | Endpoint                                | Description                       |
|----------------|-----------------------------------------|-----------------------------------|
| GET            | /api/notes?tag=...&notenook=...         | Filter notes by tag/notebook      |
| GET            | /api/notes/search?q=...                 | Search note by keyword            |
---
## Things to note
- All routes require authentication and are scoped for the current user
- Nested routes (notes within notebooks) clarify resource relationships
- Tagging is managed via dedicated endpoints and for adding/removing tags from notes
- Filtering and search query parameters


