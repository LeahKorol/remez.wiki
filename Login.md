# Login Page

### Overview
The **Login** page provides secure authentication for registered users and integrates with both standard email-password login and Google OAuth.  
It also handles multiple edge cases such as unverified accounts, invalid credentials, and password resets.


### Location
**Path:** `/login`  
**File:** `src/pages/Login.jsx`


### Core Responsibilities
- Authenticate existing users with email and password.  
- Handle login errors and backend validation.  
- Detect unverified emails and allow resending verification.  
- Redirect to registration if the email does not exist.  
- Provide password reset flow.  
- Integrate Google login via `GoogleAuthButton`.  
- Redirect to `/profile` upon successful login.

###  Main Functions

#### `handleLogin(e)`
Handles the main login flow:
1. Validates input fields (`email`, `password`).
2. Sends `POST` request to `auth/login/`.
3. Stores access & refresh tokens in `localStorage`.
4. Updates global user context via `useUser()`.
5. Redirects to `/profile` or previous route.
6. Handles errors:
   - `401` → invalid credentials → show reset option  
   - `400` → email not registered → redirect to register  
   - `email not verified` → show resend verification option  
   - `500` → navigate to `/500`

#### `handleForgotPassword()`
Initiates password reset via:
```
POST auth/password/reset/
```

- Displays success toast regardless of whether the email exists.
- Disables the button while the request is loading.


#### `handleResendVerification()`
Re-sends email verification via:
```
POST /resend-verification/
```
- Uses `unverifiedEmail` captured during failed login.
- Displays success or error toast accordingly.

#### `checkEmailExists(email)`
Utility function to check if the entered email is already registered:
```
POST /check-email/
```
Returns a boolean (`data.exists`).

#### `handleBackendErrors(data)`
Converts Django REST Framework error formats into a uniform string array for display.

### Dependencies
- **axiosConfig** → for API requests
- **react-toastify** → for notifications
- **react-router-dom** → for navigation
- **GoogleAuthButton** → for Google OAuth integration
- **useUser()** → from UserContext for login state
- **fetchWithRefresh()** → handles token refreshing
- **CSS:** `/Login.css`


### User Feedback
- **Toast notifications** for success/failure
- **Dynamic alerts**:
   - Forgot password suggestion
   - Email verification reminder
- **Loading states** for login/reset/resend actions


### Redirect Logic
| Condition | Redirect |
|------------|-----------|
| Successful login | `/profile` |
| Unverified email | Stay on `/login`, show **Resend Verification** alert |
| Invalid credentials (`401`) | `/session-expired` |
| Server error (`500`) | `/500` |
| Email not registered (`400`) | `/register` (with pre-filled email) |



### UI States

| State | Description | Trigger |
|--------|--------------|----------|
| `isLoading` | Disables login button and shows “Logging in...” | During API call for login |
| `isResetLoading` | Disables password reset button and shows “Sending...” | During password reset request |
| `isResending` | Disables verification resend button and shows “Sending...” | During resend verification request |
| `showForgotPassword` | Displays "Forgot password?" alert | Triggered on login error (401 or wrong password) |
| `showEmailNotVerified` | Displays verification prompt | Triggered when backend returns “email not verified” |
| `errors` | Displays validation or backend errors | On failed login or invalid input |

### UI Components

| Component | Description |
|------------|--------------|
| **Email Input** | Standard text input with validation for email format |
| **Password Input** | Password field with basic non-empty validation |
| **Login Button** | Disabled during loading; triggers API request |
| **Forgot Password Button** | Sends reset email; visible after login failure |
| **Resend Verification Button** | Sends verification email; visible if account unverified |
| **GoogleAuthButton** | Custom component for Google OAuth login |
| **Error Display Box** | Shows server-side or client-side error messages |
| **Alert Section** | Dynamically changes based on `dynamicButtonType` |
| **Register Link** | Redirects new users to the registration page |


### Security Notes

- Tokens (`access`, `refresh`) stored in `localStorage`
- Authenticated user persisted using `UserContext`
- `fetchWithRefresh` ensures token renewal before API calls
- Invalid tokens redirect to `/session-expired`
- Email verification is enforced before granting access


### Integration Points

| Function | Description |
|-----------|--------------|
| `axios.post('auth/login/')` | Main login endpoint |
| `/resend-verification/` | Triggers email resend (Django backend) |
| `/check-email/` | Verifies if email exists before registration redirect |
| `/auth/password/reset/` | Sends password reset email |
| `fetchWithRefresh()` | Token-aware fetch utility |


### Error Handling Strategy

1. **Backend Errors Parsed** via `handleBackendErrors()`
2. **Email Verification Check** → shows resend option
3. **Invalid Credentials (401)** → triggers forgot-password alert
4. **Email Not Found (400)** → redirect to registration
5. **Server Error (500)** → redirect to `/500`
6. **Fallbacks** → `toast` notifications and inline messages

### Navigation Flow
<img width="500" height="300" alt="ChatGPT Image Nov 5, 2025, 06_09_21 PM" src="https://github.com/user-attachments/assets/2b55c04e-d0ef-41e3-b107-e2bb4a7d8dcb" />


### File Info
- **File**: `src/pages/Login.js`
- **Related CSS**: `src/pages/Login.css`
- **Related Components**: `GoogleAuthButton`, `UserContext`, `fetchWithRefresh`, `axiosConfig`

### Summary
- The Login Page is a robust authentication entry point that:
- Validates input before submission
- Handles all major authentication flows (standard login, Google OAuth, email verification, password reset)
- Provides dynamic UI responses for user clarity
- Integrates tightly with Django authentication and FastAPI data layers
- Ensures smooth navigation and secure session management across the app.


