# Backend Services

This page details the backend architecture of REMEZ, covering both Django and FastAPI layers.


### Django Backend

Handles all core user management, authentication, and database operations.

- **Authentication & Authorization**  
  - Manages user login, registration, and session handling.  
  - Supports JWT tokens and Google OAuth login.  
  - Validates user actions across the platform.

- **User Management**  
  - CRUD operations for user profiles and queries.  
  - Provides endpoints for frontend components to fetch or submit query data.

- **Database ORM**  
  - Interfaces with the relational database.  
  - Stores users, queries, query results, and logs.  
  - Ensures data integrity and efficient retrieval.

- **Token Management**  
  - Handles JWT access and refresh tokens.  
  - Supports automatic token validation for API requests.  

- **Email Notification Service**  
  - Sends emails to users when analyses are complete.  
  - Fetches user email from database and formats messages.  


### FastAPI Backend (Analysis Engine)

Handles high-performance, asynchronous processing of query analyses.

- **Analysis Backend / ROR Calculation Service**  
  - Computes Reporting Odds Ratio (ROR) values for submitted queries.  
  - Operates asynchronously to avoid blocking Django requests.  
  - Returns results to the Django backend for storage and notification.

- **Communication Flow**  
  1. Django backend receives a new query from the frontend.  
  2. Django triggers the FastAPI analysis engine.  
  3. FastAPI calculates ROR values and returns them to Django.  
  4. Django stores results in the database and triggers the email notification.

---

### Notes

- The frontend **never communicates directly with FastAPI**; all interactions go through Django.  
- FastAPI is used solely for internal calculation and processing to optimize performance.  
