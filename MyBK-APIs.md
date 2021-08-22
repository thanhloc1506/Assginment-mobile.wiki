# MyBK APIs
## API sent from app via GET/POST/PUT/DELETE with:
#### 1. Content-Type: 
          - application/json (in body) 
          - multipart/form-data if it requires file attachment (such as avatar for profile)
#### 2. ApiUrl: Protocol/Hostname/api/entityName/...
          - Example: http://localhost:5000/api/users/login
#### 3. Accept: response format in application/json. In any case including error/exception, server MUST maintain following json format: 
 - Respone when success:
``` 
 {
    success: true,
    statusCode: number, 
    result: DATA
 }
```
 - Response when have error/exception
```
 {
    success: false,
    statusCode: number,
    error: string
 }
```
#### 4. Status code: [Follow list](https://www.tutorialspoint.com/http/http_status_codes.htm) 