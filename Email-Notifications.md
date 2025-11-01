# Email Notifications

This page explains how REMEZ handles all user-facing email notifications, including authentication flows and analysis completion alerts.


### Overview

The REMEZ platform uses **Django’s email backend** (SMTP-based) to send automated notifications to users for authentication and analysis events.  
All email logic is handled by **Django**, while **FastAPI** focuses solely on computation and result updates.

### When Emails Are Sent

| Event | Trigger | Description | Sent By |
|--------|----------|--------------|----------|
| **Email Verification** | After user registration (`POST /api/v1/auth/registration/`) | Sent to confirm the user’s email address and activate their account. | Django |
| **Password Reset** | When a user requests a password reset (`POST /api/v1/auth/password/reset/`) | Contains a secure link to reset the password. | Django |
| **Analysis Completion** | After FastAPI finishes an analysis and updates the PostgreSQL result record | Django detects the completed status and sends an email informing the user that their analysis is ready (or failed). | Django |


### Technical Workflow


### Email Types & Content
1. Registration Verification
   - **Subject**: Verify your REMEZ account
   - **Triggered by**: New user registration
   - **Includes**: Verification link (`/email-verify/:key`)
2. Password Reset
   - **Subject**: Reset your REMEZ password
   - **Triggered by**: Forgot password request
   - **Includes**: Secure reset link (`/reset-password/:uidb64/:token`)
3. Analysis Completion
   - **Subject**: Your REMEZ analysis is ready
   - **Triggered by**: FastAPI marks analysis as _completed_ or _failed_
   - **Includes**:
      - Analysis name
      - Status (Success / Failure)
      - Direct link to `/queries/:id page`

### Configuration
Django uses the standard SMTP backend, configured in `settings.py`:
```
EMAIL_BACKEND = "django.core.mail.backends.smtp.EmailBackend"
EMAIL_HOST = os.getenv("EMAIL_HOST")
EMAIL_USE_TLS = os.getenv("EMAIL_USE_TLS", "True") == "True"
EMAIL_PORT = os.getenv("EMAIL_PORT")
EMAIL_HOST_USER = os.getenv("EMAIL_HOST_USER")
EMAIL_HOST_PASSWORD = os.getenv("EMAIL_HOST_PASSWORD")
DEFAULT_FROM_EMAIL = os.getenv("DEFAULT_FROM_EMAIL")
PASSWORD_RESET_CONFIRM_REDIRECT_BASE_URL = os.getenv("PASSWORD_RESET_CONFIRM_REDIRECT_BASE_URL")
```
> Note: Environment variables are stored securely using .env and never committed to GitHub.

### Integration Points
| Event | Trigger | Description | Sent By |
|--------|----------|--------------|----------|
|  |  |  | |
|  |  |  | |
|  |  |  | |
|  |  |  | |