# Tutorial – Running Your First Analysis in REMEZ

This tutorial walks you through the complete process of running your first drug–reaction analysis in **REMEZ**, from creating a query to interpreting the results.

The guide is intended for researchers, analysts, and power users with no prior technical knowledge required.



### 1. Overview

REMEZ allows you to analyze potential associations between **drugs** and **adverse reactions** using real-world pharmacovigilance data.

Each analysis is called a **Query** and produces a **Result** that includes:
- ROR values
- Confidence intervals
- Time-based comparisons
- Status tracking


### 2. Creating a New Query

#### Step 1: Navigate to the Queries Page
After logging in, go to the **Queries** page from the main dashboard.

Click **Create New Query**.



#### Step 2: Enter Basic Information

Fill in the following fields:

- **Query Name**  
  A descriptive name to help you identify the analysis later.

- **Year Range**
  - `Year Start`
  - `Year End`

- **Quarter Range**
  - `Quarter Start`
  - `Quarter End`

These define the time window used for the analysis.


### 3. Selecting Drugs and Reactions

### Step 3: Choose Drugs
Start typing the name of a drug in the **Drugs** field.

- Autocomplete suggestions will appear after entering at least **3 characters**
- You can select **multiple drugs**

#### Step 4: Choose Reactions
Similarly, search and select one or more **adverse reactions**.

> Drug and reaction terms are based on standardized pharmacovigilance vocabularies.


### 4. Running the Analysis

#### Step 5: Submit the Query
Click **Run Analysis**.

Once submitted:
- The query is saved
- A result is created automatically
- The pipeline analysis is triggered in the background

You will be redirected to the query details page.



### 5. Understanding Query Statuses

Each query result has a **status**:

| Status | Meaning |
|------|--------|
| `PENDING` | The analysis was created and is waiting to start |
| `RUNNING` | The pipeline is currently processing the data |
| `COMPLETED` | The analysis finished successfully |
| `FAILED` | An error occurred during processing |

Statuses update automatically when you view the query.


### 6. Viewing Results

Once the status is **COMPLETED**, the results section becomes available.

You will see:
- **ROR values** for each time period
- **Lower and upper confidence bounds**
- Interactive charts for comparison

Hovering over the chart provides exact numeric values.


### 7. Updating an Existing Query

You may edit a query after creation.

#### Important Rules:
- If the query is `PENDING` or `RUNNING`, changes will **not** retrigger analysis
- If ROR-related fields change (time range, drugs, reactions), a **new analysis is triggered**
- If the previous result failed, updating the query will retry the analysis

### 8. Email Notifications

You will receive an email when:
- An analysis **successfully completes**
- An analysis **fails**

The email includes:
- Query name
- Status
- A direct link to view results


### 9. Common Scenarios

#### Session Expired
If your session expires, you will be redirected to the login page.

#### Page Not Found (404)
Displayed when accessing an invalid or removed page.

#### Server Error (500)
Displayed when a system error occurs during processing.



### 10. Next Steps

You now know how to:
- Create and manage queries
- Run analyses
- Interpret results
- Understand system behavior

Continue with:
**Step-by-Step System Flow** to learn how REMEZ works internally.

