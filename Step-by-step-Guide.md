# Step-by-Step Guide

This page step-by-step system flow for using REMEZ.
It is intended for advanced users, researchers, and developers.


### 1. Create and Run an Analysis (How-To)

#### Step-by-Step Flow

1. User creates a new query
2. User selects:
   - One or more drugs
   - One or more reactions
   - Year and quarter range
3. Query is saved in the database
4. A Result object is automatically created
5. Pipeline analysis is triggered


### 2. Backend Processing Flow (System Step-by-Step)

#### Query Creation

1. `POST /api/v1/analysis/queries/`.
2. Query is validated and saved
3. A related Result object is created
4. Result status is set to:
   - `PENDING` (real pipeline)
   - `COMPLETED` (demo mode)

#### Pipeline Trigger

- The backend sends a request to the pipeline service with:
  - Drugs list
  - Reactions list
  - Time range
  - `external_id = result.id`



### 3. Pipeline Status Lifecycle

#### Status States

| Status | Meaning |
|------|--------|
| PENDING | Waiting for processing |
| RUNNING | Pipeline is running |
| COMPLETED | Analysis finished |
| FAILED | Error or timeout |

#### Status Update Logic

- Status is checked when:
  - Query is retrieved
  - Result is retrieved
- If the timeout threshold is exceeded, → status becomes `FAILED`.
- If pipeline returns completed data → result is updated



### 4. Recalculation Logic

#### Recalculation is Triggered When:

- Any of the following fields change:
  - `year_start`
  - `year_end`
  - `quarter_start`
  - `quarter_end`
  - `drugs`
  - `reactions`

#### Recalculation is NOT Triggered When:

- Result status is `PENDING` or `RUNNING`.
- Only non-ROR fields (e.g., query name) are updated


### 5. Handling Failed Results

#### Step-by-Step Recovery

1. Result status becomes `FAILED`.
2. User edits the query
3. On save:
   - If ROR fields changed → pipeline is triggered again
   - If not changed → pipeline retriggers only if the previous status was `FAILED`.



### 6. Timeout Handling

- Each pipeline task has a maximum allowed duration
- If exceeded:
  - Result is marked as `FAILED`.
  - No further pipeline checks are performed

The timeout is calculated from the query creation time.

### 7. Viewing Results

#### Step-by-Step

1. User opens the query or result page
2. Backend checks pipeline status if needed
3. Result data is returned:
   - ROR values
   - Confidence intervals
4. Frontend renders the chart


### 8. Email Notification Flow

#### Completion

1. Pipeline updates result status to `COMPLETED`.
2. Backend sends email:
   - Query name
   - Link to results

#### Failure

1. Pipeline updates result status to `FAILED`.
2. Backend sends error notification email


### 9. Error & Session Handling

#### Frontend Pages

| Page | Trigger |
|----|--------|
| 404 | Invalid route |
| 500 | Server error |
| Session Expired | JWT expired |
| Maintenance | Frontend unavailable |

#### Session Expired Flow

1. User is redirected to the Session Expired page
2. User clicks **Go to Login**
3. Session is renewed


### 10. When to Use This Guide

Use this page when you need:

- A full lifecycle overview
- Clear operational logic
- Backend–pipeline–frontend integration understanding

For raw endpoints and schemas, continue to **API Endpoints**.

