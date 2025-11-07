# Maintenance Page

### Overview
The **Maintenance Page** serves as a fallback interface displayed to users when the frontend application is temporarily unavailable — typically during deployments, builds, or scheduled updates.  
It ensures a graceful user experience and communicates downtime status clearly.

### Frontend Component — `MaintenancePage.jsx`

#### File Location
`frontend/src/pages/MaintenancePage.jsx`

#### Purpose
Displays a static message indicating that the platform is under maintenance, with an option to return to the homepage once available.

#### Key Elements

| Section | Description |
|----------|-------------|
| **Header (Navbar)** | Displays the “REMEZ” logo in gradient text. No navigation links. |
| **Main Content** | Includes a maintenance illustration, headline (“We’ll be back soon!”), and description of scheduled maintenance. |
| **Action Button** | “Back to Home” button linking to `/`. (Uses inline hover styles for color change.) |
| **Footer** | Displays © current year and “REMEZ. All rights reserved.” |

#### Styling
- All styling is **inline** for quick rendering even when CSS bundles are unavailable.
- Layout uses `flex` and `column` direction to vertically center content.
- Color palette:  
  - Background: `#f9f9fb`  
  - Accent gradient: `#7b42e0 → #5e68f1`  
  - Button: `#111827` (dark mode aesthetic)

### Backend Logic — `frontend_fallback.py`

#### File Location
`backend/frontend_fallback.py`

#### Purpose
Handles the routing logic when the React build files cannot be served (e.g., missing `index.html` or during deployment).

#### Key Functions

| Function | Description |
|-----------|--------------|
| **`serve_main(request)`** | Main entry point for serving the frontend. Checks possible paths for `index.html` (Vite, React, or custom build). If found, returns the file content. |
| **`frontend_down(request)`** | Fallback function rendering the Django template `errors/maintenance.html` with current year and HTTP 503 status. Triggered when no frontend build is detected. |

#### Possible Frontend Paths Checked
1. `BASE_DIR.parent/frontend/dist/index.html` → Vite builds  
2. `BASE_DIR.parent/frontend/build/index.html` → React builds  
3. `BASE_DIR/frontend/index.html` → Custom or local builds  

### URL Configuration

#### File Location
`backend/urls.py`

#### Relevant Routes
```python
path("frontend-down/", frontend_fallback.frontend_down, name="frontend_down"),
path("", frontend_fallback.serve_main, name="main_index"),
```

- `/frontend-down/` → Displays maintenance page (503).
- `/` → Serves the main app, or if unavailable, redirects to the maintenance page.

### Template Reference (Django)
HTML template path: 

`backend/templates/errors/maintenance.html`

This template typically loads the React-based maintenance screen or a static HTML equivalent.


### Summary
| Layer | Component / File | Responsibility |
|-----------|--------------|--------------|
Frontend | `MaintenancePage.jsx` | Displays downtime message and visual notice
Backend (Django) | `frontend_fallback.py` | Detects missing frontend build and serves maintenance response
URL Mapping | `urls.py` | Exposes `/frontend-down/` and root fallback
Status Code | `503 Service Unavailable` | Indicates temporary downtime



