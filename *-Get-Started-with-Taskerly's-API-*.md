Welcome to Taskerly's API documentation!

If you haven't already, please [create your account](https://taskerly-client-39d59481d499.herokuapp.com/). Then head down to the section titled [Authentication](#authentication) to learn about creating and using Taskerly developer credentials.

## Table of Contents
* [Request URL](#base_request_url)
* [Authentication](#authentication)
* [Endpoints](#endpoints)
* [Errors](#errors)
## Base Request URL
`https://taskerly-server-9065de8e6824.herokuapp.com`

## Authentication
Taskerly authenticates API requests using account-based `API Keys` and `Client Ids`. These credentials can be [generated](#generate-an-api-token-and-client-id) and managed from your account's user **Settings**.

Using your `API Key` and `Client Id`, you can obtain a one-hour access token to access the API via bearer authorization.

Don't forget store your `API Key` in a secure location. Anyone with access to an existing `Client Id` and `API Token` pair, or to a valid access token, can access Taskerly’s API as you.


### Generate an API Token and Client Id

1. Log in or create you account at https://taskerly-client-39d59481d499.herokuapp.com/.
2. Go to **Settings**.
3. Under Developer **Developer Settings > API Key**, select the **Generate** button.
![generate_api_button](https://github.com/dianajohnson13/taskerly/assets/16052907/2514a1f7-a2e0-45a0-be4c-db33d755bb6f)

   This opens a modal containing your new `API Key` and associated `Client Id`.

5. Copy your `API Key` and `Client Id`, and store them in a secure location. 

   > **Important:** 
   >  * The `API Key` will not be visible again.
   >  * The associated `Client Id` will be visible on your Settings page under **Developer Settings > API Key**. 

5. Close the modal.

    > **Note:** Both values can be discarded and re-generated in the same location.

### Generate an Access Token

To generate a 1 hour access token, run the following `POST` request to `/api/auth/token` with your `API Key` and `Client Id` injected as query parameters `apiKey` and `clientId`.

```
curl -X POST https://taskerly-server-9065de8e6824.herokuapp.com/api/auth/token?apiKey=<api_key>&clientId=<client_id>
```
For a more detailed reference of this endpoint, visit [Authentication Endpoint Reference](auth-endpoints)

### Refresh Tokens
All access tokens can be refreshed for up to 24 hours. A refresh token is provided along side the access token in a successful authenticating request (`POST /api/auth/token`).

This refresh token should then be returned as a `Cookie` header in any proceeding refresh requests (`GET api/auth/refresh_token`).

> **Note**: You may not need to pass the refresh token cookie explicitly. Taskerly's server sets the `refresh_token` cookie as a response `Set-Cookie HTTP-header`. Because of this, many browsers automatically add it to most requests made to the same domain.

```
curl -X GET https://taskerly-server-9065de8e6824.herokuapp.com/api/auth/refresh_token
-H 'Cookie: refresh_token=<refresh_token>'
```

For a more detailed reference of this endpoint, visit [Authentication Endpoint Reference](auth-endpoints)

### Revoke Tokens

To revoke an active access/refresh token pair, run:

```
curl -X DELETE https://taskerly-server-9065de8e6824.herokuapp.com/api/auth/refresh_token
```
For a more detailed reference of this endpoint, visit [Authentication Endpoint Reference](auth-endpoints)

## Endpoints

| Method | Endpoint  | Description |
| ------------- | ------------- |-------------|
| POST | `/api/tasks`| Creates and returns a new task |
| GET | `/api/tasks` | Returns the authenticated user's tasks  |
| GET | `/api/tasks/:id` | Returns the specified task    |
| DELETE | `/api/tasks/:id` | Deletes the specified task    |
| POST | `/api/auth/token`| Authenticates an existing developer |
| GET | `/api/auth/refresh_token` | Refreshes authentication    |
| PUT | `/api/tasks/:id` | Updates the task with the data provided |
| DELETE | `/api/auth/refresh_token` | Logs a user out by deleting their refresh token    |
| GET | `/api/whoami` | Returns an object identifying the authenticated user |

## Errors 
This API uses conventional [HTTP response codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) to indicate the success or failure of a request.

| Code | Description |
|------|-------------|
| 200 - OK | Everything worked as expected |
| 401 - Unauthorized | Missing or incomplete authentication |
| 403 - Forbidden | You do not have permission to perform the requested action |
| 409 - Conflict | The request conflicts with another request |
| 500 - Internal Server Error |  Something happened on the server's end |