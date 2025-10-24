# Frontend Components (React)

This page details the key frontend components of REMEZ and their responsibilities.

### Core Pages

- **HomePage**  
  The landing page. Provides navigation to login, registration, and an overview of the REMEZ platform.

- **Login / Register**  
  Authentication forms. Handle user login and registration, including Google OAuth login. Communicate with the Django backend for session creation.

- **UserProfile**  
  Main dashboard for users. Displays saved queries, allows viewing and editing queries, and provides access to query results.


### Query Management

- **QueryForm**  
  Form component for creating and editing queries. Features include:
  - Dynamic lists for drugs and reactions
  - Time period selection
  - Input validation and error handling
  - Submission to Django backend

- **QueryDetailsView**  
  Displays detailed analysis of a query:
  - Line charts (ROR values with confidence intervals)
  - Tables of drugs and reactions
  - CSV/PNG download options
  - Dynamic status refresh for ongoing queries

- **SavedQueriesList**  
  Shows a list of previously saved queries:
  - View, edit, delete options
  - Disabled actions for queries still processing
  - Pagination support


### UI & Notifications

- **Sidebar**  
  Navigation menu and user info panel. Provides quick access to saved queries and logout functionality.

- **ToastNotification**  
  Temporary on-screen messages for errors, success, or info. Automatically dismisses after a delay.

- **TutorialCarousel**  
  Step-by-step guided overlay introducing new users to REMEZ’s workflow.

- **AnalysisEmailNotification**  
  Page displayed after analysis completion. Informs users that results were emailed and allows them to view results directly.
