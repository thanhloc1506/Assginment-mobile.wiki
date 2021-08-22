# Post /api/sign-up

## 1. Summary

Sign Up new user by:
 - username
 - password
 - email # must be verify email

## 2. Optional Parameters

None

## 3. Body parameters

| Parameter name | Description | Input requirement |
| -----          |    -----    |         -----     |
| username       | String      | not null      |
| email       | String      | not null      |
| password       | String      | not null      |
| confirmPassword       | String      | not null      |

## 4. Respone data when success

```
{
  success: true,
  statusCode: 201,
  result: {
     accessToken: string,
     user: {
       uid: number,
       username: string,
       email: string,
       created_at: String # ISO Date
       updated_at: String # ISO Date
     }
  }
}
```

## 5. Response Code

| Response Code | Description |
| -----          |    -----    |
| 201 OK      | Sign Up user success      |
| 400 Bad Request Error  |Your Email has been taken! <br> Your Username has been taken! <br>Password and Confirmation are not identical. |
| 500 Internal Server Error | Something went wrong in server side |
