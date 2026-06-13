# AI Procurement & Vendor Management Agent using n8n

## Industry-Based AI Automation Project

An industry-based **AI Procurement & Vendor Management Agent** built using **n8n, Gmail, Google Sheets, and Groq AI**.

This project automates vendor quotation handling, procurement email processing, missing information detection, vendor comparison, AI scoring, approval draft generation, vendor master updates, and procurement dashboard reporting.

---

## Project Overview

The **AI Procurement & Vendor Management Agent** is designed to solve a real-world procurement problem where companies manually receive, review, compare, and approve vendor quotations.

In a normal procurement department, teams have to manually:

* Read vendor quotation emails
* Extract price, delivery time, warranty, payment terms, and validity
* Check whether any quotation detail is missing
* Save vendor details
* Compare multiple vendor quotations
* Recommend the best vendor
* Prepare approval emails for management
* Maintain approval logs
* Track quotation status

This workflow automates the complete process using AI and n8n.

---

## Business Problem

Procurement teams receive multiple quotations through email on a daily basis. Handling these emails manually is time-consuming and can lead to errors.

Common problems include:

* Important quotation details may be missed
* Vendor comparison takes time
* Manual approval summaries are slow to prepare
* Vendor records are not properly maintained
* Pending approvals are difficult to track
* Procurement data is scattered across emails and spreadsheets

This project solves these problems by creating an automated AI-based procurement workflow.

---

## Project Solution

This automation reads vendor quotation emails from Gmail, extracts quotation data using AI, saves the data into Google Sheets, checks quotation completeness, updates vendor records, compares vendors, scores them, and drafts professional approval emails.

The workflow can automatically decide whether to:

* Ask the vendor for missing details
* Ask procurement team to collect more quotations
* Compare multiple vendors
* Recommend the best vendor
* Create a manager approval draft

---

## Key Features

* AI-based quotation extraction from Gmail
* Vendor email reading and processing
* Missing quotation information detection
* Vendor missing details draft generation
* Google Sheets procurement database
* Vendor master auto update
* Same item vendor quotation filtering
* Vendor comparison and scoring engine
* Best vendor recommendation
* Manager approval draft generation
* Approval log creation
* Quotation comparison status update
* Procurement KPI dashboard
* Fully automated n8n workflow

---

## Tools & Technologies Used

| Tool                  | Purpose                                           |
| --------------------- | ------------------------------------------------- |
| n8n                   | Workflow automation                               |
| Gmail                 | Vendor quotation email trigger and draft creation |
| Google Sheets         | Procurement database                              |
| Groq AI               | AI model for extraction                           |
| Information Extractor | Structured quotation data extraction              |
| Code Node             | Data cleaning, filtering, and scoring logic       |
| IF Node               | Decision making                                   |
| Google Sheets Node    | Save and update procurement records               |
| Gmail Node            | Create professional email drafts                  |

---

## Workflow Architecture

```text
Gmail Trigger
→ Get Gmail Message
→ Clean Email Body
→ AI Information Extractor
→ Save Quotation in Google Sheets
→ Check Quotation Completeness
```

After this point, the workflow follows different branches.

---

## Workflow Branches

### 1. Incomplete Quotation Branch

If payment terms, warranty, total price, delivery time, or other important details are missing, the workflow creates a Gmail draft asking the vendor to provide the missing information.

```text
Incomplete Quotation
→ Draft Missing Details Email to Vendor
→ Mark Email as Read
```

---

### 2. Complete Quotation Branch

If the quotation is complete, the workflow updates the vendor master and checks how many quotations are available for the same item.

```text
Complete Quotation
→ Upsert Vendor Master
→ Get All Quotations
→ Filter Same Item Quotations
→ Check Minimum Vendors
```

---

### 3. Need More Quotations Branch

If only one quotation is available for an item, the workflow creates a draft email for the procurement team to collect more quotations.

```text
Less than 2 Quotations
→ Draft Need More Quotations Email
→ Mark Email as Read
```

---

### 4. Vendor Comparison Branch

If two or more quotations are available for the same item, the workflow compares vendors and recommends the best one.

```text
2 or More Quotations
→ Vendor Scoring Engine
→ Save Vendor Comparison
→ Draft Vendor Comparison Approval
→ Save Approval Log
→ Mark Email as Read
→ Mark Quotations as Compared
```

---

## Vendor Scoring Logic

The project uses a scoring engine to compare vendors based on procurement criteria.

| Criteria      | Score |
| ------------- | ----: |
| Price         |    40 |
| Delivery Time |    20 |
| Warranty      |    15 |
| Payment Terms |    15 |
| Risk Level    |    10 |
| Total         |   100 |

The vendor with the highest total score is recommended for approval.

---

## Example Vendor Comparison Result

| Vendor               | Price Score | Delivery Score | Warranty Score | Payment Terms Score | Total Score |
| -------------------- | ----------: | -------------: | -------------: | ------------------: | ----------: |
| Riyadh Tech Supplies |          38 |             20 |              8 |                  12 |          88 |
| Gulf Digital Systems |          40 |             14 |             15 |                   9 |          86 |

Recommended Vendor:

```text
Riyadh Tech Supplies
```

Reason:

```text
Recommended based on overall score, delivery time, price, payment terms, warranty, and risk level.
```

---

## Google Sheets Database Structure

The workflow uses Google Sheets as a lightweight procurement database.

### Sheets Used

* Vendors
* RFQs
* Quotations
* Vendor_Comparison
* Approvals
* Dashboard

---

## Vendors Sheet

The `Vendors` sheet stores vendor master data.

| Column      | Description                  |
| ----------- | ---------------------------- |
| Vendor_ID   | Unique vendor ID             |
| Vendor_Name | Vendor company name          |
| Email       | Vendor email address         |
| Phone       | Vendor phone number          |
| Category    | Vendor category or item type |
| Location    | Vendor location              |
| Rating      | Vendor rating                |
| Status      | Active or inactive           |
| Notes       | Latest quotation notes       |

---

## Quotations Sheet

The `Quotations` sheet stores extracted quotation data.

| Column             | Description            |
| ------------------ | ---------------------- |
| Quote_ID           | Unique quotation ID    |
| RFQ_ID             | Related RFQ ID         |
| Vendor_Name        | Vendor company name    |
| Vendor_Email       | Vendor email           |
| Item_Name          | Quoted item            |
| Brand_Model        | Brand or model         |
| Quantity           | Quoted quantity        |
| Unit_Price         | Unit price             |
| Total_Price        | Total amount           |
| Currency           | Currency               |
| Delivery_Time      | Delivery period        |
| Payment_Terms      | Payment terms          |
| Warranty           | Warranty details       |
| Validity           | Quotation validity     |
| Missing_Info       | Missing information    |
| Risk_Level         | Low, Medium, or High   |
| Recommended_Action | AI recommended action  |
| Email_Subject      | Original email subject |
| Created_Date       | Record created date    |
| Comparison_Status  | Pending or Compared    |

---

## Vendor Comparison Sheet

The `Vendor_Comparison` sheet stores comparison results.

| Column                  | Description                   |
| ----------------------- | ----------------------------- |
| Comparison_ID           | Unique comparison ID          |
| RFQ_ID                  | Related RFQ ID                |
| Item_Name               | Compared item                 |
| Vendors_Compared        | Vendor names                  |
| Lowest_Price_Vendor     | Vendor with lowest price      |
| Fastest_Delivery_Vendor | Vendor with fastest delivery  |
| Best_Overall_Vendor     | Recommended vendor            |
| Best_Overall_Score      | Final score                   |
| Price_Score             | Price score breakdown         |
| Delivery_Score          | Delivery score breakdown      |
| Warranty_Score          | Warranty score breakdown      |
| Payment_Terms_Score     | Payment terms score breakdown |
| Risk_Level              | Selected vendor risk level    |
| AI_Recommendation       | Final recommendation          |
| Reason                  | Recommendation reason         |
| Created_Date            | Comparison date               |

---

## Approvals Sheet

The `Approvals` sheet tracks approval requests.

| Column             | Description                    |
| ------------------ | ------------------------------ |
| Approval_ID        | Unique approval ID             |
| RFQ_ID             | Related RFQ ID                 |
| Recommended_Vendor | Recommended vendor             |
| Amount             | Recommended amount             |
| Status             | Pending, Approved, or Rejected |
| Approved_By        | Manager or approver            |
| Approval_Date      | Approval record date           |
| Notes              | AI recommendation reason       |

---

## Dashboard Sheet

The `Dashboard` sheet shows procurement KPIs.

| KPI                   | Description                    |
| --------------------- | ------------------------------ |
| Total Quotations      | Total quotation records        |
| Total Vendors         | Total vendors in master data   |
| Total Comparisons     | Total vendor comparisons       |
| Pending Approvals     | Approvals waiting for decision |
| Compared Quotations   | Quotations already compared    |
| Incomplete Quotations | Quotations with missing data   |
| Total Quoted Value    | Total quotation value          |

---

## Sample Test Email

### Subject

```text
Quotation for Office Projector
```

### Body

```text
Dear Procurement Team,

Please find our quotation for office projector.

Vendor Name: Riyadh Tech Supplies
Vendor Email: sales@riyadhtechsupplies.com
Item Name: Office Projector
Brand/Model: Epson EB-X49 Projector
Quantity: 2 Units
Unit Price: SAR 1,800
Total Price: SAR 3,600
Currency: SAR
Delivery Time: 5 Days
Payment Terms: 30% Advance, 70% After Delivery
Warranty: 1 Year
Quotation Validity: 15 Days

Remarks:
Delivery is available within Riyadh. Installation is not included.

Regards,
Riyadh Tech Supplies
```

---

## Expected Output

After processing the email, the workflow should:

* Save the quotation in Google Sheets
* Update the vendor master
* Check if more quotations are required
* Compare vendors if enough quotations exist
* Save comparison result
* Create approval draft
* Save approval log
* Update dashboard
* Mark the email as read

---

## Gmail Draft Outputs

The workflow can create three types of Gmail drafts:

### 1. Missing Details Draft

Created when vendor quotation is incomplete.

### 2. Need More Quotations Draft

Created when only one quotation is available for an item.

### 3. Vendor Comparison Approval Draft

Created when two or more vendors are compared and the best vendor is recommended.

---

## Project Screenshots

Add project screenshots in the `screenshots` folder.

Recommended screenshots:

* Full n8n workflow overview
* Gmail trigger and AI extractor
* Vendor scoring engine
* Google Sheets quotations database
* Vendor comparison sheet
* Vendors master sheet
* Approval log
* Procurement dashboard
* Gmail draft output

---

## Folder Structure

```text
AI-Procurement-Vendor-Management-Agent-n8n/
│
├── workflows/
│   └── AI Procurement Vendor Management Agent.json
│
├── docs/
│   ├── project-overview.md
│   ├── workflow-explanation.md
│   ├── google-sheets-structure.md
│   └── sample-test-emails.md
│
├── screenshots/
│   ├── workflow-overview.png
│   ├── google-sheets-dashboard.png
│   ├── quotations-database.png
│   ├── vendor-comparison.png
│   ├── approval-log.png
│   └── gmail-draft-output.png
│
├── sample-data/
│   └── sample-quotation-output.json
│
└── README.md
```

---

## How to Use This Project

### Step 1: Import Workflow

Import the workflow JSON file into n8n.

### Step 2: Connect Credentials

Connect the following credentials:

* Gmail account
* Google Sheets account
* Groq API credential

### Step 3: Create Google Sheets Database

Create a Google Sheet with these tabs:

* Vendors
* RFQs
* Quotations
* Vendor_Comparison
* Approvals
* Dashboard

### Step 4: Update Node Settings

Update the Google Sheets nodes with your own Google Sheet document.

### Step 5: Test Workflow

Send sample quotation emails to the connected Gmail account.

### Step 6: Activate Workflow

Activate the workflow in n8n to run automatically.

---

## Important Security Note

Do not upload private credentials to GitHub.

Before uploading the workflow JSON file, make sure it does not contain:

* API keys
* OAuth tokens
* Passwords
* Private Gmail credentials
* Private Google credentials
* Secret environment variables

---

## Project Use Cases

This workflow can be used by:

* Procurement teams
* Engineering companies
* Construction companies
* Trading businesses
* IT purchasing departments
* Admin departments
* Facility management companies
* Small and medium businesses

---

## Future Improvements

Possible future improvements include:

* PDF quotation attachment extraction
* Excel quotation attachment extraction
* Purchase Order draft generation
* WhatsApp notification integration
* Vendor blacklist detection
* Approval buttons
* Multi-level approval workflow
* ERP integration
* Airtable or PostgreSQL database
* Vendor performance dashboard
* Auto PO generation after approval

---

## Learning Outcome

This project demonstrates practical skills in:

* n8n workflow automation
* AI-based data extraction
* Gmail automation
* Google Sheets database management
* Procurement process automation
* Vendor comparison logic
* AI scoring systems
* Business process automation
* Real-world workflow design

---

## Project Status

This project is complete as an industry-based portfolio automation system.

It is suitable for:

* GitHub portfolio
* LinkedIn project showcase
* Internship applications
* Automation portfolio
* n8n learning demonstration
* AI workflow automation practice

---

## Author

Developed by **Afshaan Haider**

---

## Tags

```text
n8n
AI Automation
Procurement Automation
Vendor Management
Google Sheets Automation
Gmail Automation
Groq AI
Workflow Automation
No-Code Automation
Business Process Automation
```
