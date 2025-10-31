# Home Page (`HomePage.js`)

The **Home Page** is the landing screen of the REMEZ web application.  
It welcomes users, presents the system’s goals, and guides them toward authentication or learning more about the project.


###  Purpose

The page provides users with an overview of the REMEZ system and offers quick navigation to login, research information, or privacy details.  
It also includes a **cookie consent notice** and a **tutorial carousel** to help new users understand how to use the platform.


### Functional Overview

| Feature | Description |
|----------|--------------|
| **Navbar** | Displays the project logo (`REMEZ`) and a “Login” button that redirects to `/login`. |
| **Cookie Notice** | Appears on first load, informing the user about cookie usage. Can be dismissed. |
| **Welcome Banner** | “Welcome to REMEZ” title with a tagline — *Advanced Medication Interaction Analysis*. |
| **Description** | Explains the purpose: *discovering potential drug–reaction interactions using advanced analysis tools*. |
| **Feature Cards** | Three main cards describe the system’s capabilities: <br> 🧪 **Advanced Analysis** – data-driven evaluation <br> 🧠 **Evidence-Based** – research-backed reliability <br> ⚡ **Real-Time Results** – instant visualization of outcomes. |
| **Main Button** | “Login to Begin” — navigates to the `/login` route. |
| **Help Button** | A small “?” button that opens the interactive tutorial carousel. |
| **Tutorial Carousel** | Provides a step-by-step guide on how to use REMEZ (imported from `TutorialCarousel.jsx`). |
| **Footer** | Credits the developers and research collaboration, and links to `/about-research` and `/privacy-policy`. |


### Logic & State

| State Variable | Purpose |
|----------------|----------|
| `showTutorial` | Controls the visibility of the tutorial modal. |
| `showCookieNotice` | Controls whether the cookie notice banner is shown. |

The page uses React’s `useState` and `useEffect` hooks.  
`useEffect` triggers the cookie notice to appear once when the component mounts.


### Navigation Flow

- Clicking **“Login”** or **“Login to Begin”** → navigates to `/login` via `useNavigate`.  
- Clicking **“?”** → opens the tutorial carousel.  
- Clicking **“Got it!”** → hides the cookie banner.  
- Footer links:  
  - `/about-research` → About the Research page  
  - `/privacy-policy` → Privacy Policy page  


### Backend Interaction

This page does **not** perform any API calls.  
Its only interaction is routing (React Router) — backend communication starts later, on the **Login** or **Query** pages.


### Credits Section (Footer)

Created by **Eng. Leah Korol** and **Eng. Talya Kazayof**  
In collaboration with **Dr. Boris Gorelik**.


#### Edit Message (for Wiki commit)
