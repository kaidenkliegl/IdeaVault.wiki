<html>
<body>
<!--StartFragment--><h2 data-start="90" data-end="126"><strong data-start="93" data-end="126">Authentication Request Bodies</strong></h2>
<div class="_tableContainer_80l1q_1"><div tabindex="-1" class="_tableWrapper_80l1q_14 group flex w-fit flex-col-reverse">
Method | Endpoint | Request Body Example
-- | -- | --
POST | /api/auth/signup | { "email": "user@email.com", "username": "JohnDoe", "password": "secret" }
POST | /api/auth/login | { "email": "user@email.com", "password": "secret" }
POST | /api/auth/logout | No request body
GET | /api/auth/me | No request body

</div></div><!--EndFragment-->
</body>
</html>