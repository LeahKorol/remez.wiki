# Components Overview

This page provides a high-level overview of the main components of REMEZ, focusing on those critical to the workflow and communication between frontend and backend.

### Frontend Components (React)

These components form the user interface and handle interactions:

- **HomePage**  
  Entry point of the application, introduces users to REMEZ, and provides navigation.

- **Login / Register**  
  User authentication forms. Communicate with the Django backend for login, registration, and session handling.

- **UserProfile**  
  The main user dashboard shows saved queries, profile info, and access to query results.

- **QueryForm**  
  Form for creating and editing queries, including drugs, reactions, and time periods. Validates input before submission.

- **QueryDetailsView**  
  Displays detailed analysis results: charts (ROR values), data tables, and download options (CSV/PNG).

- **AnalysisEmailNotification**  
  The notification page is displayed after query analysis. Informs users that results were emailed and can be viewed in-app.

- **ToastNotification**  
  Displays temporary messages (success, error, info) for validation, actions, or system feedback.

- **TutorialCarousel**  
  Step-by-step guided overlay that explains the workflow to new users.


### Backend Components

#### Django (Main API)

- **Authentication & Authorization**: Handles login, registration, and token management.  
- **User Management**: CRUD operations for user profiles and saved queries.  
- **Database ORM**: Interacts with the database for storing queries, results, and users.  
- **Email Notification Service**: Sends automatic emails when analyses are ready.  

#### FastAPI (Internal Analysis Engine)

- **Analysis Engine**: Performs statistical calculations (ROR values) asynchronously.  
- **Data Processing Pipeline**: Computes query results, ready for visualization in the frontend.


### Key Interactions

1. **User → Django API**: All frontend requests go through Django for authentication, query creation, and data retrieval.  
2. **Django → FastAPI**: Django triggers the analysis engine to calculate ROR values.  
3. **FastAPI → Django**: Sends results back for storage and visualization.  
4. **Django → User**: Sends emails and serves query data to the frontend.  


> Note: The frontend does not communicate directly with FastAPI; all interactions go through Django for security and consistency.
