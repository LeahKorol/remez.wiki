#  Query Results Page (`/queries/:queryId`)

This page displays the full results of a user’s query — including metadata, analyzed drugs/reactions, and statistical visualization via the ROR (Reporting Odds Ratio) chart.  
It also handles authentication validation, conditional rendering based on the analysis state, and dynamic UI modals for detailed lists.

### Purpose

The **Query Results Page** serves as the central interface for reviewing completed or ongoing analyses.  
It retrieves query data from the backend (via Django REST API) and visually represents analysis outcomes with contextual feedback (loading, failed, empty, or completed).


### Main Features

| Feature | Description |
|----------|-------------|
| **Dynamic Data Fetching** | Fetches query details and results from Django API using JWT authentication. |
| **ROR Visualization** | Renders a statistical chart using the custom `RorChart` component. |
| **Responsive Layout** | Automatically adjusts between loading, error, and result states. |
| **Drugs & Reactions Modals** | Displays long lists of items in modal pop-ups. |
| **Access Control** | Redirects unauthenticated users to the login page. |
| **Error Handling** | Redirects to `/404`, `/500`, or `/login` on specific API errors. |
| **UI Feedback** | Includes progress indicators, empty states, and failure messages. |


### Technical Overview

#### **Frontend: React Logic**
- Uses React hooks (`useState`, `useEffect`, `useParams`, `useNavigate`, `useLocation`).
- Manages both **loading states** and **delayed fetch completion** for better UX (`minLoadingTime = 1000ms`).
- Stores the query object either from navigation state (`location.state?.queryData`) or API.
- Displays fallback UIs depending on the `queryData.result.status`:
  - `completed` + `ror_values` → show chart  
  - `completed` + no results → empty state  
  - `failed` → error message  
  - anything else → “in progress” placeholder  


#### Data Flow
<img width="800" height="350" alt="צילום מסך 2025-11-01 212413" src="https://github.com/user-attachments/assets/21e5df93-48c5-4aea-b81c-a7bc5a76f234" />


### API Endpoints Used

| Endpoint | Method | Purpose |
|---------------|---------|-------------|
| `/api/v1/analysis/queries/{id}/` | `GET` | Fetches analysis results (`drugs_details`, `reactions_details`, `result`) |

> All requests include the header: `Authorization: Bearer <JWT token>`


### Component Composition
| Component | Description | 
|---------------|---------|
| QueryResultPage | Main page container handling fetch, state, and conditional rendering. | 
| RorChart | Displays analysis results using Chart.js (line chart with zoom/pan). | 
| Modal (inline) | Displays full lists of drugs or reactions when “View all” is clicked. | 
| axiosConfig | Configures Axios instance with base URL and interceptors | 


### UI Structure
```
Header
 ├─ Back button → /profile
 ├─ Logo (navigates to /)
 └─ Placeholder for spacing

Main Content
 ├─ Query Title
 ├─ Query Info Card
 │   ├─ Period (from/to)
 │   ├─ Drugs (with modal)
 │   ├─ Reactions (with modal)
 │   └─ Created Date
 ├─ Chart Container
 │   ├─ ROR Chart (if completed)
 │   ├─ Empty State (if no results)
 │   ├─ Error State (if failed)
 │   └─ Loading/Progress State
 └─
```

### State Management Summary
| State Variable | Type | Description |
|---------------|---------|-------------|
| queryData | object | Holds query metadata and result payload. |
| loading | boolean | Manages loading spinner and transition delay. |
| showDrugsModal | boolean | Controls drug modal visibility. |
| showReactionsModal | boolean | Controls reaction modal visibility. |


### Conditional Rendering Logic
```
IF loading → show spinner
ELSE IF !queryData → show “No data” message
ELSE IF result.status == "completed" AND ror_values.length > 0 → show RorChart
ELSE IF result.status == "completed" → show empty state
ELSE IF result.status == "failed" → show error state
ELSE → show progress placeholder
```

### Authentication Flow
- Each query request includes a JWT in the `Authorization` header.
- If the token is missing or expired:
   - The user is redirected to `/login`, preserving the intended return route (`state.from`).
- If unauthorized, expired, or invalid response received → clears token from `localStorage`.


### Error Handling & Redirects
| Error Type | HTTP Code | Redirect/Action |
|---------------|---------|-------------|
| Unauthorized | 401 | Clear token → `/login` |
| Not Found | 400 | Redirect to `/404` |
| Server Error | 500 | Redirect to `/500` |
| Other | --- | Stop loading, show fallback |


### Security Notes
- Access restricted to authenticated users only.
- JWT stored securely in `localStorage` (short-term tokens).
- Backend verifies ownership of the query before returning data.
- No sensitive information is exposed to the frontend.







