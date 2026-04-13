# API Test Cases

## TC001 - Get Users List
Method: GET  
URL: https://reqres.in/api/users?page=2  

Expected Result:
- Status code 200
- List of users returned

---

## TC002 - Get Single User
Method: GET  
URL: https://reqres.in/api/users/2  

Expected Result:
- Status code 200
- User data returned

---

## TC003 - Login API
Method: POST  
URL: https://reqres.in/api/login  

Body:
{
  "email": "eve.holt@reqres.in",
  "password": "cityslicka"
}

Expected Result:
- Status code 200
- Token returned in response
