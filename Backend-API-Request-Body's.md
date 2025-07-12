Authentication Request Bodies:
<html>
<body>
<!--StartFragment--><html><head></head><body>
Method | Endpoint | Request Body Example
-- | -- | --
POST | /api/auth/signup | { "email": "user@email.com", "username": "JohnDoe", "password": "secret" }
POST | /api/auth/login | { "email": "user@email.com", "password": "secret" }
POST | /api/auth/logout | No request body
GET | /api/auth/me | No request body

</body></html><!--EndFragment-->
</body>
</html>


