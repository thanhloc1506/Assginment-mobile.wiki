# Post /api/users/register

## 1. Summary

Register new user by:
 - username
 - password
 - email # must be verified email

## 2. Optional Parameters

None

## 3. Body parameters

| Parameter name | Description | Input requirement |
| -----          |    -----    |         -----     |
| username       | string      | not null      |
| email       | email      | not null      |
| password       | string      | not null      |
| confirmPassword       | string      | not null      |

## 4. Respone data when success

```
{
  success: true,
  statusCode: 201,
  result: {
     accessToken: string,
     user: USER_DATA  # User's data without password
  }
}
```

## 5. Response Code

| Response Code | Description |
| -----          |    -----    |
| 201 OK      | Sign Up user success      |
| 400 Bad Request Error  |Your Email has been taken! <br> Your Username has been taken! <br>Password and Confirmation are not identical. |
| 500 Internal Server Error | Something went wrong in server side |
