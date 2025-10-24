# Technology Stack

REMEZ combines a modern frontend with robust backend services to provide researchers with reliable and interactive analyses.

### Frontend
- **React**: Component-based UI for building dynamic and responsive interfaces.
- **React Router**: Handles client-side routing between pages like Home, Profile, and Query Results.
- **CSS / Styling**: Custom styles for components, notifications, charts, and tutorial overlay.
- **Toast Notifications**: Provides instant feedback for user actions such as form validation or errors.

### Backend

#### Django
- **Authentication & Authorization**: Secure login, registration, session, and token management.
- **User Management**: Handling user profiles, saved queries, and permissions.
- **Database ORM**: Interacts with the PostgreSQL/SQLite database to store queries, users, and results.
- **Token Management**: JWT handling for authenticated sessions and API requests.
- **Email Notification Service**: Sends automatic emails when analyses are complete.

#### FastAPI
- **Analysis Engine**: Asynchronous service that calculates Reporting Odds Ratios (ROR) for drug-reaction relationships.
- **Data Processing Pipeline**: Performs statistical calculations and generates results for visualization.

### Utilities & Supporting Libraries
- **TokenService**: Handles access/refresh tokens for secure API requests.
- **Form Validation**: Ensures queries are correctly defined before submission.
- **Charts & Visualization**: Line charts with confidence intervals and log-transformed ROR values.
- **Tutorial Overlay**: Guides users through the workflow step-by-step.

### Architecture Highlights
- Frontend communicates only with Django (REST API endpoints) for authentication and query management.
- Django handles database interactions, triggers analysis in FastAPI, and sends notification emails.
- FastAPI operates as an internal service for statistical calculations.
- The stack ensures separation of concerns, scalability, and maintainability.