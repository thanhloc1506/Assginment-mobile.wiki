# POST /api/users/login

## 1. Sumary

Login user with username and password

## 2. Query parameters

None

## 3. Body parameters

| Parameter name | Description | Input requirement |
| -----          |    -----    |     -----     |
| username       | String      | not null      |
| password       | String      | not null      |

## 4. Respone data when success

```
{
  success: true,
  statusCode: 200,
  result: {
     accessToken: String # user access token
     user: USER_DATA  # User's data without password
  }
}
```

## 5. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | User login successfully, get access token in respone.data      |
| 400 Bad Request Error  | Wrong credentials provided |
| 500 Internal Server Error  | Somethine went wrong at server side |
