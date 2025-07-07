## Frontend Routes

### Authentication

| Path     | Component   | Description                              |
|----------|-------------|------------------------------------------|
| /login   | `LoginPage`  | Login form              |
| /signup  | `SignupPage` | Signup form           |
| /        | `HomePage` | Home page when logged in |

---

### Notebooks

| Path                       | Component         | Description                           |
|----------------------------|------------------|---------------------------------------|
| /notebooks                 | `NotebookList`    | Displays all user notebooks           |
| /notebooks/:notebookId     | `NotebookDetails` | Shows all notes in a notebook |
| /notebooks/new             | `NotebookForm`    | Form to create a new notebook         |
| /notebooks/:notebookId/edit | `NotebookForm`    | Form to edit an existing notebook     |

---

### Notes

| Path                                 | Component       | Description                          |
|--------------------------------------|----------------|--------------------------------------|
| /notebooks/:notebookId/notes/new     | `NoteForm`     | Form to create a new note in a notebook |
| /notes/:noteId                       | `NoteDetails`  | View a single note    |
| /notes/:noteId/edit                  | `NoteForm`     | Form to edit a note                  |

---

### Tasks

| Path            | Component      | Description                        |
|-----------------|----------------|------------------------------------|
| /tasks          | `TaskList`     | Displays all user tasks            |
| /tasks/new      | `TaskForm`     | Form to create a new task          |
| /tasks/:taskId/edit | `TaskForm` | Form to edit an existing task      |

---

### Tags

| Path             | Component      | Description                           |
|------------------|----------------|---------------------------------------|                    |
| /tags/:tagId     | `TagDetails`   | View all notes with a specific tag    |
| /tags/:tagId/edit | `TagForm`     | Edit tag name            |
