# 🔄 Zoho Projects → Zoho Creator Sync (Deluge)

**Function:** `Update_Project_task_RR`
**Trigger:** Zoho Projects Workflow Rule → Task Updated

A Zoho Deluge function that fires automatically whenever a task is updated in Zoho Projects. It fetches the latest project and task details — including all custom fields — and **syncs them to a Zoho Creator record** in real time. If the Creator record does not yet exist, the function creates it. Client records are matched intelligently with a 3-strategy fuzzy lookup and auto-created if still not found.

---

## 📌 Table of Contents

- [Use Case](#-use-case)
- [How It Works](#-how-it-works)
- [Architecture Overview](#-architecture-overview)
- [Prerequisites](#-prerequisites)
- [Setup Instructions](#-setup-instructions)
- [Configuration](#-configuration)
- [Function Arguments](#-function-arguments)
- [Field Mapping Reference](#-field-mapping-reference)
- [Client Lookup Logic](#-client-lookup-logic)
- [Return Values](#-return-values)
- [Sample Log Output](#-sample-log-output)
- [Extending the Script](#-extending-the-script)
- [Notes & Limitations](#-notes--limitations)

---

## 🎯 Use Case

This function is built for teams that maintain a **live project dashboard or portal in Zoho Creator** that must stay in sync with project and task activity happening in **Zoho Projects**. Instead of manually updating the Creator database, any task change in Zoho Projects triggers an automatic sync.

**Who needs this:**

| Role | Benefit |
|---|---|
| Project Managers | Creator dashboard always reflects live task status and ownership |
| Finance / Billing Teams | Invoice status and sale order totals sync automatically |
| Operations Teams | Engine, location, and test type data always current in the portal |
| Admins / Analysts | No manual data entry — Creator is the single source of truth |

**Real-world scenario:** A field operations company runs engine emission tests tracked in Zoho Projects. Each project has one task representing a scheduled test job. When the assigned technician updates the task status from *In Progress* to *Completed*, this function fires, updates the Creator record, links it to the correct client, and refreshes all field values — automatically.

---

## ⚙️ How It Works

The function executes **five sequential steps** on every task update:

```
Step 1 → Fetch Project Details from Zoho Projects API
         └─ Owner, dates, custom fields (Customer, Engine Name, Location, Invoice)

Step 2 → Fetch Task Details from Zoho Projects API
         └─ Name, status, owner (full_name), dates, custom fields, tags
         └─ Strip HTML from rich-text fields (e.g. Test Type)
         └─ Customer fallback: task → project

Step 3 → Build the Creator Update Map
         └─ Assemble all field values into a key-value map
         └─ Field link names must match your Zoho Creator form

Step 4 → Client Lookup in Creator (3-strategy fuzzy match)
         └─ Exact → Contains → Starts With → Auto-Create

Step 5 → Upsert Creator Record
         └─ Search by Project_Id
         └─ UPDATE if found | CREATE if not found
```

---

## 🏗️ Architecture Overview

```
Zoho Projects
  └─ Task Updated (any field change)
       └─ Workflow Rule fires → calls Update_Project_task_RR

Deluge Function
  ├─ GET /projects/{project_id}/          → Project API
  ├─ GET /projects/{project_id}/tasks/{task_id}/  → Task API
  ├─ zoho.creator.getRecords (Contacts)   → Client Lookup
  ├─ zoho.creator.createRecord (Contact)  → Client Auto-Create (if needed)
  ├─ zoho.creator.getRecords (Projects)   → Check if record exists
  └─ zoho.creator.updateRecord / createRecord → Upsert
```

**Connections used:**
- `project_connection` — Zoho OAuth for Zoho Projects REST API calls
- `zoho_projects_conn` — Zoho Creator native connection for Creator operations

---

## ✅ Prerequisites

Before deploying this function, ensure the following are in place:

1. **Zoho Projects** account with projects containing tasks and custom fields
2. **Zoho Creator** app with:
   - A Projects form/report (link name: `Projects_for_Admins`)
   - A Contacts form/report (link name: `Contacts_for_Admins`)
   - An Add Contact form (link name: `Add_Contact`)
   - A Schedule Project form (link name: `Schedule_A_Project_Release`)
3. **Zoho Connection** named `project_connection` with scopes:
   - `ZohoProjects.portals.READ`
   - `ZohoProjects.projects.READ`
   - `ZohoProjects.tasks.READ`
4. **Zoho Creator connection** named `zoho_projects_conn` (built-in Creator connection)
5. Your **Zoho Projects Portal ID** (numeric)
6. Your **Zoho Creator App Owner username** and **App Link Name**

---

## 🚀 Setup Instructions

### Step 1 — Create the Zoho Connection (`project_connection`)

1. Go to **Zoho Developer Console** → **Connections** → **Create Connection**
2. Select **Zoho OAuth**
3. Name it exactly: `project_connection`
4. Add scopes: `ZohoProjects.portals.READ`, `ZohoProjects.projects.READ`, `ZohoProjects.tasks.READ`
5. Click **Create & Connect** and authorize

### Step 2 — Find Your Portal ID

Call the Portals API to get your numeric Portal ID:
```
GET https://projectsapi.zoho.com/restapi/portals/
```
The response contains `"id"` — that is your `portalId`.

### Step 3 — Find Your Creator App Details

1. Open your Zoho Creator app
2. The **App Owner** is the Zoho account username (e.g. `john.doe`)
3. The **App Link Name** is visible in the browser URL: `creator.zoho.com/YOUR_OWNER/YOUR_APP_LINK/`
4. Confirm your form and report link names match what the script uses (see [Configuration](#-configuration))

### Step 4 — Deploy the Function

1. In **Zoho Projects** → **Settings** → **Automation** → **Functions**, create a new function
2. Name it: `Update_Project_task_RR`
3. Add arguments: `project_id` (String), `task_id` (String)
4. Paste the script from `Update_Project_task_RR.dg`
5. Update all placeholder values (see [Configuration](#-configuration))
6. Save

### Step 5 — Create the Workflow Rule

1. In **Zoho Projects** → **Settings** → **Automation** → **Workflow Rules**
2. Click **Create Rule**
3. Set **Module**: Tasks
4. Set **Trigger**: Edit (Task Updated)
5. Select fields to watch (or leave as any change)
6. Under **Actions** → select **Custom Functions** → choose `Update_Project_task_RR`
7. Map arguments: `project_id` → `${project.id}`, `task_id` → `${task.id}`
8. Save and activate the rule

---

## 🔧 Configuration

At the top of the script, update these placeholders:

```javascript
portalId     = "YOUR_PORTAL_ID";          // Numeric Zoho Projects Portal ID
creatorOwner = "YOUR_CREATOR_APP_OWNER";  // Zoho username of the Creator app owner
creatorApp   = "YOUR_APP_LINK_NAME";      // Link name of your Creator application
creatorConn  = "zoho_projects_conn";      // Creator connection name (keep if default)
```

Also verify that your Creator **form link names** and **report link names** match these values used in the script:

| Purpose | Link Name Used in Script |
|---|---|
| Projects report (admin view) | `Projects_for_Admins` |
| Contacts report (admin view) | `Contacts_for_Admins` |
| Add new contact form | `Add_Contact` |
| Create new project form | `Schedule_A_Project_Release` |

If your link names differ, find and replace these strings in the script before deploying.

---

## 📥 Function Arguments

| Argument | Type | Required | Description |
|---|---|---|---|
| `project_id` | String | ✅ Yes | The numeric ID of the Zoho Projects project |
| `task_id` | String | ✅ Yes | The numeric ID of the specific task that was updated |

These are passed automatically by the Workflow Rule using Zoho's merge fields:
- `project_id` → `${project.id}`
- `task_id` → `${task.id}`

---

## 🗂️ Field Mapping Reference

### Zoho Projects → Zoho Creator Field Map

| Creator Field Link | Source | Zoho Projects Field |
|---|---|---|
| `Project_Name` | Task | `name` |
| `Project_Id` | Task | `id` (project_id arg) |
| `Status` | Task | `status.name` |
| `Start_Date` | Task | `start_date` (formatted dd-MMM-yyyy) |
| `End_Date` | Task | `end_date` (formatted dd-MMM-yyyy) |
| `Owner` | Task | `details.owners[0].full_name` |
| `Owner_Email` | Task | `details.owners[0].email` |
| `Test_Type` | Task (custom) | `Test Type` (HTML stripped) |
| `Invoice_Status1` | Project (custom) | `Invoice Status` |
| `Total_Invoice_amount` | Project (custom) | `Sale Order Total` |
| `Invoiced_date` | Project (custom) | `Invoiced Date` (formatted dd-MMM-yyyy) |
| `Engine` | Project (custom) | `Engine Name` |
| `Location` | Project (custom) | `Location Name` |
| `Client` | Creator lookup | Matched by customer name → linked ID |

### Date Format Conversion

All dates from the Zoho Projects API arrive as `MM-dd-yyyy` and are converted to `dd-MMM-yyyy` before writing to Creator:

```javascript
proj_start = proj_start_raw.toDate("MM-dd-yyyy").toString("dd-MMM-yyyy");
// Example: "03-17-2026" → "17-Mar-2026"
```

### HTML Stripping

The `Test Type` custom field in Zoho Projects may contain HTML wrapper tags. The script strips them before syncing:

```javascript
test_type_clean = task_test_type_raw
    .replaceAll("<div>","").replaceAll("</div>","")
    .replaceAll("<br>","").replaceAll("</br>","")
    .replaceAll("<br/>","").trim();
```

---

## 🔍 Client Lookup Logic

The script uses a **3-strategy progressive fuzzy match** to find the client in Zoho Creator before resorting to auto-creation:

```
Customer name from task (priority) or project (fallback)
         │
         ▼
Strategy 1: Exact match       →  Name == "Acme Corp"
         │
         ▼ (if not found)
Strategy 2: Contains match    →  Name contains "Acme Corp"
         │
         ▼ (if not found)
Strategy 3: Starts-with match →  Name starts with "Acme Co" (first 10 chars)
         │
         ▼ (if still not found)
Auto-Create: New Contact record created with the customer name
             Creator record is then linked to the new contact's ID
```

**Why 3 strategies?** Customer names sometimes differ slightly between Zoho Projects custom fields and the Creator Contacts database (e.g. trailing spaces, slightly different spellings). The fallback chain maximizes the chance of a match without manual intervention.

**Customer priority:** If the task has its own `Customer` custom field value, it takes priority. If it is empty, the project-level `Customer` custom field is used instead.

---

## 🔁 Return Values

| Return Value | Meaning |
|---|---|
| `"success"` | Sync completed — record updated or created in Creator |
| `"error: no project_id"` | Function called without a `project_id` argument |
| `"error: no task_id"` | Function called without a `task_id` argument |
| `"error: no project data"` | Zoho Projects API returned no data for the given project ID |
| `"error: no task data"` | Zoho Projects API returned no data for the given task ID |

---

## 📋 Sample Log Output

```
=== TASK UPDATED TRIGGERED === Project: 123456789 | Task: 987654321
👤 Project Owner : John Smith
🏢 Customer      : Acme Corp
⚙️ Engine Name   : CAT-3516B
📍 Location Name : North Plant
📝 Task Name   : Emissions Test Run
📌 Task Status : Completed
👤 Task Owner  : Jane Doe | jane@example.com
📅 Task Start  : 10-Mar-2026
📅 Task Due    : 17-Mar-2026
🧪 Test Type   : Source Test
🏷️ Tags        : Priority, Q1-2026
⚙️ Engine set from project: CAT-3516B
📍 Location set from project: North Plant
✅ Client exact match: Acme Corp
✅ UPDATED Creator record
   Project  : 123456789
   Status   : Completed
   Owner    : Jane Doe
   Start    : 10-Mar-2026
   Engine   : CAT-3516B
   Location : North Plant
   Client   : Acme Corp
```

---

## 🔨 Extending the Script

| Extension | How to Implement |
|---|---|
| **Notify on status change** | Add a `sendmail` block after the upsert to alert the project owner when status changes to "Completed" |
| **Sync multiple tasks** | Modify to loop through all tasks in the project instead of just the triggering task |
| **Push to Zoho CRM** | After the Creator upsert, add `zoho.crm.updateRecord()` to reflect changes in a CRM deal or contact |
| **Webhook to external system** | Add an `invokeurl` POST call to push data to an external REST endpoint |
| **Sync deletion** | Create a separate workflow for task deletion that archives or flags the Creator record |
| **Add to Zoho Books** | Use the invoice status and sale order total to create or update a Zoho Books invoice |

---

## ⚠️ Notes & Limitations

- **One task per trigger:** This function processes only the single task that triggered the workflow. It does not loop over all tasks in the project.
- **Custom field names are case-sensitive:** Strings in `.get("Field Name")` must match your Zoho Projects custom field labels exactly, including spaces and capitalization.
- **Task custom fields use `label_name`:** The task custom field extraction uses `label_name` + `value` pairs, which is the correct approach for task-level custom fields in Zoho Projects. This differs from the project-level approach (which iterates over keys directly).
- **HTML in rich-text fields:** Zoho Projects occasionally wraps custom field values in `<div>` or `<br>` tags. The script strips common tags from `Test Type` — extend this if other fields behave the same way.
- **Connections must be pre-authorized:** Both `project_connection` and `zoho_projects_conn` must be created and authorized before the function can run.
- **Creator field link names are fixed:** If you rename forms or reports in Zoho Creator, update the corresponding strings in this script.
- **Deluge `while` loops are not supported:** Use `for each` loops for any iteration in Deluge.
- **Auto-created clients are minimal:** The auto-create only sets the `Name` field. Extend the `new_client_map` to populate additional contact fields if your Creator form requires them.

---

## 🧑‍💻 Author

**Rafiullah Nikzad**
Senior Zoho Developer | Certified Zoho Developer
[LinkedIn](https://www.linkedin.com/in/rafiullahnikzad/) | [Portfolio](https://rafiullahnikzad.netlify.app)

> Part of the **Zoho Afghanistan** community — sharing open-source Zoho Deluge scripts to help Afghan businesses automate and grow.

---

## 📄 License

MIT License — free to use, modify, and distribute with attribution.
