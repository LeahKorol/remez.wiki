# Register Page

### Overview
The **Register Page** allows new users to create an account within the REMEZ platform.  
It provides a client-side validation layer, communicates with the backend to verify email uniqueness, and triggers Django’s registration endpoint to create and verify accounts via email.

### Functional Description
- **Purpose:**  
  Register new users with email, username, and password.

- **Key Features:**  
  - Client-side validations for form fields.  
  - Password strength requirements.  
  - Pre-check to ensure the email isn’t already registered.  
  - Secure communication with the backend via Axios.  
  - Automatic redirect to email verification after successful registration.  
  - Integration with Google Authentication (via `GoogleAuthButton`).  

### Core Logic

### 1. Email Verification
Before completing registration, the component calls:
```
axios.post("/check-email/", { email });
```
If the email exists → show error toast and redirect to `/login`.

### 2. Password Validation
Live password validation runs with `useEffect()` hooks:
- Minimum 8 characters
- Contains at least one letter
- Not in the list of common passwords

```
setIsLongEnough(password.length >= 8);
setHasLetter(/[A-Za-z]/.test(password));
setNotCommon(!commonPasswords.includes(password.toLowerCase()));
```

### 3. Registration Request
If all validations pass:
```
axios.post("/auth/registration/", {
  email,
  password1: password,
  password2: confirmPassword,
  name
});
```
Upon success:
- User is logged in with `useUser().login()`
- Toast success message shown
- Redirect to `/email-verification-sent`

### 4. Error Handling
- **500 / 404**: Redirects to error pages.
- **401**: Session expired → redirect to `/session-expired`.
- Backend validation errors: parsed via `handleBackendErrors()` and shown as toasts.


### React Hooks Used
`useState()` — manages form state and loading indicators
`useEffect()` — real-time validation and token verification
`useNavigate()` — handles redirects
`useUser()` — context for managing authentication

### UI Components
- Form fields for email, username, password, and confirm password.
- Real-time password validation indicators (red/green icons).
- “Register” button with loading spinner state.
- Google authentication button (`GoogleAuthButton`).
- Navigation link to the login page.

### Security & Flow
- Passwords are never stored locally; only sent via HTTPS to Django.
- If an active JWT token exists → redirect to `/profile` (auto-login prevention).
- Django backend manages actual account creation and email verification via SMTP.


### Email Verification
After successful registration:
- Django sends a **verification email** through SMTP.
- User must verify before gaining full access.


### Error Handling Utilities
`handleBackendErrors(data)`
Parses backend error structures (object, array, or string) and normalizes them for UI display.


### Navigation Flow
```
User → /register 
   ↳ Email exists → redirect /login
   ↳ Valid → POST /auth/registration/
      ↳ Success → /email-verification-sent
      ↳ Failure → toast errors
```


### Summary

| Feature | Description |
|----------|--------------|
| **Framework** | React (Vite + React Router) |
| **API Layer** | Django REST Framework + FastAPI microservices |
| **Authentication** | JWT-based authentication handled by Django |
| **Email Validation** | `/check-email/` endpoint checks for existing emails |
| **Registration Endpoint** | `/auth/registration/` handled by Django |
| **Verification Flow** | Email verification sent via SMTP after registration |
| **Third-Party Login** | Google OAuth through `GoogleAuthButton` |
| **Error Handling** | Unified client-side error parser (`handleBackendErrors`) |
| **Security** | HTTPS, token validation, and redirect protection |
| **Redirects** | Prevents logged-in users from accessing `/register` |
| **UX Enhancements** | Inline validations, loading spinners, success toasts |

### Related Components

- [Login Page](./Authentication-&-Login.md)  
- [User Profile](./User-Profile.md)  
- [Email Notifications](./Email-Notifications.md)  
- [Password Reset](./Password-Reset.md)  
- [Google Authentication](./Google-Auth.md)


### Navigation Flow Diagram
<img width="300" height="500" alt="ChatGPT Image Nov 5, 2025, 06_28_25 PM" src="https://github.com/user-attachments/assets/671508a7-96ce-477d-9640-ef97e3bc9e0d" />

