# Quote Approval & Customer Matching Workflow

A powerful n8n automation that intelligently routes sales quote requests through customer master data matching and approval workflows.

## 📋 Overview

This n8n workflow automates the sales quote approval process by:
- Extracting customer information from quote requests
- Performing fuzzy-match scoring against a customer master database
- Routing quotes for auto-approval, manual review, or new customer setup
- Tracking approvals and notifying sales teams

## 📸 Workflow Visualization

### Complete Workflow Diagram

<img width="1591" height="505" alt="Workflow" src="https://github.com/user-attachments/assets/7a889337-3e8e-4e87-9652-36bfe2827d0f" />

*The complete n8n workflow showing all steps from quote request intake through final sales notification*

### Quote Request Form

<img width="1514" height="145" alt="Form Response" src="https://github.com/user-attachments/assets/504bb820-84d4-4a21-90c0-b7e11722f80b" />

*The sales form that triggers the workflow, capturing:*
- *Customer Name*
- *Street Address*
- *City, State/Province, ZIP Code*
- *Country*
- *Quote details*

## ✨ Key Features

- **Intelligent Customer Matching**: Fuzzy-match scoring algorithm that evaluates multiple parameters
- **Automated Routing Logic**: Three-tier approval path based on match confidence
- **Human-in-Loop Approval**: Manual review process for borderline matches (50-95% confidence)
- **New Customer Handling**: Automatic new customer setup request workflow
- **Email Notifications**: Real-time status updates to sales team
- **Audit Trail**: Complete record of approvals and actions taken



## 🔄 Workflow Logic

### Matching Score Tiers

The workflow scores potential customer matches across the following parameters:
- Customer Name
- Street Address
- ZIP/Postal Code
- City
- State/Province
- Country

#### Score-Based Routing

| Match Score | Action | Process |
|-------------|--------|---------|
| **≥ 95%** | Auto-Approve | Quote added to Approved Quote List immediately |
| **50-95%** | Manual Approval | Human review required; approved quotes added to list; rejected quotes → New Customer Request |
| **< 50%** | New Customer Setup | Automatic new customer request email initiated |

### Routing Decision Flow


<img width="1897" height="744" alt="Routing" src="https://github.com/user-attachments/assets/7dcfe86e-eb93-4041-ac16-4d7b6b095c3a" />

*Visual representation of how quotes are routed based on fuzzy match scores*

## 📦 Components

### Triggers
- **Quote Request**: Receives sales quote submissions with customer details

### Data Processing
- **Customer Master Data**: GET request to retrieve customer database
- **Customer Mapping**: Extract and map quote form fields
- **Fuzzy Matching**: Score potential matches against master data

### Routing & Approval
- **Approval Router**: Routes based on match score
- **Email Approval Loop**: Manual approval request for borderline matches
- **New Customer Request**: Email for unmatched customers
- **Approval Outcome Router**: Routes approved/rejected submissions appropriately

### Data Management
- **Approved Quote List**: Google Sheets append operations for approved quotes
- **Quote Number Tracking**: Captures Quote To Number and Customer Number

### Notifications
- **Approval Confirmation Email**: Notifies sales of approval status
- **PD Generation Notification**: Confirms PD will be delivered within 1 working day

## 🚀 Getting Started

### Prerequisites
- n8n instance (self-hosted or cloud)
- Access to customer master database (API or connection)
- Google Gmail account (for email notifications)
- Google Sheets (for Approved Quote List)
- Sales quote request form/API endpoint

### Installation

1. **Import the Workflow**
   - Copy the workflow JSON into your n8n instance
   - Or recreate using the workflow diagram as reference

2. **Configure Credentials**
   ```
   - Google Gmail: Set up OAuth connection for email notifications
   - Google Sheets: Authorize access to Approved Quote List spreadsheet
   - Customer Database: Configure API connection/authentication
   - Quote Form API: Set up webhook or API trigger
   ```

3. **Configure Spreadsheet**
   - Create "Approved Quote List" sheet in Google Sheets
   - Add columns: Quote ID, Customer Name, Customer Number, Match Score, Approval Date, Status

4. **Set Email Templates**
   - Update email addresses for:
     - Sales team notification address
     - Approval request reviewer email(s)
     - New customer request email recipient(s)
   - Customize email templates with your company branding

### Environment Variables

```
QUOTE_FORM_WEBHOOK_URL=
CUSTOMER_MASTER_API_URL=
CUSTOMER_MASTER_API_KEY=
APPROVED_QUOTE_SHEET_ID=
SALES_EMAIL=
APPROVAL_REVIEWER_EMAIL=
NEW_CUSTOMER_EMAIL=
```

## 📝 Workflow Steps

1. **Check Quote Request** - Trigger validates incoming quote submission
2. **Get Customer Master Data** - Fetch all customers from master database
3. **Customer Mapping** - Extract name, address, city, state, zip, country from form
4. **Fuzzy Matching** - Score against each master record using multiple parameters
5. **Routing for Approval** - Route based on score tier
   - **≥ 95% path**: Auto-add to approved list
   - **50-95% path**: Send approval email to reviewer
   - **< 50% path**: Initiate new customer setup request
6. **Manual Approval Flow** (for 50-95% matches)
   - Email Approval Request sent to reviewer
   - Awaits approval/rejection response
   - Routes accordingly
7. **New Customer Setup** (for < 50% matches)
   - Sends new customer request email with form details
   - Waits for customer number assignment
8. **Approved Quote List Update**
   - Appends approved quotes to Google Sheet
   - Includes match score, timestamps, and approval details
9. **Merge & Final Processing**
   - Consolidates approval paths
   - Adds Quote To Number and Customer Number
10. **Sales Notification Email**
    - Confirms quote approval to sales team
    - Provides expected PD delivery timeline (1 working day)

## ⚙️ Configuration Details

### Fuzzy Match Scoring
- Algorithm evaluates exact and partial matches
- Weighted scoring based on field criticality
- Returns top matching candidate(s)
- Customizable confidence thresholds

### Approved Quote List Columns
Recommended structure for tracking:
- Quote ID / Quote To Number
- Customer Name
- Customer Number
- Match Score (%)
- Approval Type (Auto/Manual/New Customer)
- Approval Date/Time
- Sales Rep
- Expected PD Delivery Date


### Email Templates

#### 1. Manual Approval Request Email

<img width="1826" height="728" alt="Approval Email" src="https://github.com/user-attachments/assets/17a21164-bbce-4d24-bd0e-6a6b6b816304" />


*Email sent to reviewers for quotes with 50-95% match scores, showing:*
- *Quote details and ID*
- *Customer information from form*
- *Matched customer candidate(s) with confidence score*
- *Approve/Reject action buttons or links*
- *Side-by-side comparison of quote vs. matched customer data*

**Email template includes:**
- Quote ID and sales rep name
- Complete quote details
- Customer Master match candidate with score
- Approval/Rejection action links
- Clear instructions for reviewer

#### 2. New Customer Request Email

*Email sent for unmatched customers (< 50% match), requesting:*
- *New customer to be added to Customer Master*
- *Complete quote details and customer information*
- *Request for Customer Number assignment*

**Email template includes:**
- Full quote details
- Customer information extracted from form
- Request to create new customer record
- Instructions to provide Quote To Number and Customer Number upon completion

#### 3. Quote Approval Confirmation Email

*Email sent to sales team confirming quote approval, including:*
- *Quote approval confirmation*
- *Customer number confirmation*
- *PD delivery timeline (1 working day)*
- *Next steps and contact information*

**Email template includes:**
- Quote ID and approval status
- Customer Name and Number
- Approval type (Auto/Manual/New Customer)
- Expected PD delivery date
- Contact for follow-up questions

## 🔒 Security Considerations

- Store API keys and credentials in n8n secrets
- Use OAuth for Gmail authentication
- Validate all incoming data before processing
- Audit log all approvals and actions
- Restrict spreadsheet access to authorized users
- Encrypt sensitive customer data in transit

## 📊 Monitoring & Logs

Monitor these key metrics:
- Total quotes processed
- Auto-approval rate (% ≥ 95% matches)
- Manual approval rate (% 50-95% matches)
- New customer requests (% < 50% matches)
- Average processing time
- Approval turnaround time



