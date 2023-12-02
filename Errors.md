This API uses conventional [HTTP response codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) to indicate the success or failure of a request.

| Code | Description |
|------|-------------|
| 200 - OK | Everything worked as expected |
| 401 - Unauthorized | Missing or incomplete authentication |
| 403 - Forbidden | You do not have permission to perform the requested action |
| 409 - Conflict | The request conflicts with another request |
| 500 - Internal Server Error |  Something happened on the server's end |