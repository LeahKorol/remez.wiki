# User Profile Page

The **User Profile** page serves as the main workspace of the REMEZ system.  
It allows authenticated users to manage their analysis queries, view previous results, and interact directly with the FastAPI backend.


### Purpose

The page is designed as the **central hub** for user interaction:
- Displays the user's information and stored analysis history.  
- Enables creating, editing, viewing, and deleting queries.  
- Provides direct integration with backend services for live data processing.  
- Includes a built-in tutorial overlay for guided onboarding.  
- Handles session validation, token refreshing, and error redirections.


### Core Functionality

| Feature | Description |
|----------|--------------|
| **Query Management** | Users can create new queries or update existing ones. Queries include drugs, reactions, date ranges, and a name. |
| **View Results** | Each saved query can be expanded to display its ROR analysis graph (via `QueryDetailsView`). |
| **Edit / Delete Queries** | Users can modify completed queries or delete them entirely (with confirmation modal). |
| **Live Polling Integration** | Redirects to `/loading` page while backend processing occurs. |
| **Tutorial Mode** | Optional help carousel (`TutorialCarousel`) explaining how to use the system. |
| **Session Handling** | Verifies and refreshes JWT tokens using `fetchWithRefresh`. Redirects to `/session-expired` when invalid. |
| **Error Routing** | Automatically redirects to `/404`, `/500`, or `/session-expired` depending on backend responses. |
| **Notifications** | Uses `ToastNotification` for user feedback on query status, errors, and success messages. |


### State Management

| State Variable | Purpose |
|----------------|----------|
| `user` | Stores authenticated user data fetched from `/api/v1/auth/user/`. |
| `savedQueries` | Holds all previous user queries fetched from `/api/v1/analysis/queries/`. |
| `viewMode` | Controls the current UI state: `"new"`, `"edit"`, or `"view"`. |
| `drugs`, `reactions` | Arrays managing selected drug/reaction filters for queries. |
| `yearStart`, `yearEnd`, `quarterStart`, `quarterEnd` | Date range selectors for analysis periods. |
| `queryName` | Custom name for the query. |
| `showTutorial`, `showDeletePopup`, `showLogoutPopup` | Boolean flags for modal and overlay visibility. |
| `toastMessage`, `showToast` | Manage temporary user notifications. |


### Components Used

| Component | Description |
|------------|--------------|
| **Sidebar** | Displays saved queries, allows switching between them, and provides logout options. |
| **QueryForm** | Main form for defining drug/reaction parameters, time range, and query name. |
| **QueryDetailsView** | Displays analysis results and ROR graphs for a selected query. |
| **ToastNotification** | Floating notification messages for feedback. |
| **TutorialCarousel** | Overlay guide to assist new users with system navigation. |


### API Endpoints

| Endpoint | Method | Purpose |
|-----------|---------|----------|
| `/api/v1/auth/user/` | `GET` | Fetch current authenticated user. |
| `/api/v1/analysis/queries/` | `GET` | Retrieve list of saved user queries. |
| `/api/v1/analysis/queries/{id}/` | `GET` | Retrieve details of a specific query. |
| `/api/v1/analysis/queries/` | `POST` | Create a new analysis query. |
| `/api/v1/analysis/queries/{id}/` | `PUT` | Update an existing query. |
| `/api/v1/analysis/queries/{id}/` | `DELETE` | Delete a saved query. |
| `/api/v1/auth/logout/` | `POST` | Invalidate session and clear token. |


### Authentication & Security

- Access restricted to authenticated users only.  
- Relies on **JWT tokens** stored in `localStorage`.  
- Uses the helper `fetchWithRefresh()` to refresh expired tokens automatically.  
- On unauthorized access, the user is redirected to `/session-expired`.  
- Logout clears the token and redirects to `/`.


### UX Flow

<img width="400" height="500" alt="user_profile_flow" src="https://github.com/user-attachments/assets/64a557fc-7bc0-42da-9d79-370a091402a8" />


### Navigation Links

- **From:**  
  - `/login` → after successful authentication

- **To:**  
  - `/loading` → while an active query is being processed  
  - `/queries/:queryId` → view specific analysis results  
  - `/session-expired`, `/500`, `/404` → error handling pages  
  - `/` → when logging out (session cleared)

### Future Enhancements

- Add query filtering or search in the Sidebar.
- Enable data export directly from QueryDetailsView.
- Allow tag-based query organization.
- Introduce dark/light theme toggle.

