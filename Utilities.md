# Utilities & Helpers

This section documents the utility functions and helper modules used across the REMEZ platform to simplify development, improve code reuse, and handle common tasks.


### Frontend Utilities

### `validateQueryForm(formData)`
Validates query creation and edit forms.

- **Parameters:**
  - `drugs`, `reactions` – arrays of selected items.
  - `yearStart`, `yearEnd`, `quarterStart`, `quarterEnd` – integers for the time range.
  - `queryName` – string.
- **Returns:** Array of error messages (strings)
- **Checks:**
  - At least one valid drug and one valid reaction selected.
  - Prevents partially typed items that are not chosen from search results.
  - Validates time range (minimum 2 periods, maximum 10 years).
  - Query name is meaningful (≥3 characters).


### `showToastMessage(message, type = "success")`
Displays temporary notifications on the frontend.

- **Parameters:**
  - `message` – text to display.
  - `type` – `"success" | "error" | "info"` (default: `"success"`).


### `TokenService / fetchWithRefresh`
Handles JWT token management and authenticated fetch requests.

- **Features:**
  - Stores access and refresh tokens in `localStorage`.
  - Automatically refreshes the access token on 401 responses.
  - Queues requests while the token is being refreshed.
  - Clears tokens and redirects to login if refresh fails.
- **Usage:** `fetchWithRefresh(url, options)` – enhanced fetch wrapper with automatic token handling.


### `UserContext / UserProvider / useUser`
React context for managing user sessions globally.

- **Provides:**
  - `userId` – currently logged-in user ID.
  - `login(id)` – sets user ID and persists in `localStorage`.
  - `logout()` – clears user ID and `localStorage`.
- **Hook:** `useUser()` – access context values anywhere in the component tree.


>### Notes
>
>These helpers ensure a consistent experience and reduce duplication across components.  
>Frontend utilities mainly handle form validation, session management, and user feedback, while the token service ensures secure API communication.



<img width="500" height="350" alt="utilities_helpers" src="https://github.com/user-attachments/assets/fd419c0d-a583-41ea-a923-7fb4a387f367" />
