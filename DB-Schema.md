![real Zentry schema ](https://github.com/user-attachments/assets/b0f0aed4-fabd-4fed-b3f7-8b9c4aa6dc9c)

#  Database Schema

## users

| Column Name     | Data Type   | Details                                |
|-----------------|-------------|----------------------------------------|
| id              | INT         | Primary key, auto-increment            |
| email           | VARCHAR     | Unique, required                       |
| password_hash   | TEXT        | Hashed password                        |
| first_name      | VARCHAR     | User's first name                      |
| last_name       | VARCHAR     | User's last name                       |
| created_at      | TIMESTAMP   | Set when user is created               |
| updated_at      | TIMESTAMP   | Updated whenever user is modified      |

## notebooks

| Column Name   | Data Type   | Details                                |
|---------------|-------------|----------------------------------------|
| id            | INT         | Primary key, auto-increment            |
| user_id       | INT         | Foreign key → users(id)                |
| name          | VARCHAR     | Notebook name                          |
| created_at    | TIMESTAMP   | When notebook was created              |
| updated_at    | TIMESTAMP   | When notebook was last updated         |

## notes

| Column Name   | Data Type   | Details                                |
|---------------|-------------|----------------------------------------|
| id            | INT         | Primary key, auto-increment            |
| notebook_id   | INT         | Foreign key → notebooks(id)            |
| title         | VARCHAR     | Optional title                         |
| content       | TEXT        | Note content                           |
| created_at    | TIMESTAMP   | When note was created                  |
| updated_at    | TIMESTAMP   | When note was last updated             |

## tasks

| Column Name   | Data Type   | Details                                |
|---------------|-------------|----------------------------------------|
| id            | INT         | Primary key, auto-increment            |
| user_id       | INT         | Foreign key → users(id)                |
| note_id       | INT         | Foreign key → notes(id), nullable      |
| content       | TEXT        | Task description                       |
| is_complete   | BOOLEAN     | Task completion status                 |
| created_at    | TIMESTAMP   | When task was created                  |
| updated_at    | TIMESTAMP   | When task was last updated             |

##  tags

| Column Name   | Data Type   | Details                                |
|---------------|-------------|----------------------------------------|
| id            | INT         | Primary key, auto-increment            |
| name          | VARCHAR     | Tag name                               |
| user_id       | INT         | Foreign key → users(id)                |

##  note_tags (Join Table)

| Column Name   | Data Type   | Details                                |
|---------------|-------------|----------------------------------------|
| note_id       | INT         | Foreign key → notes(id)                |
| tag_id        | INT         | Foreign key → tags(id)                 |
| Primary Key   | (note_id, tag_id) | Composite primary key            |

