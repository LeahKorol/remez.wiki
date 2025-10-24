# Project Overview

**REMEZ** is a web-based platform designed to support researchers in analyzing drug-adverse event relationships based on validated scientific data. It provides a guided workflow from query creation to receiving results, combining a responsive frontend with robust backend services.

### Purpose
REMEZ allows users to:
- Create and submit queries specifying drugs, reactions, and time periods.
- Receive reliable statistical analysis on drug-reaction relationships.
- Track the status of submitted queries and access historical results.
- Download analysis data as CSV or PNG charts or view in a table.

### Key Features
- **User Authentication:** Secure login and registration managed by Django backend. Include login by Google.
- **Query Management:** Create, edit, delete, and view queries through a streamlined interface.
- **Analysis Engine:** FastAPI service that calculates ROR (Reporting Odds Ratio) values based on query data by pipeline.
- **Notifications:** Email alerts when analyses are ready.
- **Interactive Charts:** Visualization of results with confidence intervals and log-transformed values in ROR graph.
- **Tutorial Overlay:** Step-by-step guidance for new users via `TutorialCarousel`.

### Technology Stack
- **Frontend:** React, CSS, React Router
- **Backend:** Django for authentication, user management, database ORM; FastAPI for analysis processing and notifications
- **Utilities:** Token handling, form validation, toast notifications

### Workflow Overview
1. User logs in or registers via the React frontend.
2. User creates a query specifying drugs, reactions, and time range.
3. Django backend validates and stores query data in the database.
4. FastAPI Analysis Engine calculates ROR values asynchronously.
5. Users receive notifications via email and can view results in the profile page.
6. Data visualization and export options are available directly in the frontend.

