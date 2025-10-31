# Query Forms & Analysis

This page documents the **Query creation and analysis flow** in REMEZ — the UI, validation, backend interactions, and UX details for the `QueryForm` component and the overall analysis pipeline.


### Purpose

The Query Form allows authenticated users to define an analysis request specifying:

- One or more **drugs** (autocomplete search)
- One or more **reactions** (autocomplete search)
- A **time range** (start/end year and start/end quarter)
- A **query name**

After submitting (Save + Calc / Update + Calc), the query is stored in Django, and a pipeline run is triggered in FastAPI. While the analysis runs, the UI navigates to `/loading` and polls for results.


### Component: `QueryForm.jsx`

**Location:** `src/components/QueryForm.jsx`

**Props:**
- `onSubmit(e, FormData)` — called when form is validated and submitted.
- `onCancel()` — cancel editing.
- `showToastMessage(message)` — show a short notification.
- `isEditing`, `isSubmitting`, `resetTrigger` — control UI state.
- `initial*` props for editing prefilled values.

**Main behavior (from code):**
- Local state: `queryName`, `yearStart`, `yearEnd`, `quarterStart`, `quarterEnd`, `drugs[]`, `reactions[]`.
- Autocomplete search for drugs and reactions using debounced calls to the backend (300 ms after last keystroke; minimum 3 chars).
- Add/remove drug & reaction input fields (prevents adding new field while an existing one is empty).
- Client-side validation on submit (required fields; at least one drug and reaction).
- On success calls `onSubmit(e, {...})` with normalized data structure.
- If `isSubmitting` is true, the submit button is disabled and the label shows `Saving...` or `Updating...`.

### UI Features & UX Notes

- **Autocomplete**: When typing ≥ 3 characters, `fetchWithRefresh('/api/v1/analysis/drug-names/search/{prefix}/')` and `/reaction-names/search/{prefix}/` are called. Results are displayed under the input, and the user clicks to select (populates `id` and `name`).
- **Debounce**: 300 ms debounce implemented with `useRef()` + `setTimeout`.
- **Add/Remove fields**:
  - `Add Drug` / `Add Reaction` buttons add a new input row.
  - If only one field exists, remove clears the content; if many, remove deletes the field.
  - Prevents adding a new field if an existing one is empty.
- **Inline validation**: local form validation collects errors and renders them through `ToastNotification` components; the page scrolls to top when validation errors appear.
- **Submit behavior**:
  - If validation passes, `onSubmit` receives: `{ queryName, yearStart, yearEnd, quarterStart, quarterEnd, drugs, reactions }`.
  - The caller (UserProfile) sends an API request to create/update a query in Django and then navigates to `/loading` (if the user clicked Save + Calc).
  - The `/loading` page is responsible for polling query status until analysis completes.


### Client-side Validation Rules (in `QueryForm`)

- `queryName` required.
- `yearStart` and `yearEnd` required.
- `quarterStart` and `quarterEnd` required.
- At least one drug name is required (non-empty).
- At least one reaction name is required (non-empty).
- Errors are collected into objects `{ id, message }` and displayed via `ToastNotification`.


### API Endpoints (used by Query form & pipeline)

| Purpose | Method | Endpoint |
|---------|--------|----------|
| Search drug names | GET (via `fetchWithRefresh`) | `/api/v1/analysis/drug-names/search/{prefix}/` |
| Search reaction names | GET (via `fetchWithRefresh`) | `/api/v1/analysis/reaction-names/search/{prefix}/` |
| Create query | POST | `/api/v1/analysis/queries/` |
| Update query | PUT | `/api/v1/analysis/queries/{id}/` |
| Get query details | GET | `/api/v1/analysis/queries/{id}/` |
| Delete query | DELETE | `/api/v1/analysis/queries/{id}/` |
| Get result (polled from Loading) | GET | `/api/v1/analysis/results/{id}/` or Django query status endpoint |

> Notes:
> - All authenticated endpoints require a valid JWT in the Authorization header (`Bearer <token>`). The app uses `fetchWithRefresh()` helper to automatically refresh tokens when needed.
> - The frontend does not call FastAPI directly for start/stop; Django triggers the pipeline, and FastAPI updates the results in the DB. Frontend polls Django.


### End-to-End Flow (high level)
<img width="400" height="536" alt="ChatGPT Image Oct 31, 2025, 03_46_53 PM" src="https://github.com/user-attachments/assets/c110db95-0a27-4796-a8a4-8e3960cbe5f9" />


### Example Payload (frontend → Django)
```
{
  "name": "My Query",
  "year_start": 2018,
  "year_end": 2020,
  "quarter_start": 1,
  "quarter_end": 4,
  "drugs": [123, 456],         // drug IDs selected from autocomplete
  "reactions": [12, 34],       // reaction IDs selected from autocomplete
  "user_id": 42
}
```

### Helper functions & integration points
- `fetchWithRefresh(url, options)` — central helper that refreshes JWT if expired and repeats the request.
- `showToastMessage(msg)` — displays quick messages; also used to prevent adding fields when previous ones are empty.
- `onSubmit` (parent `UserProfile`) must:
   * call `POST /api/v1/analysis/queries/` (or `PUT` for updates),
   * add the returned query to `savedQueries`,
   * and navigate to `/loading` with the returned query data when the user wants to run analysis.

### Error Handling & Edge Cases
- Network/server errors set an appropriate UI message (alert or toast) — parent handles navigation to `/500` or `/not-found` where appropriate.
- `fetchWithRefresh` handles token expiry (redirect to /session-expired if refresh fails).
- Adding a new drug/reaction is blocked while an existing input is empty to reduce accidental empty rows.
- Search results are only shown when the prefix length ≥ 3 to reduce load.

### Performance & UX Considerations
- **Debounce** (300 ms) reduces API calls while typing.
- **Min length (3)** reduces spurious searches
- **Optimistic UX:** after save, user is redirected to `/loading to see progress; saved queries list is updated immediately.
- **Accessibility**: plain inputs + buttons—recommend adding ARIA labels for the search results and form controls in the future.


### Future Enhancements (suggestions)
- Allow selecting multiple items from a dropdown with keyboard navigation.
- Add client-side caching for recent drug/reaction searches to reduce repeated network calls.
- Show approximate time-to-completion on `/loading` based on historical task durations.
- Validate year/quarter semantics more strictly (e.g., year_start ≤ year_end, quarter ranges consistent).


