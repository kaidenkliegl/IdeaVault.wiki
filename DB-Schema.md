![real Zentry schema ](https://github.com/user-attachments/assets/b0f0aed4-fabd-4fed-b3f7-8b9c4aa6dc9c)

#  Database Schema


---

## Users

| Column Name    | Data Type | Details                             |
|----------------|-----------|-----------------------------------|
| id             | INT       | Primary key, auto-increment       |
| email          | VARCHAR   | Unique, required, indexed                  |
| password_hash  | TEXT      | Hashed password                   |
| first_name     | VARCHAR   | User's first name                 |
| last_name      | VARCHAR   | User's last name                  |
| created_at     | TIMESTAMP | Set when user is created          |
| updated_at     | TIMESTAMP | Updated whenever user is modified |

### Column Descriptions

- **id**: A unique integer that identifies each user. Automatically increments.
- **email**: User's email address. Must be unique and is required for login.
- **password_hash**: The hashed password string used for user authentication.
- **first_name**: The user's given (first) name.
- **last_name**: The user's family (last) name.
- **created_at**: Timestamp marking when the user was created.
- **updated_at**: Timestamp marking when the user was last updated.

### Associations

- **User has many Notebooks**  
  Each user can own multiple notebooks. The `notebooks` table has a `user_id` foreign key linking to `users.id`.
  
- **User has many Tasks**  
  Each user can have multiple tasks. The `tasks` table has a `user_id` foreign key linking to `users.id`.
  
- **User has many Tags**  
  Each tag is created by a user. The `tags` table has a `user_id` foreign key linking to `users.id`.
  
- **User belongs to Role** *(if implemented)*  
  Each user has one role assigned via a `role_id` foreign key column in the `users` table referencing `roles.id`.
  
- **User has many Posts, Comments, Likes** *(optional, if these tables exist)*  
  The `posts`, `comments`, and `likes` tables have `user_id` foreign keys linking to `users.id`.

---

## Notebooks

| Column Name   | Data Type   | Details                                |
|---------------|-------------|----------------------------------------|
| id            | INT         | Primary key, auto-increment            |
| user_id       | INT         | Foreign key → users(id)  , indexed              |
| name          | VARCHAR     | Notebook name                          |
| created_at    | TIMESTAMP   | When notebook was created              |
| updated_at    | TIMESTAMP   | When notebook was last updated         |

### Column Descriptions

- **id**: Unique identifier for each notebook. Auto-increments.
- **user_id**: Foreign key referencing the user who owns the notebook.
- **name**: The title or name of the notebook.
- **created_at**: Timestamp of when the notebook was created.
- **updated_at**: Timestamp of the last update to the notebook.

### Associations

- **Notebook belongs to User**  
  Each notebook is owned by one user, linked by `user_id` to `users.id`.
  
- **Notebook has many Notes**  
  Each notebook contains multiple notes. The `notes` table has a `notebook_id` foreign key referencing `notebooks.id`.

---

## Notes

| Column Name   | Data Type   | Details                                |
|---------------|-------------|----------------------------------------|
| id            | INT         | Primary key, auto-increment            |
| notebook_id   | INT         | Foreign key → notebooks(id), indexed            |
| title         | VARCHAR     | Optional title                         |
| content       | TEXT        | Note content                           |
| created_at    | TIMESTAMP   | When note was created                  |
| updated_at    | TIMESTAMP   | When note was last updated             |

### Column Descriptions

- **id**: Unique identifier for each note. Auto-increments.
- **notebook_id**: Foreign key linking the note to its notebook.
- **title**: Optional title of the note.
- **content**: The main content of the note.
- **created_at**: Timestamp when the note was created.
- **updated_at**: Timestamp of the note’s last update.

### Associations

- **Note belongs to Notebook**  
  Each note belongs to one notebook via `notebook_id`.
  
- **Note has many Tasks** *(if applicable)*  
  Tasks may be linked to notes via `note_id`.
  
- **Note has many Tags through note_tags**  
  Many-to-many relationship with tags through the `note_tags` join table.

---

## Tasks

| Column Name   | Data Type   | Details                                |
|---------------|-------------|----------------------------------------|
| id            | INT         | Primary key, auto-increment            |
| user_id       | INT         | Foreign key → users(id), indexed                |
| note_id       | INT         | Foreign key → notes(id), nullable, indexed     |
| content       | TEXT        | Task description                       |
| is_complete   | BOOLEAN     | Task completion status                 |
| created_at    | TIMESTAMP   | When task was created                  |
| updated_at    | TIMESTAMP   | When task was last updated             |

### Column Descriptions

- **id**: Unique identifier for each task. Auto-increments.
- **user_id**: Foreign key linking the task to its owner (user).
- **note_id**: Optional foreign key linking the task to a note.
- **content**: Description of the task.
- **is_complete**: Boolean flag indicating if the task is completed.
- **created_at**: Timestamp when the task was created.
- **updated_at**: Timestamp of the last update.

### Associations

- **Task belongs to User**  
  Each task is owned by one user (`user_id`).
  
- **Task optionally belongs to Note**  
  Tasks may be linked to a note via `note_id`.

---

## Tags

| Column Name   | Data Type   | Details                                |
|---------------|-------------|----------------------------------------|
| id            | INT         | Primary key, auto-increment            |
| name          | VARCHAR     | Tag name                               |
| user_id       | INT         | Foreign key → users(id), indexed               |

### Column Descriptions

- **id**: Unique identifier for each tag. Auto-increments.
- **name**: The name of the tag.
- **user_id**: Foreign key referencing the user who created the tag.

### Associations

- **Tag belongs to User**  
  Each tag is created by one user.
  
- **Tag has many Notes through note_tags**  
  Many-to-many relationship with notes via the `note_tags` join table.

---

## note_tags (Join Table)

| Column Name   | Data Type   | Details                                |
|---------------|-------------|----------------------------------------|
| note_id       | INT         | Foreign key → notes(id), indexed               |
| tag_id        | INT         | Foreign key → tags(id) , indexed               |
| Primary Key   | (note_id, tag_id) | Composite primary key            |

### Column Descriptions

- **note_id**: Foreign key linking to a note.
- **tag_id**: Foreign key linking to a tag.
- **Primary Key**: Composite key consisting of both `note_id` and `tag_id` ensuring unique associations.

### Associations

- **Join table linking Notes and Tags**  
  Enables many-to-many relationships:  
  - One note can have multiple tags  
  - One tag can belong to multiple notes

---
