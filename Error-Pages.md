# Error Pages

This section describes how REMEZ handles error scenarios across the system.
including backend API errors, pipeline failures, authentication issues, and frontend routing errors.

The system follows a clear separation of responsibilities:
- **Backend (Django / DRF)** returns structured JSON errors with HTTP status codes.
- **Frontend (React)** is responsible for rendering user-facing error pages and messages.


### General Error Handling Architecture

- All API endpoints return **JSON responses only**
- Django does **not** render HTML error pages
- React interprets HTTP status codes and decides:
  - Whether to show an inline error message
  - Or redirect to a dedicated error page

### 400 – Bad Request

#### When it occurs
- Invalid request payload
- Serializer validation errors
- Invalid path parameters (e.g., non-numeric IDs)
- Invalid search prefix (less than 3 characters)

#### Backend behavior
- Returns' `400 Bad Request.`
- JSON response with validation details or an error message

#### Examples
- Invalid `task_id` in `/results/update-by-task/{task_id}/`
- Invalid Google login payload
- Prefix search with fewer than 3 characters

#### Frontend behavior
- Display inline validation or error message
- No full-page redirect


### 401 – Unauthorized

#### When it occurs
- User is not authenticated
- Missing or invalid JWT token

#### Backend behavior
- Raised automatically by DRF (`IsAuthenticated`)
- Returns `401 Unauthorized`

#### Frontend behavior
- Redirect user to the Login page
- Clear invalid authentication state


### 403 – Forbidden

#### When it occurs
- An authenticated user tries to access a resource they do not own
- External pipeline service tries to access a protected endpoint without permission

#### Backend behavior
- Permission denied by:
  - `IsAuthenticated`
  - `IsPipelineService`
- Returns `403 Forbidden`

#### Frontend behavior
- Display "Access denied" message
- No retry is performed


### 404 – Not Found

#### When it occurs
- Query or Result does not exist for the authenticated user
- Pipeline task result not found
- No matching search results

#### Backend behavior
- Uses `get_object_or_404`
- Explicit `404` responses in multiple endpoints
- Example responses:
  - `"Result not found for this task_id". `
  - `"No matching term found". `

#### Frontend behavior
- Display a dedicated **404 Page**
- Or show contextual "Not found" message in UI



### 409 – Conflict

#### When it occurs
- Google registration with an existing email
- Google account already linked to another user

#### Backend behavior
- Returns `409 Conflict`
- JSON response with descriptive error message

#### Frontend behavior
- Display registration error
- Suggest login instead of registration


### 500 – Internal Server Error

#### When it occurs
- Unexpected backend exception
- Pipeline service errors are not recoverable
- Google auth unexpected failures

#### Backend behavior
- Returns' `500 Internal Server Error.`
- Logs full error details
- Sends a generic error message to the client

#### Frontend behavior
- Display a generic error page
- Suggest retrying later


### Pipeline-Specific Errors

#### Pipeline Timeout
- If a pipeline task exceeds `PIPELINE_TASK_TIMEOUT_MINUTES.`
- Result is automatically marked as `FAILED.`

#### Pipeline Connection / HTTP Errors
- Timeout
- HTTP errors
- Invalid JSON response

#### Backend behavior
- Result status updated to `FAILED`.
- Error is logged
- No exception bubbles to the user

#### Frontend behavior
- Result appears as **Failed**
- Error message displayed in query result UI


### 503 – Service Unavailable (Maintenance)

#### When it occurs
- Pipeline service is unavailable
- System is under maintenance

#### Backend behavior
- Health check fails
- Dedicated maintenance route may be exposed

#### Frontend behavior
- Redirect to **Maintenance Page**
- Inform the user that the system is temporarily unavailable



### Error Handling Summary Table

| Status Code | Source     | Description                              | User Experience                     |
|------------|------------|------------------------------------------|-------------------------------------|
| 400        | Backend    | Invalid input / validation error          | Inline error message                |
| 401        | Backend    | Not authenticated                        | Redirect to Login                   |
| 403        | Backend    | Forbidden access                         | Access denied message               |
| 404        | Backend    | Resource not found                       | 404 Page or inline message          |
| 409        | Backend    | Conflict (registration/login)            | Inline error message                |
| 500        | Backend    | Internal server error                    | Generic error page                  |
| 503        | System     | Maintenance / service unavailable        | Maintenance page                    |



### Design Principles

- Backend never exposes internal stack traces
- Frontend owns all user-facing error UI
- Pipeline failures are isolated and non-blocking
- Errors are logged with sufficient context for debugging


