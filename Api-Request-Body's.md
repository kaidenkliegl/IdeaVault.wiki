**Authentication:**
_POST /api/auth/signup_
{
  "email": "user@email.com",
  "username": "JohnDoe",
  "password": "secret"
}

_POST /api/auth/login_
{
  "email": "user@email.com",
  "password": "secret"
}

**Notebooks:**
_POST /api/notebooks_
{
  "name": "Personal"
}

PUT /api/notebooks/:id
{
  "name": "Updated Name"
}

**Notes: **
_POST /api/notebooks/:notebookId/notes_
{
  "title": "New Note",
  "content": "This is my note content"
}

_PUT /api/notes/:id_
{
  "title": "Updated",
  "content": "Updated content"
}

**Tasks: **
_POST /api/notes/:noteId/tasks_
{
  "content": "Call Bob"
}

_PUT /api/tasks/:id_
{
  "content": "Call Alice",
  "is_complete": true
}

**Tags: **
_POST /api/tags_
{
  "name": "work"
}

_PUT /api/tags/:id_
{
  "name": "personal"
}
