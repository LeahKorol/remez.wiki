# Authentication & Login

This page documents the entire **user authentication system** in the project — including **login, registration, password recovery, Google OAuth**, and **session management**.


###  Overview

The authentication flow ensures secure and user-friendly access to the system through:

- Standard email/password login  
- Registration with email verification  
- Google OAuth (One Tap or pop-up)  
- Session persistence with JWT tokens  
- Secure password reset flow


### Login Flow

**File:** `Login.js`

The login page handles user authentication via backend APIs.  
It validates user input, displays errors, and manages multiple states (loading, forgot password, email not verified, etc.).

#### Key Features
- Validates email & password before submission  
- Handles backend errors using a custom helper (`handleBackendErrors`)  
- Detects unverified emails and offers "Resend Verification"  
- Detects invalid credentials and suggests "Reset Password"  
- Integrates with the Google login button  
- Stores JWT token in `localStorage`  
- Redirects authenticated users to `/profile`

#### Example Login Flow Diagram
1. User enters credentials  
2. Frontend sends `POST /auth/login/`  
3. Backend validates credentials  
4. On success → returns `{ access, refresh, user_id }`  
5. On failure → displays contextual errors or redirects (401/400/500)


###  Email Verification & Password Reset

#### Unverified Email
If the backend responds with an error containing “not verified”, the UI displays a **verification alert** with a “Resend Verification Email” button.

**Endpoint:**  
`POST /resend-verification/`

#### Forgot Password
Triggered either manually or automatically after a failed login attempt.

**Endpoint:**  
`POST /auth/password/reset/`

Displays confirmation toast:  
> “If an account exists, a reset link has been sent.”


### Error Handling (Helper)

**Function:** `handleBackendErrors(data)`

Normalizes backend error responses of different formats (lists, objects, or single messages) into a consistent array of messages for display.

Example:
``` js
const backendErrors = handleBackendErrors(error.response?.data || []);
setErrors(backendErrors);
```

### Registration Flow

**File:** `Register.js`

Handles new user creation, including email verification and password validation.

#### Validation Rules
- Email not already registered (`/check-email/`)
- Name ≤ 200 characters  
- Password confirmation match  
- Password strength:
  - At least 8 characters
  - Includes letters
  - Not in the common passwords list

#### Success Behavior
- `POST /auth/registration/`  
- If success → redirects to `/email-verification-sent`  
- Shows message:  
  > "Registration successful! Please check your email to verify your account."


### Google Authentication

**File:** `GoogleAuth.js`

Implements both **Google One Tap** and **popup sign-in** methods using `https://accounts.google.com/gsi/client`.

#### Components
- `GoogleAuthService` — Core service class that loads the Google API and handles OAuth.  
- `useGoogleAuth` — Custom hook that integrates with React state and navigation.  
- `GoogleAuthButton` — Reusable button component for login/registration.  

#### Flow
1. User clicks “Login with Google”  
2. Google popup → retrieves `access_token`  
3. `authenticateWithBackend()` sends user data to the backend:
   - `/auth/google/login/` or `/auth/google/register/`  
4. On success → backend returns `access` token  
5. Frontend stores token and redirects to `/profile`


### Utility Functions

| Function | Purpose |
|-----------|----------|
| `handleBackendErrors()` | Standardizes backend error formats |
| `checkEmailExists()` | Verifies if an email is already registered |
| `fetchWithRefresh()` | Refreshes expired tokens silently |
| `useUser()` | Global user context for login state |


### Navigation & Redirects

| Scenario | Redirect |
|-----------|-----------|
| Successful login | `/profile` |
| Unverified email | `/resend-verification` |
| Invalid credentials | `/session-expired` |
| Backend 500 | `/500` |
| Backend 404 | `/404` |
| Registered user trying to register again | `/login` |


### Security & Session Management

- **JWT Access Token** —  
  Stored in `localStorage`, used for all authenticated API requests.

- **Refresh Token** —  
  Managed by the backend for silent reauthentication.

- **Session Timeout** —  
  When a token expires or becomes invalid, the user is redirected to `/session-expired`.

- **Input Validation** —  
  Each form validates email format, password strength, and backend error responses using a centralized helper (`handleBackendErrors()`).

- **CSRF Protection** —  
  Enabled for all non-authenticated requests and automatically managed for secure API access.

- **Password Policy:**  
  - Minimum **8 characters**  
  - At least **1 letter**  
  - Not part of the **common password blacklist**


### Related Components

| Component | Description |
|------------|--------------|
| `Login.js` | Main login logic and UI |
| `Register.js` | User registration form |
| `GoogleAuth.js` | Handles Google sign-in |
| `GoogleAuthWrapper.js` | Initializes One Tap |
| `UserContext.js` | Manages user state globally |


### API Endpoints Summary

| Purpose | Method | Endpoint |
|----------|---------|----------|
| Login | POST | `/auth/login/` |
| Register | POST | `/auth/registration/` |
| Check Email | POST | `/check-email/` |
| Resend Verification | POST | `/resend-verification/` |
| Password Reset | POST | `/auth/password/reset/` |
| Google Login | POST | `/auth/google/login/` |
| Google Register | POST | `/auth/google/register/` |


### Future Improvements

- Automatic token refresh via `axios` interceptor  
- Add social login options (GitHub, LinkedIn)  
- Add MFA / 2FA integration  
- Add user feedback for email verification success  
- Display last login time on profile page


### References

- [Django Rest Auth Docs](https://django-rest-auth.readthedocs.io/en/latest/)  
- [Google Identity Platform](https://developers.google.com/identity/gsi/web/guides/overview)  
- [React Toastify](https://fkhadra.github.io/react-toastify/introduction)  
- [JWT Best Practices](https://jwt.io/introduction/)

