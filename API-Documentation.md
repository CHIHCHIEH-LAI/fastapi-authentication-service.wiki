# API Documentation
This document outlines the usage of the APIs for creating and verifying accounts within our system. Each endpoint is detailed with required parameters, expected responses, and potential error codes.

## Endpoints
### Create Account
- URL: `/create_account`
- Method: `POST`
- Description: Creates a new user account
- Inputs:
    - `username`: A string that must be between 3 and 32 characters long.
    - `password`: A string that must be between 8 and 32 characters long and include at least one uppercase letter, one lowercase letter, and one number.
- Outputs:
    - `success`: A boolean indicating whether the account creation was successful.
    - `reason`: A string detailing why account creation failed, if applicable (e.g., "Username already exists").
- Request Body (JSON):
```
{
    "username": "newuser",
    "password": "SecurePass123"
}
```
- Success Response:
    - Code: 201 Created
    - Content:
    ```
    {
        "success": true,
        "reason": "Account created"
    }
    ```
- Error Responses:
    - Code: 409 Conflict
    - Content:
    ```
    {
        "success": false,
        "reason": "Username already exists"
    }
    ```
    - Code: 422 Unprocessable Entity
    - Content:
    ```
    {
        "success": false,
        "reason": "Username must be between 3 and 32 characters"
    }
    ```
- Example Request:
```
curl -X POST http://localhost/create_account \
    -H "Content-Type: application/json" \
    -d '{"username": "newuser", "password": "securePassword123"}'
```

### Verify Account
- URL: `/verify_account`
- Method: `POST`
- Description: Verifies user login credentials.
- Inputs:
    - `username`: A string representing the username of the account being accessed.
    - `password`: A string that must be between 8 and 32 characters long and include at least one uppercase letter, one lowercase letter, and one number.
- Outputs:
    - `success`: A boolean indicating whether the account creation was successful.
    - `reason`: A string representing the password being used to access the account.
- Request Body (JSON):
```
{
    "username": "existinguser",
    "password": "CorrectPassword123"
}
```
- Success Responses:
    - Code: 200 OK
    - Content:
    ```
    {
        "success": true,
        "reason": "Account verified"
    }
    ```
- Error Responses:
    - Code: 404 Not Found
    - Content:
    ```
    {
        "success": false,
        "reason": "Username not found"
    }
    ```
    - Code: 401 Unauthorized
    - Content:
    ```
    {
        "success": false,
        "reason": "Invalid password"
    }
    ```
    - Code: 429 Too Many Requests
    - Content
    ```
    {
        "success": false,
        "reason": "Too many failed attempts. Try again in 60 seconds"
    }
    ```
    - Code: 422 Unprocessable Entity
    - Content:
    ```
    {
        "success": false,
        "reason": "Username must be between 3 and 32 characters"
    }
    ```
- Example Request:
```
curl -X POST http://localhost/verify_account \
    -H "Content-Type: application/json" \
    -d '{"username": "newuser", "password": "securePassword123"}'
```

## Models
### Account
Fields:
- `username`: Must be between 3 and 32 characters long.
- `password`: Must be between 8 and 32 characters long and include at least one lowercase letter, one uppercase letter and one number.

## Error Codes
- `401 Unauthorized`: Credentials provided are incorrect.
- `404 Not Found`: Specified resource was not found
- `409 Conflict`: Resource conflict, such as an existing username.
- `422 Unprocessable Entity`: Validation errors in the provided data.
- `499 Too Many Requests`: Rate limit exceeded; try again later.