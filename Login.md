# POST /api/login

## 1. Sumary

Login user with username and password

## 2. Optional query parameters

None

## 3. Body parameters

| Parameter name | Description | Input requirement |
| -----          |    -----    |     -----     |
| username       | String      | not null      |
| password       | String      | not null      |

## 4. Respone data when success

```
{
  token: String # user access token
}
```

## 5. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | User login successfully, get access token in respone.data      |
| 400 Bad Request Error  | Wrong credentials provided |
