# Loading Page

This page handles the **intermediate loading state** shown to the user after submitting an analysis query.  
It continuously polls the backend (Django + FastAPI pipeline) until the analysis result is available or an error occurs.

### Route

`/loading`

This page is reached after submitting a query from the **Query Form** or **Profile** page (when recalculating results).
 

### Purpose

To provide a visual progress indicator and keep the user informed while the REMEZ analysis pipeline runs.  
It ensures a smooth user experience by automatically handling status updates, polling, and navigation once the result is ready.
 

### Core Logic Overview

1. #### Initialization

   - The page expects `queryData` to be passed via `location.state` (React Router).
   - If no `queryData` is found → redirects to `/profile`.
   - Determines if the user updated an existing query (`isUpdate` flag).

   ``` js
   const queryData = location.state?.queryData;
   const isUpdate = location.state?.isUpdate || false;
   ```

2. #### Polling Flow
   The loading logic works in **two stages:**
 
   **Stage 1 — Poll for Result Creation**
   - The system polls GET /api/v1/analysis/queries/{id}/ every 5 seconds.
   - Once a related result.id appears → moves to Stage 2.
   - Timeout after 5 minutes → redirects back to /profile with a message.

   **Stage 2 — Poll for Result Completion**
   - Polls GET /api/v1/analysis/results/{id}/ every 5 seconds.
   - If status = "completed" → navigates to /analysis-email-notification.
   - If status = "failed" → redirects to /profile with an error toast.
   - If timeout (10+ minutes) → informs the user the process is still running.

3. #### Safe Timeout Handling
   The component keeps a timeoutRef and an isPollingCancelled flag to safely cancel requests when the user leaves the page or navigates elsewhere.

4. #### Visual Progress Simulation
   Progress is simulated gradually (10–90%) based on polling attempts, then jumps to 100% when the result is ready.
   ```
   const progressValue = Math.min(90, 10 + attempts * 1.5);
   setProgress(progressValue);
   ```


### UI Components

| Section | Description |
|----------|--------------|
| **Video Animation** | Plays `REMEZ_animation.mp4` as a loading animation (fallback to CSS spinner if not loaded). |
| **Status Message** | Dynamically updates with current stage text (e.g., “Waiting for analysis to start…”). |
| **Progress Bar** | Reflects pseudo-progress based on polling attempts. |
| **Query Summary** | Displays query metadata: name, time range, drugs, reactions. |
| **Buttons** | “Return to Profile” allows safe navigation away mid-process. |


### Navigation Flow
<img width="500" height="350" alt="ChatGPT Image Nov 2, 2025, 01_06_48 PM" src="https://github.com/user-attachments/assets/61ec66c9-eb49-4fc4-ba05-861735c815d0" />


### Backend Interaction

| Stage | API Endpoint | Description |
|--------|---------------|-------------|
| Poll query existence | `GET /api/v1/analysis/queries/{id}/` | Checks if FastAPI has created a `Result` object for the submitted query. |
| Poll result status | `GET /api/v1/analysis/results/{id}/` | Continuously polls to check the result status (`pending`, `failed`, or `completed`). |
| Fetch full query | `GET /api/v1/analysis/queries/{id}/` | Retrieves the final query data once the analysis completes, including computed ROR values. |

All API calls are wrapped in `fetchWithRefresh()`, ensuring **JWT token refresh** is handled automatically.  
This function abstracts away the authentication logic, providing a smooth and resilient polling mechanism.



### Integration Summary

- **Frontend:** Built with React + React Router.  
  Uses `useEffect` hooks for lifecycle-based polling and `react-toastify` for live notifications.  
- **Backend:**
  - **Django:** Handles authentication, query creation, and triggers FastAPI tasks.
  - **FastAPI:** Executes the analysis logic asynchronously, updating results in PostgreSQL.  
- Once FastAPI marks a result as `completed`, the system redirects the user to `/analysis-email-notification` to confirm result delivery.



### User Experience Notes

- The user can safely **leave the page** — analysis continues on the server.  
- If the page remains open, the frontend auto-detects completion and redirects to the next step.  
- **Error states** (500/404/timeouts) are handled gracefully with toast notifications and redirects.  
- Progress is simulated visually but tied to actual polling success to give users a sense of responsiveness.




