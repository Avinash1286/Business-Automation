# WhatsApp Business Support Bridge (n8n Workflow)

A bidirectional customer support system connecting **WhatsApp Business API**, **Google Sheets**, and **Gmail**.

This workflow allows customers to send messages to your WhatsApp Business number. Support agents receive these messages via Email and can reply directly from their email client. The reply is routed back to the customer on WhatsApp, and all interactions are logged in Google Sheets.

## 🚀 Features

*   **Inbound:** Receives WhatsApp messages and logs them to Google Sheets.
*   **Notification:** Emails the support team with the customer's details and message.
*   **Outbound:** Monitors the support email for replies and sends them back to the customer via WhatsApp.
*   **Tracking:** Updates the ticket status in Google Sheets automatically (e.g., "Pending Response" -> "Responded").

## 📋 Prerequisites

Before importing this workflow, ensure you have:

1.  **n8n Instance:** Self-hosted or Cloud.
2.  **Meta for Developers Account:** A configured WhatsApp Business API app.
3.  **Google Cloud Project:** OAuth2 credentials enabled for the Gmail API and Google Sheets API.

## 🛠️ Setup Instructions

### 1. Google Sheets Preparation
Create a new Google Sheet. You will need the **Spreadsheet ID** (found in the URL) and two tabs with the following headers:

**Tab 1 Name:** `Tickets`
| customerName | customerPhone | messageText | status | messageId | businessEmail | timestamp |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |

**Tab 2 Name:** `ReplyLogs`
| messageId | replyText | replyFrom | replyTimestamp |
| :--- | :--- | :--- | :--- |

### 2. Import & Configure
1.  Import the JSON file into n8n.
2.  Open the node named **"Workflow Configuration"** (Set Node).
    *   Update `businessEmail`: The email address where support tickets should be sent.
    *   Update `sheetId`: Your Google Spreadsheet ID.
3.  Open the node named **"Send Reply to Customer"** (WhatsApp Node).
    *   Update the `Phone Number ID` field with your ID from the Meta Dashboard.

### 3. Credential Setup
You will need to re-connect the credentials in the nodes, as they are not exported with the JSON for security reasons:
*   **WhatsApp Trigger & Send Nodes:** Select your WhatsApp OAuth2/API credentials.
*   **Google Sheets Nodes:** Select your Google Sheets OAuth2 credentials.
*   **Gmail Trigger & Send Nodes:** Select your Gmail OAuth2 credentials.

## ⚙️ How it Works

### Receiving Messages
1.  **Trigger:** Listens for incoming WhatsApp messages.
2.  **Logic:** Checks if it is a valid message.
3.  **Database:** Logs the ticket in the `Tickets` sheet with status "Pending Response".
4.  **Alert:** Sends an HTML-formatted email to the configured `businessEmail`.

### Replying to Customers
1.  **Trigger:** Polls the support email inbox every minute for replies to the notification thread.
2.  **Processing:** Extracts the Customer Phone Number and Message ID from the email subject line.
3.  **Action:** Sends the email body text back to the customer via WhatsApp.
4.  **Database:** Appends the reply to `ReplyLogs` and updates the status in `Tickets` to "Responded".

## ⚠️ Important Notes
*   **Email Subject Lines:** Do not change the Subject Line format when replying via email. The workflow relies on the Subject Line to identify the customer's phone number and message ID.
*   **Permissions:** Ensure your Google Sheets credentials have permission to edit the specific sheet ID you provided.

## 📄 License
This workflow is provided "as is". Feel free to modify and adapt it for your business needs.