...

## Endpoints 

| Method | Endpoint  | Description |
| ------------- | ------------- |-------------|
| POST | `/api/tasks`| Creates and returns a new task |
| GET | `/api/tasks` | Returns the authenticated user's tasks  |
| DELETE | `/api/tasks/:id` | Deletes the specified task    |

## The Task Object
| Attribute | Description | Type | Notes |
| ------------- | ------------- |-------------|-------------|
| taskId | The task's unique identifier | String | |
| title  | The task's title | String | |
| description | A description of the task | String / undefined | |
| completed | Indicates whether the task has been marked complete | Boolean / undefined | | 


## Create a Task
Creates a task and returns a new task object

### Request URL
``` 
POST https://taskerly-server-9065de8e6824.herokuapp.com/api/tasks 
```
### Headers
| Header Name | Required | Value | Notes |
| ------------- | ------------- |-------------|-------------|
| Authorization | Required | `Bearer {access_token}` | |
| Content-Type  | Required | 'application/json' | |

### Body Parameters
| Parameter | Description | Type | Required? | Notes |
| ------------- | ------------- |-------------|-------------| -------------|
| title | A title for the task | String |Required| |
| description | A description for the task | String | Optional | |


### Example Request
```
curl POST -X https://taskerly-server-9065de8e6824.herokuapp.com/api/tasks
-H Authorization: `Bearer {access_token}`
--data `{
    "title": "Allow users to change their password",
    "description": "Option should always be available from their account page."
}`
```

### Response
Returns a new [task object](#the-task-object).

### Example Response

```
{
  "taskId": "ba20bd62-5391-4a75-8a1d-78544ec9e998",
  "title": "Allow users to change their password",
  "description": "Option should always be available from their account page."
}
```
