# Creating a Task

```HTTP
POST /api/create/task HTTP/1.1
Host: localhost:3000
Content-Type: application/json
Authorization: Bearer <JWT_TOKEN>
{
    "name": "<TASK_NAME>",
    "assignToId": "<USER_ID>"

}
```
Success Response: 
```json
{
    "task": {
        "id": "<TASK_ID>",
        "name": "<TASK_NAME>",
        "belongsToId": "<USER_ID>",
        "schedule": "<TIMESTAMP>",
        "status": "Pending|Completed|Missing"
    }
}
```
Failure Response: 
```json
{
    "message": "Could not create Task"
}
```
# Deleting a Task

```HTTP
DELETE /task/<TASK_ID> HTTP/1.1
Host: localhost:3000
Content-Type: application/json
Authorization: Bearer <JWT_TOKEN>
```
Success response: 
```json
{
    "deletedTask": {
        "id": "<TASK_ID>",
        "name": "<TASK_NAME>",
        "schedule": "<TIMESTAMP>",
        "belongsToId": "<USER_ID>",
        "status": "Pending|Missed|Completed"
    }
}
```
Failure response: 
```json
{
    "message": "Could not delete task"
}
```

# Fetching task

```HTTP
POST /api/task/ HTTP/1.1
Host: localhost:3000
Content-Type: application/json
Authorization: Bearer <JWT_TOKEN>
{
   "page": 1

}
```
Success response:
```json
{
    "tasks": [{
        "id": "<TASK_ID>",
        "name": "<TASK_NAME>",
        "belongsToId": "<USER_ID>",
        "schedule": "<TIMESTAMP>",
        "status": "Pending|Completed|Missing"
    }]
}
```
Failure response
```json
{
    "message": "Task not found"
}
```
```json
{
    "message": "already approved"
}
```
