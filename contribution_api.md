# Creating a Contribution

```HTTP
POST /api/create/contribution HTTP/1.1
Host: localhost:3000
Content-Type: application/json
Authorization: Bearer <JWT_TOKEN>
{
    "name": "<CONTRIBUTION_NAME>",
    "type": "<CONTRIBUTION_TYPE>",
    "amount":   "<NUMERIC_VALUE>" 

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
        "amount": "<NUMERIC_VALUE>",
        "belongsToId": "<USER_ID>",
        "createdAt": "<TIMESTAMP>",
        "approvedBy": "<LIST_OF_USER_ID>",
        "passed": "<BOOLEAN>"
    }
}
```
Failure Response: 
```json
{
    "message": "Could not create Contribuion"
}
```
# Deleting a Contribution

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
        "amount": "<NUMERIC_VALUE>",
        "belongsToId": "<USER_ID>",
        "createdAt": "<TIMESTAMP>",
        "approvedBy": "<LIST_OF_USER_ID>",
        "passed": "<BOOLEAN>"
    }
}
```
Failure response: 
```json
{
    "message": "Could not delete contribution"
}
```

# Approving a Contributin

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
        "amount": "<NUMERIC_VALUE>",
        "belongsToId": "<USER_ID>",
        "createdAt": "<TIMESTAMP>",
        "approvedBy": "<LIST_OF_USER_ID>",
        "passed": "<BOOLEAN>"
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
