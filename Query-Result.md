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
| RorChart |  | 
|  |  | 
|  |  | 
|  |  | 
|  |  | 




