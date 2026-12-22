CivicAI — Automated Civic Grievance Management System

An end-to-end civic complaint intake, routing, and resolution automation workflow built with n8n, Groq LLM, Telegram Bot API, and Google Workspace APIs (Sheets, Drive, and Gmail).

Overview

CivicAI allows citizens to report local public infrastructure issues (potholes, broken streetlights, water leaks, overflowing drains, garbage, and power hazards) directly through Telegram. The system validates complaints using conversational memory, stores photo evidence on Google Drive, prevents duplicate open tickets, alerts municipal officers via email, and automatically notifies citizens on Telegram and Gmail when their issue is resolved.

Key Features

• Smart Filtering & Multi-Turn Memory: Uses a Groq-powered AI Agent with session memory (keyed by Telegram chat ID) to greet users, handle commands (/start, /help, /check), decline off-topic messages, and ask follow-up questions until a photo, issue description, specific landmark/location, and email address are provided.
• Automated Photo Evidence Pipeline: Preserves Telegram's file_id across multi-turn conversations, downloads the highest-resolution image, uploads it to Google Drive with public viewer access, and logs the shareable Photo_URL.
• Duplicate Ticket Prevention: Queries active Pending rows in Google Sheets using normalized location keyword matching to detect repeat reports for the same spot—returning the existing Complaint_ID instead of creating duplicate rows or spamming department inboxes, while allowing fresh tickets once an issue is Resolved.
• Structured Data Extraction: Automatically classifies each complaint into Category, Location, Priority, Department, Full_Description, and a concise AI_Summary.
• Dual-Channel Notifications & Closed-Loop Tracking: Sends formatted HTML registration alerts to both the department inbox and the citizen. When an administrator changes the Status dropdown to Resolved in Google Sheets, a second trigger branch notifies the citizen on Telegram and email and records an IST Resolved_At timestamp.

Tech Stack

• Orchestration: n8n (Self-Hosted)
• LLM & Memory: Groq Chat Model (LLaMA 3.3), n8n AI Agent, Window Buffer Memory
• Messaging: Telegram Bot API
• Storage & Database: Google Sheets API, Google Drive API
• Email Notifications: Gmail API (HTML Templates)

Demo


Setup & Installation

1. Import the Workflow:
	• Open your n8n instance, create a new workflow, click the top-right menu (...), and select Import from File → choose workflow/civicai-workflow.json.
2. Configure Google Cloud APIs:
	• In Google Cloud Console, enable the Google Sheets API, Google Drive API, and Gmail API, and connect your Google OAuth credentials in n8n.
3. Prepare Google Sheets:
	• Create a Google Sheet named CivicAI - Grievance Management with a tab named Complaints and add these exact Row 1 headers:
Complaint_ID | Timestamp | Citizen_Name | Telegram_User_ID | Category | Location | Priority | Department | AI_Summary | Complaint_Description | Status | Photo_URL | Citizen_Email | Resolved_At
	• Apply Data Validation (Dropdown) to Column K (Status, rows K2:K1000) with options: Pending, In Progress, Resolved.
4. Add Bot & LLM Credentials:
	• Add your Telegram Bot Token (from @BotFather) and Groq API Key inside the respective n8n nodes.
5. Activate:
	• Update the officer alert recipient email in the first Gmail node and click Publish.
