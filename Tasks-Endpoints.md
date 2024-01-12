The Tasks API endpoints allow you create, get, and delete your own tasks.

## Endpoints 

| Method | Endpoint  | Description |
| ------------- | ------------- |-------------|
| POST | `/api/tasks`| Creates and returns a new task |
| GET | `/api/tasks` | Returns the authenticated user's tasks  |
| GET | `/api/tasks/:id` | Returns the specified task |
| PUT | `/api/tasks/:id` | Updates the task with the data provided |
| DELETE | `/api/tasks/:id` | Deletes the specified task    |

## The Task Object
| Attribute | Description | Type | Notes |
| ------------- | ------------- |-------------|-------------|
| taskId | The task's unique identifier | String | |
| title  | The task's title | String | |
| description | A description of the task | String | |
| completed | Indicates whether the task has been marked complete | Boolean / null| | 
| createdBy | The unique identifier associated with the user that created the task | String | |
| createdAt | Marks the date and time at which the task was created | String | Timestamps use ISO format |
| updatedAt | Marks the date and time at which the task was last updated| String | Timestamps use ISO format|
| completedAt | Marks the date and time at which the task was marked as complete | String / null | Timestamps use ISO format |


## Create a Task
Creates a task and returns a new task object

### Request Method and URL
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
curl POST -X https://taskerly-server-9065de8e6824.herokuapp.com/api/tasks \
-H Authorization: `Bearer {access_token}` \
-H Content-Type 'application/json` \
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
  "description": "Option should always be available from their account page.",
  "completed": null,
  "createdBy": "51beab82-37ed-4bd3-c99b-9bc3487e07t3",
  "createdAt": "2023-12-26T22:54:01.804Z",
  "updatedAt": "2023-12-26T22:54:01.804Z",
  "completedAt": null
}
```

## Get All Tasks
Returns an array of [task objects](#the-task-object) associated with the authenticated user

### Request Method and URL
``` 
GET https://taskerly-server-9065de8e6824.herokuapp.com/api/tasks 
```
### Headers
| Header Name | Required | Value | Notes |
| ------------- | ------------- |-------------|-------------|
| Authorization | Required | `Bearer {access_token}` | |

### Example Request
```
curl GET -X https://taskerly-server-9065de8e6824.herokuapp.com/api/tasks \
-H Authorization: `Bearer {access_token}`
```

### Response
Returns an array of [task objects](#the-task-object) associated with the authenticated user

### Example Response
```
[
  {
     "taskId": "ba20bd62-5391-4a75-8a1d-78544ec9e998",
     "title": "Allow users to change their password",
     "description": "Option should always be available from their account page.",
     "completed": null,
     "createdBy": "51beab82-37ed-4bd3-c99b-9bc3487e07t3",
     "createdAt": "2023-12-26T22:54:01.804Z",
     "updatedAt": "2023-12-26T22:54:01.804Z",
     "completedAt": null
  },
  {...},
  {...}
]
```

## Get a Task
Returns an object representing the specified task

### Request Method and URL
``` 
GET https://taskerly-server-9065de8e6824.herokuapp.com/api/tasks/:id
```
### Headers
| Header Name | Required | Value | Notes |
| ------------- | ------------- |-------------|-------------|
| Authorization | Required | `Bearer {access_token}` | |

### Resource Parameters
| Parameter | Description | Type | Required? |
|-----------|-------------|------|-----------|
|id| The task's id (taskId on a [task object](#the-task-object)) | String | Required |

### Example Request
```
curl GET -X https://taskerly-server-9065de8e6824.herokuapp.com/api/tasks/e4879baa-413f-43d9-8bed-91811049c8d7 \
-H Authorization: `Bearer {access_token}`
```

### Response
Returns a [task object](#the-task-object)

### Example Response
```
  {
     "taskId": "ba20bd62-5391-4a75-8a1d-78544ec9e998",
     "title": "Allow users to change their password",
     "description": "Option should always be available from their account page.",
     "completed": null,
     "createdBy": "51beab82-37ed-4bd3-c99b-9bc3487e07t3",
     "createdAt": "2023-12-26T22:54:01.804Z",
     "updatedAt": "2023-12-26T22:54:01.804Z",
     "completedAt": null
  }
```
## Update a Task
Updates the specified task with the data provided

### Request Method and URL
```
PUT https://taskerly-server-9065de8e6824.herokuapp.com/api/tasks/:id \
```

### Headers
| Header Name | Required | Value | Notes |
| ------------- | ------------- |-------------|-------------|
| Authorization | Required | `Bearer {access_token}` | |
| Content-Type  | Required | 'application/json' | |

### Resource Parameters
| Parameter | Description | Type | Required? |
|-----------|-------------|------|-----------|
|id| The task's id (taskId on a [task object](#the-task-object)) | String | Required |

### Body Parameters
| Parameter | Description | Type | Required? | Notes |
| ------------- | ------------- |-------------|-------------| -------------|
| title | A title for the task | String | Optional | |
| description | A description for the task | String | Optional | |
| completed | A flag identifying that the task has been marked complete | Boolean | Optional | A completedAt timestamp will automatically be captured |

## Example Request
```
curl PUT -X https://taskerly-server-9065de8e6824.herokuapp.com/api/tasks/e4879baa-413f-43d9-8bed-91811049c8d7 \
-H Authorization: `Bearer {access_token}` 
-H Content-Type 'application/json` \
--data `{
    "title": "ONLY allow admins to change their password",
    "completed: true
}`
```

### Response
Returns the updated [task object](#the-task-object)

### Example Response
```
  {
     "taskId": "ba20bd62-5391-4a75-8a1d-78544ec9e998",
     "title": "ONLY allow admins to change their password",
     "description": "Option should always be available from their account page.",
     "completed": true,
     "createdBy": "51beab82-37ed-4bd3-c99b-9bc3487e07t3",
     "createdAt": "2023-12-26T22:54:01.804Z",
     "updatedAt": "2024-01-12T22:30:43.069Z",
     "completedAt": "2024-01-12T22:30:43.069Z"
  }
```

## Delete a Task
Deletes the specified task

### Request Method and URL
``` 
DELETE https://taskerly-server-9065de8e6824.herokuapp.com/api/tasks/:id \
```
### Headers
| Header Name | Required | Value | Notes |
| ------------- | ------------- |-------------|-------------|
| Authorization | Required | `Bearer {access_token}` | |

### Resource Parameters
| Parameter | Description | Type | Required? |
|-----------|-------------|------|-----------|
|id| The task's id (taskId on a [task object](#the-task-object)) | String | Required |

### Example Request
```
curl DELETE -X https://taskerly-server-9065de8e6824.herokuapp.com/api/tasks/e4879baa-413f-43d9-8bed-91811049c8d7 \
-H Authorization: `Bearer {access_token}`
```

### Response
Returns an object that contains a message confirming deletion

### Example Response
```
{ message: "Task deleted" }
```

