Welcome to the RooMates-backend wiki!
# SignIn and SignUp
## Sign Up
Signing up in Roommates is 3 step process:
1. Request sign up with a username and email
2. Get verification link through email
3. Complete sign up

## Requesting Sign Up
```HTTP
POST /request_signup HTTP/1.1
Host: <HOST:PORT>
Content-Type: application/json

{
    "username": "<USERNAME>",
    "email": "<EMAIL>"
}
```
Success Response
```json
{"message":"Check your email for verification link."}
```
Failure Response
```json
{"message":"USERNAME ERROR"}
```
```json
{"message":"EMAIL ERROR"}
```
### Completing Sign Up
```HTTP
POST /signup HTTP/1.1
Host: <HOST:PORT>
Content-Type: multipart/form-data; boundary=---Boundry
Origin: frontendhost:port

-----Boundry
Content-Disposition: form-data; name="password"
<PASSWORD>

-----Boundry
Content-Disposition: form-data; name="profile"; filename="PROFILEPICTURE.PNG"
Content-Type: application/octet-stream
<PROFILEPICTURE IMAGE DATA>

-----Boundry
Content-Disposition: form-data; name="token"
<SIGNUP_TOKEN>
-----Boundry--

```
Success Response
```json
{
    "username": "<USERNAME>",
    "email": "<EMAIL>",
    "id": "<USER_ID>",
    "token": "<JWT_TOKEN>"
}
```
Failure Respone
```json
{"message":"EXPIRED"}
```

## Reset Pasword
Reseting password is 3 step process in roommates: 
1. Request reset
2. Get reset password link/token
3. Reset password

## Request reset password
```HTTP
POST /request_reset HTTP/1.1
Host: <HOST:PORT>
Content-Type: application/json
Content-Length: 39

{
    "email": "<EMAIL>"
}
```
Success Response
```json
{"message":"reset link sent"}
```
Failure Response
```json
{"message":"No such user"}
```

## Complete reseting password
```HTTP
POST /reset_password HTTP/1.1
Host: <HOST:PORT>
Content-Type: application/json

{
    "token": "<RESET_PASSWORD_TOKEN>",
    "newPassword": "<NEW_PASSWORD>"
}
```
Success Response
```json
{"message":"Password reset successfull"}
```
Failure Response
```json
{"message":"expired"}
```
## Sign In
```HTTP
POST /signin HTTP/1.1
Host: <HOST:PORT>
Content-Type: application/json
Content-Length: 59

{
    "username": "<USERNAME>",
    "password": "<PASSWORD>"
}
```
Success Response
```json
{
    "token": "<JWT_TOKEN>",
    "user": {
        "username": "<USERNAME>",
        "id": "<USER_ID>"
    }
}
```
Failure Response
```json
{
    "message": "Incorrect username or password"
}
```

# Contribution API
## Creating a Contribution

```HTTP
POST /api/create/contribution HTTP/1.1
Host: localhost:3000
Content-Type: application/json
Authorization: Bearer <JWT_TOKEN>
{
    "name": "<CONTRIBUTION_NAME>",
    "type": "<CONTRIBUTION_TYPE>",
    "amount":   <NUMERIC_VALUE> 

}
```
CONTRIBUTION_TYPE is defined in [routes.ts](../src/router.ts)
Success Response: 
```json
{
    "contribution": {
        "id": "<CONTRIBUTION_ID>",
        "name": "<CONTRIBUTION_NAME>",
        "type": "<CONTRIBUTION_TYPE>",
        "amount": <NUMERIC_VALUE>,
        "belongsToId": "<USER_ID>",
        "createdAt": "<TIMESTAMP>",
        "approvedBy": <LIST_OF_USER_ID>,
        "passed": <BOOLEAN>
    }
}
```
Failure Response: 
```json
{
    "message": "Could not create Contribuion"
}
```
## Deleting a Contribution

```HTTP
DELETE /api/contribution/<CONTRIBUTION_ID> HTTP/1.1
Host: localhost:3000
Content-Type: application/json
Authorization: Bearer <JWT_TOKEN>
```
Success response: 
```json
{
    "deleted": {
        "id": "<CONTRIBUTION_ID>",
        "name": "<CONTRIBUTION_NAME>",
        "type": "<CONTRIBUTION_TYPE>",
        "amount": <NUMERIC_VALUE>,
        "belongsToId": "<USER_ID>",
        "createdAt": "<TIMESTAMP>",
        "approvedBy": <LIST_OF_USER_ID>,
        "passed": <BOOLEAN>
    }
}
```
Failure response: 
```json
{
    "message": "Could not delete contribution"
}
```

## Approving a Contributin

```HTTP
POST /api/contribution/approve/<CONTRIBUTION_ID> HTTP/1.1
Host: localhost:3000
Content-Type: application/json
Authorization: Bearer <JWT_TOKEN>
```
Success response: 
```json
{
    "updatedContribution": {
        "id": "<CONTRIBUTION_ID>",
        "name": "<CONTRIBUTION_NAME>",
        "type": "<CONTRIBUTION_TYPE>",
        "amount": <NUMERIC_VALUE>,
        "belongsToId": "<USER_ID>",
        "createdAt": "<TIMESTAMP>",
        "approvedBy": <LIST_OF_USER_ID>,
        "passed": <BOOLEAN>
    }
}

```
Failure response
```json
{
    "message": "Contribution not found"
}
```
```json
{
    "message": "already approved"
}
```
