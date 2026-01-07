# REMEZ Documentation Wiki

Welcome to the official REMEZ documentation wiki!  
This wiki is intended for researchers, developers, and power users who want to understand and effectively use REMEZ.


### Table of Contents

1. [About Research](#about-research)
2. [Privacy & Copyright Policy](#privacy--copyright-policy)
3. [Maintenance Page](#maintenance-page)
4. [Error Pages](#error-pages)
5. [Tutorial / How-to & Step-by-Step Guide](#tutorial--how-to--step-by-step-guide)
6. [Documentation & References](#documentation--references)
7. [Research Papers](#research-papers)
8. [API Endpoints](#api-endpoints)


### About Research

REMEZ is an **evidence-based platform** built on validated research by Dr. Boris Gorelik, developed by Eng. Leah Korol and Eng. Talya Kazayof.  

The system allows users to:

- Analyze drug-reaction interactions.
- Visualize results and statistical relationships.
- Export results for research purposes.

The platform is intended for **research and professional use**, not for clinical diagnosis or medical advice.


### Privacy & Copyright Policy

All content, design, software, and materials on this website are the intellectual property of REMEZ and its creators.  

No part of this site may be copied, reproduced, or distributed in any form without the **express written permission** of the authors.  

Unauthorized use or reproduction of any materials is strictly prohibited. By using this website, you agree to comply with these terms.

**Created by:** Eng. Leah Korol and Eng. Talya Kazayof  
**In collaboration with:** Dr. Boris Gorelik


### Maintenance Page

Our platform may occasionally undergo scheduled maintenance.  

During these periods, users will see a maintenance page indicating that the system is temporarily unavailable.  

- Page title: `We'll be back soon!`  
- Message: `Our platform is currently undergoing scheduled maintenance. Thank you for your patience!`  
- Home button redirects to the main page.  

The maintenance page ensures users are aware of system downtime while keeping branding consistent.



### Error Pages

#### 404 Not Found

- Page title: `404`  
- Message: `Oops! The page you’re looking for doesn’t exist or has been moved.`  
- Home button redirects to the main page.  

#### 500 Server Error

- Message: `Oops! Something went wrong on our end. Please try again later.`  
- Home button redirects to the main page.

#### Session Expired

- Message: `Your session has expired. Please log in again to continue.`  
- Button redirects to the login page.

All error pages maintain consistent branding and footer information.



### Tutorial / How-to & Step-by-Step Guide

#### Step 1: Log In

1. Go to the login page.
2. Authenticate using Google or email/password.
3. Upon successful login, access your dashboard.

#### Step 2: Create a Query

1. Click on `New Query`.
2. Select drugs and reactions of interest.
3. Specify time frame (year & quarter).
4. Submit query to trigger analysis.

#### Step 3: View Results

1. Navigate to `My Queries`.
2. Click on a query to view the result.
3. Result status may initially be `PENDING`. Refresh or wait for completion.
4. Once `COMPLETED`, view statistical charts and ROR values.

#### Step 4: Export / Share

- Export charts or tables for research purposes.
- Share query names or results with collaborators.

This guide combines **how-to instructions** with a **step-by-step workflow** for clarity.



### Documentation & References

- Official REMEZ research documentation.  
- Data model references for **Query, Result, DrugName, ReactionName**.  
- Email and pipeline integration protocols.  
- DRF (Django REST Framework) serializers and viewsets.  

> For full implementation details, refer to the `analysis/serializers.py`, `analysis/views.py`, and `analysis/services/pipeline_service.py` in the codebase.


### Research Papers

The platform is built upon validated research:

- Gorelik B., et al., *"Statistical Methods for Drug-Reaction Interaction Analysis"*, 2022.  
- Additional papers on disproportionality analysis and pharmacovigilance methods.

Users are encouraged to cite these publications when referencing REMEZ in their research.


### API Endpoints

All endpoints use **JSON** and require **JWT authentication** unless specified.

#### Authentication

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/api/v1/auth/google-login/` | POST | No | Login with Google. Returns JWT tokens. |
| `/api/v1/auth/google-register/` | POST | No | Register via Google OAuth. Returns JWT tokens. |
| `/api/v1/auth/logout/` | POST | Yes | Logout the authenticated user. |

**Payload example:**

```json
{
  "google_id": "string",
  "email": "user@example.com",
  "name": "User Name"
}
```

### Queries

**GET** `/api/v1/analysis/queries/`

 - Auth: Yes

 - Description: List all queries for the authenticated user.

**POST** `/api/v1/analysis/queries/`

 - Auth: Yes

 - Description: Create a new query. Triggers pipeline or demo result.

**GET** `/api/v1/analysis/queries/{id}/`

 - Auth: Yes

 - Description: Retrieve single query (updates result if pending/running).

**PATCH** / **PUT** `/api/v1/analysis/queries/{id}/`

 - Auth: Yes

 - Description: Update query. Recalculates the pipeline if ROR fields have changed.

**DELETE** `/api/v1/analysis/queries/{id}/`

 - Auth: Yes

 - Description: Delete query.

**GET** `/api/v1/analysis/queries/queries-names/`

 - Auth: Yes

 - Description: List query names of authenticated user.

### Results

**GET** `/api/v1/analysis/results/`

 - Auth: Yes

 - Description: List all results for authenticated user.

**GET** `/api/v1/analysis/results/{id}/`

 - Auth: Yes

 - Description: Retrieve a single result. Updates the status if pending/running.

**PUT** `/api/v1/analysis/results/update-by-task/{task_id}/`

 - Auth: Pipeline only

 - Description: Update result using external task_id. Sends notification emails.

### Pipeline Health (Internal)

**GET** `/api/v1/pipeline/health/`

 - Auth: No

 - Description: Returns 200 OK if pipeline service is healthy.

### Drug & Reaction Names

**GET** `/api/v1/analysis/drugs/search/{prefix}/`

 - Auth: Yes

 - Description: Search drug names starting with a prefix (min 3 chars).

**GET** `/api/v1/analysis/reactions/search/{prefix}/`

 - Auth: Yes

 - Description: Search reaction names starting with a prefix (min 3 chars).

### Notes

 - POST/PUT endpoints validate input and return:

    - 400 → Bad Request

    - 404 → Not Found

    - 409 → Conflict

    - 500 → Internal Server Error

 - JWT token must be sent in the Authorization header:
```
Authorization: Bearer <token>
```

 - Pipeline-triggered results may initially be PENDING; check Result.status for updates.

 - All responses are in JSON.