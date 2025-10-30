# Pages Overview

This document describes all user-facing pages of the REMEZ web application, including navigation flow, purpose, and main interactions with backend services.

---

## Main Routes

| Route | Component | Description | Backend APIs |
|-------|------------|--------------|---------------|
| `/` | **Home** | Landing page introducing the REMEZ system, with navigation to Login/Register and About pages. | — |
| `/login` | **Login** | User login via email/password or Google OAuth. | `POST /api/v1/auth/login/`, `POST /api/v1/auth/google/login/` |
| `/register` | **Register** | User registration, email verification flow. | `POST /api/v1/auth/registration/`, `POST /api/v1/auth/google/register/`, `POST /api/v1/auth/check-email/` |
| `/email-verify/:key` | **EmailVerify** | Confirms account verification from email link. | — |
| `/password-reset` | **PasswordReset** | Start password reset process (request email). | `POST /api/v1/auth/password/reset/` |
| `/reset-password/:uidb64/:token` | **PasswordResetConfirm** | Form for entering new password. | `POST /api/v1/auth/password/reset/confirm/` |
| `/profile` | **UserProfile** | Displays user info, saved queries, and analysis history. | `GET /api/v1/analysis/queries/`, `GET /api/v1/analysis/results/` |
| `/queries/:queryId` | **QueryResultPage** | Shows ROR graph, analysis results, and download options. | `GET /api/v1/analysis/results/{id}/` |
| `/loading` | **LoadingPage** | Progress view shown while analysis is running (polling results). | `GET /api/v1/analysis/results/{id}/` (polling) |
| `/about` | **AboutResearch** | Describes REMEZ research purpose and background. | — |
| `/privacy-policy` | **PrivacyPolicy** | Static page with user data policy. | — |
| `/analysis-email-notification` | **AnalysisEmailNotification** | Explains how email alerts work. | — |
| `/maintenance` | **MaintenancePage** | Shown when system temporarily unavailable. | — |
| `/404` | **NotFoundPage** | Displayed when route not found. | — |
| `/500` | **ServerErrorPage** | Internal server error fallback page. | — |
| `/session-expired` | **SessionExpiredPage** | Triggered when JWT expired or token invalid. | — |

---

## Navigation Flow

<img width="324" height="435" alt="navigation_flow" src="https://github.com/user-attachments/assets/86f45573-3577-4a9e-aa6d-89edd8993334" />
