# Lead Qualification & Email Automation with n8n

An end-to-end lead management workflow built using **n8n, Google Sheets, Gmail, and Webhooks**.

## Project Overview

This automation streamlines lead intake, validation, qualification, duplicate detection, tracking, and email communication.

It reduces manual work and ensures qualified leads are communicated to the sales team promptly.

## Key Features

- Webhook-based lead registration
- Required-field validation
- Automatic lead qualification
- Duplicate email detection
- Google Sheets lead tracking
- Personalized customer confirmation emails
- Internal sales-team notifications
- Error handling for email failures
- Automated webhook responses

## Technologies Used

- n8n
- Google Sheets
- Gmail API
- OAuth2
- Webhooks
- JSON
- HTTP requests

## Workflow

1. Receive customer information through a webhook.
2. Validate required lead fields.
3. Qualify the lead based on budget and product criteria.
4. Check for duplicate email addresses.
5. Save valid, new leads in Google Sheets.
6. Send confirmation emails to qualified customers.
7. Notify the internal sales team.
8. Return a response to the webhook.

## Installation & Setup

1. Download the workflow JSON file from the `Workflow` folder.
2. Open your n8n instance.
3. Import the downloaded JSON workflow.
4. Configure your own credentials for:
   - Google Sheets
   - Gmail
5. Configure webhook authentication:
   - Open the **Lead Qualification Webhook** node.
   - Create a new **Header Auth** credential.
   - Enter the same header name and secret value configured for your webhook.
   - Save the credential and assign it to the webhook node.
   - Include the authentication header in every webhook request.
6. Select your Google Sheets document and configure the required worksheet.
7. Review the webhook settings and update any environment-specific configuration.
8. Test the workflow using the sample scenarios before activating it.

**Note:** Credentials are not included in the exported workflow. You must connect your own accounts and configure the required settings before running it.

## Sample Webhook Request

Send a POST request to your n8n production or test webhook URL.

**Example JSON payload:**

```json
{
  "name": "Rahim Ahmed",
  "email": "rahim@example.com",
  "company": "TechCorp",
  "budget": 75000,
  "product": "Laptop"
}
```
powershell
$body = @{
    name = "Rahim Ahmed"
    email = "rahim@example.com"
    company = "TechCorp"
    budget = 75000
    product = "Laptop"
} | ConvertTo-Json

$headers = @{
    "YOUR_HEADER_NAME" = "YOUR_SECRET_VALUE"
}

Invoke-RestMethod `
    -Uri "YOUR_N8N_WEBHOOK_URL" `
    -Method Post `
    -Headers $headers `
    -ContentType "application/json" `
    -Body $body
```

Replace `YOUR_N8N_WEBHOOK_URL` with your actual n8n webhook URL. Use the test URL while testing and the production URL when the workflow is active.

## Email Automation

**Qualified leads:**
- Receive a personalized confirmation email.
- Trigger an internal sales notification.
- Get recorded in Google Sheets.

**Not-qualified leads:**
- Get recorded in Google Sheets.
- Do not trigger qualified-lead notifications.

**Invalid leads:**
- Receive an error response.
- Are excluded from the lead tracker.

## Testing

Successfully tested:
- Qualified lead submission
- Not-qualified lead submission
- Invalid lead submission
- Duplicate lead detection
- End-to-end email and spreadsheet integration

## Business Value

- Reduces manual lead processing.
- Improves lead tracking accuracy.
- Prevents duplicate records.
- Speeds up sales-team communication.
- Improves consistency in customer communication.


## Workflow Screenshots

### Complete n8n Workflow
![Complete Workflow](screenshots/01-complete-workflow.png)

### Customer Confirmation Email
![Customer Email](screenshots/02-qualified-email.png)

### Internal Sales Notification
![Sales Notification](screenshots/03-sales-notification.png)

### Invalid Request Test
![Invalid Request Test](screenshots/04-invalid-test.png)

## Project Structure

- `Workflow/` - Sanitized n8n workflow JSON
- `docs/` - Project documentation
- `screenshots/` - Workflow and execution screenshots

## Security & Privacy

- API credentials and authentication tokens are not included in the workflow export.
- Configure your own credentials when importing the workflow.
- Never upload API keys, passwords, OAuth tokens, or private account information to GitHub.
- Avoid using real customer information in public demonstrations or screenshots.
- Use test data when sharing workflow executions publicly.
- Restrict access to production webhook endpoints and protect customer data stored in Google Sheets.

## Project Limitations

- Lead qualification depends on predefined budget and product criteria configured in the workflow.
- Qualification rules must be manually updated when business requirements change.
- Duplicate detection depends on the email address and the data available in Google Sheets.
- Email notifications require valid Gmail credentials and proper account configuration.
- The workflow is designed as a demonstration project and may require additional error handling, security controls, and scalability improvements before production deployment.

## Author

**Aysha Akter Mahin**

Automation Engineering Portfolio Project
