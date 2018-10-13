| Error code | HTTP code | Message                                           |
|------------|-----------|---------------------------------------------------|
| 1          | 400       | Request validation error.                         |
| 2          | 400       | Login is already used.                            |
| 3          | 401       | Required JWT token is absent, invalid or expired. |
| 4          | 401       | Incorrect login or password.                      |
| 5          | 403       | Incorrect old password.                           |
| 6          | 404       | Resource not found.                               |