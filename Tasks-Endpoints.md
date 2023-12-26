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
| title  | The name/title of the task | String | |
| description | A description for the task | String|undefined | |
| completed | Indicates whether the task has been marked complete | Boolean|undefined | | 


## Create a Task
Creates and returns a new task

### Request URL
``` 
POST https://taskerly-server-9065de8e6824.herokuapp.com/api/tasks 
```

### Body Parameters
| Parameter | Description | Type | Required? | Notes |
| ------------- | ------------- |-------------|-------------| -------------|
| ------------- | ------------- |-------------|-------------| -------------|


### Example Request
```
```

### Response

| Attribute| Description | Type |
| ------------- | ------------- | ------------- |


### Example Response

```
```
