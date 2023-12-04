## Endpoints

| Method | Endpoint  | Description |
| ------------- | ------------- |-------------|
| POST | `/api/auth/token`| Authenticates an existing developer |
| GET | `/api/auth/refresh_token` | Authenticates a user using a refresh token    |
| DELETE | `/api/auth/refresh_token` | Logs a user out by deleting their refresh token    |
| GET | `/api/whoami` | Returns authenticated user |
