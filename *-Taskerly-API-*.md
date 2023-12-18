Welcome to the example-apis wiki!

## Table of Contents
* [Request URL](#base_request_url)
* [Authentication](#authentication)
* [Endpoints](#endpoints)
* [Errors](#errors)
## Base Request URL
`https://taskerly-server-9065de8e6824.herokuapp.com`

## Authentication
__ Coming soon __

## Endpoints

| Method | Endpoint  | Description |
| ------------- | ------------- |-------------|
| POST | `/api/auth/token`| Authenticates an existing developer |
| GET | `/api/auth/refresh_token` | Refreshes authentication    |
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