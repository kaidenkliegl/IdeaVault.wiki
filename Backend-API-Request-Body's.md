## Authentication 
| Method         | Endpoint                 | Request Body Example
|----------------|--------------------------|----------------------------------------------------|
| POST           | /api/auth/signup         | { "email": "user@email.com", "username": "JohnDoe", "password": "secret" }
| POST           | /api/auth/login          | { "email": "user@email.com", "password": "secret" }
| POST           | /api/auth/logout         | _No request body_
| GET            | /api/auth/me             | _No request body_


