This page provides reference material for Taskerly's API authentication endpoints. These endpoints are referenced in our [Authentication guide](*-get-started-with-taskerly's-api-*).

## Endpoints 

| Method | Endpoint  | Description |
| ------------- | ------------- |-------------|
| POST | `/api/auth/token`| Authenticates an existing developer |
| GET | `/api/auth/refresh_token` | Refreshes authentication    |
| DELETE | `/api/auth/refresh_token` | Logs a user out by deleting their refresh token    |


## Generate an Access Token
Returns a object containing an access token and refresh token. Access tokens are valid for 1 hour and can be refreshed for 24 hours.

### Request URL
``` 
POST https://taskerly-server-9065de8e6824.herokuapp.com/api/auth/token 
```

### Query Parameters
| Parameter | Description | Type | Required? | Notes |
| ------------- | ------------- |-------------|-------------| -------------|
| apiKey | The API key associated with your account | String | Required | To create an API key, open your account Settings > Developer Settings > API Key |
| clientId | The Client Id associated with your API Key and account | String | Required | Automatically created upon API Key generation. Remains visible under **Settings > Developer Settings > API Key**  |

### Example Request
```
curl -X POST https://taskerly-server-9065de8e6824.herokuapp.com/api/auth/token?apiKey=<api_key>&clientId=<client_id>
```

### Response
Returns an object containing a new access token and refresh token. Access tokens are valid for 1 hour and can be refreshed for 24 hours.

| Attribute| Description | Type |
| ------------- | ------------- |-----------| 
| accessToken | A 1 hour access token to be used with bearer authenticated in requests | String |
| refreshToken | A 24 hour refresh token | String |


### Example Response

```
 {
     "accessToken": "asuperlongsupersecurestring",
     "refreshToken": "anothersuperlongsupersecurestring"
 }
```

## Refresh Authentication
Returns an object containing a new access token and refresh token. Access tokens are valid for 1 hour and can be refreshed for 24 hours.

### Headers
| Header Name | Value | Required? | Notes |
|-------------|-------|-----------|-------|
| Cookie | refresh_token=<refresh_token> | Required | You may not need to pass the refresh token cookie explicitly. Taskerly's server sets the `refresh_token` cookie as a response `Set-Cookie HTTP-header`. Because of this, many browsers automatically add it to most requests made to the same domain. |

### Example Request
```
curl -X GET https://taskerly-server-9065de8e6824.herokuapp.com/api/auth/refresh_token
-H 'Cookie: refresh_token=<refresh_token>'
```

### Response
| Attribute| Description | Type |
| ------------- | ------------- | ------------- |
| accessToken | A 1 hour access token to be used with bearer authenticated in requests | String |
| refreshToken | A 24 hour refresh token | String |


### Example Response
```
 {
     "accessToken": "asuperlongsupersecurestring2",
     "refreshToken": "anothersuperlongsupersecurestring2"
 }
```

## Revoke Authentication
Clears the current authentication tokens, effectively logging out the developer.

### Example Request
```
curl -X DELETE https://taskerly-server-9065de8e6824.herokuapp.com/api/auth/refresh_token
```

### Example Response
```
{message:'Refresh token deleted.'}
```
